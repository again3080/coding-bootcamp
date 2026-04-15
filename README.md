# Coding Bootcamp

코딩 교육의 커리큘럼 설계→실습과제→코드리뷰→프로젝트→포트폴리오를 AI 에이전트 팀이 협업하여 수행하는 하네스입니다.

## 현재 학습 과정

### Git 팀 협업 (4주 과정)

> **대상**: Git 기초(clone, add, commit, 브랜치, 머지)를 아는 중급자  
> **목표**: 실무 팀 프로젝트에서 Git을 능숙하게 사용하기  
> **분량**: 하루 1시간 × 4주 (28일)

| 주차 | 테마 | 핵심 내용 |
|------|------|---------|
| Week 1 | 브랜치 전략 & 협업 워크플로우 | Git Flow / GitHub Flow / Trunk-based, PR 워크플로우, Conventional Commits, Git hooks |
| Week 2 | 충돌 해결 & rebase | merge vs rebase 차이, `rebase -i` 히스토리 정리, 실수 복구 |
| Week 3 | 고급 명령어 & 복구 | stash, cherry-pick, reset 3가지 모드, reflog |
| Week 4 | 실전 종합 | fork 기여 흐름, 브랜치 보호 정책, 복합 시나리오, 온보딩 가이드 작성 |

## 파일 구조

```
_workspace/
├── 00_input.md              # 학습자 프로필 및 목표
├── 01_curriculum.md         # 4주 커리큘럼 (로드맵, 일정, 리소스)
└── 02_exercises/
    ├── week01.md            # 브랜치 전략 · PR 워크플로우 실습
    ├── week02.md            # 충돌 해결 · rebase 실습
    ├── week03.md            # stash · cherry-pick · reset · revert 실습
    └── week04.md            # fork 워크플로우 · 팀 협업 종합 실습

.claude/
├── agents/                  # AI 에이전트 정의
│   ├── curriculum-designer.md
│   ├── exercise-creator.md
│   ├── code-reviewer.md
│   └── mentor.md
└── skills/                  # 스킬 정의
    ├── coding-bootcamp/
    ├── code-kata-generator/
    └── tech-interview-prep/
```

## 실습 과제 특징

- **시나리오 기반**: "팀원이 main을 업데이트했다", "긴급 핫픽스 요청이 들어왔다" 등 실무 맥락으로 구성
- **사전 환경 세팅 스크립트**: 각 과제마다 bash 스크립트 제공 — 바로 터미널에서 실행 가능
- **3단계 난이도**: ★ 기본 / ★★ 중급 / ★★★ 고급
- **힌트 시스템**: `<details>` 태그로 접근법 → 핵심 로직 → 모범 답안 단계적 제공

## 추천 학습 리소스

| 리소스 | 용도 |
|--------|------|
| [Pro Git Book (한국어)](https://git-scm.com/book/ko/v2) | 전체 참고서 — Chapter 3, 7 중심 |
| [Learn Git Branching](https://learngitbranching.js.org/?locale=ko) | 브랜치·rebase 인터랙티브 시각화 |
| [Oh Shit, Git!?](https://ohshitgit.com/ko) | 실수 상황별 복구 명령어 모음 |
| [Conventional Commits](https://www.conventionalcommits.org/ko/v1.0.0/) | 커밋 메시지 컨벤션 스펙 |

## Claude Code에서 사용하기

이 저장소는 Claude Code의 `/coding-bootcamp` 스킬로 생성됩니다.

```
# 새 학습 주제 시작
/coding-bootcamp

# 코딩 과제만 생성
/code-kata-generator

# 기술 면접 준비
/tech-interview-prep
```
