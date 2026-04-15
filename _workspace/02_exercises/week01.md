# Week 1 — 브랜치 전략과 협업 워크플로우 실습

> 학습 목표: 팀 브랜치 전략을 구분하고, PR 기반 협업 워크플로우를 처음부터 끝까지 혼자 수행할 수 있다.

---

## 과제 1: Git Flow 구조 세팅 ★

- **학습 목표**: `main`, `develop`, `feature` 브랜치 역할을 이해하고 실제 저장소에 Git Flow 구조를 직접 만든다
- **핵심 명령어**: `git branch`, `git switch -c`, `git merge`, `git log --graph --oneline --all`
- **예상 소요**: 20분

### 시나리오

당신은 5인 스타트업 팀의 신입 개발자입니다. 팀 리드가 "우리는 Git Flow를 씁니다. 새 저장소를 만들고 브랜치 구조를 세팅해 주세요"라고 요청했습니다. `main`, `develop`, `feature/user-login` 브랜치를 만들고 각 브랜치에 커밋을 추가한 뒤 전체 구조를 확인합니다.

### 사전 환경 세팅

```bash
# 새 실습 디렉토리 생성
mkdir ~/git-week01-ex1 && cd ~/git-week01-ex1
git init
git config user.email "learner@example.com"
git config user.name "Learner"

# main 브랜치 초기 커밋
echo "# My Project" > README.md
git add README.md
git commit -m "chore: 프로젝트 초기화"
```

### 과제

1. `main`에서 `develop` 브랜치를 생성하고 `develop`으로 전환한다
2. `develop`에서 `CHANGELOG.md` 파일을 만들고 "## Unreleased" 한 줄을 추가한 뒤 커밋한다
3. `develop`에서 `feature/user-login` 브랜치를 생성하고 전환한다
4. `login.txt` 파일에 "로그인 기능 구현 중" 한 줄을 추가하고 커밋한다
5. `feature/user-login`을 `develop`에 머지한다
6. `git log --graph --oneline --all`로 전체 브랜치 구조를 확인한다

### 예상 결과

```
*   a1b2c3d (HEAD -> develop) Merge branch 'feature/user-login' into develop
|\
| * e4f5g6h (feature/user-login) feat(auth): 로그인 기능 구현 중
* | 7h8i9j0 chore: CHANGELOG 초기화
|/
* k1l2m3n (main) chore: 프로젝트 초기화
```

### 힌트

<details>
<summary>힌트 1: 브랜치 생성과 전환을 한 번에</summary>

`git switch -c 브랜치명`을 사용하면 브랜치 생성과 전환을 동시에 처리할 수 있다.
`git checkout -b 브랜치명`도 동일하게 동작한다.
</details>

<details>
<summary>힌트 2: 머지 시 현재 브랜치 확인</summary>

머지는 "결과를 받을 브랜치"에 있을 때 실행한다.
`feature/user-login`을 `develop`에 넣으려면 먼저 `git switch develop`으로 이동한 뒤 `git merge feature/user-login`을 실행한다.
</details>

### 모범 답안

<details>
<summary>풀이 보기</summary>

```bash
# develop 브랜치 생성 및 전환
git switch -c develop

# CHANGELOG 추가 커밋
echo "## Unreleased" > CHANGELOG.md
git add CHANGELOG.md
git commit -m "chore: CHANGELOG 초기화"

# feature 브랜치 생성 (develop 기준)
git switch -c feature/user-login

# 기능 파일 추가 커밋
echo "로그인 기능 구현 중" > login.txt
git add login.txt
git commit -m "feat(auth): 로그인 기능 구현 중"

# develop으로 돌아와서 머지
git switch develop
git merge feature/user-login

# 구조 확인
git log --graph --oneline --all
```

**풀이 해설**: Git Flow에서 `feature` 브랜치는 반드시 `develop`에서 분기하고, 작업 완료 후 `develop`으로 머지한다. `main`은 릴리즈 완료된 코드만 담는다. `--all` 옵션을 붙여야 삭제되지 않은 다른 브랜치 커밋도 함께 보인다.
</details>

### 이 과제에서 실수하기 쉬운 것

- `main`에서 직접 `feature` 브랜치를 만들어 `main`에 머지하는 실수 — Git Flow에서 feature는 `develop` 기준으로 분기한다
- `git log --graph` 없이 `git log`만 실행해서 브랜치 구조가 보이지 않는다고 혼동하는 경우
- 머지할 때 `feature` 브랜치에 있는 상태로 `git merge develop`을 실행해 반대로 머지하는 실수

---

