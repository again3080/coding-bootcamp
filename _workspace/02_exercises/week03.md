# Week 3 — 자주 쓰는 고급 명령어와 실수 복구

> 학습 목표: `stash`, `cherry-pick`, `reset`, `revert`를 실무 상황에서 선택해 사용하고, 협업 중 자주 발생하는 실수를 스스로 복구할 수 있다.

---

## 과제 1: stash 활용 — 긴급 버그 수신 ★

- **학습 목표**: 작업 도중 브랜치 전환이 필요할 때 stash로 변경사항을 임시 보관하고 복원한다
- **핵심 명령어**: `git stash`, `git stash list`, `git stash pop`, `git stash apply`, `git stash drop`
- **예상 소요**: 25분

### 시나리오

당신은 `feature/user-settings` 브랜치에서 사용자 설정 기능을 개발하고 있습니다. 파일을 수정했지만 아직 커밋할 준비가 안 됐습니다. 이때 팀 리드로부터 메시지가 옵니다: "프로덕션에서 로그인 버그가 발생했어요. 지금 바로 main에서 핫픽스 브랜치를 만들어야 합니다." 현재 작업을 잃지 않고 긴급 대응한 뒤 원래 작업으로 돌아옵니다.

### 사전 환경 세팅

```bash
mkdir ~/git-week03-ex1 && cd ~/git-week03-ex1
git init && git config user.email "learner@example.com" && git config user.name "Learner"

echo "# Settings App" > README.md
git add . && git commit -m "chore: 초기화"

git switch -c feature/user-settings
echo "theme=light" > settings.txt
echo "language=ko" >> settings.txt
git add settings.txt
git commit -m "feat(settings): 초기 설정 파일 추가"

# 아직 커밋하지 않은 작업 중인 변경사항
echo "notifications=true" >> settings.txt
echo "auto-save=false" >> settings.txt
# git add는 했지만 커밋은 안 한 상태
git add settings.txt
```

### 과제

1. `git status`로 현재 상태(스테이지된 변경사항)를 확인한다
2. `git stash`로 현재 작업을 임시 저장한다
3. `git stash list`로 stash 목록을 확인한다
4. `main` 브랜치로 전환한다
5. `hotfix/login-bug` 브랜치를 생성하고 `login_fix.txt` 파일을 만들어 커밋한다
6. `main`에 hotfix 브랜치를 머지한다
7. 원래 `feature/user-settings` 브랜치로 복귀한다
8. `git stash pop`으로 임시 저장했던 작업을 복원한다
9. `git status`로 작업이 복원됐는지 확인한다
10. 작업을 완료하고 커밋한다

### 예상 결과

```bash
# stash 저장 후
$ git stash list
stash@{0}: WIP on feature/user-settings: abc1234 feat(settings): 초기 설정 파일 추가

# 복원 후 git status
Changes to be committed:
  modified:   settings.txt
```

### 힌트

<details>
<summary>힌트 1: stash의 기본 동작</summary>

`git stash`는 tracked 파일의 변경사항(스테이지 + 언스테이지)을 임시 저장 스택에 넣고 워킹 디렉토리를 마지막 커밋 상태로 되돌린다. 새 파일(untracked)은 기본적으로 stash에 포함되지 않는다 — 포함하려면 `git stash -u`를 사용한다.
</details>

<details>
<summary>힌트 2: pop vs apply 차이</summary>

`git stash pop`: stash 스택에서 꺼내 적용하고 해당 stash를 삭제한다
`git stash apply stash@{N}`: stash를 적용하되 스택에 그대로 남긴다
여러 개의 stash를 관리할 때는 `apply`를 써서 원하는 것을 선택해 적용한다.
</details>

### 모범 답안

<details>
<summary>풀이 보기</summary>

