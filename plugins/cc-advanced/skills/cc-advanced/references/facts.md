# Claude Code 고급 사실 정리 (공식 문서 확인본)

마지막 확인: 2026-12-19 · 전체 문서 목록: https://code.claude.com/docs/llms.txt
고급 기능은 자주 바뀐다. 세부 형식이 여기와 다르게 동작하면 해당 공식 문서를 다시 확인한다.

## 확장 기능 선택
출처: https://code.claude.com/docs/en/best-practices.md, https://code.claude.com/docs/en/features-overview.md
- CLAUDE.md는 권고(advisory)이고, 훅은 결정적(deterministic)이어서 반드시 실행된다.
- 가끔 필요한 지식·워크플로는 스킬(필요할 때만 로드). 많은 파일을 읽는 조사는 서브에이전트. 외부 시스템은 MCP. 묶어서 공유하려면 플러그인.
- 외부 서비스와는 CLI 도구(`gh`, `aws`, `gcloud`, `sentry-cli`)가 가장 컨텍스트 효율적이다.

## MCP
출처: https://code.claude.com/docs/en/mcp.md
- 원격 HTTP(권장): `claude mcp add --transport http <name> <url>`, 예 `claude mcp add --transport http notion https://mcp.notion.com/mcp`
- 헤더: `--header "Authorization: Bearer YOUR_API_KEY"`
- 로컬 stdio: `claude mcp add [options] <name> -- <command> [args...]`, 예 `claude mcp add --env AIRTABLE_API_KEY=YOUR_API_KEY --transport stdio airtable -- npx -y airtable-mcp-server`. `--`는 Claude 옵션과 서버 실행 명령을 구분한다.
- SSE는 사용 중단(deprecated).
- 플래그: `-s/--scope`, `-e/--env`, `-t/--transport`, `-H/--header`
- 범위: `local`(기본, 홈 폴더의 Claude Code 사용자 설정 파일 안 프로젝트 항목, 나만), `project`(`.mcp.json`, 버전 관리로 공유), `user`(같은 사용자 설정 파일, 모든 프로젝트).
- 같은 서버가 여러 곳에 정의되면 local > project > user > 플러그인 > claude.ai 커넥터 순으로 우선하며, 값은 합쳐지지 않는다.
- `.mcp.json` 형식 예:

  ```json
  {"mcpServers": {"shared-server": {"type": "http", "url": "https://example.com/mcp"}}}
  ```

- `.mcp.json`은 `${VAR}`, `${VAR:-default}` 확장을 지원한다.
- `.mcp.json` 서버는 대화형 세션에서 사용 전 승인을 묻는다. 선택 초기화는 `claude mcp reset-project-choices`.
- 관리: `claude mcp list`, `claude mcp get <name>`, `claude mcp remove <name>`. 세션에서는 `/mcp`(상태: `✔ Connected`, `! Needs authentication`, `✘ Failed to connect`, `⏸ Pending approval`).
- OAuth: `/mcp`에서 서버 선택 후 브라우저 로그인, 또는 `claude mcp login <name>` / `claude mcp logout <name>`.
- claude.ai 커넥터로 추가: `claude mcp add --web <name> <https 주소>`, 예 `claude mcp add --web notion https://mcp.notion.com/mcp`. 원격 서버를 Claude Code 설정이 아니라 claude.ai 계정의 커넥터로 추가한다(claude.ai 로그인 필요. Pro·Max·Ultra는 v2.1.330 이상, Team·Enterprise는 v2.1.332 이상). 브라우저에서 claude.ai로 마무리하고, 열린 세션에서는 `/reload-plugins` 후 `/mcp`로 확인한다. 범위·헤더·OAuth 옵션을 정하려면 `--transport http`를 쓴다. 커넥터 삭제는 `claude mcp remove`가 아니라 claude.ai의 커넥터 설정에서 한다.
- 리소스 참조: `@server:resource`, 예 `@github:repos/owner/repo/issues` (출처: common-workflows)

## 서브에이전트
출처: https://code.claude.com/docs/en/sub-agents.md
- 각자 컨텍스트, 시스템 프롬프트, 도구 권한을 가지고, 끝나면 요약만 돌려준다. 사용량은 메인 대화와 같은 한도에서 차감된다.
- 기본 제공: `Explore`(빠른 코드베이스 탐색, 읽기 전용), `Plan`(plan 모드 조사, 읽기 전용), `general-purpose`(탐색과 수정).
- 위치와 우선순위: 관리형 > `--agents` 플래그 > `.claude/agents/` > `~/.claude/agents/` > 플러그인 `agents/`. 정체성은 파일 이름이 아니라 `name` 필드로 정해진다.
- 필수 필드: `name`(소문자와 하이픈), `description`. 선택: `tools`(생략하면 상속), `model`(`sonnet`, `opus`, `haiku`, `fable`, 전체 모델 ID, `inherit`). 그 밖에 `disallowedTools`, `permissionMode`, `maxTurns`, `skills`, `mcpServers`, `hooks`, `memory`, `effort`, `background`, `isolation: worktree`.
- 만들기: Claude에게 요청하거나, 파일을 직접 쓰거나, `--agents` JSON(세션 한정). 파일 변경은 보통 재시작 없이 반영된다.
- 호출: 자동(description 기반, "use proactively"로 위임 유도), 자연어, `@` 지정, `claude --agent code-reviewer` 또는 settings의 `"agent"`. 끄기: `permissions.deny`에 `Agent(name)`.
- Claude가 띄운 서브에이전트는 기본적으로 백그라운드에서 실행되고, 완료 알림으로 결과가 온다. `Ctrl+B`로 실행 중인 작업을 백그라운드로 보낸다. 백그라운드 서브에이전트의 권한 요청은 메인 세션에 표시된다.