## 과제 2: 커밋 메시지 컨벤션 교정 ★

- **학습 목표**: Conventional Commits 규칙을 이해하고 나쁜 커밋 메시지를 올바르게 재작성한다
- **핵심 명령어**: `git commit --amend`, `git log --oneline`
- **예상 소요**: 25분

### 시나리오

팀에 합류한 첫날, 코드 리뷰어가 당신의 PR에 다음 코멘트를 달았습니다: "커밋 메시지가 팀 컨벤션을 따르지 않습니다. 머지 전에 수정 부탁드립니다." 아래 10개의 나쁜 커밋 메시지를 Conventional Commits 형식으로 재작성하세요.

### 교정 대상 커밋 메시지

| # | 원본 (나쁜 예) | 컨벤션 유형 |
|---|--------------|------------|
| 1 | `login fix` | fix |
| 2 | `add signup page` | feat |
| 3 | `update readme` | docs |
| 4 | `clean up code` | refactor |
| 5 | `test` | test |
| 6 | `ㅎㅎ 됐다` | fix 또는 feat |
| 7 | `WIP` | (별도 커밋 불필요 — squash 대상) |
| 8 | `fix bug` | fix |
| 9 | `npm packages update` | chore |
| 10 | `deploy` | chore 또는 ci |

### Conventional Commits 규칙 요약

```
<type>(<scope>): <한 줄 설명>

type 목록:
  feat     — 새 기능 추가
  fix      — 버그 수정
  docs     — 문서만 변경
  style    — 코드 포맷, 세미콜론 등 (기능 변경 없음)
  refactor — 리팩터링 (기능 변경 없음, 버그 수정도 아님)
  test     — 테스트 추가 또는 수정
  chore    — 빌드, 패키지 관리, CI 등 기타 작업
  ci       — CI/CD 설정 변경

scope: 영향받는 모듈/기능 영역 (선택사항). 예: auth, api, ui
설명: 명령형 현재 시제, 소문자 시작, 마침표 없음
```

### 과제

아래 10개 메시지를 Conventional Commits 형식으로 재작성하세요. 정답이 하나가 아닌 항목은 당신의 판단으로 scope와 설명을 구체화하세요.

```
1. ____________________________________________________
2. ____________________________________________________
3. ____________________________________________________
4. ____________________________________________________
5. ____________________________________________________
6. ____________________________________________________
7. ____________________________________________________  (또는 squash 처리 — 이유 설명)
8. ____________________________________________________
9. ____________________________________________________
10. ___________________________________________________
```

### 힌트

<details>
<summary>힌트 1: type 선택 기준</summary>

"사용자에게 새로운 기능이 보이는가?" → `feat`
"기존에 있던 잘못된 동작이 고쳐지는가?" → `fix`
"코드 동작은 같은데 내부 구조를 바꾸는가?" → `refactor`
</details>

<details>
<summary>힌트 2: 좋은 설명 작성법</summary>

설명은 "무엇을 했다"가 아니라 "무엇이 달라지는가"를 적는다.
나쁜 예: `"fix login bug"`
좋은 예: `"fix(auth): 로그인 토큰 만료 시 무한 리다이렉트 수정"`
</details>

### 모범 답안

<details>
<summary>풀이 보기</summary>

```
1. fix(auth): 로그인 토큰 만료 처리 누락 수정
2. feat(auth): 회원가입 페이지 추가
3. docs: README에 설치 방법 업데이트
4. refactor(auth): 로그인 유효성 검사 로직 분리
5. test(auth): 로그인 실패 케이스 단위 테스트 추가
6. fix(ui): (원본이 모호하므로 실제 변경 내용을 넣어야 함) 예: fix(ui): 버튼 색상 누락 수정
7. (squash 대상 — WIP 커밋은 의미 있는 커밋으로 squash하거나 rebase -i로 drop)
8. fix(api): 사용자 목록 조회 시 500 에러 수정
9. chore(deps): 패키지 의존성 최신 버전으로 업데이트
10. ci: 프로덕션 배포 스크립트 추가
```

**풀이 해설**: scope는 해당 변경이 영향을 미치는 모듈을 적는다. 팀마다 scope 이름 규칙이 다를 수 있으므로 팀의 CONTRIBUTING.md를 따른다. `WIP` 커밋은 컨벤션으로 교정하는 것이 아니라 `rebase -i`로 의미 있는 커밋에 합쳐야 한다.
</details>

### 이 과제에서 실수하기 쉬운 것