```bash
# 현재 상태 확인
git status
# Changes to be committed: modified: settings.txt

# 작업 임시 저장
git stash
# Saved working directory and index state WIP on feature/user-settings: ...

# stash 목록 확인
git stash list
# stash@{0}: WIP on feature/user-settings: ...

# main으로 전환 (깨끗한 상태이므로 전환 가능)
git switch main

# 핫픽스 브랜치 생성 및 작업
git switch -c hotfix/login-bug
echo "login bug fixed" > login_fix.txt
git add login_fix.txt
git commit -m "fix(auth): 로그인 세션 만료 버그 수정"

# main에 핫픽스 반영
git switch main
git merge hotfix/login-bug

# 원래 작업 브랜치 복귀
git switch feature/user-settings

# stash 복원
git stash pop
# Changes to be committed: modified: settings.txt

# 작업 완료 및 커밋
git commit -m "feat(settings): 알림 및 자동저장 설정 추가"
```

**풀이 해설**: stash는 "저장 스택"이다. 여러 번 stash할 수 있으며 `stash@{0}`이 가장 최근 항목이다. `pop`은 가장 최근 stash를 적용하고 삭제한다. 브랜치 간 전환 시 커밋하지 않은 변경사항이 있으면 Git이 전환을 막는 경우가 있으므로 stash나 WIP 커밋 중 하나를 선택한다.
</details>

### 이 과제에서 실수하기 쉬운 것

- `git stash`가 untracked 파일(새로 만든 파일)을 포함하지 않는다는 사실을 모르는 경우 — 새 파일을 포함하려면 `git stash -u` 또는 `git stash --include-untracked`
- `stash pop` 시 충돌이 발생하는 경우 — stash한 변경사항과 현재 브랜치 상태가 다를 때 발생하며, 일반 충돌과 동일한 방식으로 해결한다
- stash를 여러 개 쌓아두고 어떤 것인지 몰라 혼란이 오는 경우 — `git stash save "설명"` 형식으로 이름을 붙이면 관리가 쉽다

---

## 과제 2: cherry-pick — 핫픽스 커밋을 다른 브랜치에 적용 ★

- **학습 목표**: 다른 브랜치의 특정 커밋 하나만 현재 브랜치로 가져오는 cherry-pick을 실습한다
- **핵심 명령어**: `git cherry-pick <해시>`, `git log`, `git cherry-pick --abort`
- **예상 소요**: 25분

### 시나리오

프로덕션(`main`)에서 결제 버그가 발견됐습니다. `hotfix/payment-error` 브랜치를 만들어 수정하고 `main`에 머지했습니다. 그런데 `develop` 브랜치에도 같은 수정이 필요합니다. `develop`에는 아직 main으로 들어가지 않은 기능들이 있어서 단순 머지는 안 됩니다. hotfix의 특정 커밋만 `develop`에 cherry-pick합니다.

### 사전 환경 세팅

```bash
mkdir ~/git-week03-ex2 && cd ~/git-week03-ex2
git init && git config user.email "learner@example.com" && git config user.name "Learner"

# main 기반 커밋
cat > payment.py << 'EOF'
def process_payment(amount):
    return amount * 1.1  # 버그: 세금 10% 중복 적용
EOF
git add . && git commit -m "chore: 결제 모듈 초기화"

# develop 브랜치 — 새 기능 개발 중
git switch -c develop
echo "# new feature" > feature_x.txt
git add . && git commit -m "feat: 기능 X 개발 중"
echo "# feature x done" >> feature_x.txt
git add . && git commit -m "feat(feature-x): 기능 X 완료"

# main에서 hotfix 작업
git switch main
git switch -c hotfix/payment-error
cat > payment.py << 'EOF'
def process_payment(amount):
    return amount  # fix: 세금 중복 적용 제거
EOF
git add . && git commit -m "fix(payment): 세금 중복 적용 버그 수정"
echo "# hotfix log" > hotfix_log.txt
git add . && git commit -m "docs(hotfix): 핫픽스 이력 기록"

# main에 hotfix 머지
git switch main
git merge hotfix/payment-error
```

### 과제

