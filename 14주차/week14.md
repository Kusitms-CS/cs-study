# 14주차 - CS + 백엔드 직군 모의면접

## 1. Java

### Q1. JVM, JRE, JDK의 차이는 무엇인가요?

**모범 답변**

JVM은 Java Bytecode를 실행하는 가상 머신입니다. 운영체제마다 다른 JVM 구현체가 존재하기 때문에 동일한 Bytecode를 다양한 환경에서 실행할 수 있습니다.

JRE는 JVM과 Java 프로그램 실행에 필요한 라이브러리 등을 포함한 실행 환경이며, JDK는 컴파일러와 개발 도구까지 포함한 개발 환경입니다.

Java 소스 코드는 `javac`를 통해 Bytecode로 컴파일되고, JVM은 이를 해석하거나 JIT 컴파일을 통해 기계어로 변환하여 실행합니다.

**꼬리 질문**
- Java가 플랫폼 독립적인 이유는 무엇인가요?
- JVM의 Interpreter와 JIT Compiler는 어떤 차이가 있나요?
- JVM의 Runtime Data Area에는 어떤 영역이 있나요?

### Q2. ==와 equals()의 차이는 무엇인가요?

**모범 답변**

`==`는 기본형에서는 값을 비교하고, 참조형에서는 두 변수가 동일한 객체를 참조하는지 비교합니다.

`equals()`는 객체의 동등성을 비교하기 위한 메서드입니다. Object 클래스의 기본 구현은 참조 동일성을 비교하지만, String과 같은 클래스에서는 값의 동등성을 비교하도록 재정의되어 있습니다.

```java
String a = new String("hello");
String b = new String("hello");

System.out.println(a == b);      // false
System.out.println(a.equals(b)); // true
```

`equals()`를 재정의할 때는 `hashCode()`도 함께 재정의해야 합니다. 동등한 객체는 동일한 Hash Code를 반환해야 한다는 규약이 있기 때문입니다.

**꼬리 질문**
- equals()와 hashCode()를 함께 재정의해야 하는 이유는 무엇인가요?
- HashMap은 Key를 어떻게 비교하나요?
- String이 불변 객체로 설계된 이유는 무엇인가요?

### Q3. HashMap과 ConcurrentHashMap의 차이는 무엇인가요?

**모범 답변**

HashMap은 Thread-Safe하지 않기 때문에 여러 Thread가 동시에 데이터를 수정하면 동시성 문제가 발생할 수 있습니다.

ConcurrentHashMap은 동시 접근을 고려하여 설계된 Map입니다. Java 8 이후 구현에서는 CAS와 세분화된 동기화 등을 활용하여 여러 Thread가 효율적으로 접근할 수 있도록 합니다.

| 구분 | HashMap | ConcurrentHashMap |
|---|---|---|
| Thread-Safe | X | O |
| null Key | 허용 | 허용하지 않음 |
| null Value | 허용 | 허용하지 않음 |
| 동시 접근 | 별도 동기화 필요 | 동시 접근 지원 |

단, ConcurrentHashMap을 사용하더라도 여러 메서드를 조합한 작업 전체가 자동으로 원자성을 보장받는 것은 아닙니다.

**꼬리 질문**
- ConcurrentHashMap은 모든 연산의 원자성을 보장하나요?
- `get()` 이후 `put()`을 수행하면 어떤 문제가 발생할 수 있나요?
- `computeIfAbsent()`는 어떤 상황에서 사용하나요?

### Q4. synchronized와 volatile의 차이는 무엇인가요?

**모범 답변**

`synchronized`는 특정 임계 영역에 한 번에 하나의 Thread만 접근하도록 제어합니다. 상호 배제뿐 아니라 메모리 가시성도 보장합니다.

`volatile`은 변수에 대한 읽기와 쓰기의 가시성 및 순서 보장을 제공하지만, 여러 연산으로 이루어진 복합 작업의 원자성은 보장하지 않습니다.

```java
private volatile int count = 0;

public void increase() {
    count++; // 원자적 연산이 아님
}
```

`count++`는 읽기, 증가, 쓰기 과정으로 이루어지기 때문에 여러 Thread가 동시에 실행하면 Lost Update가 발생할 수 있습니다.

이러한 상황에서는 synchronized나 AtomicInteger 등을 사용할 수 있습니다.

**꼬리 질문**
- AtomicInteger는 어떻게 원자성을 보장하나요?
- CAS란 무엇인가요?
- volatile만으로 Thread-Safety를 보장할 수 없는 이유는 무엇인가요?

### Q5. Garbage Collection은 어떻게 동작하나요?

**모범 답변**

