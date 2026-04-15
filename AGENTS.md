# AGENTS.md

코딩 부트캠프 하네스의 에이전트 운용 지침. AI 에이전트가 이 저장소에서 작업할 때 따르는 규칙이다.

## 에이전트 팀

| 에이전트 | 정의 파일 | 주요 산출물 |
|---------|----------|-----------|
| curriculum-designer | `.claude/agents/curriculum-designer.md` | `_workspace/01_curriculum.md` |
| exercise-creator | `.claude/agents/exercise-creator.md` | `_workspace/02_exercises/` |
| code-reviewer | `.claude/agents/code-reviewer.md` | `_workspace/03_code_review.md` |
| mentor | `.claude/agents/mentor.md` | `_workspace/04_project_spec.md`, `_workspace/05_portfolio_guide.md` |

## 병렬 실행 규칙

- `exercise-creator`는 반드시 `curriculum-designer` 완료 후 실행한다 (`01_curriculum.md` 의존)
- `code-reviewer`와 `mentor`의 프로젝트 설계 작업은 **병렬**로 실행한다
- `mentor`의 포트폴리오 가이드는 `code-reviewer` 완료 후 실행한다

## 파일 네이밍 컨벤션

산출물: `{순번}_{설명}.{확장자}` (예: `01_curriculum.md`, `02_exercises/week01.md`)

## 에이전트 간 통신

에이전트는 `_workspace/` 파일을 통해 데이터를 공유한다:

- `curriculum-designer` 완료 시: `01_curriculum.md`의 주차별 학습 목표를 이후 에이전트에 전달
- `exercise-creator` 완료 시: 모범 답안을 `code-reviewer`에게 검증 요청
- `code-reviewer` 완료 시: 학습자 코딩 패턴·강점/약점을 `mentor`에게 전달

## 스킬 확장

| 에이전트 | 확장 스킬 | 위치 |
|---------|----------|------|
| exercise-creator | code-kata-generator | `.claude/skills/code-kata-generator/skill.md` |
| mentor | tech-interview-prep | `.claude/skills/tech-interview-prep/skill.md` |

## 에러 처리

| 상황 | 대응 |
|------|------|
| 학습자 수준 불명확 | 간단한 진단 문제(FizzBuzz 수준)로 수준 파악 후 진행 |
| 목표 미정 | 범용 풀스택 커리큘럼(HTML→JS→React→Node) 기본 제공 |
| 에이전트 실패 | 1회 재시도 → 실패 시 해당 산출물 없이 진행 |
| 기존 코드 존재 | `code-reviewer` 먼저 실행하여 현재 수준 파악 후 커리큘럼 반영 |
