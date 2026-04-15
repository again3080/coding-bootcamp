# Week 4 — 팀 협업 실전 종합

> 학습 목표: 실무 복합 시나리오를 Git 명령어를 조합해 독립적으로 해결하고, 팀 코드 리뷰 문화와 Git 운영 정책을 직접 설계할 수 있다.

---

## 과제 1: fork 기여 워크플로우 ★★

- **학습 목표**: 공개 저장소를 fork하고 upstream을 동기화해 PR을 생성하는 오픈소스 기여 워크플로우를 수행한다
- **핵심 명령어**: `git remote add upstream`, `git fetch upstream`, `git rebase upstream/main`, `git push -u origin`
- **예상 소요**: 40분

### 시나리오

팀의 공용 문서 저장소(`upstream`)에 기여하고 싶습니다. 저장소를 fork해 개인 원격 저장소(`origin`)로 가져온 뒤, 기능을 추가하고 PR을 생성합니다. 그 사이 upstream에 새 커밋이 추가됐으므로 rebase로 동기화한 뒤 push합니다.

### 사전 환경 세팅

```bash
# upstream 역할을 할 bare 저장소 (팀 공용)
mkdir ~/git-upstream-bare && cd ~/git-upstream-bare
git init --bare

# upstream의 초기 상태 세팅
mkdir ~/git-upstream-init && cd ~/git-upstream-init
git init && git config user.email "maintainer@example.com" && git config user.name "Maintainer"
git remote add origin ~/git-upstream-bare
echo "# Team Docs" > README.md
echo "## Contributing" >> README.md
git add . && git commit -m "chore: 문서 저장소 초기화"
git push -u origin main

# "fork"한 내 저장소 (로컬에서는 별도 디렉토리로 시뮬레이션)
mkdir ~/git-fork-mine && cd ~/git-fork-mine
git clone ~/git-upstream-bare .
git config user.email "learner@example.com" && git config user.name "Learner"
git remote add upstream ~/git-upstream-bare
# origin = 내 fork, upstream = 팀 공용 저장소
```

### 과제

1. `git remote -v`로 `origin`(내 fork)과 `upstream`(팀 저장소)이 모두 등록됐는지 확인한다
2. `feature/add-git-guide` 브랜치를 만들고 `git-guide.md` 파일을 추가한다 (내용 자유)
3. 커밋 2개 이상을 만든다
4. upstream에 새 커밋이 추가됐다고 가정하고 직접 추가한다 (다른 터미널 또는 `~/git-upstream-init`에서):
   ```bash
   cd ~/git-upstream-init
   echo "## Code of Conduct" >> README.md
   git add . && git commit -m "docs: 행동 강령 섹션 추가"
   git push
   ```
5. `git fetch upstream`으로 upstream의 최신 내용을 가져온다
6. `git rebase upstream/main`으로 feature 브랜치를 upstream 최신 기준으로 재배치한다
7. `git push -u origin feature/add-git-guide`로 push한다
8. `git log --oneline --graph`로 최종 히스토리를 확인한다

### 예상 결과

```bash
# git remote -v
origin    ~/git-upstream-bare (fetch)
origin    ~/git-upstream-bare (push)
upstream  ~/git-upstream-bare (fetch)
upstream  ~/git-upstream-bare (push)

# rebase 후 git log --oneline
* a1b2c3d (HEAD -> feature/add-git-guide) docs(git-guide): Git 워크플로우 가이드 추가
* e4f5g6h docs(git-guide): Git 기본 명령어 섹션 추가
* k1l2m3n (upstream/main, origin/main) docs: 행동 강령 섹션 추가
* p1q2r3s chore: 문서 저장소 초기화
```

### 힌트

<details>
<summary>힌트 1: fetch vs pull 차이</summary>

`git fetch upstream`: upstream의 변경사항을 로컬에 다운로드만 하고 현재 브랜치에 병합하지 않는다. 안전하게 내용을 먼저 확인할 수 있다.
`git pull upstream main`: fetch + merge를 한 번에 실행한다. 직접 브랜치에 반영된다.
일반적으로 `fetch` 후 상태를 확인하고 `rebase` 또는 `merge`를 선택하는 것이 더 안전하다.
</details>

<details>
<summary>힌트 2: upstream 동기화 후 push 거부</summary>

