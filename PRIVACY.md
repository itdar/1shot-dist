# Privacy Policy

English · [한국어](PRIVACY.ko.md)

> This English text is a translation of the Korean original ([PRIVACY.ko.md](PRIVACY.ko.md)).

Effective date: 2026-12-24 · Applies to: the 1shot app and the `1shot` command line tool

## 1. Information we collect

1shot does not collect personal information.

- There is no sign-up, no account and no login.
- There are no usage statistics, no ad tracking and no error report uploads.
- The developer runs no server.

## 2. Information stored on your device

1shot stores the information below only on your device.

| Information | Location | Content |
|---|---|---|
| Entry settings | App-only keychain (service `1shot.meta`) | Entry ID, target app and domain, user ID |
| Passwords | App-only keychain (service `1shot`) | Passwords that you saved |
| Internal keys | The same keychain (service `1shot.meta`) | Activity log key, sync folder path and sync password |
| App settings | macOS user defaults (`dev.gino.1shot.app`) | Hotkeys, update check on or off, whether the first-launch guide was shown |

## 3. Information sent out

- **Update check (optional):** Up to once a day, 1shot asks `api.github.com` for the latest release data. The request header contains only the app name and version (`1shot/<version>`). The GitHub privacy policy applies. You can turn it off in Settings.
- **iCloud Keychain (on by default):** A new install uses iCloud Keychain. The app moves the data that an older version kept on this Mac to iCloud when it starts, after Touch ID. When on, 1shot copies entries and passwords to Apple iCloud Keychain. They sync to the devices on the same Apple Account. If you turn it off, 1shot keeps a copy on this Mac and keeps the iCloud copies. Apple end-to-end encryption and the Apple privacy policy apply.
- **Sync between devices (optional):** 1shot writes an encrypted vault file (`1shot-vault.age`) to a folder that you choose. If that folder is a git repository, 1shot pushes to your git remote. The vault file is encrypted with your sync password (age, scrypt). The 1shot developer does not access this file.
- 1shot sends nothing else.

## 4. Screen and input information

- Only when it types, 1shot uses the accessibility API to read the frontmost app, the type of the focused field and the web page address. 1shot does not store or send this information.
- 1shot does not record the screen or log key input.

## 5. Deletion

- In the app, **Settings > Data > Delete All Data**, or `1shot reset`, deletes all passwords, entries, internal keys and the activity log.
- `defaults delete dev.gino.1shot.app` deletes the app settings.
- You delete the vault file in the sync folder yourself.

## 6. Changes and contact

- If we change this policy, we write it in this file and in the release notes.
- Contact: https://github.com/itdar/1shot-dist/issues
