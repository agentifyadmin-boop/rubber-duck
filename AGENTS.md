<!-- BEGIN:nextjs-agent-rules -->

## This is NOT the Next.js you know

This version has breaking changes — APIs, conventions, and file structure may all differ from your training data. Read the relevant guide in `node_modules/next/dist/docs/` (resolved from this file's directory; in monorepos the `next` package may not be visible from the repo root) before writing any code. Heed deprecation notices.

This block is written and re-added by `next dev` — verify at `node_modules/next/dist/server/lib/generate-agent-files.js`. Removing it from a diff only re-creates the uncommitted change; committing it with your work keeps the tree clean.

<!-- END:nextjs-agent-rules -->


# Rubber Duck: rules for AI assistants
- Stack: Next.js App Router, TypeScript, Supabase, Vercel. No extra libraries without asking.
- Each feature lives in /features/<name>. Only edit the folder you were asked to work in.
- The AI API key and Supabase service key are used only on the server, never in the browser.
- Every database query must check that the logged-in user owns the data.
- Sessions are private by default (is_public = false).
- The duck NEVER gives the fix, it only asks questions.
- V1 only. No VS Code extension, voice, team mode or payments.
- Keep code simple and readable, with short comments explaining why.
