### swagger란?
- REST API를 설계, 빌드, 문서화 및 사용하는 데 도움이되는 OpenAPI 사양을 중심으로 구축 된 오픈 소스 도구 이다. 

#### 도입 이유
- 프론트와 통신 시 REST API를 작성 하는 과정에서 통신의 정확성을 기울이기 위한 과정 , 작성하는 시간적 손실 , 스트레스가 발생한다.
  - 프로젝트를 시작하며 구축된 개발 환경에서 개발에만 집중하게 만들 수 있는 것에 주안점을 두었기에 API또한 일일이 작성하는 것보다 정확성 , 가독성을 높히는<br>
    자동 명세서 라이브러리를 적용하게 되었다.

#### 고려 대안
- `swagger`
- `Rest Api Docs`

#### 의견 조율
- swagger 측면
  - Rest Api Docs와 달리 문서 자동화 하는 난이도가 어렵지 않으며 코드 몇줄을 추가하면 자동으로 문서화가 가능하다.
  - 각각의 API를 카테고리 별로 묶어 확인할 수 있어 가독성이 올라간다.
  - 각각의 API를 실제 화면에서 테스트를 진행해볼 수 있다.
- Rest Api Docs 측면
  - 테스트를 기반으로 문서가 작성되므로 API가 실패하는 경우 문서가 만들어지지 않는다.
  - 테스트 코드를 강제화 하기 때문에 단위 테스트 주도하에 설계 , 개발을 진행할 수 있다.

#### 의견 결정
- 프로젝트 설계 주안점은 빠른 시일 내 개발 환경을 구축하는 것이므로 Rest Api Docs보다 난이도가 쉬운 Swagger 선택
- Rest Api Docs는 API에 대한 설명은 있지만 프론트와 협업하여 swagger처럼 직접 통신을 해볼 수 없기에 swagger로 결정

#### 적용 과정
- gradle에 의존성 등록
<img width="100%" height="50" alt="image" src="https://user-images.githubusercontent.com/98382954/194711412-f419402d-9546-4681-b679-020f00d70b85.png">

- 설정 클래스를 정의한 후 @Docket객체를 빈으로 등록
<img width="100%" height="500" alt="image" src="https://user-images.githubusercontent.com/98382954/194711458-1432e682-5bce-4ea1-9279-10ab16d84d81.png">


#### 적용 화면

<img width="100%" height="550" alt="image" src="https://user-images.githubusercontent.com/98382954/194711324-d4e9b88a-3a44-47a9-a61a-155c9abcf3e0.png">


