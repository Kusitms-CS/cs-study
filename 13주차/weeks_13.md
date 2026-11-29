# 13주차 - Scale-out / Backend Architecture (Backend)

서버 한 대로 감당할 수 없을 때 **어떻게 늘리고, 요청을 어떻게 나누고, 늘린 뒤에 무엇이 깨지는지** 정리했다. 예시는 Spring Boot 3 + MySQL + Redis + Kafka/RabbitMQ 기준이다.

## 1. Scale-up / Scale-out

| 구분 | Scale-up (수직 확장) | Scale-out (수평 확장) |
| --- | --- | --- |
| 방법 | 서버 한 대의 CPU·메모리·디스크를 키움 | 서버 대수를 늘림 |
| 코드 변경 | 거의 없음 | Stateless 구조, 분산 처리 고려 필요 |
| 한계 | 하드웨어 상한이 있고, 고사양일수록 비쌈 | 이론상 계속 늘릴 수 있음 |
| 장애 | 단일 장애점(SPOF) | 한 대가 죽어도 나머지가 처리 |
| 무중단 배포 | 어려움 | Rolling / Blue-Green 가능 |
| 데이터 정합성 | 한 곳이라 단순 | 서버·DB 간 동기화 문제 발생 |
| 흔한 대상 | DB Primary, 초기 서비스 | Web/WAS, 캐시, 읽기 DB |

```
[Scale-up]                 [Scale-out]
 4 core / 8GB               ┌─ WAS 1 (4 core / 8GB)
      ↓                 LB ─┼─ WAS 2 (4 core / 8GB)
 32 core / 128GB            └─ WAS 3 (4 core / 8GB)
```

### 늘리기 전에 병목부터 찾기

서버를 늘려도 **병목이 다른 곳에 있으면 효과가 없다.** WAS를 3대에서 10대로 늘렸는데 DB가 병목이면, DB 커넥션만 3배 넘게 늘어나 오히려 나빠진다.

| 증상 | 의심할 곳 | 먼저 할 일 |
| --- | --- | --- |
| WAS CPU 100% | 직렬화, 암호화, 루프, GC | 프로파일링 → Scale-out |
| WAS CPU 낮은데 응답 느림 | 스레드·커넥션 풀 대기, 외부 API | 스레드 덤프, HikariCP 지표 확인 |
| DB CPU 100% | 인덱스 없는 쿼리, 과도한 조회 | Slow Query·EXPLAIN(6주차) → 캐시(12주차) → Read Replica |
| DB 쓰기 지연 | Lock 경합, 디스크 I/O | 트랜잭션 축소(11주차) → 비동기 처리 → 파티셔닝/샤딩 |

### 성능 지표

| 지표 | 의미 |
| --- | --- |
| Latency | 요청 하나가 끝나기까지 걸린 시간. 평균보다 **p95, p99**를 본다 |
| Throughput | 단위 시간당 처리량 (TPS, RPS) |
| Concurrency | 동시에 처리 중인 요청 수 |

```
Little's Law:  동시 처리 수 = 처리량 × 평균 응답 시간
예) 500 RPS × 0.2초 = 100  → 동시에 100개 요청이 처리 중 (스레드 100개가 점유됨)
```

응답 시간이 0.2초에서 2초로 늘면 같은 500 RPS에 스레드 1000개가 필요하다. Tomcat 기본 `max-threads`는 200이라 **느려지는 것만으로도 서버가 꽉 찬다.**

### DB 커넥션 수 계산

```
전체 커넥션 = WAS 대수 × HikariCP maximumPoolSize (기본 10)
예) 20대 × 20 = 400  >  MySQL max_connections 기본값 151  → 커넥션 생성 실패
```

## 2. Load Balancing

여러 서버 앞에서 **요청을 나눠 주는** 역할이다. 분산 외에도 장애 서버 제외(Health Check), SSL 종료, 배포 시 트래픽 전환을 담당한다.

### L4 / L7

