# REVIEW.md

이 저장소의 PR을 리뷰할 때 지킬 규칙이에요. PR Review Lite의 Codex 리뷰는 기본 브랜치의 이 파일을 읽고, 규칙을 쓴 지적에 `[R-01]`처럼 ID를 붙여요.
Review rules for this repository. PR Review Lite's Codex review reads this file from the default branch and tags findings with rule IDs such as `[R-01]`.

## 규칙 / Rules

- **R-01** · `skills/codebase-brain/src/sanitize.mjs`, `skills/codebase-brain/src/pg/snapshot.mjs` · 원본 코드와 GitHub 데이터의 비밀값을 저장 및 출력 전에 가리고, 공유 DB로 보낼 데이터에서 비밀값이 발견되면 업로드를 중단한다. · `test/security/secrets.test.mjs`와 `test/pg/snapshot.test.mjs`의 비밀값 검사를 확인한다.
- **R-02** · `skills/codebase-brain/sql/`, `skills/codebase-brain/src/pg/` · 읽기 역할의 SELECT 전용 권한과 쓰기 역할의 제한된 권한을 유지한다. 발행이 실패하거나 재시도되어도 독자가 완전히 발행된 버전을 읽을 수 있어야 한다. · `sql/002_roles.sql`의 권한과 `test/pg/publish.test.mjs`, `test/pg/faults.test.mjs`의 실패 사례를 확인한다.
- **R-03** · `skills/codebase-brain/ci/brain-{bootstrap,publish,test}.yml` · 발행 워크플로가 운영 저장소의 기본 브랜치에서 고정된 원본 저장소를 읽도록 유지한다. 테스트에는 격리된 Neon 프로젝트를 사용하고 운영 DB 쓰기 자격 증명은 발행 단계에만 전달한다. · CI 템플릿의 `permissions`, `concurrency`, 체크아웃 ref, 단계별 `env`와 `test/phase3/workflow.test.mjs`를 확인한다.
- **R-04** · `skills/skill-eval/skill_eval/{isolation,probe,runner,trajectory}.py` · 시행별 임시 경로와 자격 증명 격리를 유지하고, 결과와 로그는 비밀값 제거 후 저장한다. 중단된 실행에서도 완료된 시행의 기록을 복구할 수 있어야 한다. · `tests/test_credentials.py`, `tests/test_network_secrets.py`, `tests/test_run_lock.py`를 실행한다.
- **R-05** · `README.md`, `skills/*/README.md`, `docs/` · 실험 요약에는 비교 조건, 분모, 적용 범위와 근거를 명시한다. 설정 예시의 경로와 명령을 해당 스킬 문서 및 구현과 맞춘다. · 변경된 링크와 예시를 따라가고 루트 README의 수치를 상세 표 및 공개 근거와 대조한다.

## 검사 / Checks

- 문서 변경은 `git diff --check <base>...<head>`를 실행하고 변경된 링크, 설정 경로, 예시와 집계를 확인한다.
- Codebase Brain은 `skills/codebase-brain/`에서 Node.js 22.13 이상으로 `npm ci`와 `npm test`를 실행한다. 마스킹·토큰 처리 변경에는 `npm run test:security`를, 갱신·워크플로 변경에는 `npm run test:phase3`를 추가한다. 실행 명령은 `skills/codebase-brain/package.json`에 있다.
- Postgres 통합 검사는 `skills/codebase-brain/`에서 테스트 전용 Neon 프로젝트로 `node --test --test-concurrency=1 --test-timeout=900000 "test/pg/*.test.mjs"`를 실행한다. 필요한 테스트 변수와 시크릿은 `skills/codebase-brain/ci/brain-test.yml`에 있다.
- Skill Eval은 `skills/skill-eval/`에서 Python 3.11 이상으로 `uv run --with pytest pytest tests`를 실행한다. 사용법은 `skills/skill-eval/README.md`에 있다.

## 위험 경로 / Risky paths

