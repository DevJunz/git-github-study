# 🐙 Git & GitHub 완전 정복 커리큘럼

`add` 같은 기초부터 `rebase`, `cherry-pick` 같은 고급 명령어까지 **이론 → 실습 → 체크리스트 → 스크린샷**으로 빠짐없이 익히는 자기주도 학습 저장소입니다.

> 학습자: devjunsday@gmail.com · 시작일: 2026-06-19

---

## 📚 이 저장소의 사용법

각 모듈 폴더는 동일한 구조를 가집니다.

```
NN_모듈명/
├── 이론.md          # 개념 설명 + 명령어 레퍼런스 + 그림 설명
├── 실습.md          # 따라 하는 실습 + 단계별 체크박스
└── screenshots/     # 각 실습 단계 스크린샷 저장 (캡처 후 여기에 보관)
```

**학습 루프 (모듈마다 반복):**
1. `이론.md`를 읽고 개념을 이해한다.
2. `실습.md`를 직접 손으로 따라 친다. (복붙 금지, 손으로 타이핑)
3. 각 실습 단계 결과를 스크린샷으로 찍어 `screenshots/`에 저장한다.
4. 실습 파일의 체크박스 `[ ]` → `[x]`로 바꾼다.
5. 아래 [전체 진행 체크리스트](#-전체-진행-체크리스트)도 갱신한다.
6. 막히면 `12_고급` 모듈의 reflog로 복구하며 두려움 없이 실험한다.

> 💡 **스크린샷 팁:** Windows에서는 `Win + Shift + S`로 영역 캡처 후, 파일명을 `01-1_git-init.png`처럼 `단계번호_설명.png` 규칙으로 저장하세요.

---

## 🗺️ 커리큘럼 로드맵

| 단계 | 모듈 | 핵심 명령어 | 난이도 |
|---|---|---|---|
| 🟢 기초 | [00. 환경설정과 기본개념](./00_환경설정과_기본개념/) | `config` `init` `clone` | ★ |
| 🟢 기초 | [01. add · commit · log](./01_기초_add_commit_log/) | `add` `commit` `status` `log` `diff` | ★ |
| 🟢 기초 | [02. 파일관리](./02_파일관리_gitignore_rm_mv/) | `.gitignore` `rm` `mv` | ★ |
| 🟡 중급 | [03. 브랜치 · 머지](./03_브랜치_branch_merge/) | `branch` `switch` `merge` | ★★ |
| 🟡 중급 | [04. 원격 저장소](./04_원격저장소_remote_push_pull/) | `remote` `push` `pull` `fetch` | ★★ |
| 🟡 중급 | [05. 되돌리기](./05_되돌리기_reset_revert_restore/) | `reset` `revert` `restore` | ★★ |
| 🟡 중급 | [06. stash](./06_임시저장_stash/) | `stash` | ★★ |
| 🟡 중급 | [07. tag](./07_태그_tag/) | `tag` | ★★ |
| 🔴 고급 | [08. rebase](./08_rebase/) | `rebase` `rebase -i` | ★★★ |
| 🔴 고급 | [09. cherry-pick](./09_cherry-pick/) | `cherry-pick` | ★★★ |
| 🔴 고급 | [10. 충돌 해결](./10_충돌해결_conflict/) | `merge`/`rebase` 충돌 | ★★★ |
| 🔴 고급 | [11. 협업 PR 워크플로우](./11_협업_PR_워크플로우/) | `fork` `PR` `issue` | ★★★ |
| ⚫ 마스터 | [12. 고급 도구](./12_고급_reflog_bisect_blame_worktree/) | `reflog` `bisect` `blame` `worktree` | ★★★★ |

---

## ✅ 전체 진행 체크리스트

진행하면서 `[ ]`를 `[x]`로 바꾸세요. (자세한 세부 체크리스트는 각 모듈의 `실습.md`에 있습니다.)

### 🟢 기초
- [ ] **00** Git 설치 확인 · 전역 사용자 설정 완료
- [ ] **00** 저장소 생성(`init`)과 복제(`clone`) 차이 이해
- [ ] **01** `add` → `commit` 기본 흐름 체득 (3개 이상 커밋)
- [ ] **01** `git log`, `git diff`로 변경 이력 읽기
- [ ] **02** `.gitignore`로 추적 제외 설정
- [ ] **02** `git rm`, `git mv`로 추적된 파일 관리

### 🟡 중급
- [ ] **03** 브랜치 생성·전환·삭제
- [ ] **03** Fast-forward 머지와 3-way 머지 차이 체험
- [ ] **04** GitHub 원격 저장소 연결 및 `push`
- [ ] **04** `fetch`와 `pull`의 차이 이해
- [ ] **05** `reset`의 `--soft`/`--mixed`/`--hard` 구분
- [ ] **05** `revert`로 안전하게 되돌리기
- [ ] **06** `stash`로 작업 임시 저장·복원
- [ ] **07** Lightweight vs Annotated 태그 생성·푸시

### 🔴 고급
- [ ] **08** `rebase`로 커밋 히스토리 정리
- [ ] **08** `rebase -i`로 squash / reword / drop
- [ ] **09** `cherry-pick`으로 특정 커밋만 가져오기
- [ ] **10** 머지 충돌 직접 해결
- [ ] **10** rebase 충돌 해결 및 `--continue`/`--abort`
- [ ] **11** Fork → 브랜치 → PR → 리뷰 → 머지 전체 흐름

### ⚫ 마스터
- [ ] **12** `reflog`로 잃어버린 커밋 복구
- [ ] **12** `bisect`로 버그 도입 커밋 찾기
- [ ] **12** `blame`으로 코드 작성자 추적
- [ ] **12** `worktree`로 동시 작업

---

## 🧠 핵심 멘탈 모델 (계속 떠올릴 것)

Git의 4가지 영역을 항상 머릿속에 그리세요.

```
[작업 디렉터리]   --git add-->   [스테이징(Index)]   --git commit-->   [로컬 저장소]   --git push-->   [원격(GitHub)]
 Working Dir                      Staging Area                         Local Repo                       Remote
     ^                                                                     |
     |------------------------- git checkout / restore --------------------|
```

- **작업 디렉터리(Working Directory):** 실제 파일을 편집하는 곳
- **스테이징(Staging Area / Index):** 다음 커밋에 포함할 변경을 모아두는 대기실
- **로컬 저장소(Local Repository):** 커밋이 영구 기록되는 `.git` 내부
- **원격 저장소(Remote):** GitHub 등 공유 서버

---

## 📎 빠른 참조 (치트시트)

```bash
# 상태 확인 3종 세트 (수시로 실행하는 습관)
git status            # 현재 상태
git log --oneline --graph --all   # 히스토리 시각화
git diff              # 변경 내용

# 되돌리기 의사결정
#  - 아직 커밋 안 함 / 스테이징만 취소  → git restore --staged <file>
#  - 작업 디렉터리 변경 버리기         → git restore <file>
#  - 마지막 커밋 메시지만 수정         → git commit --amend
#  - 이미 공유한 커밋 되돌리기(안전)    → git revert <commit>
#  - 로컬에서만 히스토리 이동(주의)     → git reset --hard <commit>
```

> ⚠️ **황금률:** 이미 `push`해서 남과 공유한 히스토리는 `reset`/`rebase`로 바꾸지 말고 `revert`로 되돌리세요.

---

## 🛟 안전망: 무엇을 해도 복구할 수 있다

이 저장소는 **실험용**입니다. 명령어가 무섭게 느껴져도 괜찮습니다.
대부분의 "사고"는 `git reflog`로 복구할 수 있습니다. (→ [12번 모듈](./12_고급_reflog_bisect_blame_worktree/))

겁내지 말고 부수면서 배우세요. 🚀
