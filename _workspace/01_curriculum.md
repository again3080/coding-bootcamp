# Git 팀 협업 커리큘럼

## 학습자 프로필

- **현재 수준**: 중급 — `clone`, `add`, `commit`, 브랜치 생성/전환, 기본 머지 경험 보유. rebase, cherry-pick, stash, 충돌 해결은 미숙하거나 경험 없음
- **목적**: 팀 협업 / 회사 실무 적응
- **학습 가능 시간**: 하루 1시간, 주 5~7시간
- **총 기간**: 4주 (28일)
- **설계 방향**: 기초 반복 최소화, 실무 팀 시나리오 중심 학습

---

## 단계별 로드맵

### Week 1: 브랜치 전략과 협업 워크플로우 이해

**목표**: 팀에서 사용하는 브랜치 전략(Git Flow / GitHub Flow / Trunk-based)을 구분하고, 자신의 팀 상황에 맞는 전략을 선택·설명할 수 있다. PR 기반 협업 워크플로우를 처음부터 끝까지 혼자 수행할 수 있다.

| 일차 | 주제 | 학습 목표 | 실습 내용 |
|------|------|-----------|-----------|
| Day 1 | Git Flow 브랜치 전략 | `main`, `develop`, `feature`, `release`, `hotfix` 브랜치 역할을 설명할 수 있다 | 로컬 저장소에 Git Flow 구조 직접 세팅. feature 브랜치 생성 → develop 머지 시뮬레이션 |
| Day 2 | GitHub Flow / Trunk-based | 세 전략의 차이와 각 전략이 적합한 팀 규모·배포 주기를 비교할 수 있다 | GitHub Flow 기준으로 feature 브랜치 → main PR 흐름 실습. Trunk-based 시나리오 메모 작성 |
| Day 3 | Pull Request 워크플로우 | PR 생성부터 머지까지 전체 절차를 수행할 수 있다. PR 설명 템플릿을 작성할 수 있다 | GitHub에서 실제 저장소 생성 → feature 브랜치 → PR 오픈 → 셀프 리뷰 → Squash Merge |
| Day 4 | 커밋 메시지 컨벤션 | Conventional Commits 규칙을 적용해 커밋 메시지를 작성할 수 있다 | 기존 커밋 10개 분석 → `feat:`, `fix:`, `chore:`, `docs:` 유형 분류 → 직접 작성 연습 |
| Day 5 | Git hooks 입문 | `commit-msg` hook으로 커밋 메시지 형식을 자동 검증하는 스크립트를 작성할 수 있다 | `.git/hooks/commit-msg` 셸 스크립트 작성. Conventional Commits 패턴 위반 시 커밋 차단 동작 확인 |
| Day 6 | husky + commitlint 설정 | Node.js 프로젝트에 husky와 commitlint를 설치하고 팀 공유 가능한 형태로 설정할 수 있다 | 신규 Node 프로젝트에 `husky`, `@commitlint/cli`, `@commitlint/config-conventional` 세팅 |
| Day 7 | 주간 복습 및 시나리오 실전 | Week 1 전체 흐름을 설명할 수 있다 | "신규 기능 추가" 시나리오를 처음부터 끝까지 수행: 브랜치 생성 → 커밋(컨벤션 적용) → PR → 머지 |

---

### Week 2: 충돌 해결과 rebase 실무

**목표**: 머지 충돌을 독립적으로 해결할 수 있다. `merge`와 `rebase`의 히스토리 차이를 이해하고, 팀 정책에 맞게 선택해 사용할 수 있다. `rebase -i`로 커밋 히스토리를 정리할 수 있다.

