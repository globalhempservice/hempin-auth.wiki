🌐 Hempin Auth Integration — v2

Shared Login Across All *.hempin.org Apps

⸻

🧭 Overview

Hempin uses a single authentication hub (auth.hempin.org) for all subdomains — fund, admin, market, knowledge, etc.
Sessions are stored in secure, parent-domain cookies (.hempin.org) so that once a user logs in anywhere, they’re recognized everywhere.


***

Key Principles


Single Auth Hub
All login/signup happens at auth.hempin.org. Subdomains never run their own auth UI.

Shared Session Cookies
Supabase session cookies live on .hempin.org → all subdomains can read them.

HttpOnly & Secure
Cookies are non-JS-accessible, SameSite=None, Secure, HttpOnly, Domain=.hempin.org.

Redirect Guards
Each subdomain uses middleware + requireUser() to redirect unauthenticated users.

Bootstrap API
Every subdomain exposes /api/bootstrap → lightweight JSON { ok, signedIn, user }.

Role System
admin.hempin.org allows only superadmin/admin roles from the account_roles table.


***

🧩 Folder Summary (per app)

Each app (e.g. fund, admin, knowledge) contains these core files:

src/lib/supabase/server.ts
Creates server-side Supabase clients with shared .hempin.org cookies.

src/lib/supabase/client.ts
Browser client for client components and uploads.

src/lib/auth/requireUser.ts
Server guard for login enforcement.

src/app/api/bootstrap/route.ts
JSON endpoint exposing session state.

src/app/logout/route.ts
Clears cookies and redirects home.

src/middleware.ts
Edge guard that checks signed-in status before serving protected routes.

src/components/Navbar.tsx
Navbar that shows Sign In / Account menu by querying /api/bootstrap.

(admin only) src/lib/auth/requireAdmin.ts
Enforces admin/superadmin access.

(admin only) src/app/not-authorized/page.tsx
Error page for unauthorized users.


***

🔐 Server-Side Client (src/lib/supabase/server.ts)

Always use production cookie mode — no localhost exceptions.

import { cookies } from 'next/headers';
import { createServerClient as createSsrClient, type CookieOptions } from '@supabase/ssr';

const PARENT_DOMAIN = '.hempin.org';
const SUPABASE_URL = process.env.SUPABASE_URL || process.env.NEXT_PUBLIC_SUPABASE_URL!;
const SUPABASE_ANON_KEY = process.env.SUPABASE_ANON_KEY || process.env.NEXT_PUBLIC_SUPABASE_ANON_KEY!;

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

export function createServerClient() {
  const store = cookies();
  return createSsrClient(SUPABASE_URL, SUPABASE_ANON_KEY, {
    cookies: {
      get: (name) => store.get(name)?.value,
      set: (name, value, options) => store.set({ name, value, ...withDefaults(options) }),
      remove: (name, options) =>
        store.set({ name, value: '', ...withDefaults({ ...(options || {}), expires: new Date(0) }) }),
    },
  });
}

export function createServerClientReadOnly() {
  const store = cookies();
  return createSsrClient(SUPABASE_URL, SUPABASE_ANON_KEY, {
    cookies: { get: (name) => store.get(name)?.value },
  });
}

export const createServerClientSupabase = createServerClient;


***

🧠 Auth Guards

requireUser() — all subdomains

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


requireAdmin() — admin only

import { redirect } from 'next/navigation';
import { createServerClientReadOnly } from '@/lib/supabase/server';
import { requireUser } from './requireUser';

export async function requireAdmin() {
  const user = await requireUser('/');
  const supa = createServerClientReadOnly();

  const { data, error } = await supa
    .from('account_roles')
    .select('role, scope')
    .eq('auth_user_id', user.id)
    .in('role', ['admin', 'superadmin'])
    .eq('scope', 'global')
    .maybeSingle();

  if (error || !data) redirect('/not-authorized');
  return user;
}


🧩 Middleware Template

For normal apps (e.g. Fund, Knowledge, Market)

// src/middleware.ts
import type { NextRequest } from 'next/server';
import { NextResponse } from 'next/server';

const GUARDED = ['/pay', '/pledges', '/submit', '/me']; // edit per app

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

For admin

// src/middleware.ts (admin)
import type { NextRequest } from 'next/server';
import { NextResponse } from 'next/server';

export async function middleware(req: NextRequest) {
  const { pathname } = req.nextUrl;
  const isPublic =
    pathname.startsWith('/api/') ||
    pathname === '/manifest.webmanifest' ||
    pathname === '/sw.js' ||
    pathname === '/admin-icon.svg' ||
    pathname === '/logout';
  if (isPublic) return NextResponse.next();

  let signedIn = false;
  try {
    const res = await fetch(new URL('/api/bootstrap', req.nextUrl.origin), {
      headers: { cookie: req.headers.get('cookie') || '' },
      cache: 'no-store',
    });
    const json = await res.json();
    signedIn = Boolean(json?.ok && json?.signedIn);
  } catch {}

  if (signedIn) return NextResponse.next();

  const login = new URL('https://auth.hempin.org/login');
  login.searchParams.set('next', req.nextUrl.toString());
  return NextResponse.redirect(login);
}

