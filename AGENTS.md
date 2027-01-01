# Working on this repo

Notes for an AI assistant (or a human) picking this up cold. `README.md` says what
the system does for its user; this file says how it works inside, and how to
change it without breaking a machine.

Repo: `~/.sys` on every machine. Remote:
`https://github.com/dwkns/sys.git`, branch `master`. Until October 2026 it
was `~/.system-config`, cloned from `dwkns/system-install` (section 5, "Where
the repo lives").

**House style.** The rules for every app and repo the user owns (design, wording, speed, shipping) are
the dwkns house style: https://dwkns-house-style.netlify.app/house-style.md (people: https://dwkns-house-style.netlify.app; source:
github.com/dwkns/house-style, on dwkns-mini at `~/Developer/house-style`). `docs/design-guidelines.md`
here is retired to a pointer to it (1 December 2026).
Style changes from the guide go into an app only when Darrell says so for that app, or when that app is already
getting a feature release; never roll style out to all apps, and never release just for style (1 December 2026).

---

## 0. Start here

A handover in one file. Read in this order:

1. Run `sys ai` (or `bin/ai-brief`). It is generated from the repo, so it is
   never out of date: every command, every config file, the machines, the
   local state, and whether this copy matches GitHub.
2. This file, sections 1 and 5 before editing anything, then the recipe in
   section 6 for the thing you were asked to change.
3. Section 10, "State of play": what is running now, what is unfinished, what
   has not been tested. It is dated; check it against the commands it gives.
4. `README.md` only to see how the user is told things work.

**What this is.** `sys` is one bash command that sets up and keeps in step the
user's own machines: two Macs (`dwkns-mini`, an always-on Mac mini, and
`dwkns-m5`, a laptop), an Ubuntu box, a Synology NAS, and a phone that only
logs in. The repo is the configuration; a machine is a copy of it. `sys sync`
applies the repo to a machine, `sys push` saves a machine's state to the repo.

**The loop for any change.**

1. Edit in `~/.sys` (the repo, not the copies under `~`).
2. `bash -n` the file, run the command with `--dry-run`, then for real, and
   read back what it wrote (section 7).
3. Update `README.md`, `man/man1/sys.1`, the usage table in `bin/sys`, the
   completion file and this file, whichever describe the behaviour (section 9).
   Bump `VERSION`: patch by default, minor for a new command or feature, major
   for a breaking change. A change that lands on master without a bump is
   unfinished.
4. Commit your own finished changes (named files) and push them without asking: the house shipping rule
   (1 December 2026). Ask first before anything that can't be undone. Don't use `sys push` for this: it
   commits everything on the machine. The user also saves state themselves with
   `sys push`, which commits everything as "Update config files". Then `sys sync`
   on the other machines, or `sys sync all`.

**Working with the user.** Stated by them, more than once:

- They are not a programmer. Say what happened and what to do in plain words.
- When they must type something, give every command in full, in order, in one
  place. Never "as above", never a fragment to adapt. Fewer commands is better.
- Run things yourself when you have a shell on the machine; do not hand them
  commands you could have run.
- Do not theorise at them. When something misbehaves, read the actual state or
  code first, then say which statements are fact and which are inference.
- Say the consequence before anything they cannot undo (archiving, deleting,
  killing a session), and wait for a yes.
- Passwords stay on for sshd unless they run `sys ssh harden` themselves.
- One way to do a thing. Shortcuts were removed for being one too many
  (`t`, auto-tmux on ssh); do not add aliases or alternatives unasked.

**Where you are probably running.** Inside the tmux session called `sys` on
`dwkns-mini`, as one of the Claude sessions this repo starts (section 6,
"Claude sessions after a restart"). So:

- never `tmux kill-server`, and never kill the `sys` session: it is you;
- restart another session with `tmux kill-session -t NAME` then
  `sys tmux claude`, one at a time, and only when asked;
- `tmux switch-client` from your shell moves the *user's* screen (section 6);
- you cannot click in the Claude desktop app. Sidebar changes are the user's
  to make by hand, and its files under `~/Library/Application Support/Claude`
  are read-only to you.

---

## 1. Ground rules

**The GitHub repo is public.** Never commit a secret. No licence files, no
tokens, no `~/.codex/auth.json`, no `~/.config/gh`, no `~/.claude.json`, no
private keys. `.gitignore` blocks `.ssh/`, `id_*`, `*.pem`, `known_hosts*` and
`*.sublime_license` so a private key cannot be added by accident. The only keys
in the repo are public halves under `config/ssh/keys/` and
`config/ssh/hostkeys/`, which are meant to be published.

**Never type the user's password.** Anything needing `sudo` interactively is
theirs to run. Scripts get sudo through the askpass helper (section 5), which
the user feeds once at the start of a run.

**Verify, don't assume.** Most bugs in this repo's history were confident
claims that turned out false: a setting that was never written, a step that
"succeeded" because its errors went to `/dev/null`, a dry run that stamped
itself as done. Read the value back after writing it. Say plainly when
something was not tested.

**Shell constraints.**
- macOS ships bash 3.2. No `declare -A`, no `${var^^}`, no `readarray`.
- `lib/common.sh` is also sourced by `.zshrc`, so it must stay valid in *zsh*
  as well: no bash-only arrays in it, no `read -p`, and remember zsh does not
  word-split unquoted variables.
- `install.sh` and `bin/ssh-access` run under `curl … | bash`, where **stdin is
  the script itself**. Never `exec </dev/tty` there — bash then tries to read
  the rest of the script from the keyboard and hangs. Redirect per command.
- `set -euo pipefail` is on in `bin/sys` and the libraries. A function whose
  failure is acceptable must end with `return 0` or be called with `|| true`.

**Output style.** Terse, lowercase-ish, one idea per line. `doing/ok/note/warn/
error` from `lib/common.sh` give the glyphs. Emoji in headers and tables must be
double-width (📦 🔑 🩺); narrow ones (🛠 🛡 ⚠️) break column alignment.

**Colour means something.** Four colours, defined once in `lib/common.sh` and
mirrored in `bin/ssh-hosts` (Python, so it cannot source them):

| | |
|---|---|
| `GREY` | supporting copy — explanations, hints, what to do next |
| `GREEN` | good — done, working, reachable, installed |
| `ORANGE` | off, but expected — the consequence of a choice, and we know it |
| `RED` | bad — failed, missing, unexplained; worth looking at |
| `WHITE` | the subject — titles, machine and file names, commands to type |

`ORANGE` is the one that takes judgement. Use it only when the code *knows*
why something is not working and that reason is the user's own switch: the
tailnet routes while `tailscale status` says the daemon is off. The same row
goes `RED` when Tailscale is running, because then it is a real fault. Never
guess — if the cause is unknown, it is `RED`.

**Marking commands.** Never colour a command by hand inside a message. Put it
in `{{double braces}}` and `doing/ok/note/warn/error` render it white,
returning the sentence to its own colour afterwards (`hl` in `lib/common.sh`):

```bash
note "Add a line for it, {{sys push}}, {{sys sync}}"
```

Braces, not backticks: messages live in double quotes, where backticks would
run the command instead of printing it. Hand-built `printf` output — the
doctor table, `sys net`, `bin/ssh-hosts` — has to wrap commands itself, and
must restore the surrounding colour after `RESET`.

