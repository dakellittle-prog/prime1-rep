# Prime1 rep portal page + server bundles

- `rep.html`: the rep portal page, shown inside prime1.ai/rep-portal. No data or passwords in it; the Supabase server checks every rep link.
- `server/`: built code Supabase builds the client-api and rep-api functions from. No secrets (those live in Supabase secrets).
