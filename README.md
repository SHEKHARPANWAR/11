# Syrma SGS Equipment Management System — Fixed & Ready to Deploy

## What to do

1. Put `index.html` and `app.js` in your GitHub repo's root (replace your existing copies).
2. Commit and push.
3. In GitHub: **Settings → Pages → Source** → branch `main`, folder `/ (root)` → Save.
4. Visit your Pages URL after ~1–2 minutes.
5. **Run the database setup once** before first use: open the "Supabase SQL Schema Setup" modal in the app to get the exact SQL. Paste it into your Supabase project's **SQL Editor** and click **Run**. This creates the `equipment` table, the `app_users` table, and a public `documents` storage bucket.

Your Supabase project (`oqjotrbrwjqwdevicmec`) and publishable key are already wired into `app.js` — nothing to configure.

## What was actually wrong (and is now fixed)

Your login screen wasn't working because two functions the HTML expected — `handleLoginSubmit` and `handleRegisterSubmit` — didn't exist in `app.js`. The forms called them on submit and got a `ReferenceError`, silently doing nothing. Separately, the login screen itself was never shown — there was no code telling it to appear when nobody was logged in, so the app always opened straight into the workspace as an unauthenticated "Guest."

Fixed:
- **`handleLoginSubmit`** — added. Checks email + password against your registered users, blocks disabled accounts and wrong passwords.
- **`handleRegisterSubmit`** — added. Creates a new account (enforcing your existing 2-admin cap), logs the new user straight in, and syncs to Supabase in the background.
- **Login screen visibility** — `updateAuthUI()` now shows the sign-in card when logged out and the workspace when logged in (previously did neither).
- **Logout** — there was no way to sign out at all. Clicking your avatar in the top-right now prompts to sign out.
- **Demo account** — your own login screen advertises `shreyasahu0167@gmail.com` / `password123` as a working demo login. That account is now actually seeded on first load so it works as promised.
- **Supabase import** — was a bare package import (`@supabase/supabase-js`), which only works through a bundler like Vite. Switched to a CDN import so it runs directly in any browser with zero build step, which is required for GitHub Pages.

## Try it

Open the deployed site and sign in with:
- **Email:** `shreyasahu0167@gmail.com`
- **Password:** `password123`

Or click "Admin Sign Up" to register your own account.

## Worth knowing

- **Accounts are stored in `localStorage` first, Supabase second.** Login works instantly using the browser's local copy; saving to the `app_users` table happens in the background and is "best-effort" — if that table doesn't exist yet (you haven't run the SQL), the app still works using local storage alone, it just won't sync across devices.
- **Passwords are stored in plain text** in both `localStorage` and the `app_users` table — this matches the app's original design, but it's not how you'd want to handle real passwords in a production system with sensitive data. If this matters for your use case, real password hashing (or switching to Supabase Auth properly) would be a meaningful follow-up.
- **File attachments are stored as base64 JSON** in the `equipment.documents` column — fine for a moderate number of small files, but will bloat your database if people attach many large PDFs.