GC는 더 이상 사용하지 않는 객체가 점유한 메모리를 회수하는 기능입니다.

Java에서는 일반적으로 GC Root에서 참조를 추적하여 도달 가능한 객체를 구분하고, 도달할 수 없는 객체를 회수 대상으로 판단합니다.

대표적인 GC 알고리즘에는 Mark-Sweep, Mark-Compact, Copying 등이 있습니다.

GC가 실행되는 과정에서는 애플리케이션 Thread가 일시적으로 중단되는 Stop-The-World가 발생할 수 있습니다.

**꼬리 질문**
- GC Root에는 어떤 것들이 포함되나요?
- Minor GC와 Major GC의 차이는 무엇인가요?
- G1 GC는 어떤 특징이 있나요?
- Java에서도 Memory Leak이 발생할 수 있나요?

---

## 2. Spring

### Q1. Spring의 IoC와 DI를 설명해 주세요.

**모범 답변**

IoC는 객체의 생성과 의존관계 관리에 대한 제어권을 개발자가 아닌 외부 컨테이너가 가지는 개념입니다.

DI는 객체가 필요로 하는 의존성을 외부에서 주입받는 방식으로, IoC를 구현하는 대표적인 방법입니다.

Spring은 IoC Container를 통해 Bean을 생성하고 의존관계를 관리합니다.

```java
@Service
public class OrderService {

    private final OrderRepository orderRepository;

    public OrderService(OrderRepository orderRepository) {
        this.orderRepository = orderRepository;
    }
}
```

생성자 주입을 사용하면 의존관계를 명확하게 표현할 수 있고, 필수 의존성을 누락하지 않도록 할 수 있습니다.

**꼬리 질문**
- 생성자 주입을 권장하는 이유는 무엇인가요?
- BeanFactory와 ApplicationContext의 차이는 무엇인가요?
- Spring Bean의 기본 Scope는 무엇인가요?

### Q2. Spring Bean의 Singleton Scope는 Thread-Safe한가요?

**모범 답변**

Spring의 Singleton Scope는 하나의 Bean 인스턴스를 여러 곳에서 공유하도록 관리하는 방식입니다.

하지만 Singleton으로 생성되었다고 해서 Thread-Safety가 자동으로 보장되는 것은 아닙니다.

여러 요청이 동일한 Bean을 사용하기 때문에 변경 가능한 인스턴스 변수를 공유하면 Race Condition이 발생할 수 있습니다.

```java
@Service
public class CounterService {

    private int count = 0;

    public void increase() {
        count++;
    }
}
```

따라서 일반적인 Service Bean은 상태를 가지지 않도록 설계하고, 요청별 데이터는 지역 변수나 별도의 저장소에서 관리하는 것이 좋습니다.

**꼬리 질문**
- Singleton Bean과 Singleton Pattern의 차이는 무엇인가요?
- 지역 변수는 여러 Thread가 공유하나요?
- Prototype Bean을 Singleton Bean에 주입하면 어떻게 되나요?

### Q3. @Transactional은 어떻게 동작하나요?

**모범 답변**

Spring의 선언적 트랜잭션은 일반적으로 AOP Proxy를 기반으로 동작합니다.

트랜잭션이 적용된 메서드를 호출하면 Proxy가 트랜잭션을 시작하고, 메서드 실행 결과에 따라 Commit 또는 Rollback을 수행합니다.

```text
Client
   ↓
Spring Proxy
   ↓
Transaction 시작
   ↓
Business Method 실행
   ↓
Commit / Rollback
```

기본적으로 RuntimeException과 Error가 발생하면 Rollback하며, Checked Exception은 별도 설정이 없으면 Rollback하지 않습니다.

**꼬리 질문**
- 같은 클래스 내부에서 @Transactional 메서드를 호출하면 어떻게 되나요?
- REQUIRED와 REQUIRES_NEW의 차이는 무엇인가요?
- Checked Exception에서도 Rollback하려면 어떻게 해야 하나요?
- UnexpectedRollbackException은 언제 발생하나요?

### Q4. Spring MVC의 요청 처리 과정을 설명해 주세요.

**모범 답변**

Spring MVC에서는 DispatcherServlet이 Front Controller 역할을 수행합니다.

요청이 들어오면 HandlerMapping을 통해 처리할 Controller를 찾고, HandlerAdapter를 통해 해당 메서드를 실행합니다.

```text
Client
   ↓
Filter
   ↓
DispatcherServlet
   ↓
HandlerMapping
   ↓
HandlerAdapter
   ↓
Controller
   ↓
Service
   ↓
Repository
```

