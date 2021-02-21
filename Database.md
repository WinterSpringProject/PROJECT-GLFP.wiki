### Database Server specification
    MariaDB -> AWS EC2 Instance
    Ubuntu Server 20.04 LTS (HVM)
    t2.micro (- ECU, 1 vCPUs, 2.5 GHz, -, 1 GiB 메모리, EBS 전용)

### Database ERD
![107118445-6a3a0c80-68c4-11eb-90a1-5448bed8077f](https://user-images.githubusercontent.com/54574014/108614740-931fdd00-7440-11eb-85a6-6dbeeccc5fba.png)

사용자 테이블
: 사용자의 정보(ID, PW, 성별, 이름, 이메일)을 저장하는 테이블입니다.

게시판 테이블
: 게시판의 정보를 저장하는 테이블입니다.
글 번호, 글 제목, 등록 시간, 수정시간, 매칭 상태, 게시판 번호를 저장하고 있으며, 사용자의 ID 키를 통해 글쓴이의 정보를 가져올 수 있습니다.
또한, 게시판 번호를 통하여 GLFP project에서 구현하고자 하는, 각 게임별 게시판을 한 테이블로 관리할 수 있도록 구현하였습니다. 