rebase로 커밋 해시가 바뀌었으므로 이미 push된 브랜치라면 `git push --force-with-lease`가 필요하다. 처음 push라면 `git push -u origin 브랜치명`으로 충분하다.
</details>

### 모범 답안

<details>
<summary>풀이 보기</summary>

```bash
cd ~/git-fork-mine

# remote 확인
git remote -v

# feature 브랜치 생성 및 작업
git switch -c feature/add-git-guide
cat > git-guide.md << 'EOF'
# Git 기본 명령어
- git clone: 저장소 복제
- git commit: 변경사항 저장
EOF
git add . && git commit -m "docs(git-guide): Git 기본 명령어 섹션 추가"

echo "## 브랜치 전략" >> git-guide.md
git add . && git commit -m "docs(git-guide): Git 워크플로우 가이드 추가"

# upstream에 새 커밋이 추가됐다고 가정하고 fetch
git fetch upstream

# rebase로 upstream/main 위에 재배치
git rebase upstream/main

# push (처음이라면 -u, 이미 push된 브랜치라면 --force-with-lease)
git push -u origin feature/add-git-guide

# 히스토리 확인
git log --oneline --graph
```

**풀이 해설**: fork 기반 워크플로우에서 `origin`은 내 소유의 원격 저장소, `upstream`은 원본 팀 저장소다. 항상 `upstream`에서 fetch하고 내 브랜치를 재배치한 뒤 `origin`에 push한다. PR은 `origin의 feature 브랜치` → `upstream의 main 브랜치`로 생성한다.
</details>

### 이 과제에서 실수하기 쉬운 것

- `git pull origin main` 대신 `git fetch upstream` 후 `rebase`를 해야 한다는 사실을 혼동하는 경우
- `upstream`을 등록하지 않고 `origin`만으로 작업하려는 경우 — fork 저장소는 upstream 동기화를 별도로 설정해야 한다
- rebase 후 `git push` 거부를 보고 `--force`를 무분별하게 사용하는 경우 — `--force-with-lease`를 쓴다

---

## 과제 2: PR 리뷰 대응 — 코멘트 반영 후 force push ★★

- **학습 목표**: PR 리뷰 코멘트에 대응해 커밋을 추가하거나 수정하고, `--force-with-lease`로 안전하게 브랜치를 업데이트한다
- **핵심 명령어**: `git commit --amend`, `git push --force-with-lease`, `git rebase -i`
- **예상 소요**: 35분

### 시나리오

`feature/search` 브랜치의 PR에 리뷰어가 두 가지 코멘트를 달았습니다:
1. "함수명이 `search_user`인데 팀 컨벤션은 카멜케이스입니다. `searchUser`로 변경해 주세요."
2. "테스트 파일이 없습니다. 간단한 테스트 파일을 추가해 주세요."

코멘트를 반영해 브랜치를 업데이트합니다. 팀 정책에 따라 두 가지 방법 중 하나를 선택합니다.

### 사전 환경 세팅

```bash
# 원격 저장소 시뮬레이션
mkdir ~/git-remote-pr && git init --bare ~/git-remote-pr

mkdir ~/git-week04-ex2 && cd ~/git-week04-ex2
git init && git config user.email "learner@example.com" && git config user.name "Learner"
git remote add origin ~/git-remote-pr

echo "# Search App" > README.md
git add . && git commit -m "chore: 초기화"
git push -u origin main

git switch -c feature/search
cat > search.py << 'EOF'
def search_user(query):
    return f"searching: {query}"
EOF
git add . && git commit -m "feat(search): 사용자 검색 함수 추가"
git push -u origin feature/search
```

### 과제

**방법 A: 추가 커밋으로 반영** (히스토리 보존)
1. `search.py`에서 `search_user` → `searchUser`로 수정하고 커밋한다
2. `search_test.py` 파일을 만들고 커밋한다
3. `git push` (force 없이 가능)
4. `git log --oneline`으로 커밋 2개가 추가됐음을 확인한다

**방법 B: rebase -i + force-with-lease** (히스토리 정리 후 push)
1. 방법 A의 변경사항을 모두 만든 뒤
2. `git rebase -i HEAD~3`으로 3개 커밋을 1개로 정리한다
3. `git push --force-with-lease`로 업데이트한다
4. `git log --oneline`으로 커밋이 1개로 정리됐음을 확인한다