- type과 scope를 반대로 쓰는 경우: `(auth)fix:` → 올바른 순서는 `fix(auth):`
- 설명 첫 글자를 대문자로 시작하거나 마침표를 붙이는 경우 (팀마다 다를 수 있으나 스펙 기본은 소문자, 마침표 없음)
- `WIP` 커밋을 컨벤션으로 교정하려고 하는 것 — WIP는 혼자 작업 중일 때만 존재해야 하며 PR 전에 squash로 정리한다

---

## 과제 3: PR 워크플로우 완주 ★★

- **학습 목표**: GitHub에서 feature 브랜치 push → PR 작성 → Squash and Merge → 브랜치 삭제까지 전 과정을 수행한다
- **핵심 명령어**: `git push --set-upstream origin`, `git branch -d`, GitHub PR UI
- **예상 소요**: 35분

### 시나리오

팀의 백로그에 "사용자 프로필 페이지 구현" 티켓이 할당됐습니다. feature 브랜치를 만들어 작업하고, 팀 PR 템플릿에 맞게 PR을 작성한 뒤 Squash and Merge로 `main`에 반영합니다.

### 사전 환경 세팅

```bash
# GitHub에 새 저장소를 만들고 주소를 메모해 두세요 (예: https://github.com/yourname/git-practice)
# 아래에서 YOUR_REPO_URL을 실제 저장소 URL로 교체하세요

mkdir ~/git-week01-ex3 && cd ~/git-week01-ex3
git init
git config user.email "learner@example.com"
git config user.name "Learner"
echo "# Git Practice" > README.md
git add README.md
git commit -m "chore: 저장소 초기화"
git remote add origin YOUR_REPO_URL
git push --set-upstream origin main
```

### 과제

1. `feature/user-profile` 브랜치를 생성하고 전환한다
2. `profile.md` 파일을 만들고 "# 사용자 프로필" 한 줄을 추가한다
3. Conventional Commits 형식으로 커밋한다 (3개 이상)
4. 원격 저장소에 push한다
5. GitHub UI에서 PR을 생성한다 — 아래 PR 템플릿을 채운다
6. PR을 **Squash and Merge**로 머지한다
7. 원격 feature 브랜치를 삭제하고, 로컬도 삭제한다

### PR 작성 템플릿

```markdown
## 변경 내용
<!-- 이 PR에서 무엇이 달라지는지 1~3줄로 설명 -->

## 변경 이유
<!-- 왜 이 작업이 필요한지 설명 -->

## 스크린샷 / 실행 결과
<!-- 있다면 첨부 -->

## 체크리스트
- [ ] 커밋 메시지가 Conventional Commits 규칙을 따른다
- [ ] 브랜치 이름이 `feature/`, `fix/`, `hotfix/` 규칙을 따른다
- [ ] 셀프 리뷰를 완료했다
```

### 예상 결과

```
# 머지 후 git log --oneline
a1b2c3d (HEAD -> main, origin/main) feat(profile): 사용자 프로필 페이지 구현 (#1)
k1l2m3n chore: 저장소 초기화
```

### 힌트

<details>
<summary>힌트 1: 원격 브랜치 push</summary>

처음 push할 때는 `git push --set-upstream origin feature/user-profile` 또는 짧게 `git push -u origin feature/user-profile`을 사용한다. 이후부터는 `git push`만으로 충분하다.
</details>

<details>
<summary>힌트 2: Squash and Merge 선택 위치</summary>

GitHub PR 페이지의 "Merge pull request" 버튼 오른쪽 화살표를 클릭하면 "Squash and merge" 옵션이 나타난다. Squash하면 feature 브랜치의 여러 커밋이 main에서 하나로 합쳐진다.
</details>

### 모범 답안

<details>
<summary>풀이 보기</summary>

```bash
# feature 브랜치 생성
git switch -c feature/user-profile

# 파일 작업 (커밋 3개)
echo "# 사용자 프로필" > profile.md
git add profile.md
git commit -m "feat(profile): 사용자 프로필 파일 추가"

echo "- 이름" >> profile.md
git add profile.md
git commit -m "feat(profile): 프로필 항목 이름 필드 추가"

echo "- 이메일" >> profile.md
git add profile.md
git commit -m "feat(profile): 프로필 항목 이메일 필드 추가"

# 원격 push
git push -u origin feature/user-profile

# GitHub에서 PR 생성 → Squash and Merge

# 로컬 main 동기화
git switch main
git pull origin main

# 로컬 feature 브랜치 삭제
git branch -d feature/user-profile

# 원격 브랜치 삭제 (GitHub UI에서 하거나 CLI로)
git push origin --delete feature/user-profile
```

