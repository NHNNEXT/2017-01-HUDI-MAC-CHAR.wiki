* Github repository 종류
1) NHNNEXT/2017-01-HUDI-MAC-CHAR
2) [userId]/2017-01-HUDI-MAC-CHAR

두 종류가 존재한다. 평소에 git을 쓰던 것 처럼 git push 만 하게 되면 NHNNEXT Github repository로 push가 된다.

* Github 운영 Rule
First, ISSUE Enrollement with milestone
```
git checkout -b [branch name]
```
(Don't work in master branch.)
(Working in progress)
```
git add .
git commit -m "[commit message]"
```

```
git push origin [branch name or commit message]
```
([userId]/2017-HUDI-MAC-CHAR Github repository에는 해당 branch가 존재하지 않지만 push를 하면 자동으로 생성된다.)

먄약 여러 개의 commit이 있다면, push 하기 전에 다음 명령어를 수행해준다.
```
git rebase -i HEAD~[commit 개수]
```
1. vi editor로 이동된다. 맨 처음 하나의 `pick`하고 나머지는 `squash` 한다.
2. 하나의 commit message를 제외하고 나머지 commit message는 `dd` 명령어를 통해 삭제한다.

### Supplement
  * remote에 NHNNEXT Github repository가 등록되어 있지 않다면
```
git remote add --track master upstream [NHNNEXT Github repository address]
```

  * Code review를 받고 작업을 마친 뒤.
```
git add.
git commit -m "fix for review [number]"
git push origin [branch name]
```

  * 이미 PR을 추가했는데 추가적인 수정사항이 발생할 경우(code review 상황과 다름)
```
git add.
git commit -m "fix for review [number]"
git rebase -i HEAD~[commit 개수]
git push -f origin [branch name]
```

  * 다른 사람의 PR이 merge 되었을 때 (여러 방법이 존재한다.)
```
git fetch upstream
git rebase upstream/master
```
or
```
git pull upstream master
```


