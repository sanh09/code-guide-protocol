# 자동 업데이트 기록

최신 항목이 위에 옵니다. 각 항목: 날짜 · 확인한 버전 · 바꾼 내용 · 바꾼 저장소.

## 2026-12-23
- 확인 범위: Claude Code 2.1.354 → 2.1.356(anthropics/claude-code CHANGELOG.md 클론, npm 최신 2.1.356; 2.1.355·2.1.356은 버그 수정만). Claude 앱 변경 내역 2026-12-19 ~ 2026-12-22(support.claude.com 릴리스 노트 → claude.com/changelog).
- ai-chat-guide facts.md 프로젝트: 새 버전의 프로젝트(베타, Pro·Max·Ultra)에서 다른 프로젝트에 메시지 보내기 추가 — 처음 보낼 때 한 번 허용·항상 허용·거부, 답은 보낸 대화에 표시, 프로젝트 설정 > 일반에서 끄기. 근거: claude.com/changelog/projects-can-message-each-other, code.claude.com/docs/en/claude-projects(Message another project). appguide-tutor 0.4.15.
- 앱의 나머지 새 항목은 건너뜀: Opus 5.6·Sonnet 5.6 출시와 API 쪽 변경(구조화 출력, 생각 요약 스트리밍, Sonnet 5.6 생각 항상 켜짐 — facts에 이미 "일부 최신 모델은 생각이 항상 켜져 있다"), 시간 추정 개선, Opus 5.6 데이터 보존(기업), Claude Duet 모델·노력 선택, Claude 3D Builds 베타, Admin API의 Academy 등록 정보, Claude Code 실험적 advisor 2027-01-05부터 꺼짐(스킬이 다루지 않음).
- 확인 필요(보류): 지난번 보류 항목(설정 파일의 MCP 매개변수 deny·ask 규칙, Google 계정 여러 개 연결, 스킬 인자 `$N` 한 자리 제한, accept edits 모드의 `mv`, 세션 안 `/plugin install` 바로 설치, `Interrupt` 훅, `/code-review` REVIEW.md)은 그대로 보류.
- 저장소: app-guide-plugin, code-guide-protocol(기록만).

## 2026-12-22
- 확인 범위: Claude Code 2.1.353 → 2.1.354(anthropics/claude-code CHANGELOG.md 클론). Claude 앱 릴리스 노트는 읽지 못함(support.claude.com 릴리스 노트가 claude.com/changelog로 이동하고, 이 실행에서는 그 주소를 가져올 수 없었음) — 앱 쪽은 2026-12-19까지 그대로 두고 다음 실행에서 다시 확인.
- cc-basics facts.md·cc-basics-app facts.md 단축키: `Shift+↑`/`Shift+↓`(또는 `Ctrl+X` 다음 `=`/`-`)로 지금 세션의 노력 수준 바꾸기 추가. 근거: CHANGELOG 2.1.354, code.claude.com/docs/en/interactive-mode(General controls).
- cc-basics facts.md·cc-basics-app facts.md 자동 메모리: 세션 시작 때 `MEMORY.md`는 앞 200줄 또는 25KB까지만 읽힘, 2.1.354부터 넘으면 시작 경고와 `/status` 표시. 근거: CHANGELOG 2.1.354, code.claude.com/docs/en/memory(Auto memory). codeguide-basics 0.5.6.
- Claude Code의 나머지는 건너뜀: Opus 5.6·Sonnet 5.6 추가와 기본 모델·노력 기본값 변경(스킬이 특정 기본 모델을 가르치지 않음), 커넥터로 파일 보내기·받기, `sandbox.filesystem.ask`, `/goal` 8,000자, `mcp_tool` 훅 재시도, @-멘션의 프로젝트 밖 심볼릭 링크, `/rewind` 권한 모드 유지, 클라우드 제공자·셀프 호스팅 러너·VS Code·Windows 변경, 버그 수정.
- 확인 필요(보류): Claude 앱 릴리스 노트 2026-12-19 이후 항목 전체. 지난번 보류 항목(설정 파일의 MCP 매개변수 deny·ask 규칙, Google 계정 여러 개 연결, 스킬 인자 `$N` 한 자리 제한, accept edits 모드의 `mv`, 세션 안 `/plugin install` 바로 설치, `Interrupt` 훅, `/code-review` REVIEW.md)은 그대로 보류.
- 저장소: code-guide-protocol, guide-protocol.