1. `develop` 브랜치로 전환한다
2. `git log --oneline main`으로 main(=hotfix 포함)의 커밋 목록을 확인한다
3. 결제 버그 수정 커밋(`fix(payment): 세금 중복 적용 버그 수정`)의 해시를 찾는다
4. 해당 커밋만 `develop`에 cherry-pick한다 (`hotfix_log.txt` 커밋은 cherry-pick하지 않는다)
5. `git log --oneline`으로 cherry-pick된 커밋을 확인한다
6. `payment.py` 내용이 올바르게 적용됐는지 확인한다

### 예상 결과

```bash
# cherry-pick 후 develop의 git log --oneline
a1b2c3d (HEAD -> develop) fix(payment): 세금 중복 적용 버그 수정
e4f5g6h feat(feature-x): 기능 X 완료
7h8i9j0 feat: 기능 X 개발 중
k1l2m3n chore: 결제 모듈 초기화
```

### 힌트

<details>
<summary>힌트 1: 커밋 해시 찾기</summary>

`git log --oneline main` 또는 `git log --oneline hotfix/payment-error`로 커밋 목록을 보면 왼쪽에 7자리 해시가 있다. cherry-pick할 때는 이 해시를 사용한다.
예: `git cherry-pick abc1234`
</details>

<details>
<summary>힌트 2: cherry-pick과 충돌</summary>

cherry-pick도 충돌이 날 수 있다. 충돌 발생 시 일반 충돌 해결과 동일하게 처리한다:
충돌 해결 → `git add` → `git cherry-pick --continue`
취소하려면: `git cherry-pick --abort`
</details>

### 모범 답안

<details>
<summary>풀이 보기</summary>

```bash
git switch develop

# main 커밋 목록 확인 — 버그 수정 커밋 해시 메모
git log --oneline main
# a1b2c3d (main) docs(hotfix): 핫픽스 이력 기록
# e4f5g6h fix(payment): 세금 중복 적용 버그 수정  ← 이 해시
# ...

# cherry-pick (해시는 실제 출력값으로 교체)
git cherry-pick e4f5g6h

# 결과 확인
git log --oneline
cat payment.py
# def process_payment(amount):
#     return amount  ← 정상적으로 적용됨
```

**풀이 해설**: cherry-pick은 지정한 커밋의 변경사항(diff)을 현재 브랜치에 새 커밋으로 적용한다. 커밋 해시는 달라지지만 내용은 동일하다. cherry-pick이 필요한 실무 상황 예시: (1) hotfix를 main과 develop 양쪽에 적용, (2) 실수로 잘못된 브랜치에 커밋한 것을 올바른 브랜치로 이동, (3) 팀원의 특정 기능만 미리 가져와야 할 때
</details>

### 이 과제에서 실수하기 쉬운 것

- cherry-pick 후 해시가 달라진 것을 보고 "실패했다"고 착각하는 경우 — cherry-pick은 새 커밋을 만드므로 해시가 달라지는 것이 정상
- 여러 커밋을 cherry-pick할 때 순서를 거꾸로 하는 경우 — 오래된 것부터 새 것 순서로 pick해야 한다
- cherry-pick 대신 전체 브랜치를 merge해 불필요한 커밋까지 가져오는 경우

---

## 과제 3: reset 3가지 모드 비교 ★★

- **학습 목표**: `--soft`, `--mixed`, `--hard`의 차이를 직접 관찰하고, 각 모드가 적합한 상황을 판단한다
- **핵심 명령어**: `git reset --soft`, `git reset --mixed`, `git reset --hard`, `git status`, `git log`
- **예상 소요**: 30분

### 시나리오

`feature/report` 브랜치에 커밋을 3개 쌓았는데, 돌아가서 작업을 수정하고 싶습니다. 각각 다른 의도에 따라 reset 모드를 골라야 합니다. 세 가지 시나리오를 모두 직접 실행해 차이를 눈으로 확인합니다.

### 사전 환경 세팅