**풀이 해설**: Squash and Merge는 feature 브랜치의 WIP 커밋들을 main 히스토리에서 깔끔하게 하나로 합친다. 팀에서 "main은 항상 릴리즈 단위 커밋"으로 관리할 때 선호한다. 머지 후에는 반드시 `git pull`로 로컬 main을 최신화한다.
</details>

### 이 과제에서 실수하기 쉬운 것

- Squash and Merge 후 로컬 `main`이 원격보다 뒤처진 상태에서 새 브랜치를 만드는 경우 — 항상 머지 후 `git pull` 먼저
- feature 브랜치를 원격에서 삭제하지 않아 저장소에 죽은 브랜치가 쌓이는 경우
- PR 제목을 자동 생성된 것 그대로 두는 경우 — Squash 머지의 커밋 메시지가 되므로 컨벤션에 맞게 직접 작성해야 한다

---

## 과제 4: commit-msg 훅 작성 ★★

- **학습 목표**: `.git/hooks/commit-msg` 셸 스크립트로 커밋 메시지 형식을 자동 검증한다
- **핵심 명령어**: `.git/hooks/commit-msg` 작성, `chmod +x`, `git commit`
- **예상 소요**: 30분

### 시나리오

팀 리드가 "매번 커밋 메시지를 수동으로 검토하기 어렵습니다. `feat:`, `fix:` 같은 접두사가 없으면 커밋 자체를 막아 주세요"라고 요청했습니다. Git 훅을 활용해 규칙 위반 커밋을 자동으로 차단하는 스크립트를 작성합니다.

### 사전 환경 세팅

```bash
mkdir ~/git-week01-ex4 && cd ~/git-week01-ex4
git init
git config user.email "learner@example.com"
git config user.name "Learner"
echo "# Hook Test" > README.md
git add README.md
git commit -m "chore: 초기화"  # 이 커밋은 훅 적용 전이므로 통과됨
```

### 과제

1. `.git/hooks/commit-msg` 파일을 생성한다
2. 아래 규칙을 검사하는 셸 스크립트를 작성한다:
   - 허용 접두사: `feat`, `fix`, `docs`, `style`, `refactor`, `test`, `chore`, `ci`
   - 형식: `<type>(<scope>): <설명>` 또는 `<type>: <설명>`
   - 위반 시 에러 메시지 출력 후 커밋 차단 (exit 1)
3. 스크립트에 실행 권한을 부여한다
4. 올바른 메시지로 커밋을 시도해 통과 확인
5. 잘못된 메시지(`"WIP"`, `"update"`)로 커밋을 시도해 차단 확인

### 예상 결과

```bash
# 올바른 커밋 — 통과
$ git commit -m "feat(auth): 로그인 기능 추가"
[main 1a2b3c4] feat(auth): 로그인 기능 추가

# 잘못된 커밋 — 차단
$ git commit -m "WIP"
[COMMIT-MSG HOOK] 커밋 메시지 형식이 잘못되었습니다.
올바른 형식: <type>(<scope>): <설명>  또는  <type>: <설명>
허용 타입: feat, fix, docs, style, refactor, test, chore, ci
입력된 메시지: WIP
```

### 힌트

<details>
<summary>힌트 1: commit-msg 훅의 동작 방식</summary>

`commit-msg` 훅은 커밋이 저장되기 직전에 실행된다. 훅 스크립트의 첫 번째 인수(`$1`)로 커밋 메시지가 담긴 임시 파일 경로가 전달된다. `cat "$1"`로 메시지를 읽을 수 있다.
</details>

<details>
<summary>힌트 2: 정규식 패턴</summary>

bash에서 정규식 검사는 `[[ "$msg" =~ 패턴 ]]`을 사용한다.
허용 타입들을 OR로 묶은 패턴 예시:
`^(feat|fix|docs|style|refactor|test|chore|ci)(\(.+\))?: .+`
</details>

### 모범 답안

<details>
<summary>풀이 보기</summary>

```bash
# .git/hooks/commit-msg 파일 내용
#!/bin/bash

COMMIT_MSG_FILE="$1"
COMMIT_MSG=$(cat "$COMMIT_MSG_FILE")

# Merge 커밋과 WIP 메시지는 별도 처리
if echo "$COMMIT_MSG" | grep -qE "^Merge "; then
  exit 0
fi

PATTERN="^(feat|fix|docs|style|refactor|test|chore|ci)(\(.+\))?: .+"

if ! echo "$COMMIT_MSG" | grep -qE "$PATTERN"; then
  echo ""
  echo "[COMMIT-MSG HOOK] 커밋 메시지 형식이 잘못되었습니다."
  echo "올바른 형식: <type>(<scope>): <설명>  또는  <type>: <설명>"
  echo "허용 타입: feat, fix, docs, style, refactor, test, chore, ci"
  echo "입력된 메시지: $COMMIT_MSG"
  echo ""
  exit 1
fi

exit 0
```

