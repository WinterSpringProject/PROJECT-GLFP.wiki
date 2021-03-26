### Member
|Description|Method|URL|Request|Response|
|------------|--------|---------------|------|------------|
|조회|GET|/member/{member_id}||MemberDTO
|등록|POST|/member|MemberDTO|ResponseEntity: String
|수정|PUT|/member|MemberDTO|ResponseEntity: String
|삭제|DELETE|/member/{member_id}||ResponseEntity: String

### MemberDTO Details

    {
        Long id : 회원 번호
        String userAccount : 회원 아이디
        String userPasswd : 회원 비밀번호
        String userName : 회원 이름
        int userSex : 회원 성별(0: 남성, 1: 여성)
        String userEmail : 회원 이메일
        String role : 관리자 여부 구분
    }

### MemberController Swagger
<img width="1302" alt="memberController" src="https://user-images.githubusercontent.com/54574014/108615295-0ed05880-7446-11eb-9868-0129b87f965a.png">

### 기능 설계

- 조회: 내 정보 보기(여기서 수정을 누를 수 있게 만든다.)

- 등록: 회원가입 시 회원 정보를 DB에 등록한다.

- 수정: 내 정보 수정 버튼 클릭시 필요한 기능.

- 삭제: 회원탈퇴 시 회원 정보를 DB에서 제거한다.

### Board
|Description|Method|URL|Request|Response|
|------------|------------|---------------|-------------|---------------|
|전체 조회|GET|/board/{board_id}||List: BoardDTO|
|조회|GET|/board/post/{post_id}||BoardDTO|
|등록|POST|/board/post|BoardDTO|ResponseEntity: String
|수정|PUT|/board/post/{post_id}|BoardDTO|ResponseEntity: Long
|삭제|DELETE|/board/post/{post_id}||ResponseEntity: Long

### BoardDTO Details

    {
        Long id : 게시물 번호
        Member fkId : 회원 번호(Foreign key)
        String postTitle : 게시물 제목
        LocalDateTime postCreatedTime : 게시물 생성 시각
        LocalDateTime postModifiedTime : 게시물 수정 시각
        int matchStatus : 현재 매칭 상태(0: 매칭 대기, 1: 매칭 진행 중, 2: 매칭 완료)
        String boardId : 게시판 번호 
    }

### BoardController Swagger

<img width="1303" alt="boardController" src="https://user-images.githubusercontent.com/54574014/108615297-1263df80-7446-11eb-8d33-1f7cd41f905a.png">

### 기능 설계 //TODO : 추후에 수정 필요

- 전체 조회: 특정 게시판의 모든 글을 조회하고 싶을 때
(지정된 개수만큼의 글만 조회하도록)
-> 페이지 조회로 수정해야할 것 같음.

- 조회: 특정 게시물을 클릭했을 때 내용을 볼 수 있도록 한다.

- 등록: 특정 게시물을 작성하여 게시판에 올린다.

- 수정: 특정 게시물을 수정한다.

- 삭제: 특정 게시물을 삭제한다.

### ChatAPI
|Description|Method|URL|Request|Response|
|------------|------------|---------------|-------------|---------------|
|메세지 전송|PUB|/pub/chat/message|MessageDTO||

### MessageDTO Details

    {
        MessageType type : 메시지 타입(ENTER, TALK, QUIT)
        String roomId : 방번호
        String sender : 메시지 보낸사람
        String message : 메시지
    }

### ChatRoomAPI
|Description|Method|URL|Request|Response|
|------------|------------|---------------|-------------|---------------|
|전체 조회|GET|/chat/room||List: ChatRoomDTO|
|참여|SUB|/sub/chat/room/{room_id}|||

### ChatRoomDTO Details

    {
        String roomId : 채팅방 id
        String name : 채팅방 이름
        long userCount : 채팅방 참여 중인 인원
    }