```bash
# 파트 A (--soft 실습용)
mkdir ~/git-week03-ex3a && cd ~/git-week03-ex3a
git init && git config user.email "learner@example.com" && git config user.name "Learner"
echo "base" > file.txt && git add . && git commit -m "chore: 초기화"
echo "commit1" >> file.txt && git add . && git commit -m "feat: 기능 1"
echo "commit2" >> file.txt && git add . && git commit -m "feat: 기능 2"
echo "commit3" >> file.txt && git add . && git commit -m "feat: 기능 3"

# 파트 B (--mixed 실습용)
mkdir ~/git-week03-ex3b && cd ~/git-week03-ex3b
git init && git config user.email "learner@example.com" && git config user.name "Learner"
echo "base" > file.txt && git add . && git commit -m "chore: 초기화"
echo "commit1" >> file.txt && git add . && git commit -m "feat: 기능 1"
echo "commit2" >> file.txt && git add . && git commit -m "feat: 기능 2"
echo "commit3" >> file.txt && git add . && git commit -m "feat: 기능 3"

# 파트 C (--hard 실습용)
mkdir ~/git-week03-ex3c && cd ~/git-week03-ex3c
git init && git config user.email "learner@example.com" && git config user.name "Learner"
echo "base" > file.txt && git add . && git commit -m "chore: 초기화"
echo "commit1" >> file.txt && git add . && git commit -m "feat: 기능 1"
echo "commit2" >> file.txt && git add . && git commit -m "feat: 기능 2"
echo "commit3" >> file.txt && git add . && git commit -m "feat: 기능 3"
```

### 과제

각 폴더에서 `git reset HEAD~3`(3번째 이전 커밋으로 이동)을 다른 모드로 실행하고 `git status` 와 파일 내용을 관찰한다.

**파트 A — `--soft`**:
```bash
cd ~/git-week03-ex3a
git reset --soft HEAD~3
```
실행 후: `git status`와 `cat file.txt` 결과를 기록한다

**파트 B — `--mixed`** (git reset의 기본값):
```bash
cd ~/git-week03-ex3b
git reset --mixed HEAD~3  # 또는 git reset HEAD~3
```
실행 후: `git status`와 `cat file.txt` 결과를 기록한다

**파트 C — `--hard`**:
```bash
cd ~/git-week03-ex3c
git reset --hard HEAD~3
```
실행 후: `git status`와 `cat file.txt` 결과를 기록한다

아래 표를 완성하세요:

| 항목 | --soft | --mixed | --hard |
|------|--------|---------|--------|
| git log 결과 | | | |
| git status 결과 | | | |
| 파일 내용 | | | |
| 변경사항 위치 | staging area | ? | ? |
| 언제 사용? | | | |

### 힌트

<details>
<summary>힌트 1: 각 모드가 건드리는 영역</summary>

Git 변경사항은 세 곳에 존재한다: (1) 커밋 히스토리, (2) staging area(index), (3) 워킹 디렉토리(실제 파일)

- `--soft`: 커밋 히스토리만 되돌림. 변경사항은 staging area에 남음
- `--mixed`: 커밋 히스토리 + staging area 되돌림. 파일은 남음 (언스테이지 상태)
- `--hard`: 커밋 히스토리 + staging area + 파일 모두 되돌림
</details>

<details>
<summary>힌트 2: --soft를 쓰는 실무 상황</summary>

커밋 메시지를 잘못 쓴 마지막 커밋을 다시 작성할 때:
`git reset --soft HEAD~1` → 파일은 스테이지에 남아 있으므로 즉시 `git commit -m "올바른 메시지"`
</details>

### 모범 답안

<details>
<summary>풀이 보기</summary>

```bash
# 파트 A: --soft
cd ~/git-week03-ex3a
git reset --soft HEAD~3
git status
# Changes to be committed:
#   modified: file.txt  ← staging area에 남아 있음
cat file.txt
# base / commit1 / commit2 / commit3 ← 파일 내용은 그대로

# 파트 B: --mixed
cd ~/git-week03-ex3b
git reset HEAD~3
git status
# Changes not staged for commit:
#   modified: file.txt  ← 언스테이지 상태
cat file.txt
# base / commit1 / commit2 / commit3 ← 파일 내용은 그대로

# 파트 C: --hard
cd ~/git-week03-ex3c
git reset --hard HEAD~3
git status
# nothing to commit, working tree clean  ← 변경사항 전부 삭제
cat file.txt
# base  ← HEAD~3 시점의 파일 내용만 남음
```

