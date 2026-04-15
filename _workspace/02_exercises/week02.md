# Week 2 — 충돌 해결과 rebase 실무

> 학습 목표: 머지 충돌을 독립적으로 해결하고, merge와 rebase의 히스토리 차이를 이해해 팀 정책에 맞게 선택할 수 있다. rebase -i로 커밋 히스토리를 정리할 수 있다.

---

## 과제 1: 충돌 유발 및 해결 ★

- **학습 목표**: 충돌이 발생하는 조건을 이해하고 충돌 마커를 해석해 수동으로 해결한다
- **핵심 명령어**: `git merge`, 충돌 마커 편집, `git add`, `git merge --continue`
- **예상 소요**: 25분

### 시나리오

팀원 A는 `feature/a` 브랜치에서 `config.txt`의 서버 주소를 개발 서버로 바꿨고, 팀원 B는 `feature/b` 브랜치에서 같은 파일의 같은 줄을 스테이징 서버로 바꿨습니다. 두 브랜치를 `main`에 순서대로 머지하면 충돌이 발생합니다. 충돌 마커를 해석하고 올바르게 해결하세요.

### 사전 환경 세팅

```bash
mkdir ~/git-week02-ex1 && cd ~/git-week02-ex1
git init
git config user.email "learner@example.com"
git config user.name "Learner"

# main: 기준 상태
cat > config.txt << 'EOF'
SERVER=localhost
PORT=8080
DEBUG=false
EOF
git add config.txt
git commit -m "chore: 초기 설정 파일 추가"

# feature/a: 개발 서버로 변경
git switch -c feature/a
sed -i 's/SERVER=localhost/SERVER=dev.example.com/' config.txt
git add config.txt
git commit -m "chore(config): 개발 서버 주소 설정"

# feature/b: 스테이징 서버로 변경
git switch main
git switch -c feature/b
sed -i 's/SERVER=localhost/SERVER=staging.example.com/' config.txt
git add config.txt
git commit -m "chore(config): 스테이징 서버 주소 설정"

# main으로 복귀
git switch main
```

### 과제

1. `git merge feature/a`를 실행해 첫 번째 머지는 성공시킨다
2. `git merge feature/b`를 실행해 충돌을 발생시킨다
3. `git status`로 충돌 파일을 확인한다
4. `config.txt`를 열어 충돌 마커 3개(`<<<<<<<`, `=======`, `>>>>>>>`)를 식별하고 각각의 의미를 메모한다
5. 최종 서버 주소를 `production.example.com`으로 결정하고 충돌을 수동으로 해결한다
6. 해결 후 커밋을 완료한다

### 충돌 마커 해석 연습

충돌이 발생하면 `config.txt`는 아래와 같이 보입니다. 빈칸을 채우세요.

```
<<<<<<< HEAD
SERVER=dev.example.com     ← 이것은 __________ 브랜치의 내용
=======
SERVER=staging.example.com ← 이것은 __________ 브랜치의 내용
>>>>>>> feature/b
```

### 예상 결과

```bash
# git log --oneline 결과
a1b2c3d (HEAD -> main) Merge branch 'feature/b'
e4f5g6h Merge branch 'feature/a'
7h8i9j0 (feature/a) chore(config): 개발 서버 주소 설정
k1l2m3n chore: 초기 설정 파일 추가

# config.txt 최종 내용
SERVER=production.example.com
PORT=8080
DEBUG=false
```

### 힌트

<details>
<summary>힌트 1: 충돌 파일 확인</summary>

`git status`에서 "both modified:" 로 표시된 파일이 충돌 파일이다. 충돌 파일을 에디터로 열면 `<<<<<<<`, `=======`, `>>>>>>>` 마커가 보인다.
</details>

<details>
<summary>힌트 2: 충돌 해결 순서</summary>

1. 충돌 파일을 에디터로 열어 마커를 포함한 줄을 모두 삭제한다
2. 원하는 최종 내용만 남긴다
3. 파일 저장 후 `git add 파일명`으로 해결 완료를 Git에 알린다
4. `git commit`으로 머지 커밋을 생성한다 (메시지는 자동 생성됨)
</details>

