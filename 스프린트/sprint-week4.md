# 스프린트
## Week4
### 3주차 브리핑

### 스키마 타입 리팩토링

- [x]  전체

### user API 리팩토링 (routers/users.ts)

- [x]  users/me follow, follower 리스트 userID 만을 담은 array
- [x]  users?username=username profileImage
- [x]  팔로우 리스트
- [x]  팔로워 리스트
- [x]  팔로우 하기
- [x]  팔로우 취소

### post API 리팩토링 ( routers/posts.ts )

- [x]  getRandomPostOrTimeline
    - [x]  랜덤 (서비스)
    - [x]  타임라인 (서비스)
- [x]  getPostLikeList
- [x]  getPost
- [x]  postPost 포스트 작성 API
- [x]  postComment 댓글 작성 API
- [x]  postCommentLike
- [x]  postPostLike
- [x]  deletePost
    - [x]  comments
        - [x]  comment likes
    - [x]  likes
- [x]  deleteComment
    - [x]  comment
        - [x]  comment like
- [x]  deleteCommentLike
- [x]  deletePostLike

---

## 프론트엔드

### Common

- [ ]  1기능 1PR 최소 file changes
- [ ]  file changes 많아질 경우 리팩토링 PR로 분리
- [ ]  리뷰 하는 사람은 최대한 날카롭게, PR 하는 사람은 최대한 완벽하게

### 월

- [ ]  팔로우 언팔로우 (티라노)
- [ ]  input 추상화 (아이콘 넣기) (타이거)
- [ ]  프로필 이미지 + 프로필 이미지 버튼 나누기 (타이거)
- [ ]  images 폴더 분류 (타이거)
- [ ]  댓글 API 연결 및 SPA 동기화 (타이거)
- [ ]  포스트 SPA 동기화 (티라노)

### 화

- [ ]  댓글 미리보기 (타이거)
- [ ]  초기유입 팔로우 추천 및 SPA 동기화 (티라노)
- [ ]  랜덤 페이지 프로토타입 개발 (타이거)

### 수

- [ ]  알림 보기 (타이거)
- [ ]  검색 with throtling (티라노)
- [ ]  포스트 삭제, 수정 및 SPA 동기화 (타이거)

### 목

- [ ]  타임라인 무한 스크롤 (티라노, 타이거)
- [ ]  포스트 작성 시 깃허브 블로그 백준 선택 contents PostNormalContent, PostPSContent, PostGithubContent, PostBlogContent (티라노)
- [ ]  깃허브 블로그 백준 포스트 API 연결 (티라노)
- [ ]  포스트 전체보기

### 금

- [ ]  페어 스타일링 및 리팩토링

## 백엔드

### 월

- [ ]  Oauth Redirect 주소 Custom (고라니)
- [ ]  Github 커밋내역(잔디) 크롤링 (먼치킨)
- [ ]  Github 레포 사용언어 추가 (먼치킨)
- [ ]  Github 깃허브 오어스 로그인 (먼치킨)
- [ ]  Tistory 블로그 리스트 (고라니)
- [ ]  Tistory 글 리스트 (고라니)

### 화

- [ ]  사용자 검색 (먼치킨)
- [ ]  타임라인 offset(skip) 적용 (고라니)
- [ ]  image remove 시 image 삭제 요청 보내기 (고라니)
    
    [Mongoose v6.0.12: Middleware](https://mongoosejs.com/docs/middleware.html)
    
- [ ]  랜덤 팔로우 추천 시 회원가입 여부 검사 (고라니)

### 수

- [ ]  대시보드, 태그(형식) 프론트와 같이 얘기해봐야함 (고라니, 먼치킨, 타이거, 티라노)
- [ ]  태그 처리 방안 생각
- [ ]  Dashboard API 세분화
- [ ]  태그 자동완성 검색

### 목

- [ ]  추후 결정(Dashboard)

### 금

- [ ]  리펙토링