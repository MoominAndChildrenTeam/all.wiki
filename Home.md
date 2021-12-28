# 📂Moominstagram Wiki

## 👨‍👩‍👧‍👧구성원

### 무민과 아이들

|윤소현|박재영|이병준|이용헌|한장원|
|:---:|:---:|:---:|:---:|:---:|
|팀장,프론트엔드 담당 ✨|백엔드 담당🎢|프론트엔드 담당 ✨|프론트엔드 담당 ✨|백엔드 담당🎢|
## 와이어프레임
![image](https://user-images.githubusercontent.com/56148289/147547677-4c58e944-b326-4c1e-a326-daa372eb55b3.png)


## 기능
- 로그인
- 회원 가입
- 좋아요 누른 피드 모음
- 카메라

## DB 구조
- C : post/new (POST 방식)   제목/내용/글쓴이/
- R : -post_list  (GET 방식) - 최신순으로 post 상세보기 리스트
      -post/5(글번호) : 5번 글 상세보기 json형태로 제목/내용(이미지)/글쓴이/작성시간/좋아요/댓글
- U : post/1(글번호)/update (POST)
- D : post/1(글번호)/delete  (POST)

## 프로젝트 구성
### Front-End
- Manual
- Directory Layout

### Back-End
- DB
- server

## 사용 기술
- Front-End
-HTML, JavaScript, Ajax
- Back-End
-Python, Flask, MongoDB
- Server
-AWS EC2
- 협업
-github, Figma