export const config = { matcher: ['/((?!_next/static|_next/image|favicon.ico).*)'] };

🔄 Bootstrap Endpoint

import { NextResponse } from 'next/server';
import { createServerClientSupabase } from '@/lib/supabase/server';

export async function GET() {
  try {
    const supabase = createServerClientSupabase();
    const { data: { user } } = await supabase.auth.getUser();
    const body = user
      ? { ok: true, signedIn: true, user: { id: user.id, email: user.email } }
      : { ok: true, signedIn: false, user: null };

    const res = NextResponse.json(body);
    res.headers.set('Cache-Control', 'no-store, no-cache, must-revalidate, max-age=0');
    res.headers.set('Pragma', 'no-cache');
    res.headers.set('Vary', 'Cookie');
    return res;
  } catch (e: any) {
    return NextResponse.json({ ok: false, signedIn: false, error: e?.message }, { status: 500 });
  }
}

🚪 Logout Endpoint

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

🧭 Navbar Integration

Every subdomain includes a Navbar component that fetches /api/bootstrap (no cache, include credentials).
This enables cross-app sign-in sync.

useEffect(() => {
  (async () => {
    try {
      const res = await fetch('/api/bootstrap', { cache: 'no-store', credentials: 'include' });
      setBoot(await res.json());
    } catch {
      setBoot({ ok: true, signedIn: false, user: null });
    }
  })();
}, []);

When boot.ok && boot.signedIn, show “Account / Logout”.
Else show Sign in → https://auth.hempin.org/login?next=${currentURL}.


🧾 Database Tables


account_roles


Column
Type
Description

auth_user_id
uuid
FK → auth.users.id

role
text
“admin”, “superadmin”, “editor”, etc.

scope
text
Usually "global"

created_at
timestamptz
Default now()


RLS Policies
	•	roles_select – allows reading if own or global admin.
	•	roles_admin_write – allows admins to write.
	•	read_own_roles – allows authenticated users to read own row.
✅ RLS enabled, FORCE_RLS false.

⸻

🧰 Quick Setup Checklist (for new subdomain)
	1.	Add environment variables in Netlify:

NEXT_PUBLIC_SUPABASE_URL
NEXT_PUBLIC_SUPABASE_ANON_KEY
SUPABASE_URL
SUPABASE_SERVICE_ROLE_KEY

2.	Copy server.ts, client.ts, requireUser.ts, and middleware.ts from fund.
	3.	Add /api/bootstrap and /logout routes.
	4.	Integrate Navbar fetching /api/bootstrap.
	5.	Verify login flow:
	•	Visit subdomain in incognito → “Sign in”
	•	Complete login at auth.hempin.org → redirected back
	•	Refresh → Navbar shows account menu

⸻

🧙‍♂️ Admin-Only Logic
	•	requireAdmin() enforces global admin access.
	•	/not-authorized provides friendly fallback page.
	•	Debug route /api/debug/roles shows {user, roles} for verification.
	•	All other apps can use requireUser() only.

⸻

✅ Health Check Commands

To verify a new subdomain:

# 1. Auth check
curl -I https://<subdomain>.hempin.org/api/bootstrap

# 2. Role check (admin only)
curl -I https://admin.hempin.org/api/debug/roles



***

✅ Developer Checklist (per subdomain)

0) Prereqs
	•	Netlify env set on the site:
NEXT_PUBLIC_SUPABASE_URL, NEXT_PUBLIC_SUPABASE_ANON_KEY, SUPABASE_URL, SUPABASE_SERVICE_ROLE_KEY
	•	Files present:
src/lib/supabase/{server.ts,client.ts}, src/lib/auth/requireUser.ts, src/app/api/bootstrap/route.ts, src/app/logout/route.ts, src/middleware.ts, src/components/Navbar.tsx
(Admin only) also src/lib/auth/requireAdmin.ts, src/app/not-authorized/page.tsx.

⸻

1) Bootstrap/API health

# Expect: HTTP/200 and JSON: { ok: true, signedIn: false|true, user: ... }
curl -sS https://<subdomain>.hempin.org/api/bootstrap | jq

If 500: check env vars and Supabase URL/key.
If signedIn is always false: cookie domain config in server.ts must be .hempin.org; ensure auth app sets cookies on parent domain too.

⸻

