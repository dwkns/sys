# Disaster recovery

**Bottom line.** If every machine in the house is stolen (the M5, the mini,
the NAS, the Ubuntu box and the iPhone), everything except media files can be
rebuilt from four places that are not in the house: **GitHub**, **1Password**,
**iCloud Drive** and **Cloudflare R2**. You need your Apple ID with its 2FA
recovery, and your 1Password Emergency Kit. Without those two, nothing else
can be reached. Rebuilding is about a day.

Written 1 December 2026, after a review of all four machines. Re-check it
every quarter (the checklist is at the end).

---

## 1. What you need first, in this order

These are the keys to everything else. Keep them somewhere that is not a
device in the house: a printed copy in another building, or with someone you
trust.

| | What | Where it must be |
|---|---|---|
| 1 | **Apple ID** password, plus a way to pass 2FA without your devices: a recovery key or recovery contact, or a trusted phone number you can receive on a new SIM | Printed. Without it, no iCloud, no Find My, no App Store |
| 2 | **1Password Emergency Kit** (account email, Secret Key, password) | Printed. Every other secret is in 1Password |
| 3 | **GitHub** login (`dwkns`), with 2FA recovery codes | In 1Password, and the recovery codes printed |
| 4 | Tailscale, Cloudflare (`tenkle.com`, `dwkns.com`, tunnel, R2), Netlify, Apple Developer, the domain registrar | In 1Password. Most sign in with Apple ID, GitHub or Google |

## 2. Where everything lives

**Off-site, and survives a burglary:**

| What | Where | Notes |
|---|---|---|
| All code that has been pushed | GitHub, `dwkns/*` | Most repos. The exceptions are in "Gaps" below |
| Machine setup | GitHub `dwkns/sys` (public) | This repo. No secrets in it |
| Secrets | 1Password: your own vaults, plus **Mini-only** (signing, Sparkle, App Store Connect, Cloudflare, the backup keys) and **Ubuntu-only** (Lift and Listen Later server settings) | The service accounts can only see those two vaults; you can see all of them |
| Lift's database | GitHub `dwkns/lift-backups`, every night at 03:30, encrypted | The decryption key is in 1Password, Mini-only, "Lift - Backup key". Restore: `scripts/restore-from-github.sh` in the lifts repo |
| Listen Later's audio | Cloudflare R2 | Settings in 1Password, Ubuntu-only, "YouPods" |
| Claude Code chats, projects and memory; the Claude and Cursor apps' state; unpushed git work; Listen Later's feed state and the servers' `.env` files | **iCloud Drive, `sys-backups/`**, every night, encrypted | Made by `bin/state-backup` (section 4). Key: 1Password, Mini-only, "sys - State backup key" |
| The M5's Desktop and Documents | iCloud Drive (Desktop & Documents is on) | |
| Claude.ai chats, Grok Bot chats | The services themselves (Anthropic, Grok Bot) | Nothing local to back up. Sign in again |
| Mill House | Netlify (the site and its Blobs store) | No export of the Blobs yet (Gaps) |
| App updates (`AppUpdates`) | GitHub and its hosting | |

**In the house only, so lost in a burglary:**

| What | Where | Matters? |
|---|---|---|
| Time Machine of the M5 | NAS, `dwkns-timemachine` | Nice to have. The state backup covers what matters |
| Films, TV and music | NAS and its USB disk | No (you said you can lose media) |
| Synology settings | NAS | Rebuildable from `docs/nas.md` |
| Ubuntu box settings | the box | Rebuildable from `docs/ubuntu-box.md` |

## 3. Rebuild from zero

**Day one, on any Mac you can borrow or buy:**

1. Sign in to your **Apple ID**. iCloud Drive comes back with
   `sys-backups/` and the M5's Desktop and Documents.
2. Install 1Password and sign in with the **Emergency Kit**.
3. In 1Password, open **Mini-only** and **Ubuntu-only** and check you can
   see them. Everything below reads from them.
