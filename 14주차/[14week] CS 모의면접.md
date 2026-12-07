# 14주차 CS 모의면접

범위: 공통 CS(1~7주차) + Frontend(8~13주차)

답은 키워드 위주, → 는 꼬리질문

## 공통 CS

### 자료구조 (1주차)

Q. 배열과 연결 리스트 차이
- 배열: 연속 메모리, 인덱스 접근 O(1), 중간 삽입·삭제 O(n)
- 연결 리스트: 접근 O(n), 위치를 알면 삽입·삭제 O(1)

→ 실무에서 배열을 더 많이 쓰는 이유
- 삽입 위치까지 찾아가는 데 결국 O(n)
- 연속 메모리라 CPU 캐시 적중률에서 유리

→ 해시 테이블 조회가 O(1)이 아닌 경우
- 충돌이 한 버킷에 몰리면 최악 O(n)
- JS `Map`도 해시 테이블 기반이라 평균 O(1)

### 프로세스 / 스레드 (2주차)

Q. 프로세스와 스레드 차이
- 프로세스: 독립된 메모리 공간을 가진 실행 단위
- 스레드: 프로세스 안에서 코드·데이터·힙을 공유하고 스택만 따로 갖는 실행 단위

→ JS는 싱글 스레드인데 브라우저 구조는
- JS 메인 스레드는 하나지만 브라우저는 멀티 프로세스 구조 (탭별 렌더러 프로세스, 네트워크·GPU 프로세스 분리)
- 무거운 계산은 Web Worker로 별도 스레드 처리

→ 메모리 공유 시 문제
- 여러 스레드가 같은 값을 동시에 수정하면 Race Condition
- Mutex(한 번에 하나), Semaphore(N개까지)로 임계 영역 보호

### 메모리 (3주차)

Q. 스택과 힙
- 스택: 함수 호출 정보와 지역 변수, 호출이 끝나면 자동 해제
- 힙: 객체처럼 크기가 동적인 데이터, GC가 회수

→ JS 메모리 누수 원인
- 해제 안 한 이벤트 리스너, `clearInterval` 안 한 타이머, 클로저가 붙잡고 있는 큰 객체, 전역 변수
- React에서는 `useEffect` cleanup 누락이 흔한 원인

### 네트워크 (4주차)

Q. TCP와 UDP 차이
- TCP: 연결 지향, 순서 보장, 재전송 → 신뢰성
- UDP: 연결 과정 없이 전송, 빠르지만 보장 X → 스트리밍, DNS

→ 3-way handshake가 3번인 이유
- 양쪽이 서로의 시퀀스 번호를 주고받고 확인까지 해야 하기 때문
- 2번이면 서버는 자기 SYN이 도착했는지 확인 불가

→ 서버에서 실시간 데이터를 받는 방법
- polling, WebSocket(양방향), SSE(서버 → 클라이언트 단방향)

### HTTP (5주차)

Q. HTTP/1.1, 2, 3 차이
- 1.1: 한 연결에서 요청을 순서대로 처리 → 앞 응답이 늦으면 뒤도 대기 (HOL blocking)
- 2: 한 연결에서 여러 요청을 동시에 처리(멀티플렉싱), 헤더 압축
- 3: UDP 기반 QUIC, 패킷 하나가 유실돼도 다른 스트림은 영향 X

→ HTTPS 동작 방식
- 인증서로 서버 확인 → 비대칭 키로 대칭 키 합의 → 이후 데이터는 대칭 키로 암호화

→ Stateless인데 로그인 유지 방법
- 매 요청에 쿠키(세션 ID)나 토큰을 같이 보내는 방식

### DB (6주차)

Q. 인덱스로 조회가 빨라지는 이유
- 정렬된 B+Tree에서 찾아서 전체 스캔 대신 O(log n)

→ 인덱스를 많이 만들면 안 되는 이유
- 쓰기마다 인덱스도 갱신 → INSERT/UPDATE 느려지는 원인

→ 서버 데이터를 클라이언트에서 캐시할 때 정합성 맞추는 방법
- React Query 기준 `staleTime` 동안은 캐시 사용, mutation 후 `invalidateQueries`로 재요청
- 낙관적 업데이트 후 실패하면 롤백

### 웹 보안 (7주차)

Q. CORS 에러가 나는 이유
- 브라우저의 SOP 때문. 응답은 도착했지만 브라우저가 `Access-Control-Allow-Origin` 확인 후 차단
- 해결은 서버에서 허용 출처 설정

→ preflight가 가는 경우
- `application/json`, `Authorization` 헤더, PUT/DELETE처럼 단순 요청이 아닐 때 OPTIONS로 먼저 확인

→ 토큰 저장 위치
- localStorage: XSS에 바로 노출
- HttpOnly 쿠키: JS로 못 읽지만 CSRF 대비(SameSite) 필요
- 흔한 조합: access token은 메모리, refresh token은 HttpOnly 쿠키

## Frontend

