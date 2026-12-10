# AGENTS.md

## What this is
A **public** repository: a Node installer that puts a guard hook, deny rules, pinned third-party skills and optional overlays
into a Claude Code folder (`~/.claude`, `$CLAUDE_CONFIG_DIR` or `--home <dir>`), and can uninstall them.

## Layout
- `install.mjs`: the installer. `sources.lock.json`: third-party sources pinned to full commit SHAs.
- `config/`: default `CLAUDE.md`, `settings.fragment.json`, `hooks/guard.js`.
- `profiles/sebas/`: published overlay. `examples/overlay/`: overlay template.
- `test/`: installer, guard hook and privacy tests. `docs/`: `CUSTOMIZING.md`, `REFERENCE.md`.
- `.github/workflows/ci.yml`: `npm test` on Linux, macOS and Windows with Node 18, 20, 22.

## Checks (from `package.json` and docs; not run when writing this file)
- `npm test` (`node --test`). No dependencies to install.
- `node install.mjs --dry-run --home <throwaway dir>`: changes nothing in the Claude folder, but fetches the sources into a
  temp cache (needs network and git).

## Commands that change the machine: do not run unless the owner asks
- `node install.mjs` / `npm run install:config`: writes to the real Claude folder, including hooks and `settings.json`.
- `node install.mjs --uninstall` / `npm run uninstall`; any run with `--retire` (moves skills).
- For a manual trial always pass `--home <throwaway dir>`. Check `CLAUDE_CONFIG_OVERLAY`: if set, it applies by default
  (`--no-overlay` ignores it).

## Conventions
- Plain Node ESM, Node 18+, no dependencies; keep `install.mjs` readable top to bottom. LF line endings.
- The installer must never touch what it did not create and must stay idempotent and reversible. Every fix or new written
  file or setting needs a test (install, second run, uninstall).
- Changing a pin: review the upstream diff (hooks, scripts, network), update `commit` and `reviewed`, say what you checked.
- Guard rules that are preferences go behind a config flag, off by default.
- Keep `CHANGELOG.md` (Keep a Changelog, SemVer) current. CI actions are pinned by SHA.
- English; short imperative commit subjects. Commit and push only when asked, with the configured git identity and no
  `Co-Authored-By` or other trailers.

## Do not
- This repository is public: no personal data, e-mail addresses, local paths, tokens, private project names or notes on
  where secrets are kept. Private content belongs in a private overlay.
- Do not print, copy or commit `.privacy-terms` or `.project-names` (untracked on purpose).
- Do not vendor third-party skill content: licences differ, it is fetched at install time.
- Do not weaken the guard hook, the deny rules, the pin verification or the privacy tests to make something pass.
- Do not claim more in docs than the code does (the hook is a guardrail, not a security boundary).
