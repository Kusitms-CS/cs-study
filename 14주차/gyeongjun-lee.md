# 14주차 - 종합 CS 모의면접 (Frontend)

1~13주차에 정리한 내용을 바탕으로, 실제 면접처럼 **질문 → 답변 → 꼬리질문** 순서로 연습할 수 있게 정리했다.

- 답변은 말로 30초~1분 안에 끝낼 수 있는 길이로 작성
- 꼬리질문은 앞 답변에서 자연스럽게 이어지는 방향으로 구성
- 각 질문 끝에 관련 주차를 적어 두어 부족한 부분을 다시 찾아볼 수 있게 함

---

## 1. JavaScript

### Q1. 클로저가 무엇인가요?

> 함수가 자신이 만들어진 위치의 렉시컬 환경을 기억해서, 바깥 함수의 실행이 끝난 뒤에도 그 변수에 접근할 수 있는 것입니다. 값을 복사하는 게 아니라 변수 자체를 참조하기 때문에, 나중에 그 변수가 바뀌면 바뀐 값이 보입니다.

**→ 실무에서는 어디에 쓰나요?**

> 외부에서 직접 바꿀 수 없는 상태를 만들 때 씁니다. 예를 들어 debounce는 클로저로 `timer` 변수를 기억해서 이전 예약을 취소합니다. React의 이벤트 핸들러나 커스텀 Hook도 렌더링 시점의 props와 state를 클로저로 기억합니다.

**→ 클로저 때문에 생기는 문제는 없나요?**

> 두 가지가 있습니다. 첫째, 클로저가 참조하는 변수는 GC가 회수하지 못해서, 큰 객체를 붙잡은 이벤트 리스너나 타이머를 정리하지 않으면 메모리 누수가 생깁니다. 둘째, React에서 `useEffect(..., [])` 안의 `setInterval` 콜백이 첫 렌더링의 state만 계속 보는 Stale Closure 문제가 있습니다.

**→ Stale Closure는 어떻게 해결하나요?**

> 렌더링마다 state 변수가 새로 만들어지는데, 오래된 콜백이 첫 렌더링의 변수를 참조하고 있어서 생기는 문제입니다. 이전 값 기준으로 바꾸는 경우라면 `setCount(prev => prev + 1)`처럼 함수형 업데이트를 쓰는 게 가장 단순하고, 그 외에는 의존성 배열에 값을 넣거나 `useRef`로 최신 값을 읽습니다.

관련: 3주차 Memory Leak, 8주차 Closure, 13주차 Debounce

---

### Q2. `let`, `const`는 호이스팅이 되나요?

> 됩니다. 실행 컨텍스트가 만들어질 때 `var`, `let`, `const`, 함수 선언 모두 먼저 기록됩니다. 차이는 초기화인데, `var`는 `undefined`로 초기화되어 선언 전에 접근해도 에러가 나지 않고, `let`과 `const`는 선언문이 실행되기 전까지 초기화되지 않아서 접근하면 `ReferenceError`가 납니다. 이 구간을 TDZ라고 합니다.

**→ 그럼 TDZ는 왜 있는 건가요?**

> 선언 전에 변수를 쓰는 실수를 에러로 바로 드러내기 위해서입니다. `var`처럼 조용히 `undefined`가 들어가면 버그를 찾기 어렵기 때문입니다.

관련: 8주차 Hoisting, Execution Context

---

### Q3. `this`는 어떻게 정해지나요?

> 일반 함수의 `this`는 작성한 위치가 아니라 호출 방식으로 정해집니다. `obj.method()`처럼 메서드로 호출하면 점 앞의 객체, `new`로 호출하면 새 인스턴스, `call`·`apply`·`bind`를 쓰면 지정한 객체입니다. 그냥 `fn()`으로 호출하면 strict mode에서는 `undefined`입니다.

**→ 화살표 함수는요?**

> 화살표 함수는 자신의 `this`가 없고 바깥 스코프의 `this`를 그대로 씁니다. 그래서 콜백 안에서 바깥 `this`를 유지할 때 유용하지만, 객체의 메서드를 화살표 함수로 만들면 그 객체를 가리키지 않습니다.

**→ 메서드를 `setTimeout`에 넘기면 `this`가 사라지는 이유는요?**

> `setTimeout(user.hello)`는 함수만 넘기는 것이라 나중에 일반 함수로 호출되어 점 앞의 객체 정보가 없어지기 때문입니다. `() => user.hello()`처럼 감싸거나 `user.hello.bind(user)`로 고정합니다.

관련: 8주차 this

---