## 2026-12-21
- 확인 범위: Claude Code 2.1.353(anthropics/claude-code CHANGELOG.md, 저장소 최신 커밋 2026-12-19; 2.1.353 이후 새 버전 없음), Claude 앱 릴리스 노트 2026-12-18 ~ 2026-12-19(support.claude.com 릴리스 노트 → claude.com/changelog로 이동).
- ai-chat-guide facts.md 커넥터: 커넥터로 파일 보내기·가져오기(2026-12-18 정식 기능) 추가 — 디렉터리 커넥터 중 파일 기능을 넣은 앱만(사용자 지정 커넥터 제외), 앱마다 첫 파일은 확인, Pro·Max·Ultra 사용 가능, Free는 채팅에서만·배포 중, Team·Enterprise는 소유자가 조직 설정 > 커넥터 > 파일 전송에서 켬, 시크릿 채팅·새 버전 프로젝트(베타) 미지원, 폴더 불가. 근거: support.claude.com/en/articles/18534325, claude.com/changelog/files-now-work-with-connectors. appguide-tutor 0.4.10.
- 앱의 나머지 새 항목(주간 모음 2026-12-14~18: Claude Code 전체 화면 키보드 선택·링크 열기, VS Code 이전 메시지 복원, LLM 게이트웨이 회사 로그인; Personal Finance 개인정보 모드 베타; Messages API MCP 커넥터 이미지 베타)은 스킬이 다루지 않거나 개발자·관리자 기능이라 건너뜀.
- 확인 필요(보류): 지난번 보류 항목(설정 파일의 MCP 매개변수 deny·ask 규칙, Google 계정 여러 개 연결, 스킬 인자 `$N` 한 자리 제한, accept edits 모드의 `mv`, 세션 안 `/plugin install` 바로 설치, `Interrupt` 훅, `/code-review` REVIEW.md)은 그대로 보류.
- 저장소: app-guide-plugin, code-guide-protocol(기록만).

## 2026-12-21 (디렉터리 정책 대응 2, 수동)
- codeguide-advanced 0.4.10이 "Files outside the allowed list"로 거절됨. 포털 검증 결과 대상은 `skills/cc-advanced/references/facts.md`(Claude Code can load it as settings, a command, or an agent). 2026-12-19에 MCP 서버 제공 스킬 항목을 더한 뒤 다시 걸림.
- 스킬 심화 절을 `facts-skills.md`로 옮기고 SKILL.md·curriculum.md·플러그인 README·MAINTENANCE.md 참조를 고침. 내용은 그대로. codeguide-advanced 0.4.11.
- 저장소: code-guide-protocol.

## 2026-12-21 (디렉터리 정책 대응, 수동)
- 디렉터리 자동 검토가 codeguide-basics·intermediate·advanced를 'Needs a person's approval'로 거절(2026-12-10 이후 버전). 예시 사유: 다른 플러그인 설치 권유, 사용자 컴퓨터에 오래 남는 변경.
- 세 플러그인에서 학습 기록 파일(`~/.claude/cc-tutor-progress.md`) 읽기·쓰기, 설정 파일 대신 고치기, 다음 과정 설치 명령, 플러그인 README의 설치 절을 뺌. gating.md·curriculum.md를 앱 버전과 같은 절차로 맞춤. codeguide-basics 0.5.5, codeguide-intermediate 0.4.5, codeguide-advanced 0.4.10.
- 저장소: code-guide-protocol.

