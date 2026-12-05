# 13주차 - Web Performance / Cache

## 1. Browser Cache

- **브라우저 캐시:** 한 번 받은 리소스(HTML, JS, CSS, 이미지 등)를 **브라우저에 저장해두고, 다음 요청 때 네트워크를 거치지 않거나 최소한으로만 거쳐** 재사용하는 것
- 같은 파일을 매번 다시 받지 않아 **로딩 속도가 빨라지고, 트래픽과 서버 부하가 줄어듦**
- 캐시를 쓸지 말지, 얼마나 쓸지는 **서버가 응답 헤더(`Cache-Control`, `ETag` 등)로 결정**함

### 📍 캐시가 저장되는 위치

| 위치                    | 설명                                                                                         |
| ----------------------- | -------------------------------------------------------------------------------------------- |
| Memory Cache            | **현재 탭의 메모리**에 저장, 가장 빠르지만 탭을 닫으면 사라짐 (같은 페이지 안에서 재사용)    |
| Disk Cache              | **디스크에 저장**되어 브라우저를 껐다 켜도 유지, HTTP 캐시 헤더에 따라 동작                  |
| Service Worker Cache    | Service Worker가 **Cache API로 직접 관리**하는 캐시, 오프라인 지원(PWA)에 사용               |
| bfcache                 | 뒤로/앞으로 가기 시 **페이지 전체(JS 상태 포함)를 메모리에 스냅샷**으로 보관해 즉시 복원     |

- 개발자 도구 Network 탭의 Size 열에서 `(memory cache)`, `(disk cache)`로 확인할 수 있음

### 📍 캐시 동작 흐름

```
 request resource
      │
      ▼
 is it in cache? ──no──▶ request to server ──▶ 200 OK + store in cache
      │ yes
      ▼
 is it fresh? (max-age not expired)
      │ yes ──▶ use cache directly (no network)               ← strong cache
      │ no
      ▼
 revalidate: send If-None-Match / If-Modified-Since
      │
      ├─ not changed ──▶ 304 Not Modified (no body) ──▶ reuse cache   ← validation
      └─ changed     ──▶ 200 OK + new body ──▶ update cache
```

### 📍 강한 캐시 vs 검증(조건부 요청)

| 구분              | 강한 캐시 (Fresh)                                  | 검증 (Revalidation)                                                  |
| ----------------- | -------------------------------------------------- | -------------------------------------------------------------------- |
| 조건              | 캐시가 **아직 유효 기간 안**에 있음                | 유효 기간이 지났거나 `no-cache`로 **매번 확인**하도록 설정됨         |
| 네트워크 요청     | **보내지 않음**                                    | 서버에 **바뀌었는지만 물어봄**                                       |
| 응답              | 없음 (캐시에서 바로 사용, Status `200 (from cache)`) | 안 바뀌면 **`304 Not Modified`** (본문 없음), 바뀌면 `200`          |
| 관련 헤더         | `Cache-Control: max-age`, `Expires`                | `ETag` / `If-None-Match`, `Last-Modified` / `If-Modified-Since`     |

### 📍 검증 헤더 (ETag / Last-Modified)

```http
# 첫 응답
HTTP/1.1 200 OK
Cache-Control: no-cache
ETag: "a1b2c3"
Last-Modified: Sat, 28 Nov 2026 10:00:00 GMT

# 다음 요청 (캐시 검증)
GET /app.js
If-None-Match: "a1b2c3"
If-Modified-Since: Sat, 28 Nov 2026 10:00:00 GMT

# 바뀌지 않았으면
HTTP/1.1 304 Not Modified
```

| 헤더              | 기준                                  | 특징                                                                  |
| ----------------- | ------------------------------------- | --------------------------------------------------------------------- |
| `ETag`            | 리소스 내용의 **고유 식별자(해시 등)** | 내용 기준이라 **정확함**, 둘 다 있으면 **ETag가 우선**               |
| `Last-Modified`   | 리소스의 **마지막 수정 시간**         | 초 단위라 1초 안의 변경을 놓칠 수 있고, 내용이 같아도 시간이 바뀌면 다시 받음 |

- 캐시 헤더가 아예 없으면 브라우저가 `Last-Modified`를 기준으로 **임의로 유효 기간을 추정(Heuristic Caching)** 해서 예상치 못하게 오래된 파일이 보일 수 있으므로, **항상 `Cache-Control`을 명시**하는 것이 좋음

