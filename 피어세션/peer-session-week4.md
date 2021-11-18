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