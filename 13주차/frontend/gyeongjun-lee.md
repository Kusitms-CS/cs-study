# 13주차 - Web Performance / Cache

## 1. Browser Cache

### 구조

```text
요청: GET /assets/app.3f9a1c.js

Memory Cache ──있음──> 바로 사용 (탭이 열려 있는 동안만)
     │ 없음
     ▼
Service Worker ──있음──> SW가 직접 응답 (등록한 경우만)
     │ 없음
     ▼
HTTP Cache (Disk) ──fresh──> 서버에 묻지 않고 사용 (200 from disk cache)
     │         └──stale──> 서버에 재검증 요청 (If-None-Match)
     ▼                         ├─ 안 바뀜 → 304 Not Modified, 캐시 재사용
CDN (공유 캐시)                  └─ 바뀜   → 200 + 새 데이터
     │
     ▼
Origin Server
```

### 특징

- 브라우저는 한 번 받은 리소스를 여러 위치에 저장해 두고, 다음 요청 때 네트워크를 거치지 않거나 덜 거치고 재사용함
- **Private 캐시**(브라우저)는 사용자 한 명만 쓰고, **공유 캐시**(CDN, 프록시)는 여러 사용자가 같은 응답을 나눠 씀. 그래서 사용자별 데이터는 공유 캐시에 저장되면 안 됨
- 캐시된 응답은 유효 기간 안이면 **fresh**, 지나면 **stale**. stale이라고 바로 버리는 게 아니라 서버에 "아직 같은가?"를 물어보고(재검증), 같으면 304로 본문 없이 재사용함(5주차 HTTP Cache와 연결)
- `Cache-Control`이 없으면 브라우저가 `Last-Modified`를 보고 유효 기간을 임의로 추정함(휴리스틱 캐싱). 의도하지 않은 캐싱을 막으려면 항상 명시하는 게 좋음
- 뒤로/앞으로 가기는 페이지 전체를 메모리에 보관했다가 그대로 복원하는 bfcache(Back/Forward Cache)로 즉시 표시되기도 함

### 정리

- 브라우저 캐시의 목표는 "다시 받지 않기", 그게 안 되면 "본문은 다시 받지 않기(304)"
- 응답이 어디에 저장될 수 있는지(브라우저만인지, CDN까지인지)를 함께 생각해야 개인정보가 섞이는 사고를 막을 수 있음

---

## 2. Cache-Control

### 구조

```http
Cache-Control: public, max-age=31536000, immutable
```

| 디렉티브 | 의미 |
| --- | --- |
| `max-age=N` | N초 동안 fresh |
| `s-maxage=N` | 공유 캐시(CDN)에서만 쓰는 유효 기간. `max-age`보다 우선 |
| `no-cache` | 저장은 하지만 쓸 때마다 서버에 재검증 |
| `no-store` | 어디에도 저장하지 않음 |
| `private` | 브라우저에만 저장, CDN 저장 금지 |
| `public` | 공유 캐시에도 저장 가능 |
| `immutable` | 유효 기간 동안 절대 바뀌지 않으니 새로고침해도 재검증하지 않음 |
| `must-revalidate` | stale이 되면 반드시 재검증. 서버 장애 시에도 stale 응답 사용 금지 |
| `stale-while-revalidate=N` | stale이 된 뒤 N초 동안은 일단 캐시를 보여주고 뒤에서 재검증 |

### 특징

- 리소스 성격에 따라 정책을 다르게 조합하는 것이 핵심

| 리소스 | 추천 정책 | 이유 |
| --- | --- | --- |
| 해시가 붙은 JS·CSS (`app.3f9a1c.js`) | `public, max-age=31536000, immutable` | 내용이 바뀌면 파일 이름이 바뀌므로 영원히 캐시해도 됨 |
| `index.html` | `no-cache` | 항상 최신 파일 목록(새 해시 이름)을 받아야 함 |
| 로그인 사용자 API 응답 | `private, no-cache` 또는 `no-store` | CDN에 저장되면 다른 사용자에게 노출될 수 있음 |
| 자주 바뀌는 공개 API | `public, max-age=60, stale-while-revalidate=300` | 짧게 캐시하고 갱신 중에도 빠르게 응답 |

- `stale-while-revalidate`는 6주차 React Query의 stale 처리, 12주차 ISR과 같은 아이디어를 HTTP 헤더로 표현한 것

### 정리

