# Troubleshooting

Common issues and fixes for tools in this dotfiles repository.

## Fresh-machine setup

### `darwin-rebuild` fails with "attribute 'X' missing" / hostname not in flake

**Symptom:** Running `nix_rebuild` on a new Mac fails because the short hostname (`hostname -s`) doesn't match any key under `darwinConfigurations`.

**Cause:** `shared/.config/nix-darwin/flake.nix` auto-discovers personal machine configs from `shared/.config/nix-darwin/machines/*.nix`. If no file exists for the current hostname, the flake has no entry to build.

**Fix:** Run `./install.sh --bootstrap` from the repo root. It creates an empty-overrides stub at `shared/.config/nix-darwin/machines/<hostname>.nix` and then runs `nix_rebuild`. Alternatively, create the file by hand:
```nix
{ pkgs, lib, ... }:
{
  nixpkgs.hostPlatform = "aarch64-darwin";  # or "x86_64-darwin"
}
```

### tmux plugins not loading (`prefix + I` does nothing useful)

**Symptom:** tmux starts but bindings from configured plugins (sessionx, floax, etc.) don't work.

**Cause:** TPM (tmux plugin manager) is not installed or its plugins directory is empty. Nothing in nix-darwin or stow puts TPM on disk.

**Fix:** Run `./install.sh --bootstrap`, which clones TPM into `~/.config/tmux/plugins/tpm` and runs `~/.config/tmux/plugins/tpm/bin/install_plugins` non-interactively. Or do it manually:
```bash
git clone https://github.com/tmux-plugins/tpm ~/.config/tmux/plugins/tpm
~/.config/tmux/plugins/tpm/bin/install_plugins
```

### Claude Code loses its proxy/model settings after `./install.sh` on a remote-sandbox or crafting box

**Symptom:** After running `./install.sh` (or `crafting/bin/bootstrap.sh`), `~/.claude/settings.json` is gone. Claude Code no longer goes through the LiteLLM proxy and the model settings are lost. Running `compass machine setup ai_tools_config` puts it back.

**Cause:** `remote-sandbox/.hooks/pre-stow.sh` and `crafting/bin/bootstrap.sh` deleted any non-symlink `~/.claude/settings.json`, to clear the way for a stowed copy. Then the profiles stopped shipping `settings.json` (it now comes from `compass machine setup`, with our overrides in the stowed `settings.local.json`). After that, the cleanup just deleted the generated file and nothing replaced it.

**Fix:** Both scripts no longer remove `~/.claude/settings.json`. Pull the dotfiles and run `compass machine setup ai_tools_config` once more. Later installs leave the file alone.

## tmux

### Server exited unexpectedly

**Symptom:** Running `tmux` gives the error:
```
server exited unexpectedly
```

**Cause:** A stale socket file remains after tmux crashed, was killed abruptly, or the system rebooted.

**Fix:**
```bash
rm -f /tmp/tmux-$(id -u)/default
```

Then start tmux normally.

### Yazi crashes tmux server when opened in popup

**Symptom:** Opening yazi in a tmux popup shows "Terminal response timeout" and crashes the entire tmux server.

**Cause:** Yazi sends terminal capability detection queries via passthrough sequences at startup. tmux 3.6a does not support passthrough in `display-popup` (passthrough only works in regular panes). The unhandled sequences corrupt the tmux server state.