### 모범 답안

<details>
<summary>풀이 보기</summary>

```bash
# 첫 번째 머지 (충돌 없음)
git merge feature/a

# 두 번째 머지 (충돌 발생)
git merge feature/b
# Auto-merging config.txt
# CONFLICT (content): Merge conflict in config.txt

# 충돌 상태 확인
git status
# Unmerged paths:
#   both modified:   config.txt

# config.txt 편집: 마커 제거 후 원하는 내용으로 교체
# 수정 전 (에디터에서 보이는 내용):
# <<<<<<< HEAD
# SERVER=dev.example.com
# =======
# SERVER=staging.example.com
# >>>>>>> feature/b

# 수정 후 (마커 제거, 최종 값 결정):
# SERVER=production.example.com

# 해결 완료 표시
git add config.txt

# 머지 커밋
git commit
# 커밋 메시지 에디터가 열리면 저장하고 종료 (또는 git commit -m "Merge branch 'feature/b'")
```

**충돌 마커 정답**:
- `<<<<<<< HEAD` ~ `=======`: 현재 브랜치(HEAD, 즉 main에 이미 머지된 feature/a)의 내용
- `=======` ~ `>>>>>>> feature/b`: 머지하려는 브랜치(feature/b)의 내용

**풀이 해설**: 충돌 해결은 "어느 쪽이 옳은가"를 개발자가 판단하는 과정이다. 단순히 한쪽을 선택하는 것 외에 두 내용을 조합하거나 완전히 새로운 값을 쓸 수도 있다. 중요한 것은 마커 3줄(`<<<<<<<`, `=======`, `>>>>>>>`)을 전부 제거하는 것이다.
</details>

### 이 과제에서 실수하기 쉬운 것

- 충돌 마커(`<<<<<<<`, `=======`, `>>>>>>>`)를 파일에 그대로 남긴 채 `git add`하는 경우 — 코드에 마커가 남아 빌드 오류 발생
- `git add` 없이 바로 `git commit`을 실행해 "nothing to commit" 오류 발생
- 여러 파일에 충돌이 있을 때 일부만 해결하고 커밋을 시도하는 경우 — `git status`로 모든 충돌 파일 해결 여부를 반드시 확인

---

## 과제 2: merge vs rebase 히스토리 비교 ★

- **학습 목표**: 두 방식의 히스토리 그래프 차이를 직접 확인하고 설명할 수 있다
- **핵심 명령어**: `git merge`, `git rebase`, `git log --graph --oneline --all`
- **예상 소요**: 30분

### 시나리오

팀 코드 리뷰에서 "feature 브랜치를 main에 통합할 때 merge를 써야 하나요, rebase를 써야 하나요?"라는 토론이 벌어졌습니다. 직접 두 방식을 수행해 히스토리 차이를 눈으로 확인하고 차이점을 정리합니다.

### 사전 환경 세팅

```bash
# 시나리오 A (merge용)
mkdir ~/git-week02-ex2a && cd ~/git-week02-ex2a
git init && git config user.email "learner@example.com" && git config user.name "Learner"
echo "v1" > app.txt && git add . && git commit -m "chore: 초기화"
git switch -c feature
echo "feature work 1" >> app.txt && git add . && git commit -m "feat: 기능 A 추가"
echo "feature work 2" >> app.txt && git add . && git commit -m "feat: 기능 B 추가"
git switch main
echo "main hotfix" >> app.txt && git add . && git commit -m "fix: main 긴급 수정"

# 시나리오 B (rebase용) — 동일한 구조로 별도 폴더에 세팅
mkdir ~/git-week02-ex2b && cd ~/git-week02-ex2b
git init && git config user.email "learner@example.com" && git config user.name "Learner"
echo "v1" > app.txt && git add . && git commit -m "chore: 초기화"
git switch -c feature
echo "feature work 1" >> app.txt && git add . && git commit -m "feat: 기능 A 추가"
echo "feature work 2" >> app.txt && git add . && git commit -m "feat: 기능 B 추가"
git switch main
echo "main hotfix" >> app.txt && git add . && git commit -m "fix: main 긴급 수정"
```

