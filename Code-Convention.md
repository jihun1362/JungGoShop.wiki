## Java Convention

---

### 1. Dto 네이밍

- [도메인 이름] + [Request or Response] + [Dto]
    - ex) UserRequestDto

### 2. 도메인 패키지 구조

- 도메인 패키지 하위에 controller, service, repository, entity, dto, mapper

### 3. Mapper 클래스

- Dto → Entity, Entity → Dto 변환의 책임을 Mapper 클래스가 가진다.
    1. 가시성 업↑
    2. 변환 관리를 Mapper 클래스에서만 하면 되니 유지보수성 업↑
    
- [도메인] + Mapper
    - ex) `PostingMapper`
- 예시
    
    ```java
    @Component
    public class PostingMapper {
    
        public PostingResponseDto toResponse(Posting posting, List<CommentResponseDto> commentList, boolean myPosting, boolean participant){
            return PostingResponseDto.builder()
                    .memberId(posting.getMember().getId())
                    .nickname(posting.getMember().getNickname())
                    .profileImage(posting.getMember().getProfileImage())
                    .postingId(posting.getId())
                    .title(posting.getTitle())
                    .address(posting.getAddress())
                    .addressDetail(posting.getAddressDetail())
                    .content(posting.getContent())
                    .image(posting.getImage())
                    .dueDate(posting.getDueDate())
                    .budget(posting.getBudget())
                    .perBudget((posting.getBudget())/(posting.getTotalMembers()))
                    .totalMembers(posting.getTotalMembers())
                    .currentMembers(posting.getCurrentMembers())
                    .createdAt(posting.getCreatedAt().format(DateTimeFormatter.ofPattern("yyyy-MM-dd HH:mm")))
                    .category(posting.getCategory())
                    .commentList(commentList)
                    .doneStatus(posting.isDoneStatus())
                    .myPosting(myPosting)
                    .participant(participant)
                    .coordsX(posting.getCoordsX())
                    .coordsY(posting.getCoordsY())
                    .build();
        }
    
        public MainPostingResponseDto toResponse(Posting posting){
            return MainPostingResponseDto.builder()
                    .postingId(posting.getId())
                    .title(posting.getTitle())
                    .address(posting.getAddress())
                    .image(posting.getImage())
                    .dueDate(posting.getDueDate())
                    .perBudget(posting.getPerBudget())
                    .totalMembers(posting.getTotalMembers())
                    .currentMembers(posting.getCurrentMembers())
                    .category(posting.getCategory())
                    .doneStatus(posting.isDoneStatus())
                    .coordsX(posting.getCoordsX())
                    .coordsY(posting.getCoordsY())
                    .build();
        }
    
        public Posting toPosting(PostingRequestDto postingRequestDto, Member member){
            return Posting.builder()
                    .title(postingRequestDto.getTitle())
                    .category(String.valueOf(Category.valueOf(postingRequestDto.getCategory())))
                    .totalMembers(postingRequestDto.getTotalMembers())
                    .address(postingRequestDto.getAddress())
                    .addressDetail(postingRequestDto.getAddressDetail())
                    .budget(postingRequestDto.getBudget())
                    .perBudget(postingRequestDto.getBudget()/postingRequestDto.getTotalMembers())
                    .dueDate(postingRequestDto.getDueDate())
                    .image(postingRequestDto.getImage())
                    .content(postingRequestDto.getContent())
                    .member(member)
                    .doneStatus(false)
                    .currentMembers(1)
                    .coordsX(postingRequestDto.getCoordsX())
                    .coordsY(postingRequestDto.getCoordsY())
                    .build();
        }
    }
    ```
    

### 4. 패키지 구조

- 예시
    
    ```java
    ├─main
        │  ├─java
        │  │  └─com
        │  │      └─metanet
        │  │          └─jounggoshop
        │  │               ├─common
        │  │               │  ├─config
    		│  │               │  ├─message
        │  │               │  ├─exception
        │  │               │  └─response
        │  │               └─posting
        │  │               │   ├─controller
        │  │               │   ├─dto
        │  │               │   ├─entity
        │  │               │   ├─mapper
        │  │               │   ├─repository
        │  │               │   └─service
    		|  |               └─ ...
    
    ```
    

### 5. Single Import

- 패키지 import는 single import로 한다.
    
![화면 캡처 2023-02-21 165429](https://user-images.githubusercontent.com/115356113/235554164-70cb0e3f-dd03-4128-8582-6089ac20ad0c.png)

    
    내가 뭘 갖다 쓰는지 알 수 있고, 의도치 않은 녀석이 딸려와서 호출되는 잠재적인 오류도 막을 수 있기 때문에 Import는 single import로 한다.
    

### 6. static import

- `MessageCode`, `ErrorCode` import는 static import로 한다.
    - ex) `import static com.hanghae.blog.common.response.MessageCode.*CREATE_POSTING_SUCCESS_MSG*;`
    
    
![Untitled](https://user-images.githubusercontent.com/115356113/235554114-123dcfdc-0ec8-4bfa-8726-aa03118de849.png)


    

### 7. ResponseMessage Controller vs Service

ResponseMessage는 최종적으로 controller에서 반환하게 하여

가시성을 확보한다.



### [home으로 돌아가기](https://github.com/jihun1362/JungGoShop/wiki)