**Status:** A fix was proposed in [tmux issue #4329](https://github.com/tmux/tmux/issues/4329) but has not been committed yet. The issue is closed but the code change was never merged into tmux master or any release.

**Current implementation:** The yazi binding (`prefix + Y`) opens yazi in a new tmux window instead of a popup to avoid this issue. Passthrough works correctly in regular windows.

**Future:** Once tmux releases a version with the passthrough popup fix, the binding can be changed back to use a popup if desired.

**References:**
- tmux issue: https://github.com/tmux/tmux/issues/4329
- yazi issue: https://github.com/sxyazi/yazi/issues/2308

## herdr

### After upgrading to 0.8.0, splits and new tabs open in `~/development` instead of the current directory

**Symptom:** `prefix+\`, `prefix+|`, and `prefix+n` open the new pane/tab in `~/development` rather than the focused pane's directory.

**Cause:** herdr 0.8.0 added `[terminal] new_cwd`, documented as *"CWD policy for new panes, tabs, and workspaces"* — a single global policy covering all three contexts, with no per-context override. Setting it to `~/development` to get the desired behavior for new *spaces* necessarily drags splits and new tabs along with it.

**Fix:** Invert the defaulting. `new_cwd = "follow"` (herdr's own default) restores native inherit for panes and tabs; the `new_workspace` native binding is blanked (`new_workspace = ""`) and replaced by a `[[keys.command]]` on the same key running:
```
bash -lc 'herdr workspace create --focus --cwd ~/development'
```
An explicit `--cwd` outranks `new_cwd`, so new spaces still land in `~/development`. Worktree, pj-picker, and tv bindings are unaffected — they already supply their own concrete path.

**Takeaway:** When an upstream tool collapses several contexts under one global setting, check `<tool> <subcommand> --help` for a per-invocation flag that outranks it before contorting the config — and prefer wrapping the *rarer* action so the common path stays native. Also: blank a replaced native binding (`key_name = ""`) rather than deleting the line, or herdr's upstream default silently returns.

### Herdr mac app can't reach the Crafting sandbox: `Connection closed by UNKNOWN port 65535`

**Symptom:** In the app's "Add a machine" dialog, a Crafting sandbox ssh entry shows `cannot reach <host>: Connection closed by UNKNOWN port 65535`, even though `herdr-remote` in the TUI works via the `*.sandbox` wrapper host.

**Cause:** Two independent problems, both visible by running `ssh -o BatchMode=yes <host> true` by hand:
1. An entry that runs `cs ssh-proxy <name>.sandbox.<domain>:443` directly fails with `Fatal: 404` — the real proxy host is `<workspace>--<sandbox-id>-...`, which only `cs-ssh-proxy-wrapper` computes.
2. The app is launched from Finder, so ssh gets a minimal `PATH` (`/usr/bin:/bin:...`). `ProxyCommand sh -c 'cs-ssh-proxy-wrapper %h'` fails with `command not found`, and the wrapper itself needs `cs` and `jq`, which are also not on that `PATH`. The app also only lists *non-wildcard* `Host` entries, so the `Host *.sandbox` pattern never appears.

**Fix:** In the work profile's `.ssh/config`, an explicit `Host joe-crafting` block sets only `HostName joe.sandbox`, and the alias is also listed on the `Host *.sandbox joe-crafting` block that carries the `ProxyCommand` (absolute path `/Users/<you>/bin/cs-ssh-proxy-wrapper %h`). `work/bin/cs-ssh-proxy-wrapper` also prepends `~/.crafting/sandbox/cli/current/bin`, `/opt/homebrew/bin`, etc. to `PATH`.

**Verify:** `env -i HOME=$HOME PATH=/usr/bin:/bin /usr/bin/ssh -o BatchMode=yes joe-crafting echo ok` — the `env -i` reproduces the GUI app's environment.

**Takeaway:** When a GUI app's ssh fails but the terminal's works, reproduce with `env -i` and a minimal `PATH` before suspecting the app. Use absolute paths in `ProxyCommand`.

#### Follow-up: `` Error: `herdr.hc`: hc took longer than 30 s and was stopped ``

**Symptom:** After the `PATH` fix, ssh connects but the app's Add dialog shows the `hc` (health check) timeout.

**Cause:** Every ssh connection ran the wrapper, which called `cs sandbox list` (also `cs sandbox show`) — a 10-15 s API round trip. Herdr opens several connections during add/health check, so the total passes its 30 s budget. A terminal `ssh` hides this because you only wait ~17 s once.

**Fix:** `cs-ssh-proxy-wrapper` caches `<id> <default-workspace>` per sandbox name in `~/.cache/cs-ssh-proxy/<name>` and goes straight to `cs ssh-proxy` on a hit (~1-2 s per connection). If the cached route fails within 10 s (stale id after the sandbox was recreated, or it's suspended) the cache entry is dropped and the slow resolve + resume path runs. Delete the file to force a re-resolve.

#### Follow-up: connecting to a suspended (auto-slept) sandbox fails instead of waking it

**Symptom:** After ~5 h idle the sandbox suspends. Connecting through herdr/rex fails, and you have to run `cs ssh -W joe`, exit, and reconnect.

**Cause:** A suspended sandbox's proxy host returns `Fatal: 404` within ~1 s, so the cached fast path failed, dropped the cache, and fell into `cs sandbox list -o json`. `list` enumerates every sandbox in the org and took 83 s, so the client timed out and killed the wrapper before it reached `cs sandbox resume`. Nothing was ever cached either, so every retry repeated the same slow `list`.

**Fix:** The wrapper no longer calls `list`. On a fast failure with a cached route it runs `cs sandbox resume <name>` (addressed by name, waits until ready, ~30 s cold) and retries the same route. If that still fails the id is stale, so it re-resolves with `cs sandbox show <name>` (one sandbox, ~15 s) instead of `list`. A cold wake still takes ~30 s, which can exceed a GUI client's timeout on the first try; the sandbox keeps waking, so a retry connects in ~1 s.

**Takeaway:** Address things by name (`show`/`resume <name>`) rather than listing everything and filtering with `jq`; list cost scales with the org, not with what you asked for.

**Takeaway:** `Host` patterns match the name typed on the command line, not a `HostName` rewritten by another block. An alias that sets `HostName` inherits a wildcard block's options only if the alias is also listed on that block's `Host` line. Check with `ssh -G <alias>`.

**Takeaway:** Time the ssh connection itself (`time ssh host true`) — a ProxyCommand that does network work on every connect is invisible interactively but breaks clients with short timeouts.

### `prefix+shift+d` was bound twice in the TUI (close workspace and the remove-worktree popup)

**Symptom:** `keymap-check` reported a conflict on `prefix+shift+d`: herdr's native `close_workspace` and the `[[keys.command]]` "Remove worktree" popup.

**Cause:** `close_workspace` was never set in `config.toml`, so herdr's upstream default (`prefix+shift+d`) stayed active under the popup added later. The app leader `D` and Rex only have the popup.

**Fix:** `close_workspace = ""` in `[keys]`, with a comment, like the other replaced natives.

**Takeaway:** A `[[keys.command]]` on a key doesn't clear a native default on the same key. Run `keymap-check`, which merges `herdr --default-config` into what it reads, after binding a new prefix key.

### Herdr mac app: `space.new failed … cannot start "/bin/zsh": No such file or directory` on the Crafting sandbox

**Symptom:** With a Crafting space focused, leader `N` (new space in `~/development`) fails with `cannot start a terminal: terminal.run: cannot start "/bin/zsh": No such file or directory (os error 2)`. It works on local spaces. `/bin/zsh` exists on the sandbox, and `~/.local/state/herdr-core/default/holder.log` there logs the same error.

**Cause:** The `N` item passed `folder: ${home()}/development`. `home()` is the Mac's home (`/Users/<you>`), but the new space runs on the server the window is attached to, where that folder doesn't exist. Herdr reports a missing cwd as if the program were missing: `hc run --cwd /does/not/exist -- true` prints the same `cannot start "true": No such file or directory`. A first fix only looked the folder up for spaces with a `machine` set. That didn't help: when the window is attached to the sandbox's server, its spaces have no `machine` (they're local to that server), so the code still sent `home()`.

**Fix:** `newSpace()` in `shared/.config/herdr-app/mods/leader/main.js` always resolves the folder with `hc exec` (plus `--on <machine>` for remote spaces), which runs on the server that owns the space, so `$HOME/development` expands on the right box. It falls back to that box's home if `~/development` is missing.

**Takeaway:** In app mods, never send `home()` paths into a space, even one without a `machine`. `os error 2` with a shell that exists means the cwd is the problem.

## Rex

### Popups on a remote Rex server fail with `no such file or directory: /Users/…`

**Symptom:** With the Mac app attached to a Rex server on a Linux box, a popup such as the mini shell exits at once with `zsh:1: no such file or directory: /Users/<you>/.config/herdr/scripts/quick-shell.sh`.

**Cause:** Lua actions run inside the client (the Mac app), not on the server. `os.getenv("HOME")` therefore returns the Mac's home, and that path went into a command that runs on the box.

**Fix:** Never build block commands or cwds from the client's `$HOME`. `shared/.config/rex/util.lua` has `home_cmd(rel, ...)`, which returns `{ "sh", "-c", 'exec "$HOME/<rel>" "$@"', ... }` so `$HOME` expands on the server. A relative `cwd` such as `"development"` resolves against the server's home. `~` is not expanded and silently falls back to `$HOME`.

### Rex popups open in `$HOME` instead of the focused pane's directory (Linux server)

**Symptom:** With the Mac app attached to a Rex server on a Linux box, popups (quick/mini shell, editor, lazygit, pickers) start in `$HOME` and ignore the focused pane's directory. The same popups work against the local Mac server.

**Cause:** `util.cwd_of` asked the pane for its directory with the terminal's `pwd` method. That only returns what the shell last announced with an OSC 7 escape sequence. Nothing in these dotfiles sends OSC 7. The Linux `rex` package (checked on build `0.0.1794513892-g115444`) ships no shell integration, and its panes get no `ZDOTDIR`/`ENV` hook, so `pwd` returns `{}` for every pane. Local Mac panes do report a directory, presumably because the Mac app injects its own shell integration. That's an inference; it hasn't been checked on the Mac.

**Workaround:** `cwd_of` in `shared/.config/rex/util.lua` falls back to the terminal's `process` method when `pwd` is empty. That method returns the cwd of the pane's foreground process (then the shell), which the server reads from the OS.

**When to remove it:** If a later Linux Rex build reports OSC 7 on its own, drop the fallback. To check, run `rex block call -b <pane> pwd` in a plain pane on the box. Removing it is optional: the fallback only runs when `pwd` is empty, so it costs nothing once `pwd` works. The alternative fix is to make bash, zsh and fish send OSC 7 at each prompt, which would also cover new splits.

### `.zprofile:15: no matches found: ~/.zprofile.d/*.sh`

**Symptom:** Every login zsh prints this, for example Rex panes, which start `-zsh` as a login shell. A plain SSH shell from Herdr doesn't.

**Cause:** `.zprofile` globbed `~/.zprofile.d/*.sh` and the directory contains only `.gitkeep`. `setopt nullglob` lives in `.zshrc`, which hadn't run yet.

**Fix:** The loop uses the `(N)` glob qualifier (`*.sh(N)`), which expands to nothing when there's no match.

### Worktree or project popup says "Failed" but the session exists

**Symptom:** In Rex, the worktree picker (`prefix+W` / `w` / `B`) or the pj picker (`prefix+O`) creates the worktree and its session, then shows "Failed. Press any key to close".

**Cause:** The last step asks the app to switch to the session (`rex do select_session`). With Remote Control off (Rex > Settings > Server > Client Info), Rex refuses: `Rex.app is not accepting actions. Turn on Remote Control in its Settings under Rex Server.` `rex-open` hid that error and exited 2, and the pickers treated any non-zero exit as a failure. Every worktree also got its own session, so every open needed that switch.

**Fix:** `rex-wt` now opens each worktree as a tab in its repo's session. Tabs are made and focused server-side, and the switch is skipped when the target is the session the popup runs in (`$REX_SESSION`), so worktrees of the repo you're in no longer need Remote Control. When a switch to another session is still needed and refused, `rex-open` prints rex's real error and exits 2. The pickers show "Opened, but Rex needs Remote Control to switch to it" for that, not "Failed". Turn Remote Control on to have them switch for you.

## Claude Code

### Every tool call shows `PreToolUse:<Tool> hook failed` / `Warning: Resolving node "latest" is slower than providing an exact version.` (Crafting sandbox)

**Symptom:** Every Bash/Edit/etc. call in Claude Code prints `PreToolUse:Bash hook failed` followed by hnvm's `Resolving node "latest"` warning. `node --version` in a shell fails the same way and ends with `Failed to find a matching version for "latest"!`.

**Cause:** The only PreToolUse hook is the `cc-safety-net` plugin, which runs bare `node`. On the sandbox `node` is the hnvm shim, and the untracked `~/.hnvmrc` had `HNVM_NODE=latest`. In December 2026 npm's `node` package tagged `27.0.0-alpha.0.4.0` as `latest`. hnvm only accepts `X.Y.Z`, so it drops to its local-version fallback. That fallback is broken on Linux: `xargs -0 basename` hands GNU `basename` several paths without `-a` ("extra operand"). So `node` exits 1. hnvm caches a resolved range for only 60 s (`HNVM_RANGE_CACHE`), so it hits this on almost every hook call. Side effect: the safety net wasn't checking anything while this was broken.

**Fix:** Pin an exact version in `~/.hnvmrc` (`HNVM_NODE=26.15.1`) and add `HNVM_QUIET=true` so hnvm's banner stays out of hook output. Check with `node --version`. `~/.hnvmrc` isn't in the dotfiles, so redo this on a new sandbox.

**Takeaway:** Never use `latest` or ranges for `HNVM_NODE` in a file that hooks or scripts depend on. Bump the pin by hand.

## Homebrew / nix-darwin

### `brew bundle` fails with `undefined method 'to_sym' for nil` in `cask_struct_generator.rb`

**Symptom:** `nix_rebuild` fails during the Homebrew bundle step:
```
Error: undefined method 'to_sym' for nil
.../cask_struct_generator.rb:100:in 'block in ...process_depends_on'
Failed to fetch <cask names>...
`brew bundle` failed!
```

**Cause:** Homebrew 5.1.7 (pinned by nix-homebrew) has a regression where `process_depends_on` crashes on casks that return empty `depends_on: { macos: {} }` metadata from the API. This was introduced by a bump in `flake.lock` from `brew-src` 5.0.12 → 5.1.7. Tracked upstream as [nix-homebrew #138](https://github.com/zhaofengli/nix-homebrew/issues/138).

**Fix:** Pin `brew-src` explicitly in `flake.nix` to Homebrew 5.1.10, which includes the fix. The `flake.nix` already has this override set. Run:
```bash
cd shared/.config/nix-darwin && nix flake update nix-homebrew
```

Note: Homebrew 5.0.12 has the same class of bug in `api/cask.rb` (different method — `first` instead of `to_sym`). Only 5.1.10+ is known to work against the current Homebrew API.

**Resume:** Once nix-homebrew pins its own `brew-src` to a version ≥ 5.1.10, the explicit override in `flake.nix` (the `nix-homebrew.inputs.brew-src.url` line) can be removed.

**Resolved:** nix-homebrew now pins `brew-src` 7.0.4 itself, so the override was removed (see next entry for why leaving it in broke brew).

### Every `brew` command crashes with `key not found: "HOMEBREW_ORIGINAL_BREW_FILE"`

**Symptom:** After `nix flake update` + `nix_rebuild`, `brew --version` works but anything that runs Ruby (`brew info`, `brew upgrade`, `brew ruby`) fails:
```
.../startup/config.rb:36:in 'fetch': key not found: "HOMEBREW_ORIGINAL_BREW_FILE" (KeyError)
```

**Cause:** nix-homebrew ships its own launcher (`modules/brew.tail.sh`, a copy of upstream `bin/brew`) that must match the `brew-src` it is paired with. The old `nix-homebrew.inputs.brew-src.url = "github:Homebrew/brew/5.1.10"` override in `flake.nix` forced a brew source that didn't match the newer launcher, so the launcher never exported `HOMEBREW_ORIGINAL_BREW_FILE`. Note the store path name (`brew-7.0.4-patched`) and `brew --version` come from nix-homebrew's *own* lockfile, not from the override, so they showed 7.0.4 while the actual source was 5.1.10.

**Fix:** Don't override `brew-src` in `flake.nix`; let nix-homebrew pick the version its launcher was written for:
```bash
cd shared/.config/nix-darwin && nix flake update nix-homebrew && nix_rebuild
```
If a brew regression forces a pin again, check that the tag is close to the one in nix-homebrew's own `flake.nix`, and re-verify with `brew info jq`.

Also: macOS 27 needs a Homebrew new enough to know the release, or bottle lookup uses tag `arm64_dunno` and every formula reports "no bottle available". Check with `brew ruby -e 'puts Utils::Bottles.tag'`.

### Non-official taps read as untrusted during `nix_rebuild` even after `brew trust`

**Symptom:** You run `brew trust --formula user/tap/thing` (or `--cask`/`--tap`) interactively,
`brew` confirms it, and `brew install` works fine from your shell. But `nix_rebuild` still treats
every third-party tap as untrusted — formulae/casks from them are skipped or refused during the
Homebrew bundle step, as if you had never trusted anything.

**Cause:** Homebrew 6.x stores trust in `$HOMEBREW_USER_CONFIG_HOME/trust.json`, and
`bin/brew` derives that directory like this:

```sh
if   [[ -n "${XDG_CONFIG_HOME-}" ]];        then HOMEBREW_USER_CONFIG_HOME="${XDG_CONFIG_HOME}/homebrew"
elif [[ -n "${HOMEBREW_XDG_CONFIG_HOME-}" ]]; then HOMEBREW_USER_CONFIG_HOME="${HOMEBREW_XDG_CONFIG_HOME}/homebrew"
else                                             HOMEBREW_USER_CONFIG_HOME="${HOME}/.homebrew"
fi
```

Our shells export `XDG_CONFIG_HOME=~/.config`, so interactive `brew trust` writes
`~/.config/homebrew/trust.json`. But the nix-darwin homebrew module invokes the bundle as:

```
sudo --preserve-env=PATH --user=<user> --set-home env brew bundle ...
```

`sudo` env-resets everything except `PATH`, so `XDG_CONFIG_HOME` is gone by the time `brew` runs.
Activation therefore falls through to `~/.homebrew/trust.json` — a *different*, usually stale
store. Two divergent trust files, and the one activation reads never gets your `brew trust` writes.

Confirm the split:
```bash
brew ruby -e 'require "trust"; puts Homebrew::Trust.trust_file'
env -u XDG_CONFIG_HOME brew ruby -e 'require "trust"; puts Homebrew::Trust.trust_file'
```
Two different paths means you have this bug.

**Fix:** Pin both contexts to the same store via `/etc/homebrew/brew.env`, which `bin/brew` reads
itself *before* computing `HOMEBREW_USER_CONFIG_HOME` — so it survives sudo's env reset. In
`darwin.nix`:

```nix
environment.etc."homebrew/brew.env".text = ''
  HOMEBREW_XDG_CONFIG_HOME=/Users/${config.system.primaryUser}/.config
'';
```

`HOMEBREW_USER_CONFIG_HOME` itself **cannot** be set this way — `bin/brew` explicitly refuses to
let env files override the vars it exports (`BIN_BREW_EXPORTED_VARS`). `HOMEBREW_XDG_CONFIG_HOME`
is the supported fallback and is not on that list.

Activation writes `/etc` long before the Homebrew bundle step, so a single `nix_rebuild` is
self-healing. Verify afterwards:
```bash
env -u XDG_CONFIG_HOME brew ruby -e 'require "trust"; puts Homebrew::Trust.trust_file'
```
It should print `~/.config/homebrew/trust.json`.

Once confirmed, the stale `~/.homebrew/` store is dead weight and can be removed.

### `brew cleanup` fails with `Refusing to load formula <tap>/<name> from untrusted tap`

**Symptom:** After removing a third-party formula from the nix-darwin config, `nix_rebuild` ends with:
```
Error: Refusing to load formula raine/workmux/workmux from untrusted tap raine/workmux.
Error: Failure while executing; `.../brew cleanup` exited with 1.
```

**Cause:** The cleanup step tries to uninstall the formula you removed, but Homebrew won't load a formula from an untrusted tap, even just to uninstall it.

**Fix:** Remove it by hand, then rebuild:
```bash
brew uninstall --formula workmux && brew untap raine/workmux && nix_rebuild
```
(Or `brew trust raine/workmux` first, so cleanup can do it.)

**Why `brew trust` doesn't stick:** `brew bundle --force-cleanup` (what nix-darwin runs with
`cleanup = "zap"`) replaces `trust.json` with only the Brewfile's `trusted: true` entries, *before*
uninstalling. Any trust for a tap not in the config is gone by the time cleanup needs it.

**Prevention:** List every third-party tap as `{ name = "owner/tap"; trusted = true; }`. When
removing a tap, drop its formulae first and rebuild, then drop the tap. If a tap-only formula
is listed by short name (e.g. `osxphotos` instead of `rhettbull/osxphotos/osxphotos`), cleanup
tries to untap its tap every run and fails the same way.

## Neovim (Kickstart)

### LSP servers/formatters never auto-install ("X is not executable", "vscode-json-language-server not found")

**Symptom:** Opening a file (e.g. a `.json`, `.md`, or `.rs` file) in the Kickstart config shows an LSP error like `<server> is not executable`, or the server just never attaches. `:Mason` shows only `lua-language-server` and `stylua` installed, no matter how many filetypes you've opened. Most noticeable on machines where nix-darwin doesn't happen to install the LSP as a system package (e.g. personal Macs, which lack `vscode-langservers-extracted`) — work Macs can mask this because `G5FXQQ0D00.nix`/`W2TD37NJKN.nix` install `vscode-langservers-extracted` etc. as system packages.

**Cause:** `shared/.config/nvim/lua/custom/plugins/mason-auto-install.lua` had `opts = {}`. `mason-auto-install.nvim` does **not** auto-detect servers from `lua/custom/lsp-servers.lua` or `vim.lsp.enable()` calls — despite the old comment claiming otherwise, it only installs packages explicitly listed in its own `opts.packages`, using **Mason registry names** (which often differ from lspconfig names, e.g. `jsonls` -> `json-lsp`, `rust_analyzer` -> `rust-analyzer`). With an empty list, it silently never installed anything.

**Fix:** List every enabled server's Mason registry name in `mason-auto-install.lua`'s `opts.packages`. Keep this list in sync with `lua/custom/lsp-servers.lua` (plus `lua_ls`, which is enabled separately in `init.lua`) whenever a server is added or removed. See `shared/.config/nvim/CLAUDE.md` LSP Server Management section for the full mapping rule.

### (Work only) Aborted Mason npm install shows `Resolved node ... / Using Hermetic NodeJS ...` instead of the real error

**Symptom:** A Mason npm-based install (e.g. `json-lsp`) fails and the error message is just hnvm's banner (`Resolved node X to Y`, `Using Hermetic NodeJS vX`) with no actual npm error visible.

**Cause:** `hnvm` (Compass's Node version manager, installed via the `work` nix-darwin machine configs) prints a diagnostic banner on every `node`/`npm` invocation. When an install aborts, that banner is whatever ends up in the captured stderr, burying the real failure reason.

**Fix:** `work/.config/shell/exports.work.sh` and `work/.config/fish/config.work.fish` set `HNVM_QUIET=true`, which silences the banner so real npm errors surface cleanly.

### `[nvim-treesitter/install/<lang>] error: ... ENOENT ... (cmd): 'tree-sitter'`

**Symptom:** Opening any file (e.g. a `.env`) triggers a parser install and fails with an ENOENT on the `tree-sitter` command, for one or more of the pinned parsers (`bash`, `c`, `diff`, `html`, `lua`, `luadoc`, `markdown`, `markdown_inline`, `query`, `vim`, `vimdoc`).

**Cause — two distinct scenarios that produce the identical error text:**
1. **Transient race (macOS, tree-sitter actually installed):** `vim.system`/libuv raise the same ENOENT whether the `tree-sitter` binary is missing *or* the working directory nvim-treesitter tries to spawn the process into doesn't exist. nvim-treesitter computes and deletes that cwd from a cache directory shared across all concurrent nvim instances (`~/.cache/nvim/tree-sitter-<lang>`), so with multiple nvim windows open and a parser needing (re)install, one window can delete the cwd out from under another's spawn. Diagnostic signature: intermittent, only some parsers fail, `which tree-sitter` and `vim.fn.exepath('tree-sitter')` both resolve fine, and multiple nvim processes were running concurrently.
2. **Missing binary (remote-sandbox / Linux, tree-sitter never installed):** On a `remote-sandbox`-profile machine, `tree-sitter` was only ever provisioned via `shared/.config/nix-darwin/darwin.nix` (macOS/nix-darwin only) — `remote-sandbox/bin/install-deps.sh` had no installer for it. Diagnostic signature: **100% reproducible**, every pinned parser fails every time, `which tree-sitter` fails outright, `vim.fn.exepath('tree-sitter')` returns empty in headless nvim, `~/.local/share/nvim/site/parser/` doesn't exist at all, and there's no concurrency (a single nvim process reproduces it).

**Fix:**
- If diagnostics match scenario 1 (binary present, only intermittent failures, multiple nvim windows open): no action needed — reopen the file or restart nvim; it's benign.
- If diagnostics match scenario 2 (binary genuinely absent): `remote-sandbox/bin/install-deps.sh` now installs `tree-sitter` as part of the `core` preset (downloads the pinned release's `tree-sitter-linux-x64.gz` from `tree-sitter/tree-sitter` releases on GitHub). Re-run `~/bin/install-deps.sh --preset core` (or `full`) on the affected machine, or `./install.sh` from the repo root, then restart nvim.

**Note on nvim-treesitter itself:** The upstream `nvim-treesitter/nvim-treesitter` repo was archived by its maintainer in April 2026 after a contentious rewrite requiring Neovim 0.12+. This repo's `shared/.config/nvim/init.lua` and `lazy-lock.json` still point at that now-archived (read-only) repo, pinned to a commit on its `main` branch (the post-rewrite API this config already uses). It still works as pinned, but will receive no further fixes/parsers from upstream. The community has organized a continuation at `neovim-treesitter/nvim-treesitter`; migrating `init.lua`'s plugin source to that fork is a separate, not-yet-done follow-up (tracked here so it isn't lost, not yet actioned).

### `:checkhealth` shows `opts.jump.float is deprecated` after upgrading to Neovim 0.12

**Symptom:** `:checkhealth vim.deprecated` reports:
```
WARNING opts.jump.float is deprecated. Feature will be removed in Nvim 0.14
ADVICE: use opts.jump.on_jump instead.
```
pointing at the `vim.diagnostic.config { jump = { float = true } }` call in `init.lua`.

**Cause:** Neovim 0.12 replaced `vim.diagnostic.Opts.Jump.float` with an `on_jump` callback. But `on_jump` **does not exist on 0.11** — setting it there doesn't error, it's just silently ignored (confirmed by testing against a real 0.11.4 binary: `vim.diagnostic.jump()` moves the cursor but never opens the float). Since this config's `init.lua`/`lazy-lock.json` are shared across every machine in the fleet, and machines upgrade to a new Neovim version on their own schedule, naively switching to `on_jump` would silently break the auto-float-on-jump behavior on any machine still running 0.11.

**Fix:** Version-gate the option with `vim.fn.has 'nvim-0.12'` so the same `init.lua` behaves correctly whichever Neovim version is currently installed:
```lua
jump = (vim.fn.has 'nvim-0.12' == 1) and {
  on_jump = function(_, bufnr) vim.diagnostic.open_float { bufnr = bufnr, scope = 'cursor', focus = false } end,
} or { float = true },
```
This is the general pattern for any future 0.11→0.12 (or later) deprecation surfaced by `:checkhealth` on a fleet that upgrades machine-by-machine rather than all at once: gate on `vim.fn.has 'nvim-0.12'` rather than doing a hard cutover, until every machine is confirmed upgraded.

### Resizing the terminal sometimes crashes with `picker.lua:229: attempt to index field 'preview' (a nil value)`

**Symptom:** Resizing the terminal window (e.g. tmux pane resize) while the Snacks explorer sidebar is open occasionally throws:
```
vim.schedule callback: .../snacks/picker/core/picker.lua:229: attempt to index field 'preview' (a nil value)
stack traceback:
        .../snacks/picker/core/picker.lua:229: in function 'init_layout'
        .../snacks/picker/core/picker.lua:373: in function 'set_layout'
        .../snacks/picker/core/picker.lua:280: in function <.../snacks/picker/core/picker.lua:279>
```

**Cause:** A race between two independent `VimResized` handlers on the same explorer picker instance. `shared/.config/nvim/lua/custom/plugins/picker.lua` registers a `snacks-explorer-auto-resize` autocmd that calls `picker:close()` synchronously when the terminal narrows past `filetree_auto_close_width`. `snacks.nvim`'s own picker (`lua/snacks/picker/core/picker.lua`, `attach()`) independently listens for `VimResized` on every open picker to relayout itself, and defers that relayout via `vim.schedule`. `picker:close()` does most of its teardown synchronously but *also* defers the actual field cleanup (including setting `self.preview = nil`) via `vim.schedule`. Because our autocmd is registered earlier (at `VimEnter`) than the picker's own listener (registered when the explorer opens), our `close()` call reaches its `vim.schedule` first, so our teardown callback runs *before* snacks' own relayout callback — which then dereferences the now-nil `self.preview`.

**Fix:** Wrap the body of the `snacks-explorer-auto-resize` autocmd callback in an extra `vim.schedule()`. This defers the actual `close()`/`open()` call by one tick, so snacks' own relayout callback (scheduled earlier in the same `VimResized` pass) runs and completes *before* our close's teardown nils out `self.preview`. Same pattern already used by the `nvim-tree` provider's `WinLeave` auto-close handler in the same file, for the same class of race.

### `nvim <dir>` opens two Snacks explorer sidebars (wide herdr panes only)

**Symptom:** `nvim path/to/dir` in a wide (> 150 cols) herdr pane opens two explorer sidebars side by side next to the dashboard. Narrow/tall panes and local terminals are fine.

**Cause:** A startup race between two callers that each open an explorer. The `custom-dir-opener` autocmd (`lua/custom/plugins/options.lua`) replaces the directory buffer with `config.filetree.focus()`, and the `snacks-explorer-auto-resize` `VimResized` handler (`lua/custom/plugins/picker.lua`) calls `config.filetree.open()` when `columns > filetree_auto_close_width`. herdr reports the final pane size to nvim a moment after startup, so `VimResized` fires while the first explorer is still starting up. Both adapter functions check for an existing explorer with `Snacks.picker.get({ source = "explorer" })`, but by default that only returns pickers where `picker:on_current_tab()` is true, which requires the layout window to exist. A newly created explorer has no window until its async finder returns and calls `show()`. So the first explorer is invisible during that gap, and the second caller creates another one.

**Fix:** The snacks adapter in `lua/custom/config.lua` uses a `get_explorer()` helper that calls `Snacks.picker.get({ source = "explorer", tab = false })` and also accepts pickers that haven't been shown yet (`not p.shown or p:on_current_tab()`). The racing caller then reuses the pending explorer (`open()` just calls `p:show()` early) instead of creating a duplicate. Explorers on other tabs are still ignored. To check: `:lua print(#Snacks.picker.get({ source = "explorer", tab = false }))` should print `1`.

### Yanking in Neovim doesn't populate the system clipboard when SSH'd into a remote-sandbox box

**Symptom:** `y`/yank in Neovim over SSH into a `remote-sandbox` (or `rca`/`crafting`) box doesn't reach the local clipboard — pasting outside Neovim gets nothing. Copying via the terminal/multiplexer itself (e.g. herdr's own text selection) works fine, and it may also work in *other* SSH sessions into the same class of box.

**Cause:** Two things compound:
1. `remote-sandbox/bin/install-deps.sh` never installs a clipboard binary (`xclip`/`xsel`/`wl-copy`/`pbcopy`) — these are rootless Ubuntu boxes with no X/Wayland session, so there's nothing for Neovim's clipboard provider to shell out to.
2. Neovim 0.10+'s built-in OSC-52 auto-detect (`autoload/provider/clipboard.vim`) only activates when `'clipboard'` is empty (`&clipboard ==# ''`). Kickstart's `init.lua` sets `vim.o.clipboard = 'unnamedplus'`, so that auto-detect path is always skipped.

The only remaining path is via tmux: if Neovim sees `$TMUX` set, it shells out to `tmux set-buffer`, and `remote-sandbox/.tmux.conf`'s `set -g set-clipboard on` (+ `allow-passthrough on`) relays that up through the SSH connection as OSC-52. That's why it can appear to work in some sessions (attached to tmux) and not others (not attached, or nvim started before attaching) — the underlying gap is the same in both cases, only the tmux relay happens to paper over it.

**Fix:** `shared/.config/nvim/lua/custom/plugins/options.lua` now explicitly sets `vim.g.clipboard` to the OSC-52 provider (`require('vim.ui.clipboard.osc52')`) whenever `vim.env.SSH_TTY` **or** `vim.env.SSH_CONNECTION` is set, bypassing the tool/tmux dependency entirely. Local (non-SSH) sessions are unaffected and keep using `pbcopy`/etc.

Note: this originally keyed off `SSH_TTY` alone. `SSH_TTY` is only set by sshd when a pty was allocated for the session — on some boxes (e.g. this fleet's remote-sandbox machines) it comes back empty even for normal interactive logins, so the gate never fired there. `SSH_CONNECTION` is set whenever there's a remote client at all, TTY or not, and is the more reliable signal — but checking both covers whatever quirk a given server/client combo has, since it's plausible some other setup has `SSH_TTY` set without `SSH_CONNECTION` (or vice versa).

This does still require the terminal on the *local* end of the SSH connection (herdr, iTerm2, etc.) to understand OSC-52 — if the fix doesn't work, check that next.

### `p`/`P` hangs forever with "Waiting for OSC 52 response from the terminal" over SSH

**Symptom:** After the OSC-52 yank fix above, pasting (`p`/`P`) in Neovim over SSH into a `remote-sandbox`/`rca`/`crafting` box hangs indefinitely, with the command line showing `Waiting for OSC 52 response from the terminal. Press Ctrl-C to interrupt...`.

**Cause:** The `vim.g.clipboard` override in `shared/.config/nvim/lua/custom/plugins/options.lua` originally wired up both `copy` *and* `paste` to `require('vim.ui.clipboard.osc52')`. OSC-52 copy is one-way (nvim just writes an escape sequence, no reply expected), but OSC-52 *paste* requires nvim to send a query and then block reading the terminal's reply off the same TTY. Most terminals — and definitely anything behind tmux/multiplexing — either don't implement that response leg or disable it by default (it's a security-sensitive feature, since it lets any program that can write to the TTY read the system clipboard). With no reply ever arriving, every `p`/`P` blocked forever.

**Fix:** Removed the `paste` table from the `vim.g.clipboard` override entirely, leaving only `copy`. Without a custom `paste` provider, `p`/`P` fall back to normal register behavior (instant, no host-clipboard fetch) — yank-out still reaches the local clipboard via OSC-52, paste just no longer tries to pull the host clipboard back in.

## lazygit

### Dedicated lazygit pane/tab is slow to open on remote-sandbox/crafting boxes (auto-fetches)

**Symptom:** The `lg` shell alias opens lazygit instantly (no auto-fetch), but opening lazygit via a dedicated multiplexer pane/tab (tmux `prefix+g`, or herdr `prefix+G`) is slow and shows a fetch spinner/delay on open, especially on large monorepos (e.g. the crafting box's urbancompass repo).

**Cause:** Three separate launchers each hardcoded their own `--use-config-file` list (or none at all), so none of them picked up `config-remote-sandbox.yml` — the overlay that sets `autoFetch: false` / `fetchAll: false` for the `remote-sandbox` profile:
- `shared/.config/tmux/scripts/lazygit-tab.sh` (`prefix+g` tab) only checked for `config-work.yml` (added for the `work` profile; nobody updated it when `remote-sandbox` got its own overlay).
- `shared/.config/tmux/conf.d/50-apps.conf`'s `prefix+G` popup binding ran plain `lazygit` via `tmux-popup` — **no** `--use-config-file` at all, not even the base `config.yml`.
- `shared/.config/herdr/config.toml`'s `prefix+G` binding ran plain `bash -lc lazygit` — same, no config file at all.

The `lg` alias was the only launcher that loaded the overlay correctly, because it hardcodes `config-remote-sandbox.yml` directly (it's defined in the `remote-sandbox` profile's own alias override).

**Fix:** Added `shared/bin/lazygit-launch`, a shared launcher script that builds the `--use-config-file` list (`config.yml,config-tab.yml` plus whichever of `config-work.yml`/`config-remote-sandbox.yml` exists on the current box) and `exec`s lazygit with it. All three launch sites (`lazygit-tab.sh`, the tmux popup binding, and herdr's `prefix+G` binding) now call `lazygit-launch` instead of duplicating (or omitting) the config-file logic. File-existence checks make it safe everywhere — a missing overlay just has no effect.

**Takeaway:** When there's more than one entry point into the same tool (shell alias, tmux binding, herdr binding, ...), duplicated config-building logic silently drifts. Centralize it in one script on `$PATH` and have every entry point call that.

### lazygit copy actions fail with "No clipboard utilities available" over SSH/herdr

**Symptom:** Copy actions in lazygit (e.g. copy file path, commit hash) on a `remote-sandbox`/`rca`/`crafting` box show `No clipboard utilities available. Please install xsel, xclip, wl-clipboard or Termux:API add-on for termux-clipboard-get/set.`

**Cause:** Same root cause as the Neovim yank issue above. These rootless boxes have no X/Wayland session and no clipboard binary, and lazygit's built-in clipboard only shells out to those tools. It has no OSC 52 fallback.

**Fix:** `shared/.config/lazygit/config.yml` sets `os.copyToClipboardCmd: "clipboard-copy {{text}}"`. `shared/bin/clipboard-copy` uses the same remote detection as the Neovim override (`SSH_TTY`/`SSH_CONNECTION`/`HERDR_SOCKET_PATH`) and writes an OSC 52 sequence to `/dev/tty`. It writes to `/dev/tty` rather than stdout because lazygit captures the subprocess's stdout. Locally it uses pbcopy/wl-copy/xclip/xsel. The config lives in the shared base `config.yml`, so every launcher (`lg`, `lazygit-launch`, Snacks) picks it up. As with Neovim, the local terminal (herdr, Ghostty, etc.) has to support OSC 52.

### lazygit still hangs on open even with autoFetch/fetchAll disabled and the right config file loaded

**Symptom:** After the fix above (all launchers loading `config-remote-sandbox.yml`), lazygit was still slow/unresponsive opening in some monorepos (e.g. urbancompass, uc-frontend) even though auto-fetch was confirmed off — the delay was lazygit loading branch/tag/ref data, not fetching.

**Cause:** Sheer git data scale, unrelated to lazygit's own config. The sandbox image pre-clones these repos with git's default wide refspec (`+refs/heads/*:refs/remotes/origin/*`) and full tags *before* dotfiles are stowed. On monorepos with a long history of feature branches and CI tags, that means tens of thousands of stale remote-tracking branches and tags baked into the local repo (uc-frontend had ~137K tags and ~18K remote branches) — lazygit (and plain `git` commands) have to enumerate all of that on every open, regardless of fetch behavior.

`remote-sandbox/.gitconfig-monorepo`'s `tagOpt = --no-tags` (activated per-repo via `[includeIf]`) only prevents *future* tag fetches — it can't narrow a refspec or delete refs that already exist in a clone made before the config took effect.

**Fix:** Added `shared/bin/optimize-monorepos`, a one-time fixup script run from each sandbox profile's post-stow hook (see `crafting/.hooks/post-stow.sh`) right after repos are bootstrapped. For every repo under `~/development/*/` where `.gitconfig-monorepo` is already active (sentinel: `remote.origin.tagOpt == --no-tags`), it: narrows `remote.origin.fetch` to `master` + a configurable branch-prefix glob (`MONOREPO_BRANCH_PREFIX`, default `jjs`) via `git remote set-branches`, deletes all local tags, and deletes remote-tracking branches outside that allowed set. Idempotent — a repo that's already narrowed is a fast no-op on rerun. An optional `--gc` flag runs `git gc --aggressive --prune=now` per repo afterward.

**Takeaway:** A config setting that only affects *future* fetches (`tagOpt`, narrowed refspecs, etc.) can't fix data that's already on disk from before the config existed. Pre-baked sandbox images need an explicit one-time migration step, not just a config change, to bring existing clones in line.

## git

### Every `git pull` fails with `fatal: couldn't find remote ref refs/heads/<branch>` after a tracked branch is merged/deleted (even on master)

**Symptom:** In a narrowed monorepo, after `git track <branch>` and that branch is later merged and deleted on the remote, *all* subsequent `git pull`/`git fetch` fail — including on `master` — with `fatal: couldn't find remote ref refs/heads/<branch>`.

**Cause:** `git track` (in `*/.gitconfig-monorepo`) adds a branch-specific refspec to `remote.origin.fetch` via `git remote set-branches --add`, e.g. `+refs/heads/jjs/foo:refs/remotes/origin/jjs/foo`. A plain fetch honors *every* configured refspec, and a non-wildcard refspec for a ref that no longer exists remotely is a hard error that aborts the whole fetch. `fetch.prune`/`git remote prune` don't help — they remove stale remote-tracking refs, not the configured refspec line that's demanding the (now-missing) fetch.

**Fix:** Centralized all the refspec plumbing in `shared/bin/git-monorepo-track` (on `$PATH` via `~/bin`) rather than as embedded shell duplicated across each `.gitconfig-monorepo`. Each profile's `.gitconfig-monorepo` `[alias]` block wires four thin aliases to it (scoped to monorepos via `[includeIf]`, so `git pl` etc. don't shadow anything in normal repos — a `git-track` script on `$PATH` *would* have, which is why the script is neutrally named and invoked through aliases):
- `git track <branch> [remote]` — adds a trailing-wildcard refspec for the branch (`+refs/heads/<branch>*:refs/remotes/<remote>/<branch>*`, *not* an exact one), fetches, and switches to the branch. A wildcard refspec matches zero-or-more refs, so the branch being deleted upstream is a no-op instead of a fatal error, and plain `git pull` stays safe. It also fetches siblings sharing the prefix (`<branch>-v2`), which is harmless. Re-running `track` migrates a legacy exact refspec to the wildcard form.
- `git untrack <branch> [remote]` — companion to `track`; surgically removes that branch's refspec (wildcard or legacy exact form) via `git config --fixed-value --unset-all remote.<remote>.fetch <spec>`. Idempotent.
- `git prune-tracks [remote]` — walks every non-wildcard `remote.<remote>.fetch` refspec (skipping `master`), checks each with `git ls-remote --heads`, and drops any whose remote branch is gone.
- `git pl [remote] [branch]` — self-healing pull: runs `prune-tracks` then `git pull`, so a merged-and-deleted tracked branch can never wedge a pull. Now only needed to clean up legacy exact refspecs written before `track` switched to wildcards; plain `git pull` is safe for anything `track` adds.

