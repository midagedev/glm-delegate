# glm-delegate

**생각은 Claude 세션이, 타이핑은 z.ai 코딩플랜의 GLM-5.3이.**

[English](./README.md) | [한국어](./README.ko.md)

**GLM-5.3** — z.ai 코딩플랜의 그 모델 — 을 헤드리스 구현 서브에이전트로 쓰는 Claude Code 스킬입니다. [crush CLI](https://github.com/charmbracelet/crush)는 하네스일 뿐이고 핵심은 모델입니다. 리드 Claude 세션은 판단이 필요한 일(스펙, diff 리뷰, 게이트, 커밋)만 잡고, 구현·기계적 수정·수치 하네스·코드 조사는 코딩플랜에서 사실상 공짜인 GLM-5.3 토큰으로 위임합니다.

래퍼가 아니라 **실측 영수증이 붙은 운영 매뉴얼**입니다. 스킬 안의 행동 프로파일은 실제 배출된 라운드에서 측정했고, 동일 스펙으로 프런티어(Opus) 팔과 붙인 A/B까지 포함합니다 — GLM-5.3은 패턴 발견·전제 정정·FAIL-first 규율에서 대등했고, 정확히 서술 가능한 세 가지 격차에서 졌으며, 이 스킬은 그 격차를 스펙 수준에서 닫습니다. [실제로 버티나?](#실제로-버티나) 참조.

## 설치

플러그인 마켓플레이스:

```
/plugin marketplace add midagedev/claude-glm-skill
/plugin install glm-delegate@claude-glm-skill
```

또는 설치 스크립트(로컬 오버레이를 쓸 거면 이쪽):

```bash
git clone https://github.com/midagedev/claude-glm-skill
cd claude-glm-skill
./install.sh            # 사용자 스코프: ~/.claude/skills/glm-delegate/
./install.sh --project  # 프로젝트 스코프: ./.claude/skills/glm-delegate/
```

[Claude Code](https://claude.com/claude-code)와, `zai` 프로바이더 키(z.ai 코딩플랜)가 설정된 `crush` CLI가 필요합니다.

[claude-grok-skill](https://github.com/midagedev/claude-grok-skill)과 짝으로 씁니다: 그 스킬이 설치돼 있으면 공유 구현자 preamble(조사 우선, FAIL-first, 보고 형식)을 앞에 붙이고 이 스킬은 GLM 전용 델타만 실습니다. 단독으로도 동작합니다 — 그때는 스펙이 공유 규칙을 직접 실어야 합니다.

## 들어 있는 것

- **런처** (`bin/glm-run.sh`): 격리 config로 GLM-5.3을 헤드리스 구동 — `~/.config/crush`를 건드리지 않는 자동 승인, 세션 데이터를 레포 밖으로, API 키는 로드 시점에만 읽고 어디에도 쓰지 않음.
- **git 가드** (`bin/git-guard.sh`, crush `PreToolUse` 훅): `git -C … commit`, `env … git push`, `sudo git …`, 체이닝까지 — 어떤 철자든 저장소 상태 변경을 차단하고, 조사용 읽기 전용 git은 일부러 열어 둠. 회귀 케이스 29개.
- **실측 행동 프로파일**: 스펙 예산 없이 믿어도 되는 것(건전한 코드, 정직한 공개, 전제 정정)과 실제로 일어난 실패 6종 — 각각을 막는 preamble 규칙(콜드 스타트 검증, 수치+명령, 조용한 머신 증언, 재발 방지는 파일로, 아티팩트/코드 발산 탐지기, 트래커 위생)에 매핑.
- **리드 검수 체크리스트** — 위임된 "완료"는 리드가 diff를 다시 읽고 게이트를 다시 돌리기 전엔 완료가 아니므로.

## 단 하나의 하드 제약

GLM-5.3은 `supports_attachments: false` — **이미지를 못 봅니다.** (실측: 추측하지 않고 못 본다고 말합니다.) 스크린샷 판정과 스타일/룩/UI 상호작용 저작은 비전 가능한 에이전트로 보내세요. 시각 작업의 수치 절반(픽셀 디코딩 스크립트, 캡처 하네스, 게이트)은 GLM-5.3이 합니다.

## 실제로 버티나?

실제 레포(Go+Svelte, 게이트 CI)에서 배출된 라운드 기준, 2026-08:

- **단독 3라운드 전부 출하**: CLI/MCP 경고 기능, FAIL-first 테스트가 붙은 스토어 스키마-발산 복구, 문서 계약 CI 게이트 — 셋 다 리드 검수 후 재작업 없이 main에 안착.
- **동일 스펙 A/B vs Opus 서브에이전트 (N=3)**: 올바른 공용 패턴 찾기(두 팔이 같은 AST 테스트 우회를 독립 발명), 잘못된 스펙 전제 잡기, FAIL-first 증거에서 대등. Opus 팔이 아티팩트 3건을 모두 가져갔는데 격차는 셋 — 2차 UI 상태 상호작용, grep 대신 테스트 호출을 증거로 고르는 감각, 실패 모드(SIGPIPE)를 우연히 피하는 게 아니라 실측하고 설계하는 것. 이 스킬은 그 셋을 스펙 요구사항으로 바꿉니다 — 저렴한 모델 파이프라인이 품질을 강제해야 할 자리가 정확히 거기라서.

정직한 요약: **스펙이 계약을 다 써주면 GLM-5.3은 신뢰할 수 있는 구현 팔이고, 격차는 스펙이 비워 둔 판단에서 납니다.**

## 로컬 오버레이

설치된 스킬의 `references/local-overlay.md`는 사용자 몫입니다: 사이트 로컬 라우팅 규칙, 모델 오버라이드, 추가 금지 사항. `install.sh`가 업그레이드에서 보존하며, 레포는 이 파일을 싣지 않습니다.

## 라이선스

MIT
