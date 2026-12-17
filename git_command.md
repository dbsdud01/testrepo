# Git 명령어 정리

## 1. 초기 설정

```bash
git config --global user.name "이름"
git config --global user.email "이메일"
git config --global init.defaultBranch main
git config --list                # 설정 확인
```

## 2. 저장소 만들기 / 가져오기

```bash
git init                         # 현재 폴더를 Git 저장소로 초기화
git clone <URL>                  # 원격 저장소 복제
git clone <URL> <폴더명>          # 원하는 폴더명으로 복제
```

## 3. 기본 작업 흐름

```bash
git status                       # 변경 상태 확인
git add <파일>                    # 특정 파일 스테이징
git add .                        # 전체 변경사항 스테이징
git commit -m "메시지"            # 커밋
git commit -am "메시지"           # 추적 중인 파일 add + commit
git commit --amend               # 직전 커밋 수정
```

## 4. 기록 확인

```bash
git log                          # 커밋 기록
git log --oneline --graph --all  # 한 줄 + 그래프로 보기
git diff                         # 작업 폴더 vs 스테이징 차이
git diff --staged                # 스테이징 vs 마지막 커밋 차이
git show <커밋ID>                 # 특정 커밋 내용 보기
```

## 5. 브랜치

```bash
git branch                       # 브랜치 목록
git branch <이름>                 # 브랜치 생성
git switch <이름>                 # 브랜치 이동 (= git checkout <이름>)
git switch -c <이름>              # 생성 + 이동 (= git checkout -b <이름>)
git merge <브랜치>                # 현재 브랜치에 병합
git branch -d <이름>              # 브랜치 삭제
git branch -D <이름>              # 강제 삭제
```

## 6. 원격 저장소

```bash
git remote -v                    # 원격 저장소 목록
git remote add origin <URL>      # 원격 저장소 추가
git push -u origin main          # 첫 push (업스트림 설정)
git push                         # push
git pull                         # 가져오기 + 병합
git fetch                        # 가져오기만 (병합 X)
git push origin --delete <브랜치> # 원격 브랜치 삭제
```

## 7. 되돌리기

```bash
git restore <파일>                # 작업 폴더 변경 취소
git restore --staged <파일>       # 스테이징 취소
git reset --soft HEAD~1          # 직전 커밋 취소 (변경사항은 스테이징 유지)
git reset --mixed HEAD~1         # 직전 커밋 취소 (변경사항은 작업 폴더에 유지)
git reset --hard HEAD~1          # 직전 커밋 + 변경사항 모두 삭제 ⚠️
git revert <커밋ID>               # 해당 커밋을 되돌리는 새 커밋 생성 (공유 브랜치에 안전)
```

## 8. 임시 저장 (stash)

```bash
git stash                        # 변경사항 임시 저장
git stash list                   # 목록
git stash pop                    # 꺼내서 적용 + 삭제
git stash apply                  # 꺼내서 적용 (목록 유지)
git stash drop                   # 삭제
```

## 9. 태그

```bash
git tag                          # 태그 목록
git tag v1.0.0                   # 태그 생성
git tag -a v1.0.0 -m "메시지"     # 주석 태그
git push origin v1.0.0           # 태그 push
git push origin --tags           # 모든 태그 push
```

## 10. 기타 유용한 명령어

```bash
git rebase <브랜치>               # 커밋을 다른 브랜치 위로 재배치
git cherry-pick <커밋ID>          # 특정 커밋만 가져오기
git blame <파일>                  # 줄별 작성자 확인
git rm --cached <파일>            # 추적 해제 (파일은 유지)
git clean -fd                    # 추적되지 않는 파일/폴더 삭제 ⚠️
```

## .gitignore 예시

```gitignore
__pycache__/
*.pyc
.env
.venv/
.ipynb_checkpoints/
node_modules/
```
