# code-guide-protocol: Claude Code 학습 과정 (기초 · 중급 · 고급)

[English](README.md) | **한국어**

> **응답 언어**: 모든 튜터는 학습자가 쓰는 언어(한국어, 영어, 일본어 등)로 답합니다. All tutors reply in the learner's language.


Claude Code를 **한 단계씩** 배우는 튜터 스킬 모음입니다. 각 과정은 튜토리얼, 실습 과제, 퀴즈로 구성되어 있습니다.

| 과정 | 플러그인 | 대상 | 다루는 내용 |
|---|---|---|---|
| 기초 | `codeguide-basics` (스킬 `cc-basics`) | 터미널·코딩이 처음인 사람 | 첫 대화, 입력 기호(`/` `!` `@`)와 단축키, 대화 관리(`/clear` `/compact` `/resume` `/rewind`), 권한과 모드, `CLAUDE.md`, `settings.json` |
| 중급 | `codeguide-intermediate` (스킬 `cc-intermediate`) | 개발 경험자 또는 기초 수료자 | 좋은 요청 쓰기, 탐색→계획→구현→커밋(plan 모드), git·PR·체크포인트, 권한 규칙 심화, 나만의 슬래시 명령(스킬), 세션·컨텍스트 관리, `claude -p` |
| 고급 | `codeguide-advanced` (스킬 `cc-advanced`) | 중급 수료자 또는 확인 퀴즈 통과자 | 확장 기능 고르기, MCP, 서브에이전트, 훅, 스킬·플러그인 제작과 배포, `--bare`·CI·GitHub Actions 자동화, worktree 병렬 작업과 리뷰 |

## 수준 확인 (중급·고급)

- **중급**: 시작할 때 개발 경험을 묻습니다. 개발 경험이 있으면 바로 시작합니다. 없으면 기초 수료를 확인하고, 수료하지 않았다면 기초 과정으로 안내합니다. 수료했다고 하면 확인 퀴즈(5문제 중 4문제 이상)로 확인합니다.
- **고급**: 중급 수료를 확인합니다. 개발 경험이 있으면 중급 확인 퀴즈를 통과해도 시작할 수 있습니다. 개발 경험이 없으면 기초 → 중급 순서로 수료해야 합니다.
- 학습 기록을 파일로 저장하지 않습니다. 새 대화에서는 이 확인을 다시 합니다.