| 일차 | 주제 | 학습 목표 | 실습 내용 |
|------|------|-----------|-----------|
| Day 8 | 충돌(conflict) 발생 원리 | 충돌이 발생하는 상황(같은 파일 같은 줄 수정)을 의도적으로 만들고 충돌 마커를 읽을 수 있다 | 2개 브랜치에서 동일 파일 동일 줄 수정 후 머지 → 충돌 마커(`<<<<<<<`, `=======`, `>>>>>>>`) 분석 |
| Day 9 | 충돌 해결 실습 | VS Code 또는 CLI로 충돌을 해결하고 머지를 완료할 수 있다 | 실제 충돌 상황 3가지(단순 텍스트, 함수 수정, 파일 삭제 vs 수정) 해결 연습 |
| Day 10 | merge vs rebase 개념 | 두 방식의 히스토리 그래프 차이를 그릴 수 있다. "public 브랜치에는 rebase 금지" 이유를 설명할 수 있다 | 같은 시나리오를 merge와 rebase로 각각 수행 후 `git log --graph --oneline`으로 결과 비교 |
| Day 11 | rebase 실무 사용법 | `git rebase <base-branch>`로 feature 브랜치를 최신 main 기준으로 재배치할 수 있다 | feature 브랜치 작업 중 main이 앞서간 상황 시뮬레이션 → rebase로 따라잡기 → 충돌 발생 시 해결 후 `--continue` |
| Day 12 | interactive rebase | `rebase -i`로 커밋 squash, reword, drop을 수행할 수 있다 | WIP 커밋 5개를 의미 있는 1~2개로 정리. `fixup`, `squash`, `reword` 옵션 직접 사용 |
| Day 13 | rebase 중 발생하는 문제와 복구 | rebase 도중 실수했을 때 `--abort`로 안전하게 취소할 수 있다. `ORIG_HEAD`와 `reflog`로 rebase 전 상태를 복구할 수 있다 | 의도적으로 rebase 실패 상황 만들기 → abort → `git reflog`로 이전 커밋 찾기 → `reset --hard`로 복구 |
| Day 14 | 주간 복습 및 시나리오 실전 | Week 2 내용을 통합 적용할 수 있다 | "팀원 PR과 내 작업이 충돌하는" 시나리오: main 업데이트 → rebase → 충돌 해결 → 깔끔한 히스토리로 PR |

---

### Week 3: 자주 쓰는 고급 명령어와 실수 복구

**목표**: `stash`, `cherry-pick`, `reset`, `revert`를 실무 상황에서 선택해 사용할 수 있다. 커밋 삭제·수정·되돌리기를 안전하게 수행할 수 있다. 협업 중 자주 발생하는 실수를 스스로 복구할 수 있다.

| 일차 | 주제 | 학습 목표 | 실습 내용 |
|------|------|-----------|-----------|
| Day 15 | git stash | 작업 중간에 브랜치를 전환해야 할 때 stash를 사용해 변경사항을 안전하게 보관하고 복원할 수 있다 | stash save → 브랜치 전환 → 긴급 수정 → 원래 브랜치 복귀 → stash pop. `stash list`, `stash apply`, `stash drop` 연습 |
| Day 16 | git cherry-pick | 다른 브랜치의 특정 커밋 하나만 현재 브랜치로 가져올 수 있다 | hotfix 브랜치의 버그 수정 커밋을 develop 브랜치에 cherry-pick. 충돌 발생 시 해결 후 완료 |
| Day 17 | reset의 세 가지 모드 | `--soft`, `--mixed`, `--hard`의 차이를 설명하고, 각 모드를 써야 하는 상황을 판단할 수 있다 | 커밋 3개를 대상으로 각 모드 실습. soft(스테이징 유지), mixed(워킹트리 유지), hard(전부 삭제) 차이 관찰 |
| Day 18 | revert vs reset 선택 기준 | 이미 push한 커밋을 되돌릴 때는 revert를, 로컬 전용 커밋을 되돌릴 때는 reset을 선택하는 이유를 설명할 수 있다 | push된 커밋을 `reset --hard`로 되돌렸을 때 팀 저장소와의 충돌 발생 시뮬레이션 → `revert`로 안전하게 되돌리는 방법 비교 |
| Day 19 | 실수 복구 1: 잘못된 브랜치 커밋 | 엉뚱한 브랜치에 커밋한 상황을 cherry-pick + reset으로 복구할 수 있다 | main에 실수로 커밋 → feature 브랜치 생성 → cherry-pick → main reset. 복구 절차 문서화 |
| Day 20 | 실수 복구 2: git reflog 활용 | `git reflog`로 삭제된 브랜치, 잃어버린 커밋을 복원할 수 있다 | 브랜치 강제 삭제 → reflog로 커밋 해시 찾기 → `git checkout -b <recovered>` 로 복구. reset --hard 실수 복구 연습 |
| Day 21 | 주간 복습 및 시나리오 실전 | Week 3 명령어를 실무 시나리오에서 올바르게 선택할 수 있다 | "긴급 핫픽스 요청이 들어온 상황에서 기존 작업을 보존하며 대응하는" 종합 시나리오 실습 |