**비교 표 정답**:

| 항목 | --soft | --mixed | --hard |
|------|--------|---------|--------|
| git log 결과 | 커밋 3개 사라짐 | 커밋 3개 사라짐 | 커밋 3개 사라짐 |
| git status 결과 | staged 변경사항 있음 | unstaged 변경사항 있음 | clean |
| 파일 내용 | 최신 상태 유지 | 최신 상태 유지 | HEAD~3 시점으로 복구 |
| 변경사항 위치 | staging area | 워킹 디렉토리 | 삭제됨 |
| 언제 사용? | 커밋 재작성 | 커밋 분리/재정리 | 완전히 버릴 때 |

**풀이 해설**: `--hard`는 되돌린 커밋의 변경사항을 완전히 삭제한다. 이 때문에 실행 전 반드시 `git reflog`나 다른 브랜치에서 복구 가능한지 확인해야 한다. 일반적으로 가장 안전한 선택은 `--mixed`다.
</details>

### 이 과제에서 실수하기 쉬운 것

- `--hard`를 사용한 뒤 변경사항이 사라진 것을 뒤늦게 인식하는 경우 — 실행 전 `git stash`나 임시 브랜치로 백업
- `HEAD~3`과 `HEAD~2`의 차이 혼동 — `HEAD~N`은 N번 이전 커밋을 의미 (HEAD~1 = 마지막 커밋의 부모)
- `git reset HEAD 파일명`(특정 파일 unstage)과 `git reset HEAD~1`(커밋 취소)을 혼동하는 경우

---

## 과제 4: revert vs reset 선택 기준 ★★

- **학습 목표**: 이미 push된 커밋을 안전하게 되돌릴 때 revert를 사용하고, reset --hard가 협업에서 왜 위험한지 직접 체험한다
- **핵심 명령어**: `git revert`, `git push`, `git reset --hard`, `git push --force`
- **예상 소요**: 30분

### 시나리오

팀 저장소의 `main`에 잘못된 커밋이 push됐습니다. 동료들이 이미 이 커밋을 기반으로 작업을 시작했을 수도 있습니다. 두 가지 방법(reset과 revert)을 비교하고 왜 push된 히스토리에는 revert를 써야 하는지 이해합니다.

### 사전 환경 세팅

```bash
# "원격 저장소" 역할을 할 bare 저장소
mkdir ~/git-remote-bare && cd ~/git-remote-bare
git init --bare

# "로컬 저장소 A" — 작업자
mkdir ~/git-week03-ex4a && cd ~/git-week03-ex4a
git init && git config user.email "learner@example.com" && git config user.name "Learner"
git remote add origin ~/git-remote-bare
echo "version=1.0" > version.txt
git add . && git commit -m "chore: 초기화"
git push -u origin main

echo "feature=good" >> version.txt
git add . && git commit -m "feat: 좋은 기능 추가"
git push

echo "bug=critical" >> version.txt  # 잘못된 커밋
git add . && git commit -m "feat: 치명적 버그 추가 (실수)"
git push

# "로컬 저장소 B" — 다른 팀원
mkdir ~/git-week03-ex4b && cd ~/git-week03-ex4b
git clone ~/git-remote-bare . && git config user.email "teammate@example.com" && git config user.name "Teammate"
echo "teamwork=true" >> version.txt
git add . && git commit -m "feat: 팀원 작업 추가"
```

### 과제

**파트 A — reset으로 되돌리기 (위험한 방법)**:
1. 저장소 A에서 `git reset --hard HEAD~1`로 잘못된 커밋을 되돌린다
2. `git push`를 시도한다 — 거부당하는 이유를 기록한다
3. `git push --force`를 실행한다
4. 저장소 B에서 `git pull`을 실행한다 — 어떤 문제가 생기는지 관찰한다

