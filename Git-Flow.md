# Source Tree

Git Flow Plugin을 설치해서 CLI 환경에서 Git Flow를 적용할 수 있지만 Source Tree에서 제공하는 Git Flow 기능을 이용하면 좀 더 쉽게 Git Flow를 적용할 수 있을 것 같아서 해당 내용에 대해 정리한다.

Source Tree를 이용하면 git flow를 적용할 Repository에 master, dev 브랜치를 자동으로 만들고, 작업이 완료된 feature 브랜치를 자동으로 삭제하고 dev 브랜치로 merge할 수 있어 편리하다.

## 간단 사용법

GitHub remote 저장소가 이미 생성되었다는 가정에서 진행한다.

1. Remote 저장소를 Local로 Clone
  ![image](https://user-images.githubusercontent.com/47937211/97313856-6f8dc100-18aa-11eb-9cf3-d6ae2925f643.png)

2. `깃 플로우...` 버튼을 눌러 Git Flow 저장소를 초기화한다.
  ![image](https://user-images.githubusercontent.com/47937211/97314161-c2677880-18aa-11eb-9ebc-8dc2cae5c3fb.png)
  ![image](https://user-images.githubusercontent.com/47937211/97314368-fb075200-18aa-11eb-8d39-16490711c8f3.png)<br>
  제품 브랜치의 기본값은 `master`이지만 현재 repository의 default 브랜치가 `main`이기 때문에 제품 브랜치를 main으로 설정했다. Git Flow를 초기화한 후에는 `dev` 브랜치를 remote 저장소에 반영하기 위해 먼저 push를 해준다.

3. `깃 플로우...` 버튼을 눌러 새 기능 추가를 눌러 작업할 `feature` 브랜치를 생성한다.
  ![image](https://user-images.githubusercontent.com/47937211/97314986-94366880-18ab-11eb-8a08-b3cae8d251bf.png)
    
  - 새 기능 추가
    - 기본적으로 feature/로 시작하는 브랜치를 `develop` 브랜치로부터 만든다.

  ![image](https://user-images.githubusercontent.com/47937211/97315793-6998df80-18ac-11eb-9e2c-99d559937823.png)
  ![image](https://user-images.githubusercontent.com/47937211/97316101-b977a680-18ac-11eb-896e-36adc9c2d3f3.png)<br>
  회원 가입 기능을 만들기 위해 `feature/register` 브랜치를 생성한다.

4. 유효한 단위로 작업을 진행, 커밋한 이후에 기능 구현을 완료했다면 `기능 마무리`를 한다.
  - add
    ![image](https://user-images.githubusercontent.com/47937211/97317189-e37d9880-18ad-11eb-9e88-49920fc36f11.png)
  - commit: 커밋 메시지를 작성하고 커밋한다.
    ![image](https://user-images.githubusercontent.com/47937211/97317415-20498f80-18ae-11eb-82f0-365083a73f6f.png)
  - 기능 마무리: 해당 feature 브랜치를 develop 브랜치로 merge한 후에 자동으로 삭제한다.
    ![image](https://user-images.githubusercontent.com/47937211/97317570-4838f300-18ae-11eb-9d9f-546fb13aebd5.png)
    ![image](https://user-images.githubusercontent.com/47937211/97317862-9cdc6e00-18ae-11eb-8d35-ce7a35ec0945.png)

5. develop 브랜치를 remote로 push한다.
  ![image](https://user-images.githubusercontent.com/47937211/97318085-d7460b00-18ae-11eb-8b7f-cce20fb5df59.png)

6. Pull Request를 보내 리뷰를 진행한 후에 develop 브랜치를 main 브랜치로 merge한다.
  ![image](https://user-images.githubusercontent.com/47937211/97318416-33a92a80-18af-11eb-8ba5-4dad4ecc0fe7.png)

## 출처
- https://duzi077.tistory.com/270