---

### Week 4: 팀 협업 실전 종합

**목표**: 실무에서 발생하는 복합 시나리오를 Git 명령어를 조합해 독립적으로 해결할 수 있다. 팀 코드 리뷰 문화와 Git 운영 정책을 직접 설계하거나 기존 정책에 기여할 수 있다.

| 일차 | 주제 | 학습 목표 | 실습 내용 |
|------|------|-----------|-----------|
| Day 22 | remote 저장소 심화 | `fetch` vs `pull` 차이를 설명하고, `upstream` 추가·관리를 할 수 있다. fork 기반 기여 워크플로우를 수행할 수 있다 | GitHub 저장소 fork → upstream 추가 → upstream fetch → rebase → PR 생성 |
| Day 23 | 대규모 팀 PR 리뷰 문화 | PR 리뷰 체크리스트를 작성할 수 있다. 리뷰어/작성자로서 해야 할 것과 하지 말아야 할 것을 나열할 수 있다 | 오픈소스 프로젝트 PR 5개 분석: 좋은 PR 구조 vs 나쁜 PR 구조 비교. 직접 PR 설명 템플릿 작성 |
| Day 24 | Git 운영 정책 설계 | 팀 규모에 맞는 브랜치 전략, 커밋 컨벤션, 보호 규칙(branch protection)을 설계할 수 있다 | 가상 5인 팀 시나리오: 브랜치 전략 선택 → `CONTRIBUTING.md` 초안 작성 → GitHub branch protection rules 설정 |
| Day 25 | 복합 시나리오 1: 동시 작업 충돌 | 두 명이 동시에 같은 파일을 수정하는 상황에서 rebase + 충돌 해결 + 깔끔한 PR을 완성할 수 있다 | 2개 브랜치 동시 진행 시뮬레이션 → 각자 rebase → 충돌 해결 → 최종 PR 머지 |
| Day 26 | 복합 시나리오 2: 핫픽스 + 릴리즈 | hotfix를 main과 develop 양쪽에 반영하는 Git Flow 절차를 완주할 수 있다 | production에서 버그 발견 → hotfix 브랜치 → 수정 → main 머지 + 태그 → develop cherry-pick or merge |
| Day 27 | 복합 시나리오 3: 히스토리 정리 + 코드 리뷰 | 지저분한 WIP 커밋들을 rebase -i로 정리한 뒤 PR을 오픈하고 리뷰 코멘트에 대응할 수 있다 | 10개 WIP 커밋 → rebase -i로 3개로 정리 → PR 오픈 → 리뷰 코멘트 반영 후 force-push → 최종 머지 |
| Day 28 | 총정리 및 자기 점검 | 4주간 배운 모든 내용을 자신의 언어로 설명할 수 있다. 팀 합류 시 온보딩 가이드를 작성할 수 있다 | 개인 Git 치트시트 작성. 1페이지 팀 온보딩 Git 가이드 문서 완성. 4주 회고 작성 |

---

## 주간 학습 템플릿 (하루 1시간 기준)

