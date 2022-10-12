#### 문제상황
- @Transaction 어노테이션을 사용하여 실 운영서버로 배포하던 중 하단의 에러를 확인하며 이용이 불가한 상황을 보게되었다.
<img width="100%" height="50%" alt="image" src="https://user-images.githubusercontent.com/98382954/195344087-ad496833-9374-4608-9bc5-e116bfa9d1e5.png">

#### 문제 원인
- 자바는 기본적으로 `ConnectionPool`을 `hikari-pool`이란것을 사용함
  - 여기서 ConnectionPool이란 스프링에서 쿼리를 날릴때 DB와 연결역할을 해주는 연결선을 의미하며 그것들을 모아놓은 것을 의미한다.
  - 매번 데이터를 생성, 조회등의 작업 시 DB와 연결하는 경우 연결선을 매번 생성하면 성능상 저하가 생겨 미리 만들어 놓은 것들을 사용-반납의 형태로 이용하는 것을 말한다.
- 최대로 설정된 10개의 connection을 모두 사용하는 경우 트랜잭션이 새로운 connection을 요청할 때 기본 대기 시간내 connection을 얻지 못할때 문제가 생긴다.

#### 고려 대안
- `maximum-pool-size`
- `slow Query` 제거
- `@Transactional` 어노테이션 제거
- `hikari pool` 설정

#### 의견 조율
- 기본적으로 connection요청시 pool안에 사용할 connection이 없는 것이 문제이므로 size를 늘리는것도 해결의 과정일 수 있으나 이 역시 고갈될 상황은 해결하지 못한다.
- slow Query에서 connection을 반납하는 시간이 길어져 다른 트랜잭션에서 요청하는 connection을 사용하지 못하는것이 원인이므로 근본적인 해결책이 될 수 있다.
- 프로세스 단위를 묶어 connection을 반납하는 시간이 길어지는 것이 문제이므로 꼭 필요한 경우가 아니라면 어노테이션을 남발하지 않는것이 해결책이 될 수 있다.

#### 의견 결정
- pool size를 올려보았으나 기본적인 슬로우 쿼리가 해결되지 않는 문제를 임시로 기동만 시킨것이라고 판단되어 slow query를 찾아내 제거하거나 프로세스 단위가 큰 경우 @Transaction으로 묶어야 하는 이유가 없을 때엔 어노테이션을 제거하는 것으로 의견을 결정했다.

#### 해결 과정
- 실시간 알림 설정 시 오랫동안 유지되는 stream에 @Transaction이 걸려있었던 것이 문제여서 제거하여 해결