두 방법의 결과를 비교하고 각 방법이 적합한 상황을 설명하세요.

### 예상 결과

```bash
# 방법 A: git log --oneline
c1d2e3f (HEAD -> feature/search) test(search): 검색 함수 단위 테스트 추가
b1c2d3e refactor(search): 함수명 카멜케이스 컨벤션 적용
a1b2c3d feat(search): 사용자 검색 함수 추가

# 방법 B: git log --oneline
e4f5g6h (HEAD -> feature/search) feat(search): 사용자 검색 기능 구현 및 테스트
a1b2c3d 이전 히스토리...
```

### 힌트

<details>
<summary>힌트 1: --force-with-lease vs --force</summary>

`--force`: 원격 브랜치를 무조건 덮어쓴다. 다른 사람이 그 사이 push했어도 덮어쓰므로 위험하다.
`--force-with-lease`: 원격 브랜치의 최신 상태를 확인하고, 내가 마지막으로 fetch한 이후 다른 사람이 push했다면 거부한다. 더 안전한 force push.
</details>

<details>
<summary>힌트 2: 어떤 방법을 선택할까</summary>

팀 PR 정책에 따라 다르다:
- "리뷰 코멘트를 커밋으로 추적하고 싶다" → 방법 A (추가 커밋)
- "머지 전 깔끔한 히스토리를 원한다" → 방법 B (rebase + force push)
일반적으로 PR이 오픈 중인 브랜치에 force push할 때는 팀원에게 미리 알리는 것이 좋다.
</details>

### 모범 답안

<details>
<summary>풀이 보기</summary>

```bash
# 방법 A: 추가 커밋
# search.py 수정
sed -i 's/search_user/searchUser/' search.py
git add search.py
git commit -m "refactor(search): 함수명 카멜케이스 컨벤션 적용"

# 테스트 파일 추가
cat > search_test.py << 'EOF'
def test_search_user():
    result = searchUser("alice")
    assert "alice" in result
EOF
git add search_test.py
git commit -m "test(search): 검색 함수 단위 테스트 추가"

git push
git log --oneline

# 방법 B: rebase -i + force-with-lease
git rebase -i HEAD~3
# 에디터에서:
# reword 첫 번째 커밋 (메시지 변경)
# fixup  두 번째 커밋
# fixup  세 번째 커밋

git push --force-with-lease
git log --oneline
```

**풀이 해설**: 방법 A는 리뷰 대응 히스토리가 투명하게 남아 "무엇을 수정했는지" 추적이 쉽다. 방법 B는 최종 커밋이 깔끔하게 정리되어 코드베이스 히스토리가 단순해진다. 팀 문화와 PR 도구(GitHub의 "squash on merge" 옵션 등)에 따라 적합한 방법이 다르다.
</details>

### 이 과제에서 실수하기 쉬운 것

- rebase -i 후 `git push` 거부를 보고 `--force-with-lease` 대신 `--force`를 쓰는 경우
- force push 후 리뷰어가 이전 커밋을 기반으로 남긴 코멘트가 GitHub에서 "outdated"로 표시되어 혼란이 오는 경우 — force push 전 팀원에게 알리는 것이 에티켓
- `--amend`를 push된 커밋에 사용하는 경우 — amend도 해시가 바뀌므로 force push가 필요하다

---

## 과제 3: Git Flow 핫픽스 전체 시나리오 ★★★

- **학습 목표**: production 버그 발견부터 hotfix 브랜치 생성, main 머지, 태그, develop cherry-pick, 브랜치 삭제까지 Git Flow 핫픽스 절차를 완주한다
- **핵심 명령어**: `git tag`, `git tag -a`, `git push --tags`, `git cherry-pick`, `git branch -d`
- **예상 소요**: 45분

### 시나리오

`v1.0.0` 태그가 붙은 production 코드에서 결제 금액 계산 버그가 발견됐습니다. Git Flow 절차에 따라 핫픽스를 진행합니다:
1. `main`에서 `hotfix/incorrect-price` 브랜치 생성
2. 버그 수정 커밋
3. `main`에 머지 + `v1.0.1` 태그
4. `develop`에도 동일 수정 반영 (cherry-pick)
5. hotfix 브랜치 삭제

### 사전 환경 세팅

