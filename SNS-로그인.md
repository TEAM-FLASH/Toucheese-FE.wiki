## SNS 로그인

### 1. 카카오 로그인

#### 의도
- 카카오 계정을 이용한 간편로그인 기능 제공

#### 구현내용

① **카카오 로그인 인증 코드 추출**
  - 사용자가 카카오 로그인 버튼 클릭 시, 카카오 OAuth 인증 페이지로 리디렉션
  - 로그인 완료 후, 카카오에서 설정된 리다이렉트 URL로 이동하면서 `인증 코드 (Authorization Code)` 제공
  - `window.location.search`를 활용하여 URL에서 인증 코드 추출
  
② **카카오 API를 통한 인증 요청**
  - 추출한 인증 코드를 포함하여 `fetch` API로 **카카오 토큰 발급 API** 호출
  - 응답 데이터에서 액세스 토큰(access_token) 추출
  - 해당 토큰을 사용해 카카오 사용자 정보 요청

<br />

### 2. 구글 로그인 (작업 중)

#### 의도

- 구글 계정을 활용한 간편 로그인 기능 제공<br />

#### 구현내용

① **구글 로그인 인증 코드 추출**
  - 사용자가 구글 로그인 버튼 클릭 시, 구글 OAuth 인증 페이지로 리디렉션
  - 로그인 완료 후, 구글에 설정해 둔 `redirect uri로 이동

```tsx
const handleGoogleLogin = () => {
  const GOOGLE_CLIENT_ID = import.meta.env.VITE_GOOGLE_CLIENT_ID;
  const GOOGLE_REDIRECT_URI = import.meta.env.VITE_GOOGLE_REDIRECT_URI;

  window.location.href = `https://accounts.google.com/o/oauth2/v2/auth?client_id=${GOOGLE_CLIENT_ID}&redirect_uri=${GOOGLE_REDIRECT_URI}&response_type=token&scope=https://www.googleapis.com/auth/userinfo.email https://www.googleapis.com/auth/userinfo.profile`;
};
```

|구글 로그인 버튼 클릭|구글 계정 선택|정보 제공 동의|
| :--: | :--: | :--: |
| <img width="200" src="https://velog.velcdn.com/images/39busy/post/b34cd8d9-58ed-44cb-a185-40fb804a8625/image.png" /> | <img width="200" src="https://velog.velcdn.com/images/39busy/post/36b3ada7-6076-47ad-a43c-c3bdcd144b0f/image.png" /> | <img width="200" src="https://velog.velcdn.com/images/39busy/post/e502b53d-090d-40c5-9be4-94705ec124be/image.png" /> |

 
② **OAuth 2.0 서버 응답 내용을 바탕으로 백엔드에 로그인 요청**
  - 주소창에서 액세스 토큰(access_token) 추출
  - 해당 토큰을 백엔드 API에 전달하여 사용자 정보 요청

```tsx
const parsedHash = new URLSearchParams(window.location.hash.substring(1));
const accessToken = parsedHash.get('access_token');

const handleLogin = async (accessToken: string) => {
  try {
    const response = await fetch(`백엔드 API 주소`, {
      method: 'POST',
      body: JSON.stringify({
        accessToken,
      }),
    });

    const data = await response.json();
    console.log(data);
  } catch (err) {
    console.error(err);
  }
};
```