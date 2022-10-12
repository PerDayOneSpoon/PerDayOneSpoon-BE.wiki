#### 도입 이유
- SSE를 적용하는 과정에서 SSE를 담당하는 service를 의존받아 다른 service에서 event를 발생시키는 것은 service간 강결합 문제가 발생한다.
  - 객체지향 5대원칙 중 단일책임원칙(SRP)를 어긋나는 것이라 판단되었다.
  - 부가적인 기능이 실패했을 시 @Transaction으로 묶여있다면 event발생과 상관없는 핵심 기능까지 rollback될 위험성이 존재한다.
  - 한 service가 많은 책임을 갖는것은 객체지향적인 설계를 하지 못한다고 생각했다.

#### 동작 방식
- 스프링은 옵저버 패턴의 구현체로서 이벤트 프로그래밍에 쓰이는 application Event Publisher를 제공한다.
  - 스프링에서 어노테이션을 기반으로 이벤트를 처리해주며 Publisher와 Listener를 커스터마이징하여 사용이 가능하다.
  - publish메소드로 이벤트를 발생시켜 @Eventlistener를 찾아 이벤트를 전달하여 실행하는 구조이다.
    - 기존엔 ApplicationEvent를 상속받은 event와 ApplicationListener를 구현한 listener로 처리해야했는데 스프링 4.2버전 부터는 POJO기반으로 이벤트를 생성시키고<br> @EventListner를 기반으로 이벤트를 전달하여 처리할 수 있게 되었다.

#### 고려 대안
- `@EventListener`
- `@TransactionalEventListener`

#### 의견 조율
- 둘 다 이벤트를 받아 처리하게끔 도와주는 어노테이션 이지만 @EventListner는 @Transaction이 없어도 이벤트를 받아 처리가 가능하다.
- @EventListener의 경우 프로세스가 @Transaction으로 묶여 실행되던 도중 실패(rollback)되더라도 이벤트는 발행된다.
- @TransactionalEventListener의 경우 호출시키는 함수가 @Transaction으로 묶여있어야만 사용이 가능하다.
  - phase 옵션에 따른 이벤트 처리를 지원한다.(트랜잭션 시점에 따른 이벤트 발행 제어)

#### 의견 결정
- 서비스간 강결합은 해결했으나 발생시킬 event는 실시간 알림 SSE에 쓰이는 것으로서 댓글 등 핵심 기능이 실패한다면 발행되지 않아야 한다.
  - phase옵션을 트랜잭션 커밋 타이밍으로 잡아 핵심 기능이 성공했을 때에만 실행시점을 제어할 수 있는 @TransactionalEventListener를 사용하기로 결정했다.

#### 적용된 모습
-ApplicationEventPublisher의 publish메소드로 이벤트를 발행하는 모습
<img width="100%" height="30%" alt="image" src="https://user-images.githubusercontent.com/98382954/195439170-7af85c9e-676b-4bd4-9c30-800ccbbaabd2.png">

-@TransactionalEventListener로 이벤트를 전달받아 처리하는 모습
<img width="100%" height="30%" alt="image" src="https://user-images.githubusercontent.com/98382954/195439370-4698a8e3-7367-4bd7-9e67-c11f3a09fbe3.png">

- 이벤트 전달 시점을 트랜잭션 커밋 시점으로 설정한 경우 트랜잭션이 끝나 DB에 데이터를 저장하는 것이 불가능하다.
  - 이때 @Transactional(propagation = Propagation.REQUIRES_NEW)으로 새로운 트랜잭션을 생성시켜 데이터를 저장하는 방식으로 문제를 해결했다.

> 서비스간 강결합을 스프링에서 프록시 패턴을 지원하는 ApplicationEventPublisher를 사용하여 해결한 모습이다.