| 요일 | 시간 | 활동 | 상세 |
|------|------|------|------|
| 월 | 20분 | 개념 학습 | 공식 문서 또는 추천 리소스 읽기 |
| 월 | 40분 | 실습 | 해당 일차 실습 내용 직접 수행 |
| 화 | 20분 | 개념 복습 | 어제 실습에서 막혔던 부분 재확인 |
| 화 | 40분 | 실습 심화 | 명령어 옵션 변형, 예외 케이스 실험 |
| 수 | 60분 | 개념 + 실습 | 새 주제 학습 및 실습 |
| 목 | 60분 | 실무 시나리오 | 현실적인 팀 상황을 가정한 실습 |
| 금 | 30분 | 실습 | 새 주제 실습 |
| 금 | 30분 | 기록 | 오늘 배운 명령어·옵션 개인 노트 정리 |
| 토 | 60분 | 통합 실습 | 주간 내용을 하나의 시나리오로 통합 실습 |
| 일 | 30분 | 주간 회고 | 잘 된 것, 헷갈리는 것, 다음 주 준비 |

> 평일 5일 + 주말 2일 = 주 약 6~7시간. 일정이 빡빡한 날은 토/일 실습을 평일로 당겨도 무방하다.

---

## 메타인지 체크포인트

각 주 마지막 날(Day 7, 14, 21, 28)에 다음 질문으로 자신의 이해도를 점검한다.

**Week 1 체크포인트**
- 팀원에게 "우리 팀은 왜 이 브랜치 전략을 쓰나요?"라는 질문에 답할 수 있는가?
- PR 없이 main에 직접 push하면 안 되는 이유를 설명할 수 있는가?
- 커밋 메시지를 잘못 쓰면 팀에 어떤 문제가 생기는가?

**Week 2 체크포인트**
- rebase를 이미 push된 브랜치에 하면 왜 위험한가?
- 충돌 마커 3개(`<<<<<<<`, `=======`, `>>>>>>>`)가 각각 무엇을 의미하는가?
- interactive rebase를 왜 PR 전에 하는가?

**Week 3 체크포인트**
- stash가 아닌 WIP 커밋을 쓰는 경우와 stash를 써야 하는 경우를 구분할 수 있는가?
- cherry-pick이 필요한 실무 상황의 예시를 3가지 들 수 있는가?
- reset --hard 전에 반드시 해야 할 것은 무엇인가?

**Week 4 체크포인트**
- 신규 팀원에게 우리 팀의 Git 워크플로우를 15분 안에 설명할 수 있는가?
- 지난 4주간 가장 유용했던 명령어 Top 5를 이유와 함께 나열할 수 있는가?

---

## 추천 학습 리소스

