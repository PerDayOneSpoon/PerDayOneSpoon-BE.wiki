#### 문제상황1
- 지연로딩시 성능 최적화를 위해 Fetchjoin을 사용하게 되면 카테시안 곱(Cartesian Product)의 문제가 발생한다.
##### 카테시안 곱(Cartesian Product)
- Cartesian Product (카티시안 곱)은 발생가능한 모든 경우의 수의 행이 출력되는 것을 의미한다.

#### 문제 원인
- hibernate는 개발자가 의도하는 것과 달리 자식의 갯수만큼 join하여 데이터를 생성시키기에 중복된 데이터가 발생된다(하단 사진)
<img width="100%" height="80%" alt="image" src="https://user-images.githubusercontent.com/98382954/194713220-9263c62d-46e3-49aa-8ff6-1f127ccb9a3b.PNG">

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
<img width="100%" height="50%" alt="image" src="https://user-images.githubusercontent.com/98382954/194713425-d78d2389-4d76-45ea-8d53-3858320b02ee.png">

- List로 1:N관계의 있는 entity들은 fetchjoin을 하는 상황에서 distinct메소드를 사용하여 중복 데이터를 해결하였다.
<img width="100%" height="70%" alt="image" src="https://user-images.githubusercontent.com/98382954/194713473-8ab38375-fa1b-4159-a5ea-d8aaaff8d2bc.PNG">

#### 적용된 모습
<img width="100%" height="90%" alt="image" src="https://user-images.githubusercontent.com/98382954/194713502-00e50508-8be0-4150-84c7-cfef11fa3b4b.PNG">

> 적용 모습은 Intellij와 Swagger로 테스트 하는 과정으로 확인했으며 중복 데이터를 해결하였다.

#### 문제상황 2
- 지연 로딩시 성능 최적화를 위해 사용하는 fetchjoin의 경우 1:N관계로 엮여있는 entity들을 2개이상 fetchjoin할 수 없다.
<img width="100%" height="100### " alt="image" src="https://user-images.githubusercontent.com/98382954/194713591-973cb49c-88b7-4534-b0a8-e776ba8f82ad.PNG">

#### 문제 원인
- hibernate는 두개 이상 bag클래스에 fetchjoin하는것을 허용하지 않고 있기 때문에 생긴 문제이다.
- 또한 1:N관계에 있는 entity들을 fetchjoin하는 경우 카테시안 곱 문제에서 헤어나올 수 없기에 상상 이상의 데이터가 생길 수 있으며 최악엔 db가 다운되기도 한다.
  - 1:N관계의 데이터들을 조회하게 되면 부정합 문제가 발생할 수 있는데 이때 여러개의 데이터를 조회하면 정합성 문제또한 해결할 수 없을 것이다.

##### Bag이란?
- hibernate에서 list를 취급하는 자료구조이며 순서가 없고 중복을 허용하지 않는 자료구조 이다.(언뜻 Set과같이 보인다.)
  - Set과같이 보이지만 hibernate에선 엄밀히 list는 bag set은 set으로 취급하니 둘은 동일하진 않다.

#### 고려 사안
- `batch size`
- `ordercolumn`
- `set`
- `OrderBy`

#### 의견 조율
- batchsize의 측면
  - batchsize를 사용하게 되면 where절의 쿼리가 날라갈때 size개수를 정해준 것 만큼 부모의 key로 자식들을 조회하게 되며 성능 최적화를 이뤄낼 수 있다.
  - batchsize를 사용하게 됐을 때 적절한 size를 정해줘야 하는 필요성이 생기며 size에 따라 성능최적화를 보장하지 못할 수 있다.
- ordercolumn의 측면
  - 순서를 보장하는 list로 hibernate에서 인식되며 list의 위치(순서)값을 column을 생성시켜 저장한다.
  - 1:N관계일때 이 순서또한 N관계의 entity들에 저장되게 된다.
  - 순서를 보장하며 편해보이지만 N관계의 자식들은 순서를 알 수 없다 -> 1의 entity가 순서를 관리하기 때문이다.
    - 또한 순서를 보장하기 위해 insert하는 경우 순서를 update해야해서 여러번의 쿼리가 날라가게된다. -> 이는 성능 저하로 이어질 것이다.
    - 요소 하나가 변경되어도 순서가 보장되어야 하기 때문에 모든 순서에 update가 날아가기도 한다. -> **엄청난 성능저하로 이어짐**
  - 또한 중간에 순서값이 없다면 null이 저장되기도 하면 이는 NPE의 원인이 된다.
- set의 측면
  - hibernate에선 bag클래스를 2개이상 fetchjoin하는 것이 허용되어 있지 않기에 set으로 관리한다면 이 문제에서 자유로울 수 있다.
    - 중복을 허용하지 않기도 하기 때문인데 이 때문에 set으로 N관계들을 매핑한다면 add할 당시 equals 메소드로 같은지를 검사해야 해서 지연 로딩이 발생한다.
  - 중복을 허용하지 않아 카테시안 곱 문제에서도 자유로울 수 있다.
- orderby의 측면
  - ORDER BY 절을 이용해서 컬렉션을 정렬하는 방법이다. @OrderColumn 처럼 순서용 컬럼을 매핑하지 않아도 된다.
  - N관계를 초기화 할때 orderby의 쓰인 것에 따라 정렬하기 때문에 순서가 보장된다.

#### 의견 결정
- `ordercolumn`은 NPE와 엄청난 성능저하를 발생시키므로 적용하지 않는것으로 결정했다.
- `batch size`는 적절한 size로 개수가 많은 N관계는 fetchjoin으로 적은 개수는 batchsize로 성능 최적화를 이뤄내는것으로 결정했다.
- `set`은 list와 비교하여 성능 저하의 문제도 적용할 당시 알아내지 못했으나 앞으로는 성능과 결부지어 확실할 때에만 적용할 것이다.
- `orderby`는 실전에 적용하기에 앞서 알아보질 못해 테스트 과정을 통해 알아낸 이후 적용할 예정이다.
> **결론은 batchsize로 성능 최적화를 이뤄내 1:N관계에서 bag클래스를 fetchjoin하는것에 해결하기로 결정했다.**

#### 적용된 모습
- entity에 @Batch로 size를 조정하여 각각의 entity에 batchsize를 적용하는 모습이다.
<img width="100%" height="10%" alt="image" src="https://user-images.githubusercontent.com/98382954/194720206-f560af6a-cd8c-48bf-874b-b8a11332d110.PNG">

- yaml설정으로 전역적으로 batchsize를 적용한 모습이다.
<img width="100%" height="10%" alt="image" src="https://user-images.githubusercontent.com/98382954/194720229-0475b91c-7fa4-4e44-8c41-2cc283de3dcd.PNG">

#### 적용된 쿼리
- 1:N관계를 조회하는 경우 in절로 쿼리가 바뀌며 날아가 size의 개수만큼 부모의 key로 조회하여 성능 최적화를 이뤄낸 모습이다.
<img width="100%" height="40%" alt="image" src="https://user-images.githubusercontent.com/98382954/194720278-095855e8-2ff4-4dc3-b42b-02a310f7d344.PNG">

> **사진들은 Intelij 에서 썻던 코드를 일부 발췌했으며 swagger로 테스트한 사진들이다.**