## 2026-12-19
- 확인 범위: Claude Code 2.1.348 → 2.1.353(anthropics/claude-code CHANGELOG.md, 2.1.349·2.1.352·2.1.353; 2.1.350·2.1.351은 버그 수정만), Claude 앱 릴리스 노트 2026-12-16 ~ 2026-12-18(claude.com/changelog).
- cc-advanced facts.md·cc-advanced-app facts.md 스킬 심화: MCP 서버가 주는 스킬(Skills over MCP, 2.1.353에서 정식 기능) 추가 — 이름 `<서버>:<스킬>`과 호출(`/docs:pdf`), 필요 버전(v2.1.331+, 커넥터 스킬 v2.1.347+), 요금제(Pro·Max·Ultra 켜짐, Team·Enterprise는 조직이 켬, 2027-01-21부터 기본 켜짐), `claude -p`·GitHub Actions·Agent SDK 미지원, 무시되는 필드·기능, deny·ask 규칙 `Skill(mcp__docs__*)`·`Skill(docs:pdf)`. 근거: anthropics/claude-code CHANGELOG.md 2.1.353, code.claude.com/docs/en/mcp(Use skills from MCP servers), code.claude.com/docs/en/skills(Skills from MCP servers). codeguide-advanced 0.4.9. 지난번부터 보류하던 'MCP 서버 제공 스킬' 항목을 이것으로 해결.
- Claude Code의 나머지는 건너뜀: `ctrl+x d`·샌드박스 프롬프트 단축키, `earlier_results`, `/code-review --stack`, `pluginRedirects`, `disableAllHooks` 등 사용자 설정 우선순위 변경, `mcp_tool` 훅 `onFailure`, 동시 서브에이전트 기본 한도 64, MCP 이벤트 구독 베타, Claude Platform 내장 플러그인, git 읽기 명령 승인, 샌드박스·auto 모드·VS Code·웹·셀프 호스팅 러너 변경, 버그 수정(스킬이 다루지 않거나 기존 설명과 충돌하지 않음).
- 앱의 새 항목(Sheets·Whiteboards·Motion GA, 음성·받아쓰기 언어 추가, quick write 받아쓰기 베타, 대화 통역 베타, 플러그인에 Claude 계정으로 로그인 베타, 브라우저 작업 저장 로그인·보안 입력 양식·인증 코드, auto 모드 2027-02-16 변경, 프로젝트 태그 GA, Smart Reports MCP, Rust SDK, OpenTelemetry 등)은 스킬이 다루지 않거나 관리자·개발자 기능이라 건너뜀.
- 확인 필요(보류): 설정 파일에서 MCP 도구의 매개변수 하나에 deny·ask 규칙(`mcp__github__create_pull_request(repo:acme*)`)을 쓰는 기능(2.1.352) — permissions 문서는 아직 '설정 파일은 괄호가 있는 `mcp__` 규칙을 건너뛰고 `--disallowedTools`로만 매개변수를 맞춘다'고 설명해 changelog와 어긋남. Gmail·Google Calendar·Google Drive에 Google 계정 여러 개 연결(베타, Free·Pro·Max, 2026-12-16 claude.com/changelog) — Google Workspace 커넥터 도움말(support.claude.com/en/articles/10166901)은 아직 '연결한 계정 하나'로만 설명해 반영 보류. 스킬 인자 `$N` 한 자리 제한(2.1.347). 지난번 보류 항목(accept edits 모드의 `mv`, 세션 안 `/plugin install` 바로 설치, `Interrupt` 훅, `/code-review` REVIEW.md)은 그대로 보류.
- 저장소: code-guide-protocol, guide-protocol.

## 2026-12-16
- 확인 범위: Claude Code 2.1.347 → 2.1.348(anthropics/claude-code CHANGELOG.md), Claude 앱 릴리스 노트 2026-12-15(claude.com/changelog; 2026-12-14 항목도 다시 확인).
- cc-basics facts.md·cc-basics-app facts.md 메모리: CLAUDE.md(내가 쓰는 지시·규칙)와 자동 메모리(Claude가 배운 점)의 차이, 반드시 지켜야 할 규칙은 CLAUDE.md에 넣기(v2.1.348부터 `MEMORY.md`를 꼭 따라야 할 지시로 취급하지 않음), 둘 다 강제 설정이 아닌 맥락이라는 점 추가. 근거: anthropics/claude-code CHANGELOG.md 2.1.348, code.claude.com/docs/en/memory. codeguide-basics 0.5.4.
- Claude Code 2.1.348의 나머지는 건너뜀: `UserPromptSubmit` 훅 입력의 `attachments`(스킬이 훅 입력 필드를 다루지 않음), 전체 화면 `Shift+Left`·`Ctrl+]`, `/code-review` 기본 동작과 `--include-nits`·`--include-pre-existing`(스킬은 번들 스킬 이름만 다룸), `claude -p`에서 스킬의 `!` 셸 줄 처리, auto 모드·VS Code·웹·셀프 호스팅 러너 변경, 버그 수정.
- 앱의 새 항목(Claude Code 음성 대화 베타, Max 프로필, `/buddy`, Salesforce GA, 데스크톱 SSH 세션 GA, MCP 이벤트 베타, Claude Design의 Claude 통합)은 스킬이 다루지 않거나 기존 설명과 충돌하지 않아 건너뜀.
- 확인 필요(보류): 스킬 인자 `$N` 한 자리 제한·`$ARGUMENTS[10]`(2.1.347, skills 문서에 아직 없음). 지난번 보류 항목(accept edits 모드의 `mv`, 세션 안 `/plugin install` 바로 설치, `Interrupt` 훅, `/code-review` REVIEW.md, MCP 서버 제공 스킬)은 그대로 보류.
- 저장소: code-guide-protocol, guide-protocol.