Controller의 반환값은 필요에 따라 HttpMessageConverter 등을 거쳐 HTTP 응답으로 변환됩니다.

**꼬리 질문**
- Filter와 Interceptor의 차이는 무엇인가요?
- DispatcherServlet이 필요한 이유는 무엇인가요?
- @Controller와 @RestController의 차이는 무엇인가요?
- @ControllerAdvice는 어떤 역할을 하나요?

### Q5. Spring Security에서 JWT 인증은 어떻게 처리하나요?

**모범 답변**

클라이언트가 Authorization Header에 JWT를 포함하여 요청하면 서버는 Token의 서명과 만료 시간 등을 검증합니다.

검증이 성공하면 사용자 식별 정보와 권한을 바탕으로 Authentication 객체를 생성하고 SecurityContext에 저장합니다.

이후 Spring Security는 해당 인증 정보를 이용해 요청에 대한 인가를 수행합니다.

```text
JWT 수신
   ↓
서명 및 Claim 검증
   ↓
Authentication 생성
   ↓
SecurityContext 저장
   ↓
인가 처리
```

**꼬리 질문**
- Authentication과 SecurityContext의 차이는 무엇인가요?
- JWT를 사용하면 Session이 필요 없나요?
- JWT를 Cookie에 저장하면 CSRF 문제가 발생할 수 있나요?
- 401과 403의 차이는 무엇인가요?

---

## 3. JPA

### Q1. 영속성 컨텍스트란 무엇인가요?

**모범 답변**

영속성 컨텍스트는 JPA가 Entity를 관리하는 논리적인 공간입니다.

1차 Cache, 변경 감지, 쓰기 지연, 동일성 보장 등의 기능을 제공합니다.

EntityManager는 영속성 컨텍스트를 통해 Entity를 관리하며, 동일한 영속성 컨텍스트에서 같은 식별자의 Entity를 조회하면 동일한 객체 인스턴스를 반환합니다.

**꼬리 질문**
- Entity의 생명주기에는 어떤 상태가 있나요?
- 1차 Cache는 언제 비워지나요?
- JPQL을 실행하면 1차 Cache를 먼저 확인하나요?
- 영속성 컨텍스트와 Transaction의 관계는 무엇인가요?

### Q2. Dirty Checking은 어떻게 동작하나요?

**모범 답변**

Dirty Checking은 영속 상태의 Entity에서 발생한 변경 사항을 감지하여 데이터베이스에 반영하는 기능입니다.

Hibernate는 일반적으로 Entity의 기존 상태를 Snapshot으로 관리하고, Flush 시점에 현재 상태와 비교하여 변경 여부를 확인합니다.

```java
@Transactional
public void updateMember(Long id) {
    Member member = memberRepository.findById(id)
        .orElseThrow();

    member.changeName("Kim");
}
```

별도로 UPDATE Query를 작성하지 않아도 트랜잭션이 정상적으로 완료되는 과정에서 변경 사항이 반영될 수 있습니다.

**꼬리 질문**
- 준영속 Entity에서도 Dirty Checking이 동작하나요?
- Flush와 Commit의 차이는 무엇인가요?
- @Transactional(readOnly = true)에서는 어떻게 동작하나요?
- save()를 호출하지 않아도 UPDATE되는 이유는 무엇인가요?

### Q3. N+1 문제는 무엇이며 어떻게 해결하나요?

**모범 답변**

N+1 문제는 최초 Query 1번으로 N개의 Entity를 조회한 뒤, 각 Entity의 연관 데이터를 조회하기 위해 추가 Query가 N번 발생하는 문제입니다.

대표적인 해결 방법으로 Fetch Join, EntityGraph, Batch Fetching, DTO Projection 등이 있습니다.

조회하려는 데이터의 양과 연관관계의 특성에 따라 적절한 방법을 선택해야 합니다.

특히 1:N Fetch Join에서는 JOIN 결과 Row가 증가하므로 Pagination과 함께 사용할 때 주의해야 합니다.

**꼬리 질문**
- EAGER로 설정하면 N+1 문제가 해결되나요?
- Fetch Join과 일반 JOIN의 차이는 무엇인가요?
- 1:N Fetch Join에서 Pagination이 문제가 되는 이유는 무엇인가요?
- Batch Fetching은 어떻게 동작하나요?

### Q4. 낙관적 Lock과 비관적 Lock의 차이는 무엇인가요?

**모범 답변**

낙관적 Lock은 충돌이 자주 발생하지 않는다고 가정하고 Version을 이용해 데이터 수정 시점에 충돌을 감지하는 방식입니다.

비관적 Lock은 충돌 가능성을 고려하여 데이터베이스 Lock을 먼저 획득하고 다른 트랜잭션의 충돌하는 접근을 제한하는 방식입니다.

