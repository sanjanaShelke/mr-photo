# Mr. Photo – Android-first Flutter app foundation

This is real Flutter source code with a Supabase email/password authentication integration path. It is **not yet a deployed or release-ready app** because no cloud project is connected and the private gallery/payment backend is not implemented.

## Run locally
1. Install Flutter SDK and Android Studio.
2. From this folder run `flutter pub get`.
3. For UI inspection before connecting a backend: `flutter run`.
4. After creating your own Supabase project, run:
   `flutter run --dart-define=SUPABASE_URL=https://YOUR_PROJECT.supabase.co --dart-define=SUPABASE_ANON_KEY=YOUR_PUBLIC_ANON_KEY`

Use only the public anon/publishable key in the mobile app. Never put a service-role key, payment secret, password, or OTP in the app or chat.

## Implemented in this iteration
- Flutter Android/iOS shared codebase.
- Supabase initialization from build-time configuration.
- Email/password sign-in and photographer account registration calls.
- Existing dashboard and gallery-management prototype screens.

## Still required before real customers can use it
- Deploy and test database schema and row-level security.
- Photographer/client roles and invitation-based private gallery access.
- Private object storage with original-byte upload/download (no compression/transcoding).
- Server-side signed download authorization.
- Server-side UPI payment order creation, webhook/signature verification, idempotency, refunds and unlock records.
- Real gallery CRUD, media upload progress/retry, tests, security review and Android/iOS release signing.

Payment success must never be trusted from the phone alone. The server must verify the payment provider's signed callback before granting downloads.


## Download module added (v0.3)
- Client download screen with progress and explicit success/failure message.
- Saves original response bytes to app documents without image resizing/compression or video transcoding.
- Uses a temporary partial file and only renames it after a non-empty download succeeds.
- Requires a short-lived HTTPS signed URL from a trusted backend.

**Not connected yet:** server validation of the private gallery link, free-versus-paid access, payment verification, and signed URL issuance. This is source code for the download client module, not proof of a deployed end-to-end download system.


## Commission ledger milestone (v0.4)
- Added `supabase/commission_ledger_migration.sql`.
- Posts ₹1 (100 paise) per purchased photo only when a verified order transitions to `paid`.
- Uses a unique order constraint to avoid duplicate credits on webhook retries.
- Exposes an owner-scoped read-only balance view.
- Owner UUID must be configured manually in Supabase SQL Editor.

This is database source, not a live payment integration. A trusted payment webhook/Edge Function still needs to verify provider signatures and update order status. No Supabase project has been connected yet.


## v0.9 account profile bootstrap
See `README_V0_9_PROFILE_HI.md` and run `supabase/v0_9_photographer_profile_bootstrap.sql` after the base schema.