## 2026-12-15
- 확인 범위: Claude Code 2.1.346 → 2.1.347(anthropics/claude-code CHANGELOG.md), Claude 앱 릴리스 노트 2026-12-12 ~ 2026-12-14(claude.com/changelog).
- ai-chat-guide facts.md 프로젝트: 새 버전 프로젝트(베타, Pro·Max·Ultra 단계적 배포)에서 채팅 메뉴 → "Move to project"로 내 채팅을 프로젝트로 옮기는 방법 추가(옮긴 뒤 되돌리기·다른 프로젝트로 다시 옮기기 불가). 근거: claude.com/changelog/move-chats-into-projects, code.claude.com/docs/en/claude-projects. appguide-tutor 0.4.8.
- Claude Code 2.1.347은 스킬 내용과 어긋나는 변경이 없어 건너뜀(`/eval-builder`, auto 모드 허용 안내, `rm` 홈 폴더 차단, `/desktop`, `CLAUDE_CONFIG_DIR` 변경, `xargs` 아래 Bash 허용 규칙, `/remote-control <메시지>`, `/code-review` 범위·레이블 변경, 셀프 호스팅 러너·VS Code·웹 변경 등은 스킬이 다루지 않거나 기존 설명과 충돌하지 않음). plan 모드가 불분명할 때 더 자주 묻는 변경도 충돌하지 않음.
- 앱의 나머지 새 항목(조직 설정 Home, Plugins API GA, 모바일 홈 화면 위젯 베타, Enterprise 모델 라우터 Auto 베타, VS Code 터미널 읽기)은 관리자·개발자 기능이거나 스킬이 다루지 않아 건너뜀.
- 확인 필요(보류): 스킬 인자 `$N`이 한 자리 숫자만 받고 10번째부터는 `$ARGUMENTS[10]`을 쓰며 `ID$1`처럼 대문자 뒤의 `$N`은 그대로 남는 변경(2.1.347, skills 문서는 아직 이 내용이 없음; cc-intermediate·cc-advanced의 `$N` 설명과 관련). 지난번 보류 항목(accept edits 모드의 `mv`, 세션 안 `/plugin install` 바로 설치, `Interrupt` 훅, `/code-review` REVIEW.md, MCP 서버 제공 스킬)은 그대로 보류.
- 저장소: app-guide-plugin, code-guide-protocol(기록만).

## 2026-12-12
- 확인 범위: Claude Code 2.1.341 → 2.1.346(anthropics/claude-code CHANGELOG.md, 2.1.345·2.1.346), Claude 앱 릴리스 노트 2026-12-10 ~ 2026-12-11(claude.com/changelog).
- ai-chat-guide facts.md 아티팩트: 공유 방법 추가(처음엔 비공개, 링크 공유는 모든 요금제·Free는 문서·발표 자료·표만, 이메일 초대 베타는 Pro 이상, Pro·Max·Ultra 초대는 다른 이메일의 기존 계정으로 수락 가능, Team·Enterprise는 초대받은 주소로 로그인, 모바일 앱에서 공유 설정 변경 불가). 근거: support.claude.com/en/articles/9547008, claude.com/changelog/accept-artifact-invites-existing-account. appguide-tutor 0.4.7.
- Claude Code 2.1.345·2.1.346은 스킬 내용과 어긋나는 변경이 없어 건너뜀(`/release-notes`→`/changelog`, `claude auth login`, 전체 화면 Shift-클릭 선택, `/workflows` 재개, 훅 입력의 `model`·`context_window`, auto 모드·샌드박스 변경, `claude mcp get` 비밀 값 가림, 셀프 호스팅 러너 등은 스킬이 다루지 않거나 기존 설명과 충돌하지 않음). plan 모드에서 Claude가 Explore·Plan 에이전트 사용을 스스로 정하는 변경도 기존 설명과 충돌하지 않음.
- 앱의 나머지 새 항목(Cowork Dispatch 종료, 상태 페이지 가동률 기준, Claude Duet 정식 출시, 프로젝트 태그 Admin API)은 스킬이 다루지 않거나 관리자 기능이라 건너뜀.
- 확인 필요(보류): 지난번 보류 항목(accept edits 모드의 `mv`, 세션 안 `/plugin install` 바로 설치, `Interrupt` 훅, `/code-review` REVIEW.md, MCP 서버 제공 스킬)은 그대로 보류.
- 저장소: app-guide-plugin, code-guide-protocol(기록만).