| 구분 | L4 Load Balancer | L7 Load Balancer |
| --- | --- | --- |
| 계층 (4주차) | Transport | Application |
| 분산 기준 | IP, Port | URL 경로, Host, Header, Cookie |
| 패킷 내용 | 보지 않음 | HTTP를 해석 |
| 속도 | 빠름 | 상대적으로 느리지만 기능이 많음 |
| SSL 종료 | 보통 통과(pass-through) | 가능 (5주차) |
| 예 | AWS NLB, LVS | AWS ALB, Nginx, HAProxy(L4도 지원), Spring Cloud Gateway |

### 분산 알고리즘

| 알고리즘 | 동작 | 적합한 경우 |
| --- | --- | --- |
| Round Robin | 순서대로 | 서버 사양과 요청 비용이 비슷 |
| Weighted Round Robin | 가중치 비율로 | 서버 사양이 다름, Canary 배포 |
| Least Connections | 연결이 가장 적은 서버 | 처리 시간이 들쭉날쭉, 긴 연결(WebSocket) |
| Least Response Time | 응답이 가장 빠른 서버 | 서버 상태 편차가 큼 |
| IP Hash | 클라이언트 IP 해시 | 같은 클라이언트를 같은 서버로 |
| Consistent Hashing | 해시 링에 배치 | 캐시 서버 분산 |

### Consistent Hashing

`hash(key) % N`으로 나누면 서버가 N → N+1이 될 때 **대부분의 키가 다른 서버로 이동**한다. 캐시 서버라면 한꺼번에 Miss가 난다(12주차 Avalanche).

Consistent Hashing은 서버와 키를 같은 원(Ring)에 놓고, 키는 **시계 방향으로 처음 만나는 서버**에 저장한다.

```
          [서버 A]
        ·          ·
   key3              key1  → 서버 B
   [서버 C]        [서버 B]
        ·   key2   ·       → 서버 C
```

- 서버를 추가·제거해도 **인접 구간의 키만**(평균 K/N개) 이동한다.
- 서버를 링에 여러 번 올리는 **Virtual Node**로 쏠림을 줄인다.
- Redis Cluster는 링이 아니라 **16384 Hash Slot** 방식이다. Slot 단위로 옮기므로 목적은 비슷하다.

### Health Check

| 방식 | 설명 |
| --- | --- |
| Active | LB가 주기적으로 `/health`를 호출, 연속 실패하면 제외 |
| Passive | 실제 요청의 실패·타임아웃을 보고 제외 |

```yaml
management:
  endpoint:
    health:
      probes:
        enabled: true        # /actuator/health/liveness, /actuator/health/readiness
server:
  shutdown: graceful         # 처리 중인 요청을 끝내고 종료
spring:
  lifecycle:
    timeout-per-shutdown-phase: 30s
```

| Probe | 질문 | 실패하면 |
| --- | --- | --- |
| Liveness | 프로세스가 살아 있나 | 재시작 |
| Readiness | 지금 요청을 받을 수 있나 | 트래픽에서 제외 |

Liveness에 DB 상태를 넣으면 DB 장애 때 **모든 WAS가 재시작을 반복**한다. Liveness는 애플리케이션 자체만 본다.

### 실제 클라이언트 IP

L7 LB 뒤에서는 `request.getRemoteAddr()`가 LB의 IP다. `X-Forwarded-For` 헤더를 써야 한다. 이 헤더는 클라이언트가 위조할 수 있으므로 **신뢰하는 프록시가 붙인 값만** 사용한다.

```yaml
server:
  forward-headers-strategy: native   # Tomcat이 내부 프록시의 X-Forwarded-* 를 반영
```

### LB 자체의 이중화

LB가 한 대면 LB가 SPOF다. Active-Standby(VRRP, Keepalived), DNS 다중 IP, 또는 클라우드의 관리형 LB(여러 가용 영역에 분산)를 쓴다.

## 3. Stateless Server

서버가 **요청 사이의 상태를 자기 메모리·디스크에 갖지 않는** 구조다. 어느 서버가 받아도 결과가 같아야 마음대로 늘리고 줄일 수 있다.

```
[Stateful]  로그인 → 서버 A 메모리에 세션 저장
            다음 요청 → 서버 B → 세션 없음 → 로그아웃처럼 보임

[Stateless] 로그인 → Redis에 세션 저장 (또는 JWT 발급)
            다음 요청 → 어느 서버든 같은 상태를 조회
```