명령어·경로·설정 정보는 공식 문서(https://code.claude.com/docs)로 확인한 내용이 각 스킬의 `references/facts.md`에 정리되어 있습니다(2026-11 기준).

## 설치

Claude Code 안에서:

```
/plugin marketplace add sanh09/code-guide-protocol
/plugin install codeguide-basics@sanh09-skills
/plugin install codeguide-intermediate@sanh09-skills
/plugin install codeguide-advanced@sanh09-skills
```

또는 터미널에서:

```bash
claude plugin marketplace add sanh09/code-guide-protocol
claude plugin install codeguide-basics@sanh09-skills
claude plugin install codeguide-intermediate@sanh09-skills
claude plugin install codeguide-advanced@sanh09-skills
```

필요한 과정만 골라 설치해도 됩니다.

### curl로 설치하기 (플러그인 없이, macOS·Linux·WSL)

터미널에서 한 줄이면 세 과정이 모두 `~/.claude/skills/`에 설치됩니다.

```bash
curl -fsSL https://raw.githubusercontent.com/sanh09/code-guide-protocol/main/install.sh | bash
```

원하는 과정만 설치하거나 위치를 바꿀 수도 있어요. `bash -s --` 뒤에 인자를 붙이세요.

```bash
# 기초와 중급만 설치
curl -fsSL https://raw.githubusercontent.com/sanh09/code-guide-protocol/main/install.sh | bash -s -- basics intermediate

# 지금 폴더(프로젝트)의 .claude/skills/ 에 설치. 팀과 git으로 공유할 때
curl -fsSL https://raw.githubusercontent.com/sanh09/code-guide-protocol/main/install.sh | bash -s -- --project

# 삭제
curl -fsSL https://raw.githubusercontent.com/sanh09/code-guide-protocol/main/install.sh | bash -s -- --uninstall
```

| 인자 | 뜻 |
|---|---|
| `basics` `intermediate` `advanced` | 설치할 과정 (여러 개 가능) |
| `all` | 세 과정 모두 (기본값) |
| `--project` | `~/.claude/skills/` 대신 현재 폴더의 `.claude/skills/`에 설치 |
| `--uninstall` | 설치한 스킬 폴더 삭제 (예전 버전의 학습 기록 파일은 남김) |

- 업데이트: 같은 명령을 다시 실행하면 최신 버전으로 덮어씁니다.
- 설치 뒤 Claude Code를 새로 켜고, `/cc-basics`, `/cc-intermediate`, `/cc-advanced`로 부르거나 그냥 말로 요청하세요.
- 플러그인 방식과 curl 방식 중 **하나만** 쓰세요. 둘 다 설치하면 같은 스킬이 두 번 보입니다.
- 스크립트는 실행 전에 내용을 확인할 수 있어요: `curl -fsSL https://raw.githubusercontent.com/sanh09/code-guide-protocol/main/install.sh | less`
- Windows에서는 WSL이나 Git Bash에서 실행하거나, 위의 플러그인 방식을 쓰세요.

## Claude 웹·데스크톱 앱에서 쓰기

이 저장소의 스킬은 **Claude Code 전용**이에요. Claude 웹(claude.ai)이나 데스크톱 앱의 채팅에서 배우려면 앱 전용 버전을 쓰세요: https://github.com/sanh09/guide-protocol

## 사용법

Claude Code에서 이렇게 말하면 알맞은 스킬이 자동으로 쓰입니다.

- 기초: "클로드 코드 처음이에요. 처음부터 알려주세요", "CLAUDE.md 퀴즈 내주세요"
- 중급: "Claude Code 중급 시작할래요", "plan 모드 잘 쓰는 법", "권한 규칙 쓰는 법"
- 고급: "MCP 서버 연결하는 법", "훅 설정하고 싶어요", "플러그인 만들어서 배포하기"

직접 부르려면 플러그인으로 설치한 경우 `/codeguide-basics:cc-basics`, `/codeguide-intermediate:cc-intermediate`, `/codeguide-advanced:cc-advanced`를, curl로 설치한 경우 `/cc-basics`, `/cc-intermediate`, `/cc-advanced`를 입력하세요.

## 내 컴퓨터에서 하는 일

- 스킬(지침과 참고 파일)만 추가합니다. 훅, MCP 서버, 스크립트는 없고, 네트워크로 아무것도 보내지 않습니다.
- 파일을 만들거나 설정을 바꾸지 않습니다. 예전 버전은 동의를 받고 학습 기록(`~/.claude/cc-tutor-progress.md`)을 남길 수 있었습니다. 남아 있다면 지워도 됩니다.
- 실습은 `CLAUDE.md` 만들기처럼 학습자가 자기 프로젝트에서 직접 해 보는 것입니다.

## 구조

```
install.sh                             curl 설치 스크립트
.claude-plugin/marketplace.json        마켓플레이스 정의 (sanh09-skills)
plugins/
  cc-basics/                        기초
  cc-intermediate/                  중급
  cc-advanced/                      고급
    .claude-plugin/plugin.json
    README.md, README.ko.md
    LICENSE, LICENSE-CC-BY-4.0.txt, NOTICE.txt  라이선스 (코드 MIT, 내용 CC BY 4.0)
    skills/<이름>/
      SKILL.md                         튜터 규칙
      references/curriculum.md         레슨, 실습, 퀴즈 문제 은행
      references/quiz-answers.md       퀴즈 정답표 (채점할 때만 읽음)
      references/facts.md              공식 문서로 확인한 사실 정리
      references/gating.md             수준 확인 절차 (중급·고급)
      evals/                           테스트 케이스 (claude plugin eval 형식)
```

## 테스트

각 스킬 폴더에서 다음 명령을 실행하면 테스트 케이스를 스킬 있음/없음으로 비교합니다(실제 모델 호출이라 비용이 듭니다).

```bash
cd plugins/cc-intermediate/skills/cc-intermediate
claude plugin eval . --allow-tools Write,Edit,Bash
```

## 업데이트 내역

### 2026-12-22: 기초 과정의 노력 단축키와 자동 메모리 읽기 한도 (`codeguide-basics` 0.5.6)
- 단축키 표에 지금 세션의 노력(effort) 수준을 바꾸는 `Shift+↑` / `Shift+↓`(또는 `Ctrl+X` 다음 `=` / `-`)를 넣고, 메모리 사실 정리에 자동 메모리의 `MEMORY.md`는 세션 시작 때 앞 200줄 또는 25KB까지만 읽히며 이를 넘으면 시작 경고와 `/status` 표시가 나온다는 점을 넣었습니다(Claude Code 2.1.354).

### 2026-12-21: 고급 과정 사실 정리를 세 파일로 나눔 (`codeguide-advanced` 0.4.11)
- MCP 서버가 주는 스킬 내용을 넣은 뒤 디렉터리 검사가 고급 `facts.md`를 다시 Claude Code 설정 파일로 판단했습니다. 스킬 심화 절을 `facts-skills.md`로 옮겼습니다. 내용은 그대로입니다.

### 2026-12-21: 학습 기록 파일과 플러그인 안의 설치 안내 제거 (`codeguide-basics` 0.5.5, `codeguide-intermediate` 0.4.5, `codeguide-advanced` 0.4.10)
- Anthropic 디렉터리의 자동 검토가 학습자 컴퓨터에 오래 남는 변경을 하거나 다른 플러그인 설치를 권하는 플러그인을 거절하게 되었습니다. 그래서 튜터가 `~/.claude/cc-tutor-progress.md`를 쓰거나 설정 파일을 대신 고치지 않습니다. 중급·고급은 Claude 앱 버전처럼 질문과 짧은 확인 퀴즈로 앞 과정을 확인합니다. 과정을 마치면 다음 과정과 시작 방법만 알려 주고 설치 명령은 안내하지 않습니다. 설치 안내는 이 README에만 둡니다.

### 2026-12-19: 고급 과정에 MCP 서버가 주는 스킬 (`codeguide-advanced` 0.4.9)
- 스킬 사실 정리에 MCP 서버가 도구와 함께 주는 스킬을 넣었습니다(Claude Code 2.1.353에서 정식 기능). 이름은 `<서버>:<스킬>`이고 `/docs:pdf`처럼 부르며, 필요 버전, 쓸 수 있는 요금제와 세션, 무시되는 기능, `Skill(mcp__docs__*)` 같은 deny·ask 규칙으로 막거나 매번 묻게 하는 방법을 안내합니다.

### 2026-12-16: 기초 과정의 CLAUDE.md와 자동 메모리 차이 (`codeguide-basics` 0.5.4)
- 메모리 사실 정리에 둘의 차이를 넣었습니다. CLAUDE.md는 내가 쓰는 지시와 규칙, 자동 메모리는 Claude가 내 수정에서 배운 점입니다. 자동 메모리의 `MEMORY.md`는 더 이상 꼭 따라야 할 지시로 취급되지 않으므로(Claude Code 2.1.348 기준), 반드시 지켜야 할 규칙은 CLAUDE.md에 넣으라고 안내합니다.

### 2026-12-09: 고급 과정에 git 저장소에서 바로 플러그인 설치하기 (`codeguide-advanced` 0.4.8)
- 플러그인 사실 정리에 git 주소(GitHub `owner/repo`, `https://` 클론 주소, `git@` 주소)로 `/plugin install`하는 방법을 넣었습니다. 마켓플레이스를 먼저 추가하지 않고 플러그인을 설치합니다(Claude Code 2.1.337 기준). 확인 단계 없이 설치되므로 먼저 플러그인 소스를 읽어 보라고 안내합니다.

### 2026-12-03: 고급 과정 사실 정리 파일 나누기 (`codeguide-advanced` 0.4.7)
- Anthropic 디렉터리 정책 검사가 `facts.md` 한 파일을 Claude Code 설정 파일로 판단해 거절했습니다. 사실 정리를 `facts.md`(확장 기능 선택·MCP·서브에이전트·훅·스킬)와 `facts-plugins.md`(플러그인·마켓플레이스·자동화·병렬 작업)로 나눴습니다. 가르치는 내용은 바뀌지 않습니다.

### 2026-12-03: 고급 과정에 터미널에서 claude.ai 커넥터 추가하기 (`codeguide-advanced` 0.4.6)
- MCP 레슨에 `claude mcp add --web <이름> <주소>`를 넣었습니다. 원격 MCP 서버를 Claude Code 설정이 아니라 claude.ai 계정의 커넥터로 추가하는 명령입니다(Claude Code 2.1.335 기준).

### 2026-12-02: 중급 과정의 자동 압축 설명 (`codeguide-intermediate` 0.4.4)
- 자동 압축은 '자동 압축 창(auto-compact window)'에 가까워질 때 일어나고, `/autocompact`(또는 `/config`의 Auto-compact window 줄)로 그 크기를 바꿀 수 있다는 내용을 반영했습니다(Claude Code 2.1.334 기준).

### 2026-11-26: 라이선스 파일 이름과 디렉터리용 표현 수정
- 각 플러그인 폴더의 라이선스 파일 이름이 `LICENSE-CC-BY-4.0.txt`, `NOTICE.txt`로 바뀌었습니다(전에는 `LICENSE-CC-BY-4.0`, `NOTICE`). Anthropic 디렉터리는 Verified가 아닌 게시자에게서 Markdown·텍스트·JSON·YAML·이미지 파일만 받기 때문에 `.txt`를 붙였습니다. 라이선스 내용은 같습니다.
- 고급 과정: MCP 범위 레슨에서 사용자 설정 파일의 경로를 그대로 적지 않고, 예시 키는 `YOUR_API_KEY`로 적습니다. 디렉터리 검사가 그 경로를 자격 증명 파일로 읽었기 때문입니다. 가르치는 내용은 바뀌지 않습니다.
- 버전: `codeguide-basics` 0.5.3, `codeguide-intermediate` 0.4.3, `codeguide-advanced` 0.4.5.

### 2026-11-26: 이중 라이선스 (코드 MIT, 내용 CC BY 4.0)
- 코드는 계속 MIT이고, 튜터 내용은 이제 CC BY 4.0입니다. 아래 [라이선스](#라이선스)와 [`NOTICE.txt`](NOTICE.txt)를 보세요.
- 각 플러그인 폴더에 `LICENSE`, `LICENSE-CC-BY-4.0.txt`, `NOTICE.txt`가 들어갑니다. 버전: `codeguide-basics` 0.5.2, `codeguide-intermediate` 0.4.2, `codeguide-advanced` 0.4.4. 가르치는 내용은 바뀌지 않습니다.

### 2026-11-25: 이름에서 `-ko` 제거 (재설치 필요)
- 플러그인과 스킬 이름을 바꿨습니다: `cc-basics-ko` → `cc-basics`, `cc-intermediate-ko` → `cc-intermediate`, `cc-advanced-ko` → `cc-advanced`. 학습자가 쓰는 언어로 답하는 것은 그대로입니다.
- 플러그인 이름은 `codeguide-basics`, `codeguide-intermediate`, `codeguide-advanced`이고, 각각 같은 과정의 스킬(`cc-basics` 등)을 담습니다. 짧은 이름이 디렉터리의 기존 항목과 너무 비슷해서 바꿨습니다.
- 예전 이름으로 저장된 학습 기록도 그대로 인정합니다.
- 버전: `cc-basics` 0.5.0, `cc-intermediate` 0.4.0, `cc-advanced` 0.4.0

**예전 이름으로 설치했다면 다시 설치하세요** (업데이트 명령으로는 새 이름으로 바뀌지 않습니다):
- 플러그인: 터미널에서 실행한 뒤 Claude Code를 다시 켜세요.
  ```bash
  claude plugin uninstall cc-basics-ko@sanh09-skills
  claude plugin uninstall cc-intermediate-ko@sanh09-skills
  claude plugin uninstall cc-advanced-ko@sanh09-skills
  claude plugin marketplace update sanh09-skills
  claude plugin install codeguide-basics@sanh09-skills
  claude plugin install codeguide-intermediate@sanh09-skills
  claude plugin install codeguide-advanced@sanh09-skills
  ```
  설치했던 것만 지우고, 원하는 과정만 설치하면 됩니다.
- curl 설치: 설치 명령을 다시 실행하세요. 예전 `-ko` 폴더는 자동으로 지워집니다.

### 2026-11-25: 영어 README와 라이선스
- README 기본 언어를 영어로 바꾸고, 한국어는 이 파일(README.ko.md)에서 볼 수 있습니다. 각 플러그인 폴더에도 README와 LICENSE를 넣었습니다.

### 2026-11-25: 학습자 언어로 응답
- 모든 튜터가 학습자가 쓰는 언어(한국어, 영어, 일본어 등)로 답합니다. 참고 파일은 한국어로 두고, 응답할 때 학습자의 언어로 옮깁니다.
- 퀴즈는 옮겨도 보기의 뜻을 유지하고, 채점은 뜻으로 대조합니다.
- 버전: `cc-basics-ko` 0.4.0, `cc-intermediate-ko` 0.3.0, `cc-advanced-ko` 0.3.0
- 업데이트 방법은 아래 항목과 같습니다.

### 2026-11-25: 퀴즈 정답 노출 수정
- 퀴즈를 낼 때 정답이 문제·예시·힌트에 함께 보이던 문제를 고쳤습니다. 정답은 `references/quiz-answers.md`로 분리되어 채점할 때만 쓰입니다.
- 보기 순서가 매번 섞이고, 답 형식 예시는 `1-?, 2-?`처럼 자리 표시만 씁니다.
- 입력창의 회색 자동 제안(Prompt suggestions)에 정답이 뜰 수 있어, 첫 퀴즈 때 안내하고 `/config`에서 끄는 법을 알려 줍니다.
- 버전: `cc-basics-ko` 0.3.0, `cc-intermediate-ko` 0.2.0, `cc-advanced-ko` 0.2.0

**업데이트 방법**
- 플러그인: 터미널에서 실행한 뒤 Claude Code를 다시 켜세요.
  ```bash
  claude plugin marketplace update sanh09-skills
  claude plugin update cc-basics-ko@sanh09-skills
  claude plugin update cc-intermediate-ko@sanh09-skills
  claude plugin update cc-advanced-ko@sanh09-skills
  ```
- curl 설치: 설치 명령을 다시 실행하면 최신 버전으로 바뀝니다.

전체 변경 기록: [`maintenance/CHANGELOG.md`](maintenance/CHANGELOG.md)

## 변경 방법

이 저장소의 변경은 `main`에 직접 push하지 않고 PR(Pull Request)로 진행합니다. 브랜치를 만들어 수정하고, 검증(`claude plugin validate .` 등)이 통과하면 PR을 merge합니다. 자동 업데이트도 같은 방식으로 PR을 만들고 merge합니다. 자세한 절차: https://github.com/sanh09/code-guide-protocol/blob/main/maintenance/MAINTENANCE.md

## 유지보수

Claude·Claude Code 업데이트에 맞춘 갱신 절차와 기록은 [`maintenance/`](maintenance/MAINTENANCE.md)에 있습니다. 세 저장소(code-guide-protocol, guide-protocol, app-guide-plugin)를 함께 관리합니다.

## 라이선스

이 프로젝트는 라이선스 두 개를 씁니다.
- **코드**: 셸 스크립트(`*.sh`)와 JSON·YAML 설정 파일은 [MIT 라이선스](LICENSE)입니다. 레슨 안의 코드 예시도 MIT로 쓸 수 있습니다.
- **내용**: `SKILL.md`, 참고 파일(레슨, 사실, 퀴즈, 정답표), 평가(evals), README, 유지보수 문서, 이미지는 [크리에이티브 커먼즈 저작자표시 4.0(CC BY 4.0)](LICENSE-CC-BY-4.0.txt)입니다.

내용을 다시 쓸 때는 이렇게 출처를 밝혀 주세요: `code-guide-protocol by sanh09 (https://github.com/sanh09/code-guide-protocol), CC BY 4.0`. 자세한 범위와 Anthropic 상표 안내는 [`NOTICE.txt`](NOTICE.txt)에 있습니다. 각 플러그인 폴더에도 세 파일이 모두 있습니다.
