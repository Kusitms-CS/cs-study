# [Week 14] 14주차 JavaScript / Browser / React / Rendering / Web Performance 정리

## 목차

1. [JavaScript](#1-javascript)
2. [Browser](#2-browser)
3. [React와 DOM](#3-react와-dom)
4. [Rendering Architecture](#4-rendering-architecture)
5. [Web Performance](#5-web-performance)
6. [전체 흐름으로 연결하기](#6-전체-흐름으로-연결하기)
7. [문제 상황별 원인 추적](#7-문제-상황별-원인-추적)
8. [정리](#8-정리)

---

## 1. JavaScript

### 한눈에 보기

| 주제 | 핵심 |
|---|---|
| Execution Context | 코드가 실행되는 환경. 생성 단계(변수/함수 등록)와 실행 단계로 나뉨 |
| Scope | 변수를 찾는 범위. **선언된 위치(렉시컬)로** 결정 |
| Hoisting | 선언이 생성 단계에서 먼저 등록되는 현상. `let/const`는 TDZ |
| Closure | 함수가 **선언 시점의 스코프를 기억하는** 것 |
| `this` | **호출 방식으로** 결정 (화살표 함수는 선언 위치 기준) |
| Prototype | 객체가 다른 객체를 통해 속성을 **위임받는** 구조 |
| Event Loop | 싱글 스레드에서 비동기를 처리하는 구조 |

### 스코프와 실행 컨텍스트

- 변수 탐색은 **현재 스코프 → 바깥 스코프 → 전역** 순서로 올라가는 **스코프 체인**
- 스코프는 **함수가 어디에서 선언되었는가로** 결정되고, 어디에서 호출되는가와는 무관

```js
const x = 'global';

function outer() {
  const x = 'outer';
  function inner() {
    console.log(x);   // 'outer' (선언된 위치 기준으로 탐색)
  }
  return inner;
}

outer()();            // 호출 위치가 전역이어도 'outer'
```

- 실행 컨텍스트의 **생성 단계에서** 선언이 먼저 등록되기 때문에 호이스팅이 발생
  - `var`: 선언 + `undefined`로 초기화되어 선언 전에 접근해도 에러가 없음
  - `let/const`: 선언은 등록되지만 **초기화 전에 접근하면 ReferenceError** (TDZ)
  - 함수 선언문: 함수 전체가 호이스팅됨

### 클로저

- 함수가 **자신이 선언된 시점의 렉시컬 환경을 참조로 유지하는** 것
- 외부 함수가 끝나도 내부 함수가 살아있으면 그 변수는 GC되지 않음
- 활용: **private 상태**, 함수 팩토리, 그리고 Debounce/Throttle 같은 **타이머 ID 유지**

```js
function counter() {
  let count = 0;                  // 외부에서 직접 접근 불가
  return { inc: () => ++count, get: () => count };
}

const c = counter();
c.inc(); c.inc();
c.get();                          // 2
```

- 주의: 큰 객체를 참조하는 클로저를 오래 유지하면 **메모리 누수**
- 주의: React에서 **오래된 state를 캡처한 클로저**(stale closure)가 자주 문제됨

```js
// var는 함수 스코프라서 하나의 i를 공유
for (var i = 0; i < 3; i++) setTimeout(() => console.log(i));   // 3 3 3
// let은 반복마다 새 바인딩
for (let i = 0; i < 3; i++) setTimeout(() => console.log(i));   // 0 1 2
```

### this

- 함수가 **어떻게 호출되었는가에** 따라 결정

| 호출 방식 | `this` |
|---|---|
| 일반 함수 호출 `fn()` | 전역 객체 (strict mode는 `undefined`) |
| 메서드 호출 `obj.fn()` | `obj` |
| `new Fn()` | 새로 만들어진 인스턴스 |
| `call / apply / bind` | 명시적으로 지정한 값 |
| 화살표 함수 | **자신의 `this`가 없고**, 선언된 위치의 `this`를 사용 |

```js
const obj = {
  name: 'a',
  regular() { return this.name; },
  arrow: () => this,              // 선언 위치(전역/모듈)의 this
};

const fn = obj.regular;
fn();                             // this를 잃어서 undefined 계열 (메서드를 분리해서 호출)
```

- 이벤트 핸들러에 메서드를 넘길 때 `this`가 사라지는 문제가 대표적. `bind`나 화살표 함수로 해결

### Prototype

- 모든 객체는 `[[Prototype]]`을 통해 다른 객체에 연결되고, 속성을 찾을 때 **자신 → 프로토타입 체인을 따라 올라가며** 탐색
- `class`는 이 프로토타입 상속 위에 만든 **문법 설탕**
- 메서드를 프로토타입에 두면 **인스턴스마다 복사되지 않고 공유되어** 메모리를 절약

```js
class Animal {
  speak() { return 'sound'; }     // Animal.prototype에 존재 (모든 인스턴스가 공유)
}
class Dog extends Animal {}

const d = new Dog();
d.speak();                        // d → Dog.prototype → Animal.prototype 순으로 탐색
```

### Event Loop

- JS는 **싱글 스레드이고**, 비동기는 **브라우저(Web API)가 처리한 결과를 큐에 넣고 Event Loop가 꺼내서 실행하는** 구조

```
Call Stack ← (비어 있으면) ← Microtask Queue 전부 ← Macrotask Queue 하나
                                  │                        │
                           Promise.then,             setTimeout, I/O,
                           queueMicrotask            클릭 이벤트 등

한 번의 Macrotask가 끝날 때마다 → Microtask를 모두 비움 → (필요하면) 렌더링 → 다음 Macrotask
```

- **Microtask가 Macrotask보다 항상 먼저** 실행됨
- Microtask를 끝없이 만들면 **렌더링과 다음 이벤트가 영영 오지 못함**

```js
console.log('1');
setTimeout(() => console.log('2'), 0);        // Macrotask
Promise.resolve().then(() => console.log('3')); // Microtask
console.log('4');
// 1 4 3 2
```

- `async/await`는 Promise 위의 문법. `await` 이후의 코드는 **Microtask로 이어서 실행**
- 에러 처리는 `try/catch`, 병렬 처리는 `Promise.all` (순차 `await`는 시간이 합산됨)

---

## 2. Browser

### Critical Rendering Path

```
HTML ──→ DOM ─────┐
                  ├──→ Render Tree ──→ Layout ──→ Paint ──→ Composite ──→ 화면
CSS  ──→ CSSOM ───┘
```

| 단계 | 하는 일 |
|---|---|
| Parse | HTML → DOM, CSS → CSSOM |
| Render Tree | DOM + CSSOM에서 **화면에 그릴 노드만** 구성 (`display: none`은 제외) |
| Layout (Reflow) | 각 요소의 **위치와 크기** 계산 |
| Paint | 픽셀(색, 텍스트, 그림자 등)을 그림 |
| Composite | 레이어를 합성해서 최종 화면 생성 (GPU) |

### 렌더링을 막는 리소스

- **CSS는 렌더 차단 리소스**: CSSOM이 완성되어야 Render Tree를 만들 수 있음
- **JS는 파서 차단 리소스**: `<script>`를 만나면 HTML 파싱을 멈추고 다운로드 + 실행 (DOM을 바꿀 수 있기 때문)

| 방식 | 다운로드 | 실행 시점 |
|---|---|---|
| `<script>` | 파싱 중단 | 즉시 |
| `async` | 파싱과 병렬 | 다운로드 끝나면 **즉시** (순서 보장 없음) |
| `defer` | 파싱과 병렬 | **파싱 완료 후**, 순서 보장 |
| `type="module"` | 파싱과 병렬 | `defer`와 같이 동작 |

### 속성 변경에 따른 비용

```
Layout 변경   :  Style → Layout → Paint → Composite    (가장 비쌈)   width, top, margin
Paint 변경    :  Style → Paint → Composite                           color, box-shadow
Composite만   :  Style → Composite                       (가장 쌈)   transform, opacity
```

- 애니메이션은 **`transform`, `opacity`로** 해서 Layout과 Paint를 건너뜀
- **Forced Synchronous Layout**: 스타일을 바꾼 직후 `offsetHeight` 같은 레이아웃 값을 읽으면 브라우저가 **즉시 레이아웃을 강제 계산**. 반복되면 Layout Thrashing

```js
// 읽기와 쓰기를 분리
const heights = items.map((el) => el.offsetHeight);          // 읽기만 모아서
requestAnimationFrame(() => {
  items.forEach((el, i) => (el.style.height = heights[i] + 10 + 'px'));   // 쓰기만 모아서
});
```

### 브라우저와 연결되는 이전 주차 내용

- 네트워크: DNS, TCP/TLS, HTTP 요청 → 렌더링 이전에 일어나는 단계이며 TTFB에 해당
- 보안: Same-Origin Policy, CORS, XSS, CSRF, 쿠키/토큰 → 브라우저가 **코드 실행과 요청을 제한하는 규칙**
- 프로세스/스레드: 브라우저는 멀티 프로세스이고, 한 탭의 JS와 렌더링은 **메인 스레드를 공유**

---

## 3. React와 DOM

### DOM 조작이 비싼 이유

- DOM을 바꾸면 **Reflow/Repaint가 연쇄적으로** 일어날 수 있고, 모두 메인 스레드에서 실행됨
- 그래서 **변경을 모아서 한 번에, 필요한 부분만** 반영하는 것이 목표

### Virtual DOM과 Reconciliation

- **Virtual DOM**: 실제 DOM을 표현하는 **가벼운 JS 객체 트리**
- 상태가 바뀌면 새 Virtual DOM을 만들고 **이전 것과 비교(diff)해서** **바뀐 부분만 실제 DOM에 반영**
- 이 비교 과정이 **Reconciliation**

```
state 변경 → 컴포넌트 재실행(render) → 새 Virtual DOM
          → 이전 트리와 비교(Reconciliation) → 변경분만 실제 DOM에 반영(commit)
```

- Virtual DOM이 **DOM보다 항상 빠른 것은 아님**. 목적은 **개발자가 DOM 갱신을 직접 관리하지 않고도 합리적인 성능을 얻는 것**
- 비교 규칙(휴리스틱)
  - 타입이 다르면 **서브트리 전체를 버리고 새로 생성** (상태도 사라짐)
  - 같은 타입이면 **속성만 갱신하고** 자식으로 내려감
  - 리스트는 **`key`로 같은 항목인지 판단**

### key

```jsx
// 나쁨: index를 key로 쓰면 순서가 바뀔 때 항목이 잘못 매칭됨 (입력값, 상태가 엉킴)
items.map((item, i) => <Row key={i} item={item} />);

// 좋음: 항목 자체의 안정적인 고유 id
items.map((item) => <Row key={item.id} item={item} />);
```

- key가 바뀌면 React는 **다른 컴포넌트로 취급해서 리마운트하므로** 상태를 초기화하는 용도로도 쓸 수 있음

### React Rendering

- **Render 단계**: 컴포넌트 함수를 실행해서 결과(Virtual DOM)를 계산. **순수해야 함** (같은 입력 → 같은 출력, 부수 효과 금지)
- **Commit 단계**: 계산된 변경을 실제 DOM에 반영하고, 이후에 `useLayoutEffect` → `useEffect` 실행
- 리렌더링 조건
  - 자신의 state가 바뀜
  - **부모가 리렌더링됨** (props가 같아도 자식은 기본적으로 다시 실행됨)
  - 구독 중인 Context 값이 바뀜
- **리렌더링 ≠ DOM 업데이트**. 렌더가 일어나도 diff 결과가 같으면 DOM은 건드리지 않음

### 렌더링 최적화 수단

| 수단 | 효과 | 주의 |
|---|---|---|
| `React.memo` | props가 같으면 자식 리렌더링 건너뜀 | 얕은 비교라서 매번 새 객체/함수를 넘기면 무효 |
| `useMemo` | 비싼 계산 결과 캐시 | 계산이 싸면 오히려 손해 |
| `useCallback` | 함수 참조 유지 (`memo` 자식과 함께 사용) | 단독으로는 효과 없음 |
| state 위치 조정 | 상태를 **쓰는 컴포넌트 가까이로** 내려서 리렌더링 범위 축소 | 가장 근본적인 방법 |
| `children` 패턴 | 상태를 가진 컴포넌트가 `children`을 받으면 그 부분은 리렌더링 안 됨 | |
| 리스트 가상화 | 보이는 항목만 DOM으로 렌더링 | 항목 높이 계산 필요 |
| Concurrent 기능 | `useTransition`, `useDeferredValue`로 **급하지 않은 갱신의 우선순위를 낮춤** | |

- **측정 없이 `memo`를 남발하지 않음**. React DevTools Profiler로 병목을 먼저 확인
- 근본적인 순서는 **구조 개선(state 위치) → 측정 → 필요한 곳에만 memo 계열 적용**

### 상태 갱신의 특성

- `setState`는 **비동기로 배치(batching)** 되어 한 이벤트 안의 여러 갱신이 한 번의 렌더링으로 합쳐짐
- 이전 값을 기반으로 계산할 때는 **함수형 업데이트를** 사용 (클로저가 캡처한 오래된 값 방지)

```js
setCount((prev) => prev + 1);     // 항상 최신 값을 기준으로 계산
```

---

## 4. Rendering Architecture

### 두 개의 서로 다른 구분

- **SPA / MPA**: 페이지를 **이동하는 방식** (문서를 새로 받는가)
- **CSR / SSR / SSG**: HTML을 **만드는 시점과 장소**
- 조합 가능. 예: Next.js는 첫 방문은 SSR, 이후 이동은 SPA

### 렌더링 방식 비교

| | CSR | SSR | SSG (ISR) |
|---|---|---|---|
| HTML 생성 | 브라우저 | 요청마다 서버 | 빌드 시 (ISR은 주기적 재생성) |
| 초기 화면 | 느림 | 빠름 | 가장 빠름 |
| TTFB | 빠름 | 상대적으로 느림 | 매우 빠름 (CDN) |
| SEO | 불리 | 유리 | 유리 |
| 개인화 | 쉬움 | 가능 | 어려움 |
| 서버 부하 | 낮음 | 높음 | 매우 낮음 |
| 적합 | 대시보드, 어드민 | 개인화된 상세, 검색 결과 | 블로그, 문서, 랜딩 |

- 한 앱 안에서 **페이지마다 방식을 섞어서** 사용
- Streaming SSR: 준비된 부분부터 조각으로 전송하고, 느린 부분은 `Suspense` fallback으로 대체

### Hydration

- 서버가 만든 HTML에 **JS를 연결해서 이벤트와 상태를 붙이는** 과정
- 비용: JS 다운로드, 컴포넌트 **재실행**, 데이터 중복 전송, 메인 스레드 점유
- 결과: **화면은 빨리 보이지만 누르면 반응이 없는 구간이** 생기고, INP가 나빠질 수 있음
- **Mismatch**: 서버와 클라이언트의 첫 렌더 결과가 다르면 발생 (시간, 랜덤, `window`, 로케일)
  - 해결: 첫 렌더는 서버와 같게 하고, 브라우저 전용 값은 `useEffect`에서 반영
- 줄이는 방법: Selective Hydration, Islands, Resumability, Server Components

### Server / Client Component

- **Server Component**: 서버에서만 실행, **번들과 hydration에서 제외**, DB와 비밀 키에 직접 접근
- **Client Component**: `'use client'` 선언, 상태/이벤트/브라우저 API 사용
- 규칙
  - Server → Client import는 가능, **Client → Server import는 불가** (`children`으로 전달은 가능)
  - 서버에서 클라이언트로 넘기는 props는 **직렬화 가능한 값만**
  - `'use client'` 경계는 **가능한 한 아래(leaf)로** 내림
- SSR은 **렌더링 시점**, Server Component는 **실행 위치에** 대한 개념이라 서로 독립적

---

## 5. Web Performance

### 캐시

- 계층: Memory → Service Worker → HTTP Cache(Disk) → CDN → Origin
- 캐시 상태: **fresh**(서버 요청 없이 사용) / **stale**(재검증 필요, 304로 본문 없이 재사용 가능)
- 전략은 **리소스 종류별로 다르게**

```
HTML            Cache-Control: no-cache                                  (항상 재검증)
JS/CSS/이미지   Cache-Control: public, max-age=31536000, immutable       (파일명에 해시)
사용자별 API    Cache-Control: private, no-store 또는 private, no-cache
```

- `no-cache`는 **저장 후 재검증**, `no-store`는 **저장 금지**
- **파일명 해시(Cache Busting)** 덕분에 정적 파일은 장기 캐시하고, HTML이 새 해시 URL을 가리키는 방식으로 배포를 반영
- 배포 직후 옛 HTML이 삭제된 청크를 요청해 404가 날 수 있으므로 **import 실패 처리가** 필요

### 로딩 시점 조절

| 기법 | 방향 | 용도 |
|---|---|---|
| Lazy Loading | 늦춤 | 화면 밖 이미지, 조건부 컴포넌트. **LCP 이미지에는 적용하지 않음** |
| Code Splitting | 나눔 | 번들을 청크로 분리. **라우트 단위가** 가장 효과적 |
| `preload` | 당김 | 현재 페이지에서 곧 필요한 핵심 리소스 |
| `prefetch` | 당김 | 다음에 필요할 가능성이 높은 리소스 |
| `preconnect` | 당김 | 다른 도메인 연결을 미리 수립 |

- Code Splitting은 **나누는 것**, Lazy Loading은 **필요할 때 가져오는 것**. 둘이 짝으로 동작
- vendor 청크를 분리하면 앱 코드가 바뀌어도 **캐시를 재사용**

### Web Vitals

| 지표 | 의미 | 좋음 | 주요 개선 |
|---|---|---|---|
| LCP | 가장 큰 콘텐츠가 표시되는 시점 | 2.5초 이하 | TTFB, 이미지 우선순위, 렌더 차단 제거, SSR/SSG |
| INP | 입력 후 화면 갱신까지의 지연 | 200ms 이하 | Long Task 분할, 리렌더링 감소, hydration 비용 감소 |
| CLS | 예상치 못한 레이아웃 이동 | 0.1 이하 | 이미지 크기 지정, 공간 확보, 폰트 설정 |

- 평가는 **실사용자의 p75** 값 기준. **Lab(Lighthouse)으로 원인을 찾고 Field(web-vitals, CrUX)로 결과를 확인**
- 임계값은 바뀔 수 있으므로 공식 문서 확인

### Debounce / Throttle

- **Debounce**: 이벤트가 **멈춘 뒤** 한 번 실행 (검색어 입력, 리사이즈 종료)
- **Throttle**: **일정 간격마다** 최대 한 번 실행 (스크롤, 드래그)
- 화면 갱신이 목적이면 `requestAnimationFrame`, 노출 감지는 `IntersectionObserver`
- React에서는 함수가 **렌더링마다 새로 만들어지지 않게** `useMemo`/`useRef`로 유지하고, 요청은 `AbortController`로 이전 요청을 취소

---

## 6. 전체 흐름으로 연결하기

### 주소 입력부터 상호작용까지

```
[1] 네트워크           DNS → TCP/TLS → HTTP 요청
         │              캐시가 있으면 이 단계 전체를 생략
         ▼
[2] 서버               CSR: 빈 HTML 응답
         │              SSR/SSG: 내용이 있는 HTML 응답
         ▼
[3] 파싱               HTML → DOM, CSS → CSSOM, 스크립트 만나면 파싱 중단
         ▼
[4] 렌더링             Render Tree → Layout → Paint → Composite
         │              → 첫 화면 표시 (FCP, LCP)
         ▼
[5] JS 실행/Hydration  번들 다운로드, 파싱, 실행 (Code Splitting으로 축소)
         │              Hydration으로 이벤트 연결
         ▼
[6] 상호작용           클릭 → 이벤트 핸들러(Event Loop) → state 변경
         │              → React Render/Commit → Reflow/Repaint
         ▼
[7] 화면 갱신          다음 프레임에 반영 (INP로 지연 측정)
```

### 메인 스레드라는 공통 원인

- 여러 주차의 문제가 **같은 자원(메인 스레드)을 놓고 경쟁하는** 문제로 이어짐

| 영역 | 메인 스레드를 점유하는 것 |
|---|---|
| JavaScript | JS 실행 (Call Stack), Long Task |
| Browser / React | Style, Layout, Paint 계산, React Render |
| Rendering Architecture | Hydration (서버가 한 렌더를 다시 실행) |
| Web Performance | 큰 번들의 파싱/실행, 잦은 이벤트 핸들러 |

- 메인 스레드가 바쁘면 **입력이 대기하고 렌더링이 지연되어** INP가 나빠짐
- 그래서 대부분의 최적화는 **메인 스레드가 할 일을 줄이는 것으로** 귀결

### 최적화 전략의 네 가지 방향

- **적게 하기**: 번들 축소(Tree Shaking, Code Splitting), 리렌더링 감소, DOM 노드 감소(가상화), Hydration 범위 축소(RSC)
- **나중에 하기**: Lazy Loading, `defer`, Concurrent 렌더링의 낮은 우선순위, Debounce/Throttle
- **다른 곳에서 하기**: SSR/SSG(서버에서 HTML 생성), Web Worker(다른 스레드), Server Component, CDN
- **다시 쓰기**: HTTP 캐시, Service Worker, React Query 캐시, `memo`/`useMemo`

### 같은 문제를 다른 층에서 해결하는 사례

| 문제 | 브라우저/네트워크 층 | 렌더링 구조 층 | 코드 층 |
|---|---|---|---|
| 첫 화면 지연 | CDN, 캐시, `preload` | SSR/SSG | Code Splitting |
| 긴 목록이 느림 | `content-visibility`, 이미지 lazy | 서버에서 페이지네이션 | 리스트 가상화 |
| 입력 반응이 느림 | 이벤트 핸들러 최소화 | Hydration 범위 축소 | `useTransition`, Debounce, Long Task 분할 |
| 재요청이 많음 | HTTP 캐시, `stale-while-revalidate` | 서버 데이터를 캐시로 hydrate | React Query |

---

## 7. 문제 상황별 원인 추적

### 화면이 늦게 뜬다 (LCP)

```
TTFB가 느린가?
 ├─ 예 → 서버/DB 지연, 캐시 부재, CDN 미사용 → 캐시, CDN, SSG/ISR
 └─ 아니오 → 리소스 문제인가?
      ├─ LCP 이미지를 늦게 발견/로드 → lazy 제거, fetchpriority, preload, 포맷 최적화
      ├─ 렌더 차단 CSS/JS → defer/async, CSS 축소, Critical CSS
      └─ JS로 그린 뒤에야 표시 (CSR) → SSR/SSG 검토, 번들 축소
```

### 누르면 반응이 느리다 (INP)

```
Performance 탭에서 Long Task(50ms 이상)가 있는가?
 ├─ 입력 직전/직후에 있음 → 입력 지연 (메인 스레드가 이미 바쁨)
 │     → 번들 축소, hydration 비용 감소, 무거운 작업을 Worker로
 ├─ 핸들러 자체가 김 → 핸들러 가볍게, 작업 분할, Debounce/Throttle
 └─ 이후 렌더링이 김 → 리렌더링 범위(state 위치), memo, 가상화, 레이아웃 비용
```

### 화면이 흔들린다 (CLS)

- 크기 없는 이미지/iframe → `width`/`height`, `aspect-ratio`
- 나중에 삽입되는 광고, 배너 → 공간 미리 확보
- 폰트 교체 → `font-display`, 대체 폰트 보정
- 레이아웃 속성 애니메이션 → `transform`으로 교체

### 증상별 점검

| 증상 | 의심할 것 | 확인 도구 |
|---|---|---|
| 배포했는데 옛 화면이 보임 | HTML 캐시, Service Worker, CDN 캐시 | Network 탭(캐시 출처), Application 탭 |
| 새로고침하면 빈 화면이 깜빡임 | CSR의 초기 로딩 | Network 워터폴 |
| 콘솔에 Hydration 경고 | 시간/랜덤/`window` 사용, 잘못된 HTML 중첩 | 콘솔 |
| 입력창이 끊김 | 입력마다 무거운 렌더링/요청 | React Profiler, Performance |
| 시간이 지나며 느려지고 메모리 증가 | 이벤트 리스너/타이머/클로저 누수 | Memory 탭 |
| 입력했는데 state가 예전 값 | stale closure | 함수형 업데이트, 의존성 배열 |
| 새 배포 후 특정 페이지에서 오류 | 삭제된 청크 404 | Network 탭, import 실패 처리 |

---

## 8. 정리

### 주차별 핵심

| 주차 | 주제 | 한 줄 요약 |
|---|---|---|
| 8 | JavaScript Core | 스코프는 선언 위치, `this`는 호출 방식, 클로저는 스코프 기억, 프로토타입은 위임 |
| 9 | 비동기 / Event Loop | 싱글 스레드에서 Microtask → Macrotask 순으로 처리. 긴 작업은 렌더링을 막음 |
| 10 | Browser / Rendering | Parse → Render Tree → Layout → Paint → Composite. Layout이 가장 비쌈 |
| 11 | DOM / React Rendering | 변경을 모아서 필요한 부분만 반영. 리렌더링 범위는 state 위치로 줄임 |
| 12 | Rendering Architecture | HTML을 언제, 어디서 만들지. Hydration 비용과 Server Component |
| 13 | Web Performance / Cache | 캐시, 지연 로딩, 분할로 줄이고 Web Vitals로 측정 |

### 반복해서 등장한 원칙

- **측정이 먼저**: 추측으로 최적화하지 않고 Lighthouse, Performance 탭, Profiler로 병목을 확인
- **메인 스레드를 비워둠**: 긴 작업 분할, Worker, 서버로 이동
- **바뀌는 것과 안 바뀌는 것을 분리**: 해시 파일명 + 장기 캐시, vendor 분리, `memo`
- **필요한 만큼만, 필요한 때에**: Lazy Loading, Code Splitting, Server Component
- **사용자 입력은 즉시 반영, 무거운 작업은 뒤로**: Debounce, `useTransition`

### 직접 확인해 볼 항목

- 같은 코드에서 `var`/`let`의 클로저 결과, `setTimeout`과 `Promise`의 실행 순서를 **직접 예측하고 실행해서** 맞는지 확인
- DevTools Performance 탭으로 페이지를 기록해서 **Long Task, Layout, Paint** 구간을 찾아보기
- Network 탭에서 같은 리소스가 `(memory cache)`, `(disk cache)`, `304`, `200` 중 무엇으로 응답되는지 새로고침 방식별로 비교
- React DevTools Profiler로 **부모 state 변경 시 자식이 리렌더링되는지** 확인하고 `memo`/state 이동 전후를 비교
- Lighthouse와 `web-vitals`로 LCP, INP, CLS를 측정해서 **Lab과 Field 값의 차이** 확인
- 번들 분석기로 **가장 큰 의존성 3개를** 찾아 Code Splitting이나 대체 가능성 검토

### 최종 체크리스트

- 코드: 클로저가 오래된 값을 캡처하지 않는가, `this`를 잃는 메서드 전달이 없는가, 순차 `await`를 병렬로 바꿀 수 있는가
- 렌더링: Layout을 일으키는 속성을 애니메이션하지 않는가, 읽기/쓰기가 섞여 있지 않은가
- React: state가 필요한 곳보다 높은 곳에 있지 않은가, 리스트에 안정적인 key가 있는가
- 구조: 페이지별로 CSR/SSR/SSG가 적절한가, `'use client'` 경계가 필요 이상으로 위에 있지 않은가
- 배포: HTML은 `no-cache`, 정적 파일은 해시 + 장기 캐시, 청크 로드 실패 처리가 있는가
- 성능: LCP 이미지는 lazy가 아닌가, 이미지에 크기가 있는가, 번들을 분석하고 분할했는가
- 측정: Lab과 Field 모두에서 LCP, INP, CLS를 확인하는가