### 서버에 남기 쉬운 상태와 대안

| 서버 안의 상태 | 문제 | 대안 |
| --- | --- | --- |
| `HttpSession` | 다른 서버에 없음 | Spring Session + Redis, JWT |
| 업로드 파일 (로컬 디스크) | 다른 서버에서 404 | S3 같은 Object Storage |
| Local Cache | 서버마다 값이 다름 | 짧은 TTL, Pub/Sub 무효화 (12주차) |
| `synchronized`, `ReentrantLock` | 서버 간 배타 불가 | DB Lock, Redis 분산 Lock |
| `@Scheduled` | 서버 수만큼 중복 실행 | ShedLock, 별도 배치 서버, Quartz Cluster |
| `ConcurrentHashMap` 카운터·Rate Limit | 서버마다 따로 셈 | Redis `INCR` |
| SSE / WebSocket 연결 | 특정 서버에만 연결됨 | Redis Pub/Sub, MQ로 모든 서버에 전달 |
| 로컬 로그 파일 | 서버가 사라지면 유실 | stdout → 중앙 로그 수집 |

### 세션 처리 방식

| 방식 | 장점 | 단점 |
| --- | --- | --- |
| Sticky Session | 코드 변경 없음 | 부하 쏠림, 서버가 죽으면 세션 유실 |
| Session Clustering (복제) | 어느 서버든 처리 | 서버가 늘수록 복제 비용 증가 |
| 외부 세션 저장소 (Redis) | 서버가 상태를 안 가짐 | Redis 의존, 네트워크 왕복 |
| JWT (7주차) | 저장소 조회 없음 | 즉시 무효화가 어려움, 토큰 크기 |

```yaml
# spring-session-data-redis 의존성 추가 시 HttpSession이 Redis에 저장됨
spring:
  session:
    timeout: 30m
  data:
    redis:
      host: redis.internal
```

Stateless는 "상태가 없다"가 아니라 **"상태를 WAS 밖으로 옮겼다"** 는 뜻이다. 옮긴 곳(Redis, DB)의 가용성이 그만큼 중요해진다.

### 스케줄러 중복 실행 방지

```java
@Scheduled(cron = "0 0 3 * * *")
@SchedulerLock(name = "settlement", lockAtMostFor = "30m", lockAtLeastFor = "1m")
public void settle() {           // 서버가 여러 대여도 한 대만 실행
    settlementService.run();
}
```

## 4. Replication

같은 데이터를 **여러 DB 서버에 복사**해 두는 것이다. 목적은 읽기 분산, 장애 대비, 백업·분석 분리다.

```
            쓰기                         읽기
 WAS ──────────▶ Primary ──binlog──▶ Replica 1 ◀── WAS
                         └─────────▶ Replica 2 ◀── WAS
```

### MySQL 복제 흐름

1. Primary가 변경 내용을 **Binary Log**에 기록한다.
2. Replica의 **I/O Thread**가 binlog를 가져와 **Relay Log**에 저장한다.
3. Replica의 **SQL(Applier) Thread**가 Relay Log를 실행한다.

### 동기화 방식

| 방식 | 커밋 완료 시점 | 특징 |
| --- | --- | --- |
| 비동기 (기본) | Primary에 기록하면 바로 | 빠름, Primary 장애 시 유실 가능 |
| 반동기 (Semi-sync) | 최소 1대가 Relay Log에 받았다고 응답 | 유실 위험 감소, 지연 증가 |
| 동기 / 합의 기반 | 여러 노드가 합의 | 정합성 강함, 쓰기 지연 큼 |

### Replication Lag

비동기 복제에서는 Replica가 **조금 뒤의 과거**를 보여 줄 수 있다.

```
1. 게시글 작성 → Primary INSERT, 커밋
2. 상세 페이지로 이동 → Replica SELECT → 아직 복제 안 됨 → "없는 게시글"
```