### 💡 브라우저 캐시는 어떻게 동작하나요?

**⇒ 브라우저는 리소스를 받을 때 응답 헤더의 `Cache-Control`을 보고 캐시에 저장하며, 다음 요청 때 캐시가 아직 유효 기간(`max-age`) 안이면 서버에 요청을 보내지 않고 바로 사용함. 유효 기간이 지났거나 `no-cache`로 설정된 경우에는 저장해둔 `ETag`나 `Last-Modified` 값을 `If-None-Match`, `If-Modified-Since` 헤더에 담아 서버에 바뀌었는지 확인하고, 바뀌지 않았으면 서버는 본문 없이 `304 Not Modified`만 응답해 캐시를 그대로 재사용함. 즉 네트워크 요청 자체를 생략하는 강한 캐시와, 요청은 하되 본문 전송을 생략하는 검증 단계로 나뉨**

### 💡 304 응답은 왜 빠른가요?

**⇒ 304 응답은 요청 자체는 서버까지 다녀오지만, 리소스가 바뀌지 않았다는 사실만 알려주고 본문을 보내지 않기 때문에 큰 JS 번들이나 이미지를 다시 다운로드하지 않아도 됨. 다만 서버 왕복(RTT)은 여전히 발생하므로, 내용이 절대 바뀌지 않는 파일은 긴 `max-age`로 검증 요청조차 보내지 않게 하는 것이 더 빠름**

---

## 2. Cache-Control

- **HTTP 캐시 정책을 지정하는 응답(및 요청) 헤더**로, **누가(브라우저/CDN), 얼마나 오래, 어떤 조건으로** 캐시할 수 있는지를 정의함
- HTTP/1.0의 `Expires`(절대 시간)를 대체하며, 둘 다 있으면 **`Cache-Control`이 우선**함

### 📍 주요 디렉티브

| 디렉티브                          | 설명                                                                                               |
| --------------------------------- | -------------------------------------------------------------------------------------------------- |
| `max-age=N`                       | 응답 후 **N초 동안 신선(fresh)** 한 것으로 보고 서버에 묻지 않고 사용                              |
| `s-maxage=N`                      | **CDN·프록시 같은 공유 캐시**에만 적용되는 max-age (브라우저는 무시)                               |
| `no-cache`                        | 캐시에 **저장은 하지만**, 사용할 때마다 **서버에 검증 후 사용** ("캐시하지 마라"가 아님)          |
| `no-store`                        | **아예 저장하지 않음**, 매번 새로 받음 (개인정보, 결제 정보 등 민감한 데이터)                      |
| `public`                          | 브라우저뿐 아니라 **CDN·프록시도 캐시 가능**                                                       |
| `private`                         | **브라우저(개인 캐시)에만** 저장, CDN은 저장 불가 (사용자별 응답)                                  |
| `must-revalidate`                 | 유효 기간이 지나면 **반드시 검증**해야 하고, 서버와 연결이 안 되면 오래된 캐시를 쓰지 않음        |
| `immutable`                       | 유효 기간 동안 **절대 바뀌지 않음**을 명시 → 새로고침해도 검증 요청을 보내지 않음                  |
| `stale-while-revalidate=N`        | 만료 후 N초 동안은 **오래된 캐시를 먼저 보여주고, 백그라운드에서 새로 받아** 갱신                  |

### 📍 `no-cache` vs `no-store` vs `max-age=0`

| 구분              | 저장 여부   | 사용할 때                                            |
| ----------------- | ----------- | ---------------------------------------------------- |
| `no-cache`        | 저장함      | **매번 서버에 검증** → 안 바뀌면 304로 캐시 재사용   |
| `max-age=0`       | 저장함      | 바로 만료되므로 사실상 매번 검증 (`no-cache`와 비슷) |
| `no-store`        | **저장 안 함** | 매번 **전체를 새로 다운로드**                     |

### 📍 실무 캐싱 전략

- 빌드 도구(Vite, webpack)는 파일 내용이 바뀌면 **파일명에 해시를 붙여** 이름을 바꿈 (`app.3f9a1c.js`)
- 이름이 바뀌면 브라우저 입장에서는 **완전히 새로운 파일**이므로, 해시가 붙은 정적 파일은 **아주 길게 캐시**해도 안전함
- 대신 그 파일들을 참조하는 **`index.html`은 항상 검증**하도록 해서 새 배포가 바로 반영되게 함