There is no sixth colour. `DIM`, `BOLD`, `CYAN` and `YELLOW` still exist as
aliases onto these so nothing breaks, but new code should use the four names.
A command the user could type is always `WHITE`, whatever state it is in —
state is carried by the status next to it, not by dimming the command.

---

## 2. Entry points

| Path | Role |
|---|---|
| `install.sh` | One-line installer for a new Mac. Waits for Xcode CLT, clones the repo, `exec bin/sys setup --yes` |
| `VERSION` | sys version, `MAJOR.MINOR.PATCH`. Bump it on every change that lands on master: patch by default, minor for a new command or feature, major for a breaking change |
| `bin/sys` | The only command. Dispatcher plus the body of every command |
| `bin/ssh-access` | One-line installer for a machine that is not a Mac (the Ubuntu box) |
| `bin/state-backup` | Nightly encrypted (age) copy of Claude/Cursor state, unpushed git work and the Ubuntu box's Listen Later state, to iCloud Drive `sys-backups/`. LaunchAgent installed by `sys sync` (`run_once state-backup`). Private key only in 1Password, Mini-only, "sys - State backup key"; public key `config/backup/age-recipient.txt`. See `docs/DISASTER-RECOVERY.md` |
| `config/ubuntu/` | The Ubuntu box's firewall extras, applied by hand: `lan-egress-firewall` (ufw) and `docker-egress-guard` (+ `.service`). `docs/ubuntu-box.md`, "Security settings" |
| `lib/common.sh` | Colours, logging, `run`, `confirm`, `ask_timeout`, `header` |
| `lib/sync.sh` | Repo ⇄ system file mirroring, git plumbing, GitHub device login |
| `lib/setup.sh` | Homebrew, mise, App Store, macOS settings, sudo, MailExporter, Paywall Down, naming, removal |
| `lib/ssh.sh` | Keys, `authorized_keys`, host-key pinning, aliases, `sys sync all` |
| `macos.sh` | `defaults write` lines applied by setup and by sync |
| `bin/set-dock` | Rebuilds the Dock atomically from `config/dock` |
| `bin/dump-dock` | Captures the current Dock into `config/dock` (run by `sys push`) |
| `bin/set-desktop-colour` | Solid desktop colour via JXA, with verification |
| `bin/ssh-hosts` | `sys ssh` — machines from `config/ssh/access`, both routes probed in parallel |
| `bin/ssh-reach` | Is NAME answering on port 22 within 2s? Used by the ssh aliases |
| `lib/net.sh` | `sys net` — network shares from `config/net`, mounted through Finder |
| `lib/nas.sh` | `sys nas` — the NAS's reachability, disk, shares and Tailscale, from `config/nas` |
| `lib/tailscale.sh` | `sys tailscale up` — Tailscale on here, then on every machine this one may log into |
| `lib/tmux.sh` | `sys tmux` — a guide, `list`, `NAME` to go into a session, and `claude [restart|fresh|status [NAME]|login]`, which runs `bin/claude-sessions` here or over ssh |
| `bin/ai-brief` | `sys ai` — this file's companion, generated: commands, config, machines, state |
| `bin/claude-sessions` | Starts the Claude Code sessions in `config/claude-sessions` in tmux. Run at login by a LaunchAgent. `--restart [NAME]` ends and restarts them; `--fresh [NAME]` gives running ones a new Remote Control identity; `--login` runs `claude auth login`; `--status [NAME]` reports login and Remote Control. Start, restart and fresh check `claude auth status` first. An optional fifth column pins `--model` |
| `bin/agent-bridge` | MCP server (stdio, Python standard library) for other AI apps: `list_sessions`, `read_session`, `send_to_session` (tmux paste + Enter) on dwkns-mini's Claude sessions, over ssh unless run on the mini, and `note_for_codebot`, which appends to `~/.sys/.state/codebot-inbox.md` on the mini (gitignored; Grok Bot reads it). Registered for Antigravity by `dotfiles/.gemini/config/mcp_config.json`, an ordinary dotfile, so a server added in Antigravity's own UI must be added there too or the next sync puts it in `.drift/`. `agent-bridge --test` lists the sessions and reads `house-style`. Added 1 December 2026 |
| `bin/antigravity-ask` | The reverse of agent-bridge, M5 only: runs Antigravity's `~/.gemini/antigravity/bin/agentapi` (`new-conversation`, `send-message`) and prints the reply, read from `~/.gemini/antigravity/brain/ID/.system_generated/logs/transcript.jsonl` (last `PLANNER_RESPONSE` with content and no tool calls; `get-conversation-metadata` has no reply text). agentapi needs `ANTIGRAVITY_LS_ADDRESS` and `ANTIGRAVITY_CSRF_TOKEN`, which Antigravity gives only to its agent's commands (not its built-in terminal, not documented). The user has the agent dump them to `~/.antigravity-env` (0600); the script reads just those two lines, since the file's `ANTIGRAVITY_SOURCE_METADATA` is unquoted JSON and breaks `source`, and never prints the token. The token changes when Antigravity restarts: stale means redo the dump. Never scrape it from the running app's process. Conversations started this way show `launchedMcpServers: []` in metadata but can still use agent-bridge through `call_mcp_tool`, which waits for Allow in the app. Added 1 December 2026 |
| `dotfiles/Library/LaunchAgents/com.dwkns.claude-sessions.plist` | Runs `bin/claude-sessions` at login |
| `dotfiles/.config/tmux/ssh.sh` | The `ssh HOST tmux [NAME]` wrapper |
| `dotfiles/.config/zsh/completions/_sys` | Tab completion for `sys` |
| `docs/ubuntu-box.md` | How the Ubuntu box was built — vendor repos `sys` does not manage |
| `docs/nas.md` | The Synology — accounts, shares, Time Machine, Tailscale, and their failure modes |
| `man/man1/sys.1` | Man page. Keep in step with behaviour |

Config lives in `config/`, dotfiles in `dotfiles/`, palettes in `colors/`.

Two gitignored directories hold local state:
- `.state/` — stamps recording which once-only steps have run (section 5).
- `.drift/` — copies of system files that sync replaced because they differed.

---

## 3. What each command does

### `sys setup`
1. `update_self` — `git pull --ff-only --autostash`, then `restart_if_updated`
   re-execs sys if the pull changed `bin/` or `lib/` (guarded by `SYS_RESTARTED`).
2. Prints the heads-up text, then `acquire_sudo` — the single password prompt.
3. Eleven numbered steps via `step()`, which records failures and carries on:
   packages → dotfiles → languages → Cursor extensions → MailExporter → App
   Store → Remote Login → SSH key and access → Paywall Down → Screen Sharing
   → macOS defaults. Paywall Down is after SSH so a new machine has had its
   chance to sign in to GitHub. `TOTAL=11` is hard-coded; update it if you
   add a step.
4. Then the once-only bits: hostname prompt, Dock, input settings, desktop
   colour, default terminal.
5. Verdict, `sys doctor`, `print_manual_steps`, `request_reload`. If run from
   the installer it `exec`s a fresh login shell.