### Q4. 다음 코드의 출력 순서는요?

```js
console.log(1);
setTimeout(() => console.log(2));
Promise.resolve().then(() => console.log(3));
console.log(4);
```

> `1 → 4 → 3 → 2`입니다. 동기 코드인 1과 4가 먼저 실행되고, Call Stack이 비면 Event Loop가 Microtask Queue를 먼저 전부 비우기 때문에 Promise 콜백인 3이 실행됩니다. `setTimeout` 콜백은 Macrotask라서 그다음에 실행됩니다.

**→ Event Loop 한 바퀴를 설명해 주세요.**

> Task Queue에서 작업을 하나 꺼내 실행하고, 끝나면 Microtask Queue를 빌 때까지 전부 실행합니다. 그다음 필요하면 브라우저가 화면을 렌더링하고, 다시 다음 Task로 넘어갑니다.

**→ 그럼 긴 작업 중간에 `await Promise.resolve()`를 넣으면 화면이 갱신되나요?**

> 안 됩니다. `await` 이후 코드는 Microtask로 이어지는데, Microtask는 현재 Task가 끝나기 전에 전부 실행되기 때문에 렌더링 기회가 생기지 않습니다. 화면에 차례를 넘기려면 `setTimeout`이나 `scheduler.yield()`로 Task 경계를 만들어야 합니다.

관련: 9주차 Event Loop, Microtask/Macrotask, Long Task

---

### Q5. 서로 관계없는 API 두 개를 호출할 때 `await`를 두 번 쓰면 어떤 문제가 있나요?

> 두 번째 요청이 첫 번째 요청이 끝날 때까지 기다려서 불필요하게 느려집니다. 의존 관계가 없으면 `Promise.all([fetchA(), fetchB()])`로 동시에 보내고 둘 다 끝날 때까지 기다립니다.

**→ 하나가 실패해도 나머지 결과는 받고 싶다면요?**

> `Promise.all`은 하나라도 실패하면 즉시 실패하기 때문에, `Promise.allSettled`를 써서 각 요청의 성공·실패 결과를 모두 받습니다.

**→ 검색창에서 응답 순서가 꼬이는 문제는 어떻게 막나요?**

> 응답은 보낸 순서대로 온다는 보장이 없어서, 늦게 온 예전 응답이 최신 결과를 덮어쓸 수 있습니다. `useEffect` cleanup에서 `ignore` 플래그를 세우거나 `AbortController`로 이전 요청을 취소해서 마지막 요청의 결과만 반영합니다.

관련: 9주차 Promise, async/await, Race Condition

---

## 2. Browser

### Q6. 주소창에 URL을 입력하면 화면이 보이기까지 어떤 일이 일어나나요?

> 먼저 DNS로 도메인의 IP를 찾고, TCP 연결과 HTTPS라면 TLS 핸드셰이크를 한 뒤 HTTP 요청을 보냅니다. 응답으로 HTML을 받으면 파싱해서 DOM을 만들고, CSS로 CSSOM을 만들어 둘을 합친 Render Tree를 만듭니다. 그다음 Layout으로 위치와 크기를 계산하고, Paint로 그리기 명령을 만들고, Raster로 픽셀로 바꾼 뒤 Composite로 레이어를 합쳐 화면에 표시합니다.

**→ 그 과정에서 첫 화면을 늦추는 요소는 뭔가요?**

> CSS는 CSSOM이 완성될 때까지 렌더링을 막고, 일반 `<script>`는 HTML 파싱을 멈춥니다. 그래서 첫 화면에 필요한 CSS는 작게 유지하고, 스크립트는 `defer`나 `type="module"`로 불러옵니다.

**→ `async`와 `defer`의 차이는요?**

> 둘 다 HTML 파싱과 동시에 다운로드합니다. `async`는 다운로드가 끝나는 즉시 실행해서 순서가 보장되지 않고, `defer`는 HTML 파싱이 끝난 뒤 문서 순서대로 실행합니다. 그래서 DOM을 다루는 앱 코드는 `defer`, 분석 스크립트처럼 독립적인 코드는 `async`가 맞습니다.

관련: 4주차 DNS·TCP, 5주차 HTTPS, 10주차 Critical Rendering Path

---

### Q7. Reflow와 Repaint의 차이는요?

> Reflow는 요소의 위치나 크기가 바뀌어 Layout부터 다시 계산하는 것이고, Repaint는 위치는 그대로이고 색 같은 겉모습만 바뀌어 Paint부터 다시 하는 것입니다. Reflow가 일어나면 Repaint도 따라오기 때문에 Reflow가 더 비쌉니다.