- "파일 이름이 바뀌는 리소스는 길게, 파일 이름이 고정된 진입점(HTML)은 매번 확인"이 정적 리소스 캐시 전략의 기본
- 사용자별 데이터에는 `private` 또는 `no-store`를 붙여 공유 캐시에 저장되지 않게 함

---

## 3. Lazy Loading

### 구조

```text
처음 화면 (뷰포트)
┌──────────────────────┐
│ 히어로 이미지 (즉시) │ ← LCP 후보: lazy 금지, 우선순위 높게
│ 본문                 │
└──────────────────────┘
  상품 이미지 1  ┐
  상품 이미지 2  ├ 스크롤해서 가까워질 때 로드 (loading="lazy")
  댓글 위젯     ┘
```

```html
<!-- 첫 화면의 가장 큰 이미지: 오히려 우선순위를 높임 -->
<img src="/hero.webp" width="1200" height="600" fetchpriority="high" alt="메인 배너" />

<!-- 아래쪽 이미지: 화면에 가까워질 때 로드 -->
<img src="/product-1.webp" width="300" height="300" loading="lazy" alt="상품 1" />
<iframe src="https://www.youtube.com/embed/..." loading="lazy"></iframe>
```

### 특징

- 당장 화면에 보이지 않는 리소스는 필요해질 때까지 로드를 미뤄서 첫 화면에 필요한 리소스에 네트워크를 양보하는 방식
- 이미지와 iframe은 `loading="lazy"` 속성만으로 브라우저가 처리해 줌. 직접 제어가 필요하면 `IntersectionObserver`로 화면에 들어오는 시점을 감지함
- **첫 화면에 보이는 이미지에 `lazy`를 걸면 오히려 LCP가 늦어짐.** 레이아웃이 계산된 뒤에야 로드를 시작하기 때문
- `width`, `height`(또는 `aspect-ratio`)를 지정하지 않으면 이미지가 늦게 로드되면서 아래 내용이 밀려 CLS가 나빠짐

### 정리

- Lazy Loading은 "안 보이는 건 나중에"이고, 반대로 첫 화면의 핵심 리소스는 `fetchpriority="high"`, `preload`로 "보이는 건 먼저"를 함께 챙겨야 함
- 지연 로드하는 요소는 자리를 미리 잡아 두어 레이아웃이 밀리지 않게 함

---

## 4. Code Splitting

### 구조

```text
분할 전: bundle.js (1.2MB) ── 모든 페이지 코드 포함, 첫 방문에 전부 다운로드

분할 후: main.js (200KB)        ← 첫 화면에 필요한 코드
         home.[hash].js          ← /home 진입 시
         admin.[hash].js         ← /admin 진입 시
         chart-lib.[hash].js     ← 차트를 열 때
```

```jsx
import { lazy, Suspense } from "react";

const AdminPage = lazy(() => import("./pages/AdminPage")); // 별도 chunk로 분리

function App() {
  return (
    <Suspense fallback={<Spinner />}>
      <Routes>
        <Route path="/admin" element={<AdminPage />} />
      </Routes>
    </Suspense>
  );
}

// 무거운 라이브러리는 실제로 쓰는 순간에 불러오기
async function exportExcel(rows) {
  const XLSX = await import("xlsx");
  // ...
}
```

### 특징

- 하나의 큰 번들을 여러 chunk로 나눠서, 지금 필요한 코드만 먼저 받게 하는 방식. 동적 `import()`를 만나면 번들러(Vite, webpack)가 그 지점을 별도 파일로 분리함
- 가장 효과가 큰 단위는 라우트(페이지)별 분할. 그다음은 모달, 에디터, 차트처럼 무겁고 바로 필요하지 않은 기능
- 너무 잘게 나누면 요청이 많아지고, chunk가 다른 chunk를 다시 불러오는 연쇄 요청(waterfall)이 생겨 오히려 느려질 수 있음
- 분리한 chunk는 클릭 직전(hover)이나 브라우저가 한가할 때 미리 받아 두면(prefetch) 이동할 때 기다림이 줄어듦
- 번들 분석 도구(`rollup-plugin-visualizer` 등)로 무엇이 큰지 먼저 확인하는 것이 출발점

### 정리

- Code Splitting은 "처음에 필요한 코드만 보내고 나머지는 필요할 때 보내는 것"으로, JS 다운로드·파싱·실행 시간을 줄여 첫 화면과 INP를 개선함
- 라우트 단위로 먼저 나누고, 측정한 뒤 무거운 기능을 추가로 분리함