4. Run the one-line installer, which also sets up `sys`:
   ```bash
   curl -fsSL https://raw.githubusercontent.com/dwkns/sys/master/install.sh | bash
   ```
   It names the machine, installs Homebrew and every app, turns on Remote
   Login and Screen Sharing, makes an SSH key and adds it to `dwkns/sys`.
   Name the new machines as the old ones were (`dwkns-mini`, `dwkns-m5`), so
   `config/ssh/access` and the Tailscale policy work as they are.
5. Sign in to **Tailscale** (`sys tailscale up`). In the admin console,
   remove the stolen machines. Their keys stop working at once.
6. In **GitHub**, Settings, SSH keys and sessions, remove the stolen machines'
   keys and sign them out. Do the same for `codebot` if that box is also lost.
7. Bring back the state (section 4).
8. Clone the repos into `~/Developer` (`gh repo list dwkns`), then put the
   unpushed work back from the state backup.

**The Mac mini (the always-on build machine):**

9. After step 4, make a new 1Password service account with read and write on
   Mini-only only, and save its token: `pbpaste > ~/.op-service-token && chmod 600 ~/.op-service-token`.
   Delete the old service account in 1Password.
10. Signing: import "Lift - Developer ID p12" from 1Password into the login
    keychain (its password is in "Lift - Developer ID passwords"). The Sparkle
    keys and App Store Connect key are read from 1Password by the release
    scripts.
11. The Claude sessions: `sys tmux claude` (README, "Claude sessions that come
    back after a restart"). Then `/login` in one of them.
12. Turn the nightly state backup back on: `sys sync` does it
    (`bin/state-backup --install`).

**The Ubuntu box (Lift and Listen Later, public through Cloudflare):**

13. Any small Linux machine. Ubuntu Server, account `admin`, then
    `docs/ubuntu-box.md` from the top. It records the packages, the
    firewall (including `config/ubuntu/lan-egress-firewall` and the
    `docker-egress-guard` unit), Tailscale Serve, cloudflared and Docker.
14. Tag it `tag:server` in Tailscale (the policy only lets it reach the NAS
    share). Make a new 1Password service account for Ubuntu-only and put its
    token in `~/.op-service-token`.
15. Cloudflare tunnel: Zero Trust, Networks, Tunnels, the tunnel, "Refresh
    token" (or make a new tunnel with the same two public names,
    `lifts.tenkle.com` and `youpods.tenkle.com`). Put the token in
    `/etc/cloudflared/token`.
16. Lift: clone `dwkns/lifts`, write `~/lift/.env` from 1Password "Lift -
    Server", "Lift - Whoop" and "Lift - Anthropic", deploy, then restore the
    database from `dwkns/lift-backups`.
17. Listen Later: clone `dwkns/home-media`, write `.env` from 1Password
    "YouPods", then put `listen-later/data/` back from the state backup
    (`ubuntu.tar`). The audio is already in R2.

**The NAS:** new Synology, then `docs/nas.md`. Media starts empty.

**The iPhone:** restore from its iCloud backup. Termius needs a new key added
to `config/ssh/keys/dwkns-iphone.pub`. Lifts, YouPods and the Listen Later
shortcut install from TestFlight, the App Store or their install pages.

## 4. The nightly state backup

`bin/state-backup` runs at 02:15 every night on each Mac. It has a
LaunchAgent, set up by `sys sync`, and a missed run happens when the Mac wakes.
It makes one encrypted file per Mac:

- `claude.tar`: `~/.claude` (chats, projects, memory, settings, uploads) and
  `~/.claude.json`
- `claude-desktop.tar`: the Claude app's own state, without caches or VM images
- `cursor.tar`: Cursor's settings, chats and workspace state, and `~/.cursor`
- `git/`: for every repo under `~/Developer` that has anything not on GitHub,
  a `.bundle` of every branch and stash, plus the changed and new files from
  each worktree (`.N.worktree.tar`, with the folder they came from in `.N.path`)
