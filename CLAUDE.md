# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## 프로젝트 개요

코딩 교육 종합 파이프라인. **커리큘럼 설계 → 실습과제 → 코드리뷰 → 프로젝트 → 포트폴리오**를 에이전트 팀이 협업하여 수행하는 하네스.

## 스킬 실행

```bash
# 코딩 교육 전 과정 시작
/coding-bootcamp

# 코딩 과제만 생성
/code-kata-generator

# 기술 면접 준비
/tech-interview-prep
```

자연어로도 트리거 가능: "코딩 배우고 싶어", "부트캠프 시작해줘", "이 코드 리뷰해줘", "면접 준비 도와줘"

## 에이전트 구성

| 에이전트 | 파일 | 역할 |
|---------|------|------|
| curriculum-designer | `.claude/agents/curriculum-designer.md` | 커리큘럼 설계, 기술 스택 선정, 주간 일정 |
| exercise-creator | `.claude/agents/exercise-creator.md` | 실습과제 출제, 테스트케이스, 모범 답안 |
| code-reviewer | `.claude/agents/code-reviewer.md` | 코드 품질·패턴·보안 리뷰, 학습 피드백 |
| mentor | `.claude/agents/mentor.md` | 프로젝트 설계, 포트폴리오, 커리어 가이드 |

## 워크플로우

풀 파이프라인 실행 순서:
1. `curriculum-designer` → `_workspace/01_curriculum.md`
2. `exercise-creator` (커리큘럼 의존) → `_workspace/02_exercises/`
3. `code-reviewer` + `mentor` **병렬** → `03_code_review.md`, `04_project_spec.md`
4. `mentor` (3a·3b 완료 후) → `_workspace/05_portfolio_guide.md`

## 산출물 위치

모든 산출물은 `_workspace/` 디렉토리에 저장된다:

| 파일 | 생성 에이전트 |
|------|-------------|
| `00_input.md` | 오케스트레이터 |
| `01_curriculum.md` | curriculum-designer |
| `02_exercises/` | exercise-creator |
| `03_code_review.md` | code-reviewer |
| `04_project_spec.md` | mentor |
| `05_portfolio_guide.md` | mentor |

## 작업 규모별 모드

| 요청 패턴 | 투입 에이전트 |
|----------|-------------|
| "코딩 처음부터 배우고 싶어" | 4명 전원 |
| "커리큘럼만 만들어줘" | curriculum-designer 단독 |
| "이 코드 리뷰해줘" | code-reviewer 단독 |
| "프로젝트 기획해줘", "포트폴리오" | mentor 단독 |
| "이 주제 과제 만들어줘" | exercise-creator 단독 |