```bash
# 실행 권한 부여
chmod +x .git/hooks/commit-msg

# 테스트
echo "test" > test.txt
git add test.txt

git commit -m "feat(test): 훅 동작 확인"   # 통과
git commit -m "WIP"                         # 차단
```

**풀이 해설**: `commit-msg` 훅은 팀 전체 저장소가 아닌 로컬 `.git/hooks/`에 존재하므로 팀 공유가 안 된다. 팀 전체에 적용하려면 Week 1 Day 6에서 다루는 `husky`를 사용해 `package.json`에 훅을 추가하고 저장소에 커밋해야 한다.
</details>

### 이 과제에서 실수하기 쉬운 것

- `chmod +x`를 빠뜨려 훅이 실행되지 않는 경우 — 파일이 있어도 실행 권한이 없으면 Git이 무시한다
- Merge 커밋 ("Merge branch 'feature/...'") 을 패턴에서 제외하지 않아 머지 시 훅이 차단하는 경우
- `.git/hooks/`에 저장된 훅은 `git push`로 공유되지 않는다는 사실을 모르는 경우

---

## 주간 미니 프로젝트: 신규 기능 추가 — 처음부터 끝까지 ★★★

- **학습 목표**: Week 1의 모든 개념(브랜치 전략, 커밋 컨벤션, 훅, PR 워크플로우)을 하나의 흐름으로 통합 수행한다
- **예상 소요**: 60분

### 시나리오

당신은 팀의 오픈소스 프로젝트에 "다크 모드 지원" 기능을 추가하게 됐습니다. Git Flow를 따르고, 커밋 컨벤션 훅이 설정된 환경에서 feature 브랜치 작업 → 커밋 → PR → Squash Merge 전 과정을 완주합니다.

### 사전 환경 세팅

```bash
mkdir ~/git-week01-project && cd ~/git-week01-project
git init
git config user.email "learner@example.com"
git config user.name "Learner"

# 초기 구조
echo "# My App" > README.md
echo "light" > theme.txt
git add .
git commit -m "chore: 프로젝트 초기화"

# develop 브랜치
git switch -c develop
echo "## Unreleased" > CHANGELOG.md
git add CHANGELOG.md
git commit -m "chore: CHANGELOG 초기화"

# commit-msg 훅 설치 (과제 4 스크립트 재사용)
cat > .git/hooks/commit-msg << 'EOF'
#!/bin/bash
COMMIT_MSG=$(cat "$1")
if echo "$COMMIT_MSG" | grep -qE "^Merge "; then exit 0; fi
PATTERN="^(feat|fix|docs|style|refactor|test|chore|ci)(\(.+\))?: .+"
if ! echo "$COMMIT_MSG" | grep -qE "$PATTERN"; then
  echo "[HOOK] 컨벤션 위반: $COMMIT_MSG" && exit 1
fi
EOF
chmod +x .git/hooks/commit-msg
```

### 과제

1. `develop`에서 `feature/dark-mode` 브랜치를 생성한다
2. `theme.txt`를 수정하고 `dark-mode.md` 파일을 추가한다 (커밋 2~3개, 컨벤션 준수)
3. 잘못된 커밋 메시지로 커밋을 시도해 훅이 차단하는 것을 확인한다
4. `develop`에 Squash Merge한다 (로컬 머지로 시뮬레이션)
5. `git log --graph --oneline --all`로 최종 히스토리를 확인한다
6. 아래 질문에 직접 답변을 작성한다:

```
[주간 회고 질문]
1. Git Flow와 GitHub Flow 중 우리 팀(또는 가상의 팀)에 더 맞는 전략은 무엇인가? 이유는?
2. commit-msg 훅이 .git/hooks에 있으면 팀 공유가 안 된다. 어떻게 해결할 수 있는가?
3. Squash Merge의 장점과 단점을 각각 하나씩 적어라.
```

### 메타인지 체크포인트 (Week 1)

- [ ] 팀원에게 "우리 팀은 왜 이 브랜치 전략을 쓰나요?"라는 질문에 답할 수 있는가?
- [ ] PR 없이 main에 직접 push하면 안 되는 이유를 설명할 수 있는가?
- [ ] 커밋 메시지를 잘못 쓰면 팀에 어떤 문제가 생기는가?
