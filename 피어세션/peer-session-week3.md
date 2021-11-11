# 피어세션
## Week3

### client 상태 관리
- recoil(atom, selector)
    - 로그인된 유저의 상태 관리(유저 명, 프로필 이미지)
    - atom, recoilState

### server 상태 관리
- react query
    - useQuery
    - useMutation
        - 서버의 데이터를 바꿀 수 있는 요청

### 인증 추상화(passport)
- jwt토큰 정책을 통해 사용자 인증
    - 회원가입까지 진행한 유저 인증 정책
    - 회원가입은 하지 않은 유저 인증 정책

- Oauth 를 통해 Socials 연동
    - Google
    - GitHub
    - Tistory
    - (Kakao)

### mongoDB
- 데이터 모델링
    - 임베드 방식
        관계를 갖는 데이터 집합을 단일 도큐먼트에 포함하여 저장하는 방식
        
    - 레퍼런스 방식
        도큐먼트에 관계를 갖는 다른 도큐먼트의 식별자를 참조키
    
- Multi-Key index를 통한 태그 자동 완성
    - 초성 / 초성+중성+종성의 태그 기반 검색 효율 향상
        - 하나의 Query 에서 두개 이상의 Index 를 적용하는 방식 $or 사용
![image](https://user-images.githubusercontent.com/57481424/141349968-b2e17b58-15a2-4736-89ed-b436c3afd8b8.png)


        > ### [$or Clauses and Indexes](https://docs.mongodb.com/manual/reference/operator/query/or/)
        > When evaluating the clauses in the $or expression, MongoDB either performs a collection scan or, if all the clauses are supported by indexes, MongoDB performs index scans. That is, for MongoDB to use indexes to evaluate an $or expression, all the clauses in the $or expression must be supported by indexes. Otherwise, MongoDB will perform a collection scan.
        - MongoDB Index 는 $regex(like) 연산 역시 index 가 적용
        > ### [Index Use](https://docs.mongodb.com/manual/reference/operator/query/regex/)

        > For case sensitive regular expression queries, if an index exists for the field, then MongoDB matches the regular expression against the values in the index, which can be faster than a collection scan. Further optimization can occur if the regular expression is a "prefix expression", which means that all potential matches start with the same string. This allows MongoDB to construct a "range" from that prefix and only match against those values from the index that fall within that range.


- Validate
    - Reference Object ID 유효성 검사하는 Validator
    - 유효한 URL 을 검사하는 Validator
    - 유효한 Email 을 검사하는 Validator
    - 숫자의 자릿수를 검사하는 Validator
    - 문자열의 길이를 검사하는 Validator
        
