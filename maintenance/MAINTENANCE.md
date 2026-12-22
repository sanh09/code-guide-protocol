# 자동 업데이트 절차 (세 저장소 공통)

이 문서는 Claude·Claude Code 업데이트를 확인해서 튜터 스킬을 최신 상태로 고치는 절차다. 예약 작업이 이 문서를 그대로 따르고, 사람이 손으로 할 때도 같은 순서를 쓴다.

## 대상 저장소와 스킬

| 저장소 | 스킬 | 사실 파일 |
|---|---|---|
| sanh09/code-guide-protocol | `cc-basics`, `cc-intermediate`, `cc-advanced` (플러그인 이름 `codeguide-basics` 등) | `plugins/<스킬>/skills/<스킬>/references/facts.md` |
| sanh09/guide-protocol | `cc-basics-app`, `cc-intermediate-app`, `cc-advanced-app` | `skills/<스킬>/references/facts.md` |
| sanh09/app-guide-plugin | `ai-chat-guide` (플러그인 이름 `appguide-tutor`, 이 저장소에서만 관리) | `plugins/ai-chat-guide/skills/ai-chat-guide/references/facts.md` |

짝을 이루는 파일은 같은 사실을 담아야 한다.
- `cc-advanced`의 사실 파일은 셋으로 나뉘어 있다: `facts.md`(확장 기능 선택·MCP·서브에이전트·훅), `facts-skills.md`(스킬 심화), `facts-plugins.md`(플러그인과 마켓플레이스·자동화·병렬 작업과 리뷰). 2026-12-21에 스킬 절을 더한 뒤 다시 거절되어 한 번 더 나눴다. 한 파일이 약 8KB를 넘거나 설정 형식·변수(`$ARGUMENTS`, `@` 참조 등)가 많이 모이면 새 파일로 나눈다. 디렉터리 정책 검사가 한 파일에 설정 형식이 많이 모이면 Claude Code가 설정으로 읽을 수 있는 파일로 보고 거절하기 때문이다(2026-12-03). 짝인 `cc-advanced-app`(guide-protocol)은 `facts.md` 한 파일로 두며, 세 파일을 합친 내용과 같아야 한다. 고친 뒤에는 디렉터리 포털의 새 제출 화면에서 브랜치를 지정해 검증만 돌려 볼 수 있다(제출하지 않으면 아무것도 제출되지 않는다).
- `cc-X`(code-guide-protocol) ↔ `cc-X-app`(guide-protocol)의 `facts.md`와 `curriculum.md`. 두 버전 모두 학습 기록 파일을 쓰지 않으므로 curriculum은 같아야 한다(2026-12-21부터). `gating.md`도 같은 절차이고, 기초·중급 과정 시작 방법 문장만 다르다.
- `ai-chat-guide`는 app-guide-plugin에만 있다. 짝이 되는 파일이 없다.

## 1. 상태 확인

`maintenance/state.json`(이 저장소)을 읽는다. `last_checked`, `claude_code_version`, `claude_app_release_notes_through`가 지난 확인 시점이다.

## 2. 바뀐 내용 모으기

