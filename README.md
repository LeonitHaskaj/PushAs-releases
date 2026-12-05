# PushAs

Use several GitHub accounts on one computer without switching.

Website and downloads: [pushas.leonithaskaj1.workers.dev](https://pushas.leonithaskaj1.workers.dev)

PushAs binds a folder to each GitHub account. Every repo inside that folder
pushes with the account's SSH key and commits with its name and email. You
don't switch anything: `cd ~/work/api && git push` is the work account,
`cd ~/code/blog && git push` is the personal one.

It does this with plain SSH and Git configuration, so it keeps working when
PushAs is closed or uninstalled. PushAs only writes the configuration for you,
checks it, and fixes repos that point at the wrong account.

## How it works

For an account "Work" (`@mira-acme`, folder `~/work`), PushAs sets up four
things.

**1. One SSH key per account.** PushAs generates `~/.ssh/pushas_work_ed25519`,
or you pick a key you already have. Two accounts can't share a key, because
GitHub would sign both in as the same user.

**2. An SSH host alias** in `~/.ssh/config`:

```sshconfig
# >>> pushas managed >>>
Host github-work
  HostName github.com
  IdentityFile ~/.ssh/pushas_work_ed25519
  IdentitiesOnly yes
# <<< pushas managed <<<
```

`git@github-work:acme/api.git` now means "github.com, signed in with the Work
key and no other".

**3. A Git identity for the folder** in `~/.gitconfig`:

```gitconfig
# >>> pushas managed >>>
[includeIf "gitdir:~/work/"]
	path = ~/.config/pushas/pushas-work.gitconfig
# <<< pushas managed <<<
```

The included file sets `user.name` and `user.email` for every repo under
`~/work/`. On Windows the condition is `gitdir/i:C:/Users/mira/work/` (forward
slashes, case-insensitive). The file sits in PushAs's config folder:
`%APPDATA%\pushas` on Windows, `~/Library/Application Support/pushas` on
macOS, `~/.config/pushas` on Linux.

**4. Remotes that use the alias.** Health finds repos whose remote is
`git@github.com:…` or `https://github.com/…`, or that use another account's
alias, and rewrites them to `git@github-work:…`. Only the remote URL changes.

## What PushAs promises about your files

- It only edits text between `# >>> pushas managed >>>` and
  `# <<< pushas managed <<<`. Everything outside those markers stays as you
  wrote it. If the markers aren't there, it appends the block. If they're
  damaged, it refuses to write and tells you where.
- Before writing, it shows every file that will change, as a diff, and asks.
- Before every write, it copies the files to a timestamped backup folder.
  **Settings › Backups** restores any of them. A restore backs up the current
  files first, and warns you if restoring would also undo edits you made by
  hand outside the managed block.
- It writes atomically (temp file, then rename), so a crash never leaves a
  half-written config. If one file of several fails, the others are rolled
  back.
- On macOS and Linux it creates `~/.ssh` with mode 700 if needed, and sets
  `~/.ssh/config` and private keys to 600.
- It never overwrites an existing key file.
- It warns when your own config would get in the way. Examples: a hand-written
  `Host github-work` outside the block, a `Host *` with an `IdentityFile` that
  ssh would offer first, or your own `includeIf` for the same folder.

## Privacy

No telemetry and no analytics. PushAs makes these network calls, and no
others:

- **Upload key to GitHub** calls `api.github.com` with your personal access
  token: `GET /user` (to check the token is for the right account), then
  `POST /user/keys`.
- **Test connection** runs your system `ssh -T git@github-work`, which connects
  to github.com.
- **Updates.** PushAs checks for a new version when it starts, and when you
  click **Settings › Updates › Check for updates**, by downloading a small
  `latest.json` from the newest release on the
  [releases page](https://github.com/LeonitHaskaj/PushAs-releases/releases). Nothing is
  sent except the request itself. Turn off **Check when PushAs starts** to
  only check when you click. Updates are installed only after you choose
  **Install and restart**, and only if they're signed with PushAs's key.

Tokens are kept in the system keychain (Windows Credential Manager, macOS
Keychain, or the Secret Service on Linux), never in PushAs's files. Use
**Forget** on the account's SSH key tab to remove one. Removing an account
removes its token too.

## Install

Download the installer for your system from the
[releases page](https://github.com/LeonitHaskaj/PushAs-releases/releases):

| System | File |
| --- | --- |
| Windows 10/11 | `PushAs_x.y.z_x64-setup.exe` or `PushAs_x.y.z_x64_en-US.msi` |
| macOS 11+ | `PushAs_x.y.z_universal.dmg` |
| Linux | `.deb`, `.rpm` or `.AppImage` |

PushAs uses the `ssh` and `git` already on your computer and checks for them
at startup:

- **Windows:** OpenSSH (built into Windows 10 and later: *Settings › System ›
  Optional features › OpenSSH Client*) and [Git for Windows](https://git-scm.com).
  PuTTY/plink isn't supported. PushAs warns if `GIT_SSH` or `core.sshCommand`
  points at it.
- **macOS:** both come with the Xcode Command Line Tools
  (`xcode-select --install`).
- **Linux:** `git` and `openssh-client` (the .deb and .rpm depend on them).

The [GitHub CLI](https://cli.github.com) is optional. If it's installed,
`gh` follows the folder too: `gh pr create` in `~/work/api` opens the PR as
the Work account, and in `~/code/blog` as the personal one. You don't switch
anything. See [gh follows the folder](#gh-follows-the-folder).

## gh follows the folder

gh has one active account for every folder. To make it follow the folder,
PushAs adds a small `gh` function to your shell startup files, inside its
managed block:

- **Windows:** the Windows PowerShell profile, the PowerShell 7 profile (if
  `pwsh` is installed), and `~/.bashrc` for Git Bash.
- **macOS:** `~/.zshrc`, and `~/.bashrc` if you have one.
- **Linux:** `~/.bashrc`, and `~/.zshrc` if you have one.

In a bound folder the function asks gh for that account's token
(`gh auth token --user mira-acme`, read locally) and runs your command with
`GH_TOKEN` set to it, for that one command only. gh's active account never
changes, so two terminals in different folders don't affect each other.
Outside bound folders, for `gh auth …`, or if you set `GH_TOKEN` yourself, gh
runs as usual.

Sign in to each account once with `gh auth login`. If an account isn't signed
in, the function says so and gh uses its active account. The function works in
terminals you open after writing. It doesn't cover `cmd.exe` or apps that run
gh themselves, such as editor extensions. Use the **Switch gh to @user** button
for those. Turn it off with **Settings › GitHub CLI**: the next write removes
the function.

## First run

1. **Add account.** Enter a display name, GitHub username and commit email.
2. **Choose the folder** whose repos belong to this account.
3. **SSH key.** Generate one or pick an existing key. Add it to GitHub either
   by pasting a personal access token, or by copying the public key into
   *GitHub › Settings › SSH and GPG keys* yourself.
4. **Review and apply.** PushAs shows the exact config, backs up, writes it,
   and tests the connection: "GitHub recognizes you as @mira-acme".
5. Open **Health** and use **Fix all** for repos whose remotes still point at
   github.com or at another account.

### Personal access token

The token needs one permission:

- **Classic token:** the `admin:public_key` scope.
- **Fine-grained token:** *Account permissions › Git SSH keys: Read and write*.

Create it while signed in as the account you're adding the key to. PushAs
refuses a token that belongs to a different user.

## Troubleshooting

**"Permission denied (publickey)" on test.** The key isn't on that GitHub
account yet. Upload it, or paste the public key at
<https://github.com/settings/keys> while signed in as that account.

**"GitHub signed you in as @other".** That key is on a different GitHub
account. Each account needs its own key.

**Push still uses the wrong account.** The repo's remote probably points at
`github.com` instead of the alias. Health lists it. Fix it there or run
`git remote set-url origin git@github-work:owner/repo.git`.

**Commits have the wrong email.** Check with `git config user.email` inside the
repo. If the repo sets its own `user.email` (in `.git/config`), that wins over
the folder's identity. Health shows the command to remove it. PushAs doesn't
remove it for you.

**Something broke after a write.** Use **Settings › Backups › Restore** on the
entry from just before it. Backups are plain copies, so you can also copy them
back by hand.