### 과제

**시나리오 A (merge)**:
1. `~/git-week02-ex2a`에서 `main` 기준으로 `feature`를 머지한다
2. `git log --graph --oneline --all`을 실행하고 출력 결과를 복사해 둔다

**시나리오 B (rebase)**:
1. `~/git-week02-ex2b`에서 `feature` 브랜치로 전환한다
2. `git rebase main`을 실행한다
3. `git log --graph --oneline --all`을 실행하고 출력 결과를 복사해 둔다

**비교 및 정리**:
아래 표를 채우세요.

| 항목 | merge 결과 | rebase 결과 |
|------|-----------|------------|
| 머지 커밋 존재 여부 | | |
| feature 커밋의 부모 커밋 | | |
| 히스토리 모양 | 분기(비선형) / 직선(선형) | 분기(비선형) / 직선(선형) |
| 원래 커밋 해시 보존 여부 | | |

### 예상 결과

```
# merge 결과 (분기 구조)
*   a1b2c3d (HEAD -> main) Merge branch 'feature'
|\
| * e4f5g6h (feature) feat: 기능 B 추가
| * 7h8i9j0 feat: 기능 A 추가
* | k1l2m3n fix: main 긴급 수정
|/
* p1q2r3s chore: 초기화

# rebase 결과 (직선 구조)
* t1u2v3w (feature) feat: 기능 B 추가
* x1y2z3a feat: 기능 A 추가
* k1l2m3n (HEAD -> main) fix: main 긴급 수정
* p1q2r3s chore: 초기화
```

### 힌트

<details>
<summary>힌트 1: rebase의 의미</summary>

`git rebase main`은 "feature 브랜치의 커밋들을 main의 최신 커밋 위에 재배치(re-base)한다"는 뜻이다. 커밋 내용은 동일하지만 해시가 새로 생성된다.
</details>

<details>
<summary>힌트 2: "public 브랜치에 rebase 금지"의 이유</summary>

rebase는 커밋 해시를 바꾼다. 이미 push된 브랜치를 rebase하면 팀원의 로컬 히스토리와 충돌이 생긴다. 로컬에서 아직 push하지 않은 feature 브랜치에만 rebase를 사용하자.
</details>

### 모범 답안

<details>
<summary>풀이 보기</summary>

```bash
# 시나리오 A: merge
cd ~/git-week02-ex2a
git switch main
git merge feature
git log --graph --oneline --all

# 시나리오 B: rebase
cd ~/git-week02-ex2b
git switch feature
git rebase main
git log --graph --oneline --all
```

**비교 표 정답**:

| 항목 | merge | rebase |
|------|-------|--------|
| 머지 커밋 존재 여부 | 있음 (Merge commit) | 없음 |
| feature 커밋의 부모 | 분기된 공통 조상 | main의 최신 커밋 |
| 히스토리 모양 | 분기(비선형) | 직선(선형) |
| 원래 커밋 해시 보존 | 보존됨 | 새 해시 생성 |

**풀이 해설**: merge는 히스토리를 있는 그대로 보존하고 머지 커밋으로 통합 이력을 남긴다. rebase는 히스토리를 선형으로 만들어 `git bisect`나 `git log` 가독성이 좋아진다. 팀 정책에 따라 선택하되, 이미 push된 브랜치에는 rebase를 사용하지 않는다.
</details>

### 이 과제에서 실수하기 쉬운 것

- rebase 후 `feature` 브랜치가 `main`보다 앞서 있는 상태를 "merge가 된 것"으로 착각하는 경우 — rebase는 재배치만 하며, main에 반영하려면 fast-forward merge가 추가로 필요하다
- `git rebase main`을 main 브랜치에 있는 상태로 실행하는 경우 — rebase는 "작업 브랜치"에서 실행한다

