# Toucheese-FE

## 1. 프로젝트 소개 (임시)

---

## 2. 개발기간 및 작업관리 (임시)

---

## 3. 개발기간 및 작업관리 (임시)

---

## 4. 역할분담 (임시)

|          | View                                                                                                              | Components                                                                                                                         |
| :------: | ----------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------- |
| **지민** | 스튜디오 검색<br />스튜디오 예약 - 결제<br />마이페이지 - 예약 상세                                               | 카카오 지도 및 공유<br />이미지 스와이퍼<br />모바일 헤더                                                                          |
| **우중** | 스튜디오 상세 - 리뷰<br />스튜디오 상세 - 이미지 모아보기<br />이메일 / 카카오 로그인<br />마이페이지 - 리뷰 작성 | 리뷰 컴포넌트<br />가격 필터링 컴포넌트<br />매장 옵션 컴포넌트<br />별점 입력 컴포넌트<br />인풋 컴포넌트                         |
| **경민** | 스튜디오 상세 - 메뉴<br />스튜디오 상세 - 메뉴 상세<br />마이페이지                                               | 바텀시트<br />스튜디오 예약 하단 고정 버튼<br />예약 카드                                                                          |
| **소정** | 스튜디오 상세 - 포트폴리오<br />스튜디오 예약 - 시간 조회 및 선택<br />마이페이지 - 예약 취소                     | masonry 레이아웃<br />모달<br />딤 모달 내 스와이퍼<br />캘린더 및 시간 선택<br />로딩 컴포넌트<br />에러 컴포넌트                 |
| **희선** | 스튜디오 상세 - 스튜디오 정보 메인<br />이메일 회원가입<br />간편 본인인증<br />유저 정보 및 계정 정보 변경       | 버튼 컴포넌트<br />필터 컴포넌트<br />정렬 및 지역 필터링 컴포넌트                                                                 |
| **진욱** | 홈<br />마이페이지 - 예약 내역                                                                                    | 스튜디오 목록<br />토스트 메시지<br />PC 헤더<br />북마크<br />스튜디오 상세 / 예약 상세 탭<br />스튜디오 조회 / 검색 결과 없음 UI |

---

## 5. 컴포넌트 및 화면구성 (임시)

---

## 6. 기술적 이슈와 해결 과정 (임시)

### 이모션 사용

### 에러 바운더리

### 성능 최적화

#### 2. 리스트 가상화

##### 1) 의도

**`상황`** : 수백 개가 넘는 스튜디오 리스트를 화면에 렌더링<br />
**`처음에 고려한 방법`** : `useInfiniteQuery`를 활용한 무한스크롤 구현<br />
**`문제점`** : 각 스튜디오 당 최대 5개의 이미지가 있는 스튜디오 리스트를 20개씩 DOM에 렌더링 시 렌더링 성능과 초기 로딩 속도 저하<br />
**`해결방안`** : `react-virtuoso` 라이브러리를 활용하여 리스트 가상화<br />

##### 2) 구현방법

**`라이브러리 선정 이유`** : 개발 당시의 다운로드 수, 필요한 기능 제공 여부 등을 고려하여 선택

<div>
  <img width="50%" src="https://private-user-images.githubusercontent.com/84115816/430773188-fa4fe53a-b2d9-4be8-a27f-f1ae925e3cac.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3NDM5OTU1NTAsIm5iZiI6MTc0Mzk5NTI1MCwicGF0aCI6Ii84NDExNTgxNi80MzA3NzMxODgtZmE0ZmU1M2EtYjJkOS00YmU4LWEyN2YtZjFhZTkyNWUzY2FjLnBuZz9YLUFtei1BbGdvcml0aG09QVdTNC1ITUFDLVNIQTI1NiZYLUFtei1DcmVkZW50aWFsPUFLSUFWQ09EWUxTQTUzUFFLNFpBJTJGMjAyNTA0MDclMkZ1cy1lYXN0LTElMkZzMyUyRmF3czRfcmVxdWVzdCZYLUFtei1EYXRlPTIwMjUwNDA3VDAzMDczMFomWC1BbXotRXhwaXJlcz0zMDAmWC1BbXotU2lnbmF0dXJlPTg0ZGU4ZjYzYmM1MGMzNDU5NzZlMDNjMTJhMGQyNzc5NjIyZWRiNGMxMTRkYzUzMGNiNjcwNTlkODk1YmRhNTcmWC1BbXotU2lnbmVkSGVhZGVycz1ob3N0In0.GPnsidQQ_tjzohizmBVcfS8PUJLCk-4zopjnkXuveAw" />
