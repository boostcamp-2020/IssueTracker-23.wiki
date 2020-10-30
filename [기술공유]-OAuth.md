# OAuth

OAuth 2.0 is the industry-standard protocol for authorization. OAuth 2.0 focuses on client developer simplicity while providing specific authorization flows for web applications, desktop applications, mobile phones, and living room devices. This specification and its extensions are being developed within the IETF OAuth Working Group.

### '서드파티 계정을 사용한 로그인'의 장점

**사용자 입장**

1. 단일 계정으로 여러 가지 서비스 사용 가능

2. 계정, 비밀번호 파편화 없이 하나의 계정 정보만 기억하면 됨

3. 제 3서비스 간편가입 가능

**앱, 웹사이트 개발자 입장**

1. 복잡한 인증과정 구현 불필요

2. 그로 인한 서비스 비용 절감

3. 사용자 편의성 증대

### 역할 용어(RFC)

- Client (My service)
- Resource Owner (User)
- Resource Server (3rd party service) + Authorization Server

### 과정

```
     +--------+                               +---------------+
     |        |--(A)- Authorization Request ->|   Resource    |
     |        |                               |     Owner     |
     |        |<-(B)-- Authorization Grant ---|               |
     |        |                               +---------------+
     |        |
     |        |                               +---------------+
     |        |--(C)-- Authorization Grant -->| Authorization |
     | Client |                               |     Server    |
     |        |<-(D)----- Access Token -------|               |
     |        |                               +---------------+
     |        |
     |        |                               +---------------+
     |        |--(E)----- Access Token ------>|    Resource   |
     |        |                               |     Server    |
     |        |<-(F)--- Protected Resource ---|               |
     +--------+                               +---------------+
```

```
   //RFC 문서 해석
	 (A)  Client가 resource owner에게 authorization 요청
				직접 요청할 수도 있고 Authorization server를 거쳐 요청할 수도 있다 

   (B)  Client가 authorization grant를 받는데 이는 resource owner의 권한 보증서임
				이 보증서에 grant type이 있는데 4가지중에 하나로 결정됨
				grant type은 client가 authorization 요청 방식과 authorization server가
				지원하는 type에 의해 결정됨

   (C)  Client가 access token을 authorizaiton server에 요청함
				Authorization grant이용

   (D)  유효한 grant이면 access token을 넘겨줌

   (E)  Client는 Resource server에서 access token으로 인증하고 보호된 데이터를 요청함
				
   (F)  유효한 token이면 데이터를 넘겨줌

```

**Register**

- Client 는 Service Provider(Facebook, Google..)에게 OAuth인증을 요청하는데, 이 과정을 Register라고 하고 서비스마다 등록 과정이 다르다.
- Register시 APP정보에 Client id, Client Secret, Redirect URL을 등록한다.

**Grant**

- Grant를 받기 위해 유저에게 요청(로그인 버튼)
- 유저가 로그인 버튼을 클릭하면 Authorization server에서 로그인 되어 있는지 확인. 안되어 있다면 로그인 화면을 띄우고 로그인 하도록 유도한다.
- 유저가 Client로 부터 가져온 Client id와 Redirect URL이 Client가 사전에 등록한 정보와 일치하는지 확인.
- 유저에게 Client에서 요청한 권한(Scope)을 허용할지 묻는다.
- Authorization server에 유저가 허용한 scope 저장
- Authorization server가 유저를 authorization code(query)를 포함하여 Client가 등록한 redirect URL로 보냄

**Grant to Access Token**

- Client는 authorization code를 이용해서 Access Token을 요청함
- Authorization server는 Client id, Client secret, Redirect URL, Authorization code 모두 확인하고 발급함
- Client 와 Authorization server 모두 Authorization code는 지우고 Token정보를 기록함

Service Provider는 OAuth 인증 성공의 결과물로 'Access Token'을 Client에 발급한다.

Client에서 Service Provider의 리소스를 요청 할 때 'Access Token' 정보를 함께 포함해 요청하고 Service Provider는 해당 Access Token의 유효성을 검증해 정상적인 Access Token일때만 요청을 수락한다.

### 규칙

1. Access Token에는 유효기간이 있어 기간 만료전 갱신하거나 만료 후 다른 Access Token을 재발급 받아야한다. (갱신에 Refresh Token이 필요함)

2. Access Token에는 Client 정보가 포함되어있어 해당 서비스에서만 AccessToken을 사용할 수 있다.

3. Access Token에는 유저(로그인한 유저)로 부터 허가받은 권한 목록이 포함되어 있어, 해당 권한으로 접근 가능한 리소스만 사용할 수 있다.

### ex) Google의 Access Token 정보

```
{
    "issued_to": "532271504370-ong5eja069e8b20fvr74qs9l7kjjo6tt.apps.googleusercontent.com",
    "audience": "532271504370-irf3thlpul1n5cpvqnr9868g3eo5790k.apps.googleusercontent.com",
    "user_id": "117470807292575050213",
    "expires_in": 2906,
    "email": "rohjk93test@gmail.com",
    "email_verified": true,
    "issuer": "https://accounts.google.com",
    "issued_at": 1557657774,
    "scope":"https://www.googleapis.com/auth/youtube"
}
```

1. issued_to : 액세스 토큰의 사용자인 애플리케이션의 ID ([Google APIs console](https://code.google.com/apis/console?hl=ko#access)의 Client ID)

2. expires_in : 토큰이 만료되기까지 남은 시간(초)

3. user_id 및 email : OAuth 인증 받은 유저 정보

4. scope : 유저가 액세스 권한을 부여한 범위 목록

### Refresh Token

Access Token받을 때 같이 받음

Access Token이 만료되면 Refresh Token을 이용해 다시 발급 받음

### 참고

[OAuth 2.0 - OAuth](https://oauth.net/2/)

[RFC 6749 - The OAuth 2.0 Authorization Framework](https://tools.ietf.org/html/rfc6749)

['구글로 로그인' OAuth 인증 적용하기 1. OAuth 인증이란](https://jkroh.tistory.com/entry/%EA%B5%AC%EA%B8%80%EB%A1%9C-%EB%A1%9C%EA%B7%B8%EC%9D%B8-OAuth-%EC%9D%B8%EC%A6%9D-%EC%82%AC%EC%9A%A9%ED%95%98%EA%B8%B0-1-OAuth-%EC%9D%B8%EC%A6%9D%EC%9D%B4%EB%9E%80)

[WEB2 - OAuth 2.0 - 생활코딩](https://opentutorials.org/course/3405)

[NAVER D2](https://d2.naver.com/helloworld/24942)