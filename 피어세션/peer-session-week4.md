# 피어세션
## Week4
### [리액트 쿼리의 신선한 데이터 관리](https://docs.google.com/presentation/d/12Qz5IMpsXIkIhfpz2b2AA-TFCcK3-TuaFIDqQFZfQm8/edit?usp=sharing)


### MongoDB Index

**하나의 쿼리 하나의 Index**

- `예외사항 $or`
    
    When evaluating the clauses in the $or expression, MongoDB either performs a collection scan or, if all the clauses are supported by indexes, MongoDB performs index scans. That is, for MongoDB to use indexes to evaluate an $or expression, all the clauses in the $or expression must be supported by indexes. Otherwise, MongoDB will perform a collection scan.
    

## 몽고디비가 인덱스를 많이 적용하면 안되는 경우

- 잦은 스왑

- 잘못된 Index 선택

- Write 성능 감소
    - 모든 Index 같이 갱신이 되어야함

### 그러면 어떻게 인덱스를 줄이지?

- Compound Index
    - Index Prefix
        - Ex. Index: {a, b, c}  —> Index Prefix: { a, b }, { a }
    - Multi Sorting
        - Index Key Pattern
        - Index Key Pattern Inverse
        
        ```jsx
        > db.user.createIndex({userid:1, score:-1})
        
        # 실행 시 문제 없이 진행 
        > db.user.find({}).sort({ userid:1,score:-1})
        > db.user.find({}).sort({ userid:-1,score:1})
        
        # RAM exceeded error 발생
        > db.user.find({}).sort({ userid:1, score:1 })
        > db.user.find({}).sort({ score:-1, userid:1 })
        ```
        

### 인덱스를 적용해도 빨라지지 않는다면?

### `Query Planner?`

- 쿼리가 들어오면 이 쿼리를 어떻게 효율적으로 실행시킬지 정하는 모듈이라 생각하면 된다.

### 쿼리 플래너 작동 방식

1. 이전에 실행한 쿼리 플랜을 캐싱
2. 캐싱된 쿼리 플랜이 없다면 가능한 모든 쿼리 플랜을 조회해서 첫 batch를 가장 좋은 성능으로 가져오는 플랜을 캐싱
3. 그리고 성능이 너무 안좋아지면 위 작업을 반복

### 쿼리 플래너의 선택을 믿을 수 있을까?

batch 의 결과만으로 판단함으로  Query 에 대해서 잘못된 Index 선택 가능성 존재

### 해결방안

### hint vs 엄한 인덱스 제거

- 쿼리 플래너는 같은 쿼리에 대해서도 value값이 변하면 몽고디비가 더 좋은 쿼리 플랜을 찾아온다

## Embedded 는 과연 좋을까?

### Single Collection(Embedded) VS Multi Collection

- Index Field Cardinality


# 피어세션 4주차 

# Web06
https://github.com/lodado
https://github.com/laz
https://github.com/loin3

# Web26
https://github.com/hyunmindev
https://github.com/youjeonghan
https://github.com/beomseok37
https://github.com/dmin0211


# ❓ 자유 질문

---

현재 Socket 을 사용하시지 않은 상태로 실시간 통신 방식인 polling, long polling, stream 을 직접 만드신건가요?

워크 스페이스마다 채널에 대한 Socket 관리를 어떻게 하시나요?

- J06: 아직 구현하지 않았고 나중에 실시간 데이터는 socket으로 새로운 메세지의 이벤트를 받아서 새로운 데이터를 받아 리엑트쿼리를 이용해서 데이터를 갱신시켜줄 예정입니다.

- J26: 단방향 통신으로 이루어져 있고 리엑트 쿼리를 이용해서 새로운 데이터가 필요하다고 생각하면 리엑트쿼리에서 인식받아 상태값을 갱신시킵니다.

---

다양한 ORM 선택지에서 typeORM 을 선택하신 이유가 있을까요?
typeORM 을 사용하시면서 다른 선택지와 차별점이 궁금합니다!
조

- Spring JPA 와 유사한 구조

---

최신 데이터 어떻게 업데이트 하시나요?

- 로컬에서는 상태가 반영되고 다른 클라이언트는 이벤트(focus 등) 발생시 동기화됩니다.

---

별도의 프론트 서버를 사용하는 이유가 있나요?

- Next js 를 사용함으로 Front 만의 작업이 따로 이루어지는 부분이 있어서 트래픽을 분리하고자 인스턴스 생성

- J06: csr 방식

- J26: ssr 방식

---

화상채팅은 webRTC로 구현하실 예정인가요?
- PTP webRTC

---

NoSql 선택하신 이유가 궁금합니다! 

- 데이터 스키마에 제약이 없다 -> 확장성이 좋다 (서비스의 특성상 확장이 자주 일어나리라 예상)

---

링크 읽어서 포스트로 만들어주는 기능 어떻게 구현하셨나요?? 링크가 알맞은 링크인지 어떻게 판단하시나요? 링크가 적합한 링크인지 판단한 후에 거기로 들어가서 적절한 부분을 미리보기로 긁어오는 건 어떻게 구현하시나요?

---

로그인 방식은 session인가요? JWT인가요?

- JWT 입니다

---

접속된 사용자의 정보는 어디서 관리하시나요?

- 소셜 로그인만 가능합니다

---

mongoDB의 테이블이 몇 개 정도 되고 각 테이블의 용도가 궁금합니다.

데이터 갱신을 어떻게 이루어지는지 궁금합니다.

- 확장성이 있는 데이터에 대해서는 Multi Collection 으로 관리
- 정적인 데이터는 Single Collection Embedded 방식을 사용

---

최적화에 있어서 React query로 마이그레이션 하셨나요?

- 절반 정도 진행되었습니다.

---

Bold, 기울기, code block 등은 마크다운 문법으로 구현하셨나요?

마크다운으로 구현하셨다면 XSS 공격에 대해서 어떻게 대비하셨나요?

---

이미지 관리는 어떻게 하고 계신건가요? 
- frontend 에서 이미지 선택 시 Object Storage Upload 
- Upload 된 image url 을 backend 로 전송
- 사용되지 않은 image 는 특정 주기로 GC 작동

---

아토믹 패턴을 실제로 사용하면서 느꼈던 팁 혹은 후기 혹은 하소연 혹은 감탄 혹은 기타 등등이 있나요?

- 아톰을 간단하게 상위에서 스타일링 그래서 부담없이 사용했다 

