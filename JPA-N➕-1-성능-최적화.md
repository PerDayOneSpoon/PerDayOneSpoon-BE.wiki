### 문제 상황
- 일반적으로 entity끼리의 연관관계는 지연로딩을 사용하게 권장 되어있다.
  - 사용하지 않는 데이터는 조회하지 않게끔 하여 메모리등 성능 최적화를 이뤄내려고 하기 때문이다.
- 이렇게 지연로딩 되어있는 연관된 entity를 일반 find, join으로 조회하게 되면 연관된 엔티티엔 가짜 프록시 객체가 들어가게 된다.
  - 이때 지연 로딩을 시도하게 되면 LazyInitialization이라는 에러가 발생한다.

#### 문제 해결 대안
- `Transactional`
- `fetchjoin`

#### 의견 조율
- Transactional은 걸려있는 함수를 프로세스 단위로 묶어 영속성 컨텍스트를 길게 유지시키는게 이때 지연로딩을 시도하게 되면 쿼리가 한번 더 날아가게 된다.
  - 이것을 일반적으로 JPA N+1 성능 저하라고 부른다
- Transactional은 에러가 발생했을 당시 롤백하여 다시 조회하게 하는 역할이지 해결책은 아니다.

#### 의견 결정
- fetchjoin은 주체 entity외 fetchjoin이 걸려있는 대상 entity까지 모두 조회하여 영속성 컨텍스트에 넣기때문에 지연로딩 N+1문제가 발생하지 않는다
- jpa n+1문제는 자주 쓰이는 것들은 EAGER로 한번에 조회하거나 지연로딩을 시도하여 fetchjoin으로 한방 조인하여 성능 최적화를 이루는 것이 맞다고 생각해 결정했다.

#### 적용된 모습
<img width="100%" height="300" alt="image" src="https://user-images.githubusercontent.com/98382954/194712509-41ab1274-612d-42a2-92c9-6722cb308853.png">

#### fetchjoin이 걸려있지 않아 지연로딩시 N+1쿼리가 날아가는 모습
<img width="100%" height="100%" alt="image" src="https://user-images.githubusercontent.com/98382954/194712554-33d981fb-27b1-44c5-ab6f-a2ef2a5b34a0.PNG">

#### fetchjoin으로 N+1쿼리를 해결한 모습
<img width="100%" height="100%" alt="image" src="https://user-images.githubusercontent.com/98382954/194712577-bbed562a-74ca-4213-8013-9dfa26483860.PNG">

> **QueryDsl의 fetchjoin을 사용하여 JPA N+1성능 최적화를 이뤄낼 수 있었다.**
