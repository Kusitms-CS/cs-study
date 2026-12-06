# 14주차 - CS + Backend 모의면접

이번 주는 그동안 공부한 내용을 질문 형태로 다시 정리해봤다. 공통 CS부터 Java, Spring, JPA, DB, Redis, Architecture까지 이어서 살펴보려고 한다.

Spring은 기본 프록시 방식, JPA 구현 예시는 Hibernate를 기준으로 정리했다. DB마다 동작이 다른 부분은 PostgreSQL을 예로 들었다.

## 1. 공통 CS

### Q1. HashMap은 항상 O(1)일까?

HashMap의 `get`, `put`은 해시가 버킷에 잘 분산되어 있을 때 상수 시간 성능을 기대할 수 있다. 같은 버킷에 값이 몰리면 비교하는 데 시간이 더 걸린다. 값을 추가하다가 용량을 늘려야 하면 기존 데이터를 재배치하는 비용도 생긴다. O(1)이라는 말이 모든 호출의 실행 시간을 보장하는 것은 아니다.

- **ArrayList 끝에 값을 추가할 때도 O(1)일까?** 분할 상환 O(1)이다. 대부분은 바로 추가하지만 내부 배열이 꽉 찼다면 더 큰 배열로 원소를 복사해야 해서 그 호출은 O(n)이 될 수 있다.
- **ConcurrentHashMap을 쓰면 동시성 문제는 끝날까?** `get`으로 읽고 계산한 뒤 `put`하는 전체 과정까지 원자적으로 묶어주지는 않는다. 이런 작업에는 `compute`, `merge` 같은 연산이 맞는지 살펴볼 필요가 있다. Map에 넣어둔 객체의 필드를 여러 스레드가 바꾸는 문제도 따로 남는다.

참고: [Java — HashMap](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/HashMap.html), [ArrayList](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/ArrayList.html), [ConcurrentHashMap](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/ConcurrentHashMap.html).

### Q2. 프로세스와 스레드는 어떻게 다를까?

프로세스는 실행에 필요한 자원과 주소 공간을 관리하는 단위다. 스레드는 그 안에서 실제로 코드를 실행하는 흐름이라고 생각하면 된다. 같은 프로세스의 스레드들은 힙이나 열린 파일을 공유하고 각자의 스택과 실행 상태를 가진다.

공유 메모리를 바로 사용할 수 있으니 데이터를 주고받기 편하지만 같은 값을 동시에 수정할 때는 문제가 생길 수 있다.

- **동시성과 병렬성은 같은 말일까?** 동시성은 여러 작업을 진행 중인 상태로 다루는 것이고 병렬성은 여러 작업을 같은 시점에 실행하는 것이다. CPU 코어가 하나여도 작업을 번갈아 실행하면 동시성을 구현할 수 있다.
- **지역 변수는 스택에 있으니 안전하지 않을까?** 그 변수가 가리키는 객체까지 스레드 전용인 것은 아니다. 여러 스레드가 같은 객체를 참조한다면 메서드 안에서 필드를 바꾸더라도 동시 접근 문제가 생길 수 있다.

