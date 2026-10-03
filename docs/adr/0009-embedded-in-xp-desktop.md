# The portfolio as an embedded child of the XP desktop

ADR 0004 covers the portfolio as an iframe **parent**: the embedded Projects allowlist the
portfolio origin with `frame-ancestors`. The portfolio is now also an iframe **child**: the
owner's Windows XP desktop site (a separate repo and deploy) shows it inside its Internet
Explorer window as an allowlisted cross-origin iframe. That site admits the frame only after
verifying that the portfolio's deploy deliberately allows the desktop origin.

Before this decision the portfolio sent neither `X-Frame-Options` nor
`Content-Security-Policy`, so any site could frame it (clickjacking surface, and no way for the
embedding site to verify a deliberate allowance).

## Decision

Every response sends exactly one framing policy, set in `public/_headers` under `/*`:

```text
Content-Security-Policy: frame-ancestors 'self' https://xp.salvarecuero.dev http://localhost:5173 http://localhost:4173 http://127.0.0.1:4173
```

| Ancestor                      | Why                                                                    |
| ----------------------------- | ---------------------------------------------------------------------- |
| `'self'`                      | The portfolio may frame its own pages (same-origin previews, tooling). |
| `https://xp.salvarecuero.dev` | The XP desktop production origin.                                      |
| `http://localhost:5173`       | The XP desktop Vite dev server.                                        |
| `http://localhost:4173`       | The XP desktop Vite preview, when reached as `localhost`.              |
| `http://127.0.0.1:4173`       | The XP desktop Vite preview, which binds `127.0.0.1`.                  |

- **One mechanism.** `frame-ancestors` only; no `X-Frame-Options`, matching ADR 0004. XFO cannot
  express a cross-origin allowlist, and sending both lets the stricter, legacy header win.
- **Only `frame-ancestors`.** No other CSP directive is set. A full CSP (script/style/connect
  sources) is a separate decision with its own breakage risk and is out of scope here.
- **Exact origins, never `*` or a scheme wildcard.** Localhost entries mirror ADR 0004's
  treatment of parent dev origins: explicit `http://localhost:<port>` (and the `127.0.0.1`
  preview bind), not a blanket `http://localhost:*`. They only matter to a browser running a
  local dev server, so they do not widen the production surface.
- **Placement under `/*`.** A Cloudflare Pages splat also matches `/`, so the header reaches the
  home page, `/projects/<slug>/`, the 404 page and the agent-facing markdown. Non-document
  responses (assets) ignore `frame-ancestors`, so carrying it there is harmless. It must stay
  the only `Content-Security-Policy` rule in the file: Pages joins a header set by several
  matching rules with a comma, producing a combined value instead of one policy.

## No postMessage contract from the portfolio side

The XP desktop treats the portfolio as an opaque, sandboxed iframe with an "Open in new tab"
fallback. The portfolio sends no readiness handshake and listens for no messages from it; it
needs no code change beyond the header. If a handshake is ever required, it is a new decision
modeled on ADR 0004's `v: 1` protocol (explicit `targetOrigin`, `event.origin` validation).

## Adding or removing an ancestor

1. Edit the single `Content-Security-Policy` line in the `/*` block of `public/_headers`.
2. Update the allowlist in `tests/headers-caching.test.ts` and the table above.
3. After the deploy, verify with `curl -sI https://salvarecuero.dev/` that the header appears
   exactly once with the new value, and that no `X-Frame-Options` is present.

## Guarding tests

`tests/headers-caching.test.ts` asserts that `public/_headers` has exactly one
`Content-Security-Policy` line, located in the `/*` block, whose value is exactly the
`frame-ancestors` allowlist above, and that no rule sets `X-Frame-Options`.

## Consequences

- The portfolio can no longer be framed by arbitrary sites; only the listed ancestors may.
- Moving the XP desktop to another origin, or adding another embedding site, requires editing
  the allowlist (one line) and redeploying the portfolio.