```
 index.html        Cache-Control: no-cache                       ← always check for new deploy
   └─ <script src="/assets/app.3f9a1c.js">
 app.3f9a1c.js     Cache-Control: public, max-age=31536000, immutable   ← cache 1 year
 logo.8b2e4d.png   Cache-Control: public, max-age=31536000, immutable
```

| 리소스                              | 추천 설정                                              | 이유                                                     |
| ----------------------------------- | ------------------------------------------------------ | -------------------------------------------------------- |
| 해시가 붙은 JS·CSS·이미지·폰트      | `public, max-age=31536000, immutable`                  | 내용이 바뀌면 파일명이 바뀌므로 **영구 캐시**해도 안전  |
| `index.html` (SPA 진입점)           | `no-cache`                                             | 새 배포 시 **새 번들 경로**를 바로 받아야 함             |
| 사용자별 API 응답                   | `private, no-cache` 또는 `private, max-age=짧게`       | CDN에 다른 사용자의 데이터가 캐시되면 안 됨              |
| 민감한 데이터 (결제, 개인정보)      | `no-store`                                             | 디스크에 남지 않아야 함                                  |
| 자주 바뀌지만 약간 늦어도 되는 데이터 | `max-age=60, stale-while-revalidate=300`             | 빠르게 보여주면서 백그라운드에서 갱신                    |

```nginx
location /assets/ {
  add_header Cache-Control "public, max-age=31536000, immutable";
}

location = /index.html {
  add_header Cache-Control "no-cache";
}
```

### 💡 `no-cache`와 `no-store`의 차이는 무엇인가요?

**⇒ `no-cache`는 이름과 달리 캐시를 금지하는 것이 아니라, 캐시에 저장은 하되 사용할 때마다 서버에 바뀌었는지 검증하라는 의미임. 그래서 바뀌지 않았으면 304 응답으로 저장된 캐시를 재사용할 수 있음. 반면 `no-store`는 응답을 어디에도 저장하지 않아 매번 처음부터 다시 받아야 하며, 개인정보나 결제 정보처럼 브라우저나 중간 서버에 남으면 안 되는 민감한 데이터에 사용함**

### 💡 배포했는데 사용자에게 이전 버전이 보인다면 어떻게 해결하나요?

**⇒ 대부분 `index.html`이나 해시가 없는 JS·CSS 파일이 긴 `max-age`로 캐시되어 브라우저가 서버에 확인하지 않고 옛날 파일을 쓰기 때문임. 빌드 시 파일명에 콘텐츠 해시를 붙여 내용이 바뀌면 URL 자체가 바뀌도록 하고(Cache Busting), 이 파일들은 `max-age=31536000, immutable`로 길게 캐시하되, 진입점인 `index.html`은 `no-cache`로 설정해 항상 최신 번들 경로를 받게 함. CDN을 사용한다면 배포 후 `index.html`의 CDN 캐시를 무효화(Invalidation)하는 것도 필요함**

---

## 3. Lazy Loading

- **지연 로딩:** 페이지에 필요한 모든 리소스를 처음에 한꺼번에 받지 않고, **실제로 필요해지는 시점(화면에 보일 때, 사용할 때)에 로드**하는 기법
- 초기 다운로드 양이 줄어 **첫 화면 표시가 빨라지고**, 사용자가 보지 않는 리소스에 대한 **데이터 낭비를 줄임**
- 대상: 이미지, iframe, 동영상, 컴포넌트(JS), 데이터 등

### 📍 이미지 / iframe Lazy Loading

- 브라우저 기본 속성 **`loading="lazy"`** 를 쓰면 화면(viewport) 근처에 올 때 로드함

```html
<!-- 화면 아래쪽 이미지: 스크롤해서 가까워지면 로드 -->
<img src="/photo.jpg" alt="photo" width="600" height="400" loading="lazy" />
<iframe src="https://www.youtube.com/embed/..." loading="lazy"></iframe>

<!-- 첫 화면의 대표 이미지(LCP): lazy 금지, 오히려 우선순위를 높임 -->
<img src="/hero.jpg" alt="hero" width="1200" height="600" fetchpriority="high" />
```

- **`width`, `height`를 지정**해 이미지가 로드되기 전에도 자리를 확보해야 레이아웃이 밀리지 않음 (CLS 방지)

### 📍 Intersection Observer로 직접 구현