**→ 애니메이션에 `top`보다 `transform`을 쓰라는 이유는요?**

> `top`을 바꾸면 매 프레임 Reflow와 Repaint가 일어나지만, `transform`과 `opacity`는 별도 레이어에서 Composite 단계만으로 처리할 수 있습니다. Composite와 Raster는 메인 스레드 밖에서 처리되기 때문에 JavaScript가 바빠도 애니메이션이 부드럽습니다.

**→ 그럼 `will-change`를 많이 쓰면 좋은가요?**

> 아닙니다. 레이어마다 래스터화된 비트맵을 GPU 메모리에 들고 있어야 해서, 레이어가 너무 많으면 오히려 느려집니다. 실제로 움직이는 요소에만, 필요한 동안만 적용합니다.

**→ 코드에서 Reflow를 불필요하게 일으키는 경우가 있나요?**

> 스타일을 바꾼 직후 `offsetHeight`나 `getBoundingClientRect()` 같은 레이아웃 값을 읽으면, 브라우저가 최신 값을 주기 위해 그 자리에서 Layout을 강제로 실행합니다. 반복문 안에서 쓰기와 읽기를 번갈아 하면 매번 Layout이 일어나는 Layout Thrashing이 되므로, 읽기를 먼저 모아서 하고 쓰기는 그다음에 합니다.

관련: 10주차 Layout·Paint·Composite·Rasterize, 11주차 Reflow·Repaint

---

## 3. React

### Q8. Virtual DOM을 쓰면 왜 빠른가요?

> 항상 빠른 건 아닙니다. 비교 작업 자체도 비용이라, 필요한 DOM만 정확히 바꾸는 직접 조작이 이론적으로는 더 빠릅니다. Virtual DOM의 가치는 개발자가 상태에 따른 화면만 선언하면, 이전 트리와 비교해서 바뀐 부분만 모아 DOM에 반영해 주기 때문에 선언형으로 작성해도 충분히 빠르다는 점입니다.

**→ 비교는 어떻게 하나요?**

> 트리를 완벽하게 비교하면 O(n³)이라, React는 두 가지 가정으로 O(n)에 비교합니다. 타입이 다르면 하위 트리를 통째로 새로 만들고, 리스트는 `key`로 같은 항목을 구분합니다.

**→ `key`에 배열 index를 쓰면 안 되는 이유는요?**

> 항목이 앞에 추가되거나 순서가 바뀌면 index가 밀려서 React가 다른 항목을 같은 요소로 착각합니다. 그러면 입력값이나 체크 상태가 엉뚱한 줄에 남는 버그가 생깁니다. 그래서 데이터의 고유 id처럼 바뀌지 않는 값을 씁니다.

관련: 11주차 Virtual DOM, Reconciliation

---

### Q9. 컴포넌트는 언제 리렌더링되나요?

> 자신의 state가 바뀔 때, 부모가 리렌더링될 때, 구독 중인 Context 값이 바뀔 때입니다. 특히 부모가 렌더링되면 props가 그대로여도 자식은 기본적으로 다시 렌더링됩니다. 여기서 렌더링은 화면을 그리는 게 아니라 컴포넌트 함수를 다시 호출하는 것이고, 결과가 같으면 실제 DOM은 바뀌지 않습니다.

**→ 불필요한 리렌더링은 어떻게 줄이나요?**

> 먼저 구조로 해결합니다. state를 실제로 쓰는 컴포넌트로 내리거나, 무거운 컴포넌트를 `children`으로 넘겨서 state 변경의 영향을 받지 않게 합니다. 그래도 필요하면 Profiler로 실제 느린 곳을 찾은 뒤 `React.memo`를 적용합니다.

**→ `memo`를 썼는데도 계속 리렌더링된다면요?**

> `memo`는 props를 얕게 비교하기 때문에, 렌더링마다 새로 만들어지는 객체나 함수를 넘기면 매번 다르다고 판단합니다. 넘기는 객체는 `useMemo`, 함수는 `useCallback`으로 유지해야 `memo`가 효과가 있습니다.

**→ `setState` 직후 `console.log`로 찍으면 이전 값이 나오는 이유는요?**

> state 업데이트는 다음 렌더링을 예약하는 것이고, 지금 실행 중인 함수의 state 변수는 이번 렌더링 시점의 값으로 고정되어 있기 때문입니다. React 18부터는 여러 `setState`를 모아서 한 번에 렌더링하는 Automatic Batching도 적용됩니다.

관련: 8주차 Stale Closure, 11주차 React Rendering, 리렌더링 최적화