---

## 과제 3: rebase로 main 따라잡기 ★★

- **학습 목표**: `git rebase <base-branch>`로 feature 브랜치를 최신 main 기준으로 재배치하고, 충돌 발생 시 해결 후 `--continue`로 완료한다
- **핵심 명령어**: `git rebase main`, 충돌 해결, `git rebase --continue`, `git rebase --abort`
- **예상 소요**: 35분

### 시나리오

당신은 `feature/payment` 브랜치에서 결제 기능을 개발 중입니다. 개발하는 동안 팀원이 `main`에 3개의 커밋을 push했습니다. PR을 올리기 전에 `main`의 최신 변경을 feature 브랜치에 반영해야 합니다. 팀 정책은 "PR 전 반드시 rebase로 main을 따라잡을 것"입니다.

### 사전 환경 세팅

```bash
mkdir ~/git-week02-ex3 && cd ~/git-week02-ex3
git init && git config user.email "learner@example.com" && git config user.name "Learner"

# 공통 기반 커밋
cat > payment.txt << 'EOF'
payment_method=card
currency=KRW
EOF
git add . && git commit -m "chore: 결제 모듈 초기화"

# feature/payment 브랜치 — 결제 기능 작업 중
git switch -c feature/payment
echo "card_limit=500000" >> payment.txt
git add . && git commit -m "feat(payment): 카드 한도 설정 추가"
echo "installment=true" >> payment.txt
git add . && git commit -m "feat(payment): 할부 기능 추가"

# 그 동안 main에 팀원 커밋 3개 추가
git switch main
echo "# main update 1" >> README.md 2>/dev/null || echo "# main update 1" > README.md
git add . && git commit -m "fix(api): 결제 API 응답 코드 수정"
echo "timeout=30" >> payment.txt   # 충돌 유발: payment.txt 수정
git add . && git commit -m "chore(payment): 결제 타임아웃 설정 추가"
echo "# main update 3" >> README.md
git add . && git commit -m "docs: API 문서 업데이트"
```

### 과제

1. `feature/payment` 브랜치로 전환한다
2. `git log --oneline main` 으로 main의 최신 커밋을 확인한다
3. `git rebase main`을 실행한다 — 충돌이 발생할 것이다
4. 충돌 파일(`payment.txt`)을 열어 올바른 내용으로 해결한다 (두 내용 모두 보존)
5. `git add payment.txt`로 해결 완료를 표시한다
6. `git rebase --continue`로 rebase를 계속 진행한다
7. `git log --graph --oneline --all`로 최종 히스토리를 확인한다

### 예상 결과

```
# rebase 완료 후 히스토리 (직선 구조)
* b1c2d3e (HEAD -> feature/payment) feat(payment): 할부 기능 추가
* a1b2c3d feat(payment): 카드 한도 설정 추가
* z1y2x3w (main) docs: API 문서 업데이트
* w1v2u3t chore(payment): 결제 타임아웃 설정 추가
* v1u2t3s fix(api): 결제 API 응답 코드 수정
* k1l2m3n chore: 결제 모듈 초기화
```

### 힌트

<details>
<summary>힌트 1: rebase 도중 충돌 처리 흐름</summary>

rebase는 커밋을 하나씩 재적용한다. 충돌이 발생하면 멈추고 기다린다.
처리 순서: 충돌 해결 → `git add` → `git rebase --continue`
이 과정이 커밋 수만큼 반복될 수 있다.
</details>

<details>
<summary>힌트 2: rebase 도중 포기하고 싶을 때</summary>

`git rebase --abort`를 실행하면 rebase를 완전히 취소하고 rebase 시작 전 상태로 돌아간다. 언제든 안전하게 탈출할 수 있다.
</details>

### 모범 답안

<details>
<summary>풀이 보기</summary>