### JavaScript Core (8주차)

Q. 클로저
- 함수가 선언될 때의 렉시컬 환경을 기억해서 바깥 함수가 끝나도 그 변수에 접근 가능한 것

→ 어디에 쓰는지
- 상태 숨기기(캡슐화), debounce 타이머, React Hooks

→ 문제점
- 참조가 남아 있는 동안 GC 대상에서 제외 → 메모리 누수
- React stale closure: effect 안에서 예전 state 참조 → 의존성 배열, 함수형 업데이트로 해결

Q. this 결정 방식
- 선언 위치가 아니라 호출 방식으로 결정
- `obj.method()`는 obj, 일반 호출은 undefined(strict), `new`는 새 객체, `call/apply/bind`는 지정한 값

→ 화살표 함수의 this
- 자기 this 없이 바깥 스코프의 this를 그대로 사용

### Event Loop (9주차)

Q. 출력 순서

```js
console.log('1');
setTimeout(() => console.log('2'), 0);
Promise.resolve().then(() => console.log('3'));
(async () => {
  console.log('4');
  await null;
  console.log('5');
})();
console.log('6');
```

- `1 4 6 3 5 2`
- 동기 코드 → 마이크로태스크 전부(then, await 이후) → 태스크 하나(setTimeout)

→ 마이크로태스크가 계속 쌓이면
- 큐가 빌 때까지 처리해서 렌더링이 계속 밀리는 문제

→ 무거운 계산으로 화면이 멈출 때
- 작업을 쪼개서 중간에 메인 스레드 양보, 또는 Web Worker

### Browser Rendering (10주차)

Q. HTML 받고 화면에 그려지기까지
- DOM + CSSOM → Render Tree → Layout → Paint → Composite

→ CSS와 JS가 렌더링을 막는 방식 차이
- CSS는 렌더 블로킹, 일반 script는 파서 블로킹

→ defer vs async
- defer: 파싱 끝나고 문서 순서대로 실행
- async: 다운로드 끝나는 즉시 실행, 순서 보장 X

### Rendering 최적화 (11주차)

Q. Reflow와 Repaint
- Reflow: 크기·위치 변경 → Layout부터 다시
- Repaint: 색 같은 외형만 변경 → Paint부터
- transform, opacity는 Composite만

→ Virtual DOM이 항상 빠른지
- 아님. diff 계산 비용 추가. 장점은 변경을 모아서 필요한 부분만 반영해주는 것

→ key로 index를 쓰면 안 되는 이유
- 앞에 삽입하거나 정렬하면 index가 밀려서 전부 다른 항목으로 인식 → 불필요한 업데이트, input state가 다른 항목에 붙는 버그

→ 불필요한 리렌더링 줄이는 방법
- `React.memo`, `useMemo`/`useCallback`으로 참조 유지, state를 쓰는 컴포넌트 쪽으로 내리기

### Rendering Architecture (12주차)

Q. CSR, SSR, SSG 차이
- CSR: 빈 HTML + JS → 브라우저에서 렌더링, 첫 화면이 늦고 SEO 불리
- SSR: 요청마다 서버에서 HTML 생성, 첫 화면·SEO 유리, 대신 서버 부하
- SSG: 빌드 때 HTML 생성, 가장 빠르지만 자주 바뀌는 데이터엔 부적합

→ Hydration과 mismatch
- 서버가 보낸 HTML에 JS가 이벤트·상태를 연결하는 과정
- 서버와 클라이언트 첫 렌더 결과가 다르면 mismatch (`Date.now()`, `Math.random()`, `window` 접근) → 브라우저 전용 값은 `useEffect`에서 처리

→ SSR과 Server Component 차이
- SSR은 HTML을 미리 그려줄 뿐, 그 컴포넌트 JS도 내려가서 hydration
- Server Component는 서버에서만 실행, 클라이언트 번들에 미포함

### Web Performance (13주차)

Q. LCP가 느릴 때 확인 순서
- TTFB → 렌더링 막는 CSS/JS → LCP 이미지 크기·로드 시점, lazy 여부

→ 정적 파일 캐시 설정
- 해시 붙은 파일은 `max-age=31536000, immutable`, HTML은 `no-cache`

→ 검색 자동완성 API 호출 줄이기
- debounce로 입력이 멈춘 뒤 한 번만 호출
- 늦게 온 이전 응답이 최신 결과를 덮어쓰는 문제는 `AbortController`로 이전 요청 취소

## 종합

Q. 주소창에 URL 입력 후 화면이 뜨기까지
- 캐시 확인 → DNS → TCP → TLS → HTTP 요청·응답 → DOM/CSSOM → 렌더링 → JS 실행·hydration
- 면접관이 고른 단계에서 깊게 들어가는 방식

Q. 좋아요 버튼 연타 처리
- 요청 중 버튼 비활성화나 throttle
- 화면에 먼저 반영하고 실패 시 롤백 (낙관적 업데이트)
