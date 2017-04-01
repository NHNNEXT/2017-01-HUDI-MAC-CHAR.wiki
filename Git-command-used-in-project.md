## Github 운영 Rule
* First, **ISSUE Enrollment** with milestone based feature list(ref. Google sheet) and work.
```
git checkout -b [branch name]  //(Don't work in master branch.)
(working...)
git add .
git commit -m "[commit message]"
git push origin [branch name or commit message]
```
cf1) [userId]/2017-HUDI-MAC-CHAR Github repository에는 해당 branch가 존재하지 않지만 push를 하면 자동으로 생성된다.  
cf2) commit message 작성에는 다음을 참고하자. [Git commit message 작성법](https://item4.github.io/2016-11-01/How-to-Write-a-Git-Commit-Message/)

* 먄약 여러 개의 commit이 있다면, push 하기 전에 다음 명령어를 수행해준다.
```
git rebase -i HEAD~[commit 개수]
```
1. command를 입력하면 vi editor로 이동된다. 맨 처음 하나의 `pick`하고 나머지는 `squash` 한다.
2. 하나의 commit message를 제외하고 나머지 commit message는 `dd` 명령어를 통해 삭제한다.

---

### Pull Request Rule
* push 한 다음, PR(Pull Request)를 추가하고 **해당 url과 함께** 팀 내 의사소통 채널에 공유한다.(휴디프 카톡방)
  * PR을 추가할 때는 PR내용에 맞는 label과 Issue number, assignee, reviewer, milestone을 함께 등록한다.(Project는 등록하지 않는다. Project에서 Work flow를 관리할 때 ISSUE로 관리한다.)
* Code Review가 진행되는 동안은 추가적인 commit을 push 하지 않는다.(매너)
  * reviewer는 꼼꼼히 code review를 진행한다.
  * Code Review 내용에는 코드에 대한 **질문**, **의견** 등을 모두 포함한다.
  * reviewer로 등록되어 있지 않은 경우에도 comment를 추가할 수 있다.
  * fix for review[number] commit 도 push 한 다음, 해당 url과 함께 PR update를 팀 내 채널에 공유한다.
* LGTM(Look Good To Me)을 두 개 이상 받은 경우에만 merge한다.
  * Merge 하기 전에는 하나의 commit으로 squash 한 다음에 merge 한다.
  * Merge 한 다음에도 마찬가지로 팀 내 채널에 공유한다.
* PR을 추가하려고 하는데 Conflict가 발생하면 해당 PR의 Assignee가 Conflict를 해결하고 PR을 추가한다.

---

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
이 때도 마찬가지로 commit 이 여러개가 되면 `rebase` command를 통해 `squash`하고 push한다. </br>
단 이전의 commit까지 squash하지 않는다. review를 반영한 사항만 확인하면 되기 때문에 `fix for review`는 기존의 commit과 별개로 살려두고 마지막에 merge하기 전에만 squash해준다.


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
git push origin master
```
[userId] Github repository 에도 NHNNEXT Github repository의 변동사항을 반영하기 위해 마지막에 push를 해준다.

! local의 master branch는 항상 최신의 상태로 두는게 좋다.

* Conflict 해결방법 
  * 현재 작업 중이던 commit들이 한 개면 conflict를 해결하기가 더 편하므로 `rebase` command를 통해 commit들을 squash한다.
  * conflict를 해결하는 방법에는 여러 가지가 있으며 알고 있는 방법이나 편한 방법을 사용하면 된다.
```
git merge upstream/master
(resolve conflict in IntelliJ or STS or vi editor)
git add src
git commit
git rebase upstream/master
(resolve conflict in editor again)
git add src
git rebase --continue
git push -f origin [YOUR_WORKING_BRANCH_NAME]
```
or
```
git fetch upstream
git rebase upstream/master
(resolve conflict)
git add .
git rebase --continue
git push -f origin [YOUR_WORKING_BRANCH_NAME]
```