**Takeaways:**
- A non-wildcard fetch refspec is a *hard requirement*, not a filter — if you add per-branch refspecs, you need a matching removal path (manual `untrack`, or automatic pruning before fetch) for when those branches disappear. Wildcard namespace refspecs (`+refs/heads/jjs/*:...`) tolerate individual deletions and are an alternative model if per-branch tracking proves too fiddly.
- Non-trivial git-alias logic belongs in a script on `$PATH`, not as escaped shell inside a gitconfig — same reasoning as the `lazygit-launch` extraction above. But name it so it *won't* be auto-discovered as a `git-<name>` subcommand (which would shadow a same-named alias globally, outside the `[includeIf]` scope); invoke it through the scoped alias instead.

## television

### tv opens `files` channel instead of the requested channel (e.g. `sesh`, `pj`)

**Symptom:** Running `tv sesh` or `tv pj` from a directory like `~/development` opens the default `files` channel instead of the requested cable channel.

**Cause:** Television's CLI has ambiguous positional args `[CHANNEL] [PATH]`. When a filesystem entry matching the argument name exists in the CWD (e.g. `~/development/sesh/` or `~/development/pj`), tv treats the argument as a PATH and falls back to the default channel.

**Fix:** Pass `-d $HOME` to `tmux-popup` so the popup opens with CWD set to `$HOME`, which is unlikely to contain files/dirs named after tv channels. The `tmux-popup` script forwards `-d` directly to `tmux display-popup`.

All affected bindings (`Prefix+o`, `Prefix+f`, `Prefix+P`) and `sesh-or-stay.sh` have been updated to use `-d $HOME`.