```bash
git switch feature/payment

# main 상태 확인
git log --oneline main

# rebase 시작
git rebase main
# CONFLICT (content): Merge conflict in payment.txt

# 충돌 확인
git status
# 충돌 내용 (payment.txt):
# <<<<<<< HEAD (main의 변경: timeout=30)
# timeout=30
# =======
# card_limit=500000
# installment=true
# >>>>>>> feat(payment): 카드 한도 설정 추가

# payment.txt 편집: 두 내용을 모두 보존
# payment_method=card
# currency=KRW
# timeout=30
# card_limit=500000

git add payment.txt
git rebase --continue
# 에디터가 열리면 커밋 메시지 확인 후 저장·종료

# 최종 히스토리 확인
git log --graph --oneline --all
```

**풀이 해설**: rebase는 커밋을 하나씩 재적용하므로 충돌도 커밋 단위로 발생한다. 첫 번째 커밋(`card_limit=500000`)을 main 위에 올릴 때 충돌이 생긴다. 해결 후 `--continue`를 실행하면 두 번째 커밋이 이어서 처리된다. 충돌이 없으면 자동으로 완료된다.
</details>

### 이 과제에서 실수하기 쉬운 것

- 충돌 해결 후 `git commit`을 실행하는 경우 — rebase 중에는 `git commit`이 아닌 `git rebase --continue`를 사용한다
- `git rebase --continue` 실행 전 `git add`를 빠뜨리는 경우
- rebase 완료 후 `git push`를 그냥 실행해 거부당하는 경우 — 이미 push된 feature 브랜치는 rebase 후 `git push --force-with-lease`가 필요하다 (Week 4에서 다룸)

---

## 과제 4: interactive rebase 히스토리 정리 ★★★

- **학습 목표**: `rebase -i`로 WIP 커밋들을 의미 있는 커밋으로 squash, reword, drop 처리해 PR용 히스토리를 만든다
- **핵심 명령어**: `git rebase -i HEAD~N`, `squash`, `fixup`, `reword`, `drop`
- **예상 소요**: 40분

### 시나리오

당신은 `feature/search` 브랜치에서 검색 기능을 개발하면서 WIP 커밋을 남발했습니다. PR을 올리기 전에 코드 리뷰어를 위해 히스토리를 정리해야 합니다. 7개의 지저분한 커밋을 의미 있는 2개로 정리하세요.

### 사전 환경 세팅

```bash
mkdir ~/git-week02-ex4 && cd ~/git-week02-ex4
git init && git config user.email "learner@example.com" && git config user.name "Learner"

echo "# Search App" > README.md
git add . && git commit -m "chore: 초기화"

git switch -c feature/search

echo "search_input" > search.txt && git add . && git commit -m "WIP"
echo "search_logic" >> search.txt && git add . && git commit -m "WIP 2"
echo "search_results" >> search.txt && git add . && git commit -m "asdfasdf"
echo "# search done" >> search.txt && git add . && git commit -m "tmp"
echo "search_ui" > ui.txt && git add . && git commit -m "WIP UI"
echo "search_button" >> ui.txt && git add . && git commit -m "button"
echo "# ui done" >> ui.txt && git add . && git commit -m "done"
```

### 과제

`git rebase -i HEAD~7`을 실행해 7개 커밋을 아래와 같이 2개로 정리한다:

| 목표 커밋 | 포함할 원본 커밋 | 처리 방법 |
|----------|----------------|---------|
| `feat(search): 검색 로직 및 결과 표시 구현` | WIP, WIP 2, asdfasdf, tmp | 첫 번째를 reword + 나머지를 squash 또는 fixup |
| `feat(search): 검색 UI 구현` | WIP UI, button, done | 첫 번째를 reword + 나머지를 fixup |

### rebase -i 에디터 안내

