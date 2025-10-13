Perfect — here’s your Hempin Auth v2 boilerplate pack 🎁
Use this to spin up any new subdomain (knowledge, wallet, market, etc.) with working shared login.
All code assumes Next.js 14+ App Router and Netlify + Supabase SSR.

⸻

🧩 1. src/lib/supabase/server.ts

import { cookies } from 'next/headers';
import {
  createServerClient as createSsrClient,
  type CookieOptions,
} from '@supabase/ssr';

const PARENT_DOMAIN = '.hempin.org';
const SUPABASE_URL = process.env.SUPABASE_URL || process.env.NEXT_PUBLIC_SUPABASE_URL!;
const SUPABASE_ANON_KEY = process.env.SUPABASE_ANON_KEY || process.env.NEXT_PUBLIC_SUPABASE_ANON_KEY!;

// shared parent-domain cookies (production mode only)
function withDefaults(opts?: Partial<CookieOptions>): CookieOptions {
  return {
    domain: PARENT_DOMAIN,
    path: '/',
    httpOnly: true,
    sameSite: 'none',
    secure: true,
    ...(opts || {}),
  };
}

// read/write client (use in route handlers or server actions)
export function createServerClient() {
  const store = cookies();
  return createSsrClient(SUPABASE_URL, SUPABASE_ANON_KEY, {
    cookies: {
      get: (name) => store.get(name)?.value,
      set: (name, value, options) => store.set({ name, value, ...withDefaults(options) }),
      remove: (name, options) =>
        store.set({
          name,
          value: '',
          ...withDefaults({ ...(options || {}), expires: new Date(0) }),
        }),
    },
  });
}

// read-only client (safe for pages/layouts)
export function createServerClientReadOnly() {
  const store = cookies();
  return createSsrClient(SUPABASE_URL, SUPABASE_ANON_KEY, {
    cookies: {
      get: (name) => store.get(name)?.value,
    },
  });
}

// alias for uniform imports
export const createServerClientSupabase = createServerClient;



⸻

💻 2. src/lib/supabase/client.ts

'use client';

import { createBrowserClient } from '@supabase/ssr';

export function createClient() {
  return createBrowserClient(
    process.env.NEXT_PUBLIC_SUPABASE_URL as string,
    process.env.NEXT_PUBLIC_SUPABASE_ANON_KEY as string
  );
}

// optional aliases
export const createSupabaseBrowserClient = createClient;
export const createBrowserClientCompat = createClient;


⸻

🔒 3. src/lib/auth/requireUser.ts

import { headers } from 'next/headers';
import { redirect } from 'next/navigation';
import { createServerClientReadOnly } from '@/lib/supabase/server';

export async function requireUser(nextPath: string = '/') {
  const supabase = createServerClientReadOnly();
  const { data: { user } } = await supabase.auth.getUser();

  if (user) return user;

  const h = headers();
  const host = h.get('x-forwarded-host') || h.get('host') || '';
  const proto = h.get('x-forwarded-proto') || 'https';
  const absNext = `${proto}://${host}${nextPath.startsWith('/') ? nextPath : '/' + nextPath}`;
  redirect(`https://auth.hempin.org/login?next=${encodeURIComponent(absNext)}`);
}


⸻

🚪 4. src/app/logout/route.ts

import { redirect } from 'next/navigation';
import { createServerClientSupabase } from '@/lib/supabase/server';

export async function GET() {
  try {
    const supabase = createServerClientSupabase();
    await supabase.auth.signOut();
  } finally {
    redirect('/');
  }
}


⸻

🧠 5. src/app/api/bootstrap/route.ts

import { NextResponse } from 'next/server';
import { createServerClientSupabase } from '@/lib/supabase/server';

export async function GET() {
  try {
    const supabase = createServerClientSupabase();
    const { data: { user } } = await supabase.auth.getUser();

    const body = user
      ? { ok: true as const, signedIn: true as const, user: { id: user.id, email: user.email } }
      : { ok: true as const, signedIn: false as const, user: null };

    const res = NextResponse.json(body);
    res.headers.set('Cache-Control', 'no-store, no-cache, must-revalidate, max-age=0');
    res.headers.set('Pragma', 'no-cache');
    res.headers.set('Vary', 'Cookie');
    return res;
  } catch (e: any) {
    return NextResponse.json({ ok: false, signedIn: false, error: e?.message }, { status: 500 });
  }
}


⸻

🧱 6. src/middleware.ts

Use this for normal apps (fund, knowledge, market, etc.):

import type { NextRequest } from 'next/server';
import { NextResponse } from 'next/server';

const GUARDED = ['/pay', '/pledges', '/submit', '/me']; // adjust per app

export function middleware(req: NextRequest) {
  const { pathname } = req.nextUrl;
  const isGuarded = GUARDED.some(p => pathname === p || pathname.startsWith(p + '/'));
  if (!isGuarded) return NextResponse.next();

  const hasAccess = Boolean(req.cookies.get('sb-access-token') || req.cookies.get('sb:token'));
  if (hasAccess) return NextResponse.next();

  const login = new URL('https://auth.hempin.org/login');
  login.searchParams.set('next', req.nextUrl.toString());
  return NextResponse.redirect(login);
}

export const config = { matcher: ['/pay', '/pledges/:path*', '/submit/:path*', '/me'] };

If the new subdomain is admin-like, replace with the admin middleware from your wiki instead (the one that calls /api/bootstrap and redirects otherwise).

⸻

✅ After copying:
	1.	Add the four Supabase env vars in Netlify.
	2.	Add src/components/Navbar.tsx (use Fund’s version for a ready bootstrap call).
	3.	Deploy → hit /api/bootstrap to verify { ok:true, signedIn:false|true }.
	4.	Sign in via auth.hempin.org → subdomain shows your user automatically.
	5.	Logout → session clears across all subdomains.