- 스크롤 이벤트로 매번 `getBoundingClientRect()`를 계산하면 메인 스레드를 점유하고 Reflow를 유발하므로, **요소가 화면에 들어오는 것을 비동기로 감지하는 `IntersectionObserver`** 를 사용함

```js
const observer = new IntersectionObserver(
  (entries, obs) => {
    entries.forEach((entry) => {
      if (!entry.isIntersecting) return;
      const img = entry.target;
      img.src = img.dataset.src; // 화면에 들어오면 실제 이미지 로드
      obs.unobserve(img); // 한 번 로드했으면 관찰 중단
    });
  },
  { rootMargin: "200px" } // 화면에 들어오기 200px 전에 미리 로드
);

document.querySelectorAll("img[data-src]").forEach((img) => observer.observe(img));
```

- 무한 스크롤에서도 목록 맨 아래에 **감시용 요소(sentinel)** 를 두고, 화면에 들어오면 다음 페이지 데이터를 요청하는 방식으로 사용함

### 📍 컴포넌트 Lazy Loading

- 모달, 차트, 에디터처럼 **처음에는 보이지 않거나 무거운 컴포넌트**를 필요할 때 불러옴 (자세한 방식은 Code Splitting에서 정리)

```jsx
const Chart = lazy(() => import("./Chart"));

function Dashboard() {
  const [show, setShow] = useState(false);
  return (
    <>
      <button onClick={() => setShow(true)}>차트 보기</button>
      {show && (
        <Suspense fallback={<Spinner />}>
          <Chart /> {/* 버튼을 누른 뒤에야 Chart JS를 다운로드 */}
        </Suspense>
      )}
    </>
  );
}
```

### 📍 Lazy Loading과 함께 쓰는 리소스 힌트

| 힌트                                | 설명                                                                                  |
| ----------------------------------- | ------------------------------------------------------------------------------------- |
| `<link rel="preload">`              | 현재 페이지에서 **곧 꼭 필요한 리소스**를 우선 다운로드 (LCP 이미지, 폰트)            |
| `<link rel="prefetch">`             | **다음 페이지에서 쓸 리소스**를 유휴 시간에 미리 낮은 우선순위로 받아둠               |
| `<link rel="preconnect">`           | 외부 도메인(CDN, API)에 **DNS·TCP·TLS 연결을 미리** 맺어둠                            |
| `fetchpriority="high" / "low"`      | 같은 종류의 리소스 사이에서 **다운로드 우선순위**를 조정                              |

### 💡 Lazy Loading을 사용할 때 주의할 점은 무엇인가요?

**⇒ 첫 화면에 바로 보이는 이미지, 특히 LCP 요소가 되는 대표 이미지에 lazy loading을 적용하면 브라우저가 레이아웃을 계산한 뒤에야 로드를 시작해서 오히려 LCP가 느려지므로, 첫 화면 리소스는 즉시 로드하고 `fetchpriority="high"`나 `preload`로 우선순위를 높여야 함. 또한 이미지의 `width`, `height`나 `aspect-ratio`를 지정하지 않으면 나중에 로드될 때 아래 콘텐츠가 밀려 CLS가 나빠지고, 너무 늦게 로드하면 스크롤 시 빈 영역이 보이므로 `rootMargin`으로 화면에 들어오기 전에 미리 로드하는 것이 좋음**

### 💡 스크롤 이벤트 대신 Intersection Observer를 쓰는 이유

**⇒ 스크롤 이벤트는 스크롤할 때마다 매우 자주 발생하고, 그때마다 `getBoundingClientRect()`로 위치를 계산하면 메인 스레드에서 강제 동기 레이아웃이 일어나 스크롤이 버벅일 수 있음. Intersection Observer는 브라우저가 요소와 화면의 교차 여부를 내부적으로 계산해 변화가 있을 때만 비동기로 콜백을 호출하므로, 직접 위치를 계산하거나 throttle을 걸 필요가 없고 성능 부담이 훨씬 적음**

---

## 4. Code Splitting

- **코드 분할:** 앱 전체 JS를 **하나의 큰 번들로 만들지 않고 여러 개의 작은 청크(chunk)로 나눠서, 필요한 시점에 필요한 코드만 로드**하는 기법
- SPA는 기본적으로 모든 페이지 코드가 하나의 번들에 들어가 **초기 로딩이 느려지는 문제**가 있음 → 12주차 SPA 단점의 대표적인 보완 방법
- JS는 다운로드뿐 아니라 **파싱·컴파일·실행 비용**도 크기 때문에, 번들이 작을수록 **화면 표시와 상호작용 가능 시점이 빨라짐**