```
# 에디터에서 보이는 내용 (순서: 오래된 것부터)
pick abc1234 WIP
pick def5678 WIP 2
pick ghi9012 asdfasdf
pick jkl3456 tmp
pick mno7890 WIP UI
pick pqr1234 button
pick stu5678 done

# 명령어 설명:
# pick   = 커밋 그대로 유지
# reword = 커밋 메시지 수정 (내용은 유지)
# squash = 이전 커밋과 합치기 (메시지 편집 가능)
# fixup  = 이전 커밋과 합치기 (메시지 버림)
# drop   = 커밋 삭제
```

### 예상 결과

```
# git log --oneline 결과
b1c2d3e (HEAD -> feature/search) feat(search): 검색 UI 구현
a1b2c3d feat(search): 검색 로직 및 결과 표시 구현
k1l2m3n (main) chore: 초기화
```

### 힌트

<details>
<summary>힌트 1: 에디터에서 수정하는 방법</summary>

에디터(기본: vim)가 열리면:
- `i`를 눌러 편집 모드 진입
- `pick`을 `reword`, `squash`, `fixup` 등으로 변경
- `Esc` → `:wq` → Enter로 저장·종료
- nano를 선호하면: `git config core.editor nano`
</details>

<details>
<summary>힌트 2: squash vs fixup 차이</summary>

`squash`: 이전 커밋과 합치면서 커밋 메시지를 편집하는 에디터가 열린다
`fixup`: 이전 커밋과 합치면서 해당 커밋의 메시지는 버린다 (빠른 정리에 적합)
</details>

### 모범 답안

<details>
<summary>풀이 보기</summary>

```bash
git rebase -i HEAD~7

# 에디터에서 아래와 같이 수정:
# reword abc1234 WIP          ← 메시지를 "feat(search): 검색 로직 및 결과 표시 구현"으로 변경
# fixup  def5678 WIP 2        ← 첫 번째에 합침
# fixup  ghi9012 asdfasdf     ← 첫 번째에 합침
# fixup  jkl3456 tmp          ← 첫 번째에 합침
# reword mno7890 WIP UI       ← 메시지를 "feat(search): 검색 UI 구현"으로 변경
# fixup  pqr1234 button       ← 두 번째에 합침
# fixup  stu5678 done         ← 두 번째에 합침

# 저장 후 reword로 표시한 커밋마다 메시지 편집 에디터가 열린다
# 원하는 메시지로 수정 후 저장·종료

git log --oneline
```

**풀이 해설**: `reword`는 커밋 내용은 유지하면서 메시지만 바꾼다. `fixup`은 커밋 내용을 이전 커밋에 합치면서 해당 커밋 메시지를 버린다. PR 전 히스토리 정리에는 `fixup`이 가장 빠르다. `squash`는 합친 메시지를 편집하고 싶을 때 사용한다.
</details>

### 이 과제에서 실수하기 쉬운 것

- `HEAD~7` 숫자를 잘못 세는 경우 — `git log --oneline | head -10`으로 커밋 수를 먼저 확인
- 에디터에서 저장하지 않고 종료해 rebase가 취소되는 경우
- rebase 완료 후 이미 push된 브랜치에 `git push`가 거부되는 경우 — `git push --force-with-lease`가 필요하다 (일반 force push보다 안전)

---

## 과제 5: rebase 실수 복구 ★★★

- **학습 목표**: rebase 중 실수했을 때 `--abort`로 취소하고, `git reflog`로 이전 상태를 찾아 `reset --hard`로 복구한다
- **핵심 명령어**: `git rebase --abort`, `git reflog`, `git reset --hard`
- **예상 소요**: 30분

### 시나리오

`feature/dashboard` 브랜치를 main 기준으로 rebase하던 중 충돌을 잘못 해결했습니다. 이미 몇 단계가 진행됐지만 이상한 상태입니다. 두 가지 복구 방법을 모두 연습합니다: (1) `--abort`로 rebase 전 상태로 돌아가기, (2) `reflog`로 특정 시점으로 복구하기.

### 사전 환경 세팅

