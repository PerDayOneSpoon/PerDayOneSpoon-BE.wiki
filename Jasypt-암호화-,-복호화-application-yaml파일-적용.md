### Jasypt란?
- Java 의 단방향 암호화와 양방향 암복호화를 돕는 라이브러리이다.
- 특히 스프링과 연계되면서 Properties를 암호화하고 Properties를 가져오는@Bean 활용에 있어서 암호화되어 있는 <br>Properties 값을 자동으로 복호화하는 편리함을 제공하여 많이 활용하고 있다.
#### 도입 이유
- CI & CD 무중단 배포 도입 시 깃 엑션 자동 빌드 환경을 구축 하고 자동 배포 환경을 구축 하기 위해 properties , <br>yaml 파일을 같이 push해서 깃 엑션을 하기 위한 branch에 merge해야 한다.
  - 이때 외부로 유출되어선 안되는 설정 값들(s3 AccessKey, SecretKey)은 자동 배포 환경 시 원격 저장소로 올려야 하나 외부인이 함부로 볼 수 없게 설정 해야 하는 필요성이 생긴다.
  - 설정 값들이 함부로 유출된다면 해킹 , 보안의 위험성이 커지기 때문에 yaml 암,복호화 , 깃 허브 secret등을 이용해 외부로 유출되지 않게 막아야 한다.
#### 문제 해결 시 고려 대안
- `깃 허브 Security 기능`
- `Jasypt 암,복호화 기능`

#### 의견 조율
- **깃 허브 Security** 기능은 사용하려는 설정 값에 따라 일일이 이름과 설정값들을 정해줘야 하는 수고스러움이 생긴다.
  - CI & CD 환경을 구축한 이유는 구축된 환경에서 개발에 집중하기 위한 점이었던 것을 감안하면 일일이 Security에 넣어 사용하는 기능은 맞지 않는다고 판단

#### 의견 결정
- Jasypt로 yaml파일들을 암,복호화하며 CI & CD환경에 맞춰 설정 파일들을 외부에 유출되지 않게 하여 개발에만 집중 할 수 있도록 결정

#### 문제 상황
- Jasypt로 yaml파일들을 암호화 하였으나 복호화 하는 과정에서 실행,build(로컬 기준)에서 복호화 시 등록한 값들을 불러오지 못함
- 무중단 배포 , 서버 배포 시 복호화 하는 과정에서 등록한 값들을 불러오지 못함

#### 해결 과정
- 1. configure 설정
<img width="100%" height="500" alt="image" src="https://user-images.githubusercontent.com/98382954/194705269-13e46059-19b8-4460-943e-f25f36793106.png">
 
> **사진과 같이 설정 파일을 암호화 하기 위한 암호기를 IOC컨테이너 내에 @Bean으로 등록**

- 2. yaml 설정
  - yaml 설정 파일에 등록했던 빈 이름, 설정 , 암호화 당시 설정한 비밀번호를 하단과 같이 기입
<img width="100%" height="350" alt="image" src="https://user-images.githubusercontent.com/98382954/194705202-6704bbcf-8472-494e-a9fc-d3a00c59136c.png">

- 3. yaml 파일에 암호화 한 값들 ENC()안에 넣어 설정
<img width="100%" height="100" alt="image" src="https://user-images.githubusercontent.com/98382954/194705677-6a10b3ea-aa83-4368-8561-51178a8b2524.png">

- 4. yaml 파일에 암호화 한 값들을 복호화 하기 위한 Key를 환경 변수(로컬 기준), 서버 환경 변수에 등록
<img width="100%" height="200" alt="image" src="https://user-images.githubusercontent.com/98382954/194705772-a69718c2-5a2e-4459-ad47-75a2960dfdc1.png">

> **Jasypt는 설정 파일을 암호화 하기 위한 것으로 그 키 또한 외부에 유출되지 않아야 하기에 외부인이 쉽게 접근할 수 없는 곳에 보관해야 한다.**

>> **복호화 하는 과정에서 로컬 , 서버가 읽어올 수 있게 환경 변수 등록하는 것으로 문제 상황을 해결하여 무중단 배포에 맞춰 구축된 환경에서<br> 개발 환경에만 집중할 수 있게 되었다.**