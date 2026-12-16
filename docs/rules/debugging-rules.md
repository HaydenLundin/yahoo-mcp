# Debugging rules

Known behaviours that look like bugs but are not, and where to look first.

## Cloudflare

- A freshly registered workers.dev subdomain returns an opaque `internal error; reference=...` for every path for a minute or two. Wait, then retry, before touching code.
- Local workerd (`wrangler dev`) used to log `Uncaught TypeError: Cannot read properties of undefined (reading 'emit')` from `node-internal:internal_process` after IMAP sessions, triggered by a MaxListeners warning in the socket shim. Responses were unaffected and it did not happen on the edge. Expected to be gone: the warning that triggered it went away with the cloudflare/workerd#7310 fix, and neither message appeared on the pinned workerd 1.20261006.1 (spike `/rawpipe` and `/run`, 2026-12-16). `process.emitWarning` itself was not retested, so a different warning could still raise it locally; if it comes back, look for the warning logged just before it.
- **The 16 KB stall (solved, then re-diagnosed).** Symptom: a single IMAP response line or literal over ~16 KB never finished arriving, `socketTimeout` fired, imapflow `search()` returned `false`. Cause: imapflow 2.0.0's `ImapStream` cleared its `processingInput` guard in a `.finally()` a few microtasks after the loop found its queue empty; on workerd the next chunk lands in that gap, is queued, and is never processed (postalsys/imapflow#408, fixed in 2.1.0). With `COMPRESS=DEFLATE` on, the inflater emits several 16 KiB chunks per socket read, which is exactly that timing, so compressible responses stalled and envelope fetches mostly did not. The first write-up blamed workerd's `node:zlib`; a standalone inflate test in `spike/zlib-lab/` (run with `workerd test`) showed the inflater is fine. Fixed for real by upgrading to imapflow 2.2.8, now 2.2.10 (2026-10-07); compression is back at the library default and the spike `/run` probe plus the full e2e pass with it on. If large responses ever stall again, suspect imapflow's input loop or a new runtime ordering change, not zlib, and run `spike/zlib-lab` before blaming the inflater.
- imapflow `download()` on Workers sometimes ends after its first chunk, still on 2.2.10 (postalsys/imapflow#426; the 74fad57 fix covered a different case). Protocol trace: Yahoo answers a continuation window such as `BODY.PEEK[2]<65536.65536>` with `""` and `OK`, and imapflow treats the empty chunk as the end. Seen only through `download()`; our own `fetchOne` window loop (`downloadText`) was complete in 20 of 20 runs, local and edge, with and without `EMAILID` (that lead was tested 2026-10-09 and ruled out). Yahoo's BODYSTRUCTURE part sizes matched the fetched bytes exactly in 6 of 6 parts, so a size-based completeness check is reliable here (`spike /ranged` reports `declared_size`). The tools never call `download()`, but `downloadText` would also stop on an empty window, so a cut-off body report starts here. Repro: spike `GET /download?uid=&part=&chunk=`. Follow-up comment drafted in `docs/upstream/imapflow-download-truncation.md`. Hardened 2026-10-09: `downloadText` carries the declared part size, asks once more for a window that comes back short of it, then fails with `IMAP_FETCH_INCOMPLETE` instead of returning a cut body.
- Two more workerd quirks seen along the way, both harmless to us: the socket idle timer was re-armed per data chunk (a `MaxListeners` warning and a burst of timeout events; cloudflare/workerd#7310), and locally `process.emitWarning` threw `reading 'emit'` on that warning path. #7310 was fixed by cloudflare/workerd#7339, first released in workerd 1.20260916.1, and the pinned workerd 1.20261006.1 includes it. Checked 2026-12-16 on the pinned version: spike `/rawpipe?timeout=20000` ended with one `timeout` listener after a 70 KB response in 34 chunks (44 before the fix), and `wrangler dev` logged neither message.
- `wrangler dev --remote` uploads `.dev.vars` as preview secrets. `wrangler deploy` does not; production secrets come only from `wrangler secret put`.
- pnpm 10 skips postinstall scripts. If `wrangler dev` cannot find workerd, check `pnpm.onlyBuiltDependencies` in `package.json` and run `pnpm install` again.
- Wrangler's OAuth token expires hourly and refreshes on the next command. A one-off `Authentication error [code: 10000]` on the first API call after a pause is that refresh racing; rerun the command.
- `wrangler d1 migrations apply` and `wrangler kv namespace create` prompt interactively; in scripts they fall back to safe defaults and print `Using fallback value in non-interactive context`.

## Yahoo IMAP

- Yahoo rate-limits IMAP logins per account: `AUTHENTICATE Rate limit hit.` with response code `LIMIT`, surfaced as `IMAP_RATE_LIMITED`. Every tool call is one login, and so is every health probe against the spike Worker. Six tool calls issued in parallel by one client tripped it (2026-10-12); batches of three or four did not. Stop dev servers you are not reading, do not loop `pnpm e2e`, and wait several minutes after a `LIMIT`. The app password is not the problem.
- Failed logins are slow (about 5 s). Successful connect plus login is about 1.7 s on the edge. If every call is slow, check credentials first.
- Folder names: `Sent`, `Draft` (singular), `Trash`, `Archive`, `Bulk` (junk). Special-use flags are correct; names are not to be trusted.
- Yahoo does not keep the `\Draft` message flag on a draft we APPEND with it (seen live 2026-10-12: a fresh create_draft fetched back without the flag). Never make a tool depend on `\Draft`; the Drafts folder is the only reliable signal.
- Yahoo exposes at most the newest 10,000 messages of a folder over IMAP. `EXISTS`, `STATUS MESSAGES`, and `UID SEARCH ALL` all report 10000 on a larger INBOX while `UIDNEXT` keeps growing. `search_messages.total` therefore means "matches among the newest 10,000".
- Yahoo has no ESEARCH, so `RETURN (PARTIAL ...)` is impossible; imapflow emulates COUNT/MIN/MAX client-side from the full uid list. Paging is done in the Worker: search returns all uids (about 70 KB for 10,000), then fetch only the page.
- Capability `MESSAGELIMIT=1000`: fetch ranges are capped at 1000 messages per command. Pages are at most 50, so this never triggers.
- imapflow `search()` returns `false` instead of throwing when the server rejects the command, and only its logger sees why. Set `IMAP_DEBUG=true` in `.dev.vars` to forward those entries, summarised, to the Worker log.
- Capability `UIDONLY` is advertised; the code is UID-based already, so nothing to do, but do not introduce sequence numbers.
- A `STARTTLS` upgrade cannot work on Workers (the runtime cannot upgrade an existing socket). Always implicit TLS on 993 and 465.

## Cloudflare Access on /authorize

- The 403 page on `/authorize` prints the rejection reason, the token's `iss`/`aud`, and what the server expects. Only Access-authenticated visitors see it. The **Token claims** line is the truth; the secrets must match it.
- A 403 saying "this identity is not the operator" after a successful Access sign-in means the signed-in email differs from `OPERATOR_EMAIL`; fix the secret or the policy, not the code.
- `ACCESS_TEAM_DOMAIN` is the bare hostname from `iss` without `https://` (for example `hrl01.cloudflareaccess.com`). `ACCESS_AUD` is the `aud` value verbatim.
- "no applicable key found in the JSON Web Key Set" means the team-domain secret points at a different (but existing) Access domain. "Expected 200 OK from the JSON Web Key Set HTTP response" means it points at a domain that does not exist. `unexpected "aud" claim value` means `ACCESS_AUD` is wrong.
- The Access login page header shows the organization's display name (an auto-generated one like `throbbing-block-4f73`), which is not the team domain. The team domain is the host in the login URL and the only one serving `/cdn-cgi/access/certs`.
- Secrets take effect on the next request; no redeploy. The Access cookie from a failed attempt stays valid, so just retry `/mcp` Authenticate.

## OAuth and MCP

- `401` from `/mcp` with a `WWW-Authenticate` header is correct for unauthenticated calls; that is how clients discover the authorization server.
- Server-side clients send no `Origin`. If a client gets `403 Origin not allowed`, it is browser-based; add its origin to `ALLOWED_ORIGINS`.
- The consent POST is rejected with 403 when `Sec-Fetch-Site` is not same-origin. Tools that replay the form must send `Origin` or `Sec-Fetch-Site` like a browser would; see `scripts/e2e-oauth.mjs`.
- `pnpm e2e` is the fastest way to localise a problem: it prints which of the nine steps failed and the server's response body.
- `SMTP_OUTCOME_UNKNOWN` means the connection dropped after the whole message went out and before Yahoo's reply. Check the Sent folder or ask the recipient before resending; the tool does not retry on its own.
- Audit rows arriving with an empty `detail` after a deploy usually mean migration 0002 was not applied; run `pnpm db:migrate:remote`. The insert is inside a try, so a missing column loses rows silently rather than failing the tool.