```bash
mkdir ~/git-week02-ex5 && cd ~/git-week02-ex5
git init && git config user.email "learner@example.com" && git config user.name "Learner"

echo "version=1.0" > config.txt && git add . && git commit -m "chore: 초기화"

git switch -c feature/dashboard
echo "dashboard=true" >> config.txt && git add . && git commit -m "feat: 대시보드 활성화"
echo "widget=chart" >> config.txt && git add . && git commit -m "feat: 차트 위젯 추가"
echo "widget=table" >> config.txt && git add . && git commit -m "feat: 테이블 위젯 추가"

git switch main
echo "version=1.1" > config.txt && git add . && git commit -m "fix: 버전 1.1 업데이트"
```

### 과제

**파트 A: --abort로 안전하게 취소**

1. `feature/dashboard`에서 `git rebase main`을 실행한다 (충돌 발생)
2. 충돌을 **의도적으로 잘못 해결**한다 (예: 파일 내용을 전부 지워버린다)
3. `git add`로 해결 완료를 표시한다
4. `git rebase --continue`를 실행한다
5. 이상하다고 판단하고 `git rebase --abort`를 실행한다
6. `git log --oneline`으로 rebase 전 상태로 돌아왔는지 확인한다

**파트 B: reflog로 복구**

1. 파트 A 이후 정상적으로 rebase를 다시 완료한다
2. 완료 후 "rebase 전으로 돌아가고 싶다"는 상황을 가정한다
3. `git reflog`를 실행해 "rebase 시작 전 마지막 커밋"의 해시를 찾는다
4. `git reset --hard <해시>`로 rebase 전 상태로 복구한다

### 예상 결과

```bash
# reflog 출력 예시 (일부)
b1c2d3e (HEAD -> feature/dashboard) HEAD@{0}: rebase (finish): returning to refs/heads/feature/dashboard
...
f7e8d9c HEAD@{6}: commit: feat: 테이블 위젯 추가  ← rebase 전 마지막 커밋
...

# reset 후
git log --oneline
# f7e8d9c (HEAD -> feature/dashboard) feat: 테이블 위젯 추가
# e5d6c7b feat: 차트 위젯 추가
# ...
```

### 힌트

<details>
<summary>힌트 1: reflog 읽는 법</summary>

`git reflog`는 HEAD가 이동한 모든 이력을 역순으로 보여준다. 각 줄의 형식은:
`<해시> HEAD@{N}: <동작>: <설명>`
"rebase (start)" 직전의 항목이 rebase 전 마지막 상태다.
</details>

<details>
<summary>힌트 2: ORIG_HEAD 활용</summary>

`git reset --hard ORIG_HEAD`를 사용하면 reflog를 뒤지지 않아도 된다. Git은 위험한 작업(rebase, merge, reset) 전 상태를 `ORIG_HEAD`에 자동 저장한다. 단, 한 번 더 위험한 작업을 하면 덮어쓰인다.
</details>

### 모범 답안

<details>
<summary>풀이 보기</summary>

```bash
# 파트 A
git switch feature/dashboard
git rebase main
# 충돌 발생

# 의도적으로 잘못 해결 (파일 내용 삭제)
echo "" > config.txt
git add config.txt
git rebase --continue
# 이상한 상태 감지

git rebase --abort
# Successfully rebased and updated refs/heads/feature/dashboard 가 아닌
# HEAD is now at <원래 해시>가 출력됨

git log --oneline  # rebase 전 커밋 3개가 그대로 있어야 함

# 파트 B
git rebase main  # 이번엔 정상적으로 해결 후 완료

git reflog
# 출력에서 "rebase (start)" 이전 줄의 해시를 찾는다
# 예: f7e8d9c HEAD@{5}: commit: feat: 테이블 위젯 추가

git reset --hard f7e8d9c
# 또는 간단하게:
git reset --hard ORIG_HEAD  # rebase 직후라면 ORIG_HEAD가 남아 있음

git log --oneline  # 원래 feature 커밋 3개 복원 확인
```