참고: [Linux man-pages — pthreads](https://man7.org/linux/man-pages/man7/pthreads.7.html), [JVM Specification — Run-Time Data Areas](https://docs.oracle.com/javase/specs/jvms/se25/html/jvms-2.html#jvms-2.5).

### Q3. 가상 메모리에서 Page Fault는 왜 생길까?

프로세스가 사용하는 가상 주소는 물리 메모리에 매핑된다. 이때 메모리를 페이지 단위로 다루는 방식이 페이징이다. 접근한 페이지의 매핑이나 권한을 처리해야 할 때 page fault가 발생할 수 있다.

이름에 fault가 들어가지만 무조건 프로그램이 잘못됐다는 말은 아니다. 운영체제가 필요한 페이지를 준비한 뒤 실행을 이어갈 수 있는 경우도 있다.

- **page fault가 나면 항상 디스크를 읽을까?** Linux에서는 I/O 없이 해결하는 minor fault와 I/O가 필요한 major fault를 구분한다. 새 페이지를 할당하거나 copy-on-write를 처리하는 경우도 있어서 디스크 접근과 바로 연결하면 안 된다.
- **메모리가 넉넉하면 발생하지 않을까?** 지연 할당이나 매핑 상태 때문에 여전히 생길 수 있다. 다만 접근 권한을 어기거나 유효하지 않은 주소에 접근한 경우라면 페이지를 준비하는 것만으로 해결되지 않을 수 있다.

참고: [Linux Kernel — Memory concepts](https://docs.kernel.org/admin-guide/mm/concepts.html), [Linux man-pages — mmap](https://man7.org/linux/man-pages/man2/mmap.2.html), [getrusage의 minor/major fault](https://man7.org/linux/man-pages/man2/getrusage.2.html).

### Q4. TCP를 쓰면 주문도 한 번만 처리될까?

TCP는 바이트를 순서대로 신뢰성 있게 전달한다. 그런데 서버가 주문을 저장한 뒤 응답을 보내는 도중 연결이 끊겼다면 어떨까? 클라이언트는 주문이 실패한 건지 응답만 못 받은 건지 알기 어렵다. 같은 요청을 다시 보내면 이미 저장한 주문이 한 번 더 생성될 수도 있다.

그래서 중복 주문은 요청을 구분할 식별자와 DB의 유일성 제약 등으로 따로 막아야 한다. TCP가 업무 처리까지 한 번으로 제한해주는 것은 아니다.

- **3-way handshake는 무엇을 하는 과정일까?** 양쪽의 초기 시퀀스 번호를 교환하고 송수신에 필요한 연결 상태를 설정한다. 개별 주문이 처리됐는지 확인하는 절차는 아니다.
- **HTTP는 항상 TCP를 사용할까?** HTTP/3는 UDP 기반의 QUIC을 사용한다. HTTP의 동작, 전송 계층의 신뢰성, 주문 중복 처리는 각각 다른 문제다.

참고: [RFC 9293 — TCP](https://www.rfc-editor.org/rfc/rfc9293.html), [RFC 9110 — Idempotent Methods](https://www.rfc-editor.org/rfc/rfc9110.html#section-9.2.2), [RFC 9114 — HTTP/3](https://www.rfc-editor.org/rfc/rfc9114.html).

### Q5. HTTP가 Stateless한데 로그인은 어떻게 유지할까?

HTTP는 이전 요청의 연결 상태에 기대지 않고 각 요청의 의미를 해석한다. 로그인 상태는 애플리케이션에서 별도로 관리한다. 쿠키에 담긴 세션 ID로 서버의 세션을 찾거나 요청에 담긴 토큰을 검증하는 식이다.

HTTP가 stateless하다고 해서 서비스에 상태를 저장할 수 없는 것은 아니다.

- **JWT를 쓰면 서버에 저장할 상태가 없어질까?** 서명 검증으로 매 요청의 세션 조회를 줄일 수는 있다. 그래도 refresh token이나 강제 로그아웃, 폐기 목록을 관리한다면 서버 상태가 필요할 수 있다.
- **JWT는 디코딩해서 값만 읽으면 될까?** 허용한 알고리즘과 키로 서명을 검증하고 만료, 발급자, 수신 대상 등 용도에 필요한 클레임을 확인해야 한다. 서명이 있다고 내용까지 암호화된 것도 아니다.

참고: [RFC 9110 — Stateless](https://www.rfc-editor.org/rfc/rfc9110.html#section-3.3), [RFC 8725 — JWT Best Current Practices](https://www.rfc-editor.org/rfc/rfc8725.html).

### Q6. CORS를 설정하면 CSRF도 막을 수 있을까?

CORS는 다른 origin의 응답을 브라우저가 스크립트에 공유해도 되는지 다룬다. CSRF는 피해자의 인증 정보가 자동으로 붙는 요청을 공격자가 유도하는 공격이다.

브라우저에서 응답을 읽지 못했어도 서버는 이미 요청을 처리했을 수 있다. CORS 설정만으로 CSRF까지 막았다고 보기 어려운 이유다.

- **다른 origin에 요청하면 항상 preflight부터 보낼까?** 조건을 충족하는 요청은 preflight 없이 바로 전송된다. 반대로 preflight가 필요한 요청은 검사에 실패하면 실제 요청을 보내지 않을 수 있다.
- **JWT 인증이면 CSRF는 신경 쓰지 않아도 될까?** JWT인지보다 어떻게 보내는지가 중요하다. 브라우저가 자동으로 전송하는 인증 쿠키에 JWT를 담았다면 CSRF도 생각해야 한다. CSRF 토큰이나 SameSite는 적용 조건에 맞게 사용한다.

참고: [MDN — CORS](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/CORS), [Spring Security — CSRF](https://docs.spring.io/spring-security/reference/servlet/exploits/csrf.html).

## 2. Java / JVM

### Q7. GC가 있는데 메모리 누수는 왜 생길까?

GC는 객체에 도달할 수 있는지 등을 보고 메모리를 회수한다. 업무에서 더 이상 쓰지 않는 객체인지까지 알아서 판단하지는 못한다.

사용이 끝난 객체라도 static 컬렉션이나 리스너가 계속 강하게 참조하면 회수되지 않을 수 있다. 캐시에 데이터를 계속 쌓아두거나 리스너, ThreadLocal을 정리하지 않는 경우도 여기에 해당한다. 참조가 언제까지 남는지 살펴볼 필요가 있다.

- **힙을 늘리면 해결되지 않을까?** 메모리가 부족해지는 시점은 늦출 수 있다. 하지만 계속 참조를 쌓는 코드는 그대로다. 부하와 객체 할당량, GC 이후에도 남는 메모리, 객체의 참조 경로를 함께 봐야 한다.
- **GC는 모두 같은 방식으로 멈출까?** JVM 규격은 특정 GC 알고리즘을 강제하지 않는다. 사용하는 수집기와 설정에 따라 처리량, 지연, 메모리 사용 사이의 선택도 달라진다.

참고: [Java — Reachability](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/ref/package-summary.html), [JVM Specification — Heap](https://docs.oracle.com/javase/specs/jvms/se25/html/jvms-2.html#jvms-2.5.3).

### Q8. volatile을 붙이면 count++도 안전할까?

`count++`는 값을 읽고, 더하고, 다시 쓰는 작업이다. 두 스레드가 같은 값을 읽었다면 둘 다 증가시켜도 한쪽 결과가 덮어써질 수 있다.

`volatile`은 해당 변수의 쓰기와 이후 읽기 사이에서 가시성과 순서를 보장하지만 이 세 단계를 하나로 묶지는 않는다. 단일 카운터라면 원자적 증가 연산을 사용할 수 있다. 여러 필드의 조건을 함께 지켜야 한다면 같은 락으로 작업 전체를 보호하는 방법 등을 생각해볼 수 있다.

- **synchronized도 가시성을 보장할까?** 같은 모니터의 unlock과 이후 lock 사이에는 happens-before 관계가 있다. 한 번에 한 스레드만 실행시키는 것과 함께 변경한 값을 볼 수 있도록 하는 보장도 있다.
- **서버가 여러 대여도 보호할까?** JVM 안의 락과 원자 변수는 다른 프로세스까지 조율하지 않는다. 공유 데이터가 DB나 Redis에 있다면 그 저장소의 원자 연산 등으로 다뤄야 한다.

참고: [Java Language Specification — Happens-before Order](https://docs.oracle.com/javase/specs/jls/se25/html/jls-17.html#jls-17.4.5).

## 3. Spring

### Q9. DI를 쓰는 이유는 무엇이고 Singleton 빈에서는 무엇을 조심해야 할까?

DI는 필요한 객체를 직접 생성하지 않고 외부에서 전달받는 방식이다. 생성자에 필요한 의존성을 드러내면 다른 구현으로 바꾸거나 테스트용 객체를 넣기 편하다.

Spring의 기본 singleton은 컨테이너 안에서 빈 정의마다 하나의 인스턴스를 공유한다. 요청마다 새 객체가 만들어지는 것은 아니다.

- **공유하는 객체니까 thread-safe할까?** singleton 자체가 동시 접근을 막아주지는 않는다. 서비스 필드에 현재 사용자 ID나 주문 상태를 넣으면 여러 요청이 같은 필드를 덮어쓸 수 있다. 요청마다 달라지는 값은 매개변수나 지역 변수 등 알맞은 범위에서 다룬다.
- **DI를 하려면 모든 클래스에 인터페이스가 필요할까?** 꼭 그렇지는 않다. 구현을 바꿀 부분이나 테스트 요구를 보고 정하면 된다. 구현이 하나인 클래스마다 인터페이스를 추가해야 DI가 되는 것은 아니다.

참고: [Spring Framework — Dependency Injection](https://docs.spring.io/spring-framework/reference/core/beans/dependencies/factory-collaborators.html), [Bean Scopes](https://docs.spring.io/spring-framework/reference/core/beans/factory-scopes.html).

### Q10. @Transactional을 붙였는데 적용되지 않는 이유는 무엇일까?

기본 프록시 방식에서는 외부 호출이 트랜잭션 프록시를 지나야 시작, 참여, 커밋, 롤백 처리가 적용된다. 같은 객체 안에서 `this`로 다른 메서드를 호출하면 프록시를 다시 지나지 않는다. 호출한 메서드의 트랜잭션 설정도 새로 적용되지 않는다.

다만 바깥에 이미 트랜잭션이 있었다면 그 안에서 실행될 수 있다. 자기 호출이라고 해서 항상 트랜잭션이 없는 것은 아니다.

- **REQUIRED와 REQUIRES_NEW는 어떻게 다를까?** `REQUIRED`는 기존 트랜잭션이 있으면 참여한다. `REQUIRES_NEW`는 바깥 트랜잭션을 보류하고 독립 트랜잭션을 사용한다. JDBC 환경에서는 안쪽 작업에 추가 커넥션이 필요할 수 있어서 풀 용량과 락 대기도 생각해야 한다.
- **예외를 catch하면 커밋될까?** 기본적으로 프록시 밖으로 전파된 `RuntimeException`, `Error`는 롤백 대상이고 checked exception은 별도 규칙이 필요하다. 예외를 잡아서 정상 반환해도 안쪽 참여자가 이미 rollback-only로 표시했다면 최종 커밋은 실패할 수 있다. 어디서 예외를 잡았는지와 설정한 롤백 규칙을 같이 봐야 한다.

참고: [Spring Framework — Using @Transactional](https://docs.spring.io/spring-framework/reference/data-access/transaction/declarative/annotations.html), [Transaction Propagation](https://docs.spring.io/spring-framework/reference/data-access/transaction/declarative/tx-propagation.html).

## 4. JPA

### Q11. 엔티티의 필드만 바꿨는데 UPDATE가 나가는 이유는 무엇일까?

영속성 컨텍스트가 관리하는 엔티티의 변경을 감지하고 flush 때 DB에 반영하기 때문이다. 일반적인 쓰기 트랜잭션에서 엔티티를 조회해 수정하고 정상 커밋하면 이 과정이 이어진다.

현재 관리 중인 객체라는 조건이 중요하다. 새 객체나 준영속 객체의 필드만 바꾼다고 자동으로 UPDATE가 실행되지는 않는다.

- **flush하면 커밋된 걸까?** SQL을 실행해 DB와 동기화한 것이고 트랜잭션은 아직 롤백할 수 있다. 영속성 컨텍스트가 비워지는 것도 아니다.
- **1차 캐시가 있는데 JPQL은 왜 DB를 조회할까?** 조건에 맞는 행을 찾아야 하기 때문이다. 조회 결과에 이미 관리 중인 식별자가 있다면 그 인스턴스를 사용한다. 같은 엔티티를 같은 객체로 관리하는 기능과 쿼리 결과를 보관하는 캐시는 다르다.

참고: [Jakarta Persistence — Entity Operations](https://jakarta.ee/specifications/persistence/3.2/jakarta-persistence-spec-3.2.html#a1060).

### Q12. LAZY로 설정하면 N+1이 없어질까?

LAZY는 연관 데이터의 조회를 미루는 설정이다. 목록을 가져온 뒤 각 엔티티의 연관 데이터를 하나씩 사용하면 추가 조회가 반복될 수 있다. EAGER도 별도 SELECT로 데이터를 가져올 수 있으니 설정만 바꾼다고 해결되는 문제는 아니다.

조회 메서드가 끝나는 시점만 보면 놓치기 쉽다. DTO로 변환하거나 응답을 직렬화하면서 연관 데이터에 접근하는 곳까지 SQL 횟수와 지연을 봐야 한다.

- **fetch join으로 한 번에 가져오면 될까?** 필요한 연관관계를 함께 로딩할 수 있다. 다만 컬렉션을 조인하면 SQL 행 수가 늘어난다. Hibernate에서 컬렉션 fetch join과 페이징을 같이 사용하면 메모리 페이징을 하거나 설정에 따라 실패할 수 있다.
- **페이징이 필요한 목록은 어떻게 가져올까?** 루트 목록을 먼저 페이징하고 컬렉션은 배치 조회하는 방법이 있다. ID를 먼저 페이징한 뒤 필요한 데이터를 가져올 수도 있다. 두 번 조회한다면 최종 정렬 순서와 그사이 데이터가 바뀌는 경우도 생각해야 한다.

참고: [Hibernate — Fetching](https://docs.hibernate.org/orm/7.1/userguide/html_single/#fetching), [HQL — Association fetching](https://docs.hibernate.org/orm/7.1/querylanguage/html_single/#explicit-fetch-join).

## 5. DB

### Q13. ACID와 격리 수준은 어떤 관계일까?

ACID는 트랜잭션의 원자성, 일관성, 격리성, 지속성을 뜻한다. 격리 수준은 동시에 실행하는 트랜잭션이 서로의 변경을 어디까지 볼 수 있는지 정한다.

여기서 일관성은 DB 제약과 애플리케이션 로직으로 업무에서 반드시 지켜야 할 조건을 유지하는 문제도 포함한다. 트랜잭션을 붙였다는 이유만으로 모든 업무 규칙이 자동으로 지켜지지는 않는다.

- **Repeatable Read에서는 phantom read가 생길까?** SQL 표준에서 허용하는 것과 실제 DB 구현은 다를 수 있다. PostgreSQL의 Repeatable Read는 phantom read를 막지만 직렬화 이상까지 전부 막지는 않는다.
- **Serializable이면 재시도도 필요 없을까?** 직렬로 실행한 것과 같은 결과를 유지하려고 충돌한 트랜잭션을 실패시킬 수 있다. 그때는 트랜잭션 전체를 다시 시도해야 한다. 외부에 발생시킨 부수 효과가 중복되는지도 함께 봐야 한다.

참고: [PostgreSQL — Transaction Isolation](https://www.postgresql.org/docs/current/transaction-iso.html).

### Q14. 복합 인덱스의 컬럼 순서는 어떻게 정할까?

실제 쿼리가 무엇으로 필터링하고 어떤 순서로 데이터를 가져오는지부터 본다. B-tree 복합 인덱스는 앞쪽 컬럼의 조건이 탐색 범위를 줄이는 데 중요하다. `WHERE user_id = ? ORDER BY created_at`이라면 `(user_id, created_at)`을 후보로 생각해볼 수 있다.

인덱스를 추가하면 저장 공간과 쓰기 비용도 늘어난다. 데이터 분포, 실행 계획, 실제 부하를 보고 효과가 있는지 판단해야 한다.

- **앞쪽 컬럼 조건이 없으면 인덱스를 못 쓸까?** 절대 못 쓴다고 하기는 어렵다. PostgreSQL의 skip scan처럼 구현과 데이터 분포에 따른 최적화도 있다. 인덱스를 사용하는 것과 효율적으로 사용하는 것은 구분할 필요가 있다.
- **EXPLAIN ANALYZE는 실행 계획만 보여줄까?** 실제 문장을 실행한다. 운영 데이터 변경이나 잠금에 영향을 줄 수 있으니 실행할 문장을 먼저 봐야 한다. 결과에서는 추정 행 수와 실제 행 수, 반복 횟수, 버퍼 접근을 비교한다.

참고: [PostgreSQL — Multicolumn Indexes](https://www.postgresql.org/docs/current/indexes-multicolumn.html), [EXPLAIN](https://www.postgresql.org/docs/current/sql-explain.html).

### Q15. 낙관적 락과 비관적 락은 언제 사용할까?

낙관적 방식은 버전 등으로 충돌을 알아내고 실패하거나 다시 시도한다. 비관적 방식은 DB 락으로 충돌하는 접근을 조율한다. 대신 락을 기다리는 시간이나 데드락이 생길 수 있다.

충돌이 얼마나 자주 일어나는지, 작업이 얼마나 긴지, 다시 실행하는 비용이 어느 정도인지 보고 선택할 수 있다. 낙관적 방식이라도 실제 UPDATE 과정에서 DB 락을 전혀 쓰지 않는 것은 아니다.

- **재고를 조회한 다음 하나 줄이면 안전할까?** 여러 요청이 같은 재고를 읽고 덮어쓰면 문제가 생길 수 있다. `stock >= 수량` 조건과 감소를 하나의 UPDATE로 묶고 영향받은 행 수를 보는 방법이 있다. 버전 검사나 알맞은 락으로 조건을 지키는 방법도 있다.
- **데드락은 어떻게 줄일까?** 자원을 접근하는 순서를 통일하고 트랜잭션을 짧게 가져간다. PostgreSQL은 데드락을 감지하면 한 트랜잭션을 중단한다. 다시 시도할 때는 실패한 트랜잭션 전체를 대상으로 횟수를 제한하고 같은 효과가 중복되는지도 봐야 한다.

참고: [Jakarta Persistence — Optimistic Locking](https://jakarta.ee/specifications/persistence/3.2/jakarta-persistence-spec-3.2.html#a2056), [PostgreSQL — Explicit Locking](https://www.postgresql.org/docs/current/explicit-locking.html).

## 6. Redis

### Q16. DB를 수정하고 캐시를 지우면 최신 값만 남을까?

Cache Aside는 캐시에 값이 없으면 애플리케이션이 DB에서 읽어 채우는 방식이다. 그렇다면 DB를 커밋한 뒤 캐시를 삭제하면 끝일까?

읽기 요청이 예전 값을 가져온 상태에서 다른 요청이 DB를 수정하고 캐시를 지웠다고 생각해보자. 읽기 요청은 뒤늦게 예전 값을 캐시에 넣을 수 있다. 삭제 자체가 실패한 경우와 삭제 뒤에 예전 값이 다시 들어간 경우는 다르다. 오래된 값을 얼마나 허용할지에 따라 TTL, 버전 검증, 재시도 등을 정해야 한다.

- **Local Cache와 Redis는 무엇이 다를까?** Local Cache는 프로세스 안에서 바로 읽을 수 있지만 서버마다 사본이 따로 있다. Redis는 공유 저장소로 구성할 수 있지만 네트워크와 장애를 고려해야 한다. DB와 자동으로 같은 값이 되는 것도 아니다.
- **TTL이 남아 있는데 키가 없어질 수도 있을까?** 메모리가 부족하면 eviction으로 먼저 없어질 수 있다. 반대로 일반 `SET`으로 덮어쓰면 기존 TTL이 사라진다. 저장할 때 만료 옵션을 다시 줄지, `KEEPTTL`로 유지할지 의도를 정해야 한다.
- **같은 키에 동시에 miss가 난다면?** 같은 값을 다시 만드는 요청을 합치거나 로딩을 조율해서 DB 요청을 줄인다. 여러 키의 TTL에 편차를 주는 것만으로는 한 인기 키에 몰리는 요청까지 해결되지 않는다.

참고: [Microsoft — Cache-Aside](https://learn.microsoft.com/en-us/azure/architecture/patterns/cache-aside), [Redis — SET](https://redis.io/docs/latest/commands/set/), [Key eviction](https://redis.io/docs/latest/develop/reference/eviction/).

### Q17. Redis 락을 얻으면 작업이 끝날 때까지 안전할까?

단일 Redis에서 `SET lock-key token NX PX 10000`을 사용하면 키가 없을 때만 락을 만들고 만료도 같이 설정할 수 있다. 그런데 작업이 10초 안에 끝나지 않으면 어떨까? 락은 만료돼도 실행 중인 코드는 그대로 진행될 수 있다.

해제할 때도 그냥 삭제하면 안 된다. 획득 시도마다 만든 소유자 토큰을 비교하고 내 락일 때만 삭제하도록 Lua 등으로 묶어야 한다. 그래야 만료 후 다른 요청이 얻은 락을 지우지 않는다. 그래도 기존 작업이 재개돼 DB에 쓰는 문제까지 막은 것은 아니다.

- **fencing token은 무엇이 다를까?** 락 획득 순서대로 증가하는 번호를 발급하고 보호할 저장소가 오래된 번호의 쓰기를 거절하도록 한다. 임의의 소유자 토큰은 락을 해제할 권한을 확인하는 용도라 역할이 다르다.
- **락 키도 eviction될까?** 정책에 따라 만료 전에도 없어질 수 있다. 캐시와 분리한 `noeviction` 저장소 등을 검토하고 메모리 부족 오류도 처리해야 한다. 이것만으로 비동기 복제의 failover나 만료 문제가 해결되지는 않는다.
- **재고 처리에도 이 락 하나면 충분할까?** 반드시 지켜야 할 조건은 DB 조건부 갱신, 버전 검사, 제약 등으로 최종 저장소에서도 보호해야 한다. 캐시를 중복해서 만드는 일을 줄이는 것과 재고가 잘못 바뀌는 일을 막는 것은 요구하는 보장이 다르다.

참고: [Redis — Distributed Locks](https://redis.io/docs/latest/develop/clients/patterns/distributed-locks/), [Key eviction](https://redis.io/docs/latest/develop/reference/eviction/).

## 7. Architecture

### Q18. 서버를 두 배로 늘리면 처리량도 두 배가 될까?

Scale-up은 한 서버의 CPU, 메모리 같은 자원을 늘리는 것이고 Scale-out은 서버 수를 늘리는 것이다. 앱 서버가 부족해서 느린 상황이라면 나눠 처리하는 효과가 있을 것이다.

그런데 DB 락이나 외부 API에서 기다리고 있다면 앱 서버만 늘려도 그 부분은 그대로다. 서버가 늘면서 전체 DB 커넥션과 동시 요청만 더 많아질 수도 있다. 어디서 막히는지와 확장 전후의 지표를 같이 봐야 하는 이유다.

- **Load Balancer는 무엇을 할까?** 여러 대상에 요청을 나누고 상태를 확인한다. 분배 알고리즘과 헬스 체크 기준에 따라 결과가 달라진다. 서버 수대로 요청이 똑같이 나뉜다고 가정할 수는 없다.
- **Stateless Server는 DB도 없어야 할까?** 특정 서버의 메모리에만 남아 있는 이전 요청 상태에 기대지 않고 다음 요청을 처리한다는 말이다. 세션, 파일, 업무 데이터는 공유 저장소 등에 둘 수 있다. sticky session으로 같은 서버에 보내더라도 그 서버가 죽었을 때 상태를 복구하는 문제는 남는다.

참고: [AWS — Application Load Balancer](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/introduction.html), [Microsoft — Cache-Aside의 로컬 사본 고려 사항](https://learn.microsoft.com/en-us/azure/architecture/patterns/cache-aside).

### Q19. 읽기 요청은 전부 replica로 보내도 될까?

비동기 복제에서는 primary에서 커밋한 값이 replica에 아직 반영되지 않았을 수 있다. 사용자가 정보를 수정하고 바로 다시 읽었는데 예전 값이 보이는 경우다.

읽기 부하를 나눌 수는 있지만 모든 요청이 같은 수준의 최신성을 요구하지는 않는다. 방금 쓴 값이 꼭 보여야 한다면 primary에서 읽거나 필요한 복제 위치까지 반영됐는지 확인하는 방법 등을 사용할 수 있다.

- **동기 복제라면 무조건 최신일까?** 무엇을 기다리는 설정인지부터 봐야 한다. PostgreSQL에서 로그를 수신하거나 디스크에 기록한 것과 standby가 replay한 것은 다르다. 읽는 시점에 값이 보이려면 그 조건과 실제 읽을 replica까지 맞아야 한다.
- **replica가 있으면 백업도 된 걸까?** 잘못 삭제한 데이터도 그대로 복제될 수 있다. 이전 시점으로 되돌리려면 별도 백업과 로그, 복구 절차가 필요하다.

참고: [PostgreSQL — Streaming / Synchronous Replication](https://www.postgresql.org/docs/current/warm-standby.html), [Continuous Archiving and Point-in-Time Recovery](https://www.postgresql.org/docs/current/continuous-archiving.html).

### Q20. MQ로 비동기 처리하면 무엇이 달라질까?

동기는 호출 결과를 기다리며 흐름을 이어간다. 비동기는 작업 완료를 기다리는 방식과 그 뒤의 처리를 분리한다. MQ를 두면 생산자와 소비자가 서로 다른 속도로 작업하고 요청이 몰릴 때 큐에 쌓아둘 수 있다.

다만 처리할 일이 없어지는 것은 아니다. 소비 속도보다 계속 많이 들어오면 큐가 쌓이고 처리도 늦어진다. 메시지의 유실, 중복, 순서와 함께 재시도한 뒤에도 실패하는 메시지를 어떻게 다룰지 정해야 한다.

- **DB 커밋 직후 메시지를 보내기 전에 서버가 죽으면?** 업무 변경과 outbox 레코드를 같은 DB 트랜잭션에 남기고 별도 전달자가 발행하는 방법이 있다. 전달자가 다시 보내는 과정에서 중복될 수 있으니 소비자도 멱등하게 처리해야 한다.
- **DB 처리는 끝났는데 ack 전에 죽으면?** 같은 메시지가 다시 전달될 수 있다. 처리 식별자의 유일성 확인과 업무 변경을 같은 DB 트랜잭션에 묶는 등의 방법으로 중복 효과를 막는다. 외부 결제나 메일 발송은 그 DB 트랜잭션에 묶이지 않으므로 별도 멱등 처리와 복구 방법이 필요하다.
- **publisher confirm을 받으면 소비자 처리도 끝난 걸까?** 브로커가 발행을 수락하는 확인과 소비자의 처리 완료 ack는 다른 단계다. 발행, 큐 보존, 소비 중 어디까지 확인한 것인지 나누어 봐야 한다.

참고: [RabbitMQ — Reliability Guide](https://www.rabbitmq.com/docs/reliability), [AWS — Transactional outbox](https://docs.aws.amazon.com/prescriptive-guidance/latest/cloud-design-patterns/transactional-outbox.html).

## 8. 주문 요청이 중복되고 상품 조회도 느려졌다면?

서버가 여러 대이고 상품 상세는 Redis에 캐시하는 상황을 생각해보자. 주문 요청이 타임아웃으로 다시 들어올 수 있고 주문 후 알림은 MQ로 처리한다. 상품 설명은 잠깐 예전 값이 보여도 괜찮지만 재고가 음수가 되거나 같은 주문이 두 번 만들어지면 안 된다.

우선 타임아웃이 DB 커밋 전인지 후인지부터 알아야 한다. 같은 요청인지 구분할 키가 있는지도 필요하다. 조회가 느린 이유 역시 DB 쿼리, 커넥션 대기, 캐시 miss 중 어디에 있는지 봐야 한다. 이 부분을 모르고 락을 추가하거나 서버부터 늘리면 원인은 그대로 남을 수 있다.

### 같은 주문을 두 번 만들지 않으려면

요청 식별자를 사용자와 작업 범위에 맞게 정하고 DB 유일성 제약으로 같은 요청을 조율한다. 같은 키에 다른 내용이 들어오거나 아직 처리 중일 때 어떻게 응답할지도 정해야 한다.

주문 기록과 조건부 재고 차감 등은 같은 DB 트랜잭션에서 처리한다. 재고가 부족할 때와 락 대기, 직렬화 실패가 났을 때의 응답과 재시도도 구분한다. 이미 끝난 요청이 다시 들어오면 저장한 결과로 연결할 수 있다. 이때 응답만 유실된 경우와 replica가 늦어서 결과가 안 보이는 경우도 생각해야 한다.

### 주문 이후 알림을 보내려면

주문, 재고 변경과 함께 outbox에 이벤트를 남기고 커밋한다. 별도 전달자가 이벤트를 발행하더라도 발행 성공 후 전달 상태를 기록하기 전에 죽으면 같은 이벤트가 다시 나갈 수 있다.

소비자는 중복 전달돼도 효과가 반복되지 않게 처리하고 처리가 확정된 뒤 ack를 보낸다. 외부 알림 제공자가 타임아웃을 반환했다면 실제로 발송됐는지 확인할 방법도 필요하다.

### 상품 조회가 느리다면

SQL과 인덱스, N+1부터 살펴보고 캐시 키, TTL, 무효화, 동시 miss 대응을 확인한다. 캐시가 통째로 비었을 때도 DB로 들어가는 요청을 감당할 수 있는지 봐야 한다.

주문의 정확성은 DB에서 지키고 알림은 재전달될 수 있다는 전제로 처리한다. 서버 한 대의 메모리 락만으로 주문을 보호할 수는 없다. 조회 성능은 실제로 막히는 부분을 찾은 뒤 쿼리와 캐시를 조정한다.

여기까지는 앞의 질문들을 연결한 예시다. 외부 결제까지 들어간다면 DB 롤백만으로 결제도 취소되지는 않는다. 결제 제공자의 멱등 처리, 상태 조회, 보상 처리까지 추가로 생각해야 한다.
