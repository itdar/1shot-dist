# 1shot user guide

English · [한국어](USAGE.ko.md)

A short introduction is in the [README](../README.md).

## Install

```bash
brew install --cask itdar/tap/1shot
```

- This installs `/Applications/1shot.app` (the management UI) and the `1shot` command.
- Requirements: Apple Silicon, macOS 14 or later
- The app has a Developer ID signature and Apple notarization.
- 1shot stores passwords and entries in an **app-only secure keychain**. Other programs cannot read or change them. By default, 1shot syncs them through **iCloud Keychain** with the Macs on the same Apple Account. You can turn this off in Settings.
- Accessibility permission is necessary for the app that runs `1shot fill` (Terminal, iTerm, the app that runs your agent), for 1shot, and for 1shot-cli. Location: System Settings > Privacy & Security > Accessibility

**Direct download:** Download `1shot-<version>.dmg` from [Releases](https://github.com/itdar/1shot-dist/releases/latest).

1. Open the dmg and drag `1shot.app` to `Applications`.
2. Open the app. Apple notarized the app, so it opens with no warning.
3. Click **Install Terminal Command** at the bottom left of the app. This makes a `1shot` link in `/opt/homebrew/bin` (when it is writable) or in `/usr/local/bin` (needs the administrator password).

Check:

```bash
1shot doctor
```

1shot keeps entries and passwords only in the app-only keychain. A build without the keychain entitlement (for example `cargo build`) does not run. Only `1shot doctor` runs, and it shows `keychain: MISSING`. To build from source, build the signed app with Xcode (`xcode/project.yml`).

## Management UI

Open `1shot.app`. You can also open it from the key icon in the menu bar. In Spotlight, you can find it with `1shot`, `원샷`, `1샷` or `1tit` (1샷 typed on a Korean keyboard in English mode), after you run the app once.

- Add, edit and delete entries. Click **Add > Login item** and the input screen opens at once. Enter the ID, target, user ID, password and authentication mode on one screen, then click **Save** once (Touch ID once for the entry and once for the password).
- Target: an app (you can pick from the list of running apps), a web domain, or both
- Save and delete passwords. The UI never shows a saved value again.
- Help menu and About window: 1shot Help, Report a Problem…, Sponsor 1shot (GitHub Sponsors)
- Authentication mode, field type check, app signature check (Team ID filled in automatically)
- About window, update check, open at login, first-launch guide, settings backup/restore, Delete All Data, sync between devices
- 7 languages: English, Korean, Spanish, French, German, Russian, Japanese (follows the system language. You can change it in Settings)
- Copy the commands for the agent
- **1shot button next to the field**: appears next to a login field in the browser. It shows one row per action, from top to bottom. On a saved site it shows **⇧⌘1 Type**, **⇧⌘2 Edit** and **⇧⌘9 Info**. On a site with no entry it shows **⇧⌘1 Save** and **⇧⌘9 Info**.
  - A login field is a password field, a field near a password field, or a user ID field. A user ID field has a placeholder, label or id such as `id`, `user_id`, `email` or `아이디`. A user ID field counts only when a user ID is saved for the site.
  - Fields that are not login fields, such as search boxes, do not get the login button. If a personal info item names the site, they get only the **⇧⌘9 Info** button.
- **Type info** ⇧⌘9: opens the personal info list in any field. The list opens at the place of the button. Items for this site come first, then items for any site. The item that the field asks for (the pick of `info auto`) is at the top, marked **Suggested**. More than 8 items scroll. If no info is saved, the list shows one row that opens the personal info page of the 1shot window. The list closes when you move to another field, click ×, or press the hotkey again. ⇧⌘3 to ⇧⌘6 are not used: macOS uses them for screenshots.
- **Login failure check**: if you press ⇧⌘1 again on the same login field within 90 seconds after typing, the menu "Did the login just fail?" appears. Pick **Change password…** or **Type again**.
- **One hotkey** ⇧⌘1: in a login field, types the user ID or the password to fit the field. If there is no entry, it opens the save window. In other fields of a web page, it opens the personal info list. You can change it in Settings. Separate hotkeys are in "Advanced hotkeys" in Settings (off by default).
  - When you press it, 1shot finds the entry that matches the current screen (app, web domain) and types. The most specific entry wins (app + domain > only one of them).
  - If no entry matches, or several entries match at the same level, 1shot does not type and plays an alert sound. The result shows in the menu and in the Settings window.
  - To use the hotkey, **1shot.app** needs accessibility permission ("Request Permission…" in the Settings window).

## Use

**1. Make an entry.** The easiest way: open the login page, run the command below, then click the user ID field within 3 seconds. 1shot reads the app, the domain and the code signature, makes the entry, and asks for the password.

```bash
1shot new
```

In the app, the easiest way is the **Save** button next to the field. To write it by hand, use the UI or `1shot import --yaml`. Do not put the password in it.

```yaml
entries:
  - id: battlenet
    match: { app: net.battle.app, team: G847MC6JZ5, domain: account.battle.net }  # bundle ID only. App entries must have team
    user: me@example.com
    auth: none                       # none | biometric | password
    field_check: false               # Battle.net (CEF) does not tell the field type
  - id: naver
    match: { domain: nid.naver.com } # exact host only, https only, known browsers only
    user: myid
    auth: biometric
```

**2. Save the password.** A human types it in the UI or in the terminal. It does not show on the screen.

```bash
1shot add naver
```

To also use two-step verification codes (TOTP), save the secret (or the `otpauth://` URI) that you got when you added the account to an authenticator app.

```bash
1shot add naver --otp
```

**3. Type.** These are the commands for the agent. Click the field first. `auto` finds the entry that matches the current screen by itself.

```bash
1shot auto user
1shot auto pass
1shot auto otp
```

**4. Connect the agent (Claude Code).** This installs the skill and the permission rules. The agent can use only `auto`, `fill` and `check`. Commands that change settings and writes to the settings and log files are denied.

```bash
1shot agent claude --dry-run   # shows only the changes
1shot agent claude
```

| Command | Action |
|---|---|
| `1shot add <id> [--stdin] [--otp]` | Saves the password (or with `--otp`: the TOTP secret) in the keychain (needs authentication) |
| `1shot auto user\|pass\|otp` | Finds the entry that matches the current screen and types. Agents and hotkeys use it |
| `1shot fill <id> user\|pass\|otp` | Checks, authenticates and types with the given entry |
| `1shot check <id> [user\|pass\|otp]` | Only checks. Does not type |
| `1shot capture [--wait N]` | Shows the current focus (app, signature, page, field type) and a suggested entry as JSON |
| `1shot new [<id>] [--wait N] [--user U]` | Makes an entry from the current focus and asks for the password (needs authentication) |
| `1shot log [-n N] [--json]` | Shows the activity log and the integrity check result |
| `1shot log --clear` | Clears the whole activity log (needs authentication) |
| `1shot agent claude [--dry-run]` | Installs the Claude Code skill and permission rules |
| `1shot info list \| fill <id> \| get <id>` | List, type and read personal info (see below) |
| `1shot info set <id> \| rm <id>` | Save and delete personal info (needs authentication) |
| `1shot list` | Shows entries, whether a password is saved, and the protection level |
| `1shot rm <id>` | Deletes the entry, the password and the verification code secret at once (one authentication) |
| `1shot rm <id> --password` / `--otp` | Deletes only that secret and keeps the entry (needs authentication) |
| `1shot doctor` | Shows the permission state and the current focus |
| `1shot export` / `1shot import [--yaml]` | Reads and writes entries (the UI uses them, no passwords). import needs authentication. When a stored secret will be used in a new place (typing target change, looser personal info reveal rule, new domain), the authentication prompt names that target. More than 5 at once is refused |
| `1shot sync setup <folder> \| push \| pull \| status \| off` | Sync between devices (see below) |
| `1shot store status` / `1shot store icloud on\|off` | Storage location and iCloud Keychain sync (needs authentication) |
| `1shot reset` | Deletes all passwords, internal keys and the entries (needs authentication) |

"Needs authentication" means Touch ID or the Mac password. The agent cannot pass this step. So the agent cannot change settings or send passwords to a different place.

### Entry options

| Key | Meaning |
|---|---|
| `match.app` | Bundle ID of the frontmost app. The app name is not compared. `{mac: ..., win: ...}` also works |
| `match.team` | Team ID of the app's code signature, or `apple` for an Apple app. Stops fake apps. **Required for app entries** (without it, typing is refused). Only Team IDs from certificates that Apple issued (Developer ID, Mac App Store) are accepted |
| `match.domain` | Exact host of the page that holds the focused field. Without `match.app`, 1shot types only in known browsers (Safari, Chrome, Edge, Firefox, Brave, Arc). For a page on a port that is not the default (443), add the port, as in `nas.example.com:5001`. An entry with no port does not type into a page on a different port. For `localhost`, `127.0.0.1` and `[::1]`, an entry with no port matches only the default port (443, or 80 for http). `1shot list` and `1shot doctor` show a note for such an entry |
| `match.path` | Limits the page path (for example `/login`) |
| `user` | User ID |
| `auth` | `none` (default) · `biometric` · `password`. For important accounts, use `biometric` or `password` (see protection levels below) |
| `field_check` | Field type check (default `true`) |
| `submit` | Presses Return when the login is typed: after the password, or after the ID on a page with no password field (default `true`) |

## Save while you type

Save at login time, with no browser extension.

1. When you click the password field of a site that is not in 1shot, the **⇧⌘1 Save** button appears next to the field.
2. Click the button (or press ⌥⌘1). A small window opens below the field. Type the user ID and password in this window, not in the site, and press Return.
3. After Touch ID, 1shot saves them and types them into the page for you.

- Sign up: pick **Make a strong password (sign up)**. 1shot makes a password, saves it and types it (also into the confirm field).
- If the password changed, pick **Replace the saved password** in the same window.
- macOS does not let other apps read what you type into a site's password field. So 1shot does not save what you typed into the site directly. It saves only what you typed into the 1shot window.

## Setup guide (first launch)

On the first launch, 1shot shows a setup guide. You can skip each step and close the guide at any time. To see it again, go to **Settings > General > Setup guide > Show Again…**.

1. **Permissions**: Accessibility for 1shot and 1shot-cli, and the terminal command.
2. **Import logins**: straight from a browser, or from a CSV export (see below).
3. **App logins and shortcuts**: how to save from the 1shot button next to a login field, the shortcuts, and **Add a Login…** for an app.
4. **Terminal**: `1shot connect git`, `1shot connect ssh` and `1shot connect sudo` (the Mac login password for sudo). This step shows only when your 1shot has the `connect` command.
5. **Personal info**: the same screen as **Enter my info at once**.
6. **AI agent**: installs the Claude Code skill and permission rules (`1shot agent claude`).
7. **Finish**: sharing with other Macs (iCloud Keychain).

## Import from another app

In the app, use **Import logins from another app…**. You see the list and pick the logins, then import with one Touch ID.

**Straight from a browser (no CSV file).** Chrome, Edge, Brave, Arc, Vivaldi and Chromium are read directly. Click the browser name in the import window.

1shot reads a temporary copy of the browser's password files ("Login Data" and "Login Data For Account" in each profile), so the browser can stay open. The copy is deleted at once. To decrypt the passwords, 1shot reads the browser's keychain item (for example "Chrome Safe Storage"). macOS asks whether 1shot-cli can read it: click **Allow**. Then Touch ID or your Mac password confirms the import. Only https web logins are imported. A login that is already saved (same host and user ID) is left out.

**From a CSV file.** Export the passwords to a CSV file, then pick the file in the import window.

| App | Export |
|---|---|
| Chrome | Settings > Passwords and autofill > Google Password Manager > Settings > Export passwords |
| Safari / Passwords | macOS 15 or later: Passwords app > File > Export All Passwords to File… · macOS 14: Safari > File > Export > Passwords… |
| Firefox | `about:logins` > … menu > Export Passwords… |
| 1Password | File > Export > choose the account > file format CSV |
| Bitwarden | File > Export vault > file format .csv (web vault: Tools > Export vault) |

Apple Passwords (Safari) has no interface that lets another app read the saved passwords. Its data is in iCloud Keychain, which only Apple's apps can read. So the CSV export is the only way to bring them into 1shot.

The CSV file contains the passwords as plain text, so delete it after import (the app offers to move it to the Trash). Empty the Trash too.

## Personal info (form filling)

Store information that you do not want to expose, such as address, phone number, education, career and certificates. The agent sees **only the list**. You decide for each item whether the agent can see the value.

```bash
1shot info set addr --label "Home address" --domain www.applyhome.co.kr   # asks for the value in the terminal (not shown on the screen)
1shot info set career --label "Career summary" --reveal allow --stdin < career.txt
1shot info list           # for agents: only id, name, kind and rule
1shot info auto           # for agents: reads the field label, picks the matching item (and part), and types
1shot info fill addr      # for agents: types into the focused field
1shot info get career     # for agents: prints allow items only (ask items after Touch ID)
1shot info get            # for agents: prints all allow items as one JSON
```

| `reveal` | Agent | Use for |
|---|---|---|
| `type` (default) | Cannot see the value. Can only type it with `info fill` | Address, phone number, birth date |
| `ask` | `info get` after Touch ID approval | Family details |
| `allow` | Reads it with `info get` | Career, certificates (for writing a cover letter) |

- Targets: text fields, password fields, lists (`select`), radio buttons and check boxes on https pages in known browsers. Date pickers (`type=date`) are not supported.
- Lists: 1shot types the value to pick an option, then checks that the picked option is the same as the value. If the numbers are the same, as in `03` and `3월`, 1shot treats them as the same value.
- Radio buttons: 1shot clicks the button whose name is the same as the value. Check boxes: on if the value is `예`/`yes`/`1`, off if it is `아니오`/`no`/`0`.
- If you set `--domain`, 1shot types into that site only, with no approval. If you do not set it, a Touch ID window with the site name opens each time 1shot types.
- A value typed into a normal text field shows on the screen. An agent that can see the screen can read it after typing ([SECURITY.md](../SECURITY.md) remaining risk 10).
- You can also manage items in the **Personal info** screen of the app.
- To type an item yourself: click a form field and press ⇧⌘1 or ⇧⌘9. Click an item in the list. The **Suggested** item at the top is typed with `info auto`. Other items are typed with `info fill <id>`.

### Parts and formats (`--part`, `--format`)

The kind of the value (`kind`) sets the parts. If you do not set the kind, 1shot guesses it from the id and name (`phone`, `birth`, "주민등록번호" and so on). You can set it with `1shot info set <id> --kind phone`.

| `kind` | Parts | Example (values `010-1234-5678`, `1990-01-02`, `900102-1234567`) |
|---|---|---|
| `phone` | 3 | `--part 2` → `1234` |
| `date` | 3 (year, month, day) | `--part 2` → `01`, `--part 2 --format nozero` → `1` |
| `rrn` | 2 (first 6 digits, last 7 digits) | `--part 2` → last 7 digits (also typed into password fields) |
| `text` | Parts split by `-` `.` `/` and spaces | |

`--format`: `digits` (digits only), `dash`, `dot`, `slash`, `space`, `plain` (no separator), `nozero` (remove leading zeros). Separate several with commas. Example: `1shot info fill birth --format dot,nozero` → `1990.1.2`.

### `info auto`

The agent clicks a field and runs `1shot info auto`. 1shot reads the field label, description, placeholder, the text before the field, the table header and the element id, then picks an item.

- In a row of fields with only symbols between them, such as `[010] - [1234] - [5678]`, 1shot picks the part by position. The same applies to `[1990]년 [1]월 [2]일`.
- Words such as "가운데 자리" (middle digits), "뒷자리" (last digits) and "연도" (year), or a number in the id such as `hp2`, also pick the part.
- If the placeholder is `YYYY.MM.DD`, `010-0000-0000` or "'-' 없이 숫자만" (digits only, without '-'), 1shot types in that format.
- If no item matches, or two or more match, 1shot does not type. It returns `fail: <reason>` and the candidates. The agent picks one with `info fill <id>`.
- `--dry-run`: shows only the pick result. Does not type.

Browsers do not give the `autocomplete`, `name` and `maxlength` attributes through the accessibility API, so 1shot does not use them.

## Terminal (ssh, sudo, git)

1shot can also give a password to a program in the terminal. The agent never sees the password. 1shot gives it only to the program that the entry names, after it checks that program.

**1. Make a terminal entry.** In the app: **+ > Terminal Entry (git, ssh, sudo)…**. Choose the kind, enter the server, user name and password, and keep **Also connect** on. One Touch ID (or Mac password) saves the entry and connects the tool (step 2). The setup guide has the same screen. A terminal entry has `match.terminal` and no app or domain. It never types into a window, and a window entry never goes to a terminal program. Other programs and scripts use the terminal:

```bash
1shot new myserver --terminal --cmd ssh --host srv.example.com --user me
1shot new github --terminal --cmd git --host github.com --user me   # the password is a personal access token
1shot new mac --terminal --cmd sudo                                   # your Mac login password
1shot new registry --terminal --cmd /usr/local/bin/docker             # other programs get a pin
```

Or with `1shot import --yaml`:

```yaml
entries:
  - id: myserver
    match: { terminal: { cmd: ssh, host: srv.example.com } }   # host may have a port: srv.example.com:2222
    user: me
  - id: mac
    match: { terminal: { cmd: sudo } }
    auth: password                                             # required for sudo and su
  - id: registry
    match:
      terminal:
        cmd: /usr/local/bin/docker
        pin: ABCDE12345                                        # apple | Team ID | sha256:<hex of the file>
        args: [login, --password-stdin]                        # the command line must start with these
```

| Key | Meaning |
|---|---|
| `terminal.cmd` | `ssh`, `sudo`, `su`, `git`, or a full program path. Without `pin`, only Apple's `/usr/bin/ssh`, `/usr/bin/sudo`, `/usr/bin/su` and Apple's git (Command Line Tools or Xcode) are trusted |
| `terminal.host` | ssh and git: the server. Required for them |
| `terminal.pin` | For other programs: `apple`, a Team ID, or `sha256:<hex>` of the program file. A program update changes the hash: pin it again |
| `terminal.script_pin` | `sha256:<hex>` of the script that a pinned interpreter (node, python) runs as its first argument |
| `terminal.args` | The command line after the program must start with these words. Needed for `run --stdin` |

**2. Use it. There are two ways.**

**A. Connect the tools (once, needs Touch ID).** Then the tools ask 1shot by themselves.

```bash
1shot connect git     # git credential helper for the hosts of git entries
1shot connect ssh     # SSH_ASKPASS (only where there is no terminal, as for agents)
1shot connect sudo    # SUDO_ASKPASS: run `sudo -A <command>`
1shot connect ssh --undo
```

- `connect git` writes `credential.https://<host>.helper` in `~/.gitconfig`. It also turns off the other helpers for that host (for example `osxkeychain`), because git gives the password to every helper after a login. Run it again after you add a git entry.
- `connect ssh` and `connect sudo` write `~/.config/1shot/bin/askpass`, `~/.config/1shot/terminal.sh`, and one line in `~/.zshrc` (or `~/.bash_profile`). Open a new terminal or restart the agent after this.

**B. Run the command through 1shot.** No setup is necessary.

```bash
1shot run myserver -- ssh me@srv.example.com uptime
1shot run mac -- sudo -k softwareupdate -l
1shot run github -- git push
1shot run registry --stdin -- /usr/local/bin/docker login --password-stdin -u me registry.example.com
```

- 1shot starts the program on a new terminal. When the program asks for the password (input not shown, line by line), 1shot types the password one time. If the program asks again (wrong password), 1shot stops it.
- The output of the program shows. The password does not. The exit code is the exit code of the program.
- `--stdin` writes the password to the standard input of the program one time. It is only for pinned programs with `terminal.args`.
- Give ssh a remote command. There is no terminal for an interactive shell.

**Checks before the password leaves 1shot**

1. The program file is Apple's tool, or matches `pin`. The running program is that file (the code hash that the kernel holds).
2. The program was not started with variables that load other code (`DYLD_*`, `NODE_OPTIONS`, `PYTHONPATH` and so on). For git also `GIT_TRACE*`, `GIT_SSL_*`, `SSL_CERT_*`.
3. ssh: the ssh process has exactly one connected TCP socket, to `host`. That socket is not on fd 0, 1 or 2. 1shot reads the ssh options like getopt does, also after the destination. `ProxyCommand`, `ProxyJump` and `-J` are refused.
4. git: only Apple's `git-remote-https` gets the password, for an https URL on `host`. The TLS check is on (`http.sslVerify`, `http.sslCAInfo`, `http.curloptResolve`), no other credential helper is set for the host, and no git settings file changed after git started. `git credential fill` is refused.
5. askpass and git-credential: the parent of 1shot is that program, and no other process can read the answer pipe. A changed `askpass` script that copies the answer is refused. The `askpass` script path must be absolute. These two modes accept only programs with the hardened runtime, library validation, or a platform binary.
   - A pinned script that changed at or after the process start is refused.
   - 1shot checks the running code with one `SecStaticCode` check and the kernel cdhash.
   - Xcode git is accepted only at the `xcode-select -p` path or in root-owned folders. 1shot does not treat `/System/Volumes` as sealed.
6. run: no other process can read the new terminal. The prompt asks for the user of the entry.
7. The entry's `auth` (Touch ID or the Mac password). sudo and su entries must have `auth`.
8. The activity log records every answer and every refusal, with the program and the host.

**Limits:** Homebrew git is not supported for `connect git` and askpass (its `git-remote-https` is a different file). Homebrew tools and other pinned tools do not pass the askpass and git-credential check. Use `1shot run <id> -- <cmd>` for them. Do not pin a program that writes the password to a file the agent can read (for example `docker login` without a credential store writes `~/.docker/config.json`). See [SECURITY.md](../SECURITY.md).

| Command | Action |
|---|---|
| `1shot run <id> [--stdin] -- <cmd> [args...]` | Starts the program and gives it the password of a terminal entry |
| `1shot connect git\|ssh\|sudo [--undo]` | Makes the tool ask 1shot for passwords (needs authentication) |
| `1shot new [<id>] --terminal --cmd <cmd> [--host H] [--user U]` | Makes a terminal entry. Other programs get a pin (needs authentication) |

## Sync between devices

**Macs with the same Apple ID:** iCloud Keychain sync is the default. A new install of 1shot starts in iCloud mode. To keep the data on this Mac only, turn off **Sync through iCloud Keychain** in Settings > Storage.

**Upgrade from an older version.** The data that an older version kept on this Mac stays on this Mac. When the app starts, it shows a Touch ID prompt. If you confirm, 1shot moves the data to iCloud. If iCloud has another value for an ID, 1shot moves nothing and shows those IDs. Then turn on iCloud yourself in Settings > Storage (see "Turn on" below). If you cancel, the app asks again at the next start. To keep the data on this Mac only, click **Keep on This Mac Only** in Settings > Storage, or run `1shot store icloud off`. Until the move, 1shot uses the data of this Mac. During the move, other 1shot commands can fail for a short time with "not stored". If this occurs, run them again.

**One at a time.** Commands that change data (add, delete, import, storage change, sync) run one at a time. If another command waits for Touch ID or git, a command waits up to 60 seconds, then fails. Automatic sync does not wait and runs again later. Typing (`fill`, `auto`) and terminal passwords do not wait.

**How iCloud mode works.** Each item has an iCloud copy and a copy for this Mac. 1shot uses the copy that matches the current mode.

1. Turn on: 1shot adds the entries and passwords that are only on this Mac to iCloud. If iCloud has the same ID with other values, 1shot keeps the iCloud entry and password, deletes the value of this Mac, and shows those IDs. The entries of other Macs do not change. Then 1shot sets the mode and deletes the copies on this Mac.
2. Turn off: 1shot copies the iCloud items to this Mac. Then 1shot sets the mode and keeps the iCloud copies. After that, this Mac ignores iCloud changes. Other Macs keep their iCloud copies.
3. To remove items from iCloud, delete them on a Mac that is in iCloud mode. A delete in iCloud deletes the item on every Mac.
4. If the change stops halfway, the old mode stays. Run the command again to finish.
5. **Delete All Data** (`1shot reset`) with iCloud on deletes on every Mac. With iCloud off, it deletes only the data of this Mac, and the iCloud copies stay for the other Macs. In both cases the mode setting stays. If you delete before the move and iCloud copies stay, 1shot sets this-Mac mode.
6. The keychain reads fail while the Mac is locked. Automatic sync then fails and runs again later.

**Other cases:** Use the wizard in Settings > Sync Between Devices. On the first Mac, click **Start new…** (pick a folder, keep the recovery code). On the other Macs, click **Join sync from another Mac…** (same folder, the recovery code). After that, 1shot uploads and downloads automatically. When you join, Touch ID asks once each for setup, download and the first upload. The **Copy** button for the recovery code puts it only on the clipboard of this Mac and clears it after 30 seconds.

With commands: keep one encrypted vault file (`1shot-vault.age`) in a shared folder. The folder can be anything: a git repository, iCloud Drive, Dropbox, Syncthing and so on. If the folder is a git repository, 1shot runs pull, commit and push automatically. Automatic push uses `/usr/bin/git` with a clean environment and no hooks. It pushes `HEAD` to the upstream remote and branch of the current branch (`origin` when there is none), and only to the push address that a person approved at `sync setup` or in a Touch ID push.

```bash
1shot sync setup ~/Library/Mobile\ Documents/com~apple~CloudDocs/1shot   # once on each device, with the same sync password
1shot sync push    # this device's entries and passwords to the vault file (run it yourself once after setup)
1shot sync pull    # the vault file to this device
```

- Encryption: age (scrypt). The sync password must have 12 characters or more.
- push and pull need authentication. The authentication prompt shows the target folder.
- After setup, you must run the first push yourself (Touch ID). Before that, no automatic upload happens. After an upgrade, run one manual `1shot sync push` before automatic push works again. `1shot sync status` and the app tell you when this is necessary.
- 1shot decides which file is newer with a generation counter and the file hash, not with clocks.
- `sync pull` is all-or-nothing. If it fails, 1shot rolls back.
- If another device changed the vault file after your last pull, push is refused (`--force` overwrites). `--force` cannot be used with automatic upload (`--auto`).
- If the vault file in the folder is older than the last one this Mac saw, 1shot does not pull it. The app shows a warning and a **Replace with the data of this Mac…** button (`1shot sync push --force`).
- The git remote must have exactly one push address.
- You can also do this in Settings > Sync Between Devices in the app.

## Sync methods compared

| Method | For | Setup |
|---|---|---|
| iCloud Keychain | Macs on the same Apple Account | Settings > Storage > Sync through iCloud Keychain |
| Encrypted vault file | Any folder: git, iCloud Drive, Dropbox and so on (also other accounts and other OSes) | `1shot sync setup <folder>` |

## Protection levels (macOS)

> [!IMPORTANT]
> With the default `none`, the agent types with no human check. 1shot types only into the matching app, domain and field. But when these checks are tricked (see the remaining risks), a human has no chance to stop it. For important accounts such as bank, email, work and cloud, change it to **`biometric` (Touch ID) or `password` (Touch ID or Mac password)**. In the app, pick it in **Authentication when typing** on the entry.

| `auth` | When typing | Agent reads directly with the `security` command |
|---|---|---|
| `none` | Types with no authentication | Blocked (keychain password prompt opens) |
| `biometric` | Types after Touch ID authentication | Blocked |
| `password` | Types after Touch ID or Mac password authentication | Blocked |

## `fill` steps

1. Waits until you release the hotkey modifier keys (⌃⌥⌘ and so on).
2. Checks that the bundle ID of the frontmost app is the same as `match.app`.
3. Checks that the URL of the web page (or iframe) that holds the focused field is the same as `match.domain`. Both the host and the port must match.
4. Checks the code signature. If `match.team` is set, it must be that team. For an entry with only a domain, it must be the team of a known browser. Apple must have issued the certificate. A browser started with dangerous launch options (`--remote-debugging-port`, `--proxy-server` and so on, any number of dashes) is refused.
5. Checks the field type. `pass` goes only into password fields, `user` only into text fields, `otp` only into text or password fields.
6. Authenticates as the `auth` setting says (`pass`, `otp`).
7. Reads the value from the keychain, with user interaction turned off.
8. Checks steps 2 to 5 again, because the authentication prompt can change the focus.
9. Locks the focused field and types. For each character, it checks that the field is the same. If the focus moves to a different app, it stops. It clears the value from memory.
10. Writes the result to the activity log.

## Limits

- 1shot cannot fully stop malicious programs in the same user account. This tool is a safeguard against accidents.
- Entries are in the app-only keychain. Other programs cannot read or change them.
- Some apps do not give field information through the accessibility API. For those apps, set `field_check: false`. Then 1shot does not check the field type.
- If a field reports the same wrong length two times after typing, 1shot stops the fill.
- Anti-cheat programs can refuse synthetic key input.
- Windows is not supported yet. The plan is in `PLAN.md`.