```bash
mkdir ~/git-week04-ex3 && cd ~/git-week04-ex3
git init && git config user.email "learner@example.com" && git config user.name "Learner"

# v1.0.0 기반
cat > price.py << 'EOF'
def calculate_price(amount, discount):
    return amount - discount * 2  # 버그: 할인 2배 적용
EOF
git add . && git commit -m "chore: 가격 계산 모듈 초기화"
git tag v1.0.0

# develop 브랜치 — 새 기능 개발 중
git switch -c develop
echo "# new feature v2" > feature_v2.txt
git add . && git commit -m "feat: v2 기능 개발 시작"
echo "# v2 progress" >> feature_v2.txt
git add . && git commit -m "feat: v2 기능 50% 완료"
```

### 과제

1. `main` 브랜치에서 현재 태그를 확인한다: `git tag`
2. `main`에서 `hotfix/incorrect-price` 브랜치를 생성한다
3. `price.py`의 버그를 수정한다 (`discount * 2` → `discount`)
4. 수정사항을 커밋한다: `fix(price): 할인 중복 적용 버그 수정`
5. `main`으로 전환해 hotfix를 머지한다
6. `v1.0.1` 어노테이티드 태그를 생성한다: `git tag -a v1.0.1 -m "hotfix: 할인 중복 적용 버그 수정"`
7. `develop` 브랜치로 전환하고, hotfix 커밋을 cherry-pick한다
8. hotfix 브랜치를 삭제한다 (로컬)
9. `git log --graph --oneline --all`과 `git tag`로 최종 상태를 확인한다

### 예상 결과

```bash
# git tag 출력
v1.0.0
v1.0.1

# git log --graph --oneline --all
* a1b2c3d (develop) fix(price): 할인 중복 적용 버그 수정  ← cherry-pick
* e4f5g6h feat: v2 기능 50% 완료
* 7h8i9j0 feat: v2 기능 개발 시작
| * k1l2m3n (HEAD -> main, tag: v1.0.1) fix(price): 할인 중복 적용 버그 수정
|/
* p1q2r3s (tag: v1.0.0) chore: 가격 계산 모듈 초기화
```

### 힌트

<details>
<summary>힌트 1: 어노테이티드 태그 vs 경량 태그</summary>

경량 태그: `git tag v1.0.1` — 단순히 커밋 해시를 가리키는 포인터
어노테이티드 태그: `git tag -a v1.0.1 -m "메시지"` — 태거, 날짜, 메시지를 포함한 완전한 Git 오브젝트
릴리즈 버전에는 어노테이티드 태그를 사용하는 것이 권장된다.
</details>

<details>
<summary>힌트 2: 태그 push</summary>

`git push`는 태그를 자동으로 push하지 않는다.
`git push origin v1.0.1` — 특정 태그 push
`git push origin --tags` — 모든 태그 push
</details>

### 모범 답안

<details>
<summary>풀이 보기</summary>

```bash
# 현재 태그 확인
git tag
# v1.0.0

# main에서 hotfix 브랜치 생성
git switch main
git switch -c hotfix/incorrect-price

# 버그 수정
cat > price.py << 'EOF'
def calculate_price(amount, discount):
    return amount - discount  # fix: 할인 정상 적용
EOF
git add price.py
git commit -m "fix(price): 할인 중복 적용 버그 수정"

# main에 머지
git switch main
git merge hotfix/incorrect-price

# v1.0.1 태그 생성
git tag -a v1.0.1 -m "hotfix: 할인 중복 적용 버그 수정"

# develop에 cherry-pick
git switch develop
git cherry-pick main  # 또는 특정 커밋 해시

# hotfix 브랜치 삭제
git switch main
git branch -d hotfix/incorrect-price

# 최종 확인
git log --graph --oneline --all
git tag
```

**풀이 해설**: Git Flow 핫픽스의 핵심은 hotfix가 `main`과 `develop` 양쪽에 반영되어야 한다는 점이다. `develop`에 merge를 사용하면 `main`에 아직 없는 `develop`의 신기능까지 `main`으로 역유입될 위험이 있으므로 cherry-pick이 더 안전하다. 단, 팀에 따라 merge를 선호하는 경우도 있다.
</details>

### 이 과제에서 실수하기 쉬운 것