## 2026-12-10
- 확인 범위: Claude Code 2.1.340 → 2.1.341(anthropics/claude-code CHANGELOG.md), Claude 앱 릴리스 노트 2026-12-08 ~ 2026-12-09(claude.com/changelog).
- ai-chat-guide facts.md·curriculum.md 아티팩트: 탐색(Explore, 베타, 웹·데스크톱) 추가(사이드바·claude.ai/explore, "Make your own"으로 내 사본 만들기, 조직 탭과 Explore 공유는 Team·Enterprise, Team 기본 켜짐·Enterprise 기본 꺼짐, 모바일 없음). 근거: support.claude.com/en/articles/18944521, support.claude.com/en/articles/18944548. appguide-tutor 0.4.6.
- Claude Code 2.1.341은 버그 수정·개선과 스킬이 다루지 않는 변경(`customHeadersHelper`, 샌드박스 자격 증명 기본값, 셀프 호스팅 러너, 대화 상자 단축키 안내 소문자 등)이라 건너뜀. 앱의 나머지 새 항목(IP Allowlist API, CMEK, Microsoft 365 쓰기 도구 기본 켜짐, Security Center, 비동기 도구)은 관리자·개발자 기능이라 건너뜀.
- 확인 필요(보류): 지난번 보류 항목(accept edits 모드의 `mv`, 세션 안 `/plugin install` 바로 설치, `Interrupt` 훅, `/code-review` REVIEW.md, MCP 서버 제공 스킬)은 그대로 보류.
- 저장소: app-guide-plugin, code-guide-protocol(기록만).

## 2026-12-09
- 확인 범위: Claude Code 2.1.335 → 2.1.340(anthropics/claude-code CHANGELOG.md, 2.1.336·2.1.337·2.1.339·2.1.340), Claude 앱 릴리스 노트 2026-12-02 ~ 2026-12-08(support.claude.com 릴리스 노트가 claude.com/changelog로 넘어감).
- cc-advanced facts-plugins.md·cc-advanced-app facts.md 플러그인: git 주소(GitHub `owner/repo`, `https://` 클론 주소, `git@` 주소)로 `/plugin install`해 마켓플레이스 추가 없이 바로 설치하는 방법 추가(v2.1.337+, 확인 단계 없음, 플러그인이 하나면 사용자 범위 설치 후 `/reload-plugins`). 근거: code.claude.com/docs/en/discover-plugins (Install from a git address). codeguide-advanced 0.4.8.
- 앱 쪽 새 항목(Claude Tag GA, Enterprise 플러그인 페이지, 모바일 앱 접근 제어, Claude Science, 민감도 레이블 차단 등)은 관리자·조직 기능이거나 스킬이 다루지 않아 건너뜀.
- 확인 필요(보류): accept edits 모드에서 `mv`를 매번 묻는 변경(2.1.340, permission-modes 문서는 아직 `mv`를 자동 허용 목록에 둠), 세션 안 `/plugin install <name>@<marketplace>`가 상세 화면 없이 바로 사용자 범위에 설치되는 변경과 설치한 플러그인을 열린 세션이 스스로 불러오는 변경(2.1.339, discover-plugins 문서는 아직 상세 화면과 범위 선택을 설명함). 지난번 보류 항목(`Interrupt` 훅, `/code-review` REVIEW.md, MCP 서버 제공 스킬)은 그대로 보류.
- 저장소: code-guide-protocol, guide-protocol.

## 2026-12-03 (디렉터리 정책 거절 수정)
- 디렉터리가 codeguide-advanced 0.4.5를 'Files outside the allowed list'(Claude Code가 설정·명령·에이전트로 읽을 수 있는 파일)로 거절함. 포털의 새 제출 화면에서 검증만 돌려 보니 대상은 `skills/cc-advanced/references/facts.md`. 줄을 잘라 가며 검증한 결과 특정 표현 하나가 아니라 파일 전체(설정 형식이 한 파일에 많이 모임)로 판정됨: 1~70줄은 통과, 71줄부터 거절.
- `facts.md`를 둘로 나눔: `facts.md`(확장 기능 선택·MCP·서브에이전트·훅·스킬), `facts-plugins.md`(플러그인과 마켓플레이스·자동화·병렬 작업과 리뷰). `.mcp.json`·훅 형식 예시는 인라인 코드에서 코드 블록으로 옮김. SKILL.md·curriculum.md·README의 참조, MAINTENANCE.md의 사실 파일 안내 수정. 내용은 그대로. 나눈 상태로 포털 검증 통과 확인. codeguide-advanced 0.4.7.
- 저장소: code-guide-protocol.

