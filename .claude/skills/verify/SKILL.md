---
name: verify
description: Boots the missed-call demo with `next dev` and checks the page renders and /api/extract answers, without needing an Anthropic key.
---

# Verify the missed-call demo

1. Install (Node 24, see `engines`):

   ```bash
   npm ci
   ```

2. Start the dev server in the background:

   ```bash
   npm run dev -- -p 3160
   ```

3. Check the page (expect `<title>Missed-call demo — Vivancedata</title>`):

   ```bash
   curl -s localhost:3160 | grep -o '<title>[^<]*</title>'
   ```

4. Check the one API route. It refuses requests without a localhost `Origin` (403), so send one:

   ```bash
   curl -s -w '\n%{http_code}\n' -X POST -H 'Origin: http://localhost:3160' \
     -H 'Content-Type: application/json' -d '{"text":"hi"}' localhost:3160/api/extract
   ```

   Without `ANTHROPIC_API_KEY` in `.env.local` expect `503` and `"The demo is offline: ..."`.
   With a key expect `200` and a `{"record": {...}}` triage object (spends tokens; 10 calls per 10 minutes).

5. Stop it: Ctrl-C, or `pkill -f 'next dev -p 3160'`.

For a UI change, also run the stubbed browser flow: `npm run build && npm run test:e2e`.