| 대응 | 설명 |
| --- | --- |
| 쓴 직후 읽기는 Primary | 결제, 마이페이지 등 본인이 방금 바꾼 데이터 |
| 일정 시간 Primary 고정 | 쓰기 후 수 초간 해당 사용자의 읽기를 Primary로 |
| 응답에 결과 포함 | 다시 조회하지 않게 함 |
| Lag 모니터링 | `SHOW REPLICA STATUS`의 `Seconds_Behind_Source` |

Lag는 큰 트랜잭션, 대량 UPDATE, DDL, Replica의 낮은 사양에서 커진다.

### Spring에서 읽기/쓰기 분리

```java
public class RoutingDataSource extends AbstractRoutingDataSource {

    @Override
    protected Object determineCurrentLookupKey() {
        return TransactionSynchronizationManager.isCurrentTransactionReadOnly()
                ? "replica" : "primary";
    }
}
```

```java
@Bean
@Primary
public DataSource dataSource(@Qualifier("primaryDs") DataSource primary,
                             @Qualifier("replicaDs") DataSource replica) {
    RoutingDataSource routing = new RoutingDataSource();
    routing.setTargetDataSources(Map.of("primary", primary, "replica", replica));
    routing.setDefaultTargetDataSource(primary);
    routing.afterPropertiesSet();
    // 트랜잭션 시작 시점이 아니라 실제 쿼리 시점에 커넥션을 얻어야 readOnly 값이 반영됨
    return new LazyConnectionDataSourceProxy(routing);
}
```

```java
@Transactional(readOnly = true)   // → Replica
public ProductResponse find(Long id) { ... }

@Transactional                    // → Primary
public void update(Long id, ProductUpdateRequest request) { ... }
```

### Failover

| 항목 | 내용 |
| --- | --- |
| 승격 | Primary 장애 시 Replica 하나를 새 Primary로 |
| 도구 | AWS RDS Multi-AZ / Aurora, MySQL InnoDB Cluster, Orchestrator |
| Split Brain | 네트워크 분리로 Primary가 둘이 됨 → 과반수(Quorum), Fencing으로 방지 |
| 애플리케이션 | 끊긴 커넥션 재생성, DNS 캐시 TTL 확인 |

Replication은 **백업이 아니다.** Primary에서 `DELETE`를 잘못 실행하면 Replica에도 그대로 반영된다.

### Replication vs Partitioning vs Sharding

| 구분 | 나누는 것 | 해결하는 문제 |
| --- | --- | --- |
| Replication | 같은 데이터를 복사 | 읽기 부하, 가용성 |
| Partitioning | 한 DB 안에서 테이블을 분할 | 큰 테이블의 조회·삭제 효율 |
| Sharding | 데이터를 **여러 DB 서버**에 분할 | 쓰기 부하, 저장 용량 |

Sharding은 Cross-shard JOIN·트랜잭션, 재분배, 전역 ID 생성 같은 비용이 커서 **마지막 선택지**다. Shard Key는 데이터가 고르게 퍼지고, 대부분의 쿼리에 포함되는 값을 고른다.

### CAP

네트워크 분리(P)가 생기면 **일관성(C)과 가용성(A) 중 하나를 선택**해야 한다. 정상일 때도 지연(Latency)과 일관성 사이의 선택이 있다는 것이 PACELC다. 분산 환경에서는 "지금 당장은 다르지만 결국 같아지는" **최종적 일관성(Eventual Consistency)** 을 자주 받아들인다.

## 5. Sync / Async

### 동기·비동기, Blocking·Non-blocking

두 개는 다른 축이다.

| 구분 | 관심사 |
| --- | --- |
| Synchronous / Asynchronous | 호출한 쪽이 **결과를 직접 받아 처리**하는가, 완료를 나중에 통보받는가 |
| Blocking / Non-blocking | 호출한 **스레드가 멈추는가** |

| 조합 | 예 |
| --- | --- |
| Sync + Blocking | JDBC, `RestClient` |
| Sync + Non-blocking | `Future.isDone()`을 반복 확인 |
| Async + Blocking | 비동기로 던지고 바로 `future.get()` |
| Async + Non-blocking | `CompletableFuture.thenAccept`, WebFlux |

### 서버 간 통신

