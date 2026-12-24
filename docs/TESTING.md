# Test results

English · [한국어](TESTING.ko.md)

## Test builds without authentication

- Only the Cargo feature `test-skip-auth` turns off authentication. A plain debug build does not.
- With the feature on, `ONESHOT_DEV_SKIP_AUTH` skips the authentication prompt.
- A release build with this feature needs `ONESHOT_ALLOW_TEST_SKIP_AUTH_RELEASE=1` (checked in `build.rs`). Use it for local tests only.
- The Xcode Release configuration refuses this feature.

## 0.8.20 security fix checks (2026-11-08)

| Test | Result |
|---|---|
| Signature requirement (same string checked with `codesign -R`) | Chrome (EQHXZ8M8AV), Edge (UBF8T346G9), Battle.net (G847MC6JZ5), Mac App Store app (Amphetamine): pass. Other team ID: refused. TextEdit: `anchor apple` pass |
| Fake app with a self-signed certificate | Not tested |
| Unit tests (port, number of dashes in launch options, letter case) | Pass |
| Typing with `auth: biometric/password` | Waits for a human test |

## Results (2026-11-05, macOS 26.5.1)

| Test | Result |
|---|---|
| 10 unit tests (domain compare, settings checks) | Pass |
| Chrome local login page: user ID and password | Pass. The server got the exact values (with special characters, Korean, and é) |
| Safari local login page | Pass |
| macOS standard password window (NSSecureTextField) | Pass |
| TextEdit (match by bundle ID) | Pass |
| Other domain / other app / wrong field type | No typing. Returns `fail` |
| Direct read with `security find-generic-password -w` | Blocked (keychain password prompt) |
| Read after a rebuild | Reads with no prompt (same certificate) |
| Battle.net app (CEF) | Pass (fake password, not submitted). Matches with the app + domain `account.battle.net`. The app does not tell the field type, so it needs `field_check: false` |
| Naver login (Chrome) | Pass (fake values, not submitted). When Tab moved focus to a button, 1shot refused to type the password |
| Global hotkey (Chrome local page) | Pass. ⌃⌥⌘U and ⌃⌥⌘P type the correct values. With no matching entry: `fail` and an alert sound. After a hotkey change, the new hotkey works |
| Direct download (dmg) | Pass. Gatekeeper blocks the first launch. After you allow it, the app removes the CLI quarantine, and the command line tool install button works |
| `auth: biometric/password` | Not tested. It needs a human fingerprint |
| `brew install --cask` (local tap) | Pass. Installs the app and the `1shot` command. Gatekeeper does not block them |
| UI: edit an entry, save, save the password, then type into Chrome | Pass |
| Personal info `info auto` (Safari, Chrome local Korean form with 15 fields) | Pass. Full name, mobile phone in 3 fields (list + 2 text fields), 3 lists for `[year] [month] [day]`, resident registration number front and back (password field), education list, gender radio button, consent check box, email, birthday in one `YYYY.MM.DD` field. The search field had no matching item, so 1shot did not type into it |
| Personal info date picker (`type=date`) | Not supported. In both browsers, the result of key input was not consistent. Returns `fail` |
| Field data that the browser gives (Safari, Chrome) | Readable: label, `aria-label`, `title`, placeholder, element id, text before the field, `legend`. Not readable: `autocomplete`, `name`, `maxlength`, `type=tel` |
