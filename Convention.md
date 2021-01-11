## Git Flow

- `main`
- `develop`
- `feature`
- `bugfix`

## Pull Request

- 커밋 메시지
    - [작업한 영역] 작업한 내용

        `[보관함] 디자인 가이드 적용` 

- 이슈
    - 1차 스펙, 2차 스펙 큼직큼직한 기능만 이슈 생성
    - 해야 할 일, 담당자, 관련해서 알아두어야 할 것들 댓글로 남겨두어 한눈에 파악
    - 대신 작은 단위의 PR을 많이 올려서 서로 작업 현황 잘 파악할 수 있도록 하기
- PR
    - `develop` ← 각자 작업한 branch
    - PR 을 올릴 때 새롭게 개발 했다면 **작업한 내용**을, 버그를 수정한 것이라면 **문제 원인, 해결한 방법** 등등의 정보를 함께 적어주기
    - 필요하다면 #이슈번호 적어서 확인할 수 있도록!
    - PR 올리기 전에 로컬에서 본인 branch에 `develop` 머지 → conflict 없는지 확인하고, 있다면 수정하고 PR 올리기
- 리뷰
    - 리뷰 요청 후 상대방의 approve 를 받으면 merge, 해당 branch 삭제
    - LGTM 혹은 👍👍 등등 긍정적인 코멘트로 서로 응원하기~!

## Code Style

- sheme 적용
    - Preference > Editor > CodeStyle > Sheme 옆 톱니바퀴 > Import Scheme... > `sticky_codestyle.xml` import 하기
    

- Naming Convention
    - xml - snake_case
    - kt - camelCase
