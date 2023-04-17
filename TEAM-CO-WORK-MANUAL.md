# Team Co-Work Manual

1. 10분 생각하기, 10분 초과 시 함께 고민하기 : 팀 작업 효율을 위해 고민과 빠른 해결 사이에 황금 밸런스 맞추기
2. 요청 - 확인 전략 : 필요한 것을 상대에게 요청, 이를 받은 담당자는 `이해한 내용이 맞는지 명확하게 요약 정리`합니다. 소통이 200% 편해집니다.
3. 역할 존중 : 상대에게 맡긴 파트, 개선, 변경 필요시에 `설명과 요청`을 할 수 있는 것이 동료학습 입니다.
4. Review 중심 : 팀워크의 가속도, 실력은 상대방의 코드, 코드의 전체 맥락에 대한 온전한 이해입니다. 다른 사람의 코드를 이해하는 것도 중요하지만, `팀원들이 최소한의 비용으로 작업사항 파악을 할 수 있게 만드는 것` 또한 중요합니다



## Work Flow

1. 이슈 생성
2. dev 브랜치에서 이슈 브랜치로 생성
3. 코드 작업
4. PULL REQUSET
5. CODE REVIEW 및 확인했다는 코멘트달기
6. MERGE 
7. 1.번으로 다시 돌아가기

## Commit Conventions
- commit은 되도록이면 기능 단위로 세분화하여 짧게 사용하고, PULL REQUEST + MERGE 시킨다.
- pull request 는 가능한 '2명' 이상의 review 후 merge 가 가능하다. 이때는 review 후 브랜치를 삭제한다.
- commit의 타입 (see [git commit msg](http://karma-runner.github.io/6.3/dev/git-commit-msg.html))
  - WIP: working in process 아직 작업중인 내용
  - FEAT: 기능을 추가 또는 수정
  - FIX: 버그를 해결
  - STYLE: 코드 스타일 변경 (prettier, npm run lint 등)
  - REFACT: 코드를 리팩토링, 기능은 같고 코드가 변경
  - TEST: 테스트 코드를 추가 또는 수정
  - CHORE : 오타 수정 등 의미 없는 변경사항

## Branch Convention
- master(main): 배포된 가장 최신 브랜치입니다.
- dev : 이슈 브랜치들이 병합되는 작업물들이 모이는 브랜치입니다. 주기적으로 master 브랜치에 병합됩니다.
- {issue 번호}-{issue title} : 작업이 이뤄지는 이슈의 브런치 (깃허브에서 자동생성해주는 이름 사용)

## commit 예시
[FIX] 모델 validation 오류 수정
- Book title 제목 default 값 추가
- User intra 최소 길이 0으로 변경

[FEAT] 로그인 기능 추가
- auth/ api 추가

[TEST] bookController 테스트 코드 추가 
- 책 제목에 대한 유효성 테스트 추가