## 훅
출처: https://code.claude.com/docs/en/hooks-guide.md (전체 스키마: https://code.claude.com/docs/en/hooks.md)
- 사용자 정의 셸 명령. 생명주기의 특정 시점에 실행된다. 판단이 필요한 경우를 위한 prompt 기반·agent 기반 훅도 있다.
- 주요 이벤트: `SessionStart`, `UserPromptSubmit`, `PreToolUse`(차단 가능), `PostToolUse`, `Notification`, `SubagentStop`, `Stop`, `PreCompact`. 그 밖에 `FileChanged`, `CwdChanged`, `ConfigChange`, `PermissionRequest`, `SessionEnd` 등이 있다.
- 설정 위치: settings 파일의 `"hooks"` 키. `/hooks`로 훅 브라우저를 연다.
- 형식 예:

  ```json
  {"hooks": {"<Event>": [{"matcher": "Edit|Write", "hooks": [{"type": "command", "command": "..."}]}]}}
  ```

- 입력은 stdin JSON. 예: `jq -r '.tool_input.file_path'`
- 종료 코드 0 = 통과, 2 = 차단(stderr에 이유. 이벤트에 따라 Claude에게 피드백으로 가거나 사용자에게 표시된다). `SessionStart` 등 일부 이벤트는 차단할 수 없다. 구조화 제어는 exit 0 + JSON 출력. 한 훅에서는 한 방식만 쓴다.
- 스크립트 경로에는 `"$CLAUDE_PROJECT_DIR"`를 쓴다. 실행 권한(`chmod +x`)이 필요하다.
- 일치하는 훅은 병렬로 실행된다. matcher는 최대한 좁게 쓴다. 특히 PermissionRequest 자동 승인 훅에 `.*`는 위험하다.
- `@` 파일 참조는 도구 호출이 아니라서 PreToolUse 훅이 실행되지 않는다. 막아야 할 경로는 Read deny 규칙으로 막는다.

## 스킬 심화
출처: https://code.claude.com/docs/en/skills.md
- 위치: 개인 `~/.claude/skills/`, 프로젝트 `.claude/skills/`, 하위 폴더 `<subdir>/.claude/skills/`, `--add-dir`, 플러그인 `<plugin>/skills/`(호출 `/plugin-name:skill-name`).
- 필드: `name`, `description`(목록에서 `when_to_use`와 합쳐 1,536자에서 잘림), `when_to_use`, `argument-hint`, `arguments`, `disable-model-invocation`, `user-invocable`, `allowed-tools`, `disallowed-tools`, `model`, `effort`, `context`(`fork`면 서브에이전트에서 실행), `agent`, `background`, `hooks`, `paths`, `shell`.
- claude.ai나 Skills API에 올리는 스킬은 `name`, `description`, `license`, `compatibility`, `metadata`, `allowed-tools`만 허용한다.
- 보조 파일: SKILL.md(500줄 이하 권장)에 언제 읽을지 적는다. `scripts/`는 로드하지 않고 실행한다.
- 변수: `$ARGUMENTS`, `$N`, `$name`, `${CLAUDE_SKILL_DIR}`, `${CLAUDE_SESSION_ID}`, `${CLAUDE_PROJECT_DIR}`.
- MCP 서버가 주는 스킬(Skills over MCP, v2.1.353에서 정식 기능): MCP 서버가 도구와 함께 스킬도 줄 수 있다(claude.ai 커넥터, `claude mcp add`로 추가한 서버, 플러그인의 서버). 스킬 이름은 `<서버>:<스킬>`이다. 예: `docs` 서버의 `pdf` 스킬은 `/docs:pdf report.pdf`처럼 명령으로 부르거나 Claude에게 요청한다. `/`나 `/skills`로 목록을 본다. 필요 버전: v2.1.331 이상, claude.ai 커넥터의 스킬은 v2.1.347 이상. `/login`으로 로그인한 Pro·Max·Ultra는 켜져 있고, Team·Enterprise는 조직이 켜야 한다(2027년 1월 21일부터 기본으로 켜짐). `claude -p`, GitHub Actions, Agent SDK에서는 쓸 수 없다. 서버가 내용을 주므로 `allowed-tools`·`hooks`·`model` 같은 일부 필드, `!` 명령, `@` 파일 참조는 무시된다. 막기: deny 규칙 `Skill(mcp__docs__*)`(그 서버의 스킬 전부) 또는 `Skill(docs:pdf)`(스킬 하나). 매번 묻게 하려면 ask 규칙 `Skill(mcp__docs__*)`. 서버는 스킬을 언제든 바꿀 수 있으므로 믿는 서버만 추가한다. (출처: https://code.claude.com/docs/en/mcp.md)