| 구분 | 낙관적 Lock | 비관적 Lock |
|---|---|---|
| 구현 | Version 비교 | DB Lock |
| 충돌 처리 | 예외 및 재시도 | Lock 대기 |
| 적합한 환경 | 충돌이 적음 | 충돌이 빈번함 |

**꼬리 질문**
- @Version은 어떤 SQL을 생성하나요?
- PESSIMISTIC_WRITE는 어떤 SQL을 사용하나요?
- 재고 차감에는 어떤 방식을 선택하겠습니까?
- 조건부 UPDATE와 비관적 Lock의 차이는 무엇인가요?

### Q5. persist(), merge(), save()의 차이는 무엇인가요?

**모범 답변**

`persist()`는 새로운 Entity를 영속성 컨텍스트에 등록합니다.

`merge()`는 전달받은 Entity의 상태를 영속 Entity에 복사하고, 영속 Entity를 반환합니다. 전달한 객체 자체가 영속 상태로 바뀌는 것은 아닙니다.

Spring Data JPA의 `save()`는 Entity의 신규 여부를 판단하여 일반적으로 `persist()` 또는 `merge()`를 호출합니다.

```java
entityManager.persist(member);

Member managed = entityManager.merge(detachedMember);
```

**꼬리 질문**
- merge()의 반환값을 사용해야 하는 이유는 무엇인가요?
- save()를 호출하면 반드시 INSERT SQL이 실행되나요?
- GenerationType.IDENTITY는 INSERT 시점에 어떤 영향을 주나요?
- saveAndFlush()와 save()의 차이는 무엇인가요?

---

## 4. Database

### Q1. Index는 무엇이며 어떤 원리로 조회 성능을 개선하나요?

**모범 답변**

Index는 특정 컬럼의 값을 기준으로 데이터를 빠르게 탐색하기 위한 자료구조입니다.

MySQL InnoDB에서는 일반적으로 B+Tree 기반 Index를 사용합니다.

B+Tree는 데이터를 정렬된 상태로 관리하므로 범위 검색에 유리하며, 트리의 높이를 낮게 유지하여 디스크 접근 횟수를 줄일 수 있습니다.

다만 Index를 생성하면 INSERT, UPDATE, DELETE 과정에서 Index도 관리해야 하므로 쓰기 비용이 증가할 수 있습니다.

**꼬리 질문**
- B+Tree와 B-Tree의 차이는 무엇인가요?
- Clustered Index와 Secondary Index의 차이는 무엇인가요?
- Covering Index란 무엇인가요?
- Index가 있는데도 Full Table Scan이 발생하는 이유는 무엇인가요?

### Q2. 복합 Index에서 컬럼 순서가 중요한 이유는 무엇인가요?

**모범 답변**

복합 Index는 여러 컬럼을 지정된 순서에 따라 정렬하여 관리합니다.

따라서 Query의 WHERE 조건과 ORDER BY 조건에 따라 Index를 효율적으로 활용할 수 있는 범위가 달라집니다.

```sql
CREATE INDEX idx_order
ON Orders(user_id, status, created_at);
```

위 Index는 일반적으로 선행 컬럼인 `user_id`를 활용하는 검색에서 효율적으로 사용할 수 있습니다.

다만 MySQL의 Index Skip Scan 등 일부 최적화가 존재하므로 선행 컬럼이 없으면 무조건 Index를 사용할 수 없다고 단정할 수는 없습니다.

**꼬리 질문**
- 복합 Index에서 첫 번째 컬럼을 제외하면 어떻게 되나요?
- Equality 조건과 Range 조건의 차이는 무엇인가요?
- ORDER BY와 복합 Index는 어떤 관계가 있나요?
- 선택도가 높은 컬럼을 무조건 앞에 배치해야 하나요?

### Q3. 트랜잭션 격리 수준을 설명해 주세요.

**모범 답변**

트랜잭션 격리 수준은 동시에 실행되는 트랜잭션이 서로의 변경 사항을 어느 수준까지 볼 수 있는지 결정합니다.

대표적으로 READ UNCOMMITTED, READ COMMITTED, REPEATABLE READ, SERIALIZABLE이 있습니다.

MySQL InnoDB의 기본 격리 수준은 REPEATABLE READ이며, MVCC를 이용해 일반적인 SELECT에서 일관된 Snapshot을 제공합니다.

**꼬리 질문**
- Dirty Read와 Non-Repeatable Read의 차이는 무엇인가요?
- Phantom Read는 무엇인가요?
- MVCC는 어떻게 동작하나요?
- Snapshot Read와 Locking Read의 차이는 무엇인가요?