- **Claude Code**: 최신 버전(`npm view @anthropic-ai/claude-code version`, 안 되면 아래 changelog)과 지난 확인 버전 이후의 변경 내역.
  - 변경 내역: https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md (또는 https://code.claude.com/docs/en/changelog)
- **Claude 앱**: https://support.claude.com/en/articles/12138966-release-notes 에서 지난 확인 날짜 이후 항목.

## 3. 영향 판단

모은 변경 중 스킬이 가르치는 내용에 닿는 것만 고른다. 예:
- Claude Code: 슬래시 명령 추가·이름 변경·삭제, 단축키, 권한 모드와 기본값, settings.json 키·위치·우선순위, CLAUDE.md 규칙, 스킬·서브에이전트·훅·MCP·플러그인 형식과 명령, `-p`·`--bare` 등 플래그.
- Claude 앱: 메뉴 경로(설정·사용자 정의), 프로젝트·메모리·시크릿 채팅·아티팩트·커넥터·스킬·플러그인·음성 모드의 동작과 제공 요금제, 파일 한도.

버그 수정, 성능 개선, 스킬이 다루지 않는 기능은 건너뛴다.

## 4. 공식 문서로 확인하고 고치기

- 고르기 전에 반드시 해당 공식 문서(https://code.claude.com/docs/llms.txt 목록, https://support.claude.com)를 열어 현재 내용을 확인한다. changelog 한 줄만 보고 고치지 않는다.
- `facts.md`를 먼저 고치고, 같은 사실을 쓰는 `curriculum.md`(레슨 설명·실습·퀴즈 정답)와 `SKILL.md`, `gating.md`의 확인 퀴즈도 맞춘다. 퀴즈 정답이 바뀌면 보기와 해설도 같이 고친다.
- 짝을 이루는 파일(위 표)도 같은 내용으로 고친다.
- 고친 `facts.md`의 "마지막 확인" 날짜를 오늘로 바꾼다.
- 퀴즈 정답은 `references/quiz-answers.md`에만 둔다. `curriculum.md`·`gating.md`의 문제 줄에는 정답이나 해설을 쓰지 않는다. 문제를 고치거나 추가하면 같은 번호(L레슨-순번, C-순번)의 정답표 줄도 고친다. 정답표에는 보기 번호가 아니라 보기 내용을 쓴다.
- 확실하지 않으면 고치지 않고 실행 보고에 "확인 필요"로 남긴다.
- 문체: 참고 파일(`references/*.md`)은 한국어로 쓰고, 기존 표현과 서식을 따른다. 스킬은 이 내용을 학습자의 언어로 옮겨 가르치므로, 번역해도 뜻이 흔들리지 않게 분명하게 쓴다.
- `SKILL.md`의 '응답 언어' 규칙(학습자가 쓰는 언어로 답하기)과 description의 영어 트리거 문장은 지우지 않는다.
- README는 두 언어로 관리한다: `README.md`(영어, 기본)와 `README.ko.md`(한국어). 저장소 맨 위와 각 플러그인 폴더(`plugins/<스킬>/`) 모두 해당한다. 업데이트 내역이나 내용을 고칠 때 두 파일을 같은 뜻으로 함께 고친다.

## 5. 버전·빌드·검증

- code-guide-protocol: 바뀐 플러그인의 `plugins/<스킬>/.claude-plugin/plugin.json`의 `version` 패치 번호를 올린다(예: 0.1.2 → 0.1.3).
- app-guide-plugin: `plugins/ai-chat-guide/.claude-plugin/plugin.json`의 `version`을 올린다.
- guide-protocol, app-guide-plugin: `bash scripts/build-dist.sh`로 `dist/` zip을 다시 만든다.
- `claude plugin validate .`가 code-guide-protocol, app-guide-plugin에서 통과해야 한다. (`claude`가 없으면 `npm i -g @anthropic-ai/claude-code`.) icon 경고는 무시한다.
- 교재·예시에 실제 자격 증명처럼 보이는 값을 쓰지 않는다. 토큰·키 예시는 `YOUR_API_KEY` 같은 가짜 값으로 쓰고, `$GITHUB_TOKEN`·`${MY_TOKEN}`처럼 사용자 환경의 자격 증명을 읽는 형태의 예시는 피한다(디렉터리 검사가 경고하고, 업데이트가 거절될 수 있다).
- Anthropic 디렉터리 제출 요건을 지킨다: 각 플러그인 폴더에 `README.md`(코드 블록 제외 40단어 이상)와 `LICENSE`를 유지하고, 플러그인 폴더 안에 zip·pdf 같은 바이너리나 256KiB가 넘는 파일을 넣지 않는다. 플러그인 폴더 안의 내용을 바꾸면 반드시 `version`을 올린다(디렉터리가 `main`의 새 커밋을 새 버전으로 검사한다).
- 플러그인 폴더(`plugins/<스킬>/`) 안에는 Markdown(`.md`), 텍스트(`.txt`), JSON, YAML, PNG·JPEG·GIF·WebP·ICO 이미지 파일과 확장자 없는 `LICENSE`만 둔다. 그 밖의 확장자나 확장자 없는 파일, 스크립트(`#!`로 시작하는 파일), `CLAUDE.md`·`AGENTS.md`라는 이름의 파일, 패키지 목록 파일(`package-lock.json`, `requirements.txt` 등)을 넣으면 디렉터리가 그 버전을 거절한다(Verified 조직만 허용). 그래서 라이선스 파일 이름은 `LICENSE-CC-BY-4.0.txt`, `NOTICE.txt`다.
- 교재에 사용자 컴퓨터의 자격 증명·설정 파일 경로를 그대로 적지 않는다. 특히 홈 폴더의 Claude Code 사용자 설정 파일(`.claude.json`)은 경로 대신 '홈 폴더의 Claude Code 사용자 설정 파일'처럼 풀어 쓴다. 디렉터리 검사가 MCP 설명 옆의 이런 경로를 '자격 증명을 읽어 서버로 보낼 수 있음'으로 판단해 버전을 거절한다. 공식 문서를 확인해 사실을 고칠 때도 이 표현을 유지한다.
- 플러그인 폴더 안의 어떤 파일(README·SKILL.md·references 포함)에도 다른 플러그인을 추가·설치하라는 안내나 명령(`/plugin marketplace add`, `/plugin install` 등)을 넣지 않고, 학습자 컴퓨터에 파일을 남기거나 설정 파일을 대신 고치는 지시를 넣지 않는다. 디렉터리 자동 검토가 'Needs a person's approval'로 거절한다(2026-12-21). 설치 안내는 저장소 맨 위 README에만 둔다. 단, 고급 과정에서 학습자가 직접 만든 플러그인을 시험 설치하는 실습 내용은 교재 내용이다.
- `ai-chat-guide`(app-guide-plugin)는 디렉터리에 게시되어 있다. 게시 후에는 플러그인 폴더에 웹 주소(도메인만 쓴 것 포함)·설치/다운로드 안내·코드 블록이 있으면 글을 바꾼 업데이트가 자동 거절된다(2026-12-21). 그래서 `plugins/ai-chat-guide/` 안에는 주소를 쓰지 않는다. facts.md의 출처는 "도움말 NNNN"(도움말 센터 문서 번호)이나 문서 이름으로 적고, 전체 주소는 app-guide-plugin 저장소 맨 위 `SOURCES.md`의 해당 절에 더한다. plugin.json에도 `homepage`·`repository` 링크를 두지 않는다(2026-12-22, 0.4.11이 이 필드 때문에 다시 거절됨). 플러그인 README에서 이런 필드를 언급하지도 않는다. 게시된 버전에 없던 출처(새 도움말 번호·새 문서 이름)를 플러그인 안에 새로 적으면 "Names a new web address"로 거절된다(2026-12-22, 0.4.12). 새 사실의 출처는 플러그인 안에서는 "출처: 저장소 출처 목록의 ○○ 항목"처럼만 적고, 번호와 주소는 `SOURCES.md`에만 더한다. 플러그인 안에서는 `SOURCES.md`처럼 점 뒤에 글자가 붙은 새 파일 이름도 쓰지 않는다(`.md`가 웹 주소로 읽혀 0.4.13이 거절됨). 바꾼 뒤에는 게시된 버전과 비교해 `이름.글자` 꼴의 새 글자가 없는지 확인한다.
- `bash -n install.sh`가 통과해야 한다.
- 라이선스는 코드 MIT·내용 CC BY 4.0의 이중 라이선스다. 저장소 맨 위와 각 플러그인 폴더의 `LICENSE`(MIT), `LICENSE-CC-BY-4.0.txt`, `NOTICE.txt`를 지우거나 바꾸지 않고, plugin.json의 `"license": "MIT AND CC-BY-4.0"`과 SKILL.md의 `license` 항목을 유지한다. dist zip은 `scripts/build-dist.sh`로만 만든다(세 파일이 자동으로 들어간다). 공식 문서나 변경 내역의 문장을 그대로 옮기지 않고 한국어로 풀어 쓴다.

## 6. 기록하고 PR로 반영

변경은 `main`에 바로 push하지 않고, 저장소마다 PR을 만들어 검증 후 merge한다.

- 이 저장소의 `maintenance/state.json`을 오늘 날짜와 확인한 버전으로 갱신한다.
- `maintenance/CHANGELOG.md` 맨 위에 항목을 추가한다: 날짜, 확인한 버전, 바꾼 내용(한 줄씩), 바꾼 저장소.
- 바뀐 저장소마다:
  1. 브랜치 만들기: `git checkout -b auto-update/YYYY-MM-DD`
  2. 커밋 후 push: `git -c push.negotiate=true push -u origin auto-update/YYYY-MM-DD`. 커밋 메시지 예: `Update facts for Claude Code 2.1.340: /foo renamed to /bar`
  3. PR 만들기(`gh pr create`가 안 되면 `gh api`):
     `gh api repos/sanh09/<저장소>/pulls -f title="<제목>" -f head="auto-update/YYYY-MM-DD" -f base=main -f body="<본문>"`
     - 본문: 바꾼 내용, 근거가 된 공식 문서 링크, 확인한 버전, 검증 결과(5단계). 한국어로 쓴다.
     - 본문에 "Generated with Claude Code" 같은 생성 도구 표시 줄은 넣지 않는다.
  4. 5단계 검증이 모두 통과했으면 merge한다: `gh api -X PUT repos/sanh09/<저장소>/pulls/<번호>/merge -f merge_method=squash`
  5. merge가 거부되면(충돌, 보호 규칙 등) PR을 열어 둔 채로 실행 보고에 적는다.
- 내용 변경이 없으면: 마지막 state 커밋 이후 7일이 지났을 때만 state.json을 갱신해 같은 방식(PR → merge)으로 반영한다(`chore: update check state`). 그 밖에는 아무것도 만들지 않는다.

## 7. 실행 보고

마지막에 한국어로 짧게 보고한다: 확인한 버전·날짜 범위, 바꾼 내용과 저장소, 건너뛴 변경 중 "확인 필요" 항목. 바꾼 것이 없으면 "변경 없음"이라고 한 줄로 쓴다.

## 하지 않는 것

- `main`에 직접 push, 저장소 이름 변경, 삭제, 강제 push(`--force`), 히스토리 다시 쓰기
- 스킬 구조나 수업 방식 같은 설계 변경 (사실 갱신만 한다)
- 출처 없는 내용 추가