- `hotfix` 브랜치를 `develop`이 아닌 `main`에서 생성하지 않는 경우 — hotfix는 반드시 production 기준(`main`)에서 분기한다
- 태그를 push하지 않아 원격에 릴리즈 태그가 없는 경우 — `git push --tags`를 별도로 실행해야 한다
- cherry-pick 대신 merge를 사용해 develop의 미완성 기능이 main에 섞이는 경우

---

## 과제 4: CONTRIBUTING.md 작성 ★★★

- **학습 목표**: 팀의 브랜치 전략, 커밋 컨벤션, PR 규칙, 리뷰 기준을 담은 `CONTRIBUTING.md` 문서를 직접 작성한다
- **예상 소요**: 45분

### 시나리오

5인 스타트업 팀의 기술 리드가 됐습니다. 팀원 중 Git을 처음 쓰는 사람도 있습니다. 신규 팀원이 합류했을 때 15분 안에 팀의 Git 워크플로우를 파악할 수 있도록 `CONTRIBUTING.md`를 작성합니다.

### 사전 환경 세팅

```bash
mkdir ~/git-week04-ex4 && cd ~/git-week04-ex4
git init && git config user.email "learner@example.com" && git config user.name "Learner"
echo "# My Team Project" > README.md
git add . && git commit -m "chore: 초기화"
```

### 과제

`CONTRIBUTING.md` 파일을 만들고 아래 섹션을 모두 작성한다:

```markdown
# Contributing Guide

## 브랜치 전략
[선택한 전략 (Git Flow / GitHub Flow / Trunk-based)과 이유]
[브랜치 네이밍 규칙]
[각 브랜치의 역할]

## 커밋 메시지 컨벤션
[사용하는 규칙 (Conventional Commits 권장)]
[허용 type 목록과 예시]
[좋은 커밋 메시지 / 나쁜 커밋 메시지 예시]

## Pull Request 규칙
[PR 작성 시 포함해야 할 항목]
[PR 크기 권고 (파일 수, 줄 수)]
[셀프 리뷰 체크리스트]

## 코드 리뷰 기준
[리뷰어로서 확인할 항목]
[리뷰 코멘트 작성 에티켓]
[머지 승인 기준]

## 로컬 환경 세팅
[저장소 클론부터 첫 커밋까지 단계별 안내]
```

### 체크리스트 (완성도 기준)

- [ ] 5인 팀 규모에 적합한 브랜치 전략을 선택하고 이유를 설명했는가
- [ ] 커밋 컨벤션 예시가 5개 이상 포함됐는가
- [ ] PR 체크리스트가 5개 이상 항목으로 구성됐는가
- [ ] 리뷰어 에티켓이 구체적으로 서술됐는가 (예: "코드가 틀렸다" → "이 방식보다 X를 사용하면 더 명확할 것 같습니다")
- [ ] 신규 팀원이 이 문서만 보고 첫 PR을 올릴 수 있는가

### 힌트

<details>
<summary>힌트 1: 5인 팀에 맞는 브랜치 전략</summary>

팀 규모와 배포 주기에 따라 다르다:
- 5인 이하, 잦은 배포: GitHub Flow (main + feature 브랜치만 사용, 단순함)
- 5~15인, 주기적 릴리즈: Git Flow (main, develop, feature, release, hotfix)
- CI/CD가 갖춰진 팀: Trunk-based (main 하나, feature flag 활용)
</details>

<details>
<summary>힌트 2: 리뷰 코멘트 에티켓</summary>

좋은 리뷰 코멘트는 "무엇이 문제"인지가 아니라 "왜 다르게 하면 좋은지"를 설명한다.
- 나쁜: "이 변수명 이해 안 됨"
- 좋은: "변수명 `x`가 맥락 없이 이해하기 어렵습니다. `userClickCount` 처럼 의도를 드러내는 이름을 사용하면 어떨까요?"
</details>

### 모범 답안 (예시)

<details>
<summary>풀이 보기</summary>

아래는 모범 답안 예시입니다. 정답이 하나가 아니므로 팀 상황에 맞게 자유롭게 작성하세요.

