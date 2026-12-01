# Math Lab — Parent dashboard extension

This package preserves the original static site assets and adds a parent/student panel in `index.html`.

## Supabase resources already provisioned

Project URL: `https://fzgnnwcfgwrkwwapuxio.supabase.co`
Edge Function: `mathlab-parent` (`POST /functions/v1/mathlab-parent`)

Tables:
- `public.student_accounts`: student identity, grade, SHA-256 hash of parent code and student sync token.
- `public.student_progress`: per-lesson completion and optional score/answer statistics.

Both tables have RLS enabled. Direct `anon` and `authenticated` table grants are revoked; browser requests go through the Edge Function. The Edge Function uses the server-side Supabase service-role environment and does not expose that key to the browser.

Supported Edge Function actions:
- `register_student`: `{ action, name, grade }` → returns student token and one-time parent code.
- `sync_progress`: `{ action, student_token, progress: [...] }`.
- `parent_report`: `{ action, parent_code }`.

## Current data limitation

The original bundle only stores completed lesson IDs in `localStorage` (`mathLabProgressV1`). It does not expose structured attempts, correct/incorrect answers, or scores. The extension therefore synchronizes completion status only. Accurate weak-topic detection and embedded lesson-specific video recommendations require instrumenting the original exercise logic to capture those metrics and selecting/maintaining verified video IDs; these are not represented as completed in this package.

## Deploy

Upload the contents of this ZIP to the static host, keeping the `assets/` directory beside `index.html`. The Supabase Edge Function is already deployed to the project above.