</div>

**`구현방법`**

① API 요청을 통해 한 번에 20개의 스튜디오 리스트를 fetch<br />
② `react-virtuoso`의 특성을 활용해 DOM에는 화면에 보여지는 부분만 Painting하여 메모리 최적화<br />
③ 스크롤이 최하단에 도달하면 추가로 스튜디오 정보를 불러와 렌더링<br />

**`결과물`**

<div>
 <img width="50%" src="https://github.com/user-attachments/assets/ccf1e617-18f7-445c-99e5-90972b018313" />
</div>

<br />

##### 3) 개선내용

**`개선내용`** : 브라우저 초기 렌더링 시 다음과 같이 렌더링 성능과 초기 로딩 속도 개선<br />

- 네트워크 요청 시간 : **2.13초 -> 0.88초**로 감소
- 리소스 양 : **24.3MB -> 2.5MB**로 감소

<br />

### SEO 최적화 및 메타태그 동적 생성

### SNS 로그인

#### 2. 구글 로그인 (작업 중)

##### 1) 의도

**`상황`** : 사용자에게 구글 계정을 활용한 간편 로그인 기능 제공<br />
**`방법`** : Front-end 측면의 소셜 로그인 구현 방법을 파악하고, 구글 로그인 환경 구성<br />

##### 2) 구현방법

**`구현방법`**
① 로그인 페이지에서 Google OAuth 2.0 서버로 리디렉션

```tsx
const handleGoogleLogin = () => {
  const GOOGLE_CLIENT_ID = import.meta.env.VITE_GOOGLE_CLIENT_ID;
  const GOOGLE_REDIRECT_URI = import.meta.env.VITE_GOOGLE_REDIRECT_URI;

  window.location.href = `https://accounts.google.com/o/oauth2/v2/auth?client_id=${GOOGLE_CLIENT_ID}&redirect_uri=${GOOGLE_REDIRECT_URI}&response_type=token&scope=https://www.googleapis.com/auth/userinfo.email https://www.googleapis.com/auth/userinfo.profile`;
};
```

|                                          구글 로그인 버튼 클릭                                           |                                              구글 계정 선택                                              |                                              정보 제공 동의                                              |
| :------------------------------------------------------------------------------------------------------: | :------------------------------------------------------------------------------------------------------: | :------------------------------------------------------------------------------------------------------: |
| <img src="https://velog.velcdn.com/images/39busy/post/b34cd8d9-58ed-44cb-a185-40fb804a8625/image.png" /> | <img src="https://velog.velcdn.com/images/39busy/post/36b3ada7-6076-47ad-a43c-c3bdcd144b0f/image.png" /> | <img src="https://velog.velcdn.com/images/39busy/post/e502b53d-090d-40c5-9be4-94705ec124be/image.png" /> |

② OAuth 2.0 서버 응답 처리 후 백엔드로 로그인 POST 요청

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

<br />

### UI/UX 고려

#### 2. 토스트(Toast) 메시지

##### 1) 의도

**`상황`** : 사용자에게 간단한 메시지를 전달할 수 있는 토스트 메시지 구현<br />
**`처음에 고려한 방법`** : Modal과 같은 방식으로 Toast 메시지 호출<br />
**`문제점`** : DOM 트리 상에서 CSS 스타일 중복 등 예기치 못한 변수 발생<br />
**`해결방안`** : React의 createPortalAPI를 활용<br />


##### 2) 구현방법

**`구현방법`**

① `root` 영역이 아닌 **`toast-portal`**이라는 다른 영역(`div`)에 컴포넌트를 렌더링

```tsx
import { createPortal } from 'react-dom';
...
const Toast = () => {
  // 토스트 전역 상태 불러오기
  const toasts = useToastStore((state) => state.toasts);
  // 생성한 toast-portal DOM
  const element = document.getElementById('toast-portal') as HTMLElement;

  // 토스트 메시지가 존재할 때만 'toast-portal'에 추가
  return createPortal(
    toasts.length > 0 && (
      <div>
        {toasts.map(({ id, content }) => (
          <div key={id}>
            {content}
          </div>
        ))}
      </div>
    ),
    element,
  );
};

