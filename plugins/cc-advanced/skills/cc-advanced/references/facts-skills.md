# Claude Code 고급 사실 정리 3: 스킬 심화 (공식 문서 확인본)

마지막 확인: 2026-12-19 · 나머지는 `facts.md`(확장 기능 선택·MCP·서브에이전트·훅)와 `facts-plugins.md`(플러그인·자동화·병렬 작업)에 있다.

## 스킬 심화
출처: https://code.claude.com/docs/en/skills.md
- 위치: 개인 `~/.claude/skills/`, 프로젝트 `.claude/skills/`, 하위 폴더 `<subdir>/.claude/skills/`, `--add-dir`, 플러그인 `<plugin>/skills/`(호출 `/plugin-name:skill-name`).
- 필드: `name`, `description`(목록에서 `when_to_use`와 합쳐 1,536자에서 잘림), `when_to_use`, `argument-hint`, `arguments`, `disable-model-invocation`, `user-invocable`, `allowed-tools`, `disallowed-tools`, `model`, `effort`, `context`(`fork`면 서브에이전트에서 실행), `agent`, `background`, `hooks`, `paths`, `shell`.
- claude.ai나 Skills API에 올리는 스킬은 `name`, `description`, `license`, `compatibility`, `metadata`, `allowed-tools`만 허용한다.
- 보조 파일: SKILL.md(500줄 이하 권장)에 언제 읽을지 적는다. `scripts/`는 로드하지 않고 실행한다.
- 변수: 달러 기호($)에 이어 쓰는 ARGUMENTS(인자 전체)·숫자 N(N번째 인자)·인자 이름, 그리고 달러 기호와 중괄호로 감싸 쓰는 CLAUDE_SKILL_DIR·CLAUDE_SESSION_ID·CLAUDE_PROJECT_DIR. 정확한 표기는 공식 skills 문서의 예시를 보여 준다.
- MCP 서버가 주는 스킬(Skills over MCP, v2.1.353에서 정식 기능): MCP 서버가 도구와 함께 스킬도 줄 수 있다(claude.ai 커넥터, `claude mcp add`로 추가한 서버, 플러그인의 서버). 스킬 이름은 `<서버>:<스킬>`이다. 예: `docs` 서버의 `pdf` 스킬은 `/docs:pdf report.pdf`처럼 명령으로 부르거나 Claude에게 요청한다. `/`나 `/skills`로 목록을 본다. 필요 버전: v2.1.331 이상, claude.ai 커넥터의 스킬은 v2.1.347 이상. `/login`으로 로그인한 Pro·Max·Ultra는 켜져 있고, Team·Enterprise는 조직이 켜야 한다(2027년 1월 21일부터 기본으로 켜짐). `claude -p`, GitHub Actions, Agent SDK에서는 쓸 수 없다. 서버가 내용을 주므로 `allowed-tools`·`hooks`·`model` 같은 일부 필드, 느낌표로 시작하는 셸 명령 줄, at 기호로 쓰는 파일 참조는 무시된다. 막기: deny 규칙 `Skill(mcp__docs__*)`(그 서버의 스킬 전부) 또는 `Skill(docs:pdf)`(스킬 하나). 매번 묻게 하려면 ask 규칙 `Skill(mcp__docs__*)`. 서버는 스킬을 언제든 바꿀 수 있으므로 믿는 서버만 추가한다. (출처: https://code.claude.com/docs/en/mcp.md)