**파트 B — revert로 되돌리기 (안전한 방법)**:
1. 저장소 A를 원래 상태로 되돌린다 (`git push --force`로 bare 저장소를 원래대로 복구, 또는 새 저장소 세팅)
2. `git revert HEAD`로 잘못된 커밋을 되돌리는 새 커밋을 만든다
3. `git push`를 실행한다 — 거부 없이 성공하는지 확인한다
4. 저장소 B에서 `git pull`을 실행한다 — 파트 A와 어떤 차이가 있는지 비교한다

### 예상 결과

```bash
# 파트 A: reset 후 push 시도
$ git push
! [rejected] main -> main (non-fast-forward)
error: failed to push some refs
hint: Updates were rejected because the tip of your current branch is behind

# 파트 B: revert 후 push
$ git push
# 성공 (거부 없음)

# revert 커밋은 히스토리에 남음
$ git log --oneline
a1b2c3d (HEAD) Revert "feat: 치명적 버그 추가 (실수)"
e4f5g6h feat: 치명적 버그 추가 (실수)
7h8i9j0 feat: 좋은 기능 추가
k1l2m3n chore: 초기화
```

### 힌트

<details>
<summary>힌트 1: revert가 새 커밋을 만드는 이유</summary>

`git revert <해시>`는 지정한 커밋의 변경사항을 "반대로 적용"하는 새 커밋을 만든다. 기존 히스토리를 수정하지 않으므로 push된 브랜치에서도 안전하다.
</details>

<details>
<summary>힌트 2: force push가 위험한 이유</summary>

`--force`는 원격 저장소의 히스토리를 내 로컬로 강제 덮어쓴다. 이미 pull한 팀원은 존재하지 않는 커밋을 부모로 가진 상태가 되어 push가 거부되거나 히스토리가 꼬인다.
`--force-with-lease`는 강제 push 전 원격의 최신 상태를 확인해 다른 사람이 push한 게 있으면 중단하는 더 안전한 옵션이다.
</details>

### 모범 답안

<details>
<summary>풀이 보기</summary>

```bash
# 파트 A — 위험한 방법
cd ~/git-week03-ex4a
git reset --hard HEAD~1
git push
# 거부됨: non-fast-forward

git push --force
# 성공 (원격 히스토리 덮어씌움)

cd ~/git-week03-ex4b
git pull
# diverged 에러 또는 충돌 — 팀원의 커밋이 삭제된 커밋 기반이라 히스토리가 꼬임

# 파트 B — 안전한 방법
cd ~/git-week03-ex4a
git revert HEAD
# 에디터에서 커밋 메시지 확인 후 저장 (또는 --no-edit 옵션 사용)

git push
# 성공 (거부 없음)

cd ~/git-week03-ex4b
git pull
# 성공 — revert 커밋이 추가될 뿐 히스토리가 꼬이지 않음
```

**풀이 해설**: push된 커밋 되돌리기의 핵심 원칙: "이미 공유된 히스토리는 수정하지 말고 새 커밋으로 되돌린다." revert는 "이 커밋은 실수였음"을 히스토리에 명확히 기록한다는 의미도 있다. reset은 로컬에서 아직 push하지 않은 커밋을 정리할 때만 사용한다.
</details>

### 이 과제에서 실수하기 쉬운 것

- push 거부를 보고 반사적으로 `--force`를 실행하는 경우 — 거부 이유가 "원격이 앞서 있기 때문"인지 "내 히스토리가 달라졌기 때문"인지 먼저 파악
- revert 후 파일을 열어 "버그 코드가 아직 있다"고 이상하게 생각하는 경우 — revert는 새 커밋으로 변경사항을 되돌리므로 파일 내용은 버그 이전 상태로 돌아간다

---

## 과제 5: reflog로 삭제된 브랜치 복구 ★★★

- **학습 목표**: `git reflog`로 삭제된 브랜치와 잃어버린 커밋을 복원한다. `-d`와 `-D` 옵션 차이를 이해한다
- **핵심 명령어**: `git branch -D`, `git reflog`, `git checkout -b`, `git reset --hard`
- **예상 소요**: 30분

### 시나리오

