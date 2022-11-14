### Github Convention
- PR단위와 내용은 가능한 짧게 가져간다. (가능하면 200자 아래로)
- Branch 이름은 다음과 같이 정한다:
  - main
  - develop: 각 기능들이 merge가 될 브랜치
  - feature/{기능이름}: 각 기능을 개발할 브랜치
  - refactor/{기능이름}: 리팩터가 필요한 기능(혹은 코드)를 위한 브랜치

### Commit Message Convention
- [feat] 기능관련 commit
- [fix] 버그 수정
- [refactor] 코드 리팩토링
- [style] 로직 변경이 없는 commit (eg. 라인 여백 삭제, 코멘트 추가 혹은 삭제)
- [docs] README와 같은 문서 수정
- [test] 테스트 코드