| 단계 | 리소스 | 유형 | 비고 |
|------|--------|------|------|
| 전체 | [Pro Git Book (한국어)](https://git-scm.com/book/ko/v2) | 공식 무료 전자책 | Chapter 3(브랜치), 7(고급 명령어) 중심으로 |
| Week 1 | [Conventional Commits 공식 스펙](https://www.conventionalcommits.org/ko/v1.0.0/) | 공식 문서 | 커밋 컨벤션 기준 문서 |
| Week 1 | [GitHub Flow 가이드](https://docs.github.com/en/get-started/using-github/github-flow) | 공식 문서 | GitHub 공식 워크플로우 설명 |
| Week 1 | [husky 공식 문서](https://typicode.github.io/husky/) | 공식 문서 | Git hooks 자동화 |
| Week 2 | [Atlassian: Merging vs Rebasing](https://www.atlassian.com/git/tutorials/merging-vs-rebasing) | 튜토리얼 | 시각화 포함, 이해하기 쉬움 |
| Week 2 | [Oh Shit, Git!?](https://ohshitgit.com/ko) | 실무 가이드 | 실수 상황별 복구 명령어 모음 |
| Week 3 | [git-scm: git stash](https://git-scm.com/docs/git-stash) | 공식 문서 | 옵션 전체 레퍼런스 |
| Week 3 | [Atlassian: git reflog](https://www.atlassian.com/git/tutorials/rewriting-history/git-reflog) | 튜토리얼 | reflog 활용 복구 시나리오 |
| Week 4 | [GitHub: About protected branches](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches) | 공식 문서 | 팀 정책 설계 시 참고 |
| Week 4 | [A successful Git branching model (nvie)](https://nvie.com/posts/a-successful-git-branching-model/) | 블로그 | Git Flow 원저자 글 |
| 보조 | [Learn Git Branching (인터랙티브)](https://learngitbranching.js.org/?locale=ko) | 인터랙티브 시뮬레이터 | 무료. 브랜치·rebase 시각화 연습에 탁월 |
| 보조 | [Visualizing Git](https://git-school.github.io/visualizing-git/) | 인터랙티브 시뮬레이터 | 명령어 입력 시 그래프 실시간 표시 |

---

## exercise-creator 전달 사항

아래 내용을 기반으로 주차별 실습 과제를 출제한다. 각 주차의 핵심 명령어, 학습 맥락, 난이도 기준을 반드시 반영한다.

### 공통 지침

- 모든 과제는 **실무 팀 시나리오** 형태로 출제한다. "다음 명령어를 실행하라"가 아닌 "팀원이 main을 업데이트했다. 당신의 feature 브랜치를 최신 상태로 맞춰라" 형식을 사용한다.
- 과제마다 **사전 상태 세팅 스크립트** (bash 기반)를 제공한다. 학습자가 실습 환경을 직접 구성하는 시간 낭비를 줄인다.
- 정답이 하나가 아닌 과제는 **복수 정답 경로**를 인정하고, 각 경로의 트레이드오프를 설명하도록 유도한다.
- 각 과제 끝에 **"이 과제에서 실수하기 쉬운 것"** 섹션을 포함한다.

---

### Week 1 과제 가이드

**핵심 명령어/개념**: `git branch`, `git switch`, `git merge --squash`, `git log --oneline --graph`, `git push --set-upstream`, PR 생성, Conventional Commits, `.git/hooks/commit-msg`, `husky`, `commitlint`

**과제 구성 제안**:

1. **[기본]** Git Flow 구조 세팅: 빈 저장소에 `main`, `develop`, `feature/login` 브랜치를 만들고 각각 1개 커밋 추가. `git log --graph --oneline --all`로 구조 확인
2. **[기본]** 커밋 메시지 컨벤션 교정: 규칙 위반 커밋 메시지 10개를 Conventional Commits 형식으로 재작성 (예: "login fix" → "fix(auth): 로그인 토큰 만료 처리 누락 수정")
3. **[중급]** PR 워크플로우 완주: GitHub 저장소에 feature 브랜치 push → PR 작성 (제목, 본문 템플릿 포함) → Squash and Merge → 브랜치 삭제까지 전 과정 수행
4. **[중급]** commit-msg hook 작성: `.git/hooks/commit-msg` 스크립트로 `feat:`, `fix:`, `chore:`, `docs:`, `refactor:`, `test:` 접두사 없는 커밋을 차단

**난이도**: 중 (기초 지식 있는 학습자 대상. 명령어 자체는 쉽지만 맥락과 이유를 이해하는 것이 핵심)

---

### Week 2 과제 가이드

**핵심 명령어/개념**: 충돌 마커 해석, `git merge`, `git rebase`, `git rebase -i` (squash, fixup, reword, drop), `git rebase --continue`, `git rebase --abort`, `ORIG_HEAD`, `git reflog`, `git reset --hard ORIG_HEAD`

**과제 구성 제안**:

1. **[기본]** 충돌 유발 및 해결: 사전 세팅된 저장소에서 `feature/a`와 `feature/b`를 main에 순서대로 머지할 때 발생하는 충돌 해결 (텍스트 파일 내용 충돌)
2. **[기본]** merge vs rebase 히스토리 비교: 동일한 시작 상태에서 하나는 merge, 하나는 rebase로 통합 → `git log --graph --oneline`으로 히스토리 차이를 스크린샷으로 기록하고 차이 설명
3. **[중급]** rebase로 main 따라잡기: main에 3개 커밋이 추가된 상황에서 feature 브랜치를 rebase. 충돌 1건 발생하도록 사전 세팅
4. **[고급]** interactive rebase 히스토리 정리: "WIP", "tmp", "asdfasdf" 같은 의미 없는 커밋 7개를 rebase -i로 2개의 의미 있는 커밋으로 정리
5. **[고급]** rebase 실수 복구: rebase 도중 잘못 해결한 충돌 → `--abort`로 취소 → `reflog`로 이전 상태 확인 → `reset --hard`로 복구

**난이도**: 중~고 (rebase는 개념과 실습 간 갭이 크다. 충분한 사전 세팅 스크립트 필수)

---

### Week 3 과제 가이드

**핵심 명령어/개념**: `git stash`, `git stash pop`, `git stash apply`, `git stash drop`, `git stash list`, `git cherry-pick`, `git cherry-pick --abort`, `git reset --soft`, `git reset --mixed`, `git reset --hard`, `git revert`, `git reflog`

**과제 구성 제안**:

1. **[기본]** stash 활용: feature 브랜치 작업 중 긴급 버그 수정 요청 시나리오. stash → main 전환 → hotfix 커밋 → feature 복귀 → stash pop
2. **[기본]** cherry-pick: `release` 브랜치의 버그 수정 커밋 하나를 `develop` 브랜치로 cherry-pick. 커밋 해시를 `git log`에서 직접 찾는 과정 포함
3. **[중급]** reset 3가지 모드 비교: 동일한 커밋 3개 상태에서 soft/mixed/hard 각각 실행 후 `git status`와 작업 디렉토리 상태 비교 관찰
4. **[중급]** revert vs reset 선택: push된 커밋을 잘못 reset --hard로 되돌렸을 때 `git push`가 거부되는 상황 재현 → `git revert`로 올바르게 되돌리기
5. **[고급]** reflog 복구: 브랜치 강제 삭제 시나리오 → reflog에서 해시 찾기 → 브랜치 복구. 이후 실수 방지를 위한 `git branch -d`(소문자)와 `-D`(대문자) 차이 설명 과제 포함

**난이도**: 중 (명령어는 단순하지만 "언제 쓰느냐"가 핵심. 시나리오 맥락 서술에 집중)

---

### Week 4 과제 가이드

**핵심 명령어/개념**: `git remote add upstream`, `git fetch upstream`, `git push --force-with-lease`, `git tag`, branch protection rules, `CONTRIBUTING.md` 작성, PR 리뷰 코멘트 대응, 복합 시나리오 통합

**과제 구성 제안**:

1. **[중급]** fork 기여 워크플로우: 공개 저장소 fork → upstream 동기화 → feature 작업 → PR 생성 (실제 GitHub 사용)
2. **[중급]** PR 리뷰 대응: 리뷰 코멘트가 달린 PR 시나리오 (코드 수정 요구) → 수정 커밋 추가 → `git push` or `--force-with-lease`로 업데이트
3. **[고급]** Git Flow 핫픽스 전체 시나리오: production 버그 → `hotfix/` 브랜치 → 수정 → `main` 머지 + `v1.0.1` 태그 → `develop` cherry-pick → 브랜치 삭제
4. **[고급]** CONTRIBUTING.md 작성: 가상 팀의 브랜치 전략, 커밋 컨벤션, PR 규칙, 리뷰 기준을 담은 1~2페이지 문서 직접 작성
5. **[종합]** 4주 통합 시나리오: feature 개발 → main 업데이트로 rebase 필요 → 충돌 해결 → rebase -i로 히스토리 정리 → PR → 리뷰 코멘트 반영 → 머지. 모든 과정을 단계별로 기록

**난이도**: 고 (개별 명령어 암기보다 상황 판단과 조합 능력 평가. 채점 기준은 결과물보다 과정 기록에 비중)

---

### 난이도 기준표

| 수준 | 기준 | 힌트 제공 수준 |
|------|------|---------------|
| 기본 | 명령어 1~2개, 단순 선형 절차 | 명령어 목록 제공, 순서 안내 |
| 중급 | 명령어 3~5개 조합, 분기 판단 필요 | 첫 단계만 안내, 이후는 스스로 |
| 고급 | 실무 복합 시나리오, 정답 경로 복수 | 목표 상태만 제시, 방법은 자율 |