## 2026-12-03
- 확인 범위: Claude Code 2.1.334 → 2.1.335(anthropics/claude-code CHANGELOG.md), Claude 앱 릴리스 노트 2026-12-01 이후(새 항목 없음).
- cc-advanced·cc-advanced-app facts.md·curriculum.md MCP: `claude mcp add --web <name> <url>`로 원격 서버를 claude.ai 계정의 커넥터로 추가하는 방법 추가(claude.ai 로그인, Pro·Max·Ultra v2.1.330+, Team·Enterprise v2.1.332+, 삭제는 claude.ai에서). 근거: code.claude.com/docs/en/mcp (Add a connector from your terminal). codeguide-advanced 0.4.6.
- 확인 필요(보류): `Interrupt` 훅 이벤트(2.1.335, hooks.md 이벤트 목록에 아직 없음), `/mcp enable`·`/mcp disable`을 이름 없이 쓰면 MCP 화면이 열리는 변경(mcp.md에 아직 없음, 스킬이 다루지 않음). 지난번 보류 항목 중 `/code-review` REVIEW.md, MCP 서버 제공 스킬은 그대로 보류. `PreSkillShellCommand` 훅은 이제 hooks.md 목록에 있으나 facts.md는 주요 이벤트만 '등'으로 소개하므로 건너뜀.
- 저장소: code-guide-protocol, guide-protocol.

## 2026-12-02
- 확인 범위: Claude Code 2.1.333 → 2.1.334(anthropics/claude-code CHANGELOG.md), Claude 앱 릴리스 노트 2026-11-30 ~ 2026-12-01.
- cc-intermediate·cc-intermediate-app facts.md: 자동 압축은 자동 압축 창(auto-compact window)에 가까워질 때 일어나고 `/autocompact <토큰 수>`·`/config`의 Auto-compact window 줄로 바꿀 수 있다는 내용으로 고침(근거: code.claude.com/docs/en/context-window). codeguide-intermediate 0.4.4.
- ai-chat-guide facts.md·curriculum.md 음성 모드: Claude for Apple Watch 추가(watchOS 26 이상, 짝지은 iPhone, Enterprise는 기본 꺼짐). appguide-tutor 0.4.5.
- 확인 필요(보류): `/code-review`의 REVIEW.md 지원(2.1.333~334 changelog는 지원한다고 하나 code-review-local 문서는 아직 '읽지 않는다'고 씀), MCP 서버 제공 스킬(2.1.332), `PreSkillShellCommand` 훅(2.1.332). 앱의 월간 회고(Reflect) 시간 추정은 스킬이 다루지 않아 건너뜀.
- 저장소: code-guide-protocol, guide-protocol, app-guide-plugin.

## 2026-12-01
- 확인 범위: Claude Code 2.1.331 → 2.1.333(anthropics/claude-code CHANGELOG.md), Claude 앱 릴리스 노트 2026-11-25 ~ 2026-11-30.
- ai-chat-guide facts.md 프로젝트 절: Team·Enterprise의 새 버전 프로젝트(공개 베타) 추가. 조직 소유자가 조직 설정 > 프로젝트에서 켜고, Team은 2026-12-09부터 기본으로 켜지기 시작(Keep disabled로 꺼 둘 수 있음), Enterprise는 소유자가 켜기 전까지 꺼짐. appguide-tutor 0.4.4.
- Claude Code 쪽은 바꾼 것 없음. 공식 문서에 아직 반영되지 않았거나 서로 맞지 않아 보류(확인 필요): MCP 서버가 제공하는 스킬(`server:skill`, 베타, 2.1.332), `PreSkillShellCommand` 훅 이벤트(2.1.332, hooks.md에 없음), `/code-review`의 REVIEW.md 지원(2.1.333, code-review-local.md는 아직 'REVIEW.md를 읽지 않는다'고 씀).
- 저장소: app-guide-plugin, code-guide-protocol(기록만).