```
[동기]   주문 → 결제 → 알림(2초) → 메일(3초) → 응답      총 5초 이상, 메일 장애 = 주문 실패
[비동기] 주문 → 결제 → "주문 완료" 이벤트 발행 → 응답
                                   └▶ 알림, 메일은 따로 처리
```

| 구분 | 동기 | 비동기 |
| --- | --- | --- |
| 결과 확인 | 즉시 | 나중에 (Polling, Callback, 알림) |
| 결합도 | 상대가 살아 있어야 함 | 낮음 |
| 응답 시간 | 호출한 작업의 합 | 핵심 작업만 |
| 디버깅 | 단순 | 추적 ID가 필요 |
| 적합 | 결제 승인, 재고 확인 | 메일, 알림, 통계, 썸네일 |

### Spring `@Async`

```java
@Configuration
@EnableAsync
public class AsyncConfig {

    @Bean
    public ThreadPoolTaskExecutor mailExecutor() {
        ThreadPoolTaskExecutor executor = new ThreadPoolTaskExecutor();
        executor.setCorePoolSize(5);
        executor.setMaxPoolSize(10);           // Queue가 가득 찬 뒤에야 늘어남 (2주차)
        executor.setQueueCapacity(100);        // 기본값은 사실상 무제한
        executor.setThreadNamePrefix("mail-");
        executor.setRejectedExecutionHandler(new ThreadPoolExecutor.CallerRunsPolicy());
        executor.setWaitForTasksToCompleteOnShutdown(true);
        executor.setAwaitTerminationSeconds(30);
        return executor;
    }
}
```

```java
@Component
@RequiredArgsConstructor
class OrderMailListener {

    private final MailSender mailSender;

    @Async("mailExecutor")
    @TransactionalEventListener(phase = TransactionPhase.AFTER_COMMIT)
    public void on(OrderCompletedEvent event) {
        mailSender.sendOrderMail(event.orderId());
    }
}
```

- `@Async`도 AOP Proxy라 내부 호출에는 적용되지 않는다.
- 다른 스레드라서 트랜잭션·`SecurityContext`·MDC가 전달되지 않는다.
- `void` 메서드의 예외는 호출자에게 가지 않는다.
- 작업이 **메모리 큐에만** 있어 서버가 죽으면 사라진다. 유실되면 안 되는 작업은 MQ를 쓴다.

### 장애 전파 막기

동기 호출은 상대가 느려지면 내 스레드도 묶인다.

| 방법 | 설명 |
| --- | --- |
| Timeout | 연결·응답 타임아웃을 반드시 설정 (4주차) |
| Retry | Exponential Backoff + Jitter, **멱등한 요청만**, 횟수 제한 |
| Circuit Breaker | 실패율이 높으면 호출을 끊고 바로 실패 (Closed → Open → Half-Open) |
| Bulkhead | 기능별로 스레드·커넥션 풀을 분리 |
| Rate Limit | 받을 수 있는 만큼만 받음 (`429`) |

```java
@CircuitBreaker(name = "payment", fallbackMethod = "pendingPayment")   // Resilience4j
public PaymentResult approve(PaymentRequest request) {
    return paymentClient.approve(request);
}

private PaymentResult pendingPayment(PaymentRequest request, Throwable t) {
    return PaymentResult.pending(request.orderId());   // 성공으로 위장하지 않고 "확인 중" 상태로
}
```

## 6. MQ (Message Queue)

**Producer**가 메시지를 Broker에 넣고, **Consumer**가 자기 속도로 꺼내 처리한다.

```
Producer ──▶ [ Broker: ▢▢▢▢▢ ] ──▶ Consumer 1
                                └─▶ Consumer 2
```

| 효과 | 설명 |
| --- | --- |
| 비동기 처리 | 응답 시간 단축 |
| 결합도 감소 | Producer는 Consumer를 몰라도 됨 |
| 버퍼링 | 트래픽 급증을 큐가 흡수 |
| 재처리 | Consumer 장애 시 메시지가 남아 있음 |
| 확장 | Consumer를 늘려 처리량 증가 |

대신 **최종적 일관성, 중복, 순서, 운영 대상 추가**라는 비용이 생긴다.

### Queue / Pub-Sub

