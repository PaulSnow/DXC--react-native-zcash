# HANDOFF — react-native-zcash

**Generated:** 2026-07-21
**Reason:** 76-fun Thelio to System76 for NVMe repair; work continues elsewhere.
**Repo path on origin machine:** /home/paul/go/src/github.com/EdgeApp/react-native-zcash
**Remote:**
- `origin` → https://github.com/PaulSnow/DXC--react-native-zcash.git (fetch/push)
- `upstream` → https://github.com/EdgeApp/react-native-zcash (fetch/push)

## 1. What this repo is

Edge's React Native native-module library wrapping the Zcash light-client SDKs
(`ZcashLightClientKit` on iOS, the Zcash Android SDK on Android) and exposing shielded
wallet operations to JavaScript. Package `react-native-zcash`, version 0.10.2.

Mechanically it is a fork — `origin` points at `PaulSnow/DXC--react-native-zcash` — but
**functionally this is a plain upstream reference checkout**. There are zero local
commits: `HEAD` sits exactly on upstream's `v0.10.2` tag commit, and the last commit is by
an upstream author (peachbits, 2025-12-09), not by Paul. The fork exists only so the
branch could be pushed somewhere writable.

## 2. Current work in flight

The tree is clean and fully pushed, and there is **no local work here at all** — not a
single commit diverges from upstream. Nothing is at risk on the failing disk.

The most recent commits are ordinary upstream maintenance: the `v0.10.2` release, a
checkpoint refresh, the `v0.10.1` release, and the merge of upstream PR #62 exposing
`proposeFulfillingPaymentURI`.

This checkout exists as **the untouched baseline for the HUSH fork**. HUSH is a Zcash
fork, and the sibling repo `react-native-hush` (at
`/home/paul/go/src/github.com/EdgeApp/react-native-hush`) was branched from this exact
commit, `ebf34c0`. Keeping this copy pinned at `v0.10.2` is what makes
`git diff ebf34c0..HEAD` in the HUSH repo a meaningful, readable answer to "what did we
actually change for HUSH?" — and it is what you rebase against when upstream Zcash moves.
Treat it as read-only reference material; do not develop in it.

Note this is the only one of the four repos with **no `node_modules/` installed** — it was
never built here, consistent with reference-only use.

## 3. State at handoff

- **Branch:** Edge-Wallet-Intergration (upstream: origin/Edge-Wallet-Intergration)
- **Uncommitted changes:** none — clean tree
- **Unpushed commits:** none — fully pushed. Also zero commits ahead of `upstream/master`.
- **Recent commits:**

```
ebf34c0 v0.10.2
fea9df9 Update checkpoints
31e0a3a v0.10.1
eebde50 Update checkpoints
017d30e Merge pull request #62 from EdgeApp/jon/propose-fulfilling-payment-uri
```

Last commit: 2025-12-09 (peachbits — upstream, not local work).

## 4. Claude setup

No Claude configuration in this repo. There is no `CLAUDE.md`, no `.claude/`, no
`.mcp.json`, and no `AGENTS.md`.

## 5. Directives and conventions

Verified against `package.json` (identical script set to the HUSH fork, which was branched
from here):

| Task | Command |
| --- | --- |
| Lint | `npm run lint` (`eslint .`) |
| Autofix | `npm run fix` |
| Build | `npm run prepare` (`husky install && rimraf lib && rollup -c && tsc`) |
| Android native build | `npm run build` (`cd android && gradle assemble ...`) |
| Kotlin format | `npm run fix-kotlin` (`ktlint --format 'android/src/**/*.kt'`) |
| Swift format | `npm run fix-swift` (`swift-format format -i ios/RNZcash.swift`) |
| Refresh checkpoints | `npm run update-checkpoints` |
| Refresh native sources | `npm run update-sources` |

- **There is no test script.** `package.json` defines no `test` target and there is no test
  directory. Do not go looking for a suite.
- **Node version:** not pinned. No `.nvmrc`, no `engines` field. Match the app repo
  (`edge-react-gui` requires Node >= 18).
- **Package manager:** `yarn.lock` is committed but the scripts are npm-style; either
  works. `.yarnrc` sets `--ignore-scripts true`. Unlike the HUSH fork, there is no
  `package-lock.json` here.
- **Lint/format:** ESLint (`.eslintrc.json`) + Prettier (`.prettierrc.json`) +
  `.editorconfig`. Husky pre-commit runs `lint-staged && npm run prepare`.
- **Build output** is `lib/`, entry point `lib/rnzcash.rn.js`. `lib/` is not present in
  this checkout because it was never built.
- **Convention for this checkout specifically:** keep it pinned. If you need to move it
  forward, `git fetch upstream && git merge --ff-only upstream/master` and note the new
  base commit in the HUSH repo — do not cherry-pick HUSH changes into it.

## 6. Resuming on another machine

1. **Clone fresh rather than copying this directory.** The origin machine has a failing
   NVMe. Nothing here is unique — every commit exists upstream — so a fresh clone is
   strictly better.
   ```
   git clone https://github.com/EdgeApp/react-native-zcash.git
   cd react-native-zcash
   git checkout ebf34c0        # v0.10.2 — the HUSH fork point
   ```
   To reproduce the exact remote layout of the origin machine instead:
   ```
   git clone https://github.com/PaulSnow/DXC--react-native-zcash.git
   cd DXC--react-native-zcash
   git remote add upstream https://github.com/EdgeApp/react-native-zcash
   git checkout Edge-Wallet-Intergration
   ```
2. **Credentials.** Both remotes are **HTTPS, not SSH**, so the deleted `~/.ssh` does not
   block you. `~/.aws` and `~/.gnupg` were deleted too — if commit signing was configured,
   `git commit` will fail until you re-import a GPG key or run
   `git config commit.gpgsign false`. Pushing needs a GitHub PAT or `gh auth login`; you
   should not need to push to this repo at all.
3. **You probably do not need to install anything.** This is reference material. Cloning
   is enough to read the code and diff it against `react-native-hush`.
4. **If you do want it building,** `node_modules/` is gitignored and was never installed
   here anyway:
   ```
   npm install
   npm run lint
   npx tsc --noEmit
   npm run prepare
   ```
   There is no test suite to run.
5. **Native build requirements** (only if you build for real):
   - **Android:** JDK 17, Android SDK + NDK, and a system `gradle` — the `build` script
     calls `gradle` directly, not a wrapper.
   - **iOS:** macOS only — Xcode + CocoaPods, consuming `ZcashLightClientKit` via
     `react-native-zcash.podspec`. Not buildable on Linux.
6. **Verify it still serves its purpose:** `git log --oneline -1` must show `ebf34c0`, and
   `git log --oneline upstream/master..HEAD` must be empty. If either is untrue, this copy
   has drifted and is no longer a valid baseline for the HUSH diff.