### Q4. Deadlock은 무엇이며 어떻게 해결하나요?

**모범 답변**

Deadlock은 여러 트랜잭션이 서로 상대방이 보유한 Lock의 해제를 기다리면서 진행하지 못하는 상태입니다.

대표적인 대응 방법은 Lock 획득 순서를 통일하고, 트랜잭션 범위를 최소화하며, 적절한 Index를 사용하는 것입니다.

Deadlock이 발생하면 DBMS가 트랜잭션 하나를 Rollback하여 해결할 수 있으며, 애플리케이션에서는 실패한 트랜잭션을 재시도하도록 설계할 수 있습니다.

**꼬리 질문**
- Deadlock과 Lock Wait Timeout의 차이는 무엇인가요?
- InnoDB는 Deadlock을 어떻게 감지하나요?
- Deadlock이 발생하면 어떤 트랜잭션이 Rollback되나요?
- 재시도 로직을 구현할 때 주의할 점은 무엇인가요?

### Q5. Query 성능이 느릴 때 어떤 순서로 분석하겠습니까?

**모범 답변**

먼저 실제로 느린 Query를 식별하고 실행 시간과 호출 횟수를 확인하겠습니다.

이후 EXPLAIN이나 EXPLAIN ANALYZE를 통해 실행 계획을 분석하고, Index 사용 여부, 실제 조회 Row 수, JOIN 방식, 정렬 및 임시 테이블 사용 여부를 확인하겠습니다.

문제 원인에 따라 Index 추가, Query 수정, 불필요한 조회 제거 등을 적용한 뒤 개선 전후 성능을 비교하겠습니다.

**꼬리 질문**
- EXPLAIN의 type, key, rows는 무엇을 의미하나요?
- Full Table Scan이 항상 나쁜가요?
- Index가 있는데도 사용하지 않는 이유는 무엇인가요?
- Offset Pagination이 느려지는 이유는 무엇인가요?

---

## 5. Redis

### Q1. Redis는 무엇이며 어떤 상황에서 사용하나요?

**모범 답변**

Redis는 메모리 기반의 Key-Value 데이터 저장소입니다.

String, Hash, List, Set, Sorted Set 등 다양한 자료구조를 지원하며, 빠른 데이터 접근이 필요한 상황에서 활용됩니다.

대표적인 사용 사례로 Cache, Session 저장소, Rate Limiting, 분산 Lock, 실시간 Ranking 등이 있습니다.

**꼬리 질문**
- Redis가 빠른 이유는 무엇인가요?
- Redis는 Single Thread인가요?
- Redis와 RDB의 차이는 무엇인가요?
- Redis에 장애가 발생하면 어떻게 대응하나요?

### Q2. Cache Aside Pattern은 무엇인가요?

**모범 답변**

Cache Aside는 애플리케이션이 먼저 Cache를 조회하고, 데이터가 없으면 DB에서 조회한 뒤 Cache에 저장하는 방식입니다.

```text
Client
   ↓
Redis 조회
   │
   ├─ Cache Hit → 데이터 반환
   │
   └─ Cache Miss
          ↓
        DB 조회
          ↓
      Redis 저장
          ↓
       데이터 반환
```

읽기 성능을 개선할 수 있지만, DB 데이터가 변경되었을 때 Cache와의 일관성을 유지해야 합니다.

**꼬리 질문**
- Cache 데이터와 DB 데이터가 불일치하면 어떻게 하나요?
- TTL은 어떻게 설정하나요?
- Cache Stampede란 무엇인가요?
- Cache Penetration과 Cache Breakdown의 차이는 무엇인가요?

### Q3. Redis를 이용한 분산 Lock은 어떻게 구현하나요?

**모범 답변**

여러 서버가 동일한 자원에 동시에 접근하는 것을 제어하기 위해 Redis의 원자적 명령을 활용할 수 있습니다.

```redis
SET lock:product:1 unique-token NX PX 30000
```

`NX`는 Key가 존재하지 않을 때만 설정하도록 하고, `PX`는 Lock의 만료 시간을 지정합니다.

Lock 해제 시에는 저장된 Token이 자신이 발급한 Token과 일치하는지 확인한 뒤 원자적으로 삭제해야 합니다.

**꼬리 질문**
- SETNX만 사용하면 어떤 문제가 발생하나요?
- Lock TTL이 만료되기 전에 작업이 끝나지 않으면 어떻게 되나요?
- Redisson의 Watchdog은 어떤 역할을 하나요?
- 분산 Lock만으로 DB 정합성을 보장할 수 있나요?

