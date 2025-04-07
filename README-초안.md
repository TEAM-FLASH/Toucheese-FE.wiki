# Toucheese-FE

<img src='https://github-production-user-asset-6210df.s3.amazonaws.com/92114270/430810646-5601ae0a-b773-47c0-b81c-5804fdcb32ce.jpg?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAVCODYLSA53PQK4ZA%2F20250407%2Fus-east-1%2Fs3%2Faws4_request&X-Amz-Date=20250407T062321Z&X-Amz-Expires=300&X-Amz-Signature=5611e0bf049b1969c5e78bfd40ad608c1b427a0bc101e0b45b118b69025cd976&X-Amz-SignedHeaders=host' />

다양한 스튜디오를 한 곳에서 모아보고 비교하며 간편하게 예약할 수 있는 스튜디오 예약 플랫폼

<br />

[터치즈 방문하기](https://toucheese-flash.store/)

```
id : toucheese@gmail.com
pw: 1q2w3e4r1!
```

---

## 프로젝트 소개

터치즈는 멋쟁이사자처럼 스타트업 스테이션 기획안을 바탕으로 개발된 스튜디오 예약 플랫폼으로 사용자가 쉽고 빠르게 원하는 스튜디오를 예약할 수 있도록 돕는 웹 서비스입니다.

프론트엔드 6인, 백엔드 1인, 디자이너 2인, 기획자 1인으로 구성된 팀이 애자일 방식을 기반으로 협업하였습니다.
<br />

| 주요서비스                  | 내용                                                           |
| --------------------------- | -------------------------------------------------------------- |
| **스튜디오 조회 및 필터링** | 지역, 가격, 촬영 컨셉 등 원하는 조건으로 스튜디오 조회 및 비교 |
| **스튜디오 검색**           | 스튜디오 검색, 관심 급상승 스튜디오 정보 제공                  |
| **스튜디오 상세 정보**      | 스튜디오 정보, 촬영 옵션, 포트폴리오, 리뷰 확인                |
| **스튜디오 예약 및 결제**   | 날짜와 시간을 선택하여 예약 및 결제                            |
| **SNS 간편 로그인**         | 카카오, 구글 계정을 활용한 간편 로그인 제공                    |

<br />

---

## 개발기간 및 작업관리

### 1. 개발 기간

```
2024.11.06 ~ 2025.04.18 (총 23주)
```

<br />

### 2. 애자일 방법론 적용

- 6주간 5개의 스프린트를 수행하는 애자일 방법론 적용
- 주 단위 스프린트 계획 수립 후 기획, 디자인, 개발 진행
  - `Jira`를 활용해 스프린트 작업 및 일정 관리
- 스프린트 종료 시
  - 개발 내용 배포, QA 진행
  - 개인/팀 단위 스프린트 회고를 통해 작업 중 개선사항을 다음 스프린트에 반영
- QA사항을 다음 스프린트에 즉각 반영하여 서비스 품질 향상 및 사용자 경험 개선

내용은 괜찮은듯 넘어갈까요

### 3. 이슈 관리 및 코드 리뷰

- `GitHub Issues`를 통해 개발 이슈와 기능 단위의 작업 현황을 관리

  - **How?**
    - 스프린트별 마일스톤을 생성하고, 이슈 번호로 branch를 생성해 개발 진행, 스토리 별 명확한 이슈 템플릿과 라벨링으로 작업 우선순위 설정 및 가시성 확보
    - 스토리별 명확한 이슈 템플릿과 라벨링으로 작업 우선순위 설정 및 가시성 확보
  - **Why?**
    해당 이슈가 어떤 스프린트에 진행된 작업인지 명시, 각 이슈별 작업이 어떻게 진행되고 있는지 파악하기 용이
  - **Result?**
    작업 진행 상황을 빠르게 팔로우하고, 팀원별 작업 내용을 세부적으로 파악할 수 있었음

- `GitHub Pull Requests`를 활용하여 모든 코드에 대해 동료 간 상호 코드 리뷰 진행
  - **How?**
    `Pull Request` 템플릿을 생성하여 작업 내용에 대해 상세한 설명 작성, 팀원 모두 `Pull Request`에 대한 리뷰를 승인해야 dev 브랜치로 병합할 수 있도록 branch 조건 설정
  - **Why?**
    코드 리뷰를 통해 불필요한 코드나 성능 개선이 필요한 부분을 발견하기 용이, 코드의 일관성이나 컨벤션 유지
  - **Result?**
    본인 담당 작업이 아니더라도 전체적으로 내용에 대해 이해하고, 새롭게 적용된 기술을 파악할 수 있었음, 좀 더 나은 코드에 대해 함께 고민할 수 있었음

### 4. AWS 배포 환경 구축 및 관리

- `AWS S3` + `CloudFront`를 활용한 배포 환경 구성
- `GitHub Actions`를 이용한 CD 환경 구현

<br />

---

## 기술 선정 이유

| 기술                      | 활용 방식                                                                                                                                                                                                                        |
| ------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **React**                 | 복잡한 UI 상태 관리를 효율적으로 하기 위해 컴포넌트 기반 개발 방식을 활용하고, 상태 및 UI 렌더링을 최적화했으며, 커스텀 훅을 통해 중복되는 비즈니스 로직을 재사용할 수 있도록 구성함. 이를 통해 코드 유지보수성을 향상시킴.      |
| **TypeScript**            | 프로젝트에서 발생할 수 있는 런타임 오류를 줄이고, API 응답 데이터의 타입을 명확하게 정의하여 예측 가능한 코드 작성을 가능하게 함. 이를 통해 협업 시 코드의 신뢰도를 높이고 디버깅 시간을 단축함.                                 |
| **Emotion**               | 기존 CSS 및 CSS 모듈 대비 스타일의 동적 적용이 용이하며, props 기반 스타일링을 통해 특정 조건에 따라 스타일을 쉽게 변경할 수 있도록 구성함. 또한, 테마를 적용하고 컴포넌트 단위의 스타일 관리를 통해 유지보수성 향상.            |
| **Zustand**               | Redux보다 가볍고 보일러플레이트 코드가 적어, 전역 상태를 직관적으로 관리할 수 있도록 적용함. 또한, 비동기 상태 관리가 간편하여 API 호출 결과를 효율적으로 캐싱 및 공유할 수 있도록 함.                                           |
| **Vitest**                | Vite와의 최적화된 통합 덕분에 테스트 실행 속도가 빠르며, Jest 대비 설정이 간편하고 빌드 성능 저하 없이 테스트가 가능하도록 구성함. 특히, ESM 환경에서 원활하게 작동하여 최신 프로젝트와의 호환성을 높임.                         |
| **React Testing Library** | 단순히 컴포넌트 렌더링이 정상적으로 되는지 확인하는 것이 아니라, 사용자의 실제 행동을 기반으로 UI 테스트를 수행할 수 있도록 활용함. 이를 통해, 버튼 클릭 후 상태 변경, 입력값 검증 등의 사용자 플로우를 검증할 수 있도록 함.     |
| **AWS S3**                | 대용량 파일 저장이 필요했고, 클라이언트에서 직접 업로드하도록 설정하여 서버 부하를 줄이고 성능을 최적화할 수 있도록 구성함. 또한, Signed URL을 활용하여 보안성을 강화하고, 필요에 따라 이미지 최적화 기능과 연계할 수 있도록 함. |
| **AWS CloudFront**        | CDN인 CloudFront를 활용하여 이미지파일, 정적 및 동적 웹 컨텐츠를 배포함으로써 캐싱을 통해 S3 부하를 감소시키고, 엣지 로케이션을 통해 응답속도를 향상시킴.                                                                        |
| **GitHub Actions**        | 배포 과정에서 반복적인 작업을 줄이기 위해 도입하고, PR 단위의 자동 테스트 및 빌드 검증을 통해 코드 안정성을 높이며 배포 속도를 개선함. 이를 통해, 코드 변경 사항이 신속하고 안정적으로 운영 환경에 반영될 수 있도록 구성함.      |

---

## 역할분담

|          | View                                                                                                              | Components                                                                                                                         |
| :------: | ----------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------- |
| **지민** | 스튜디오 검색<br />스튜디오 예약 - 결제<br />마이페이지 - 예약 상세                                               | 카카오 지도 및 공유<br />이미지 스와이퍼<br />모바일 헤더                                                                          |
| **우중** | 스튜디오 상세 - 리뷰<br />스튜디오 상세 - 이미지 모아보기<br />이메일 / 카카오 로그인<br />마이페이지 - 리뷰 작성 | 리뷰 컴포넌트<br />가격 필터링 컴포넌트<br />매장 옵션 컴포넌트<br />별점 입력 컴포넌트<br />인풋 컴포넌트                         |
| **경민** | 스튜디오 상세 - 메뉴<br />스튜디오 상세 - 메뉴 상세<br />마이페이지                                               | 바텀시트<br />스튜디오 예약 하단 고정 버튼<br />예약 카드                                                                          |
| **소정** | 스튜디오 상세 - 포트폴리오<br />스튜디오 예약 - 시간 조회 및 선택<br />마이페이지 - 예약 취소                     | masonry 레이아웃<br />모달<br />딤 모달 내 스와이퍼<br />캘린더 및 시간 선택<br />로딩 컴포넌트<br />에러 컴포넌트                 |
| **희선** | 스튜디오 상세 - 스튜디오 정보 메인<br />이메일 회원가입<br />간편 본인인증<br />유저 정보 및 계정 정보 변경       | 버튼 컴포넌트<br />필터 컴포넌트<br />정렬 및 지역 필터링 컴포넌트                                                                 |
| **진욱** | 홈<br />마이페이지 - 예약 내역                                                                                    | 스튜디오 목록<br />토스트 메시지<br />PC 헤더<br />북마크<br />스튜디오 상세 / 예약 상세 탭<br />스튜디오 조회 / 검색 결과 없음 UI |

<br />

---

## 컴포넌트 및 화면구성

(캡처해서 넣기)
<br />

---

## 기술적 이슈와 해결 과정

### 1. 디자인 시스템 설계

#### 의도

- 전체 컴포넌트에서 공유되는 디자인 요소를 시스템화하여 **반복 작업 최소화**
- 디자인 변경 시 손쉽게 코드 변경이 가능하여 디자이너와 개발자 간의 **협업 효율성 향상**
- 디자인 시스템을 변수로 정의하여 코드 자동완성을 통한 편리한 적용

| Color                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      | Typography                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 |
| -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| <img src="https://private-user-images.githubusercontent.com/109408216/430798432-e89c17d3-9126-4256-bace-e630bb0b4972.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3NDQwMDU1NzgsIm5iZiI6MTc0NDAwNTI3OCwicGF0aCI6Ii8xMDk0MDgyMTYvNDMwNzk4NDMyLWU4OWMxN2QzLTkxMjYtNDI1Ni1iYWNlLWU2MzBiYjBiNDk3Mi5wbmc_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjUwNDA3JTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI1MDQwN1QwNTU0MzhaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT1iZTAyMTBkYTNlMzBlNmVjMjNkNzk4ZThlZWI3ZmNmZTBiYmMxNzQxNjZmOTBiZjA4M2RiYWJlYzNkOWYxYzYzJlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCJ9._3Uzzo-ayZoEdfVMDox-c1KwaMjmpZE-20bifioRXRk" /> | <img src="https://private-user-images.githubusercontent.com/109408216/430798468-641c3475-2c2f-4fb6-a787-8ab85fb7b55a.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3NDQwMDU1NzgsIm5iZiI6MTc0NDAwNTI3OCwicGF0aCI6Ii8xMDk0MDgyMTYvNDMwNzk4NDY4LTY0MWMzNDc1LTJjMmYtNGZiNi1hNzg3LThhYjg1ZmI3YjU1YS5wbmc_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjUwNDA3JTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI1MDQwN1QwNTU0MzhaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT00ZjMwZjg2OTI4YTNlOWU2OTYzNzUyMTJmNTBlMGNkNDE3YzgyMWFlYmMzNzg3MzQzZTgxM2I1YjgxYTI5YjRlJlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCJ9.gNVlLwIzk9c5nbWgGsmZ_GzbCj9kSfst90mTGXlNY90" /> |

#### 구현 내용

1.  스타일 변수화

- 색상, 레이아웃 등 기본 스타일을 변수화하여 일관된 디자인 원칙 설정

  ```js
  const variables = {
    colors: {
      primary: '#FFB40F',
      primary900: '#FE7108',
      primary800: '#FE900C',
      primary700: '#FFA10D',
      primary600: '#FFB40F',
      primary500: '#FFC215',
      primary400: '#FFCB2E',
      primary300: '#FFD652',
      primary200: '#FFE084',
      primary100: '#FFECB4',
      primary50: '#FFF8E1',
    },
    layoutPadding: 'var(--layoutPadding)',
    borderRadius: '.8rem',
    headerHeight: 'var(--headerHeight)',
    maxWidth: 'var(--maxWidth)',
  };
  ```

- 디자이너가 설정한 타이포그래피를 변수화하여 일관된 디자인 설정

  ```js
  export const TypoTitleXsR = css`
    font-size: 1.6rem;
    font-weight: 400;
    line-height: 2.4rem;
    ${mqMin(breakPoints.pc)} {
      font-size: 1.8rem;
      line-height: 2.6rem;
    }
  `;

  export const TypoBodySmSb = css`
    ${mqMin(breakPoints.pc)} {
      font-size: 1.4rem;
      line-height: 2rem;
      font-weight: 600;
    }
  `;

  export const TypoCapSmM = css`
    font-size: 1.2rem;
    font-weight: 500;
    line-height: 1.4rem;
    ${mqMin(breakPoints.pc)} {
      font-size: 1.4rem;
      line-height: 1.6rem;
    }
  `;
  ```

2.  반응형 디자인

- 미디어 쿼리 설정을 통해 다양한 화면 크기에 맞춰 효율적인 반응형 디자인 구현

  ```js
  export const mqMin = (point: string) => `@media (min-width: ${point})`;
  export const mqMax = (point: string) => `@media (max-width: ${point})`;

  export const breakPoints = {
    pc: '1024px',
    moMax: '1023px',
  };
  ```

- rem 단위를 사용하여 루트 폰트 크기를 기준으로 반응형 디자인을 구현하고 다양

#### 개선 내용

- 디자인 시스템 사용 예시

  ```js
  export const SlideImgBox = css`
    background: ${variables.colors.white};
    padding: ${variables.layoutPadding};

    ${mqMin(breakPoints.pc)} {
      background: ${variables.colors.gray900};
    }
  `;
  ```

### 에러 바운더리

#### 의도

- 협업 과정에서 오류 처리가 일관되지 않은 문제를 개선하기 위해 에러 바운더리구현
- 통합적인 오류 관리와 내비게이션 버튼 추가를 통한 **서비스 중단 최소화** 및 **사용자 이탈 방지**

#### 구현 내용

- **렌더링 에러** 처리
  ```js
  // 📍 route.tsx
  const router = createBrowserRouter([
  {
      path: '/',
      element: <Layout />,
      errorElement: <Error />,
  }
  ```
- **비동기적 에러** 처리

  ```js
  // 📍 Query option
  const { data: portfolios, isSuccess } =
    useQuery <
    IPortfolioResponse >
    {
      queryKey: ['portfolio', _id, params.toString()],
      queryFn: fetchPortfolio,
      throwOnError: true, // (➕)
    };
  ```

  ```js
  // 📍 Error throw
  const response = await fetch(url);
  if (!response.ok) throw new Error('Failed to fetch data'); // (➕)
  ```

#### 개선 내용

- 일관되지 않은 오류 처리 통일

  ```js
  // 📍 StudioReview.tsx
  const { data, isLoading, error } = useStudioReviews(_id, selectedMenuId);
  if (isLoading) return <div>로딩중...</div>;
  if (error) return <div>에러가 발생했습니다</div>;
  if (!data) return null;
  ```

  ```js
  // 📍 SelectTime.tsx
  if (!isSuccess)
  return (
      <div css={emptyMessageBox}>
      <EmptyMessage message="오류가 발생했습니다. 잠시 후 다시 시도해주세요." />
      </div>
  );
  }
  ```

### 성능 최적화

### 1. 결제 진행중 사용자 취소 시 로딩 플로우 최적화

#### 의도

**상황**
<br/>
네이버페이는 결제 플로우가 외부에서 진행되어 결제 성공과 취소 모두 동일한 redirectUrl로 이동<br/>

**문제점**
<br/>
① 네이버페이 결제 진행 중 사용자가 결제를 취소하면, 결제 성공과 동일한 페이지가 보여지게 됨<br/>
② 재결제가 가능한 예약페이지로 전환 시 로딩 컴포넌트가 두 번이 표시됨<br/>

이는 결제 취소 후 빠르게 원래 페이지로 복귀하지 못하게 하여, 사용자 전환 흐름에 부정적인 영향을 미치므로 로딩 플로우 해결이 필요

#### 구현방법

① 사용자 결제 취소시에는 `URL 쿼리 파라미터`와 `히스토리 스택`을 활용하여 다시 결제가 가능한 예약 페이지로 이동하도록 구현

```tsx
const location = useLocation();
const query = new URLSearchParams(location.search);
const resultCode = query.get('resultCode');

if (resultCode === 'UserCancel') {
  window.history.go(-2);
  sessionStorage.setItem('skipLoading', 'true');
  return null;
}
```

② 이때 결제 취소 시에도 rediretUrl를 거치기 때문에 로딩 UI가 중복해서 나타남
<br/>

- `sessionStorage`을 활용하여 skipLoading 플래그를 설정<br/>

③ App 컴포넌트에서 sessionStorage의 skipLoading 값을 확인하여, 이 값이 존재할 경우 예약페이지에서의 로딩은 렌더링 되지 않게 처리

```tsx
const [isReady, setIsReady] = useState(false);
const deferredReady = useDeferredValue(isReady);
const skipLoading = sessionStorage.getItem('skipLoading');

useEffect(() => {
  if (!skipLoading) {
    const timer = setTimeout(() => setIsReady(true), 1300);
    return () => clearTimeout(timer);
  } else {
    setIsReady(true);
    sessionStorage.removeItem('skipLoading');
  }
}, [skipLoading]);
```

#### 개선내용

- 불필요한 로딩 중복 제거로 `로딩시간 단축 2600s -> 1300s`
- 원활한 페이지 전환을 통해 사용자 경험 향상

<br/>

#### 2. 리스트 가상화

##### 의도

**`상황`** : 수백 개가 넘는 스튜디오 리스트를 화면에 렌더링<br />
**`처음에 고려한 방법`** : `useInfiniteQuery`를 활용한 무한스크롤 구현<br />
**`문제점`** : 각 스튜디오 당 최대 5개의 이미지가 있는 스튜디오 리스트를 20개씩 DOM에 렌더링 시 렌더링 성능과 초기 로딩 속도 저하<br />
**`해결방안`** : `react-virtuoso` 라이브러리를 활용하여 리스트 가상화<br />

##### 구현방법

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

##### 개선내용

**`개선내용`** : 브라우저 초기 렌더링 시 다음과 같이 렌더링 성능과 초기 로딩 속도 개선<br />

- 네트워크 요청 시간 : **2.13초 -> 0.88초**로 감소
- 리소스 양 : **24.3MB -> 2.5MB**로 감소

<br />

#### 3. 스와이퍼 아이템 최대 3개씩 노출

<img src="https://private-user-images.githubusercontent.com/109408216/430803098-8ce3ed3d-b5a9-4c68-a28b-70223b39cf07.gif?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3NDQwMDU1NzgsIm5iZiI6MTc0NDAwNTI3OCwicGF0aCI6Ii8xMDk0MDgyMTYvNDMwODAzMDk4LThjZTNlZDNkLWI1YTktNGM2OC1hMjhiLTcwMjIzYjM5Y2YwNy5naWY_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjUwNDA3JTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI1MDQwN1QwNTU0MzhaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT0zNTdlMTEzMjAyMGZiYjYzNWI3M2MxZjg1NWE0NzdmMmFkZTU4OWUzYjFiNTUwOGI2MGVkMjM2N2EwN2E0YmJiJlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCJ9.7iaolKmwbANWtambqI_JsmeD_ujp54XjaLNzdlksv6U" />

##### 의도

- 1,000개 이상 리뷰가 등록될 가능성을 고려하여 최대 3개씩 유지되는 스와이퍼 구현

##### 구현 내용

- [전체 코드 바로보기](https://github.com/s0zzang/Toucheese/blob/main/src/components/Swiper/DimSwiper.tsx)
- 슬라이드 초기 세팅

  ```tsx
  const [firstSlide, setFirstSlide] = useState<number>();
  const [lastSlide, setLastSlide] = useState<number>();

  const setIndexByPortfolioId = () => {
    for (let i = 0; i < data.length; i++) {
      slideIndexMap.set(data[i].id, i + 1);
    }
  };

  useEffect(() => {
    setIndexByPortfolioId();
    if (data) {
      setFirstSlide(data[0].id);
      setLastSlide(data[data.length - 1].id);
    }
  }, []);
  ```

- 슬라이드 전환 이벤트

  ```tsx
  const handleChange = (swipe: SwiperClass) => {
    if (!swiperRef || !firstSlide || !lastSlide) return null;
    console.log(swipe, swiperRef.swipeDirection);
    const toNext = swiperRef.swipeDirection === 'next';
    const direction = toNext ? 1 : -1;

    // 첫번째, 마지막 슬라이드에서 슬라이드 변경 금지
    if (selectedId === firstSlide) if (!toNext) return;
    if (selectedId === lastSlide) if (toNext) return;

    // 두번째 슬라이드에서 이전 방향으로 변경된 경우
    if (selectedId === firstSlide + 1 && !toNext) {
      setSelectedId(selectedId, direction);
      swiperRef.slideTo(0, 0, false);
      return;
    }

    setSelectedId(selectedId, direction);
    swiperRef.slideTo(1, 0, false);
  };
  ```

- 렌더링 시 상태 변경
  ```tsx
  useLayoutEffect(() => {
    setSlideSet(getNewSlideSet(selectedId));
    setActiveIndex(slideIndexMap.get(selectedId));
  }, [selectedId]);
  ```

##### 개선 내용

| 모든 슬라이드 렌더링                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     | 슬라이드 최대 3개 렌더링                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| -----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------                                                                                                                                                                                                                                                                                                                                            |
| <img src="https://private-user-images.githubusercontent.com/109408216/430801638-a3010d7b-5dd8-4651-8523-93d0e7a44487.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3NDQwMDU4MjAsIm5iZiI6MTc0NDAwNTUyMCwicGF0aCI6Ii8xMDk0MDgyMTYvNDMwODAxNjM4LWEzMDEwZDdiLTVkZDgtNDY1MS04NTIzLTkzZDBlN2E0NDQ4Ny5wbmc_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjUwNDA3JTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI1MDQwN1QwNTU4NDBaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT1hODlkMjViNjMyNjlhNzU4NzE4NjAxODAxNGIyYjc3ODUxN2U1Y2EwMmNjN2YwMjhhMTNjZDdhZTJhMTlkZjk3JlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCJ9.BkW3zQH1pWGD3NtaHhSZ6YjOL3ISUT8sshqL8vL47Jg"> | <img src="https://private-user-images.githubusercontent.com/109408216/430801798-dee56bdd-dd43-453b-ab75-3e01b2c51416.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3NDQwMDU4MjAsIm5iZiI6MTc0NDAwNTUyMCwicGF0aCI6Ii8xMDk0MDgyMTYvNDMwODAxNzk4LWRlZTU2YmRkLWRkNDMtNDUzYi1hYjc1LTNlMDFiMmM1MTQxNi5wbmc_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjUwNDA3JTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI1MDQwN1QwNTU4NDBaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT00NzdjYzQ0MzA1N2Q3ZWM5MGRjZjFmNmMzOWVjZGY0ZWFmZjYxY2ZjY2RmMjk1ZDRlYmFlYTdhNTcxOWNhNmY5JlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCJ9.-fUOplMS_eR_Nc2gAULOMUvv4_rBDHBBFJStDzS_wl4"> |

- Swiper.js 가상 슬라이드를 활용하여 20개 슬라이드 기준, 렌더링 시간 91% 감소

<br /><br />

#### 4. 유저 접근 환경별 이미지 최적화

##### 의도

**상황**
<br />
서비스의 성능을 높이기 위해 이미지 리소스를 최적화할 필요가 있었음.
사용자 접근 환경(브라우저)에 따라 성능 차이가 발생할 수 있어 환경에 맞춘 이미지 포맷 제공이 필요함.<br />

**문제점**
<br />
`WebP` 포맷은 `JPEG`에 비해 용량이 작고 로딩 속도에 유리하지만,
일부 브라우저에서 지원되지 않음.
`WebP`만 제공할 경우 지원하지 않는 환경에서는 이미지가 표시되지 않거나 깨지는 문제가 발생할 수 있음.<br />

**해결방안**
<br />
사용자의 브라우저가 `WebP`를 지원하는지 감지한 뒤
`WebP`를 지원 여부에 따라 `WebP` 또는 `JPEG`기존 포맷을 로드하도록 로직 설계.<br />

<br />

##### 2) 구현 방법

- `supportsWebP` 함수를 구현하여 `WebP` 지원 여부를 판단함. <br />
  ① `WebP` 포맷의 `Base64` 인코딩 이미지를 불러온 후 <br />
  ② `createImageBitmap`을 사용해 렌더링 가능 여부를 판별<br />
  ③ 성공적으로 처리되면 `WebP` 지원 여부를 `boolean값으로` 설정

- `useEffect`를 사용해 컴포넌트 최초 렌더링 시 `WebP` 지원 여부를 감지하고 상태로 저장
- 이후 이미지 컴포넌트에서 상태값에 따라 적절한 이미지 포맷을 렌더링

<br />

```typescript
/** webP 지원 여부 확인 후 상태값 저장 */
useEffect(() => {
  supportsWebP().then(setIsWebPSupported);
}, []);

/** webP 형식을 지원하고 렌더링 할 수 있는 지 확인 */
const supportsWebP = () => {
  if (!window.createImageBitmap) return Promise.resolve(false);
  const webpData = 'data:image/webp;base64,UklGRh4AAABXRUJQVlA4TBEAAAAvAAAAAAfQ//73v/+BiOh/AAA=';
  return fetch(webpData)
    .then((response) => response.blob())
    .then((blob) => createImageBitmap(blob))
    .then(
      () => true,
      () => false,
    );
};
```

<br />

**`결과물`**

<div>
  <img width="100%" src="https://github-production-user-asset-6210df.s3.amazonaws.com/92114270/430800868-f60912bf-c1ca-41e3-8e17-cf0627223d23.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAVCODYLSA53PQK4ZA%2F20250407%2Fus-east-1%2Fs3%2Faws4_request&X-Amz-Date=20250407T054214Z&X-Amz-Expires=300&X-Amz-Signature=1e5335bd68c21c82554566f512cf3f1e745905c06d910cf900528cac1861c9ac&X-Amz-SignedHeaders=host" />

</div>

<br />

##### 3) 개선 내용

- 평균 이미지 파일 크기를 **321KB → 211KB**로 약 **34% 감소**
- `WebP` 지원 여부를 감지하여 최적화된 이미지 포맷을 자동으로 로드
- 페이지 로딩 속도 향상 및 네트워크 **비용 절감**
- 용자 환경에 맞는 이미지 포맷을 제공하여 더 빠르고 원활한 UX 제공

<br />

### SEO 최적화 및 메타태그 동적 생성

##### 1) 의도

- SPA 환경에서도 검색엔진에 노출되도록 개선

##### 2) 구현 내용

- `React-Helmet` 도입
- **동적 메타태그 설정** 및 **시맨틱 마크업** 적용

##### 3) 개선 내용

- **구글 검색 상위 노출**
- **SNS 공유 시 미리보기 최적화**

<img src="https://private-user-images.githubusercontent.com/34205465/430800453-d4cc3a8c-1e03-4659-8915-1511ba5b0c62.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3NDQwMDU1NzYsIm5iZiI6MTc0NDAwNTI3NiwicGF0aCI6Ii8zNDIwNTQ2NS80MzA4MDA0NTMtZDRjYzNhOGMtMWUwMy00NjU5LTg5MTUtMTUxMWJhNWIwYzYyLnBuZz9YLUFtei1BbGdvcml0aG09QVdTNC1ITUFDLVNIQTI1NiZYLUFtei1DcmVkZW50aWFsPUFLSUFWQ09EWUxTQTUzUFFLNFpBJTJGMjAyNTA0MDclMkZ1cy1lYXN0LTElMkZzMyUyRmF3czRfcmVxdWVzdCZYLUFtei1EYXRlPTIwMjUwNDA3VDA1NTQzNlomWC1BbXotRXhwaXJlcz0zMDAmWC1BbXotU2lnbmF0dXJlPTI4NGMzMzRkNjlmMDZlYzY4NDFmOWUzOTcwZDk2NjQwMWY1OWVjYWYwZjg1ZTdhMmFjMDU3NDljYjY3OTc0YjYmWC1BbXotU2lnbmVkSGVhZGVycz1ob3N0In0.U-7Qz4RwbzmSt7SGaZSNq1nDK20o8ne0xCttDxXLJgc" alt="SEO" width="100%" />

### SNS 로그인

- **카카오 로그인을 통한 간편로그인 기능 제공**

  - **카카오 로그인 인증 코드 추출**
    - 사용자가 카카오 로그인 버튼 클릭 시, 카카오 OAuth 인증 페이지로 리다이렉트.
    - 로그인 완료 후, 카카오에서 설정된 리다이렉트 URL로 이동하면서 `인증 코드 (Authorization Code)` 제공.
    - `window.location.search`를 활용하여 URL에서 인증 코드 추출.
  - **카카오 API를 통한 인증 요청**
    - 추출한 인증 코드를 포함하여 `fetch` API로 **카카오 토큰 발급 API** 호출.
    - 응답 데이터에서 액세스 토큰(access_token) 추출.
    - 해당 토큰을 사용해 카카오 사용자 정보 요청.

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

|                                                구글 로그인 버튼 클릭                                                 |                                                    구글 계정 선택                                                    |                                                    정보 제공 동의                                                    |
| :------------------------------------------------------------------------------------------------------------------: | :------------------------------------------------------------------------------------------------------------------: | :------------------------------------------------------------------------------------------------------------------: |
| <img width="200" src="https://velog.velcdn.com/images/39busy/post/b34cd8d9-58ed-44cb-a185-40fb804a8625/image.png" /> | <img width="200" src="https://velog.velcdn.com/images/39busy/post/36b3ada7-6076-47ad-a43c-c3bdcd144b0f/image.png" /> | <img width="200" src="https://velog.velcdn.com/images/39busy/post/e502b53d-090d-40c5-9be4-94705ec124be/image.png" /> |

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

② 토스트 메시지를 간편하게 호출하고, id에 따라 여러 개의 메시지를 관리할 수 있는 `useToast` 훅 설계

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

#### 4. 바텀시트 구현

##### 1) 의도

- 내부 콘텐츠에 상관없이 일관된 UI/UX 제공
- 내부 콘텐츠의 높이를 기반으로 `top` 값을 동적으로 계산 및 적용

##### 2) 구현방법

- `useRef`를 활용해 바텀시트 컨테이너를 참조 및 내부 콘텐츠 높이 측정
- `ResizeObserver`를 사용하여 초기 렌더링 타이밍 문제를 해결하고, 다양한 콘텐츠가 삽입되어도 일관된 위치 유지
- `overscrollBehavior`를 활용하여 컨텐츠의 터치이벤트가 상위 요소까지 전달되어 바텀시트가 함께 이동하는 현상 개선

**`결과물`**

<div>
 <img width="200" src="https://private-user-images.githubusercontent.com/84115816/430800170-7ed650ea-f5cd-4075-8f88-831d7cfdb600.gif?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3NDQwMDQ3NzIsIm5iZiI6MTc0NDAwNDQ3MiwicGF0aCI6Ii84NDExNTgxNi80MzA4MDAxNzAtN2VkNjUwZWEtZjVjZC00MDc1LThmODgtODMxZDdjZmRiNjAwLmdpZj9YLUFtei1BbGdvcml0aG09QVdTNC1ITUFDLVNIQTI1NiZYLUFtei1DcmVkZW50aWFsPUFLSUFWQ09EWUxTQTUzUFFLNFpBJTJGMjAyNTA0MDclMkZ1cy1lYXN0LTElMkZzMyUyRmF3czRfcmVxdWVzdCZYLUFtei1EYXRlPTIwMjUwNDA3VDA1NDExMlomWC1BbXotRXhwaXJlcz0zMDAmWC1BbXotU2lnbmF0dXJlPWM1NmE1NDFmY2NkMGY5ZmFiYzQxNjNkYTE3YTI1ZTM1MjU5NzBlMDMzODEzN2NlYzg4ZDgxMTFlOGUxZjBiZWYmWC1BbXotU2lnbmVkSGVhZGVycz1ob3N0In0.iY5rO5at08Yfix5olJGKUPDhT1udQ2KkX9dGbxIZw4I" />
</div>

<br />

#### 필터 상태 URL 반영 및 유지 기능 개발

##### 1) 의도

- 필터 결과를 공유 가능하게 하고
- 새로고침 이후에도 상태가 유지되도록 개선

##### 2) 구현 내용

- **쿼리 파라미터**로 필터 상태를 URL에 반영
- **전역 상태와 동기화되는 Hook** 설계 및 구현

```js
import { create } from 'zustand';

interface FilterStore {
  minPrice: string;
  maxPrice: string;
  sortBy: string;
  selectedServices: string[];
  setMinPrice: (price: string) => void;
  setMaxPrice: (price: string) => void;
  setSelectedServices: (services: string[]) => void;
  resetFilter: () => void;
  setSortBy: (sortBy: string) => void;
}

export const useFilterStore = create<FilterStore>((set) => ({
  minPrice: '',
  maxPrice: '',
  selectedServices: [],
  sortBy: '',
  setMinPrice: (price) => set({ minPrice: price }),
  setMaxPrice: (price) => set({ maxPrice: price }),
  setSelectedServices: (services) => set({ selectedServices: services }),
  setSortBy: (sort) => set({ sortBy: sort }),
  resetFilter: () => set({ minPrice: '', maxPrice: '', selectedServices: [] }),
}));

```

##### 3) 개선 내용

- **복잡한 컴포넌트 트리를 전역으로 관리**
- **재사용 가능한 필터 시스템 구축**

<br />

### 사용자 입력 검증 NPM 라이브러리 개발

##### 1) 의도

입력 검증 로직을 각기 다른 정규 표현식으로 관리했으나, 가독성·일관성 부족 및 유지보수의 어려움이 존재

![test](https://www.notion.so/1a1047c27d53815a80e5c152781bdbb3?pvs=4#1ba047c27d5380ce876dfa0070068b84)

##### 2) 구현 내용

- 정규 표현식을 기반으로 한 **동적 검증 함수 개발 및 NPM 배포** (180+ 다운로드)

**사용 전**

```js
<Input
  labelName="이메일(아이디)"
  type="email"
  placeholder="toucheese@gmail.com"
  register={register('email', {
    required: '이메일을 입력해주세요',
    pattern: {
      value: /^[A-Z0-9._%+-]+@[A-Z0-9.-]+\.[A-Z]{2,}$/i,
      message: '올바른 이메일 주소를 입력해주세요.',
    },
  })}
  error={errors.email?.message?.toString()}
/>
```

**사용 후**

```js
const emailPattern = createEmailRegex();
// validation 설정 부분
const passwordPattern = createPasswordRegex({
  minLength: 8,
  uppercase: true,
  lowercase: true,
  digits: true,
  specialChar: true,
});

<Input
  labelName="이메일(아이디)"
  type="email"
  placeholder="toucheese@gmail.com"
  register={register('email', {
    required: '이메일을 입력해주세요',
    pattern: {
      value: new RegExp(emailPattern),
      message: '올바른 이메일 주소를 입력해주세요.',
    },
  })}
  error={errors.email?.message?.toString()}
/>;
```

- 복잡한 정규표현식을 직접 조작하지 않아도 되며 중앙에서 관리가 가능해짐
- 어떤 조건이 pattern이 등록되어 있는지 명시적으로 확인 가능해짐

##### 3) 개선 내용

- 전 프로젝트에 **일관된 검증 UX 제공**
- **DX 및 유지보수성** 향상
- **재사용성** 높은 구조로 개선

---

## 7. 팀원 소개 (임시)

### 1. 프론트엔드

|                                                       박지민                                                        |                                                                                                                                                                                                                                                                                                                                                                                                                윤우중                                                                                                                                                                                                                                                                                                                                                                                                                | 이경민                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |
| :-----------------------------------------------------------------------------------------------------------------: | :----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------: | :----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| <img src="https://github.com/ChatNull/frankmap/assets/84115816/8d17df8e-0da1-4c92-863a-da87705460ec" width="100" /> | <img src="https://private-user-images.githubusercontent.com/84115816/392803654-71b7af19-6b20-471c-abd0-1241eea97f19.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3NDQwMDY1NzEsIm5iZiI6MTc0NDAwNjI3MSwicGF0aCI6Ii84NDExNTgxNi8zOTI4MDM2NTQtNzFiN2FmMTktNmIyMC00NzFjLWFiZDAtMTI0MWVlYTk3ZjE5LnBuZz9YLUFtei1BbGdvcml0aG09QVdTNC1ITUFDLVNIQTI1NiZYLUFtei1DcmVkZW50aWFsPUFLSUFWQ09EWUxTQTUzUFFLNFpBJTJGMjAyNTA0MDclMkZ1cy1lYXN0LTElMkZzMyUyRmF3czRfcmVxdWVzdCZYLUFtei1EYXRlPTIwMjUwNDA3VDA2MTExMVomWC1BbXotRXhwaXJlcz0zMDAmWC1BbXotU2lnbmF0dXJlPTc4NmJkZGQyMGVkZGVkYzRhMWQ1NmExMjVhYmFmZmI3ZTQxMDVhYmU2MTE1NDExMjRmZWU0M2UyZGNlYzA0M2MmWC1BbXotU2lnbmVkSGVhZGVycz1ob3N0In0.krLJf0DgJEWJb9O9jDNraChvUYyz3jBLMtR2RWzqbjQ" width="100" /> | <img src="https://private-user-images.githubusercontent.com/84115816/392802136-73348a54-53be-4c41-ba72-bdd60d9d8077.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3NDQwMDY1NzEsIm5iZiI6MTc0NDAwNjI3MSwicGF0aCI6Ii84NDExNTgxNi8zOTI4MDIxMzYtNzMzNDhhNTQtNTNiZS00YzQxLWJhNzItYmRkNjBkOWQ4MDc3LnBuZz9YLUFtei1BbGdvcml0aG09QVdTNC1ITUFDLVNIQTI1NiZYLUFtei1DcmVkZW50aWFsPUFLSUFWQ09EWUxTQTUzUFFLNFpBJTJGMjAyNTA0MDclMkZ1cy1lYXN0LTElMkZzMyUyRmF3czRfcmVxdWVzdCZYLUFtei1EYXRlPTIwMjUwNDA3VDA2MTExMVomWC1BbXotRXhwaXJlcz0zMDAmWC1BbXotU2lnbmF0dXJlPTAyZDc2NzU4OTc3MWFjNzc5MTgyNWUwOWM1ODI3NjNmODQ4YmNkNmQwOWI5ZWVjYjRmYjczNTAyZmI4NWY1ZjYmWC1BbXotU2lnbmVkSGVhZGVycz1ob3N0In0.InKybNQsKC-FO0unPezmoHqvDF_Ow_7QxwgAb7a23_g" width="100" /> |
|                                       [@aksenmi](https://github.com/aksenmi)                                        |                                                                                                                                                                                                                                                                                                                                                                                           [@woojoung1217](https://github.com/woojoung1217)                                                                                                                                                                                                                                                                                                                                                                                           | [@kyungmim](https://github.com/kyungmim)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |

|                                                       이소정                                                        |                                                       전희선                                                        | 정진욱                                                                                                              |
| :-----------------------------------------------------------------------------------------------------------------: | :-----------------------------------------------------------------------------------------------------------------: | :------------------------------------------------------------------------------------------------------------------ |
| <img src="https://github.com/ChatNull/frankmap/assets/84115816/8d17df8e-0da1-4c92-863a-da87705460ec" width="100" /> | <img src="https://github.com/ChatNull/frankmap/assets/84115816/3e777bdf-5e7f-47e3-a0dd-afe0a2fed078" width="100" /> | <img src="https://github.com/ChatNull/frankmap/assets/84115816/b9cd199b-61df-403b-a2c5-28ec85f5ae35" width="100" /> |
|                                       [@s0zzang](https://github.com/s0zzang)                                        |                                       [@heesun2](https://github.com/heesun2)                                        | [@JWJung-99](https://github.com/JWJung-99)                                                                          |

---

### 2. 백엔드

|                                                       고기욱                                                        |
| :-----------------------------------------------------------------------------------------------------------------: |
| <img src="https://github.com/ChatNull/frankmap/assets/84115816/8d17df8e-0da1-4c92-863a-da87705460ec" width="100" /> |
|                                        [@kokiuk](https://github.com/kokiuk)                                         |

---

### 3. 디자이너

|                                                       김고은                                                        |                                                       홍지희                                                        |
| :-----------------------------------------------------------------------------------------------------------------: | :-----------------------------------------------------------------------------------------------------------------: |
| <img src="https://github.com/ChatNull/frankmap/assets/84115816/8d17df8e-0da1-4c92-863a-da87705460ec" width="100" /> | <img src="https://github.com/ChatNull/frankmap/assets/84115816/3e777bdf-5e7f-47e3-a0dd-afe0a2fed078" width="100" /> |
|                                       [@skygoeu](https://github.com/skygoeu)                                        |                                      [@Heee3333](https://github.com/Heee3333)                                       |
