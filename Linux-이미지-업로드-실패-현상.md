### 문제 상황
- 우분투 환경에서 성공했던 이미지 업로드가 리눅스 환경에서 실패하는 현상이 발생했다.
  - 리눅스 환경에서 서버를 배포할 당시 파일을 생성 , 변경하는 경우 권한이 필요하여 생기는 문제였다.
<img width="100%" height="350" alt="image" src="https://user-images.githubusercontent.com/98382954/194708119-f75de426-b7d9-4cfa-90be-435bbd211ae0.png">

#### 고려 대상
- `파일 권한 부여`
- `파일 생성 없이 이미지 업로드 방식으로 수정`

#### 의견 조율
- spring에서 파일을 업로드 하는 방식은 MultipartFile이라는 클래스로 client에서 파일을 받아 s3로 업로드 할 수 있는 형태인 File형태를 생성하여 이미지를 저장, 및 업로드 하는 형태를 갖추고 있다.
  - s3로 업로드 할 당시 MultipartFile은 업로드 할 수 없는 형식이기에 형식을 바꿔 이미지를 저장하고 업로드 하는 방식을 취한 것인데<br> linux에선 이 과정에서 문제가 생겼고 업로드가 되지 않아 리눅스 내 저장 폴더 , 파일에 권한을 주어 해결하려고 했었다.
> **파일을 업로드 하는 과정에서 부산물로 생기는 파일 때문에 생기는 문제로서 권한을 주어 해결하는 것은 근본적인 해결책이 아니라고 판단**

#### 의견 결정
- MultipartFile클래스로서 업로드 할 수 있는 방식(objectMetadeta)을 이용하며 부산물로 생기는 file클래스를 없애는 방식으로 해결하고자 결정했다.

#### 해결 방안
- MultipartFile클래스로 받은 파일을 File클래스 변경 없이 ObjectMetadeta를 이용하여 s3로 업로드 하는 방식을 취했다.
<img width="100%" height="200" alt="image" src="https://user-images.githubusercontent.com/98382954/194708913-e08f9216-eb03-48ef-82f1-738d5b43dfb0.png">
   
- 이미지 리사이징 과정에서 필연적으로 생길 수 밖에 없는 File클래스 생성을 없애고 stream에 저장한 뒤 MuitipartFile클래스로 반환하여 해결했다.
<img width="100%" height="200" alt="image" src="https://user-images.githubusercontent.com/98382954/194708942-f71d3ad8-64b0-4f9f-8c71-ffccb9c2f75c.png">