### Q4. Redis의 영속성 방식에는 어떤 것들이 있나요?

**모범 답변**

Redis는 대표적으로 RDB Snapshot과 AOF 방식의 영속성을 지원합니다.

RDB는 특정 시점의 데이터를 Snapshot으로 저장하는 방식이며, AOF는 데이터 변경 명령을 Log로 기록하는 방식입니다.

| 방식 | 특징 |
|---|---|
| RDB | 특정 시점의 데이터 저장 |
| AOF | 데이터 변경 명령 기록 |

두 방식을 함께 사용할 수도 있으며, 데이터 유실 허용 범위와 복구 시간 등을 고려해 설정해야 합니다.

**꼬리 질문**
- RDB와 AOF의 장단점은 무엇인가요?
- Redis가 재시작되면 데이터는 어떻게 복구되나요?
- Redis Replication과 Sentinel의 차이는 무엇인가요?
- Redis Cluster는 어떤 방식으로 데이터를 분산하나요?

### Q5. Redis에서 동시성 문제가 발생할 수 있나요?

**모범 답변**

Redis의 개별 명령은 일반적으로 원자적으로 실행되지만, 여러 명령을 조합한 작업 전체가 자동으로 원자성을 보장받는 것은 아닙니다.

```text
GET stock
   ↓
stock - 1
   ↓
SET stock
```

여러 클라이언트가 동시에 실행하면 Lost Update가 발생할 수 있습니다.

이를 방지하기 위해 DECR과 같은 원자적 명령이나 Lua Script, WATCH를 이용한 낙관적 동시성 제어 등을 사용할 수 있습니다.

**꼬리 질문**
- INCR과 DECR은 원자적인가요?
- Redis Transaction과 RDB Transaction의 차이는 무엇인가요?
- Lua Script를 사용하는 이유는 무엇인가요?
- WATCH는 어떤 역할을 하나요?

---

## 6. Architecture

### Q1. Scale-up과 Scale-out의 차이를 설명해 주세요.

**모범 답변**

Scale-up은 기존 서버의 CPU, Memory 등 하드웨어 성능을 높이는 방식입니다.

Scale-out은 서버의 수를 늘려 요청을 분산하는 방식입니다.

Scale-out은 가용성과 확장성 측면에서 유리할 수 있지만 Load Balancing, 상태 공유, 동시성 제어 등을 고려해야 합니다.

**꼬리 질문**
- Scale-out 환경에서 Session은 어떻게 관리하나요?
- 서버를 2배로 늘리면 처리량도 2배가 되나요?
- Stateless Server가 Scale-out에 유리한 이유는 무엇인가요?
- 데이터베이스도 Scale-out할 수 있나요?

### Q2. Load Balancer는 어떤 역할을 하나요?

**모범 답변**

Load Balancer는 여러 서버에 요청을 분산하여 특정 서버에 부하가 집중되지 않도록 합니다.

또한 Health Check를 통해 장애가 발생한 서버를 요청 분배 대상에서 제외할 수 있습니다.

대표적인 알고리즘으로 Round Robin, Weighted Round Robin, Least Connections 등이 있습니다.

**꼬리 질문**
- L4와 L7 Load Balancer의 차이는 무엇인가요?
- Round Robin과 Least Connections의 차이는 무엇인가요?
- Sticky Session은 무엇인가요?
- Load Balancer 자체에 장애가 발생하면 어떻게 하나요?

### Q3. 동기와 비동기의 차이는 무엇인가요?

**모범 답변**

동기는 작업 완료와 결과 처리가 연결된 방식이고, 비동기는 작업 완료를 기다리지 않고 다른 작업을 진행할 수 있는 방식입니다.

비동기 처리는 응답 시간을 줄이거나 작업을 분리하는 데 활용할 수 있습니다.

다만 작업 완료 여부와 실패 처리를 별도로 관리해야 합니다.

**꼬리 질문**
- 동기/비동기와 Blocking/Non-Blocking의 차이는 무엇인가요?
- Spring의 @Async는 어떻게 동작하나요?
- @Async와 MQ의 차이는 무엇인가요?
- 비동기 작업이 실패하면 어떻게 처리하나요?

### Q4. Message Queue를 사용하는 이유는 무엇인가요?

**모범 답변**

MQ는 서비스 사이에서 메시지를 비동기적으로 전달하여 시스템 간 결합도를 낮추고 작업을 분리하는 데 사용합니다.

또한 트래픽이 급증했을 때 메시지를 적재하여 Consumer가 처리 가능한 속도로 작업을 수행하도록 할 수 있습니다.

다만 메시지 유실, 중복 처리, 순서 보장, 재시도 등을 고려해야 합니다.