### `sys sync`
1. Fetch, then reconcile in whichever direction is needed: behind → `pull
   --ff-only`; ahead → push; diverged → `pull --rebase --autostash` then push;
   real conflict → `die` with instructions.
2. `restart_if_updated`, so a fix to sync runs as the new version.
3. Not macOS? `ssh_apply` and exit — that is all sync does on Linux.
4. `brew_changed` = Brewfile fingerprint ≠ `.state/brewfile` (or `--force`).
5. `sync_install` (dotfiles), `apply_input_settings` (every sync), `ssh_apply
   quiet`, `install_paywall_down quiet`, `run_once dock`, `run_once desktop`.
6. Show Brewfile changes, `install_packages` if needed,
   `apply_macos_defaults`, `request_reload` when something was applied.
   Then `sync_report`: the version, the commits pulled, and any local or
   remote commits still waiting. Say `sys X is up to date` only when the
   fetch worked, nothing was pulled, and the repo is clean and not ahead.
   A restart after a pull must not hide the pull: `restart_if_updated`
   keeps the commit and version from before the pull in `SYS_SYNC_START_*`.
7. `sys sync all` then runs `sys sync` over ssh on every machine this one may
   log into (`ssh_sync_others`).

**Sync never commits the state of this machine.** Capturing local state is
`sys push`. The one exception is this machine's own public SSH keys, committed
by path in `ssh_share_key`.

### `sys push`
`sync_backup` (system → repo for files the repo already tracks), dump Cursor
extensions, `bin/dump-dock`, then `git add -A`, commit "Update config files",
`push_repo`.

### `sys tailscale up`
`tailscale_up_all` in `lib/tailscale.sh`. This machine first, then the targets
`ssh_sync_others` would pick (every machine whose "from" column names this one),
skipping any that `bin/ssh-reach` cannot find on either route. One POSIX `sh`
script, `ts_script`, does the work: it runs locally through `sh -s`, and on
each target over one bounded ssh login (`timed 60`), with the script on stdin
so nothing needs quoting. It finds the Mac app's CLI, the Synology package's,
or `tailscale` on PATH; uses `sudo -n` off the Mac; and answers with one word
on its last line, which `ts_report` turns into output. `tailscale up` is run
with no flags on purpose: with none it reconnects with the saved settings,
whereas any flag makes it demand every non-default flag (the Ubuntu box
advertises an exit node). No-sys machines get `check` mode only — interactive
sudo is the user's to run — and the printed command for them.

### `sys doctor`
Read-only table: tools present, mise versions, App Store reachable, SSH key
made/shared and how many machines are let in, whether sshd is keys-only, Dock
matches config, desktop colour, whether Paywall Down is in `/Applications`,
repo clean. Must never block — network calls go
through `with_timeout`.

### `sys ai`
`bin/ai-brief`, Python, read-only. Builds its text from the usage table in
`bin/sys`, the opening comment of each script and config file, and
`config/ssh/access`. So a new script or config file needs a good first comment
line, and a new command needs a usage line; nothing else keeps the brief right.

### `sys tmux`, `sys ssh`, `sys net`, `sys nas`
Described where their detail is: `sys ssh` in section 4; the rest in section 6
under "tmux over ssh", "`sys tmux`", "Claude sessions after a restart",
"Remote Control identities" and "A network share"; the NAS in `docs/nas.md`.

### `sys remove`
Undoes what setup installed (Homebrew and its packages, mise toolchains, copied
dotfiles, editor config, Dock and Finder defaults) *without* erasing macOS, and
deliberately leaves the user account, SSH and Screen Sharing alone so a headless
machine stays reachable. Shows the plan, then asks. `--dry-run` stops after the
plan.

---

## 4. The SSH subsystem

One file drives it: **`config/ssh/access`**.

```
# machine            account   may be logged into from
dwkns-m5         dwkns     dwkns-mini
dwkns-mini       dwkns     dwkns-m5
```

Column 1 is the machine's hostname, column 2 the account to log in as, the rest
are the machines allowed in.

**Trust rule: `dwkns-ubuntu` is never in a "from" column.** It serves the
internet (Lift and Listen Later, through the Cloudflare tunnel), so it is the
machine most likely to be broken into, and it holds no key that opens another
machine. The Macs trust each other (`dwkns-mini` <-> `dwkns-m5`): the mini
already holds the 1Password service token, the signing identities and GitHub,
so blocking it from the laptop would protect little. Its containers are also
kept off the tailnet and home network (`docs/ubuntu-box.md`, "Containers").
Reviewed 1 December 2026.

`ssh_apply` runs on every sync and does five things
on the local machine:

1. `ssh_make_key` — ed25519 at `~/.ssh/id_ed25519`, no passphrase, made locally
   and never copied anywhere.
2. `ssh_share_key` — copies this machine's public user key to
   `config/ssh/keys/NAME.pub` and its sshd host key to
   `config/ssh/hostkeys/NAME.pub`, commits **those paths only**, and pushes. If
   the machine has no GitHub login, `push_repo` signs in once with a device code
   in the browser.
3. `ssh_install_access` — rewrites a marked block in `~/.ssh/authorized_keys`
   holding the keys of the machines the access file lets in here. Keys outside
   the markers are left alone.
4. `ssh_write_known_hosts` — `~/.ssh/known_hosts_sys`, built from
   `config/ssh/hostkeys/`, so first contact needs no "are you sure?" and an
   impostor is refused. It lives outside `~/.ssh/config.d/`, which ssh would
   read as config.
5. `ssh_write_aliases` — `~/.ssh/config.d/sys`, with `Include config.d/*`
   prepended to `~/.ssh/config`. Each machine gets two routes: a `Match … exec
   bin/ssh-reach` line preferring the Tailscale name, falling back to a `Host`
   block using `NAME.local`. Both share one `HostKeyAlias`, so one pinned key
   covers both. The aliases use keys only and never offer a password.

Aliases drop the shared `dwkns-` prefix when every machine has it, so `ssh
mini` works.

**Machines that cannot run sys** are listed in `config/ssh/no-sys` (the
Synology: no git, so no repo). `ssh_push_access` writes their
`authorized_keys` over SSH from every machine that syncs and is allowed in
there, and `ssh_sync_others` skips them. Two things to know if you touch it:
`ssh` re-parses the remote command through a shell, so the keys travel as one
base64 blob rather than a multi-line argument; and the remote end only rewrites
the text between the markers, leaving hand-added keys alone. Bootstrapping
still needs one key put there by hand.

`install_terminfo` also runs here, compiling `config/terminfo/*` (Ghostty's
`xterm-ghostty`) so ssh sessions from Ghostty do not land on "unknown terminal".

### Adding a machine

**A new Mac.**

1. On the new Mac, run the installer:
   `curl -fsSL https://raw.githubusercontent.com/dwkns/sys/master/install.sh | bash`
   Setup names it `dwkns-<type>-<chip>` (15-second prompt to override), turns on
   Remote Login and Screen Sharing, makes its SSH key and, on the first sync
   that can reach GitHub, commits `config/ssh/keys/NAME.pub` and
   `config/ssh/hostkeys/NAME.pub`.
2. On any machine, add a line to `config/ssh/access` for the new machine, and
   add its name to the "from" column of every machine it should be able to
   reach. Then `sys push`.