- `ubuntu.tar` (from the mini): Listen Later's `data/` without the audio, and
  the `.env` files of Listen Later and Lift

It is encrypted with [age](https://age-encryption.org) to the public key in
`config/backup/age-recipient.txt`. The only copy of the private key is in
1Password, Mini-only, **"sys - State backup key"**. The file goes to iCloud
Drive, `sys-backups/<machine>/`, and the newest 4 are kept. The mini has no
iCloud, so it sends its file to the M5's iCloud Drive over ssh. Until that
works it keeps the newest copy in `~/Library/Application Support/sys-backups`.

Check it: `~/.sys/bin/state-backup --list`. Run one now: `~/.sys/bin/state-backup`.

### Bringing back the state

```bash
brew install age zstd
op read "op://Mini-only/sys - State backup key/private key" > /tmp/k && chmod 600 /tmp/k
# (or copy the "private key" field from the 1Password app into /tmp/k)
mkdir ~/restore && cd ~/restore
age -d -i /tmp/k ~/Library/Mobile\ Documents/com~apple~CloudDocs/sys-backups/dwkns-mini/<newest>.tar.zst.age | zstd -dc | tar -xf -
rm /tmp/k
tar -C ~ -xf claude.tar                                 # Claude Code, as it was
tar -C ~/Library/Application\ Support -xf claude-desktop.tar   # with the Claude app closed
tar -C ~ -xf cursor.tar                                 # with Cursor closed
git clone git/Developer_lifts.bundle ~/Developer/lifts-restored   # every branch
tar -C "$(cat git/Developer_lifts.1.path)" -xf git/Developer_lifts.1.worktree.tar   # changed files
```

Tested on 1 December 2026: the mini's copy decrypted, its Claude chats and
`ubuntu.tar` were complete, and the lifts bundle held all 352 refs.

## 5. If a machine is stolen but you still have others

1. **Find My** (icloud.com/find): mark it lost and erase it. This only works
   on a Mac with Find My on, and only once it goes online.
2. **Tailscale** admin console: remove the machine.
3. **GitHub**: remove its SSH key. `gh auth status` on another machine, then
   revoke the stolen one's token in Settings, Applications.
4. **1Password**: if it was the mini, delete its service account (it can
   read and write Mini-only) and make a new one. Then rotate what Mini-only
   holds that matters most: the App Store Connect key, the Cloudflare API
   token and the Sparkle keys, in that order. If it was the Ubuntu box, delete
   the Ubuntu-only service account, refresh the Cloudflare tunnel token, and
   rotate Lift's `SECRET_KEY`, the Whoop and Anthropic keys, and the R2 keys.
5. In `config/ssh/access`, remove its name from every "from" column,
   `sys push`, then `sys sync all`.
6. If the M5 or mini was stolen with FileVault off, assume everything on its
   disk was read. That includes `~/.claude/uploads`, which holds copies of
   files given to Claude.

## 6. Keys and passwords: not getting locked out

Password logins over ssh are **on** for the mini, the M5 and the NAS, on
purpose: losing every key must not lock you out. Since 1 December 2026 the
risk they carry is small:

- Nothing on the internet can reach port 22. Only tailnet members and the
  home network can.
- The one internet-facing machine, Ubuntu, cannot reach them. The Tailscale
  policy limits `tag:server` to the NAS share, and its firewall blocks new
  connections into the home network.

If you later want keys only, here is the order that cannot lock you out:

1. **A break-glass key.** Make one more SSH key, store it only in 1Password,
   and add its public half to `config/ssh/keys/` and every "from" column. The
   1Password SSH agent can offer it from any Mac you sign in to 1Password on.
2. **A local way in:** a keyboard and screen on the mini, and the M5 is in
   your hands. Ubuntu's screen is broken, so it keeps passwords over Tailscale
   (`sys ssh harden tailnet`, already in place).
3. Only then run `sys ssh harden` on the mini and the M5. On the NAS, Control
   Panel, Terminal & SNMP: keep SSH on but turn off password logins only after
   step 1 works.

A middle ground is no change: ssh is already unreachable from the internet,
and macOS limits each connection to 6 password tries.

## 7. Gaps, ranked

Decisions for Darrell, worst first. Ticked when closed.

1. [ ] **FileVault is off on the M5 and on the mini.** A thief can read every
   file, including the 1Password service token (`~/.op-service-token`), the
   GitHub login, the signing certificates in the keychain and every Claude
   chat. Turn it on: System Settings, Privacy & Security, FileVault. Keep the
   recovery key in 1Password, not iCloud, so a lost Apple ID does not also lock
   the disk. The mini then needs a password typed at the screen after a power
   cut; on Apple silicon, `sudo fdesetup authrestart` covers planned restarts.
2. [ ] **The Emergency Kit and Apple ID recovery.** Confirm both are printed
   and stored away from the house (section 1).
3. [ ] **The mini is not signed in to iCloud and has Find My off.** Its
   nightly state goes to the M5's iCloud Drive, so it only reaches off-site
   when the M5 is awake. Signing the mini in to iCloud (Find My on, iCloud
   Drive on, Desktop & Documents off) would make it independent, and allow a
   remote wipe.
4. [ ] **The Ubuntu box's disk is not encrypted.** It holds the Ubuntu-only
   service token, the `.env` files, the Cloudflare tunnel token and the
   NAS media password. Encrypting means a reinstall with LUKS and typing a
   passphrase at every boot, which the broken screen makes hard. The
   alternative is accepting it and rotating those secrets if it is stolen
   (section 5).
5. [ ] **The NAS volume and Time Machine backups are not encrypted.** Media
   does not matter, but the M5's Time Machine copy holds everything on the
   M5. When FileVault is on, an encrypted Time Machine is the matching step:
   remove and re-add the disk with "Encrypt backups" ticked.
6. [ ] **One off-site copy of the state.** iCloud is one provider. A second
   (a Hetzner Storage Box at about £4 a month, or Backblaze B2) would cover
   iCloud trouble. The same encrypted files could go there.
7. [ ] **Mill House's Netlify Blobs have no export.** Add a scheduled export
   to the repo or R2.
8. [ ] **Repos only on the M5, and so only in the state backup:**
   `sketchandbloom/sketchandbloom-site` (no remote, 5 commits),
   `Desktop/home/kfh/kfh-cursor` (no remote), and `TrainerRoad/trb-library-parity`
   (its `.git` points nowhere). Give the first two a private GitHub repo if
   they matter.
9. [ ] **Stray copies of the App Store Connect key** (`AuthKey_NC7AS4F75D.p8`)
   in `~/Downloads` on the M5 and in `~/.claude/uploads` on the mini. The key
   is in 1Password ("Lift - Apple ASC key"), so these copies can go.

Closed on 1 December 2026: Ubuntu can no longer reach the other machines
(Tailscale `tag:server` policy, LAN egress firewall, container egress guard);
the nightly encrypted state backup now covers Claude Code chats, the
Claude and Cursor apps, unpushed git work and Listen Later's state.

## 8. Every quarter

- [ ] `~/.sys/bin/state-backup --list` on the mini and the M5: last run in
      the past two days, and files in iCloud Drive `sys-backups/`.
- [ ] Decrypt the newest file with the 1Password key (section 4) and list it.
- [ ] `dwkns/lift-backups`: a commit from last night.
- [ ] In 1Password, you can open Mini-only, Ubuntu-only and "sys - State
      backup key".
- [ ] The Emergency Kit and Apple ID recovery key are where you think they are.
- [ ] `sys doctor` on each Mac; `sys sync all` from the mini finishes.
- [ ] Repos with no remote (the state backup log lists them): push or accept.
- [ ] Re-read section 7 and tick what is done.