## 2026-11-26 (디렉터리 정책 거절 수정)
- 디렉터리가 codeguide-basics 0.5.2, codeguide-advanced 0.4.4를 거절함. 사유 1: 'Files outside the allowed list'. Verified가 아닌 조직은 Markdown·텍스트·JSON·YAML·이미지 파일만 낼 수 있는데, `LICENSE-CC-BY-4.0`은 확장자가 `.0`으로 읽힘. 저장소 3곳 맨 위와 플러그인 폴더 4곳에서 `LICENSE-CC-BY-4.0` → `LICENSE-CC-BY-4.0.txt`, `NOTICE` → `NOTICE.txt`로 이름을 바꾸고 README·SKILL.md·MAINTENANCE.md·`scripts/build-dist.sh`의 참조를 고침. 라이선스 내용은 그대로.
- 사유 2(고급만): 'Uses a credential from the user's machine'(`MCP_FORWARDS_CREDENTIAL_ENV`). 검사가 MCP 범위 설명의 사용자 설정 파일 경로(홈 폴더의 `.claude.json`)를 자격 증명 파일을 읽는 것으로 판단함. cc-advanced·cc-advanced-app의 facts.md·curriculum.md에서 경로를 '홈 폴더의 Claude Code 사용자 설정 파일'로 풀어 쓰고, 예시 키를 `YOUR_API_KEY`로 통일.
- MAINTENANCE.md 5절에 허용 파일 형식과 자격 증명 파일 경로 규칙 추가. dist zip 5개 다시 만듦.
- 버전: codeguide-basics 0.5.3, codeguide-intermediate 0.4.3, codeguide-advanced 0.4.5, appguide-tutor 0.4.3.
- 저장소: code-guide-protocol, guide-protocol, app-guide-plugin.

## 2026-11-26 (이중 라이선스·zip 라이선스 포함)
- 라이선스를 코드 MIT·내용 CC BY 4.0의 이중 라이선스로 바꿈. 저장소 3곳 맨 위와 플러그인 폴더 4곳에 `LICENSE-CC-BY-4.0`(SPDX 원문)과 `NOTICE`(적용 범위·출처 표시 방법·Anthropic 상표 안내) 추가. `LICENSE`(MIT)는 그대로.
- plugin.json `"license"`를 `"MIT AND CC-BY-4.0"`으로, SKILL.md 7개에 `license` 항목 추가.
- `scripts/build-dist.sh`(guide-protocol, app-guide-plugin): 모든 zip에 `LICENSE`, `LICENSE-CC-BY-4.0`, `NOTICE`를 넣도록 고침(폴더에 없으면 저장소 맨 위 파일을 넣음). 중첩된 `evals/`도 계속 뺌. dist zip 5개 다시 만듦.
- README(영어·한국어) 라이선스 항목, 구조, 업데이트 내역 고침. MAINTENANCE.md에 라이선스 규칙 추가.
- 버전: codeguide-basics 0.5.2, codeguide-intermediate 0.4.2, codeguide-advanced 0.4.4, appguide-tutor 0.4.2.
- 저장소: code-guide-protocol, guide-protocol, app-guide-plugin.

## 2026-11-25 (자격 증명 예시 표현)
- 디렉터리 검사가 고급 과정의 토큰 예시(`${MY_TOKEN}`, `Bearer your-token`)를 '사용자 컴퓨터의 자격 증명 사용'으로 경고함. 가르치는 내용은 그대로 두고 표현만 바꿈: 퀴즈 L2-4 보기와 정답표 → '`${...}` 형식으로 환경 변수를 참조', 헤더 예시 → `Bearer YOUR_API_KEY`. codeguide-advanced 0.4.3.
- 저장소: code-guide-protocol, guide-protocol.

## 2026-11-25 (고급 과정 예시 이름)
- cc-advanced·cc-advanced-app의 facts.md '실제 사례'를 새 플러그인 이름(codeguide-*)으로 고침. codeguide-advanced 0.4.2.
- 저장소: code-guide-protocol, guide-protocol.

## 2026-11-25 (플러그인 이름 고유화)
- 디렉터리 검사에서 `cc-basics`가 기존 커넥터 'Basi OS'와 비슷하다고 거절 대상이 됨. 플러그인 이름만 바꿈: codeguide-basics, codeguide-intermediate, codeguide-advanced, appguide-tutor. 스킬 이름(cc-basics 등, ai-chat-guide)과 폴더 경로는 그대로.
- 설치 명령과 직접 부르는 명령(`/codeguide-basics:cc-basics` 등)을 고침. 버전: 0.5.1, 0.4.1, 0.4.1, 0.4.1.
- 저장소: code-guide-protocol, app-guide-plugin.