### 📍 분할 전후 비교

```
 Before: one big bundle
   main.js (2MB) = Home + About + Dashboard + Chart lib + Editor lib
   └─ user visits "/" → download & parse all 2MB

 After: code splitting
   main.js      (200KB)  common code + Home
   about.js     (50KB)   loaded when visiting /about
   dashboard.js (300KB)  loaded when visiting /dashboard
   chart.js     (400KB)  loaded when chart is opened
```

### 📍 동적 import (`import()`)

- 번들러(Vite, webpack)는 **`import()` 구문을 만나면 해당 모듈을 별도의 청크로 분리**하고, 실행 시점에 네트워크로 불러옴
- `import()`는 **Promise를 반환**함

```js
// 정적 import: 번들에 항상 포함됨
import { format } from "date-fns";

// 동적 import: 버튼을 클릭할 때 청크를 다운로드
button.addEventListener("click", async () => {
  const { exportToPDF } = await import("./pdf-export");
  exportToPDF(data);
});
```

### 📍 React에서의 Code Splitting

```jsx
import { lazy, Suspense } from "react";
import { Routes, Route } from "react-router-dom";

// 라우트 단위 분할: 해당 페이지에 들어갈 때만 로드
const Home = lazy(() => import("./pages/Home"));
const Dashboard = lazy(() => import("./pages/Dashboard"));

function App() {
  return (
    <Suspense fallback={<PageSkeleton />}>
      <Routes>
        <Route path="/" element={<Home />} />
        <Route path="/dashboard" element={<Dashboard />} />
      </Routes>
    </Suspense>
  );
}
```

```tsx
// Next.js: 페이지(라우트)는 자동으로 분할되고, 컴포넌트는 next/dynamic 사용
import dynamic from "next/dynamic";

const Editor = dynamic(() => import("./Editor"), {
  loading: () => <p>loading...</p>,
  ssr: false, // 브라우저 API를 쓰는 컴포넌트는 클라이언트에서만 로드
});
```

### 📍 분할 기준

| 기준                    | 설명                                                                                          |
| ----------------------- | --------------------------------------------------------------------------------------------- |
| 라우트 단위             | **페이지별로 분리**, 가장 효과가 크고 기본적인 방법                                           |
| 컴포넌트 단위           | 모달, 차트, 에디터, 지도처럼 **무겁거나 바로 보이지 않는 컴포넌트**를 분리                    |
| 라이브러리(vendor) 단위 | 자주 바뀌지 않는 `react`, `react-dom` 등을 **별도 청크로 분리** → 앱 코드만 바뀌어도 캐시 유지 |
| 조건부 기능             | 관리자 기능, 특정 브라우저용 polyfill 등 **일부 사용자만 쓰는 코드**                          |

```js
// vite.config.js - vendor 청크 분리
export default {
  build: {
    rollupOptions: {
      output: {
        manualChunks: {
          react: ["react", "react-dom"],
          chart: ["recharts"],
        },
      },
    },
  },
};
```

### 📍 Code Splitting vs Tree Shaking

| 구분            | Code Splitting                                     | Tree Shaking                                                  |
| --------------- | -------------------------------------------------- | ------------------------------------------------------------- |
| 목적            | 코드를 **나눠서 나중에** 로드                      | **사용하지 않는 코드를 번들에서 제거**                        |
| 방법            | `import()`, `React.lazy`, 라우트 분리              | ES Module의 정적 `import/export`를 분석해 쓰지 않는 export 제거 |
| 결과            | 초기 번들 크기 감소 (전체 코드 양은 그대로)        | 전체 코드 양 자체가 감소                                      |

### 💡 Code Splitting을 너무 잘게 하면 어떤 문제가 생기나요?

**⇒ 청크를 너무 많이 나누면 각 청크마다 별도의 네트워크 요청이 생기고, 필요한 시점에 다운로드를 시작하므로 페이지 이동이나 버튼 클릭 때마다 로딩 스피너가 보이는 지연이 생김. 또한 청크 A가 B를, B가 C를 불러오는 식으로 연쇄되면 요청 워터폴이 발생함. 따라서 라우트 단위와 무거운 컴포넌트 위주로 적당히 나누고, 사용자가 링크에 마우스를 올리거나 유휴 시간일 때 `prefetch`로 다음 청크를 미리 받아두어 지연을 숨기는 것이 좋음**

