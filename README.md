# skills

Reusable [Claude Code skills](https://docs.claude.com/en/docs/claude-code/skills).
Each top-level folder is one skill (`<skill-name>/SKILL.md`).

## Usage

### Add one skill

```sh
# macOS / Linux
ln -s "$PWD/tauri-macos" ~/.claude/skills/tauri-macos
```

```powershell
# Windows PowerShell - needs Developer Mode or an elevated shell
New-Item -ItemType SymbolicLink -Path "$HOME\.claude\skills\tauri-macos" -Target "$PWD\tauri-macos"
```

```cmd
:: Windows - junction, no privileges needed
mklink /J "%USERPROFILE%\.claude\skills\tauri-macos" "%CD%\tauri-macos"
```

### Add all skills

```sh
for d in */; do
  [ -f "$d/SKILL.md" ] && ln -sfn "$PWD/${d%/}" ~/.claude/skills/"${d%/}"
done
```

```powershell
Get-ChildItem -Directory | Where-Object { Test-Path "$($_.FullName)\SKILL.md" } | ForEach-Object {
  New-Item -ItemType SymbolicLink -Force -Path "$HOME\.claude\skills\$($_.Name)" -Target $_.FullName
}
```

## Skills

| Skill | Description |
|---|---|
| [multiplayer-concurrent-control](multiplayer-concurrent-control/SKILL.md) | Real-time multiplayer concurrency architecture: always-on invariants (version-aware undo, locking leases, socket preemption, optimistic UI, core/network isolation) plus scale-graduation topics with explicit triggers. |
| [claude-code-orchestration](claude-code-orchestration/SKILL.md) | Driving the Claude Code CLI headless from a host app: auth without API keys, the canonical argv, stream-json taxonomy, hooks as the only sandbox (fail-open, canary), workspace confinement, injection containment, sessions and continuity loss, measured cost. |
| [copilot-cli-orchestration](copilot-cli-orchestration/SKILL.md) | Driving the GitHub Copilot CLI headless from a host app: bring-your-own auth with no free auth probe, the canonical argv, the JSONL event taxonomy, a guard split across flags and hooks because hook timeouts fail open, an app-owned COPILOT_HOME per conversation, the nonce canary, default egress surfaces to close, sessions and continuity loss, premium-request cost, and keeping a login across VM or pod recreation. |
| [tauri-macos](tauri-macos/SKILL.md) | Tauri 2 on macOS: threading (sync commands run on the main thread; blocking dialogs deadlock), atomic file writes with macOS metadata, bundle identity, Finder-launch environment, lifecycle, menus, IPC, capabilities, Developer ID distribution. |
| [apple-store-release](apple-store-release/SKILL.md) | Shipping a Mac app through Apple: Mac App Store vs Developer ID, certificates and the missing G2 intermediate, notarization and stapling (including the .dmg the bundler skips), Gatekeeper verification, the sandbox retrofit, naming/identifier permanence, listing and anti-steering rules, update cost. |
| [microsoft-store-release](microsoft-store-release/SKILL.md) | Shipping a desktop app to the Microsoft Store as MSIX: Partner Center registration and verification waits, the permanent publisher segment, assigned identity values, makeappx packaging with no MSIX target, runFullTrust and packaged-container effects, test-signing for local install, WACK under elevation and reading its tests rather than its verdict, certification, update cost. |
| [claude-code-statusline](claude-code-statusline/SKILL.md) | Writing a correct Claude Code status line: which numbers the stdin payload already provides (cost, context percentage) vs. the one it doesn't, the per-content-block duplication that makes naive transcript summing over-count 2x, why `jq` is the wrong dependency and git-bash is the real shell on Windows, and the silent degradation that makes a broken status line look finished. Ships a working node implementation. |
| [claude-code-rust-lsp-setup](claude-code-rust-lsp-setup/SKILL.md) | Making Claude Code's rust-analyzer LSP see feature-gated Rust code: why cfg-inactive modules silently vanish from results, the rust-analyzer.toml dead path, the cold-start empty-answer race, and a setup step that installs a local plugin passing features via initializationOptions. |
| [asd-ste100](asd-ste100/SKILL.md) | Writing and reviewing technical documentation and articles in ASD-STE100 Simplified Technical English (Issue 9): the word-selection check against the controlled dictionary, technical nouns and verbs, the six permitted verb forms, the 20-word and 25-word sentence limits, safety instructions, and the word-count rules. The full rules and dictionary are local reference files that are not published here (ASD copyright): make them from your own copy of the standard. |
| [steamworks-integration](steamworks-integration/SKILL.md) | Integrating the Steamworks SDK: the partner-access gate that blocks non-game software before any code is written, why the SDK is a licensed binary rather than an ordinary dependency, and the real C API shapes (verified against the SDK headers) for init, achievements, avatars, remote storage, lobbies and P2P messaging. |

## Reference documents

Not skills - standalone Markdown, used directly rather than loaded by the skills system.

| Document | Description |
|---|---|
| [common.md](common.md) | Community-collected keywords and prompt patterns that measurably improve results with LLM coding assistants. |
| [working-agreement.md](working-agreement.md) | Standing rules distilled from `common.md`. Copy to `~/.claude/`, then import from a project's `CLAUDE.md` with `@~/.claude/working-agreement.md`. |
