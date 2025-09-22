0) Files to add

src/
  lib/
    supabase/
      server.ts
      client.ts
    auth/
      requireUser.ts
  app/
    api/
      bootstrap/
        route.ts
      debug/
        whoami/
          route.ts        # (optional; remove later)
    logout/
      route.ts
  components/
    Navbar.tsx
  app-shell/
    LayoutWithNavbar.tsx  # optional wrapper you can use as the root layout


1) src/lib/supabase/server.ts

import { cookies } from 'next/headers'
import { createServerClient as createSsrClient, type CookieOptions } from '@supabase/ssr'

/**
 * Parent-domain cookies so the session is shared across *.hempin.org.
 * HttpOnly + Secure + SameSite=None are required for cross-site.
 */
const PARENT_DOMAIN = '.hempin.org'

const SUPABASE_URL =
  process.env.SUPABASE_URL || (process.env.NEXT_PUBLIC_SUPABASE_URL as string)
const SUPABASE_ANON_KEY =
  process.env.SUPABASE_ANON_KEY || (process.env.NEXT_PUBLIC_SUPABASE_ANON_KEY as string)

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
  const store = cookies()

  return createSsrClient(SUPABASE_URL, SUPABASE_ANON_KEY, {
    cookies: {
      get(name) {
        return store.get(name)?.value
      },
      set(name, value, options) {
        store.set({ name, value, ...withDefaults(options) })
      },
      remove(name, options) {
        store.set({
          name,
          value: '',
          ...withDefaults({ ...(options || {}), expires: new Date(0) }),
        })
      },
    },
  })
}

// Back-compat alias (optional)
export const createServerClient = createServerClientSupabase

2) src/lib/supabase/client.ts

'use client'

import { createBrowserClient } from '@supabase/ssr'

export function createClient() {
  return createBrowserClient(
    process.env.NEXT_PUBLIC_SUPABASE_URL as string,
    process.env.NEXT_PUBLIC_SUPABASE_ANON_KEY as string
  )
}

// Optional aliases
export const createSupabaseBrowserClient = createClient
export const createBrowserClientCompat = createClient

3) src/lib/auth/requireUser.ts

import { headers } from 'next/headers'
import { redirect } from 'next/navigation'
import { createServerClientSupabase } from '@/lib/supabase/server'

/**
 * Use at the top of any server component/page that must be authenticated.
 * If not signed in, redirects to the auth hub with a safe absolute `next`.
 */
export async function requireUser(nextPath?: string) {
  const supabase = createServerClientSupabase()
  const { data: { user } } = await supabase.auth.getUser()

  if (user) return user

  const h = headers()
  const host = h.get('x-forwarded-host') || h.get('host') || ''
  const proto = h.get('x-forwarded-proto') || (host.includes('localhost') ? 'http' : 'https')
  const normalizedPath = nextPath?.startsWith('/') ? nextPath : `/${nextPath || ''}`
  const absNext = `${proto}://${host}${normalizedPath}`

  redirect(`https://auth.hempin.org/login?next=${encodeURIComponent(absNext)}`)
}

4) src/app/api/bootstrap/route.ts

import { NextResponse } from 'next/server'
import { createServerClientSupabase } from '@/lib/supabase/server'

export async function GET() {
  try {
    const supabase = createServerClientSupabase()
    const { data: { user } } = await supabase.auth.getUser()

    const body = user
      ? { ok: true as const, signedIn: true as const, user: { id: user.id, email: user.email } }
      : { ok: true as const, signedIn: false as const, user: null }

    const res = NextResponse.json(body)
    res.headers.set('Cache-Control', 'no-store, no-cache, must-revalidate, max-age=0')
    res.headers.set('Pragma', 'no-cache')
    res.headers.set('Vary', 'Cookie')
    return res
  } catch (e: any) {
    return NextResponse.json({ ok: false, signedIn: false, error: e?.message }, { status: 500 })
  }
}

5) (Optional) src/app/api/debug/whoami/route.ts

import { NextResponse } from 'next/server'
import { createServerClientSupabase } from '@/lib/supabase/server'

export async function GET() {
  const supabase = createServerClientSupabase()
  const { data, error } = await supabase.auth.getUser()
  return NextResponse.json({ user: data?.user ?? null, error: error ?? null })
}

6) src/app/logout/route.ts

import { redirect } from 'next/navigation'
import { createServerClientSupabase } from '@/lib/supabase/server'

export async function GET() {
  try {
    const supabase = createServerClientSupabase()
    await supabase.auth.signOut()
  } finally {
    redirect('/')
  }
}