실수로 `feature/analytics` 브랜치를 강제 삭제(-D)해버렸습니다. 이 브랜치에는 3일간의 작업이 담긴 커밋들이 있습니다. `git reflog`로 커밋 해시를 찾아 브랜치를 복구합니다.

### 사전 환경 세팅

```bash
mkdir ~/git-week03-ex5 && cd ~/git-week03-ex5
git init && git config user.email "learner@example.com" && git config user.name "Learner"

echo "# Analytics" > README.md && git add . && git commit -m "chore: 초기화"

git switch -c feature/analytics
echo "page_view=true" > analytics.txt && git add . && git commit -m "feat(analytics): 페이지뷰 추적 추가"
echo "click_track=true" >> analytics.txt && git add . && git commit -m "feat(analytics): 클릭 추적 추가"
echo "session=true" >> analytics.txt && git add . && git commit -m "feat(analytics): 세션 추적 추가"

# main으로 복귀 후 실수로 브랜치 강제 삭제
git switch main
git branch -D feature/analytics
# 이제 feature/analytics 브랜치가 없다
```

### 과제

1. `git branch -a`로 `feature/analytics` 브랜치가 사라졌음을 확인한다
2. `git reflog`를 실행해 출력 결과에서 `feature/analytics`의 마지막 커밋 해시를 찾는다
3. 찾은 해시로 브랜치를 복구한다: `git checkout -b feature/analytics <해시>`
4. 복구된 브랜치의 `git log --oneline`으로 커밋 3개가 복원됐음을 확인한다
5. 추가 과제: `git branch -d`(소문자)와 `git branch -D`(대문자)의 차이를 직접 테스트하고 설명한다

### 예상 결과

```bash
# reflog에서 찾을 항목
$ git reflog
k1l2m3n HEAD@{0}: checkout: moving from feature/analytics to main
a1b2c3d HEAD@{1}: commit: feat(analytics): 세션 추적 추가  ← 이 해시
...

# 복구 후
$ git log --oneline feature/analytics
a1b2c3d (HEAD -> feature/analytics) feat(analytics): 세션 추적 추가
e4f5g6h feat(analytics): 클릭 추적 추가
7h8i9j0 feat(analytics): 페이지뷰 추적 추가
k1l2m3n chore: 초기화
```

### 힌트

<details>
<summary>힌트 1: reflog에서 찾는 법</summary>

`git reflog`는 HEAD의 이동 이력을 보여준다. 브랜치를 삭제하기 직전에는 그 브랜치에 있었을 것이다. `HEAD@{0}`이 가장 최근이고 숫자가 클수록 오래됐다. "moving from feature/analytics" 또는 해당 브랜치의 마지막 커밋 메시지로 위치를 찾는다.
</details>

<details>
<summary>힌트 2: -d와 -D 차이 실험</summary>

`git branch -d 브랜치명`은 해당 브랜치가 현재 브랜치(또는 upstream)에 완전히 머지됐을 때만 삭제한다. 머지 안 됐으면 "not fully merged" 오류 발생.
`git branch -D 브랜치명`은 머지 여부와 무관하게 강제 삭제한다.
</details>

### 모범 답안

<details>
<summary>풀이 보기</summary>

```bash
# 브랜치 삭제 확인
git branch -a
# main만 남아 있음

# reflog로 커밋 해시 찾기
git reflog
# HEAD@{0}: checkout: moving from feature/analytics to main
# HEAD@{1}: commit: feat(analytics): 세션 추적 추가  ← 이 줄의 해시 복사
# 예: abc1234

# 브랜치 복구
git checkout -b feature/analytics abc1234

# 복구 확인
git log --oneline
# abc1234 (HEAD -> feature/analytics) feat(analytics): 세션 추적 추가
# def5678 feat(analytics): 클릭 추적 추가
# ghi9012 feat(analytics): 페이지뷰 추적 추가
# jkl3456 chore: 초기화

# 추가: -d vs -D 차이 테스트
git switch main
git branch -d feature/analytics
# error: The branch 'feature/analytics' is not fully merged.
# -d는 머지되지 않은 브랜치를 거부함

git branch -D feature/analytics
# Deleted branch feature/analytics (was abc1234).
# -D는 경고 없이 삭제
```