- .gitignore · 🔴 78 · #1
- docs/phase1-design.md · 🔴 78 · #1
- docs/phase1-impl-plan.md · 🔴 78 · #1
- docs/phase2-design.html · 🔴 78 · #1
- docs/phase2-design.md · 🔴 78 · #1
- docs/phase3-design.html · 🔴 78 · #1
- docs/phase3-design.md · 🔴 78 · #1
- skills/codebase-brain/.gitignore · 🔴 78 · #1
- skills/codebase-brain/README.md · 🔴 78 · #1
- skills/codebase-brain/SKILL.md · 🔴 78 · #1
- skills/codebase-brain/ci/brain-bootstrap.yml · 🔴 78 · #1
- skills/codebase-brain/ci/brain-publish.yml · 🔴 78 · #1
- skills/codebase-brain/ci/brain-test.yml · 🔴 78 · #1
- skills/codebase-brain/package-lock.json · 🔴 78 · #1
- skills/codebase-brain/package.json · 🔴 78 · #1
- skills/codebase-brain/scripts/sandbox-setup.mjs · 🔴 78 · #1
- skills/codebase-brain/sql/001\_init.sql · 🔴 78 · #1
- skills/codebase-brain/sql/002\_roles.sql · 🔴 78 · #1
- skills/codebase-brain/sql/003\_brain\_english.sql · 🔴 78 · #1
- skills/codebase-brain/sql/004\_chunk\_title\_trgm.sql · 🔴 78 · #1
- skills/codebase-brain/src/answer.mjs · 🔴 78 · #1
- skills/codebase-brain/src/build.mjs · 🔴 78 · #1
- skills/codebase-brain/src/cli.mjs · 🔴 78 · #1
- skills/codebase-brain/src/context.mjs · 🔴 78 · #1
- skills/codebase-brain/src/db.mjs · 🔴 78 · #1
- skills/codebase-brain/src/errors.mjs · 🔴 78 · #1
- skills/codebase-brain/src/files.mjs · 🔴 78 · #1
- skills/codebase-brain/src/fmt.mjs · 🔴 78 · #1
- skills/codebase-brain/src/gh-actions.mjs · 🔴 78 · #1
- skills/codebase-brain/src/gh-client.mjs · 🔴 78 · #1
- 외 126개 경로 / 126 more paths

## 있었던 일 / History

