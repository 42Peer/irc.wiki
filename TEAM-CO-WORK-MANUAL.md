# Team Co-Work Manual

1. 10분 생각하기, 10분 초과 시 함께 고민하기 : 팀 작업 효율을 위해 고민과 빠른 해결 사이에 황금 밸런스 맞추기
2. 요청 - 확인 전략 : 필요한 것을 상대에게 요청, 이를 받은 담당자는 `이해한 내용이 맞는지 명확하게 요약 정리`합니다. 소통이 200% 편해집니다.
3. 역할 존중 : 상대에게 맡긴 파트, 개선, 변경 필요시에 `설명과 요청`을 할 수 있는 것이 동료학습 입니다.
4. Review 중심 : 팀워크의 가속도, 실력은 상대방의 코드, 코드의 전체 맥락에 대한 온전한 이해입니다. 다른 사람의 코드를 이해하는 것도 중요하지만, `팀원들이 최소한의 비용으로 작업사항 파악을 할 수 있게 만드는 것` 또한 중요합니다



## Work Flow

1. 이슈 생성
2. dev 브랜치에서 이슈 브랜치로 분기하여 생성
3. 코드 작업
4. 세분화된 커밋 및 푸쉬 진행
5. PULL REQUSET
6. CODE REVIEW 및 확인했다는 코멘트달기
7. MERGE
8. 1.번으로 다시 돌아가기

- 브랜치로 지금 현재 어느 부분이 작업중인지 한번에 파악할 수 있습니다. 이슈로 모든 작업에 체킹되어 있어, 문제상황들을 한번에 파악 가능하며, 어떤 작업들이 누가 얼마만큼 진행중이고, 어떤 작업들이 해결해야하는지 쉽게 알 수 있습니다.
  <img width="733" alt="Screenshot 2023-04-17 at 5 21 03 PM" src="https://user-images.githubusercontent.com/87654307/232427379-f9ff7969-57e6-4e0f-bbb3-8b85bec90060.png">

- 현재까지 해결된 이슈들을 closed 탭에서 확인할 수 있고, 관련된 브랜치 PULL REQUEST 내역을 보고 변경사항을 팔로우업 할 수 있습니다.
  <img width="965" alt="Screenshot 2023-04-17 at 6 02 17 PM" src="https://user-images.githubusercontent.com/87654307/232437956-ef40e277-fa5b-4e8c-a865-2cfc68c692bc.png">

- 또한, 병합 승인전 팀원의 코드리뷰단계를 강제함으로써 무분별한 병합을 막을 수 있습니다. 무분별한 병합은 팀의 코드에 수정된 부분이 또 추가/수정/삭제되는 등 팀 팔로우업 비용을 매우 크게 만듭니다!

## Commit Conventions
- commit은 되도록이면 기능 단위로 세분화하여 짧게 사용하고, PULL REQUEST + MERGE 시킨다.
- pull request 는 가능한 자신이외 '1명' 이상의 review 후 merge 가 가능하다. 이때는 review 후 브랜치를 삭제한다.
- 그러나 부득이 바쁜 경우, 혹은 해당 구현 사항이 당장 필요하여 부득이 origin 브랜치에 merge가 되어야 하는 경우 강제 merge 후 `브랜치를 삭제하지 않는다.` 이후 review 시간에 이 내용에 대해 반드시 review 후 해당 branch 를 삭제한다.
- commit의 타입 (see [git commit msg](http://karma-runner.github.io/6.3/dev/git-commit-msg.html))
  - WIP: working in process 아직 작업중인 내용
  - FEAT: 기능을 추가 또는 수정
  - FIX: 버그를 해결
  - STYLE: 코드 스타일 변경 (prettier, npm run lint 등)
  - REFACT: 코드를 리팩토링, 기능은 같고 코드가 변경
  - TEST: 테스트 코드를 추가 또는 수정
  - CHORE : 오타 수정 등 의미 없는 변경사항
  - MERGE : PULL REQUEST 에서 병합작업시 MERGE 타입 사용!!

## Branch Convention
- master(main): 배포된 가장 최신 브랜치입니다.
- dev : 이슈 브랜치들이 병합되는 작업물들이 모이는 브랜치입니다. 주기적으로 master 브랜치에 병합됩니다. `(dev 브랜치에서 직접 작업 금지!!)`
- {issue 번호}-{issue title} : 작업이 이뤄지는 이슈의 브런치 (깃허브에서 자동생성해주는 이름 사용)

## commit 예시
[FIX] 모델 validation 오류 수정
- Book title 제목 default 값 추가
- User intra 최소 길이 0으로 변경

[FEAT] 로그인 기능 추가
- auth/ api 추가

[TEST] bookController 테스트 코드 추가 
- 책 제목에 대한 유효성 테스트 추가

## 이슈 관리 예시
  [기본적인 이슈 작성](https://github.com/webservVer2-0/webServ/issues/159)

  [로직 변경 이슈 작성 예시](https://github.com/webservVer2-0/webServ/issues/125)

  [팀원들 의견 구하기 예시](https://github.com/webservVer2-0/webServ/issues/157)