**풀이 해설**: `git reflog`는 Git의 안전망이다. 브랜치 삭제, reset --hard, 잘못된 rebase 등 어떤 실수를 해도 reflog를 통해 커밋을 찾을 수 있다. 단, reflog 보관 기간은 기본 90일이므로 오래된 삭제는 복구가 어렵다. `-D` 사용 전 반드시 "이 브랜치에 push되지 않은 중요한 커밋이 있는가"를 확인한다.
</details>

### 이 과제에서 실수하기 쉬운 것

- reflog에서 잘못된 해시(checkout 이후의 커밋)를 선택하는 경우 — "moving from feature/analytics to main" 바로 위 줄의 해시가 브랜치의 마지막 커밋이다
- `git checkout -b 브랜치명 해시` 순서를 틀리는 경우 — 브랜치명 다음에 해시가 온다
- reflog 보관 기간(기본 90일)을 모르고 오래된 삭제를 복구하려 시도하는 경우

---

## 주간 미니 프로젝트: 긴급 핫픽스 + 기존 작업 보존 ★★★

- **학습 목표**: stash, cherry-pick, reset, revert를 실무 복합 시나리오에서 올바르게 선택해 사용한다
- **예상 소요**: 60분

### 시나리오

당신은 `feature/dashboard-v2` 브랜치에서 새 대시보드를 개발하던 중(미완성, 커밋 안 됨) 팀 리드로부터 연락이 왔습니다: "프로덕션 API에서 500 에러가 발생하고 있어요. 지금 당장 수정해야 합니다." 다음 단계를 순서대로 수행합니다.

### 사전 환경 세팅

```bash
mkdir ~/git-week03-project && cd ~/git-week03-project
git init && git config user.email "learner@example.com" && git config user.name "Learner"

cat > api.txt << 'EOF'
endpoint=/api/v1/users
timeout=30
status=active
EOF
echo "# Dashboard App" > README.md
git add . && git commit -m "chore: 초기화"

# develop 브랜치
git switch -c develop
echo "chart=bar" > dashboard.txt && git add . && git commit -m "feat: 바 차트 추가"

# feature 브랜치에서 작업 중 (미완성)
git switch -c feature/dashboard-v2
echo "chart=line" >> dashboard.txt   # 아직 커밋 안 함
echo "realtime=true" >> dashboard.txt  # 아직 커밋 안 함
```

### 과제

1. `git stash -u`로 미완성 작업을 임시 저장한다
2. `main` 브랜치로 전환한다
3. `hotfix/api-500` 브랜치를 생성하고 `api.txt`를 수정한다 (`status=active` → `status=maintenance`, `timeout=30` → `timeout=60`)
4. 수정사항을 커밋한다: `fix(api): 타임아웃 연장 및 점검 모드 전환`
5. `main`에 hotfix를 머지하고 `v1.0.1` 태그를 단다
6. `develop` 브랜치에도 같은 수정이 필요하므로 cherry-pick으로 적용한다
7. `feature/dashboard-v2`로 복귀해 stash를 복원하고 작업을 완료한다
8. 최종 `git log --graph --oneline --all`을 기록하고 아래 질문에 답한다:

```
[주간 회고 질문]
1. stash 대신 WIP 커밋을 쓰는 것과의 차이점은 무엇인가?
2. cherry-pick이 필요했던 이유는 무엇인가? merge를 쓰면 안 됐던 이유는?
3. reset --hard 전에 반드시 해야 할 것은 무엇인가?
```

### 메타인지 체크포인트 (Week 3)

- [ ] stash가 아닌 WIP 커밋을 쓰는 경우와 stash를 써야 하는 경우를 구분할 수 있는가?
- [ ] cherry-pick이 필요한 실무 상황의 예시를 3가지 들 수 있는가?
- [ ] reset --hard 전에 반드시 해야 할 것은 무엇인가?