export default Toast;
```

<div>
  <img width="300" src="https://private-user-images.githubusercontent.com/84115816/430720072-428dbe35-f017-481e-977e-ffe5ee41ecac.gif?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3NDM5NTY2OTcsIm5iZiI6MTc0Mzk1NjM5NywicGF0aCI6Ii84NDExNTgxNi80MzA3MjAwNzItNDI4ZGJlMzUtZjAxNy00ODFlLTk3N2UtZmZlNWVlNDFlY2FjLmdpZj9YLUFtei1BbGdvcml0aG09QVdTNC1ITUFDLVNIQTI1NiZYLUFtei1DcmVkZW50aWFsPUFLSUFWQ09EWUxTQTUzUFFLNFpBJTJGMjAyNTA0MDYlMkZ1cy1lYXN0LTElMkZzMyUyRmF3czRfcmVxdWVzdCZYLUFtei1EYXRlPTIwMjUwNDA2VDE2MTk1N1omWC1BbXotRXhwaXJlcz0zMDAmWC1BbXotU2lnbmF0dXJlPTZkYjVjZDAzZDhiYzljOTcyZGNhNmYwMzgwMGU5MGY3YTRjNzAyYWRlYmY5NDVkOWNkMjQ0OWFhZjM0ZmVlMjUmWC1BbXotU2lnbmVkSGVhZGVycz1ob3N0In0.ny9jhsk6DjOEFWBOOWatrsW9uDD9Dnp9bANlfgTSpeg" />
</div>

② 토스트 메시지를 간편하게 호출하고, id에 따라 여러 개의 메시지를 관리할 수 있는 <code style="color: #FF576B;">useToast</code> 훅 설계

```tsx
// useToast 훅
const useToast = () => {
  const { setToast, removeToast } = useToastStore();

  // 토스트 메시지를 3초 동안 실행
  const openToast = (content: string) => {
    const newToast: ToastType = {
      id: Date.now(),
      content,
    };

    setToast(newToast);

    setTimeout(() => {
      removeToast(newToast.id);
    }, 3000);
  };

  return openToast;
};

// 토스트 호출
const openToast = useToast();

<button type="button" onClick={() => openToast('토스트가 클릭되었습니다!')}>
  토스트 클릭
</button>;
```

**`결과물`**

<div>
  <img width="200" src="https://private-user-images.githubusercontent.com/84115816/430718667-4318195a-8e42-4cdb-b1dd-e71e693c7c65.gif?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3NDM5NTU0NjksIm5iZiI6MTc0Mzk1NTE2OSwicGF0aCI6Ii84NDExNTgxNi80MzA3MTg2NjctNDMxODE5NWEtOGU0Mi00Y2RiLWIxZGQtZTcxZTY5M2M3YzY1LmdpZj9YLUFtei1BbGdvcml0aG09QVdTNC1ITUFDLVNIQTI1NiZYLUFtei1DcmVkZW50aWFsPUFLSUFWQ09EWUxTQTUzUFFLNFpBJTJGMjAyNTA0MDYlMkZ1cy1lYXN0LTElMkZzMyUyRmF3czRfcmVxdWVzdCZYLUFtei1EYXRlPTIwMjUwNDA2VDE1NTkyOVomWC1BbXotRXhwaXJlcz0zMDAmWC1BbXotU2lnbmF0dXJlPTUwNDE2ZjM4MTJiMWI5NmMyN2IwMjgyMmNkNmU3ZGI0NDFkNWY2NjcyNTgwMmU5MTY0ZjhhODg2NGViYWVhMDMmWC1BbXotU2lnbmVkSGVhZGVycz1ob3N0In0.P_OoRDblPpeDc-Q8Gvlfn8EsmG40HDJKgVh9q-3Ooto" />
</div>

<br />

---

## 7. 팀원 소개 (임시)