### 💡 번들 크기를 줄이는 방법에는 무엇이 있나요?

**⇒ 먼저 `rollup-plugin-visualizer`나 `webpack-bundle-analyzer`로 어떤 라이브러리가 번들을 크게 차지하는지 확인함. 그다음 라우트·컴포넌트 단위로 Code Splitting을 적용해 초기 번들을 줄이고, ES Module 기반 라이브러리를 사용하고 필요한 함수만 import해서 Tree Shaking이 동작하게 함 (`lodash` 대신 `lodash-es`나 개별 import). 무거운 라이브러리는 더 가벼운 대안으로 교체하고(`moment` → `dayjs`), 상호작용이 없는 부분은 Server Component로 만들어 클라이언트 번들에서 제외하는 방법도 있음**

---

## 5. Web Vitals

- Google이 정의한 **사용자 경험 품질을 측정하는 웹 성능 지표**
- 그중 가장 중요한 3가지를 **Core Web Vitals**라고 하며, **로딩 속도(LCP), 반응성(INP), 시각적 안정성(CLS)** 을 측정하고 **검색 순위에도 반영**됨
- 2024년 3월부터 반응성 지표가 **FID → INP**로 교체됨

### 📍 Core Web Vitals

| 지표                                 | 측정하는 것                                                                  | Good       | Poor       |
| ------------------------------------ | ---------------------------------------------------------------------------- | ---------- | ---------- |
| **LCP** (Largest Contentful Paint)   | 화면에서 **가장 큰 콘텐츠(이미지, 텍스트 블록)가 그려지는 시점** → 로딩      | ≤ 2.5s     | > 4.0s     |
| **INP** (Interaction to Next Paint)  | 클릭·탭·키 입력 후 **다음 화면이 그려지기까지 걸린 시간** 중 가장 느린 값에 가까운 값 → 반응성 | ≤ 200ms    | > 500ms    |
| **CLS** (Cumulative Layout Shift)    | 페이지가 보이는 동안 **예상치 못하게 요소가 밀려난 정도**의 합 → 시각적 안정성 | ≤ 0.1      | > 0.25     |

- 각 지표는 실제 사용자 방문의 **75번째 백분위수(p75)** 를 기준으로 평가함

### 📍 보조 지표

| 지표                                 | 설명                                                                  | Good       |
| ------------------------------------ | --------------------------------------------------------------------- | ---------- |
| TTFB (Time To First Byte)            | 요청 후 서버로부터 **첫 바이트를 받기까지** 걸린 시간                 | ≤ 0.8s     |
| FCP (First Contentful Paint)         | 화면에 **첫 콘텐츠(텍스트, 이미지)가 그려지는** 시점                  | ≤ 1.8s     |
| TBT (Total Blocking Time)            | FCP 이후 **50ms를 넘는 Long Task가 메인 스레드를 막은 시간**의 합 (Lab 지표) | ≤ 200ms |

### 📍 INP 구성

```
 user click
   │
   ├─ Input Delay       : main thread is busy with other tasks
   ├─ Processing Time   : event handler runs
   └─ Presentation Delay: Style ──▶ Layout ──▶ Paint
   │
   ▼
 next frame painted       ← INP = total time
```

### 📍 지표별 개선 방법

| 지표 | 주요 원인                                                         | 개선 방법                                                                                  |
| ---- | ----------------------------------------------------------------- | ------------------------------------------------------------------------------------------ |
| LCP  | 느린 서버 응답, 렌더링 차단 리소스, 큰 이미지, CSR로 늦게 그려짐  | CDN·캐싱, LCP 이미지 `preload` + `fetchpriority="high"`, WebP/AVIF로 압축, SSR/SSG 사용, LCP 이미지에 lazy 금지 |
| INP  | 긴 JS 작업(Long Task), 무거운 이벤트 핸들러, 큰 리렌더링          | 작업 쪼개기(`scheduler.yield()`, `setTimeout`), `useTransition`, Code Splitting, debounce, Web Worker |
| CLS  | 크기가 없는 이미지·광고·iframe, 늦게 삽입되는 배너, 웹 폰트 교체 | `width/height`·`aspect-ratio` 지정, 동적 콘텐츠 자리 미리 확보, `font-display: optional` + 폰트 `preload`, 애니메이션은 `transform` 사용 |

```css
/* CLS 방지: 이미지 비율로 자리 확보 */
img {
  width: 100%;
  height: auto;
  aspect-ratio: 16 / 9;
}
```

