# 13주차 Web Performance / Cache

키워드: Browser Cache, Cache-Control, Lazy Loading, Code Splitting, Web Vitals, Debounce/Throttle

## Browser Cache

- 한 번 받은 리소스를 브라우저에 저장해두고 다음 요청 때 재사용함
- 저장 위치: 메모리 캐시, 디스크(HTTP 캐시), Service Worker 캐시
- 브라우저 캐시는 private, CDN·프록시는 여러 사용자가 같이 쓰는 shared 캐시임
  - 사용자별 응답은 private으로 설정
- fresh면 서버에 안 묻고 바로 사용, stale이면 서버에 재검증 요청
- 재검증 헤더: `ETag` ↔ `If-None-Match`, `Last-Modified` ↔ `If-Modified-Since`
  - 안 바뀌었으면 304(본문 없이 캐시 재사용), 바뀌었으면 200 + 새 데이터
- `Cache-Control`이 없으면 브라우저가 `Last-Modified`를 보고 유효 기간을 임의로 추정함

## Cache-Control

- 서버가 응답에 붙여서 캐시 규칙을 정하는 헤더

| 값 | 뜻 |
|---|---|
| `max-age=N` | N초 동안 fresh |
| `no-cache` | 저장은 하되 쓸 때마다 재검증 |
| `no-store` | 저장 자체를 안 함 |
| `private` / `public` | 브라우저에만 저장 / CDN 저장 허용 |
| `immutable` | fresh 동안은 새로고침해도 재검증 안 함 |

- 주의: `no-cache`도 캐시에 저장은 함. 저장 안 하는 건 `no-store`
- 자주 쓰는 조합

```text
index.html              no-cache                       최신 번들 이름 받으려고 매번 재검증
app.3f9a1c.js           max-age=31536000, immutable    1년 캐시
/api/me                 private, no-store              사용자별 응답
```

- 빌드할 때 파일 내용이 바뀌면 해시도 바뀌어서 아예 다른 URL로 요청 → 캐시 삭제 없이 갱신 (cache busting)

## Lazy Loading

- 당장 화면에 안 보이는 이미지·컴포넌트는 필요해지는 시점에 로드
- img, iframe은 `loading="lazy"` 속성으로 브라우저가 알아서 처리함
- 직접 구현할 땐 `IntersectionObserver` 사용
  - scroll 이벤트에서 `getBoundingClientRect()`로 위치를 계속 읽으면 강제 레이아웃이 반복되는 문제 (11주차)
- 첫 화면의 큰 이미지(LCP 대상)에 lazy를 걸면 오히려 LCP가 늦어지는 원인 → 이건 반대로 `fetchpriority="high"`
- width/height 없이 넣으면 이미지가 늦게 뜨면서 아래 요소를 밀어내는 CLS 원인

```html
<img src="hero.webp" width="1200" height="600" fetchpriority="high" alt="">
<img src="card.webp" width="300" height="200" loading="lazy" alt="">
```

## Code Splitting

- 번들 하나에 다 넣으면 첫 화면에 안 쓰는 JS까지 다운로드, 파싱, 실행함 → 그동안 메인 스레드 점유
- `import()`로 불러온 모듈은 번들러가 별도 chunk로 분리함
- React는 `lazy` + `Suspense`

```jsx
const Chart = lazy(() => import('./Chart'));

<Suspense fallback={<Spinner />}>
  <Chart />
</Suspense>
```

- 효과가 제일 큰 건 라우트 단위 분리. 그다음이 차트·에디터·모달처럼 가끔 쓰는 무거운 컴포넌트
- 너무 잘게 나누면 요청 수 증가, 클릭 시점에 로딩 대기 → 다음에 쓸 건 `prefetch`로 미리 받아두는 방식
- tree shaking은 다른 개념. 안 쓰는 코드를 빌드에서 지우는 것이고, code splitting은 쓰는 코드를 나눠서 나중에 받는 것

## Web Vitals

| 지표 | 뜻 | good 기준 |
|---|---|---|
| LCP | 화면에서 가장 큰 이미지·텍스트가 그려진 시점 | 2.5초 이하 |
| INP | 클릭·입력 후 다음 화면이 그려질 때까지 걸린 시간 | 200ms 이하 |
| CLS | 레이아웃이 예상치 못하게 밀린 정도 | 0.1 이하 |

- 2024년 3월부터 Core Web Vitals의 FID가 INP로 교체
- 판정은 75번째 백분위 기준. 방문의 75%가 기준 안이어야 good
- LCP 느릴 때 확인 순서: 서버 응답(TTFB) → 렌더링 막는 CSS/JS → 이미지 크기·로드 시점
- INP는 대부분 긴 작업이 메인 스레드를 잡고 있어서 생기는 문제. 무거운 이벤트 핸들러, 큰 리렌더링부터 확인
- Lighthouse는 실제 클릭을 안 해서 INP 측정 불가 → 실사용 데이터는 `web-vitals` 라이브러리로 수집

## Debounce / Throttle

- scroll, resize, input 이벤트는 초당 수십 번 발생 → 매번 API 호출이나 계산을 하면 메인 스레드 부담
- debounce: 이벤트가 멈추고 일정 시간 지나면 한 번 실행. 검색어 자동완성, 입력값 검증
- throttle: 일정 간격마다 최대 한 번 실행. 스크롤 위치 체크, 드래그

```text
event     xxxxxxxxxx......
debounce  ...............o   마지막 이벤트 후 300ms
throttle  o...o...o.......   200ms마다 한 번
```

```js
function debounce(fn, delay) {
  let timer;
  return (...args) => {
    clearTimeout(timer);
    timer = setTimeout(() => fn(...args), delay);
  };
}

function throttle(fn, interval) {
  let last = 0;
  return (...args) => {
    const now = Date.now();
    if (now - last < interval) return;
    last = now;
    fn(...args);
  };
}
```

- 둘 다 클로저로 `timer`, `last`를 기억함 (8주차)
- 위 throttle은 마지막 이벤트를 버리는 방식. lodash throttle은 마지막 호출(trailing)도 실행함
- React 컴포넌트 안에서 렌더마다 `debounce()`를 새로 만들면 타이머도 매번 새로 생겨서 동작 안 함 → `useMemo`나 `useRef`로 같은 함수 유지

## 참고

- [MDN HTTP caching](https://developer.mozilla.org/en-US/docs/Web/HTTP/Caching)
- [web.dev Web Vitals](https://web.dev/articles/vitals)
- [web.dev INP](https://web.dev/articles/inp)
- [React lazy](https://react.dev/reference/react/lazy)