---

## 5. Web Vitals

### 구조

| 지표 | 측정하는 것 | 좋음 기준 | 주로 나빠지는 원인 |
| --- | --- | --- | --- |
| **LCP** (Largest Contentful Paint) | 가장 큰 콘텐츠가 보이는 시점 (로딩) | 2.5초 이하 | 느린 서버 응답, 렌더링 차단 리소스, 큰 이미지 |
| **INP** (Interaction to Next Paint) | 클릭·입력 후 다음 화면이 그려지기까지 (반응성) | 200ms 이하 | Long Task, 무거운 이벤트 핸들러, 과한 리렌더링 |
| **CLS** (Cumulative Layout Shift) | 예상치 못한 레이아웃 이동 (시각적 안정성) | 0.1 이하 | 크기 없는 이미지, 늦게 들어오는 광고·배너, 웹 폰트 교체 |

보조 지표: TTFB(서버 첫 바이트 도착), FCP(첫 콘텐츠 표시)

### 특징

- Google이 사용자 경험을 로딩, 반응성, 시각적 안정성 세 가지로 나눠 정한 핵심 지표(Core Web Vitals)이고 검색 순위에도 반영됨
- 실제 사용자 방문의 75번째 백분위수(75%의 사용자가 이 값 이하)를 기준으로 평가함
- **Lab 데이터**(Lighthouse, 개발자 도구)는 정해진 환경에서 측정해 원인 분석에 좋고, **Field 데이터**(실제 사용자, CrUX)는 실제 경험을 보여줌. 둘이 다를 수 있어서 함께 봐야 함
- INP는 사용자 상호작용이 있어야 측정되므로, 페이지 로드만 측정하는 기본 Lighthouse 리포트에서는 나오지 않음(대신 TBT로 추정)

```js
import { onLCP, onINP, onCLS } from "web-vitals";

onLCP(sendToAnalytics);
onINP(sendToAnalytics);
onCLS(sendToAnalytics);
```

### 정리

- 이번 스터디에서 다룬 내용이 각 지표와 이어짐: LCP ← 10주차 CRP·이번 주 Lazy Loading, INP ← 9주차 Long Task·11주차 리렌더링, CLS ← 이미지 크기 지정
- "빠르다"를 감으로 말하지 않고 지표로 측정해서 무엇을 개선할지 정하는 것이 성능 최적화의 출발점

---

## 6. Debounce / Throttle

### 구조

```text
이벤트 발생:  | | | |       | | | | | |          |
Debounce  :                              ●          ●   ← 멈추고 일정 시간 지나면 마지막 1번
Throttle  :  ●     ●     ●     ●     ●            ●     ← 일정 간격마다 최대 1번
```

```js
function debounce(fn, delay) {
  let timer;
  return function (...args) {
    clearTimeout(timer);                                   // 이전 예약 취소
    timer = setTimeout(() => fn.apply(this, args), delay); // 마지막 호출만 delay 뒤 실행
  };
}

function throttle(fn, interval) {
  let last = 0;
  return function (...args) {
    const now = Date.now();
    if (now - last >= interval) { // 마지막 실행 후 interval이 지났을 때만 실행
      last = now;
      fn.apply(this, args);
    }
  };
}
```

### 특징

- 짧은 시간에 많이 발생하는 이벤트(입력, 스크롤, 리사이즈)의 처리 횟수를 줄이는 기법. 둘 다 8주차 클로저로 `timer`, `last`를 기억함
- **Debounce**: 이벤트가 멈춘 뒤 마지막 한 번만 실행. 검색어 자동완성, 입력 검증, 창 크기 변경 후 재계산
- **Throttle**: 일정 간격마다 최대 한 번 실행. 스크롤 위치 추적, 무한 스크롤 감지, 드래그
- 위 `throttle`은 처음 호출을 바로 실행하는 방식이라 마지막 이벤트가 누락될 수 있음. 마지막 값까지 반영해야 하면 trailing 호출을 추가하거나 lodash의 `throttle`을 사용
- React 컴포넌트 안에서 `debounce(...)`를 그냥 호출하면 렌더링마다 새 함수가 만들어져 타이머가 매번 초기화됨. `useMemo`나 `useRef`로 같은 함수를 유지하고, 언마운트 시 타이머를 정리해야 함
- 화면 갱신에 맞춘 처리(스크롤 애니메이션)는 고정 간격 throttle보다 `requestAnimationFrame`이 더 잘 맞음(9주차와 연결)