| 모델 | 전달 |
| --- | --- |
| Point-to-Point (Queue) | 메시지 하나를 Consumer **하나**가 처리 |
| Publish/Subscribe (Topic) | 메시지 하나를 **모든 구독자**가 받음 |

### RabbitMQ / Kafka / Redis

| 구분 | RabbitMQ | Kafka | Redis |
| --- | --- | --- | --- |
| 형태 | 메시지 브로커 (Exchange → Queue) | 분산 로그 | List / Pub-Sub / Stream |
| 소비 후 | Ack하면 삭제 (Quorum/Classic Queue) | 보관 기간 동안 유지 | List는 삭제, Stream은 유지 |
| 재처리 | DLQ 등으로 | Offset을 되돌려 다시 읽음 | Stream은 가능 |
| 순서 | Queue 단위 (Consumer 여러 개면 깨질 수 있음) | **Partition 안에서만** 보장 | 자료구조에 따름 |
| 강점 | 라우팅, 작업 큐 | 대용량 처리, 여러 소비자 그룹 | 가볍고 빠름 |

Redis Pub/Sub은 메시지를 저장하지 않아 **구독자가 없거나 끊겨 있으면 사라진다.**

### Kafka 핵심 용어

```
Topic "order-completed"
 ├─ Partition 0: [0][1][2][3]  ◀── Consumer A ┐
 ├─ Partition 1: [0][1][2]     ◀── Consumer B ├─ Consumer Group "mail"
 └─ Partition 2: [0][1][2][3]  ◀── Consumer C ┘
```

- 같은 Key는 같은 Partition으로 간다 → `orderId`를 Key로 하면 주문별 순서 보장.
- 한 Group 안에서 Partition 하나는 Consumer 하나가 담당 → **Partition 수보다 많은 Consumer는 놀게 된다.**
- Group이 다르면 같은 메시지를 각각 처음부터 소비할 수 있다.

### 전달 보장

| 수준 | 의미 | 발생 가능 |
| --- | --- | --- |
| At most once | 최대 한 번 | 유실 |
| **At least once** | 최소 한 번 | **중복** |
| Exactly once | 정확히 한 번 | Kafka 트랜잭션으로 Kafka 안에서는 가능, 외부 DB·API까지는 별도 처리 필요 |

실무 기본은 At least once + **멱등 Consumer**다.

```
Consumer가 DB 저장 성공 → Ack 전에 종료 → 같은 메시지 재전달 → 두 번 처리
```

```java
@KafkaListener(topics = "order-completed", groupId = "point")
@Transactional
public void consume(OrderCompletedEvent event) {
    // processed_event(event_id PK): 이미 있으면 0건. 아래 처리가 실패하면 함께 롤백됨
    int inserted = processedEventRepository.insertIgnore(event.eventId());
    if (inserted == 0) return;                       // 중복 메시지

    pointService.earn(event.userId(), event.amount());
}
```

### 순서와 재시도, DLQ

계속 실패하는 메시지(Poison Message)를 무한 재시도하면 뒤의 메시지가 막힌다. 정해진 횟수 뒤에는 **Dead Letter Queue/Topic**으로 보내고 알림을 건다.

```java
@Bean
public DefaultErrorHandler errorHandler(KafkaTemplate<Object, Object> template) {
    return new DefaultErrorHandler(
            new DeadLetterPublishingRecoverer(template),  // 실패 메시지를 DLT로
            new FixedBackOff(1_000L, 3));                 // 1초 간격 3회 재시도
}
```

### Consumer Lag

```
Lag = 마지막으로 들어온 Offset - Consumer가 처리한 Offset
```

Lag가 계속 늘면 생산이 소비보다 빠르다는 뜻이다. 처리 로직 개선, Consumer·Partition 증설을 검토한다. 큐는 부하를 **미뤄 줄 뿐 없애 주지 않는다.**

### DB와 메시지의 원자성: Transactional Outbox

DB 커밋과 메시지 발행은 서로 다른 시스템이라 한 트랜잭션으로 묶이지 않는다.

