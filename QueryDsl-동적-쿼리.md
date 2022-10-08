### QueryDsl이란?
- `QueryDSL`은 정적 타입을 이용해서 SQL 등의 쿼리를 생성해주는 프레임워크이다.

#### 도입 이유
- 일반적인 Spring Data Jpa 에선 복잡한 조건으로 동적 쿼리를 생성하는 것이 불가능하다.
- 실전 프로젝트 , 실무에선 복잡한 조건으로 동적 쿼리를 만들어 날리는 경우가 많기에 sql을 이해하고 만들어야 하기 때문이다.

#### 고려 대안
- `JPQL`
- `QueryDsl`

#### 의견 조율
- spring data jpa에서 불가능한 동적 쿼리를 제공하기 위한 방법으로 Native Query, Jpql , QueryDsl이 존재한다.
- Native Query, Jpql은 sql문법을 직접 작성해야 하므로 sql에대한 문법을 정확히 이해하기 전까지 작성하기 어려운 점이 있으며 컴파일 단계에서 오류를 발견할 수 없다.
> 복잡한 쿼리를 날리고 러닝 커브가 높으며 에러를 잡기 어려운 것은 프로젝트 고려단계에서는 쉽게 선택하기 어렵다고 생각한다.

#### 의견 결정
- QueryDsl의 경우 자바 언어로 작성되어 손쉽게 sql 문법으로 query를 작성할 수 있으며 컴파일 단계에서 오류를 발견할 수 있기에 결정했다.

#### 적용된 모습

<img width="100%" height="350" alt="image" src="https://user-images.githubusercontent.com/98382954/194711887-f62e8c6b-2db7-4b9c-93dc-cfd8261af862.png">
