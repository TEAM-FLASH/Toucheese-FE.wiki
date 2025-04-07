### 토스트(Toast) 메시지

#### 의도

- **`상황`** : 사용자에게 간단한 메시지를 전달할 수 있는 토스트 메시지 구현<br />
- **`처음에 고려한 방법`** : Modal과 같은 방식으로 Toast 메시지 호출<br />
- **`문제점`** : DOM 트리 상에서 CSS 스타일 중복 등 예기치 못한 변수 발생<br />
- **`해결방안`** : React의 createPortalAPI를 활용<br />

#### 구현내용

- **`구현방법`**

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

    <img width="50%" src="https://github.com/user-attachments/assets/7ba6a54d-9353-4c01-baa6-2e72a2d66031" />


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

- **`결과물`**

  <img width="200" src="https://github.com/user-attachments/assets/18a97ae6-7e2f-421f-ab14-de071c7b7828" />
