# 📂Moominstagram Wiki

## 👨‍👩‍👧‍👧구성원

### 무민과 아이들

|윤소현|박재영|이병준|이용헌|한장원|
|:---:|:---:|:---:|:---:|:---:|
|팀장,프론트엔드 담당 ✨|백엔드 담당🎢|프론트엔드 담당 ✨|프론트엔드 담당 ✨|백엔드 담당🎢|

## 와이어프레임
![image](https://user-images.githubusercontent.com/56148289/147547677-4c58e944-b326-4c1e-a326-daa372eb55b3.png)

## 기능
### 로그인
- ID,PW 입력 > 로그인 클릭 > DB 데이터와 비교
1. `성공` > 메인화면으로 이동
2. `실패` > 'ID가 틀렸습니다.' or 'PW가 틀렸습니다.' 경고창

### 회원 가입
- 회원가입 클릭 > 회원가입 화면으로 이동 > username, nickname, e-mail 입력 > 중복확인 > DB 데이터와 비교
1. `중복` > '중복입니다.' 알림창
2. `중복 X` > password, password-confirm 입력 > 일치확인 > 사진 업로드 클릭 > register 클릭 > DB에 등록

### 메인 화면
- 좋아요 > favorite 화면에 피드 데이터 추가
- 댓글 > 댓글 작성 > 확인 클릭 > DB에 저장 후 댓글칸에 불러오기
- 홈 > 메인화면으로 이동
- 검색 > 해시태그나 닉네임 입력 > DB데이터와 비교후 관련피드 불러옴 
- 카메라 > 카메라 촬영
- favorite > favorite 화면으로 이동 > 좋아요한 피드들 확인 가능
- 프로필사진 > 마이페이지로 이동 

### 마이페이지 
- 게시글 수, 팔로워, 팔로우 수, 한줄 소개 확인 가능
- 프로필사진 클릭 > 자신이 쓴 피드 이미지내역들 확인가능 > 이미지 클릭 > 이미지 원본크기 확대

### 다른유저페이지
- 게시글 수, 팔로워, 팔로우 수, 한줄 소개 확인 가능
- 스토리 이미지 클릭 > 다른유저 페이지 화면으로 이동 > 하단 피드 이미지내역 확인가능 > 이미지 클릭 > 이미지 원본크기 확대

 
## 아키텍처
<img alt="Frame 1" src="https://user-images.githubusercontent.com/56148289/147572548-54bf18f8-087c-4117-b0a7-9b63fe7b3797.png" width="600" height="500">

## 기술 스택
- Front-End
-HTML, JavaScript, Ajax
- Back-End
-Python, Flask, MongoDB
- Server
-AWS EC2
- 협업
-github, Figma

## DB 구조
|처리|method|URL|기능|
|---|---|---|---|
|C|POST|post/new|제목/내용/글쓴이|
|R|GET|post_list|최신순으로 post 상세보기 리스트|
|R|GET|post/5(글번호)|5번 글 상세보기 json형태로 제목/내용(이미지)/글쓴이/작성시간/좋아요/댓글|
|U|POST|post/1(글번호)|update|
|D|POST|post/1(글번호)|delete|