| PR | 상태 / State | 위험 / Risk | 바뀐 곳 / Files | 의도 / Intent | 물을 것 / Question |
| --- | --- | --- | --- | --- | --- |
| #1 Phase 1–3: GitHub 메모리, 팀 brain(Neon), 자동 갱신 + 설계 문서 | closed | 🔴 78 | .gitignore, docs/phase1-design.md, docs/phase1-impl-plan.md, docs/phase2-design.html, docs/phase2-design.md, docs/phase3-design.html, docs/phase3-design.md, skills/codebase-brain/.gitignore 외 138개 / +138 | 세미나 뒤에 만든 Phase 1–3을 main에 합칩니다. 설계 문서도 같이 들어갑니다. | 영향받는 경로의 실패·재시도 사례를 어떤 검사로 확인했나요? |
| #7 skill-eval: exact probe verdicts, extra deny paths, redact before write, run lock | closed | 🟠 54 | skills/skill-eval/README.md, skills/skill-eval/SKILL.md, skills/skill-eval/skill\_eval/cli.py, skills/skill-eval/skill\_eval/isolation.py, skills/skill-eval/skill\_eval/probe.py, skills/skill-eval/skill\_eval/runner.py, skills/skill-eval/skill\_eval/trajectory.py, skills/skill-eval/tests/conftest.py 외 6개 / +6 | \#\# 문제 | 기존 호출 경로에서 예상 동작을 확인할 검사가 있나요? |
| #11 skill-eval: deny Claude Code's shared temp folder in trials | closed | 🟠 54 | skills/skill-eval/README.md, skills/skill-eval/SKILL.md, skills/skill-eval/skill\_eval/cli.py, skills/skill-eval/skill\_eval/isolation.py, skills/skill-eval/skill\_eval/judge.py, skills/skill-eval/skill\_eval/probe.py, skills/skill-eval/skill\_eval/runner.py, skills/skill-eval/skill\_eval/trajectory.py 외 3개 / +3 | \#\# Summary | 기존 호출 경로에서 예상 동작을 확인할 검사가 있나요? |
| #3 docs: Phase 1–3 검증 보고서 · 슬라이드 · 루트 README | closed | 🟠 44 | README.md, docs/reports/README.md, docs/reports/verification-deck.html | \#\# 무엇 | 기존 호출 경로에서 예상 동작을 확인할 검사가 있나요? |
| #6 search: break final ties by content keys, not physical ids | closed | 🟠 44 | skills/codebase-brain/src/pg/contract.mjs, skills/codebase-brain/src/read.mjs, skills/codebase-brain/src/store/common.mjs, skills/codebase-brain/src/store/pg.mjs, skills/codebase-brain/src/store/sqlite.mjs, skills/codebase-brain/test/pg/rowid-order.test.mjs, skills/codebase-brain/test/pg/store.test.mjs, skills/codebase-brain/test/pg/ties.mjs | \#\# 문제 | 기존 호출 경로에서 예상 동작을 확인할 검사가 있나요? |
| #9 docs: remove docs/reports | closed | 🟠 44 | README.md, docs/reports/README.md, docs/reports/verification-deck.html, prompts/README.md | \`docs/reports\` 폴더(검증 보고서 \`README.md\`와 슬라이드 \`verification-deck.html\`)를 공개 repo에서 뺍니다. | 기존 호출 경로에서 예상 동작을 확인할 검사가 있나요? |
| #4 docs: prompts used to design and build Phase 1–3 | closed | 🟢 20 | README.md, prompts/README.md | \#\# Summary | 변경된 화면이나 문서의 예시를 확인했나요? |
| #2 codebase-brain: 공유 코드를 바꾸기 전에 brain을 보게 (routing) | closed | 🟢 8 | skills/codebase-brain/README.md, skills/codebase-brain/SKILL.md | \#\# 왜 | 변경된 화면이나 문서의 예시를 확인했나요? |
| #5 codebase-brain: docs for refresh access, dontAsk rules and missed schedules | closed | 🟢 8 | skills/codebase-brain/README.md, skills/codebase-brain/SKILL.md, skills/codebase-brain/test/phase3/status.test.mjs, skills/codebase-brain/test/run.mjs | \#\# Summary | 변경된 화면이나 문서의 예시를 확인했나요? |
| #8 README: probe passes when every item passes | closed | 🟢 8 | README.md | 루트 README의 probe 안내에 항목 수가 예전 값(21개)으로 남아 있었습니다. PR \#7에서 항목 수가 늘었고, \`SKILL\_EVAL\_DENY\_EXTRA\`를 쓰면 항목이 하나 더 생겨서 고정된 숫자가 맞지 않습니다. 그래서 숫자를 빼고, probe가 마지막에 출력하는 \`ISOLATION OK\`를 확인하라고 고쳤습니다. 문서 한 줄만 바뀌었습니다. | 변경된 화면이나 문서의 예시를 확인했나요? |
| #10 codebase-brain: run each brain call as a command of its own | closed | 🟢 8 | skills/codebase-brain/README.md, skills/codebase-brain/SKILL.md, skills/codebase-brain/test/run.mjs | \#\# 왜 | 변경된 화면이나 문서의 예시를 확인했나요? |
| #12 docs: where to put the routing line, and what W6 measured | closed | 🟢 8 | README.md, skills/codebase-brain/README.md | \#\# What changes | 변경된 화면이나 문서의 예시를 확인했나요? |

## 근거 / Source

PR 12건 / 12 PRs · `jha0313/second-brain-eval-kit` 열린 PR 전체와 최근 30일 안에 업데이트된 닫힌 PR / all open PRs and closed PRs updated in the last 30 days