```markdown
# Contributing Guide

신규 팀원 여러분 환영합니다. 이 문서는 우리 팀의 Git 워크플로우를 설명합니다.

## 브랜치 전략 — GitHub Flow

5인 팀, 주 2~3회 배포 주기에 맞게 GitHub Flow를 채택합니다.

**브랜치 구조**:
- `main`: 항상 배포 가능한 상태. 직접 push 금지.
- `feature/<기능명>`: 모든 작업은 feature 브랜치에서 진행.
- `hotfix/<이슈>`: 긴급 수정. main에서 분기, main에 머지 후 삭제.

**브랜치 네이밍**:
- feature/user-login
- feature/payment-integration
- hotfix/login-session-expired

## 커밋 메시지 컨벤션 — Conventional Commits

형식: `<type>(<scope>): <설명>`

| type | 사용 시점 |
|------|---------|
| feat | 새 기능 추가 |
| fix | 버그 수정 |
| docs | 문서 변경 |
| refactor | 리팩터링 |
| test | 테스트 추가/수정 |
| chore | 빌드, 패키지 관리 |
| ci | CI/CD 설정 |

**좋은 예**:
- feat(auth): 소셜 로그인 카카오 연동 추가
- fix(payment): 결제 취소 시 환불 금액 오차 수정

**나쁜 예**:
- update  (무엇을 업데이트했는지 불명확)
- WIP     (PR에 포함 금지)

## Pull Request 규칙

- PR 크기: 변경 파일 10개 이하, 추가 줄 300줄 이하 권장
- PR 제목: 커밋 메시지 컨벤션과 동일한 형식 사용
- 머지 전 최소 1명의 승인 필요

**셀프 리뷰 체크리스트**:
- [ ] WIP 커밋이 없다 (rebase -i로 정리했다)
- [ ] 커밋 메시지가 Conventional Commits을 따른다
- [ ] 브랜치가 main 기준으로 최신 상태다 (rebase 완료)
- [ ] PR 설명에 변경 이유와 테스트 방법이 있다
- [ ] 디버그 코드, console.log가 없다

## 코드 리뷰 기준

**리뷰어 확인 항목**:
- 변경 의도가 PR 설명과 일치하는가
- 엣지 케이스가 처리됐는가
- 네이밍이 팀 컨벤션을 따르는가
- 테스트가 있는가

**코멘트 에티켓**:
- 명령형이 아닌 제안형으로: "해주세요" → "~하면 어떨까요?"
- 이유를 함께 설명: 무엇이 문제인지가 아닌 왜 개선하면 좋은지
- nit(minor): 사소한 사항은 `nit:` 접두사를 붙여 선택 사항임을 표시

**머지 기준**:
- Approve 1개 이상
- CI 통과
- 컨벤션 위반 없음

## 로컬 환경 세팅

1. `git clone <저장소 URL>`
2. `git switch -c feature/내-기능명`
3. 작업 후 `git add .` → `git commit -m "feat: ..."`
4. `git fetch origin && git rebase origin/main`으로 최신 main 반영
5. `git push -u origin feature/내-기능명`으로 push
6. GitHub에서 PR 생성
```

**풀이 해설**: 좋은 CONTRIBUTING.md는 "왜 이렇게 하는가"를 설명한다. 단순한 명령어 나열보다 팀의 결정 이유를 담으면 신규 팀원이 상황 판단 능력을 빠르게 키울 수 있다.
</details>

### 이 과제에서 실수하기 쉬운 것

- 너무 많은 규칙을 나열해 읽기 어려운 문서가 되는 경우 — 핵심 원칙 3~5개가 세부 규칙 20개보다 낫다
- 팀 규모와 맞지 않는 복잡한 전략을 선택하는 경우 — 5인 팀에 Git Flow 전체를 강제하면 오버엔지니어링
- "하지 말아야 할 것"만 나열하고 "왜"를 설명하지 않는 경우 — 이유를 모르면 새 상황에서 판단을 못한다

---

## 과제 5: 4주 통합 시나리오 ★★★

- **학습 목표**: feature 개발 → main 업데이트로 rebase 필요 → 충돌 해결 → rebase -i 히스토리 정리 → PR → 리뷰 코멘트 반영 → 머지까지 4주간 배운 모든 내용을 한 흐름으로 수행한다
- **예상 소요**: 60분

### 시나리오

당신은 `feature/user-onboarding` 브랜치에서 온보딩 기능을 개발해 왔습니다. WIP 커밋이 5개 있고, 그 사이 `main`이 3번 업데이트됐으며, 그 중 하나는 당신의 파일과 충돌합니다. PR을 올리기 전까지의 전 과정을 완주합니다.

