# 1shot 사용 설명서

[English](USAGE.md) · 한국어

짧은 소개는 [README](../README.ko.md)에 있습니다.

## 설치

```bash
brew install --cask itdar/tap/1shot
```

- `/Applications/1shot.app`(관리 UI)과 `1shot` 명령이 설치됩니다.
- 요구 사항: Apple Silicon, macOS 14 이상
- Developer ID로 서명하고 Apple 공증(notarization)을 받았습니다.
- 비밀번호와 항목은 **앱 전용 보안 키체인**에 저장합니다. 다른 프로그램은 읽거나 바꿀 수 없습니다. 기본으로 **iCloud 키체인**으로 같은 Apple 계정의 Mac과 동기화합니다. 설정에서 끌 수 있습니다.
- 손쉬운 사용 권한은 `1shot fill`을 실행하는 앱(Terminal, iTerm, 에이전트 실행 앱), 1shot, 1shot-cli에 필요합니다. 설정 위치: 시스템 설정 > 개인정보 보호 및 보안 > 손쉬운 사용

**직접 다운로드:** [Releases](https://github.com/itdar/1shot-dist/releases/latest)에서 `1shot-<버전>.dmg`를 받으세요.

1. dmg를 열고 `1shot.app`을 `Applications`로 끌어 놓습니다.
2. 앱을 엽니다. 공증받은 앱이라 경고 없이 열립니다.
3. 앱 왼쪽 아래의 **터미널 명령 설치**를 누릅니다. `/opt/homebrew/bin`(쓰기 가능할 때) 또는 `/usr/local/bin`(관리자 암호 필요)에 `1shot` 링크를 만듭니다.

확인:

```bash
1shot doctor
```

1shot은 항목과 비밀번호를 앱 전용 키체인에만 저장합니다. 키체인 권한(entitlement)이 없는 빌드(예: `cargo build`)는 실행되지 않습니다. `1shot doctor`만 실행되고, `keychain: MISSING`을 보여 줍니다. 소스에서 빌드하려면 Xcode로 서명된 앱을 빌드하세요(`xcode/project.yml`).

## 관리 UI

`1shot.app`을 여세요. 메뉴 막대의 열쇠 아이콘에서도 열 수 있습니다. Spotlight에서는 `1shot`, `원샷`, `1샷`, `1tit`(한글 자판을 영문 상태로 친 1샷)으로 찾을 수 있습니다(앱을 한 번 실행한 뒤).

- 항목 추가, 수정, 삭제. **추가 > 로그인 항목**을 누르면 입력 화면이 바로 열립니다. ID, 대상, 아이디, 비밀번호, 인증 방식을 한 화면에서 넣고 **저장**을 한 번 누릅니다(Touch ID는 항목과 비밀번호에 한 번씩).
- 대상 선택: 앱(실행 중인 앱 목록에서 고를 수 있음), 웹 도메인, 또는 둘 다
- 비밀번호 저장과 삭제. UI는 저장한 값을 다시 보여 주지 않습니다.
- 도움말 메뉴와 정보 창: 도움말, 문제 신고, 1shot 후원하기(GitHub Sponsors)
- 인증 모드, 칸 종류 검사, 앱 서명 확인(Team ID 자동 채움)
- 정보 창, 업데이트 확인, 로그인 시 실행, 첫 실행 안내, 설정 백업/복원, 모든 데이터 삭제, 기기 간 동기화
- 7개 언어: 영어, 한국어, 스페인어, 프랑스어, 독일어, 러시아어, 일본어 (시스템 언어를 따릅니다. 설정에서 바꿀 수 있습니다)
- 에이전트가 실행할 명령 복사
- **칸 옆 1shot 버튼**: 브라우저의 로그인 칸 옆에 붙습니다. 기능마다 한 줄씩 세로로 나옵니다. 저장된 사이트는 **⇧⌘1 입력**, **⇧⌘2 수정**, **⇧⌘9 정보**이고, 없는 사이트는 **⇧⌘1 저장**, **⇧⌘9 정보**입니다.
  - 로그인 칸은 비밀번호 칸, 비밀번호 칸 가까이에 있는 칸, 또는 아이디 칸입니다. 아이디 칸은 placeholder, 라벨, id가 `아이디`, `id`, `user_id`, `email` 같은 이름인 칸입니다. 아이디 칸은 그 사이트에 아이디가 저장되어 있을 때만 해당합니다.
  - 검색창처럼 로그인 칸이 아닌 칸에는 로그인 버튼이 나오지 않습니다. 그 사이트를 지정한 개인정보 항목이 있으면 **⇧⌘9 정보** 버튼만 나옵니다.
- **정보 입력** ⇧⌘9: 칸 종류와 관계없이 개인정보 목록을 엽니다. 목록은 버튼 자리에 뜹니다. 이 사이트를 지정한 항목이 먼저 나오고, 모든 사이트용 항목이 다음에 나옵니다. 칸이 묻는 항목(`info auto`가 고른 항목)은 맨 위에 **추천**으로 나옵니다. 8개가 넘으면 스크롤합니다. 저장된 정보가 없으면 목록에 한 줄이 나옵니다. 이 줄을 누르면 1shot 창의 개인정보 화면이 열립니다. 다른 칸으로 옮기거나, ×를 누르거나, 단축키를 다시 누르면 닫힙니다. ⇧⌘3부터 ⇧⌘6까지는 macOS 스크린샷 키라서 쓰지 않습니다.
- **로그인 실패 확인**: 입력한 뒤 90초 안에 같은 로그인 칸에서 ⇧⌘1을 다시 누르면 "방금 로그인이 안 됐나요?" 메뉴가 뜹니다. 비밀번호 바꾸기 또는 다시 입력을 고릅니다.
- **단축키 하나** ⇧⌘1: 로그인 칸에서는 칸에 맞게 아이디나 비밀번호를 입력하고, 항목이 없으면 저장 창을 엽니다. 웹 페이지의 다른 칸에서는 개인정보 목록을 엽니다. 설정에서 바꿀 수 있습니다. 개별 단축키는 설정의 "고급 단축키"에 있습니다(기본 꺼짐).
  - 누르면 지금 화면(앱, 웹 도메인)에 맞는 항목을 찾아서 입력합니다. 가장 구체적인 항목(앱 + 도메인 > 하나만)이 이깁니다.
  - 맞는 항목이 없거나 같은 수준으로 여러 개면 입력하지 않고 경고음을 냅니다. 결과는 메뉴와 설정 창에 보입니다.
  - 단축키를 쓰려면 **1shot.app**에 손쉬운 사용 권한이 필요합니다(설정 창의 "권한 요청…").

## 사용

**1. 항목을 만듭니다.** 가장 쉬운 방법: 로그인 페이지를 열고 다음을 실행한 뒤 3초 안에 아이디 칸을 클릭하세요. 앱, 도메인, 코드 서명을 읽어서 항목을 만들고, 비밀번호를 묻습니다.

```bash
1shot new
```

앱에서는 칸 옆의 **1shot에 저장** 버튼을 쓰는 것이 가장 쉽습니다. 직접 적으려면 UI나 `1shot import --yaml`을 씁니다. 비밀번호는 넣지 않습니다.

```yaml
entries:
  - id: battlenet
    match: { app: net.battle.app, team: G847MC6JZ5, domain: account.battle.net }  # 번들 ID만 씁니다. 앱 항목은 team이 꼭 필요합니다
    user: me@example.com
    auth: none                       # none | biometric | password
    field_check: false               # Battle.net(CEF)은 칸 종류를 알려 주지 않습니다
  - id: naver
    match: { domain: nid.naver.com } # 정확히 같은 호스트만, https만, 알려진 브라우저에서만
    user: myid
    auth: biometric
```

**2. 비밀번호를 저장합니다.** 사람이 UI나 터미널에서 직접 입력합니다. 화면에 표시되지 않습니다.

```bash
1shot add naver
```

2단계 인증 코드(TOTP)도 쓰려면 인증 앱에 등록할 때 받은 비밀값(또는 `otpauth://` URI)을 저장합니다.

```bash
1shot add naver --otp
```

**3. 입력합니다.** 에이전트가 실행할 명령입니다. 먼저 해당 칸을 클릭하세요. `auto`는 지금 화면에 맞는 항목을 스스로 찾습니다.

```bash
1shot auto user
1shot auto pass
1shot auto otp
```

**4. 에이전트를 연결합니다 (Claude Code).** skill과 권한 규칙을 설치합니다. 에이전트는 `auto`, `fill`, `check`만 쓸 수 있고, 설정을 바꾸는 명령과 설정·기록 파일 쓰기는 거부됩니다.

```bash
1shot agent claude --dry-run   # 바뀔 내용만 봅니다
1shot agent claude
```

| 명령 | 동작 |
|---|---|
| `1shot add <id> [--stdin] [--otp]` | 비밀번호(또는 `--otp`: TOTP 비밀값)를 키체인에 저장합니다 (인증 필요) |
| `1shot auto user\|pass\|otp` | 지금 화면에 맞는 항목을 찾아서 입력합니다. 에이전트와 단축키가 씁니다 |
| `1shot fill <id> user\|pass\|otp` | 정한 항목으로 검사, 인증, 입력을 합니다 |
| `1shot check <id> [user\|pass\|otp]` | 검사만 합니다. 입력하지 않습니다 |
| `1shot capture [--wait N]` | 지금 포커스(앱, 서명, 페이지, 칸 종류)와 추천 항목을 JSON으로 보여 줍니다 |
| `1shot new [<id>] [--wait N] [--user U]` | 지금 포커스로 항목을 만들고 비밀번호를 받습니다 (인증 필요) |
| `1shot log [-n N] [--json]` | 입력 기록과 무결성 검사 결과를 보여 줍니다 |
| `1shot log --clear` | 입력 기록을 모두 지웁니다 (인증 필요) |
| `1shot agent claude [--dry-run]` | Claude Code skill과 권한 규칙을 설치합니다 |
| `1shot info list \| fill <id> \| get <id>` | 개인정보 목록, 입력, 읽기 (아래 참고) |
| `1shot info set <id> \| rm <id>` | 개인정보 저장과 삭제 (인증 필요) |
| `1shot list` | 항목, 저장 여부, 보호 수준을 보여 줍니다 |
| `1shot rm <id>` | 항목, 비밀번호, 인증 코드 비밀을 한 번에 지웁니다 (인증 1번) |
| `1shot rm <id> --password` / `--otp` | 그 비밀만 지우고 항목은 남깁니다 (인증 필요) |
| `1shot doctor` | 권한 상태와 현재 포커스 정보를 보여 줍니다 |
| `1shot export` / `1shot import [--yaml]` | 항목을 읽고 씁니다 (UI가 씁니다, 비밀번호 없음). import는 인증이 필요합니다. 저장된 비밀이 새 곳에서 쓰이게 되면(입력 대상 변경, 개인정보 공개 규칙 완화, 새 도메인) 인증 창에 그 대상을 적습니다. 한 번에 5개를 넘으면 거부합니다 |
| `1shot sync setup <폴더> \| push \| pull \| status \| off` | 기기 간 동기화 (아래 참고) |
| `1shot store status` / `1shot store icloud on\|off` | 저장 위치와 iCloud 키체인 동기화 (인증 필요) |
| `1shot reset` | 비밀번호, 내부 키, 항목을 모두 지웁니다 (인증 필요) |

"인증 필요"는 Touch ID 또는 맥 암호입니다. 에이전트는 이 단계를 통과할 수 없습니다. 그래서 에이전트는 설정을 바꾸거나 비밀번호를 다른 곳으로 보낼 수 없습니다.

### 항목 옵션

| 키 | 뜻 |
|---|---|
| `match.app` | 맨 앞 앱의 번들 ID. 앱 이름은 비교하지 않습니다. `{mac: ..., win: ...}`도 됩니다 |
| `match.team` | 앱의 코드 서명 Team ID, 또는 Apple 앱이면 `apple`. 위장 앱을 막습니다. **앱 항목에는 필수입니다** (없으면 입력을 거부합니다). Apple이 발급한 인증서(Developer ID, Mac App Store)의 Team ID만 인정합니다 |
| `match.domain` | 포커스된 칸이 든 페이지의 정확한 호스트. `match.app`이 없으면 알려진 브라우저(Safari, Chrome, Edge, Firefox, Brave, Arc)에서만 입력합니다. 기본 포트(443)가 아닌 페이지는 `nas.example.com:5001`처럼 포트를 붙입니다. 포트를 적지 않은 항목은 다른 포트의 페이지에 입력하지 않습니다. `localhost`, `127.0.0.1`, `[::1]`도 포트가 없는 항목은 기본 포트(443, http는 80)만 허용합니다. `1shot list`와 `1shot doctor`는 이런 항목에 안내를 표시합니다 |
| `match.path` | 페이지 경로 제한 (예: `/login`) |
| `user` | 아이디 |
| `auth` | `none`(기본) · `biometric` · `password`. 중요한 계정은 `biometric` 또는 `password`를 쓰세요(아래 보호 수준) |
| `field_check` | 칸 종류 검사 (기본 `true`) |
| `submit` | 로그인 입력이 끝나면 Return을 누릅니다. 비밀번호 다음, 또는 비밀번호 칸이 없는 페이지에서는 아이디 다음입니다 (기본 `true`) |

## 저장하며 입력

브라우저 확장 없이, 로그인할 때 바로 저장합니다.

1. 1shot에 없는 사이트의 비밀번호 칸을 누르면 칸 옆에 **1shot에 저장** 버튼이 붙습니다.
2. 버튼(또는 ⌥⌘1)을 누르면 칸 아래에 작은 창이 뜹니다. 사이트 대신 이 창에 아이디와 비밀번호를 치고 Return을 누릅니다.
3. Touch ID 뒤에 1shot이 저장하고, 페이지에 대신 입력합니다.

- 회원가입: **강한 비밀번호 만들기**를 고르면 1shot이 만들어서 저장하고 입력합니다(확인 칸까지).
- 비밀번호가 바뀌었으면 같은 창에서 **저장된 비밀번호 바꾸기**를 고릅니다.
- macOS는 다른 앱이 사이트의 비밀번호 칸에 치는 값을 읽지 못하게 막습니다. 그래서 1shot은 사용자가 사이트에 직접 친 값을 저장하지 않고, 1shot 창에 친 값만 저장합니다.

## 설정 안내 (처음 실행)

처음 실행하면 설정 안내가 나타납니다. 단계마다 건너뛸 수 있고, 언제든 닫을 수 있습니다. 다시 보려면 **설정 > 일반 > 설정 안내 > 다시 보기…**를 누르세요.

1. **권한**: 1shot과 1shot-cli의 손쉬운 사용 권한, 터미널 명령 설치.
2. **로그인 가져오기**: 브라우저에서 바로, 또는 CSV 파일로 (아래 참고).
3. **앱 로그인과 단축키**: 로그인 칸 옆 1shot 버튼으로 저장하는 방법, 단축키, 앱 로그인 **로그인 직접 추가…**.
4. **터미널**: `1shot connect git`, `1shot connect ssh`, `1shot connect sudo` (sudo용 맥 로그인 암호). 설치된 1shot에 `connect` 명령이 있을 때만 나타납니다.
5. **개인정보**: **내 정보 한 번에 입력**과 같은 화면.
6. **AI 에이전트**: Claude Code 스킬과 권한 규칙 설치 (`1shot agent claude`).
7. **마무리**: 다른 맥과 공유 (iCloud 키체인).

## 다른 앱에서 가져오기

앱의 **다른 앱에서 로그인 가져오기…**를 누르세요. 목록을 확인하고 고른 뒤 Touch ID 한 번으로 가져옵니다.

**브라우저에서 바로 (CSV 파일 없이).** Chrome, Edge, Brave, Arc, Vivaldi, Chromium은 바로 읽습니다. 가져오기 창에서 브라우저 이름을 누르세요.

1shot은 브라우저의 비밀번호 파일(프로필마다 "Login Data"와 "Login Data For Account")을 임시로 복사해서 읽습니다. 그래서 브라우저를 닫지 않아도 됩니다. 복사본은 바로 지웁니다. 비밀번호를 풀려면 브라우저의 키체인 항목(예: "Chrome Safe Storage")을 읽습니다. macOS가 1shot-cli에 읽기를 허용할지 물으면 **허용**을 누르세요. 그다음 Touch ID 또는 맥 암호로 가져오기를 확인합니다. https 웹 로그인만 가져옵니다. 이미 저장된 로그인(같은 호스트와 아이디)은 빼고 가져옵니다.

**CSV 파일로.** 비밀번호를 CSV 파일로 내보낸 뒤 가져오기 창에서 그 파일을 고르세요.

| 앱 | 내보내기 |
|---|---|
| Chrome | 설정 > 자동 완성 및 비밀번호 > Google 비밀번호 관리자 > 설정 > 비밀번호 내보내기 |
| Safari / 암호 앱 | macOS 15 이상: 암호 앱 > 파일 > 모든 암호를 파일로 내보내기… · macOS 14: Safari > 파일 > 내보내기 > 암호… |
| Firefox | `about:logins` > … 메뉴 > 비밀번호 내보내기… |
| 1Password | 파일 > 내보내기 > 계정 선택 > 파일 형식 CSV |
| Bitwarden | 파일 > 보관함 내보내기 > 파일 형식 .csv (웹 보관함: 도구 > 보관함 내보내기) |

Apple 암호 앱(Safari)에는 다른 앱이 저장된 비밀번호를 읽는 방법이 없습니다. 데이터가 iCloud 키체인에 있고, Apple 앱만 읽을 수 있습니다. 그래서 1shot으로 가져오는 방법은 CSV 내보내기뿐입니다.

CSV 파일에는 비밀번호가 그대로 들어 있으니, 가져온 뒤 지우세요(앱이 휴지통으로 옮기도록 제안합니다). 휴지통도 비우세요.

## 개인정보 (양식 채우기)

주소, 전화번호, 학력, 경력, 자격증처럼 공개되면 곤란한 정보를 저장합니다. 에이전트는 **목록만** 봅니다. 값을 볼 수 있는지는 항목마다 정합니다.

```bash
1shot info set addr --label "집 주소" --domain www.applyhome.co.kr   # 값은 터미널에서 묻습니다 (화면에 보이지 않음)
1shot info set career --label "경력 요약" --reveal allow --stdin < career.txt
1shot info list           # 에이전트용: id, 이름, 종류, 규칙만
1shot info auto           # 에이전트용: 칸의 이름표를 읽고 맞는 항목(과 조각)을 골라 입력
1shot info fill addr      # 에이전트용: 포커스된 칸에 입력
1shot info get career     # 에이전트용: allow 항목만 출력 (ask는 Touch ID 뒤)
1shot info get            # 에이전트용: allow 항목 전체를 JSON 하나로 출력
```

| `reveal` | 에이전트 | 쓰임 |
|---|---|---|
| `type` (기본) | 값을 볼 수 없음. `info fill`로 입력만 | 주소, 전화번호, 생년월일 |
| `ask` | Touch ID 승인 뒤 `info get` | 가족 사항 |
| `allow` | `info get`으로 읽음 | 경력, 자격증 (자기소개서 작성) |

- 입력 대상: 알려진 브라우저의 https 페이지에 있는 텍스트 칸, 비밀번호 칸, 목록(`select`), 라디오 버튼, 체크 박스. 날짜 선택기(`type=date`)는 지원하지 않습니다.
- 목록: 1shot이 값을 입력해 옵션을 고르고, 고른 옵션이 값과 같은지 확인합니다. `03`과 `3월`처럼 숫자가 같으면 같은 값으로 봅니다.
- 라디오 버튼: 값과 같은 이름의 버튼을 누릅니다. 체크 박스: 값이 `예`/`yes`/`1`이면 켜고, `아니오`/`no`/`0`이면 끕니다.
- `--domain`을 정하면 그 사이트에만 승인 없이 입력합니다. 정하지 않으면 입력할 때마다 사이트 이름이 적힌 Touch ID 창이 뜹니다.
- 일반 텍스트 칸에 입력한 값은 화면에 보입니다. 화면을 볼 수 있는 에이전트는 입력 뒤에 읽을 수 있습니다([SECURITY.md](../SECURITY.ko.md) 남은 위험 10).
- 앱의 **개인정보** 화면에서도 관리합니다.
- 사람이 입력할 때: 양식 칸을 누르고 ⇧⌘1 또는 ⇧⌘9를 누릅니다. 목록에서 항목을 누르면 입력합니다. 맨 위 **추천** 항목은 `info auto`로, 다른 항목은 `info fill <id>`로 입력합니다.

### 조각과 형식 (`--part`, `--format`)

값의 종류(`kind`)가 조각을 정합니다. 종류를 정하지 않으면 id와 이름으로 추측합니다(`phone`, `birth`, "주민등록번호" 등). `1shot info set <id> --kind phone`으로 정할 수 있습니다.

| `kind` | 조각 | 예 (값 `010-1234-5678`, `1990-01-02`, `900102-1234567`) |
|---|---|---|
| `phone` | 3개 | `--part 2` → `1234` |
| `date` | 3개 (년, 월, 일) | `--part 2` → `01`, `--part 2 --format nozero` → `1` |
| `rrn` | 2개 (앞 6자리, 뒤 7자리) | `--part 2` → 뒤 7자리 (비밀번호 칸에도 입력) |
| `text` | `-` `.` `/` 공백으로 나눈 조각 | |

`--format`: `digits`(숫자만), `dash`, `dot`, `slash`, `space`, `plain`(구분 없음), `nozero`(앞의 0 빼기). 쉼표로 여러 개를 씁니다. 예: `1shot info fill birth --format dot,nozero` → `1990.1.2`.

### `info auto`

에이전트가 칸을 누르고 `1shot info auto`를 실행합니다. 1shot이 칸의 이름표, 설명, placeholder, 앞의 글자, 표 머리글, 요소 id를 읽고 항목을 고릅니다.

- `[010] - [1234] - [5678]`처럼 기호만 사이에 둔 칸 줄은 위치로 조각을 고릅니다. `[1990]년 [1]월 [2]일`도 같습니다.
- "가운데 자리", "뒷자리", "연도" 같은 말이나 `hp2` 같은 id 숫자로도 조각을 고릅니다.
- placeholder가 `YYYY.MM.DD`, `010-0000-0000`, "'-' 없이 숫자만"이면 그 형식으로 입력합니다.
- 맞는 항목이 없거나 둘 이상이면 입력하지 않고 `fail: <이유>`와 후보를 돌려줍니다. 에이전트는 `info fill <id>`로 고릅니다.
- `--dry-run`: 입력하지 않고 고른 결과만 보여 줍니다.

브라우저가 `autocomplete`, `name`, `maxlength` 속성을 접근성 API로 알려 주지 않으므로 1shot은 이 속성을 쓰지 않습니다.

## 터미널 (ssh, sudo, git)

1shot은 터미널 프로그램에도 비밀번호를 줄 수 있습니다. 에이전트는 비밀번호를 보지 못합니다. 1shot은 항목에 적힌 프로그램을 검사한 뒤, 그 프로그램에만 비밀번호를 줍니다.

**1. 터미널 항목을 만듭니다.** 앱에서: **+ > 터미널 항목 (git, ssh, sudo)…**. 종류를 고르고 서버, 사용자 이름, 비밀번호를 넣습니다. **연결도 설정**을 켜 두면 Touch ID(또는 맥 암호) 한 번으로 항목 저장과 도구 연결(2단계)을 함께 합니다. 설정 안내에도 같은 화면이 있습니다. 다른 프로그램과 스크립트는 터미널에서 만듭니다. 터미널 항목에는 `match.terminal`이 있고 앱과 도메인이 없습니다. 터미널 항목은 창에 입력하지 않습니다. 창 항목은 터미널 프로그램에 가지 않습니다.

```bash
1shot new myserver --terminal --cmd ssh --host srv.example.com --user me
1shot new github --terminal --cmd git --host github.com --user me   # 비밀번호 자리에 개인 액세스 토큰
1shot new mac --terminal --cmd sudo                                   # Mac 로그인 암호
1shot new registry --terminal --cmd /usr/local/bin/docker             # 다른 프로그램은 pin을 받습니다
```

`1shot import --yaml`로 쓸 수도 있습니다.

```yaml
entries:
  - id: myserver
    match: { terminal: { cmd: ssh, host: srv.example.com } }   # 포트도 됩니다: srv.example.com:2222
    user: me
  - id: mac
    match: { terminal: { cmd: sudo } }
    auth: password                                             # sudo와 su는 필수
  - id: registry
    match:
      terminal:
        cmd: /usr/local/bin/docker
        pin: ABCDE12345                                        # apple | Team ID | sha256:<파일의 hex>
        args: [login, --password-stdin]                        # 명령줄이 이 단어로 시작해야 함
```

| 키 | 뜻 |
|---|---|
| `terminal.cmd` | `ssh`, `sudo`, `su`, `git` 또는 프로그램 전체 경로. `pin`이 없으면 Apple의 `/usr/bin/ssh`, `/usr/bin/sudo`, `/usr/bin/su`, Apple git(Command Line Tools 또는 Xcode)만 믿습니다 |
| `terminal.host` | ssh와 git: 서버. 이 둘은 필수 |
| `terminal.pin` | 다른 프로그램용: `apple`, Team ID 또는 프로그램 파일의 `sha256:<hex>`. 프로그램을 업데이트하면 해시가 바뀝니다. 다시 pin 하십시오 |
| `terminal.script_pin` | pin 한 인터프리터(node, python)가 첫 인수로 실행하는 스크립트의 `sha256:<hex>` |
| `terminal.args` | 프로그램 뒤의 명령줄이 이 단어로 시작해야 합니다. `run --stdin`에 필요 |

**2. 사용합니다. 두 가지 방법이 있습니다.**

**A. 도구를 연결합니다 (한 번, Touch ID 필요).** 그 뒤에는 도구가 스스로 1shot에 묻습니다.

```bash
1shot connect git     # git 항목 호스트의 git 자격 증명 도우미
1shot connect ssh     # SSH_ASKPASS (에이전트처럼 터미널이 없는 곳에서만)
1shot connect sudo    # SUDO_ASKPASS: `sudo -A <명령>`으로 실행
1shot connect ssh --undo
```

- `connect git`은 `~/.gitconfig`에 `credential.https://<host>.helper`를 씁니다. 그 호스트의 다른 도우미(예: `osxkeychain`)는 끕니다. git은 로그인 뒤에 모든 도우미에게 비밀번호를 주기 때문입니다. git 항목을 추가하면 다시 실행하십시오.
- `connect ssh`와 `connect sudo`는 `~/.config/1shot/bin/askpass`, `~/.config/1shot/terminal.sh`, 그리고 `~/.zshrc`(또는 `~/.bash_profile`)에 한 줄을 씁니다. 그 뒤에 새 터미널을 열거나 에이전트를 다시 시작하십시오.

**B. 1shot으로 명령을 실행합니다.** 설정이 필요 없습니다.

```bash
1shot run myserver -- ssh me@srv.example.com uptime
1shot run mac -- sudo -k softwareupdate -l
1shot run github -- git push
1shot run registry --stdin -- /usr/local/bin/docker login --password-stdin -u me registry.example.com
```

- 1shot이 새 터미널에서 프로그램을 시작합니다. 프로그램이 비밀번호를 물으면(입력이 보이지 않는 줄 입력), 1shot이 한 번 입력합니다. 다시 물으면(틀린 비밀번호) 1shot이 프로그램을 멈춥니다.
- 프로그램의 출력은 보입니다. 비밀번호는 보이지 않습니다. 종료 코드는 프로그램의 종료 코드입니다.
- `--stdin`은 프로그램의 표준 입력에 비밀번호를 한 번 씁니다. `terminal.args`가 있는 pin 프로그램에만 씁니다.
- ssh에는 원격 명령을 주십시오. 대화형 셸을 쓸 터미널이 없습니다.

**비밀번호를 주기 전의 검사**

1. 프로그램 파일이 Apple 도구이거나 `pin`과 맞습니다. 실행 중인 프로그램이 그 파일입니다(커널이 가진 코드 해시).
2. 다른 코드를 불러오는 변수(`DYLD_*`, `NODE_OPTIONS`, `PYTHONPATH` 등)로 시작하지 않았습니다. git은 `GIT_TRACE*`, `GIT_SSL_*`, `SSL_CERT_*`도 검사합니다.
3. ssh: ssh 프로세스에 연결된 TCP 소켓이 정확히 하나이고, 그 소켓은 `host`로 연결됩니다. 그 소켓은 fd 0, 1, 2에 있으면 안 됩니다. 1shot은 ssh 옵션을 getopt 방식으로 읽고, 목적지 뒤의 옵션도 검사합니다. `ProxyCommand`, `ProxyJump`, `-J`는 거부합니다.
4. git: Apple의 `git-remote-https`만, `host`의 https URL에 대해서만 받습니다. TLS 검사가 켜져 있고(`http.sslVerify`, `http.sslCAInfo`, `http.curloptResolve`), 그 호스트에 다른 자격 증명 도우미가 없고, git이 시작한 뒤에 바뀐 git 설정 파일이 없어야 합니다. `git credential fill`은 거부합니다.
5. askpass와 git-credential: 1shot의 부모가 그 프로그램이고, 다른 프로세스가 답을 받는 파이프를 읽을 수 없어야 합니다. 답을 복사하도록 바꾼 `askpass` 스크립트는 거부됩니다. `askpass` 스크립트 경로는 절대 경로여야 합니다. 이 두 방식은 hardened runtime, library validation 또는 플랫폼 바이너리가 있는 프로그램만 받습니다.
   - 프로세스 시작 시각 또는 그 뒤에 바뀐 pin 스크립트는 거부합니다.
   - 1shot은 실행 중인 코드를 `SecStaticCode` 검사 한 번과 커널 cdhash로 확인합니다.
   - Xcode git은 `xcode-select -p` 경로나 root 소유 폴더에 있을 때만 받습니다. 1shot은 `/System/Volumes`를 봉인된 곳으로 보지 않습니다.
6. run: 다른 프로세스가 새 터미널을 읽을 수 없어야 합니다. 프롬프트가 묻는 사용자가 항목의 사용자와 같아야 합니다.
7. 항목의 `auth`(Touch ID 또는 Mac 암호). sudo와 su 항목에는 `auth`가 꼭 있어야 합니다.
8. 활동 기록에 모든 응답과 거부를 프로그램, 호스트와 함께 남깁니다.

**한계:** Homebrew git은 `connect git`과 askpass를 지원하지 않습니다(`git-remote-https`가 다른 파일입니다). Homebrew 도구와 pin 한 다른 도구는 askpass와 git-credential 검사를 통과하지 못합니다. 그런 도구에는 `1shot run <id> -- <cmd>`를 쓰십시오. 에이전트가 읽을 수 있는 파일에 비밀번호를 쓰는 프로그램은 pin 하지 마십시오(예: 자격 증명 저장소 없는 `docker login`은 `~/.docker/config.json`에 씁니다). [SECURITY.ko.md](../SECURITY.ko.md)를 참고하십시오.

| 명령 | 동작 |
|---|---|
| `1shot run <id> [--stdin] -- <cmd> [args...]` | 프로그램을 시작하고 터미널 항목의 비밀번호를 줍니다 |
| `1shot connect git\|ssh\|sudo [--undo]` | 도구가 1shot에 비밀번호를 묻게 합니다 (인증 필요) |
| `1shot new [<id>] --terminal --cmd <cmd> [--host H] [--user U]` | 터미널 항목을 만듭니다. 다른 프로그램은 pin을 받습니다 (인증 필요) |

## 기기 간 동기화

**같은 Apple ID의 맥끼리:** iCloud 키체인 동기화가 기본입니다. 새로 설치한 1shot은 iCloud 모드로 시작합니다. 이 Mac에만 두려면 설정 > 저장 위치에서 **iCloud 키체인으로 동기화**를 끄십시오.

**이전 버전에서 업그레이드할 때.** 이전 버전이 이 Mac에 둔 데이터는 그대로 이 Mac에 있습니다. 앱이 시작할 때 Touch ID 창을 띄우고, 확인하면 iCloud로 옮깁니다. iCloud에 같은 ID가 다른 값으로 있으면 아무것도 옮기지 않고, 그 ID를 보여 줍니다. 그러면 설정 > 저장 위치에서 직접 켜십시오(아래 "켜기"). 취소하면 다음 시작 때 다시 묻습니다. 이 Mac에만 두려면 설정 > 저장 위치에서 **이 Mac에만 두기**를 누르거나 `1shot store icloud off`를 실행하십시오. 옮기기 전까지 1shot은 이 Mac의 데이터를 씁니다. 옮기는 동안 다른 1shot 명령이 "not stored"로 잠시 실패할 수 있습니다. 그러면 다시 실행하십시오.

**한 번에 하나씩.** 데이터를 바꾸는 명령(추가, 삭제, 가져오기, 저장 위치 변경, 동기화)은 하나씩 실행합니다. 다른 명령이 Touch ID나 git을 기다리면 최대 60초 기다린 뒤 실패합니다. 자동 동기화는 기다리지 않고 나중에 다시 실행합니다. 입력(`fill`, `auto`)과 터미널 비밀번호는 기다리지 않습니다.

**iCloud 모드의 동작.** 항목마다 iCloud 사본과 이 Mac의 사본이 있습니다. 1shot은 현재 모드의 사본을 씁니다.

1. 켜기: 1shot이 이 Mac에만 있는 항목과 비밀번호를 iCloud에 추가합니다. iCloud에 같은 ID가 다른 값으로 있으면 iCloud의 항목과 비밀번호를 유지하고, 이 Mac의 값을 지우고, 그 ID를 보여 줍니다. 다른 Mac의 항목은 바뀌지 않습니다. 그다음 1shot이 모드를 정하고 이 Mac의 사본을 지웁니다.
2. 끄기: 1shot이 iCloud 항목을 이 Mac으로 복사합니다. 그다음 모드를 정하고 iCloud 사본은 남깁니다. 그 뒤 이 Mac은 iCloud 변경을 무시합니다. 다른 Mac은 iCloud 사본을 계속 가집니다.
3. iCloud에서 항목을 지우려면 iCloud 모드인 Mac에서 지우십시오. iCloud에서 지우면 모든 Mac에서 그 항목이 지워집니다.
4. 변경이 중간에 멈추면 이전 모드가 남습니다. 같은 명령을 다시 실행해서 끝내십시오.
5. iCloud가 켜진 상태에서 **모든 데이터 삭제**(`1shot reset`)를 하면 모든 Mac에서 지워집니다. iCloud가 꺼져 있으면 이 Mac의 데이터만 지우고, iCloud 사본은 다른 Mac을 위해 남깁니다. 두 경우 모두 모드 설정은 남습니다. 옮기기 전 상태에서 지우고 iCloud 사본이 남으면, 1shot은 이 Mac 전용 모드로 정합니다.
6. Mac이 잠겨 있으면 키체인 읽기가 실패합니다. 그러면 자동 동기화가 실패하고, 나중에 다시 실행됩니다.

**그 밖의 경우:** 설정 > 기기 간 동기화의 마법사를 쓰세요. 첫 맥에서 **새로 시작**(폴더 선택, 복구 코드 보관), 다른 맥에서 **참여**(같은 폴더, 복구 코드)를 누릅니다. 그 뒤로는 자동으로 올리고 받습니다. 참여할 때는 설정, 받기, 첫 올리기에서 Touch ID를 한 번씩 묻습니다. 복구 코드의 **복사** 버튼은 이 Mac의 클립보드에만 넣고 30초 뒤 지웁니다.

명령으로 할 때: 암호화한 보관 파일(`1shot-vault.age`) 하나를 공유 폴더에 둡니다. 폴더는 git 저장소, iCloud Drive, Dropbox, Syncthing 등 무엇이든 됩니다. 폴더가 git 저장소이면 pull, commit, push를 자동으로 합니다. 자동 push는 깨끗한 환경과 훅 없이 `/usr/bin/git`을 쓰고, `HEAD`를 현재 브랜치의 upstream 원격과 브랜치로 push 합니다(없으면 `origin`). `sync setup`이나 Touch ID push에서 사람이 승인한 push 주소에만 push 합니다.

```bash
1shot sync setup ~/Library/Mobile\ Documents/com~apple~CloudDocs/1shot   # 기기마다 한 번, 같은 동기화 암호
1shot sync push    # 이 기기의 항목과 비밀번호를 보관 파일로 (setup 뒤 한 번은 꼭 직접 실행)
1shot sync pull    # 보관 파일을 이 기기로
```

- 암호화: age (scrypt). 동기화 암호는 12자 이상이어야 합니다.
- push와 pull은 인증이 필요합니다. 인증 창에 대상 폴더가 표시됩니다.
- setup 뒤 첫 push는 직접 실행해야 합니다(Touch ID). 그 전에는 자동 올리기를 하지 않습니다. 업그레이드 뒤에는 자동 push가 다시 동작하기 전에 `1shot sync push`를 한 번 직접 실행하십시오. 이것이 필요하면 `1shot sync status`와 앱이 알려 줍니다.
- 1shot은 어느 파일이 더 새로운지를 시계가 아니라 세대 카운터와 파일 해시로 정합니다.
- `sync pull`은 전부 아니면 전무입니다. 실패하면 1shot이 되돌립니다.
- 다른 기기가 마지막 pull 뒤에 보관 파일을 바꿨으면 push를 거부합니다(`--force`로 덮어쓰기). `--force`는 자동 올리기(`--auto`)와 함께 쓸 수 없습니다.
- 폴더의 보관 파일이 이 Mac이 마지막으로 본 것보다 오래되었으면 받지 않습니다. 앱은 경고와 **이 맥의 내용으로 바꾸기…** 버튼(`1shot sync push --force`)을 표시합니다.
- git 원격의 push 주소는 정확히 하나여야 합니다.
- 앱의 설정 > 기기 간 동기화에서도 할 수 있습니다.

## 동기화 방법 비교

| 방법 | 대상 | 설정 |
|---|---|---|
| iCloud 키체인 | 같은 Apple 계정의 Mac | 설정 > 저장 위치 > iCloud 키체인으로 동기화 |
| 암호화 보관 파일 | git, iCloud Drive, Dropbox 등 아무 폴더 (다른 계정, 다른 OS 포함) | `1shot sync setup <폴더>` |

## 보호 수준 (macOS)

> [!IMPORTANT]
> 기본값 `none`이면 에이전트가 사람 확인 없이 입력합니다. 1shot은 맞는 앱, 도메인, 칸에만 입력하지만, 이 검사가 속는 경우(남은 위험 참고)에는 사람이 막을 기회가 없습니다. 은행, 메일, 회사, 클라우드처럼 중요한 계정은 **`biometric`(Touch ID) 또는 `password`(Touch ID 또는 맥 암호)**로 바꾸세요. 앱에서는 항목의 **입력할 때 인증**에서 고릅니다.

| `auth` | 입력할 때 | 에이전트가 `security` 명령으로 직접 읽기 |
|---|---|---|
| `none` | 인증 없이 입력합니다 | 막힘 (키체인 암호 창이 뜸) |
| `biometric` | Touch ID 인증 후 입력합니다 | 막힘 |
| `password` | Touch ID 또는 맥 암호 인증 후 입력합니다 | 막힘 |

## `fill` 순서

1. 단축키의 수정 키(⌃⌥⌘ 등)를 뗄 때까지 기다립니다.
2. 맨 앞 앱의 번들 ID가 `match.app`과 같은지 확인합니다.
3. 포커스된 칸이 들어 있는 웹 페이지(또는 iframe)의 URL이 `match.domain`과 같은지 확인합니다. 호스트와 포트가 모두 같아야 합니다.
4. 코드 서명을 확인합니다. `match.team`이 있으면 그 팀, 도메인만 있는 항목이면 알려진 브라우저의 팀이어야 합니다. 인증서는 Apple이 발급한 것이어야 합니다. 위험한 실행 옵션(`--remote-debugging-port`, `--proxy-server` 등, 대시 개수 무관)으로 시작한 브라우저는 거부합니다.
5. 칸 종류를 확인합니다. `pass`는 비밀번호 칸에만, `user`는 텍스트 칸에만, `otp`는 텍스트나 비밀번호 칸에만 입력합니다.
6. `auth` 설정에 따라 인증합니다 (`pass`, `otp`).
7. 키체인에서 값을 읽습니다. 사용자 상호작용은 끈 상태로 읽습니다.
8. 2번부터 5번까지 다시 확인합니다. 인증 창 때문에 포커스가 바뀔 수 있기 때문입니다.
9. 포커스된 칸을 잠그고 입력합니다. 글자마다 같은 칸인지 확인하고, 다른 앱으로 바뀌면 멈춥니다. 메모리에 있는 값을 지웁니다.
10. 결과를 입력 기록에 남깁니다.

## 한계

- 같은 사용자 계정의 악성 프로그램은 완전히 막지 못합니다. 이 도구는 사고를 막는 장치입니다.
- 항목은 앱 전용 키체인에 있습니다. 다른 프로그램은 항목을 읽거나 바꿀 수 없습니다.
- 손쉬운 사용 API로 칸 정보를 주지 않는 앱도 있습니다. 그런 앱에서는 `field_check: false`를 설정하세요. 이 경우 칸 종류를 검사하지 않습니다.
- 입력한 뒤 칸이 같은 잘못된 길이를 두 번 알리면 1shot은 입력을 멈춥니다.
- 안티치트 프로그램은 가짜 키 입력을 거부할 수 있습니다.
- Windows는 아직 지원하지 않습니다. 계획은 `PLAN.md`에 있습니다.

