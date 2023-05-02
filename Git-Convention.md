### 1. Commit Convention

---

커밋 메시지 앞에 Tag Name을 작성한다.

- ex)

    ![화면 캡처 2023-04-27 214450](https://user-images.githubusercontent.com/115356113/235555364-dbd2352d-196d-4cd9-ba90-52c01d4e489b.png)
    

기능 단위로 작업 시 마다 Commit을 권장

| Tag Name | Description |
| --- | --- |
| feat | 새로운 기능을 추가 |
| fix | 버그 수정 |
| design | CSS 등 사용자 UI 디자인 변경 |
| !HOTFIX | 급하게 치명적인 버그를 고쳐야하는 경우 |
| style | 코드 포맷 변경, 세미 콜론 누락, 코드 수정이 없는 경우 |
| refactor | 프로덕션 코드 리팩토링 |
| comment | 필요한 주석 추가 및 변경 |
| docs | 문서 수정 |
| test | 테스트 코드, 리펙토링 테스트 코드 추가, Production Code(실제로 사용하는 코드) 변경 없음 |
| chore | 빌드 업무 수정, 패키지 매니저 수정, 패키지 관리자 구성 등 업데이트, Production Code 변경 없음 |
| rename | 파일 혹은 폴더명을 수정하거나 옮기는 작업만인 경우 |
| remove | 파일을 삭제하는 작업만 수행한 경우 |
- 커밋에 대해 참고하면 좋은 내용
    
    [[Git 커밋 메시지 컨벤션은 왜 중요할까? | 요즘IT](https://yozm.wishket.com/magazine/detail/1974/)](https://yozm.wishket.com/magazine/detail/1974/)
    

### 2. Issue Convention

---

- 기능 단위로 이슈 작성
- 코딩 시작 전 이슈를 만들고 코딩 시작할 것
    - 예시
    ![Untitled (3)](https://user-images.githubusercontent.com/115356113/235555407-678e5c23-8a3a-4f05-bdcb-0ca590e393d3.png)

    
- 이슈 템플릿을 활용해 형식에 맞는 이슈 생성
    - 예시
    ![Untitled (1)](https://user-images.githubusercontent.com/115356113/235555454-af20b651-8083-417e-9f85-f603c2953614.png)

    

### 3. PR Convention

---

- 기능 단위로 PR을 보내자 (레포 → 서비스 → 컨트롤러를 아우르는 한 사이클)
    - PR 네이밍 : [#이슈 번호] 이슈 이름
- 서비스, 컨트롤러 등 Class단위 작업시 마다 커밋은 따로 하고 기능단위로 Push and PR!
- PR 제목 : [feat/refactor/docs/…] 이슈 이름
    - 다음 이모지 사용
    
    ```java
    🚀 Release
    🐛 Fix
    ✨ Feat
    📝 Doc
    ♻️ Refactor
    🔧 Chore
    ⏪️ Revert
    🧪 Test
    🎉 Init
    ```
    
    - ex) `♻️ **Refactor: ResponseDto 재구조화**`
    ![Untitled](https://user-images.githubusercontent.com/115356113/235555579-7ba44c6b-8fc9-4f67-8df1-8dceafefbd52.png)

    
- PR 템플릿 형식에 맞게 작성
    ![Untitled (2)](https://user-images.githubusercontent.com/115356113/235555593-72cc86fc-0d2c-4bc0-859b-753ad2ecd21f.png)

    

- 꼭 마지막에 close #이슈번호 를 적어 이슈를 닫을 것!

### 4. Git Flow(브랜치 전략)

---

- feature/#[이슈번호] → develop
    - 예시 `feature/#1`

- refactor/#[이슈번호] → develop
    - 예시 `refactor/#10`
    - refactor 브랜치에서 refactoring 후 develop 브랜치로 PR

- 프로젝트 끝난 후 develop → main 머지
    - feature 브랜치에서 기능을 완성을 한 후 develop 브랜치로 PR
    

### 5. PR 코드 리뷰

---

- PR 보낸 후 슬랙에 코드 리뷰 요청
- 적어도 한 명이 코드 리뷰 진행
- 코드 리뷰 연습
- 리뷰어 지정은 PR 보낸 사람이 알아서 지정
- PR 머지는 보낸 사람이 리뷰 확인 후 문제 없으면 머지


### [home으로 돌아가기](https://github.com/jihun1362/JungGoShop/wiki)