# AGENTS.md — chat-export-dashboard

Guidance for AI agents and humans working in this repo. Human detail: [CONTRIBUTING.md](./CONTRIBUTING.md). Sibling repos: `chat-export-extension`, `chat-export-server` (embeds build under `dashboard/public/`).

## Branch policy (hard)

```
origin/test
  └─ feature/<name>  or  fix/<name>          ← product
        └─ test/<name>  or  <feature>-tests  ← tests for THAT change
              → merge tests into feature/fix
              → merge feature/fix into long-lived test
              → release: test → main + version tag
```

### If you want to test a feature

1. Use the existing **feature** / **fix** branch (product).
2. **Create a tests branch from it** (`test/<name>` or `<feature>-tests`).
3. Put i18n / legal / UI contract cases on the tests branch.
4. Merge tests → feature/fix, then feature/fix → long-lived **`test`**.
5. Never open ordinary feature PRs against `main`.
6. **Cleanup:** delete short-lived `feature/*`, `fix/*`, `test/<name>` / `*-tests` after merge into long-lived `test` (local + remote). After release, delete leftovers that already landed. **Keep** long-lived `test`, `main`, and version tags.

### Commits / co-authors (Chat Export only)

**Allowed:** `Co-authored-by:` for the **AI agent** that did the work.

```
Co-authored-by: Cursor Agent <cursoragent@cursor.com>
```

Do not invent fake human co-authors. Outside Chat Export repos, co-author trailers stay forbidden.

## How to do a feature

1. Branch `feature/<name>` or `fix/<name>` from long-lived `test`.
2. Implement UI change on that branch.
3. To validate: branch **tests** off the feature/fix branch; ensure EN/RU key parity + legal strings when touched; merge back.
4. Locales: update **both** `static/locales/en.json` and `ru.json` with identical key sets; update `src/i18n/fallback.ts` when offline/fallback must work.
5. Run `npm test` and `npm run build`. Open PR **into long-lived `test`**.
6. On release paths: rsync `public/` into `chat-export-server/dashboard/public/` and commit there as needed.

```bash
npm run build
rsync -a --delete public/ ../chat-export-server/dashboard/public/
```

Do not rewrite ToS/SKU legal copy in drive-by PRs — follow extension `LEGAL.md` / wiki when touching consent-related strings.

## Adversarial testing (break it, without fanaticism)

Dashboard CI is thinner than extension/server; still treat locales and legal keys as contract surface — on a **tests branch rooted in the feature/fix branch**:

- Missing or renamed i18n keys (EN/RU drift)
- `legal*` string regressions when present
- Broken `base: '/dashboard/'` asset paths after build
- Theme/skin regressions that hide primary actions

Keep `npm test` fast and deterministic. No multi-minute fuzz in default CI.

## Commands

```bash
npm ci
npm run dev           # Vite :5173, proxies /dashboard/api
npm test              # i18n parity (+ legal when applicable)
npm run build
npm run preview
```

CI (`.github/workflows/ci.yml`) on **`test`** and **`main`**: `npm ci`, `npm test`, `npm run build`, `npm audit --audit-level=high`.

## Failed CI / MR review

Four-part report before patches: **What broke** / **Why it broke** (cited) / **Impact** / **Fix direction**.

## Workspace rules (Cursor maintainer tree)

- `.cursor/rules/chat-export-test-branch-adversarial.mdc`
- `.cursor/rules/chat-export-mr-review-after-tests.mdc`
- `.cursor/rules/no-git-coauthors.mdc` (agent Co-authored-by **only** in Chat Export)
