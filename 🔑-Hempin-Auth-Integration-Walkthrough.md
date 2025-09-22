This document explains how to connect a Hempin subdomain (e.g. market.hempin.org, fund.hempin.org) to the central authentication service at auth.hempin.org.

⸻

1. Core Principles
	•	Single Auth Hub:
auth.hempin.org handles all login/signup (magic link, password, social, etc).
Subdomains never run their own auth UI.
	•	Shared Session Cookies:
Session cookies are set on the parent domain (.hempin.org), so any subdomain can read them.
	•	httpOnly: true
	•	sameSite: 'none'
	•	secure: true
	•	Bootstrap API:
Each subdomain provides a /api/bootstrap endpoint that quickly answers:

{ "ok": true, "signedIn": true, "user": { "id": "...", "email": "..." } }

This avoids re-auth checks in the browser.



Require Guard:
Server components/pages can use requireUser() to enforce login before rendering.
If not signed in, redirect to:
https://auth.hempin.org/login?next=<absolute_url>



2. Environment Variables

Add these to Netlify → Site Settings → Environment Variables:

NEXT_PUBLIC_SITE_ENV=production
NEXT_PUBLIC_SUPABASE_URL=<your-project-url>
NEXT_PUBLIC_SUPABASE_ANON_KEY=<anon-key>

SUPABASE_URL=<your-project-url>
SUPABASE_SERVICE_ROLE_KEY=<service-role-key>

	•	NEXT_PUBLIC_* → safe for browser
	•	SUPABASE_* → server-only, never exposed to client bundles


3. Shared Helpers

src/lib/supabase/server.ts

Create a server-side client with parent-domain cookies:

import { cookies } from 'next/headers'
import { createServerClient as createSsrClient, type CookieOptions } from '@supabase/ssr'

const PARENT_DOMAIN = '.hempin.org'
const SUPABASE_URL = process.env.SUPABASE_URL || process.env.NEXT_PUBLIC_SUPABASE_URL!
const SUPABASE_ANON_KEY = process.env.SUPABASE_ANON_KEY || process.env.NEXT_PUBLIC_SUPABASE_ANON_KEY!

function withDefaults(opts?: Partial<CookieOptions>): CookieOptions {
  return {
    domain: PARENT_DOMAIN,
    path: '/',
    httpOnly: true,
    sameSite: 'none',
    secure: true,
    ...(opts || {}),
  }
}

export function createServerClientSupabase() {
  const cookieStore = cookies()
  return createSsrClient(SUPABASE_URL, SUPABASE_ANON_KEY, {
    cookies: {
      get(name) { return cookieStore.get(name)?.value },
      set(name, value, options) {
        cookieStore.set({ name, value, ...withDefaults(options) })
      },
      remove(name, options) {
        cookieStore.set({ name, value: '', ...withDefaults({ ...(options || {}), expires: new Date(0) }) })
      },
    },
  })
}

src/lib/auth/requireUser.ts

Redirect to auth hub if no user:

import { headers } from 'next/headers'
import { redirect } from 'next/navigation'
import { createServerClientSupabase } from '@/lib/supabase/server'

export async function requireUser(nextPath?: string) {
  const supabase = createServerClientSupabase()
  const { data: { user } } = await supabase.auth.getUser()

  if (user) return user

  const h = headers()
  const host = h.get('x-forwarded-host') || h.get('host') || ''
  const proto = h.get('x-forwarded-proto') || (host.includes('localhost') ? 'http' : 'https')
  const absNext = `${proto}://${host}${nextPath || ''}`

  redirect(`https://auth.hempin.org/login?next=${encodeURIComponent(absNext)}`)
}


4. Bootstrap API

Each subdomain should expose:

src/app/api/bootstrap/route.ts

import { NextResponse } from 'next/server'
import { createServerClientSupabase } from '@/lib/supabase/server'

export async function GET() {
  try {
    const supabase = createServerClientSupabase()
    const { data: { user } } = await supabase.auth.getUser()

    if (!user) return NextResponse.json({ ok: true, signedIn: false, user: null })
    return NextResponse.json({ ok: true, signedIn: true, user })
  } catch (e: any) {
    return NextResponse.json({ ok: false, signedIn: false, error: e?.message }, { status: 500 })
  }
}


5. Navbar Integration

Each subdomain includes a Navbar (see account implementation):
	•	Calls /api/bootstrap (always no-cache).
	•	If signed in, fetches /api/<subdomain>/snapshot (optional) to display avatar/XP.
	•	Menu items:
	•	Edit Profile (/profile/edit on account.hempin.org)
	•	Wallet (wallet.hempin.org)
	•	Logout (/logout route in the current app)

⸻

6. Testing Checklist
	1.	Visit the subdomain in incognito → should see “Sign in”.
	2.	Click → redirected to auth.hempin.org/login?next=<current page>.
	3.	Complete login → redirected back with session cookie valid across *.hempin.org.
	4.	Refresh → Navbar shows avatar + XP.

⸻

7. Gotchas
	•	Cookies must be set on .hempin.org (not per-subdomain).
	•	Always use credentials: 'include' and cache: 'no-store' when fetching bootstrap/snapshot.
	•	If you see Missing SUPABASE_SERVICE_ROLE_KEY → ensure env var is set in Netlify site and available at build time (check build logs for env injection).
	•	For SSR pages, always guard with requireUser().