### 📍 측정 방법 (Lab vs Field)

| 구분                | Lab Data                                               | Field Data (RUM)                                              |
| ------------------- | ------------------------------------------------------ | ------------------------------------------------------------- |
| 측정 환경           | **정해진 기기·네트워크**에서 시뮬레이션                | **실제 사용자**의 다양한 기기·네트워크                        |
| 도구                | Lighthouse, Chrome DevTools Performance 패널           | CrUX(Chrome UX Report), PageSpeed Insights, `web-vitals` 라이브러리 |
| 특징                | 재현 가능해 **개발 중 디버깅**에 적합                  | 실제 경험을 반영, **INP는 실제 상호작용이 필요**해 Field에서 측정 |

```js
import { onLCP, onINP, onCLS } from "web-vitals";

function sendToAnalytics(metric) {
  navigator.sendBeacon("/analytics", JSON.stringify(metric)); // 페이지를 떠나도 전송
}

onLCP(sendToAnalytics);
onINP(sendToAnalytics);
onCLS(sendToAnalytics);
```

### 💡 Core Web Vitals의 각 지표를 설명하고 개선 방법을 말해주세요

**⇒ LCP는 화면에서 가장 큰 콘텐츠가 그려지는 시점으로 로딩 속도를 나타내며 2.5초 이하가 좋음. 서버 응답을 CDN과 캐싱으로 빠르게 하고, LCP 이미지를 압축하고 `preload`와 `fetchpriority="high"`로 먼저 받아 개선함. INP는 사용자 입력 후 다음 화면이 그려지기까지의 시간으로 반응성을 나타내며 200ms 이하가 좋음. 메인 스레드를 오래 막는 Long Task를 쪼개고, 무거운 업데이트는 `useTransition`으로 미루고, Code Splitting으로 실행할 JS를 줄여 개선함. CLS는 레이아웃이 예상치 못하게 밀린 정도로 0.1 이하가 좋으며, 이미지와 광고 영역에 크기를 미리 지정하고 동적 콘텐츠가 들어갈 자리를 확보해 개선함**

### 💡 Lighthouse 점수는 높은데 실제 사용자 지표가 나쁜 이유는 무엇인가요?

**⇒ Lighthouse는 정해진 기기와 네트워크 조건에서 페이지 첫 로딩만 측정하는 Lab 데이터라서, 실제 사용자의 저사양 기기나 느린 네트워크, 로그인 상태, 캐시 여부 같은 다양한 환경을 반영하지 못함. 또한 페이지를 사용하는 동안 발생하는 클릭 반응(INP)이나 스크롤 중 생기는 레이아웃 이동(CLS)은 첫 로딩만으로는 측정되지 않음. 그래서 Lab 데이터는 개발 중 문제를 찾는 용도로 쓰고, 실제 성능은 `web-vitals` 라이브러리나 CrUX 같은 Field 데이터로 p75 기준을 모니터링해야 함**

---

## 6. Debounce / Throttle

- `scroll`, `resize`, `input`, `mousemove`처럼 **짧은 시간에 매우 자주 발생하는 이벤트**의 핸들러 실행 횟수를 제한하는 기법
- 이벤트마다 API 요청이나 무거운 계산·DOM 조작을 하면 **메인 스레드가 막히고 서버 부하가 커지므로**, 실행 빈도를 줄여 성능을 개선함
- **Debounce:** 이벤트가 **멈춘 뒤 일정 시간이 지나면 마지막 한 번만** 실행
- **Throttle:** 이벤트가 계속 발생해도 **일정 시간 간격으로 최대 한 번씩** 실행

### 📍 동작 비교

```
 events    : | | | | | | | |        | | | |
             0ms ─────────────────────────────▶ time

 debounce  :                 ●                ●      (run once after events stop for 300ms)
 (300ms)

 throttle  : ●       ●       ●      ●       ●        (run at most once every 300ms)
 (300ms)
```

### 📍 Debounce vs Throttle

| 구분          | Debounce                                                   | Throttle                                                       |
| ------------- | ---------------------------------------------------------- | -------------------------------------------------------------- |
| 실행 시점     | 이벤트가 **멈추고 delay가 지난 뒤** (마지막 이벤트 기준)   | **delay 간격마다** 주기적으로                                  |
| 실행 횟수     | 연속 입력 중에는 **0번**, 끝나면 1번                       | 연속 입력 중에도 **주기적으로** 실행                           |
| 적합한 상황   | **최종 결과만 중요할 때**                                  | **진행 중에도 중간 결과가 필요할 때**                          |
| 예시          | 검색어 자동완성, 입력값 검증, 창 크기 조정 완료 후 재계산, 자동 저장 | 무한 스크롤 위치 확인, 스크롤 위치에 따른 헤더 변경, 드래그, 버튼 연타 방지 |