| 방식 | 실패 상황 |
| --- | --- |
| 커밋 전 발행 | DB가 롤백됐는데 메시지는 나감 |
| `AFTER_COMMIT`에서 발행 | 커밋 후 서버가 죽으면 메시지 유실 |
| **Outbox** | 발행할 내용을 같은 트랜잭션으로 DB에 저장 → 별도 프로세스가 발행 |

```java
@Transactional
public void complete(Long orderId) {
    Order order = orderRepository.findById(orderId).orElseThrow();
    order.complete();
    outboxRepository.save(OutboxEvent.of("order-completed", orderId));  // 같은 트랜잭션
}

@Scheduled(fixedDelay = 1000)
@SchedulerLock(name = "outbox-relay")
public void relay() {
    for (OutboxEvent event : outboxRepository.findTop100ByPublishedFalseOrderById()) {
        kafkaTemplate.send(event.topic(), event.key(), event.payload()).join(); // 성공 확인 후
        outboxRepository.markPublished(event.id());   // 여기서 실패하면 재발행 → Consumer 멱등 필요
    }
}
```

Polling 대신 binlog를 읽는 **CDC(Debezium)** 로 발행할 수도 있다.

## 7. 전체 구조로 보기

```
Client
  │  DNS → CDN (정적 파일)
  ▼
Load Balancer ──Health Check──┐
  ├─▶ WAS 1 ┐                 │
  ├─▶ WAS 2 ├ Stateless ◀─────┘
  └─▶ WAS 3 ┘
        ├──▶ Redis (Session, Cache, Lock)
        ├──▶ DB Primary ──복제──▶ Replica
        ├──▶ Object Storage (파일)
        └──▶ MQ ──▶ Worker (메일, 알림, 통계)
```

| 순서 | 단계 |
| --- | --- |
| 1 | 단일 서버 (WAS + DB) |
| 2 | WAS와 DB 분리, 쿼리·인덱스 개선 |
| 3 | 캐시 추가 |
| 4 | WAS Stateless화 → LB + Scale-out |
| 5 | Read Replica |
| 6 | 오래 걸리는 작업을 MQ로 비동기화 |
| 7 | 파티셔닝 / 샤딩, 서비스 분리 |

필요해진 단계까지만 간다. 구성 요소가 늘면 **장애 지점과 운영 비용도 함께 늘어난다.**

## 8. Backend에서 확인할 점

- 확장 전에 **병목을 측정**한다. 평균이 아니라 p95/p99, 그리고 스레드·커넥션 풀 대기를 본다.
- WAS를 늘릴 때 `대수 × maximumPoolSize`가 DB `max_connections`를 넘지 않는지 계산한다.
- 서버 메모리·디스크에 남는 상태(세션, 파일, Local Cache, 카운터, Lock)를 점검한다.
- `@Scheduled` 작업은 서버 수만큼 실행된다는 점을 기억한다.
- Readiness/Liveness를 구분하고 Graceful Shutdown을 켠다. Liveness에 외부 의존성을 넣지 않는다.
- Read Replica를 쓰면 **Replication Lag**를 전제로, 쓴 직후 읽기는 Primary로 보낸다.
- 외부 호출에는 타임아웃이 기본이다. 재시도는 멱등한 요청에만, Backoff와 횟수 제한을 둔다.
- 유실되면 안 되는 비동기 작업은 `@Async`가 아니라 MQ + Outbox를 쓴다.
- Consumer는 **같은 메시지를 두 번 받아도 결과가 같게** 만든다.
- DLQ와 Consumer Lag에 알림을 건다. 쌓이기만 하는 DLQ는 유실과 같다.
- 두 대 이상 띄운 환경(Docker Compose 등)에서 서버 한 대를 내려 보며 세션·스케줄러·메시지 처리를 확인한다.

```java
@SpringBootTest
class PointConsumerTest {

    @Autowired PointEventConsumer consumer;
    @Autowired PointRepository pointRepository;

    @Test
    void 같은_메시지를_두_번_받아도_한_번만_적립된다() {
        OrderCompletedEvent event = new OrderCompletedEvent("evt-1", 1L, 100);

        consumer.consume(event);
        consumer.consume(event);

        assertThat(pointRepository.sumByUserId(1L)).isEqualTo(100);
    }
}
```