2) Browser login flow (incognito)
	1.	Visit https://<subdomain>.hempin.org → Navbar shows “Sign in”.
	2.	Click → redirected to https://auth.hempin.org/login?next=<abs return url>.
	3.	Complete login → redirected back to <subdomain>… and Navbar shows your email.
	4.	Open another subdomain in a new tab (no login) → should already be signed in.

If not signed in on second subdomain:
	•	Verify cookies are set for .hempin.org (not a specific subdomain).
	•	In both apps’ server.ts, cookies must be domain: '.hempin.org', sameSite: 'none', secure: true, httpOnly: true.

⸻

3) Middleware guard
	•	Normal apps (fund, knowledge, etc.): Only guard interactive paths (e.g., /pay, /pledges, /submit, /me).
	•	Admin: guard everything except /api/*, assets, /logout.

Quick check:

# Protected page should 302 → auth.hempin.org when you're signed out
curl -I https://<subdomain>.hempin.org/<guarded-path>

# Unprotected home should 200
curl -I https://<subdomain>.hempin.org/


⸻

4) Navbar bootstrap
	•	Navbar must call /api/bootstrap with cache: 'no-store' and credentials: 'include'.
	•	Expect “Sign in” when signed out, and menu with your email when signed in.

If it flickers/wrong state: ensure no-store and Vary: Cookie are set in the response.

⸻

5) Logout

# Should clear parent-domain cookies and 302 to app home
curl -I https://<subdomain>.hempin.org/logout

Then reload the app → you should be signed out (or immediately redirected to auth if you hit a guarded path).

⸻

6) Admin-only — role enforcement

Data model: public.account_roles(auth_user_id uuid, role text, scope text, created_at timestamptz)

6.1 Verify RLS + policies

Run in Supabase SQL editor:

select
  policyname, roles, cmd, qual, with_check
from pg_policies
where schemaname = 'public' and tablename = 'account_roles'
order by policyname;

select relrowsecurity as rls_enabled, relforcerowsecurity as force_rls
from pg_class where relname = 'account_roles';

select
  policyname, roles, cmd, qual, with_check
from pg_policies
where schemaname = 'public' and tablename = 'account_roles'
order by policyname;

select relrowsecurity as rls_enabled, relforcerowsecurity as force_rls
from pg_class where relname = 'account_roles';

Expected:
	•	Policies include: roles_select, roles_admin_write, read_own_roles (names may vary; logic must permit own read, and global admin read/write).
	•	rls_enabled = true, force_rls = false.

6.2 Seed an admin

-- Replace with the real auth.users.id (uuid)
insert into public.account_roles (auth_user_id, role, scope)
values ('<AUTH_USER_UUID>', 'superadmin', 'global');

6.3 Debug route

Admin app ships /api/debug/roles:

curl -sS https://admin.hempin.org/api/debug/roles | jq
# Expect: { ok: true, user: "<uuid>", roles: [ { role, scope }, ... ], error: null }

6.4 Page guard

Any admin page using requireAdmin() should let superadmin in, and redirect others to /not-authorized.

⸻

7) Common pitfalls (fast fixes)
	•	Endless redirect to auth:
Middleware blocks /api/bootstrap. Ensure middleware skips /api/*.
	•	403 in server logs on bootstrap:
You’re reading auth.getUser() with a client that writes cookies in a Server Component — use the read-only server client in pages/layouts.
	•	“infinite recursion detected in policy” on account_roles:
A policy reads account_roles in its own USING/WITH CHECK in a way that loops.
Keep checks limited: compare auth.uid() to row’s auth_user_id and/or use an exists on a different alias with a terminating condition (global scope).
	•	Stuck signed-out across subdomains:
Cookie domain must be .hempin.org; ensure sameSite: 'none', secure: true, httpOnly: true everywhere.
Auth hub must also set cookies on .hempin.org.

⸻

8) New subdomain quick-start (copy/paste)
	1.	Copy from fund:
	•	src/lib/supabase/server.ts (with parent-domain cookies)
	•	src/lib/supabase/client.ts
	•	src/lib/auth/requireUser.ts
	•	src/app/api/bootstrap/route.ts
	•	src/app/logout/route.ts
	•	src/middleware.ts (customize GUARDED paths)
	•	src/components/Navbar.tsx (bootstrap call + sign-in link)
	2.	Add Netlify env vars.
	3.	Deploy → run checks #1–#5.
	4.	(If admin-like) add requireAdmin.ts, /not-authorized, role seed, and checks #6.1–#6.4.

⸻

9) One-command audit (human-friendly)
	•	Signed-in state: open https://<subdomain>.hempin.org/api/bootstrap
	•	Admin roles: open https://admin.hempin.org/api/debug/roles
	•	Guard works: visit a protected path while signed out → should redirect to auth
	•	Cross-domain: sign in on one app, open another in a new tab → should be signed in
	•	Logout: visit /logout, reload → you’re signed out

⸻