### 📍 구현

```js
function debounce(fn, delay) {
  let timer;
  return function (...args) {
    clearTimeout(timer); // 이전 예약을 취소하고
    timer = setTimeout(() => fn.apply(this, args), delay); // 다시 예약
  };
}

function throttle(fn, delay) {
  let lastTime = 0;
  return function (...args) {
    const now = Date.now();
    if (now - lastTime >= delay) { // 마지막 실행 후 delay가 지났을 때만 실행
      lastTime = now;
      fn.apply(this, args);
    }
  };
}

input.addEventListener("input", debounce((e) => search(e.target.value), 300));
window.addEventListener("scroll", throttle(() => checkPosition(), 200));
```

- 실무에서는 `lodash`의 `debounce`, `throttle`을 많이 사용하며, **`leading`(처음에 바로 실행) / `trailing`(마지막에 실행)** 옵션을 지원함
- 화면 업데이트가 목적인 스크롤·애니메이션 처리는 **`requestAnimationFrame`으로 프레임당 1번** 실행하는 throttle이 자연스러움

```js
let ticking = false;
window.addEventListener("scroll", () => {
  if (ticking) return;
  ticking = true;
  requestAnimationFrame(() => {
    updateHeader(window.scrollY); // 다음 프레임 직전에 1번만 실행
    ticking = false;
  });
});
```

### 📍 React에서 사용하기

- 컴포넌트 안에서 `debounce(fn)`을 그냥 호출하면 **리렌더링마다 새로운 debounce 함수(새 타이머)가 만들어져** 동작하지 않음
- **값을 debounce하는 커스텀 Hook**을 만들거나, `useMemo`/`useRef`로 함수 참조를 유지해야 함

```jsx
function useDebounce(value, delay) {
  const [debounced, setDebounced] = useState(value);

  useEffect(() => {
    const timer = setTimeout(() => setDebounced(value), delay);
    return () => clearTimeout(timer); // 값이 다시 바뀌면 이전 타이머 취소
  }, [value, delay]);

  return debounced;
}

function SearchBox() {
  const [keyword, setKeyword] = useState("");
  const debouncedKeyword = useDebounce(keyword, 300);

  useEffect(() => {
    if (debouncedKeyword) fetchResults(debouncedKeyword); // 입력이 멈춘 뒤 1번만 요청
  }, [debouncedKeyword]);

  return <input value={keyword} onChange={(e) => setKeyword(e.target.value)} />;
}
```

### 💡 Debounce와 Throttle의 차이와 각각 언제 사용하나요?

**⇒ Debounce는 이벤트가 연속으로 발생하는 동안 실행을 계속 미루다가, 마지막 이벤트 이후 일정 시간 동안 추가 이벤트가 없을 때 한 번만 실행함. 그래서 검색어 자동완성처럼 사용자가 입력을 마친 최종 값만 필요할 때 사용하며, 글자마다 API를 요청하지 않아 서버 부하를 줄임. Throttle은 이벤트가 계속 발생해도 정해진 간격마다 최대 한 번씩 실행해서, 무한 스크롤의 위치 확인이나 스크롤에 따른 UI 변경처럼 이벤트가 진행되는 도중에도 주기적인 처리가 필요할 때 사용함**

### 💡 검색 자동완성에서 Debounce만으로 충분한가요?

**⇒ Debounce로 요청 횟수는 줄일 수 있지만, 네트워크 상황에 따라 먼저 보낸 요청의 응답이 나중에 도착하면 이전 검색어의 결과가 화면에 덮어씌워지는 경쟁 상태(Race Condition)가 생길 수 있음. 이를 막기 위해 새 요청을 보낼 때 `AbortController`로 이전 요청을 취소하거나, 응답의 검색어가 현재 입력값과 같은지 확인한 뒤 반영해야 함. 또한 같은 검색어는 결과를 캐싱하면 불필요한 요청을 더 줄일 수 있으며, TanStack Query 같은 라이브러리가 이런 취소와 캐싱을 함께 처리해줌**