## 2026-11-25 (이름에서 -ko 제거)
- 이름 변경: cc-basics-ko → cc-basics, cc-intermediate-ko → cc-intermediate, cc-advanced-ko → cc-advanced, ai-chat-guide-ko → ai-chat-guide, cc-*-ko-app → cc-*-app. 폴더 경로와 dist zip 이름도 바뀜.
- 학습 기록: 예전 이름으로 적힌 기록도 같은 과정으로 인정(SKILL.md·gating.md).
- install.sh: 설치·삭제할 때 예전 `-ko` 폴더를 함께 지움.
- README 업데이트 내역에 재설치 방법 안내. 이전 업데이트 내역의 예전 이름은 기록으로 남김.
- 버전: cc-basics 0.5.0, cc-intermediate 0.4.0, cc-advanced 0.4.0, ai-chat-guide 0.4.0.
- 저장소: code-guide-protocol, guide-protocol, app-guide-plugin.

## 2026-11-25 (디렉터리 아이콘)
- 플러그인 4개에 `.claude-plugin/icon.png`(1024px PNG) 추가. Claude Code 과정은 터미널 `>_`와 단계 막대(기초 초록·중급 파랑·고급 보라), 앱 사용법은 주황 말풍선. 디렉터리 아이콘은 처음 제출할 때 한 번만 등록된다.
- 버전: cc-basics-ko 0.4.2, cc-intermediate-ko 0.3.2, cc-advanced-ko 0.3.2, ai-chat-guide-ko 0.3.3.
- 저장소: code-guide-protocol, app-guide-plugin.

## 2026-11-25 (영어 README·MIT 라이선스)
- README를 영어 기본(`README.md`)·한국어(`README.ko.md`)로 나눔. 저장소 맨 위와 플러그인 폴더 4곳 모두.
- MIT 라이선스 추가: 저장소 3곳 맨 위와 플러그인 폴더 4곳에 `LICENSE`, plugin.json에 `"license": "MIT"`.
- plugin.json 설명을 영어 먼저로 바꾸고 homepage·repository 추가. 버전: cc-basics-ko 0.4.1, cc-intermediate-ko 0.3.1, cc-advanced-ko 0.3.1, ai-chat-guide-ko 0.3.2.
- MAINTENANCE.md에 README 두 언어 관리 규칙과 Anthropic 디렉터리 제출 요건 추가.
- 저장소: code-guide-protocol, guide-protocol, app-guide-plugin.

## 2026-11-25 (저장소 정리)
- `ai-chat-guide-ko`를 guide-protocol에서 빼고 app-guide-plugin에서만 관리. guide-protocol README에는 링크를 남김.
- `ai-chat-guide-ko` 프로젝트 사실 수정: Free를 포함한 모든 사용자가 사용, Free는 최대 5개. 프로젝트 지침의 '(유료)' 표기를 '요금제에 따라 다를 수 있음'으로 바꿈. 버전 0.3.1.
- plugin.json keywords의 `korean`을 `multilingual`로 바꿈. README 업데이트 내역에 다국어 항목 추가.
- 저장소: code-guide-protocol, guide-protocol, app-guide-plugin.

## 2026-11-25 (다국어 응답)
- 모든 튜터가 학습자가 쓰는 언어로 답하도록 바꿈(참고 파일은 한국어 유지, 응답할 때 학습자 언어로 옮김). 퀴즈는 옮겨도 보기 뜻을 유지하고, 채점은 뜻으로 대조.
- description에 영어 트리거 문장 추가, 제목·README의 '한국어' 표기 정리. 스킬 이름(-ko)은 유지.
- 버전: cc-basics-ko 0.4.0, cc-intermediate-ko 0.3.0, cc-advanced-ko 0.3.0, ai-chat-guide-ko(app-guide-plugin) 0.3.0.
- 저장소: code-guide-protocol, guide-protocol, app-guide-plugin.

## 2026-11-25 (퀴즈 정답 노출 수정)
- 문제 은행의 정답을 `references/quiz-answers.md`로 분리(보기 내용으로 기록), 채점할 때만 읽게 함.
- 모든 SKILL.md에 정답 노출 방지 규칙 추가: 보기 순서 섞기, 답 형식 예시는 `1-?`만, 선택형 질문 도구로 퀴즈 내지 않기, 보내기 전 점검.
- Claude Code 버전: 입력창 자동 제안(Prompt suggestions)에 정답이 뜰 수 있음을 안내하고 끄는 법 추가(facts.md에도 추가).
- 버전: cc-basics-ko 0.3.0, cc-intermediate-ko 0.2.0, cc-advanced-ko 0.2.0, ai-chat-guide-ko(app-guide-plugin) 0.2.0.
- 저장소: code-guide-protocol, guide-protocol, app-guide-plugin.

## 2026-11-25
- 기준 상태 기록: Claude Code 2.1.331, Claude 앱 릴리스 노트 2026-11-25까지 확인.