---

## 4. Rendering Architecture

### Q10. CSR과 SSR의 차이와 선택 기준은요?

> CSR은 거의 빈 HTML을 받은 뒤 브라우저가 JS를 실행해 화면을 만드는 방식이라, 서버가 단순하고 전환이 빠르지만 첫 화면이 늦고 SEO에 불리합니다. SSR은 요청마다 서버가 완성된 HTML을 만들어 보내서 첫 화면과 SEO에 유리하지만 서버 부하가 큽니다. 로그인 후 쓰는 대시보드는 CSR, 검색 노출이 중요한 상품 상세는 SSR, 잘 안 바뀌는 블로그나 문서는 SSG가 맞습니다.

**→ SSR이면 화면이 보이자마자 바로 클릭할 수 있나요?**

> 아닙니다. HTML은 보이지만 JS가 로드되어 Hydration이 끝나야 이벤트 핸들러가 연결됩니다. 그래서 JS 번들이 크면 화면은 보이는데 버튼이 반응하지 않는 구간이 생깁니다.

**→ Hydration Mismatch는 왜 생기고 어떻게 해결하나요?**

> 서버와 브라우저의 첫 렌더링 결과가 다를 때 생깁니다. `new Date()`, `Math.random()`, `typeof window` 분기처럼 양쪽에서 다른 값을 만드는 코드가 대표적인 원인입니다. 브라우저에서만 알 수 있는 값은 `useEffect`로 Hydration 이후에 반영하고, 시간대처럼 환경에 따라 다른 값은 서버에서 확정해서 넘깁니다.

관련: 12주차 CSR/SSR/SSG, Hydration

---

### Q11. Server Component와 SSR은 같은 건가요?

> 다릅니다. SSR은 HTML을 서버에서 만드는 렌더링 방식이고, Server Component는 어떤 컴포넌트를 서버에서만 실행할지 나누는 개념입니다. Server Component는 코드가 브라우저 번들에 포함되지 않아 JS 크기와 Hydration할 양이 줄어듭니다.

**→ 그럼 Client Component는 CSR인가요?**

> 아닙니다. Client Component도 서버에서 HTML로 먼저 렌더링된 뒤 브라우저에서 Hydration됩니다. `"use client"`는 "이 컴포넌트부터는 브라우저에서도 실행된다"는 경계 표시입니다.

**→ `"use client"`는 어디에 두는 게 좋나요?**

> 그 파일이 import하는 컴포넌트도 모두 Client Component가 되기 때문에, 버튼이나 폼처럼 상호작용이 필요한 가장 작은 단위에 둡니다. 데이터 조회와 정적인 화면은 Server Component로 남겨 둡니다.

관련: 12주차 Server/Client Component

---

## 5. Web Performance

### Q12. Core Web Vitals를 설명해 주세요.

> 로딩을 보는 LCP, 반응성을 보는 INP, 시각적 안정성을 보는 CLS입니다. 좋음 기준은 각각 2.5초 이하, 200ms 이하, 0.1 이하이고, 실제 사용자 방문의 75번째 백분위수로 평가합니다.

**→ LCP가 느리면 어떻게 개선하나요?**

> 원인에 따라 다릅니다. 서버 응답이 느리면 캐시나 SSG를 검토하고, 렌더링 차단 리소스가 많으면 CSS를 줄이고 스크립트에 `defer`를 씁니다. LCP 요소가 이미지라면 `loading="lazy"`를 빼고 `fetchpriority="high"`나 `preload`로 먼저 받게 하고, 크기를 최적화합니다.

**→ INP는요?**

> INP는 클릭이나 입력 후 다음 화면이 그려지기까지의 시간이라, 메인 스레드를 오래 붙잡는 Long Task가 주요 원인입니다. 무거운 작업은 나눠서 중간에 양보하고, 불필요한 리렌더링을 줄이고, 연속 이벤트에는 debounce나 throttle을 적용하고, Code Splitting으로 실행할 JS 양을 줄입니다.

관련: 9주차 Long Task, 10주차 CRP, 13주차 Web Vitals·Lazy Loading·Code Splitting

---

### Q13. 정적 리소스 캐시 전략은 어떻게 세우나요?

> 빌드할 때 파일 이름에 내용 해시가 붙는 JS·CSS는 `max-age=31536000, immutable`로 1년 동안 캐시합니다. 내용이 바뀌면 이름이 바뀌니까 오래 캐시해도 문제가 없습니다. 반면 진입점인 `index.html`은 `no-cache`로 매번 서버에 확인해서 항상 새 파일 목록을 받게 합니다.

