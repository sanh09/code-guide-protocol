# Claude Code 고급 사실 정리 2: 플러그인·자동화·병렬 작업 (공식 문서 확인본)

마지막 확인: 2026-12-09 · 확장 기능 선택·MCP·서브에이전트·훅은 `facts.md`, 스킬 심화는 `facts-skills.md`에 있다.

## 플러그인과 마켓플레이스
출처: https://code.claude.com/docs/en/plugin-marketplaces.md
- 마켓플레이스 = `.claude-plugin/marketplace.json`이 있는 디렉터리·저장소. 필수: `name`, `owner`, `plugins`(각 항목 `name`, `source`).
  ```json
  {
    "name": "my-marketplace",
    "owner": { "name": "Your Name" },
    "plugins": [
      { "name": "my-first-plugin", "source": "./plugins/my-first-plugin", "description": "..." }
    ]
  }
  ```
- `source`: 마켓플레이스 루트 기준 상대 경로. `..`는 validate 오류. 다른 소스: `{"source": "github", "repo": "org/repo"}`, `git-subdir`, `url`, `archive`, `npm`.
- 항목 `name` = 설치 ID(`이름@마켓플레이스`). `plugin.json`의 `name` = 스킬 접두사. 둘을 같게 맞춘다.
- 예약 이름: 제3자 플러그인 이름은 `claude-`, `anthropic-`, `anthropics-`, `cc-plugin-`로 시작할 수 없고 `claude`, `anthropic`, `claude-code` 등도 쓸 수 없다(validate가 거부, 2026-11 확인).
- 명령: `claude plugin validate <dir>`, `claude plugin marketplace add <dir|owner/repo>`, `claude plugin install <plugin>@<marketplace>`, `claude plugin list`, `claude plugin details <plugin>`, `claude plugin marketplace remove <name>`. 세션 안에서는 `/plugin ...`, 편집 후 `/reload-plugins`.
- git 저장소에서 바로 설치(v2.1.337 이상): 터미널 세션에서 `/plugin install`을 직접 입력한 뒤 저장소 주소(GitHub `owner/repo`, 사용자 이름 없는 `https://` 클론 주소, `git@` 주소)를 입력하거나 붙여 넣는다. 명령 전체를 한꺼번에 붙여 넣으면 `Marketplace "<name>" not found`가 뜬다. 마켓플레이스를 먼저 추가하지 않아도 되지만 확인 단계 없이 설치되므로, 먼저 저장소를 받아 플러그인 소스를 읽어 본다. 저장소에 플러그인이 하나면 사용자 범위에 설치하고 `/reload-plugins`까지 실행한다. 여러 개면 이름 목록을 보여 주므로 `/plugin install <plugin>@<marketplace>`로 하나를 설치한다.
- 배포: git 호스트에 push → 사용자는 `claude plugin marketplace add <owner>/<repo>`.
- 실제 사례: `sanh09/code-guide-protocol`(마켓플레이스 `sanh09-skills`, 플러그인 `codeguide-basics`, `codeguide-intermediate`, `codeguide-advanced`. 각 플러그인에 스킬 `cc-basics`, `cc-intermediate`, `cc-advanced`가 하나씩 들어 있다).

## 자동화
출처: https://code.claude.com/docs/en/headless.md, https://code.claude.com/docs/en/best-practices.md, https://code.claude.com/docs/en/github-actions.md
- `--bare`: 훅, 스킬, 커스텀 명령, 서브에이전트, 플러그인, MCP, 자동 메모리, CLAUDE.md 자동 탐색을 건너뛴다. 스크립트·SDK 호출에 권장되며, 앞으로 `-p`의 기본값이 될 예정이다. OAuth·키체인을 읽지 않으므로 `ANTHROPIC_API_KEY`(또는 `--settings`의 `apiKeyHelper`)가 필요하다. 넘길 것은 `--append-system-prompt`, `--settings`, `--mcp-config`, `--agents`, `--plugin-dir`로 명시한다.
- `--bare` 없는 `-p`는 신뢰하지 않은 폴더에서도 프로젝트 `.claude/settings.json`의 훅과 `.mcp.json` 서버를 실행한다. 신뢰 확인 창이나 서버별 승인 창이 뜨지 않는다.
- 권한: `--allowedTools`, `--permission-mode auto|dontAsk|acceptEdits`. `dontAsk`는 확인이 필요한 호출을 모두 거부한다. 무인 실행에는 `--permission-prompts none`(v2.1.259+).
- 구조화 출력: `--output-format json --json-schema '{...}'` → `structured_output` 필드(없을 수 있으니 확인).
- 스트리밍: `--output-format stream-json --verbose --include-partial-messages`
- 시스템 프롬프트: `--append-system-prompt`, `--append-system-prompt-file`, 교체는 `--system-prompt`.
- fan-out: `for file in $(cat files.txt); do claude -p "..." --allowedTools "Edit,Bash(git commit *)" --permission-mode dontAsk; done`. 먼저 2~3개로 시험한다. 세션 안에서는 `/batch <instruction>`(5~30개 서브에이전트, 각자 worktree).
- GitHub Actions 빠른 설정: 저장소에서 `claude` 실행 후 `/install-github-app`(gh CLI 필요, 저장소 관리자 권한 필요).
- 예약 실행: 클라우드 예약 작업(claude.ai/code/routines), 데스크톱 예약 작업, GitHub Actions, `/loop`.
- 종료 조건 강제: `/goal` 조건, Stop 훅.

## 병렬 작업과 리뷰
출처: https://code.claude.com/docs/en/common-workflows.md, https://code.claude.com/docs/en/best-practices.md
- `claude --worktree feature-auth`: 격리된 git worktree에서 세션 시작. 커밋이 하나 이상 있어야 하며, 없으면 `Failed to resolve base branch "HEAD"`로 실패한다.
- Writer/Reviewer 패턴, 테스트 작성자와 구현자 분리.
- 적대적 리뷰: 서브에이전트에게 PLAN.md 기준 diff 리뷰를 맡긴다. 번들 스킬 `/code-review`. 정확성·요구 사항에 영향을 주는 것만 보고하게 해서 과잉 설계를 막는다.
- 그 밖에: 데스크톱 앱 병렬 세션, 클라우드 세션, `claude agents`(에이전트 뷰, 연구 미리보기), 에이전트 팀(실험적, 기본 꺼짐).
