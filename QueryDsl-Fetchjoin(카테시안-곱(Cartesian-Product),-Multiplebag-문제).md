#### 문제상황1
- 지연로딩시 성능 최적화를 위해 Fetchjoin을 사용하게 되면 카테시안 곱(Cartesian Product)의 문제가 발생한다.
##### 카테시안 곱(Cartesian Product)
- Cartesian Product (카티시안 곱)은 발생가능한 모든 경우의 수의 행이 출력되는 것을 의미한다.

#### 문제 원인
- hibernate는 개발자가 의도하는 것과 달리 자식의 갯수만큼 join하여 데이터를 생성시키기에 중복된 데이터가 발생된다(하단 사진)
<img width="100%" height="500" alt="image" src="https://user-images.githubusercontent.com/98382954/194713220-9263c62d-46e3-49aa-8ff6-1f127ccb9a3b.PNG">

#### 고려 대상
- `distinct`
- `Set`

#### 의견 조율
- distinct 메소드는 row가 완벽히 일치하는 데이터를 제거하기 때문에 중복 데이터 문제에서 자유로울 수 있다.
  - distinct를 사용하여 중복 제거를 하는 경우 데이터가 메모리에 올라온 상태로 제거하기 때문에 불필요한 데이터 전송과 메모리 사용량 증가라는 단점이 존재한다.
- Set은 자료구조의 특성상 중복을 허용하지 않기에 불필요한 데이터 전송 및 메모리 사용량 증가라는 단점 없이 중복 데이터 문제를 해결할 수 있다.
  - 하지만 자료구조의 특성상 List가 Set보다 효율적일때가 있기 때문에 때에 따라 활용이 불가할 수 있다.

#### 해결 과정
- 인덱스를 기준으로 1:N관계의 entity들을 조회할 경우가 없는 엔티티는 Set자료구조로 바꿔 해결했다.
<img width="100%" height="200" alt="image" src="https://user-images.githubusercontent.com/98382954/194713425-d78d2389-4d76-45ea-8d53-3858320b02ee.png">

- List로 1:N관계의 있는 entity들은 fetchjoin을 하는 상황에서 distinct메소드를 사용하여 중복 데이터를 해결하였다.
<img width="100%" height="300" alt="image" src="https://user-images.githubusercontent.com/98382954/194713473-8ab38375-fa1b-4159-a5ea-d8aaaff8d2bc.PNG">

#### 적용된 모습
<img width="100%" height="500" alt="image" src="https://user-images.githubusercontent.com/98382954/194713502-00e50508-8be0-4150-84c7-cfef11fa3b4b.PNG">

> 적용 모습은 Intellij와 Swagger로 테스트 하는 과정으로 확인했으며 중복 데이터를 해결하였다.

#### 문제상황 2
- 지연 로딩시 성능 최적화를 위해 사용하는 fetchjoin의 경우 1:N관계로 엮여있는 entity들을 2개이상 fetchjoin할 수 없다.
<img width="100%" height="100### " alt="image" src="https://user-images.githubusercontent.com/98382954/194713591-973cb49c-88b7-4534-b0a8-e776ba8f82ad.PNG">

#### 문제 원인
- hibernate는 두개 이상 bag클래스에 fetchjoin하는것을 허용하지 않고 있기 때문에 생긴 문제이다.
- 또한 1:N관계에 있는 entity들을 fetchjoin하는 경우 카테시안 곱 문제에서 헤어나올 수 없기에 상상 이상의 데이터가 생길 수 있으며 최악엔 db가 다운되기도 한다.
  - 1:N관계의 데이터들을 조회하게 되면 부정합 문제가 발생할 수 있는데 이때 여러개의 데이터를 조회하면 정합성 문제또한 해결할 수 없을 것이다.

##### Bag이란?
- 