3. `sys sync` on each other machine — or `sys sync all` from one of them — so
   each installs the new machine's key and writes its alias.
4. Check with `sys ssh` (lists aliases and flags stale ones) and `ssh NAME`.

Steps 2–4 are the whole job for an assistant asked to "add a machine": edit one
file, push, sync. Nothing is copied by hand.

**A machine that does not run sys** (the Ubuntu box):

```bash
curl -fsSL https://raw.githubusercontent.com/dwkns/sys/master/bin/ssh-access | bash
```

It clones the repo, symlinks `sys` into `~/.local/bin`, and runs `sys sync`,
which on Linux does the repo update and SSH access only. If that machine cannot
push (no `gh`), `ssh_share_key` prints its public keys and asks for them to be
pasted in on a Mac instead of leaving untracked files behind.

**A device that only logs in** (Termius on the phone, `dwkns-iphone`, and
`codebot`, the Grok Bot assistant's computer on the tailnet): its public key
goes in `config/ssh/keys/NAME.pub` by hand, and NAME in the "from" column. No
line of its own — column 1 is only for machines that are logged into, and
`ssh_prefix`, the aliases and `sys ssh` read column 1 only. `codebot` is on
the dwkns-mini, dwkns-ubuntu and dwkns-nas lines only.

**Renaming a machine.** The name is the hostname, so the order matters, and
the machine must stay reachable throughout (by LAN IP if nothing else — a
rename never touches sshd or the keys):
1. Rename it (`sys hostname NEW` on a Mac; `hostnamectl` plus the avahi
   `host-name=` line on Linux; DSM's server name on the NAS) and in the
   Tailscale admin console.
2. In the repo, change the name everywhere in `config/ssh/access` (and
   `no-sys`, `config/nas`, `config/net`), and rename its files under
   `config/ssh/keys/` and `config/ssh/hostkeys/` — contents untouched, so
   `ssh_share_key` sees nothing new.
3. Add a line to `config/ssh/old-names` so the old aliases keep working.
   On a machine running Tailscale Serve or Funnel, re-create them: their
   config is keyed by the old tailnet name (`dwkns-mbp-ubuntu…:443`) and
   stops answering — TLS "internal error" — the moment the name changes.
4. Commit, push, `sys sync all`. A machine whose hostname is not in the
   access file only gets a warning: `ssh_install_access` returns before
   touching `authorized_keys`, so a half-done rename locks nobody out.

**Removing a machine:** delete its line in `config/ssh/access`, remove its name
from every "from" column, delete `config/ssh/keys/NAME.pub` and
`config/ssh/hostkeys/NAME.pub`, `sys push`, then sync everywhere. The managed
block in `authorized_keys` shrinks on the next sync.

**`sys ssh harden`** writes `/etc/ssh/sshd_config.d/00-sys-keys-only.conf` and
restarts sshd, turning password logins off. It refuses unless at least one key
is already let in, so a headless machine cannot lock itself out. Optional, and
per machine. It also turns X11 forwarding off.

**`sys ssh harden tailnet`** writes the same file plus a `Match Address` block
that turns passwords back on for Tailscale addresses (`100.64.0.0/10`,
`fd7a:115c:a1e0::/48`). The fallback when the screen is unusable (dwkns-ubuntu's
is broken) and every key is lost. The drop-in is included near the top of
`sshd_config`, so the block must end with `Match all`, or every later line of
`sshd_config` becomes Tailscale-only. Check with `sshd -T -C
user=X,host=x,addr=IP` for a LAN and a tailnet address. Not compatible with
Tailscale SSH (`tailscale set --ssh`), which takes over every connection on
the tailnet address and ignores both keys and passwords.

---

## 5. Mechanisms worth knowing before you edit anything

**`run_once <name> <fingerprint> <cmd…>`** (`lib/setup.sh`). The stamp
`.state/<name>` holds the fingerprint of the config the step last succeeded
with. Change the config and the step runs again. Two rules the hard way:
- the stamp is written **only on success**, so a half-finished step retries;
- a dry run must never write a stamp, or the real run skips the step.

**`fingerprint file…`** is `cat "$@" | shasum -a 256`. Dock and desktop stamps
hash the config *and the script that applies it*, so fixing a bug in the script
re-runs it on machines that already had a stamp. Do the same for any new
once-only step.

**Sync targets** (`lib/sync.sh`) map a repo directory to a system directory:

```
dotfiles              -> ~
colors                -> ~/Library/Colors
config/sublime-config -> ~/Library/Application Support/Sublime Text/User
config/cursor         -> ~/Library/Application Support/Cursor/User
```

The *contents* of the repo directory are the manifest: add a file to track it,
delete it to stop. `sync_install` copies repo → system, skipping identical
files, stashing anything that differs into `.drift/` first. `sync_backup` copies
system → repo for files the repo already tracks.

**`acquire_sudo`** asks for the password once, validates it with `sudo -S -v`,
writes a 0700 askpass helper in a private temp dir, exports `SUDO_ASKPASS`,
keeps the login fresh in a background loop, and clears everything on exit via
`trap`. Homebrew honours `SUDO_ASKPASS` (it passes `-A`), which is why the run
does not stop for a password mid-install. Use `sudo_run` for anything needing
root.

**Shell reload.** `sys` is a child process and cannot reload its parent shell.
The `sys()` wrapper in `dotfiles/.aliases` passes `SYS_RELOAD_FILE`; touching
that file (`request_reload`) makes the wrapper `exec zsh` afterwards.

**`push_repo`** pushes commits that already exist, and if the failure is a
missing login it runs a GitHub device-code sign-in (`github_device_login` in
`lib/sync.sh`) rather than stalling at a `Username:` prompt.

**Where the repo lives.** `bin/sys` works out `ROOT_DIR` from its own
location, following symlinks, and ignores any `ROOT_DIR` it is handed; the
libraries and Python helpers fall back to `~/.sys` only when run on their own.
So a machine that pulls a change of path still finds itself. `migrate_root`
(`lib/sync.sh`, run by sync and setup after the pull) did the move from
`~/.system-config`: it moves the folder, leaves `~/.system-config` as a link to
it, repoints `origin` and the Linux `~/.local/bin/sys` link, and restarts from
the new place. It does nothing once done. The link and the old-path branch in
`ssh_sync_others` can go once every machine has synced and nothing uses the
old path; GitHub redirects the old repo URL as long as nobody creates a new
`system-install`.

**Environment:** `ROOT_DIR` (helpers only), `DRY_RUN`, `ASSUME_YES`, `FORCE`, `SYS_RESTARTED`,
`SYS_FROM_INSTALLER`, `SYS_RELOAD_FILE`, `MACHINE_NAME_PREFIX`,
`MAIL_EXPORTER_REPO`.

---

## 6. Recipes

**A Homebrew package.** Add a `brew "x"` or `cask "x"` line to `Brewfile`,
commit, push. Every machine installs it on the next `sys sync`, because the
Brewfile fingerprint no longer matches `.state/brewfile`. Optional things go in
`Brewfile.optional` (`sys extras`). `brew bundle` runs with `--no-upgrade` —
keep it: without it a sync silently upgrades every app on the machine. Never
add `--cleanup`: it would uninstall anything installed by hand. A formula from
someone else's tap is written `brew "owner/tap/name"` with a `tap` line above
it; Homebrew refuses those until told to trust them, so `install_packages`
runs `brew trust --formula` on every such name in the Brewfile first. It
trusts the named formula only, never the whole tap.

**A dotfile.** Put it in `dotfiles/` at the path it should have under `~`, then
`sys push`. Editing `dotfiles/.aliases` in the repo does nothing on this machine
until `sys sync` copies it into `~` (and reloads the shell). Editing `~/.aliases`
directly works immediately but needs `sys push` to be saved. Do not do both: the
repo wins and the home copy lands in `.drift/`.

**A macOS default.** Add a `defaults write` line to `macos.sh` with a comment
saying what it does and what the values mean. Only include settings that differ
from Apple's default. Find the key by inspecting the settings pane:
`plutil -convert json -o - /System/Library/ExtensionKit/Extensions/<pane>.appex/Contents/Resources/Localizable.loctable`
and `strings -a` on the pane binary or nib usually names it (that is how
`EnableStandardClickToShowDesktop` and Safari's `IncludeDevelopMenu` were
found). Check the current value with `defaults read` before and after. The file
ends by killing `cfprefsd Dock Finder SystemUIServer`; some settings still need
a logout.

**A keyboard or trackpad setting.** These live in `config/input`, not
`macos.sh`, because they are applied on *every* sync:
`domain|key|type|value`, where `trackpad` expands to both trackpad domains and
`currentHost:X` means `defaults -currentHost`. `apply_input_settings` reads each
domain once in Python, compares type-aware, writes only what differs and stays
silent when nothing does. Keep it silent — it runs constantly.

**The Dock.** Edit `config/dock` (one app path per line, `$HOME/Downloads` under
`# Folders`), or arrange the Dock by hand and run `sys push`, which captures it
via `bin/dump-dock`. Other machines rebuild it on their next sync because the
fingerprint changed. Apply it locally with `ROOT_DIR=$PWD bin/set-dock`. There is
no `sys dock` command.

**App Store apps** go in `config/mas-apps.txt` (`id # Name`), optional ones in
`config/mas-apps-optional.txt`. `mas account` no longer exists — use `mas list`.

**Cursor extensions** live in `config/cursor-extensions.txt`, refreshed by
`sys push`. VS Code syncs through its own account and is not tracked.

**The desktop colour** is `config/desktop-colour` — four floats, RGBA 0–1.
`bin/set-desktop-colour` writes a solid PNG, sets it through JXA, then polls
until macOS reports it applied. Re-run it with
`rm .state/desktop && sys sync`, or `sys sync --force`.

**A network share.** Add a line to `config/net`: `name | url`.
The url must name the share (`smb://user@host/Share`) or Finder stops to ask
which one. `sys net NAME` hands the url to `open`, then waits for the volume to
appear rather than trusting that `open` returned. Passwords are never handled
here: the Keychain items Finder writes are locked to Finder and NetAuthAgent,
so `smbutil` and `mount_smbfs` are refused and would fall back to prompting.
Two things learned on the Synology: macOS keeps **one SMB session per server**,
so a share that another account is barred from reports "the share does not
exist" rather than a permission error while you are signed in as someone else;
and a stuck Finder dialog blocks every later mount attempt silently.

**Tab completion.** `dotfiles/.config/zsh/completions/_sys` completes the
sub-commands, and reads `config/net` and `config/ssh/access` live, so a new
line in either completes without touching the completion file. `.zshrc` keeps
`compinit -C` for fast shell start-up and rebuilds the cache only when `_sys`
is newer than `~/.zcompdump` — with `-i`, because Homebrew ships a
group-writable `_ghostty` and a plain `compinit` aborts on it, leaving the
shell with no completions at all. Test it for real in a pty (a
non-interactive zsh returns at the top of `.zshrc`).

**Paywall Down.** `install_paywall_down` in `lib/setup.sh`, called from
`sys setup` and, quietly, from `sys sync`. It clones
`https://github.com/dwkns/paywall-down.git` into `~/Developer/paywall-down`
(or fast-forwards a clean checkout) and builds the scheme `pwd (macOS)` with
`MACOSX_DEPLOYMENT_TARGET=12.0` on the command line. The project still says
10.14, which Xcode 27 rejects; the repo is not edited to change that. Signing
is the project's Automatic signing, team `LD2427W529` — do not pass a
different identity, and do not install a `.app` built on another Mac. The
built app is copied to `/Applications/Paywall Down.app` (same place as
MailExporter) and launched so Safari registers
`com.dwkns.paywall-down.Extension`. A stamp in `.state/paywall-down` holds the
commit that was installed; a re-run with the same commit does not rebuild.
Needs full Xcode, a GitHub login that can read the private repo, and an Apple
ID in Xcode that can sign for that team. "Allow unsigned extensions" in Safari
is not set from here.

**A package for the Ubuntu box.** Add it to `config/apt-packages`. `sys sync`
there installs whatever is missing — no stamp, because `dpkg-query` is cheap
and it then self-heals if something is removed. Vendor-repo software (Docker,
cloudflared, Tailscale) is out of scope by design; `docs/ubuntu-box.md` records
it instead.

**A dotfile for every OS, not just the Macs.** Add its path to
`SHARED_DOTFILES` in `lib/setup.sh`. A full `sync_install` on Linux would drop
`.zshrc` and friends there, and those assume Homebrew and macOS.

**Anything that runs a command over ssh.** A non-interactive ssh session gets a
bare PATH, so Homebrew binaries look missing — `sys ssh NAME` wraps its remote
command in `bash -lc` for exactly this reason, and it silently handed back a
plain shell instead of tmux until it did. Test it in a pty and check what you
actually landed in.

**tmux over ssh.** Opt-in since November 2026: a plain `ssh HOST` is an
ordinary prompt; there is no login hook any more. `ssh HOST tmux [NAME]` is a
function in `dotfiles/.config/tmux/ssh.sh`, sourced by `dotfiles/.zshrc` (Macs)
and by the marked block `install_bashrc_hook` keeps in `~/.bashrc` (Linux; it
also deletes the old auto-attach block). It catches only that exact shape and
hands everything else to `command ssh`, so scripts, `scp` and `sys sync all`
never see it — keep it that narrow. It runs `ssh -t HOST 'bash
~/.config/tmux/attach [NAME]'`; `-t` because ssh gives a command no terminal
and tmux will not start without one. `attach` picks the session: NAME if given
(`new-session -A`), else the first one with no client attached, else a new one.
`sys ssh HOST` (`ssh_connect`) does *not* use it: it is a plain login, at the
user's request, having gone straight into tmux until 14 November 2026.

**`sys tmux`** (`lib/tmux.sh`) is the user's chosen way into tmux from a prompt
already on the machine: no argument prints a guide, `list` shows the sessions,
anything else is a session name to go into. It only attaches to a session that
exists, matched exactly (`-t "=NAME"`; without the `=` tmux takes `fr` to mean
`frame`). Keep the quotes, in code and in anything the user is told to type:
their shell is zsh, where a bare word starting with `=` means "the path of
this command", so `tmux attach -t =frame` fails with "frame not found" before
tmux ever runs. Checked 23 November 2026: every `=` target in the repo is
quoted, and all of them are in bash scripts, and inside tmux it runs `switch-client`, because attaching would nest.
It never creates a session and plain `tmux` is left alone. `list`, `ls` and
`claude` are taken, so a session cannot be reached by those names. The ssh file also
defined a `t [NAME]` / `t list` shortcut, 3–14 November 2026; it was removed as
one way into tmux too many. Do not add it back, and do not add another.

Testing it from an assistant's shell has two traps. That shell has no `TERM`,
so an attach fails with "terminal does not support clear": give it one and a
pty (`TERM=xterm-256color script -q /dev/null bin/sys tmux NAME`, with stdin
held open). And `switch-client` typed into a pane with *no* client attached
falls back to the most recently used client, which is the user's own terminal:
attach a test client to the test session first, or their screen jumps.

**Claude sessions after a restart.** `config/claude-sessions` is `machine |
tmux session | folder | conversation title`. `bin/claude-sessions` acts only on
lines naming this machine (the hostname), skips any tmux session that already
exists, finds the conversation id by reading the last `customTitle` record in
each transcript under `~/.claude/projects/<folder, non-alphanumerics as ->/`
(newest file first), and falls back to `claude --continue`. It starts a login
shell in the folder and *types* the command with `send-keys` rather than
running claude as the pane's command: the shell is what puts mise's `claude` on
PATH and reads the token from the Keychain, and a pane whose command exits
closes. Before starting, the script runs `claude auth status` with API-key
and `CLAUDE_CODE_OAUTH_TOKEN` unset, and treats only `authMethod` `claude.ai`
as enough for Remote Control. `sys tmux claude` (`tmux_claude` in `lib/tmux.sh`) runs it on every
machine the list names: directly when that is this one, otherwise over ssh
with the same reachability and `timed` login checks as `sys sync all`. The ssh
command has no login shell, so the script sets its own PATH and, because a
tmux server started without a locale draws ASCII for good, its own `LANG`.

It runs at login from `dotfiles/Library/LaunchAgents/com.dwkns.claude-sessions.plist`,
the first LaunchAgent in the repo. That file goes to every Mac as an ordinary
dotfile, which is why the list carries a machine column: a laptop with the same
folders must not start sessions at login. launchd loads it at the next login;
to load it at once, `launchctl bootstrap gui/$(id -u) ~/Library/LaunchAgents/com.dwkns.claude-sessions.plist`
(`bootout` first to reload an edited one). Three things the plist needs, each
learned the usual way: `bash -c` because launchd does not expand `$HOME`;
`AbandonProcessGroup`, or launchd kills what the job left running — the tmux
server; and `LANG`, because a launchd job has no locale and tmux would draw
ASCII. Test it through launchd, not from an assistant's shell: a tmux server
started there inherits that shell's environment for every later session.

**Restarting the Claude sessions.** `sys tmux claude restart [NAME]`
(`--restart` in `bin/claude-sessions`) first checks Claude's login. If Claude
is logged out, it does not kill the sessions: with a terminal it offers
`claude auth login`, and with none it says so and stops. After a restart it
waits up to a minute for each pane to finish starting, then reports which
sessions came back with Remote Control on. A connected pane shows
`https://claude.ai/code/session_…`. Right after start, Claude can paint
"Not logged in" for a few seconds while it loads the saved login, so that
line is not treated as final until the wait ends. Found 1 January 2027:
a restart reported all eight sessions out, and two minutes later every pane
was connected.
`tmux show-environment -g` on the mini can show `CLAUDE_CODE_OAUTH_TOKEN=`
empty. That comes from `dotfiles/.zshrc`, which exports the Keychain item
`claude-code-oauth-token` and gets an empty string when the lookup fails.
An empty value did not stop Remote Control that day. Do not clear it from
the restart script: each new login shell exports it again. Changing
`.zshrc` is a separate decision.
It kills the listed tmux sessions and lets
the ordinary start loop bring them back; it never touches a session that is
not in the list, and never `kill-server`. The session the command is typed in
cannot be killed by the script it is running, so that one is skipped and then
restarted last by a detached `nohup bash -c` that sleeps, kills it and runs a
plain `bin/claude-sessions`. `nohup` because tmux hangs up everything in a
session it ends. Tested 29 November 2026 on throwaway sessions through a
scratch `ROOT_DIR` (the script honours one), both from outside and from inside
the session being restarted. An assistant running in the `sys` session ends
itself by running it for real: use `--dry-run`, or the scratch method.

**Claude login and status.** `sys tmux claude login` (`--login`) runs
`claude auth login` on the machine that hosts the sessions: that command
prints a URL and reads the pasted code, which works over SSH. It then
re-checks `claude auth status`. Running sessions keep the old login until
they restart, so it offers `sys tmux claude restart`. `sys tmux claude
status` (`--status`) prints the machine login and each session's pane state
and changes nothing. Do not use `claude setup-token` for these sessions:
that token cannot run Remote Control. Do not scrape `~/.claude/.credentials.json`
or the Keychain; `claude auth status` is the check.
Do not redirect `claude auth login` from `/dev/tty`. Claude Code is Bun, and
on macOS kqueue cannot watch that alias (`EINVAL: invalid argument, kqueue`).
Leave stdin alone when it is already the terminal; otherwise attach the
numbered device from `ps -o tty=` (`/dev/ttys001`). Found 1 January 2027,
over SSH from the phone.

**Remote Control identities** (learned 18 November 2026, by reading the
desktop app's cached sidebar code and its saved state, not from documentation).
Each session is started with `--remote-control "TITLE"`. A resumed
conversation reuses the identity stored in its transcript (the last
`"type":"bridge-session"` record, `bridgeSessionId`), and that matters:
- The desktop app files a Remote Control row under "No folder" when it holds
  no repository information for that session. Identities made before the
  session moved into tmux had none; ones made by the tmux session do.
- If the app holds a local row with the same `bridgeSessionIds` and that row
  is archived, the identity stays archived: the tmux session is thrown off
  with code 4090 on every reconnect and never reappears in the sidebar.
  Archiving a live row therefore breaks the session on every device.
- The sidebar has automatic per-project folders (icon on the header) and
  hand-made groups (icon on each row). A row dragged into a hand-made group
  looks different; that is not a fault.
- The identity also carries the repository the folder had *when it was made*,
  and the sidebar group is named after it. Renaming the GitHub repo
  (christmas-shopping → mill-house) left Mill House under "christmas-shopping";
  a folder with no git remote (media-stack, until it got `dwkns/media-stack`
  on 1 December 2026) lands under "No folder". `bin/claude-sessions` warns
  about a folder with no remote, and about one claude has not been told to
  trust, which waits at the trust question instead of connecting.
The cure for all three is a new identity: `sys tmux claude fresh [NAME]`
(`fresh_one` in `bin/claude-sessions`). There is no flag for it, so it drives
the `/remote-control` menu with `send-keys` and reads the pane to check each
step. It cannot do the session it is run from inside. If the menu's wording
changes it stops rather than guess — update the strings it greps for.
The app's state, for next time: `~/Library/Application Support/Claude/`
`claude-code-sessions/*/*/local_*.json` (local rows, `isArchived`,
`bridgeSessionIds`) and the sidebar store in `Local Storage/leveldb`
(`customGroupsByScope`). `~/.claude/sessions/PID.json` gives each running
CLI's name and `bridgeSessionId`. Read them; do not edit them.

**A new command or setup step.** Add the `case` branch in `bin/sys`, bump
`TOTAL` if it is a numbered setup step, and update **both** `README.md` and
`man/man1/sys.1` plus the usage text. Those three drift easily; check them
whenever behaviour changes.

---

## 7. Testing

- `bash -n file.sh` after every edit. It catches syntax errors, but **not** a
  Python heredoc rewrite that matched nothing — always assert a replacement
  actually happened, and re-read the region.
- `--dry-run` / `DRY_RUN=1` on any command. Make sure new code paths respect it:
  no writes, no downloads, no stamps.
- Read settings back after writing them (`defaults read`, `bin/set-dock`
  verifies its own write, `bin/set-desktop-colour --check`).
- `sys doctor` after anything structural.
- To re-test a once-only step: `rm .state/<name>` or `sys sync --force`.
- Testing on another machine happens over ssh (`ssh m5 'sys sync'`). Note
  that a sandboxed tool without macOS "Local Network" permission cannot reach
  `*.local` at all — the symptom is "No route to host" from a command that works
  in the user's own terminal.

---

## 8. Mistakes already made here

Kept as a list because each one cost a debugging session.

- `brew bundle` without `--no-upgrade` upgraded 16 unrelated apps.
- A dry run wrote a "done" stamp, so the real run skipped the step.
- Dock errors were sent to `/dev/null`, so a failed Dock reported success.
- Per-app `dockutil` calls raced cfprefsd and lost entries; `bin/set-dock`
  writes the whole array once instead.
- Stamps that hashed only config skipped a *fixed script* on another machine;
  they now hash the script too.
- MailExporter's version check would have downgraded a newer local build —
  hence `version_ge`.
- The desktop colour "passed" a test that set the colour it already had. Test a
  change, not a no-op. The JXA bridge returns counts as strings, and
  `setDesktopImageURL` applies asynchronously.
- `NSTableViewDefaultSizeMode 1` was removed on the false belief that 1 meant
  medium. It means small.
- Safari's preferences live in its sandbox container; writing them needs Full
  Disk Access for the terminal, and Safari rewrites the file when it quits.
- Finder has no global default *window size*: size is stored per folder in that
  folder's `.DS_Store`. `FXPreferredViewStyle` only sets the view (`clmv`,
  `Nlsv`, `icnv`, `glyv`), and folders with their own saved view keep it.

- `sys ssh NAME` over a bare PATH could not find tmux and silently gave a plain
  shell. Later it was made a plain login on purpose. Check what a remote
  command actually landed in.
- A `switch-client` test moved the user's own terminal into a test session.
- Days went on theories about why Claude sessions were missing or misfiled
  in the desktop app (titles, folders, restarts, re-importing). The answer was
  in the app's own cached code and saved state all along: section 6, "Remote
  Control identities". Read the state first.
- Archiving a sidebar row to tidy up took the live session down on every
  device, because the archived row and the live session shared an identity.

---

- **A frozen 1Password SSH agent hung every login, with nothing on screen.**
  A `Host *` `IdentityAgent` line (and `SSH_AUTH_SOCK`) pointed ssh at it;
  `IdentitiesOnly yes` does not stop ssh asking the agent first; and
  `ConnectTimeout` only bounds the TCP connect, not authentication. Now sys's
  hosts carry `IdentityAgent none` (they use their own on-disk key), every
  unattended ssh call goes through `timed` in `lib/common.sh`, and `sys
  doctor` reports the agent when anything points ssh at it.

## 9. Keeping docs in step

`README.md` (what it does), `man/man1/sys.1` (reference), this file (how it
works and how to change it). A behaviour change should update whichever of the
three describe it, in the same commit.

Commit messages are one plain sentence saying what changed, with a body when the
reason is not obvious. When an AI assistant commits, add the trailer its harness
asks for.

---

## 10. State of play — 30 November 2026

**1 December 2026: security review and disaster recovery.** Ubuntu is tagged
`tag:server` in Tailscale (reaches only `dwkns-nas:445`), and its host and
containers cannot open connections into the home network (`config/ubuntu/`,
`docs/ubuntu-box.md`). Mini to M5 ssh works and is intended. The nightly
encrypted state backup (`bin/state-backup`) runs on both Macs; restore and
open gaps are in `docs/DISASTER-RECOVERY.md`. Passwords stay on for sshd by
the user's choice; read that file, section 6, before suggesting otherwise.

Dated on purpose. Everything here can be checked with the command beside it;
trust the command over the sentence.

**Repo.** `master`, level with GitHub (`git status`, `sys ai`). `dwkns-mini` is where work happens.

**Machines** (`sys ssh` shows reachability; `config/ssh/access` is the truth).

| Machine | What | Runs sys | Notes |
|---|---|---|---|
| `dwkns-mini` | Mac mini, always on | yes | Hosts the Claude sessions. Alias `mini` |
| `dwkns-m5` | MacBook Pro | yes | Often asleep. Synced 30 November |
| `dwkns-ubuntu` | Ubuntu box, account `admin` | sync and SSH only | Screen broken; `docs/ubuntu-box.md` |
| `dwkns-nas` | Synology | no (`config/ssh/no-sys`) | Keys pushed to it over ssh; `docs/nas.md` |
| `dwkns-iphone` | Termius | no | Logs in only; key added by hand |
| `codebot` | Grok Bot computer | no | Logs in only, over the tailnet; key added by hand. mini, ubuntu and nas |

Old machine names still work as aliases through `config/ssh/old-names`.

**Claude sessions on the mini** (`sys tmux list`, `sys tmux claude --dry-run`).
The user's goal, met on 18 November: in the Claude desktop app, one folder per
project with one session in each, every one running in tmux on the mini with
Remote Control on, all looking the same.

| tmux session | Folder | Conversation and Remote Control name |
|---|---|---|
| `frame` | `~/Developer/Frame` | Frame - Main |
| `lifts` | `~/Developer/lifts` | Lifts - Main |
| `youpods` | `~/Developer/youpods` | YouPods - Main |
| `screenviewer` | `~/Developer/ScreenViewer` | ScreenViewer - Main |
| `sys` | `~/.sys` | sys - Main |
| `millhouse` | `~/Developer/mill-house` | Mill House - Main |
| `media-stack` | `~/Developer/media-stack` | Media Stack - Main |

- Media Stack was added on 1 December 2026: one folder holding the YouPods and
  home-media checkouts (Media Manager, formerly My Media Manager; Listen Later), with its own AGENTS.md.
  It replaces working on YouPods in `youpods`, which stays until the user retires it.
- Mill House was added on 23 November. Its GitHub repo is
  `dwkns/christmas-shopping`, to be renamed `dwkns/mill-house`. When it was
  added its tmux session was waiting at Claude Code's "trust this folder?"
  question and no conversation existed in the folder yet, so there was nothing
  called "Mill House - Main" to resume. Until one is named that with
  `/rename`, a restart resumes the last conversation used there and warns.
  To check, look for a transcript carrying that title in
  `~/.claude/projects/-Users-dwkns-Developer-mill-house/`.
- The first five were given new Remote Control identities on 18 November (four by
  the assistant's keystrokes, `sys` by the user's own), which is what fixed
  "missing" and "No folder". A restart resumes each conversation and reuses
  the identity in its transcript, so the fix should survive one.
- To add or change one: edit `config/claude-sessions`, name the conversation
  to match with `/rename` inside it, `sys tmux claude`.
- The LaunchAgent is loaded (`launchctl list | grep claude-sessions`); its last
  run is in `~/Library/Logs/claude-sessions.log`.

**Not tested.**

- A real restart of the mini since the list grew from three sessions to six
  and since `--remote-control "TITLE"` was added to the start command. The
  last logged login run is 14 November, with three.
- `sys tmux claude restart` by an assistant on the real six sessions, and
  over ssh from the laptop. Tested on throwaway sessions (section 6); the six
  were restarted on 30 November from the user's own terminal.
- `sys tmux claude fresh` end to end. Its dry run, its error paths and the
  plain start path were run; the keystrokes it sends are the ones done by hand
  on 18 November. It depends on the wording of Claude Code's `/remote-control`
  menu ("Disconnect this session", "remote-control is active").
- `sys tmux claude` from the laptop since `fresh` was added (m5 was asleep).

**Open, none urgent.**

- `~/.claude/sessions/PID.json` still names the `sys` session "SSH access
  across machines", though its transcript and Remote Control name are
  "sys - Main". Cosmetic as far as is known; the start script reads the
  transcript. Likely gone after the session next restarts (inference).
- The `~/.system-config` link and the old-path branch in `ssh_sync_others` can
  be removed once every machine has synced from `~/.sys` (section 5).
- If the desktop app's sidebar misbehaves again: do not use its "Import Claude
  Code CLI sessions", which may make duplicate local rows, and do not archive a
  row that belongs to a live session. Use `sys tmux claude fresh NAME`, then
  archive only the old, dead row.

**Things that look wrong and are not.**

- A row the user dragged into a hand-made sidebar group shows its icon on the
  row, not on the folder header.
- `sys tmux claude` printing "already running — left alone" for everything.
- `sys sync` printing "sys 1.1.0 is up to date" when the repo did not move.
- `tmux list` showing `claude` panes with no client attached: the user reaches
  them through the Claude apps, not the terminal.

---

## 11. Claude Code's own setup

The Claude sessions read three things from `~/.claude/`. Two of them are kept
in this repo since 30 November 2026, at the user's request, so every machine
gets them from `sys sync`; the third is a copy of a file in another project.
The repo is public: these files name accounts and places, never a secret.
A session reads them when it starts, so `sys tmux claude restart` after a
change.

| File | What it holds |
|---|---|
| `~/.claude/CLAUDE.md` | The user's standing instructions: how to reply, how to give steps, what to do when blocked, their machines, and what to read first. Kept as `dotfiles/.claude/CLAUDE.md`, an ordinary dotfile on the Macs and a shared one on Linux. Edited in `~`, it needs `sys push` before the next `sys sync`, like any dotfile |
| `~/.claude/settings.json` | Permission rules, the auto-mode section, the hook registration. Not a dotfile: Claude Code rewrites it and each machine keeps its own theme, model and plugins. `bin/claude-settings` merges the rules into it on every `sys sync` on a Mac, adding only, writing only on a change. Change a rule there, not in the file |
| `docs/design-guidelines.md` | Retired 1 December 2026: a pointer to the dwkns house style (https://dwkns-house-style.netlify.app), which now holds the rules for every project. `CLAUDE.md` tells every session to read the guide |
| `~/.claude/hooks/block-secret-reads.py` | Stops a shell command printing a secret. A copy: the source and its tests are in the Lifts project, `~/Developer/lifts/scripts/hooks/` and `scripts/tests/test_block_secret_reads.py`. Change it there, run the tests, then copy it to both machines |

**What `settings.json` holds, and why it is shaped that way** (from the
official docs at code.claude.com, read 30 November 2026; check them again
before relying on a detail):

- The sessions run in auto mode (`permissions.defaultMode` is `auto`), where a
  classifier judges each action. A bare `"Bash"` allow rule is dropped in auto
  mode; narrow ones such as `Bash(gh *)` stay and skip the classifier. So the
  file lists narrow rules: `git add/commit/push/pull/fetch/worktree`, `gh`,
  `netlify`, `wrangler`, `ssh` to `ubuntu`/`mini`/`m5`/`nas`, `scp`, `rsync`,
  `xcodebuild`, `xcrun`, `xcodegen`, `fastlane`, `scripts/*`, `sys`, `tmux`,
  `brew install`, `mise`, `npm`, `launchctl`, `tailscale`, `adb`, three `op`
  commands, every tool of the Netlify connector and the Cloudflare plugin, and
  the reading tools of the Gmail connector.
- `permissions.ask` always asks first for a force push, `gh repo delete`,
  `netlify sites:delete` and `wrangler delete`. Ask beats allow.
- `autoMode.environment` and `autoMode.allow` are plain-English lines telling
  the classifier what is the user's: their GitHub account, Netlify teams,
  Cloudflare account, the four machines, where secrets live, and that
  committing, pushing and deploying their own projects is wanted. Keep
  `"$defaults"` as the first entry of each list. `claude auto-mode config`
  prints the result; `claude auto-mode critique` reviews the wording. The
  classifier reads this section from the user file only, never from a
  project's `.claude/settings.json`.
- `sandbox.excludedCommands` lists `ssh`, `scp`, `rsync` and the git network
  commands. The sandbox is not turned on in any settings file; the list is
  there for a session that turns it on.
- Not known: whether auto mode also drops `Bash(ssh ubuntu *)` and
  `Bash(npm *)` as rules that can run anything. The auto-mode lines cover the
  same ground if it does.

**Blocks that remain, so do not promise otherwise.** The classifier still
judges whatever no rule covers, and still refuses a session editing its own
permission files unless the user asked for that edit in that session. A
request relayed from another session is not the user asking.

**Tools and logins on the Macs** (30 November 2026). The Brewfile now carries
`wrangler`, `imagemagick`, `ruff`, `colima`, `docker`, `gcloud-cli` and AXe
(`axe`: taps and swipes in the iOS simulator). On `dwkns-mini`: `gh`,
`netlify` and `gcloud` are signed in, `colima` is running, and the Cloudflare
plugin, Google Calendar and Google Drive connectors are connected. `wrangler`
has no login on the mini, which has no browser; it takes a token from
1Password for the one command, never printed:

```bash
export OP_SERVICE_ACCOUNT_TOKEN="$(cat ~/.op-service-token)" && CLOUDFLARE_API_TOKEN="$(op read 'op://Mini-only/Cloudflare API token/credential')" wrangler whoami
```

`dwkns-m5` cannot read the `Mini-only` vault; there, `wrangler login` opens
the browser. macOS "Local Network" permission on the mini is on for
`Claude.app`, `claude.app`, `Ghostty.app` and Chrome, which is enough for
`python3`, `nc` and `adb` in a session to reach devices on the LAN.