**풀이 해설**: `--abort`는 rebase 진행 중 언제든 사용할 수 있는 "탈출구"다. 반면 rebase를 이미 완료(finish)한 뒤 되돌리려면 `reflog`나 `ORIG_HEAD`를 사용한다. `ORIG_HEAD`는 마지막 "위험한 작업" 이전 상태를 가리키므로, 다른 rebase나 reset을 하기 전에 빨리 활용해야 한다.
</details>

### 이 과제에서 실수하기 쉬운 것

- `--abort` 대신 `git rebase --continue`를 계속 실행해 잘못된 상태를 굳히는 경우
- rebase 완료 후 시간이 지나 다른 작업을 하면 `ORIG_HEAD`가 덮어쓰이는 경우 — reflog를 사용해야 한다
- `git reset --hard`는 워킹 디렉토리 변경사항을 모두 삭제한다 — 실행 전 반드시 stash하거나 커밋해 두어야 한다

---

## 주간 미니 프로젝트: 팀원 PR과 내 작업이 충돌하는 상황 ★★★

- **학습 목표**: main 업데이트 → rebase → 충돌 해결 → 깔끔한 히스토리로 PR 준비까지 Week 2 전체 흐름을 통합한다
- **예상 소요**: 60분

### 시나리오

당신은 `feature/notification` 브랜치에서 알림 기능을 개발 중입니다. 그사이 팀원이 `main`에 3개의 커밋을 push했고, 그 중 하나가 당신의 작업 파일과 충돌합니다. PR을 올리기 전에 main을 따라잡고 WIP 커밋도 정리해야 합니다.

### 사전 환경 세팅

```bash
mkdir ~/git-week02-project && cd ~/git-week02-project
git init && git config user.email "learner@example.com" && git config user.name "Learner"

cat > notification.txt << 'EOF'
type=email
retry=3
EOF
git add . && git commit -m "chore: 알림 모듈 초기화"

git switch -c feature/notification
echo "WIP email" >> notification.txt && git add . && git commit -m "WIP"
echo "template=basic" >> notification.txt && git add . && git commit -m "WIP template"
echo "# email done" >> notification.txt && git add . && git commit -m "tmp commit"
echo "push=true" >> notification.txt && git add . && git commit -m "WIP push noti"
echo "# push done" >> notification.txt && git add . && git commit -m "done"

git switch main
echo "retry=5" > notification.txt  # 충돌 유발
echo "timeout=10" >> notification.txt
git add . && git commit -m "fix(notification): 재시도 횟수 5로 상향"
echo "# v2" >> README.md 2>/dev/null || echo "# v2" > README.md
git add . && git commit -m "docs: README 업데이트"
echo "log=true" >> notification.txt
git add . && git commit -m "feat(notification): 알림 로그 활성화"
```

### 과제

1. `feature/notification` 브랜치로 전환하고 `git log --oneline`으로 현재 커밋 5개를 확인한다
2. `git rebase main`으로 main을 따라잡는다 (충돌 해결 포함)
3. rebase 완료 후 `git log --oneline`으로 히스토리를 확인한다
4. `git rebase -i HEAD~5`로 5개 WIP 커밋을 2개의 의미 있는 커밋으로 정리한다:
   - `feat(notification): 이메일 알림 구현`
   - `feat(notification): 푸시 알림 구현`
5. 최종 `git log --oneline`을 기록한다
6. 아래 회고 질문에 답한다:

```
[주간 회고 질문]
1. rebase 중 충돌이 발생했을 때와 merge 중 충돌이 발생했을 때의 처리 방식 차이는?
2. interactive rebase를 PR 전에 하는 이유는 무엇인가?
3. 이미 push된 feature 브랜치를 rebase하면 어떤 문제가 생기는가?
```

### 메타인지 체크포인트 (Week 2)

- [ ] rebase를 이미 push된 브랜치에 하면 왜 위험한가 설명할 수 있는가?
- [ ] 충돌 마커 3개(`<<<<<<<`, `=======`, `>>>>>>>`)가 각각 무엇을 의미하는가?
- [ ] interactive rebase를 왜 PR 전에 하는가?