**꼬리 질문**
- RabbitMQ와 Kafka의 차이는 무엇인가요?
- 메시지가 중복 전달되면 어떻게 처리하나요?
- 메시지 순서를 보장하려면 어떻게 해야 하나요?
- DB 저장은 성공했지만 메시지 발행이 실패하면 어떻게 하나요?

### Q5. 서버가 여러 대인 환경에서 동시성 문제를 어떻게 해결하겠습니까?

**모범 답변**

먼저 어떤 데이터에 충돌이 발생하는지와 반드시 보장해야 하는 불변 조건을 확인하겠습니다.

단순한 수량 변경이라면 조건부 UPDATE를 고려할 수 있고, 여러 작업을 하나의 임계 영역으로 제어해야 한다면 DB Lock이나 분산 Lock을 검토할 수 있습니다.

JVM의 synchronized는 동일 JVM 내부에서만 동작하므로 여러 서버 간 동시성 문제를 해결할 수 없습니다.

**꼬리 질문**
- DB Lock과 Redis 분산 Lock의 차이는 무엇인가요?
- 분산 Lock을 획득한 서버가 중간에 종료되면 어떻게 되나요?
- Lock을 사용해도 데이터 정합성이 깨질 수 있나요?
- 멱등성은 동시성 제어와 어떤 관계가 있나요?

---

## 7. 심화 시나리오

### 시나리오 1. 재고 동시성

**상황**

상품 재고가 1개 남아 있는데 두 사용자가 동시에 구매를 요청했습니다.

**Q1. 어떤 동시성 문제가 발생할 수 있나요?**

두 트랜잭션이 동일한 재고를 조회한 뒤 각각 차감하면 Lost Update가 발생할 수 있습니다.

또한 재고 확인과 차감이 원자적으로 처리되지 않으면 재고보다 많은 주문이 성공할 수 있습니다.

**Q2. synchronized로 해결할 수 있나요?**

단일 JVM 내부에서는 synchronized로 동시 접근을 제어할 수 있습니다.

하지만 서버가 여러 대라면 JVM마다 별도의 Lock을 가지므로 전체 서버 간 동시성을 제어할 수 없습니다.

**Q3. DB 비관적 Lock과 조건부 UPDATE 중 무엇을 선택하겠습니까?**

단순한 재고 차감이라면 조건부 UPDATE를 우선 고려하겠습니다.

```sql
UPDATE Product
SET stock = stock - 1
WHERE id = 1
  AND stock > 0;
```

UPDATE 결과의 영향을 받은 Row 수를 확인하여 재고 차감 성공 여부를 판단할 수 있습니다.

반면 여러 Entity의 상태를 함께 확인하고 수정해야 한다면 비관적 Lock을 검토하겠습니다.

**Q4. 서버가 여러 대라면 어떤 점을 추가로 고려해야 하나요?**

서버 간 Lock 공유 여부와 DB의 원자성을 고려해야 합니다.

DB 조건부 UPDATE는 여러 서버에서 실행하더라도 데이터베이스가 원자적으로 처리하므로 단순 재고 차감에 활용할 수 있습니다.

**Q5. 재고 차감 이후 결제에 실패하면 어떻게 처리하겠습니까?**

결제 실패 시 재고를 복구하는 보상 처리를 고려하겠습니다.

다만 결제와 DB Transaction은 일반적으로 하나의 로컬 트랜잭션으로 묶을 수 없으므로 주문 상태를 명시적으로 관리하고, 중복 복구가 발생하지 않도록 멱등성을 보장해야 합니다.

---

### 시나리오 2. 조회 성능 저하

**상황**

주문 목록 API의 응답 시간이 데이터 증가에 따라 느려지고 있습니다.

**Q1. 어떤 지표와 로그를 먼저 확인하겠습니까?**

API 응답 시간과 DB Query 실행 시간, 호출 횟수 등을 확인하겠습니다.

특히 전체 응답 시간 중 DB 조회가 차지하는 비율을 확인하여 병목 지점을 식별하겠습니다.

**Q2. N+1 문제인지 어떻게 확인하겠습니까?**

Hibernate SQL Log나 Query Count를 확인하겠습니다.

최초 조회 이후 연관 Entity를 조회하는 SELECT가 반복적으로 발생한다면 N+1 문제를 의심할 수 있습니다.

**Q3. Fetch Join과 Batch Fetching 중 무엇을 선택하겠습니까?**

조회하는 연관 데이터의 크기와 Pagination 여부에 따라 선택하겠습니다.