7) src/components/Navbar.tsx

'use client'

import { useEffect, useState } from 'react'

type BootstrapOk =
  | { ok: true; signedIn: false; user: null }
  | { ok: true; signedIn: true; user: { id: string; email: string | null } }

export default function Navbar() {
  const [boot, setBoot] = useState<BootstrapOk | null>(null)
  const [menuOpen, setMenuOpen] = useState(false)

  useEffect(() => {
    let mounted = true
    ;(async () => {
      try {
        const res = await fetch('/api/bootstrap', { cache: 'no-store', credentials: 'include' })
        const json = await res.json()
        if (mounted) setBoot(json)
      } catch {
        if (mounted) setBoot({ ok: true, signedIn: false, user: null })
      }
    })()
    return () => { mounted = false }
  }, [])

  const origin =
    typeof window !== 'undefined'
      ? `${window.location.protocol}//${window.location.host}`
      : ''

  const signInHref = `https://auth.hempin.org/login?next=${encodeURIComponent(origin || '/')}`

  return (
    <nav className="sticky top-0 z-40 flex h-14 items-center justify-between border-b border-white/10 bg-black/50 px-4 backdrop-blur">
      <a href="/" className="font-semibold">Hemp’in</a>

      {/* not loaded yet → neutral skeleton */}
      {boot === null && (
        <div className="h-8 w-24 rounded bg-white/10 animate-pulse" />
      )}

      {/* visitor */}
      {boot && boot.ok && !boot.signedIn && (
        <a
          href={signInHref}
          className="rounded-md border border-white/15 bg-white/10 px-3 py-1.5 text-sm hover:bg-white/15"
        >
          Sign in
        </a>
      )}

      {/* signed-in */}
      {boot && boot.ok && boot.signedIn && (
        <div className="relative">
          <button
            className="inline-flex items-center gap-2 rounded-full border border-white/15 bg-white/10 px-3 py-1.5 text-sm"
            onClick={() => setMenuOpen(v => !v)}
            aria-expanded={menuOpen}
          >
            <span className="inline-grid h-6 w-6 place-items-center rounded-full bg-white/20 text-xs">
              {(boot.user.email || '?').slice(0, 1).toUpperCase()}
            </span>
            <span className="hidden sm:inline">{boot.user.email}</span>
          </button>

          {menuOpen && (
            <div
              className="absolute right-0 mt-2 w-48 overflow-hidden rounded-md border border-white/10 bg-black/90 shadow-xl"
              onMouseLeave={() => setMenuOpen(false)}
            >
              <a className="block px-3 py-2 text-sm hover:bg-white/10" href="https://account.hempin.org/profile/edit">
                Edit profile
              </a>
              <a className="block px-3 py-2 text-sm hover:bg-white/10" href="https://wallet.hempin.org">
                My wallet
              </a>
              <a className="block px-3 py-2 text-sm hover:bg-white/10" href="/logout">
                Log out
              </a>
            </div>
          )}
        </div>
      )}
    </nav>
  )
}

8) (Optional) src/app-shell/LayoutWithNavbar.tsx

import '@/app/globals.css'
import Navbar from '@/components/Navbar'

export const metadata = { title: 'Hempin' }

export default function LayoutWithNavbar({ children }: { children: React.ReactNode }) {
  return (
    <html lang="en">
      <body>
        <Navbar />
        {children}
      </body>
    </html>
  )
}

(If you already have src/app/layout.tsx, just import <Navbar /> in there.)

9) Usage Patterns
Protect a page (server component)

// e.g., src/app/dashboard/page.tsx
import { requireUser } from '@/lib/auth/requireUser'

export const dynamic = 'force-dynamic'

export default async function Dashboard() {
  await requireUser('/dashboard')
  return <main className="p-6">Hello dashboard</main>
}


Client components


Use createClient() for browser-side calls (e.g., uploading to Storage).



10) ENV checklist (per subdomain site on Netlify)
	•	NEXT_PUBLIC_SUPABASE_URL
	•	NEXT_PUBLIC_SUPABASE_ANON_KEY
	•	SUPABASE_URL
	•	SUPABASE_SERVICE_ROLE_KEY (only if you have server routes that need admin; otherwise optional)

⸻

11) Quick test script
	1.	Open a private window → visit the subdomain.
	2.	Navbar shows Sign in.
	3.	Click → complete login at auth.hempin.org.
	4.	You’re redirected back; navbar shows initials + menu.
	5.	Open another subdomain in a new tab → you’re still signed in (thanks to .hempin.org cookie).
