Absolute rule
----
- master 브랜치는 항상 배포 가능한 상태로 유지되어야 한다.
- develop 브랜치는 어디에도 머지하지 않는다.
- Reviewer/Assignee는 지정하면 안된다. (Auto Assign)
- master / feature master 브랜치 외엔 PR을 작성하면 안된다. (브랜치 정책에 반함)
- 자기 자신을 assignee로 지정하지 않는다.
- 예외
  1. hotfix인 경우
     - 아무도 응답하지 않는 경우에만 자기 자신을 assignee 로 지정하고 배포한다
     - 아무도 응답하지 않음 := Polymorph Slack #contribe 에서 아무도 대답하지 않음
  1. hotfix가 아니면 절대 금지
- 리뷰를 끝낸 assignee는 최소 approve limit을 넘어 머지가 가능한 상태가 되면 머지해도 된다.

Base
----
일단 기본적으로 제일 단순한 GitHub flow를 기반으로 따른다.
![GitHub flow](http://cdn-ak.f.st-hatena.com/images/fotolife/s/shoma2da/20151104/20151104223339.png)

단위가 작은 feature
----
1. 개발을 시작할 때는 항상 master 브랜치에서 새 브랜치를 체크아웃 한다. 여기서는 `fix-x`를 예로 든다.
1. fix-x 브랜치에 작업을 커밋한다.
1. develop 브랜치에 fix-x 브랜치를 직접 머지한다.
1. `fix-x into master` 대상으로 PR 작성
1. develop 브랜치에는 항상 최종적인 수정사항이 머지되어 있어야 한다.

단위가 큰 feature
----
1. 개발을 시작할 때는 항상 master 브랜치에서 새 feature_master 브랜치를 체크아웃 한다.
1. feature_master 브랜치에서는 작업을 하지 않는다.
1. 작업 단위로 feature_master 브랜치에서 feature_sub 브랜치를 생성한다.
1. 작업이 완료될 때 마다 feature_sub 브랜치를 feature_master 브랜치로 머지할 때 마다 PR 을 보낸다.
1. 테스트가 필요한 경우 feature_master 브랜치를 develop 브랜치로 머지한다. (:= feature_sub 브랜치를 develop 브랜치로 머지하면 안된다.)
1. 개발이 완료되면 feature_master 브랜치를 master 브랜치로 머지하기 위한 PR 을 보낸다
   - 이 때는 코드 리뷰는 완료된 상태이기 때문에 assignee 는 conflict 이 없으면 그냥 머지하면 된다.