### 정리

- "다 끝나고 한 번"이면 Debounce, "하는 동안 일정 간격으로"면 Throttle
- 요청 수를 줄이는 것뿐 아니라 무거운 핸들러가 메인 스레드를 덜 붙잡게 해서 INP 개선에도 도움이 됨

---

## 7. 딥다이브: 배포했는데 사용자는 옛날 화면을 본다 (캐시 전략과 ChunkLoadError)

### 왜 생길까?

`index.html`까지 길게 캐시하면, 새 버전을 배포해도 사용자 브라우저는 캐시된 옛 HTML을 계속 쓰고, 그 HTML이 가리키는 옛 JS를 불러온다. 반대로 JS 파일 이름을 `app.js`처럼 고정하고 길게 캐시하면, 새 HTML과 옛 JS가 섞여서 화면이 깨질 수 있다.

```text
잘못된 설정
index.html  : max-age=86400    → 하루 동안 옛 HTML 사용
app.js      : max-age=86400    → 새 배포 후에도 옛 JS 사용, 또는 새 HTML + 옛 JS 조합

올바른 설정
index.html          : no-cache                       → 매번 재검증, 바뀌었으면 새 HTML
app.3f9a1c.js       : max-age=31536000, immutable    → 내용이 바뀌면 이름이 app.8b2e47.js로 바뀜
```

- 빌드 도구가 파일 내용으로 해시를 만들어 이름에 붙이므로(content hash), 내용이 그대로인 파일은 배포 후에도 캐시를 그대로 재사용하고 바뀐 파일만 새로 받는다.
- CDN을 쓴다면 배포 후 `index.html`의 CDN 캐시를 무효화(purge)하거나 CDN 쪽 유효 기간도 짧게 둔다.

### Code Splitting과 만나면 생기는 문제: ChunkLoadError

사용자가 페이지를 열어 둔 상태에서 새 버전이 배포되면, 열려 있는 옛 앱은 아직 옛 chunk 이름(`admin.a1b2c3.js`)을 알고 있다. 이때 관리자 페이지로 이동하면 옛 chunk를 요청하는데, 서버에서 이전 빌드 파일을 지웠다면 404가 나고 동적 `import()`가 실패한다.

```text
10:00  사용자 접속 (v1: main.v1.js, admin.a1b2c3.js를 알고 있음)
10:30  v2 배포 → 서버에 admin.d4e5f6.js만 남고 admin.a1b2c3.js 삭제
10:40  사용자가 /admin 클릭 → admin.a1b2c3.js 요청 → 404 → 화면 오류
```

### 대응 방법

```js
// Vite: 동적 import로 chunk를 불러오다 실패하면 발생하는 이벤트
window.addEventListener("vite:preloadError", (event) => {
  event.preventDefault();

  // 새로고침 후에도 실패하면 무한 새로고침이 되므로 한 번만 시도
  if (sessionStorage.getItem("chunk-reloaded")) return;
  sessionStorage.setItem("chunk-reloaded", "true");

  window.location.reload(); // 새 index.html을 받아 새 chunk 이름으로 다시 로드
});
```

- **이전 빌드 파일을 바로 지우지 않기**: 배포할 때 이전 버전의 chunk를 일정 기간 함께 남겨 두면, 열려 있던 옛 앱도 계속 동작한다. 가장 근본적인 해결이다.
- **실패하면 새로고침**: 위 코드처럼 chunk 로드 실패를 감지해 새 HTML을 받게 한다. 무한 새로고침을 막는 장치가 필요하다.
- **새 버전 알림**: 주기적으로 버전 정보를 확인해 "새 버전이 있습니다" 안내를 띄우고 사용자가 새로고침하게 할 수도 있다.

### 정리

- 정적 리소스 캐시 전략은 "HTML은 `no-cache`, 해시가 붙은 파일은 `immutable`로 1년"이 기본이다.
- Code Splitting을 쓰면 열려 있는 옛 앱이 지워진 chunk를 요청하는 문제가 생기므로, 이전 빌드 파일을 남겨 두고 실패하면 새로고침하는 처리를 함께 한다.
- 캐시는 성능을 높이는 만큼 "언제 새 버전을 받게 할지"를 설계해야 하는 문제다.