### 사전 환경 세팅

```bash
mkdir ~/git-week04-ex5 && cd ~/git-week04-ex5
git init && git config user.email "learner@example.com" && git config user.name "Learner"

cat > onboarding.txt << 'EOF'
step1=welcome
step2=profile
step3=tutorial
EOF
echo "# App" > README.md
git add . && git commit -m "chore: 초기화"

git switch -c feature/user-onboarding
echo "# step 1" >> onboarding.txt && git add . && git commit -m "WIP step1"
echo "# step 2" >> onboarding.txt && git add . && git commit -m "WIP step2"
echo "email_verify=pending" >> onboarding.txt && git add . && git commit -m "tmp"
echo "# step 3" >> onboarding.txt && git add . && git commit -m "WIP step3"
echo "complete=false" >> onboarding.txt && git add . && git commit -m "done maybe"

git switch main
echo "step3=tutorial_v2" > onboarding.txt  # 충돌 유발
echo "step4=payment" >> onboarding.txt
git add . && git commit -m "feat(onboarding): 결제 온보딩 단계 추가"
echo "# main update 2" >> README.md && git add . && git commit -m "docs: README 업데이트"
echo "analytics=true" >> onboarding.txt && git add . && git commit -m "feat(onboarding): 분석 추적 활성화"
```

### 과제

아래 단계를 **순서대로** 수행하고, 각 단계 후 `git log --oneline` 또는 `git status` 출력을 기록한다.

**1단계: main 따라잡기**
- `feature/user-onboarding`으로 전환
- `git rebase main` 실행
- 충돌 해결 (onboarding.txt — 두 내용 모두 보존)
- `git rebase --continue`로 완료

**2단계: WIP 커밋 정리**
- `git rebase -i HEAD~5`로 5개 WIP 커밋을 2개로 정리:
  - `feat(onboarding): 3단계 온보딩 플로우 구현`
  - `feat(onboarding): 이메일 인증 및 완료 처리 추가`

**3단계: 변경사항 확인**
- `git diff main`으로 main 대비 변경된 내용을 확인하고 기록

**4단계: 리뷰 코멘트 반영 시뮬레이션**
- 리뷰어가 "complete=false 대신 complete=true를 기본값으로 해야 합니다"라고 코멘트
- `onboarding.txt`를 수정하고 커밋 또는 rebase로 반영

**5단계: 최종 확인**
- `git log --graph --oneline --all`을 기록
- 아래 질문에 모두 답한다

### 최종 회고 질문

```
1. 이번 과제에서 사용한 명령어를 모두 나열하고, 각각 왜 그 시점에 그 명령어를 사용했는지 설명하라.

2. rebase와 merge를 각각 쓴 상황을 구분하고 그 이유를 설명하라.

3. force push가 필요했던 상황은 어디였는가? 팀원에게 어떻게 알릴 것인가?

4. WIP 커밋을 rebase -i로 정리한 이유는 무엇인가?

5. 신규 팀원에게 이 전체 워크플로우를 15분 안에 설명한다면 어떤 순서로 설명할 것인가?
```

### 힌트

<details>
<summary>힌트 1: 전체 흐름 요약</summary>

```
feature 브랜치 작업
→ git fetch (upstream 확인)
→ git rebase main (충돌 해결 포함)
→ git rebase -i (WIP 정리)
→ git push --force-with-lease (rebase 후 필요)
→ PR 생성
→ 리뷰 코멘트 반영 (커밋 추가 또는 rebase -i + force push)
→ 최종 승인 후 머지
```
</details>

<details>
<summary>힌트 2: rebase 충돌 중간에 현재 상태 확인</summary>

rebase 진행 중 `git status`를 실행하면 몇 번째 커밋을 처리 중인지 알 수 있다:
`interactive rebase in progress; onto abc1234`
`You are currently rebasing branch 'feature/...' on 'abc1234'.`
`(fix conflicts and then run "git rebase --continue")`
</details>

### 모범 답안

<details>
<summary>풀이 보기</summary>

