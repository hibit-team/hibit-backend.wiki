## Git-flow 전략

`Git-flow`는 기본적으로 5가지의 브랜치를 사용하여 운영한다.

* 주요 브랜치 - `main`, `develop`
* 서브 브랜치 - `feature`, `release`, `hotfix`

1. `Projects`에서 칸반 보드 형태로 해당 주기에 맞는 `Sprint`를 생성한다.
2. `Issues`에서 이슈 생성(작업 티켓) + `Milestone`과 연동시킨다. 
3. `dev`에서 해당 브런치 이슈 생성한다.
  * ex) 일반) 기능 추가: `feat/{issue number}-{function name}-task`
  * ex) 예외) 출시 버전에서 발생한 버그 수정: `hotfix/{issue number}-{urgent name}-task`
4. 작업 완료 후(commit->push), `작업 브랜치` -> `develop`로 PR (PR은 `Projects` - 해당 `Sprint` 주기와 연동시킨다)
5. Merge 하기 전에, **코드 리뷰** 진행(협업) -> 반영 사항을 수정하여 추가 commit 후 merge
6. `develop` 브랜치에서 배포하여 기능 동작을 확인한다. (FE 배포 방법, BE 배포 방법)
7. 배포 가능한 상태가 되면, `develop` -> `main` 브랜치로 PR & Merge
  * commit message는 `Create a merge commit` 작성한다.
8. `release`에 작업 내역 관련하여 release 노트를 작성한다. (`main` 브랜치 기준)
9. 상용 환경에 `main` 브랜치로 배포하여 기능 동작을 확인한다. (FE 배포 방법, BE 배포 방법)