To-One 관계에서는 Fetch Join을 고려할 수 있지만, To-Many 관계에서 Pagination이 필요하다면 Batch Fetching이나 DTO Projection을 검토하겠습니다.

**Q4. Index를 추가할 때 어떤 점을 고려해야 하나요?**

WHERE 조건과 ORDER BY 조건, 데이터 분포, 선택도 등을 확인하겠습니다.

또한 Index 추가에 따른 쓰기 성능 저하와 저장 공간 증가도 고려하겠습니다.

**Q5. Redis Cache를 도입하면 어떤 문제가 발생할 수 있나요?**

DB와 Cache 사이의 데이터 불일치가 발생할 수 있습니다.

따라서 TTL과 Cache Invalidation 전략을 설계하고, 데이터 변경 시 Cache를 갱신하거나 삭제하는 방식을 고려하겠습니다.

---

### 시나리오 3. 서버 확장

**상황**

사용자가 증가하여 Spring Boot 서버를 1대에서 3대로 확장하려고 합니다.

**Q1. 서버를 늘리기 전에 어떤 지표를 확인해야 하나요?**

CPU, Memory, Thread Pool, DB Connection Pool, API 응답 시간 등을 확인하겠습니다.

서버의 처리 능력이 병목인지, DB나 외부 API가 병목인지 먼저 파악해야 합니다.

**Q2. Load Balancer는 어떻게 구성하겠습니까?**

Load Balancer를 통해 여러 서버에 요청을 분산하고, Health Check를 이용해 정상 서버로만 요청이 전달되도록 구성하겠습니다.

**Q3. Session은 어떻게 관리하겠습니까?**

서버 로컬 메모리에 Session을 저장한다면 서버 간 Session 불일치가 발생할 수 있습니다.

Redis와 같은 공유 Session 저장소를 사용하거나, 서비스 요구사항에 따라 Stateless 인증 구조를 고려하겠습니다.

**Q4. Scheduler가 중복 실행되는 문제는 어떻게 해결하겠습니까?**

여러 서버에서 동일한 Scheduler가 실행될 수 있으므로 분산 Lock이나 DB 기반 작업 선점 방식을 고려하겠습니다.

또한 장애나 재시도로 작업이 중복 실행될 가능성이 있으므로 멱등성을 함께 보장하겠습니다.

**Q5. 서버 간 Cache 불일치는 어떻게 해결하겠습니까?**

서버별 로컬 Cache 대신 Redis와 같은 공유 Cache를 사용하거나, Cache 변경 이벤트를 전파하는 방식을 고려하겠습니다.

공유 Cache를 사용하더라도 DB와 Cache 사이의 일관성 문제는 별도로 관리해야 합니다.

---

### 시나리오 4. 비동기 메시지 처리

**상황**

주문 완료 후 이메일과 알림을 전송하는 과정에서 API 응답 시간이 증가하고 있습니다.

**Q1. 어떤 방식으로 응답 시간을 개선하겠습니까?**

주문 처리와 이메일·알림 전송을 분리하여 비동기로 처리하겠습니다.

주문 처리에 반드시 필요한 작업만 동기적으로 수행하고, 알림은 별도의 Worker가 처리하도록 구성할 수 있습니다.

**Q2. @Async와 MQ 중 무엇을 선택하겠습니까?**

단순한 비동기 작업이라면 @Async를 고려할 수 있습니다.

하지만 작업 유실 방지, 재시도, 독립적인 확장 등이 중요하다면 MQ를 선택하겠습니다.

**Q3. 메시지 발행에 실패하면 어떻게 처리하겠습니까?**

DB 저장과 메시지 발행 사이의 정합성을 고려하겠습니다.

Transactional Outbox Pattern을 적용하면 주문 데이터와 이벤트를 동일한 DB Transaction으로 저장하고, 별도 Publisher가 메시지를 발행하도록 구성할 수 있습니다.

**Q4. Consumer가 같은 메시지를 두 번 처리하면 어떻게 되나요?**

중복 알림이나 중복 데이터 변경이 발생할 수 있습니다.

따라서 Message ID나 비즈니스 식별자를 이용해 이미 처리한 작업인지 확인하고, 중복 실행되더라도 결과가 달라지지 않도록 멱등성을 보장하겠습니다.

**Q5. 알림 서비스에 장애가 발생했을 때 주문 서비스는 어떻게 동작해야 하나요?**

알림 전송이 주문 성공의 필수 조건이 아니라면 주문 처리와 알림 처리를 분리하겠습니다.

알림 서비스에 장애가 발생하더라도 주문은 정상적으로 완료하고, 실패한 알림은 재시도하거나 DLQ로 분리하여 후속 처리할 수 있도록 구성하겠습니다.