```bash
# 1단계: main 따라잡기
git switch feature/user-onboarding
git rebase main

# 충돌 발생 → onboarding.txt 편집 (두 내용 모두 보존)
# 충돌 마커 제거 후 최종 내용:
# step1=welcome
# step2=profile
# step3=tutorial_v2  (main의 변경 반영)
# step4=payment      (main의 새 항목)
# analytics=true     (main의 새 항목)
# email_verify=pending  (feature의 내용)
# complete=false     (feature의 내용)

git add onboarding.txt
git rebase --continue
# 이후 커밋들은 충돌 없이 자동 완료

# 2단계: WIP 커밋 정리
git log --oneline  # 커밋 5개 확인
git rebase -i HEAD~5
# 에디터에서:
# reword 첫 번째 커밋 (WIP step1 → feat(onboarding): 3단계 온보딩 플로우 구현)
# fixup  두 번째 커밋
# fixup  세 번째 커밋
# reword 네 번째 커밋 (WIP step3 → feat(onboarding): 이메일 인증 및 완료 처리 추가)
# fixup  다섯 번째 커밋

# 3단계: 변경사항 확인
git diff main

# 4단계: 리뷰 코멘트 반영
sed -i 's/complete=false/complete=true/' onboarding.txt
git add onboarding.txt
git commit -m "fix(onboarding): 온보딩 완료 기본값 true로 수정"
# 또는 rebase -i로 마지막 커밋에 fixup

# 5단계: 최종 확인
git log --graph --oneline --all
```

**풀이 해설**: 이 과제는 개별 명령어가 아니라 "상황 판단 능력"을 측정한다. 어떤 시점에 rebase를 쓰고, 어떤 시점에 cherry-pick이나 stash가 필요한지를 스스로 결정할 수 있다면 팀 실무 적응 준비가 된 것이다.
</details>

### 이 과제에서 실수하기 쉬운 것

- rebase 후 이미 push된 브랜치에 `git push`가 거부될 때 당황하는 경우 — `git push --force-with-lease`가 답이며, 팀 채팅으로 "force push했습니다"를 알리는 것이 에티켓
- 2단계와 1단계 순서를 바꾸는 경우 — main 따라잡기(rebase) 먼저, WIP 정리(rebase -i) 나중 순이 일반적으로 더 안전하다
- 회고 질문을 건너뛰는 경우 — 이 과제의 핵심은 명령어 실행이 아니라 이유를 설명할 수 있게 되는 것이다

---

## 주간 미니 프로젝트: 팀 온보딩 Git 가이드 + 개인 치트시트 ★★★

- **학습 목표**: 4주간 배운 내용을 자신의 언어로 정리해 팀에 공유할 수 있는 문서를 만든다
- **예상 소요**: 60분

### 시나리오

4주 후 당신은 팀의 Git 담당자가 됐습니다. 신규 팀원이 합류할 때마다 Git 워크플로우를 설명해야 합니다. 두 가지 문서를 만들어 저장소에 커밋합니다.

### 과제

**문서 1: `GIT_CHEATSHEET.md`** — 개인 명령어 레퍼런스

4주간 배운 핵심 명령어를 카테고리별로 정리한다:

```
카테고리 예시:
- 브랜치 관리
- 충돌 해결
- rebase 워크플로우
- stash 활용
- cherry-pick
- 실수 복구 (reset, revert, reflog)
- 원격 저장소 관리
- 태그
```

각 명령어에 "언제 쓰는가"를 1줄로 덧붙인다.

**문서 2: `TEAM_ONBOARDING.md`** — 신규 팀원을 위한 15분 가이드

```
포함 항목:
1. 우리 팀의 브랜치 전략 (1문단)
2. 일상적인 개발 워크플로우 (첫 번째 PR까지 단계별 안내)
3. 자주 하는 실수와 해결법 (3가지 이상)
4. 도움 요청 채널 (가상)
```

### 4주 메타인지 체크포인트

- [ ] 신규 팀원에게 우리 팀의 Git 워크플로우를 15분 안에 설명할 수 있는가?
- [ ] 지난 4주간 가장 유용했던 명령어 Top 5를 이유와 함께 나열할 수 있는가?
- [ ] 다음 상황에서 어떤 명령어를 쓸지 즉시 답할 수 있는가:
  - 작업 중 긴급 브랜치 전환이 필요하다
  - 이미 push된 커밋을 되돌려야 한다
  - main이 앞서 나간 feature 브랜치를 PR 올릴 준비가 됐다
  - 실수로 브랜치를 삭제했다
  - WIP 커밋 5개를 1개로 만들어야 한다