**→ `no-cache`와 `no-store`의 차이는요?**

> `no-cache`는 저장은 하되 쓸 때마다 서버에 재검증하는 것이고, 바뀌지 않았으면 304로 본문 없이 재사용합니다. `no-store`는 저장 자체를 하지 않습니다.

**→ 배포 후 일부 사용자에게 화면 오류가 났다면 어떤 원인을 의심하나요?**

> Code Splitting을 쓰는 경우, 배포 전에 페이지를 열어 둔 사용자가 이미 지워진 옛 chunk를 요청해서 404가 나는 ChunkLoadError를 의심합니다. 이전 빌드 파일을 일정 기간 남겨 두고, chunk 로드에 실패하면 한 번만 새로고침해서 새 HTML을 받게 합니다.

관련: 5주차 HTTP Cache, 13주차 Cache-Control, 배포 캐시 전략

---

### Q14. Debounce와 Throttle의 차이는요?

> Debounce는 이벤트가 멈춘 뒤 마지막 한 번만 실행하고, Throttle은 이벤트가 이어지는 동안 일정 간격마다 최대 한 번 실행합니다. 검색어 자동완성은 Debounce, 스크롤 위치 추적이나 무한 스크롤 감지는 Throttle이 맞습니다.

**→ React 컴포넌트 안에서 debounce를 쓸 때 주의할 점은요?**

> 컴포넌트 안에서 그냥 `debounce(...)`를 호출하면 렌더링마다 새 함수와 새 타이머가 만들어져서 debounce가 동작하지 않습니다. `useMemo`나 `useRef`로 같은 함수를 유지하고, 언마운트될 때 타이머를 정리합니다.

관련: 8주차 Closure, 13주차 Debounce/Throttle

---

## 6. 공통 CS와 이어지는 질문

### Q15. 로그인 상태는 어떻게 유지하나요?

> HTTP는 Stateless라서 요청마다 사용자를 식별할 정보를 보내야 합니다. 서버에 세션을 저장하고 Cookie로 세션 ID를 주고받는 방식과, 서명된 JWT를 보내는 방식이 있습니다.

**→ 토큰은 어디에 저장하나요?**

> `localStorage`는 간단하지만 XSS가 생기면 JavaScript로 바로 읽힙니다. 그래서 access token은 짧게 메모리에 두고, refresh token은 `HttpOnly`, `Secure`, `SameSite` Cookie에 두는 방식을 많이 씁니다. 다만 Cookie는 자동으로 전송되므로 CSRF 방어를 함께 해야 합니다.

**→ access token이 만료되어 여러 요청이 동시에 401을 받으면요?**

> 요청마다 refresh를 보내면 refresh token 회전 시 충돌할 수 있어서, 진행 중인 refresh Promise를 공유해 갱신을 한 번만 하고 나머지 요청은 그 결과를 기다리게 합니다.

관련: 5주차 Stateless, 7주차 Cookie/Session·JWT·Token 저장 방식, 9주차 Promise

---

### Q16. CORS 에러가 나면 프론트엔드에서 해결할 수 있나요?

> 근본적으로는 서버가 해결해야 합니다. CORS는 브라우저가 SOP 때문에 막은 교차 출처 응답을, 서버가 `Access-Control-Allow-Origin` 같은 헤더로 허용해 주는 정책이기 때문입니다. 개발 환경에서는 dev server 프록시로 같은 출처처럼 요청을 보내서 우회할 수 있습니다.

**→ 요청 전에 OPTIONS 요청이 먼저 가는 이유는요?**

> `Authorization` 헤더나 JSON `POST`처럼 단순 요청 조건을 벗어나면, 브라우저가 실제 요청 전에 서버가 이 method와 header를 허용하는지 먼저 묻는 Preflight 요청을 보내기 때문입니다.

**→ Cookie를 함께 보내려면요?**

> 클라이언트에서 `credentials: "include"`를 설정하고, 서버는 `Access-Control-Allow-Credentials: true`와 함께 허용 origin을 정확히 지정해야 합니다. 이때 `Access-Control-Allow-Origin: *`는 쓸 수 없습니다.

관련: 7주차 SOP·CORS·Preflight

---

## 마무리: 스스로 점검하기

- 답변이 정의만 말하고 끝나지 않는지, "왜 그런지"와 "실무에서 어떻게 다루는지"까지 이어지는지
- 꼬리질문으로 한 단계 더 들어갔을 때 막히는 지점이 어디인지
- 막힌 질문은 관련 주차 문서로 돌아가 다시 확인하기
