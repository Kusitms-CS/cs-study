# 13주차 - Scale-out / Backend Architecture

## 1. Scale-up / Scale-out

> Scaling은 서비스의 트래픽이나 데이터 처리량이 증가했을 때 시스템의 처리 능력을 확장하는 방법이다.

대표적으로 Scale-up과 Scale-out이 있다.

### Scale-up (수직 확장)

기존 서버의 CPU, Memory, Storage 등 하드웨어 성능을 높이는 방식이다.

```text
Before                   After

┌───────────┐            ┌───────────────┐
│  Server   │            │    Server     │
│  CPU: 2   │    →       │    CPU: 8     │
│  RAM: 4GB │            │    RAM: 32GB  │
└───────────┘            └───────────────┘
```

**장점**
- 기존 아키텍처를 크게 변경하지 않아도 된다.
- 서버 간 통신이나 데이터 동기화를 고려할 필요가 적다.
- 단일 서버의 처리 성능을 높이기 쉽다.

**단점**
- 하드웨어 성능에는 물리적 한계가 있다.
- 고성능 장비로 갈수록 비용이 급격히 증가할 수 있다.
- 단일 서버에 장애가 발생하면 서비스 전체에 영향을 줄 수 있다.

### Scale-out (수평 확장)

서버의 성능을 높이는 대신 서버의 수를 늘려 요청을 분산하는 방식이다.

```text
                Client
                   │
                   ▼
             Load Balancer
                   │
          ┌────────┼────────┐
          ▼        ▼        ▼
       Server A Server B Server C
```

**장점**
- 서버를 추가하여 처리 능력을 확장할 수 있다.
- 일부 서버에 장애가 발생해도 다른 서버가 요청을 처리할 수 있다.
- 트래픽 변화에 따라 서버 수를 조절하기 용이하다.

**단점**
- Load Balancing이 필요하다.
- Session, Cache 등 서버 간 상태 관리가 복잡해진다.
- 데이터 정합성 및 동시성 문제를 고려해야 한다.

### Scale-up vs Scale-out

| 구분 | Scale-up | Scale-out |
|---|---|---|
| 확장 방식 | 서버 성능 증가 | 서버 수 증가 |
| 구조 | 상대적으로 단순 | 분산 시스템 구성 |
| 확장 한계 | 하드웨어 한계 | 아키텍처 및 운영 비용에 따른 한계 |
| 장애 대응 | 단일 장애 지점 가능 | 다중 서버를 통한 대응 가능 |
| 주요 고려사항 | 장비 성능 및 비용 | 상태 관리, 데이터 정합성, 네트워크 |

Scale-out이 항상 더 좋은 것은 아니다.

예를 들어 데이터베이스처럼 데이터 일관성이 중요한 시스템은 단순히 서버 수를 늘리는 것만으로 처리 능력이 증가하지 않을 수 있다.

또한 서버를 2배로 늘린다고 처리량이 반드시 2배가 되는 것은 아니다. DB Connection, 네트워크, 외부 API 등 다른 병목이 존재할 수 있기 때문이다.

---

## 2. Load Balancing

> Load Balancing은 여러 서버에 네트워크 트래픽이나 요청을 분산하여 특정 서버에 부하가 집중되지 않도록 하는 기술이다.

Scale-out 환경에서는 여러 서버에 요청을 적절하게 분배할 필요가 있다.

### Load Balancer의 구조

```text
                 Client
                    │
                    ▼
             Load Balancer
                    │
          ┌─────────┼─────────┐
          ▼         ▼         ▼
       Server A  Server B  Server C
```

Load Balancer는 요청을 분배할 뿐 아니라 서버의 상태를 확인하여 정상 서버로만 요청을 전달할 수 있다.

### Load Balancing 알고리즘

**1. Round Robin**

서버에 요청을 순서대로 분배한다.

```text
Request 1 → Server A
Request 2 → Server B
Request 3 → Server C
Request 4 → Server A
```

서버의 성능이 비슷하고 요청 처리 비용이 균등한 환경에 적합하다.

**2. Weighted Round Robin**

서버별 가중치를 설정하여 요청을 분배한다.

```text
Server A: Weight 3
Server B: Weight 1
```

Server A에 상대적으로 더 많은 요청을 전달한다.

**3. Least Connections**

현재 활성 연결 수가 가장 적은 서버에 새로운 연결을 전달한다.

연결 유지 시간이 서로 다른 환경에서 활용할 수 있다.

단, 연결 수가 실제 CPU 사용량이나 요청 처리 비용을 정확히 나타내는 것은 아니다.

**4. IP Hash**

클라이언트 IP 주소를 기반으로 서버를 선택한다.

동일한 IP의 요청을 같은 서버로 전달하는 데 활용할 수 있지만, NAT 환경에서는 여러 사용자가 같은 IP를 공유할 수 있다.

### L4 / L7 Load Balancer

| 구분 | L4 Load Balancer | L7 Load Balancer |
|---|---|---|
| OSI 계층 | Transport Layer | Application Layer |
| 주요 정보 | IP, Port, TCP/UDP | HTTP Header, URL, Cookie |
| 분배 기준 | 네트워크 연결 정보 | 애플리케이션 요청 정보 |
| 활용 | TCP 연결 분산 | HTTP 기반 라우팅 |

L7 Load Balancer는 URL 경로에 따라 서로 다른 서버로 요청을 전달할 수 있다.

```text
/api/users/**  → User Server
/api/orders/** → Order Server
```

### Health Check

Load Balancer는 서버의 정상 여부를 확인하여 장애 서버를 요청 분배 대상에서 제외할 수 있다.

```text
Server A → Healthy
Server B → Unhealthy
Server C → Healthy
```

```text
Client
   ↓
Load Balancer
   ├─ Server A ✓
   ├─ Server B ✕
   └─ Server C ✓
```

Spring Boot에서는 Actuator를 이용해 Health Check Endpoint를 구성할 수 있다.

```http
GET /actuator/health
```

단, Health Check가 성공하더라도 모든 비즈니스 기능이 정상 동작한다고 보장할 수는 없다.

### Sticky Session

Sticky Session은 동일한 클라이언트의 요청을 가능한 한 같은 서버로 전달하는 방식이다.

```text
User A → Server 1
User B → Server 2
User A → Server 1
```

서버 메모리에 Session을 저장하는 환경에서 사용할 수 있다.

그러나 특정 서버에 부하가 집중되거나 해당 서버에 장애가 발생하면 Session이 유실될 수 있다.

따라서 Scale-out 환경에서는 Redis와 같은 외부 Session 저장소를 사용하는 방법도 고려한다.

---

## 3. Stateless Server

> Stateless Server는 서버가 클라이언트의 이전 요청 상태를 로컬 메모리에 유지하지 않고, 각 요청을 독립적으로 처리할 수 있도록 설계된 서버이다.

HTTP는 기본적으로 Stateless 프로토콜이다.

하지만 HTTP를 사용한다고 해서 애플리케이션 서버까지 반드시 Stateless인 것은 아니다.

### Stateful Server

서버가 사용자별 상태를 자신의 메모리에 저장하는 방식이다.

```text
Client A
   │
   ▼
Server A
   │
   └─ Session A 저장
```

이 상태에서 다음 요청이 다른 서버로 전달되면 문제가 발생할 수 있다.

```text
Client A
   │
   ▼
Server B
   │
   └─ Session A 없음
```

### Stateless Server

인증 정보나 사용자 상태를 요청에 포함하거나 외부 저장소에서 조회하여 처리한다.

```text
               Client
                  │
           인증 정보 전달
                  │
                  ▼
            Load Balancer
                  │
          ┌───────┴───────┐
          ▼               ▼
       Server A        Server B
          │               │
          └───────┬───────┘
                  ▼
             Redis / DB
```

어느 서버가 요청을 처리하더라도 동일한 결과를 제공할 수 있도록 구성한다.

### Stateless 설계 방법

**1. 서버 로컬 Session에 의존하지 않기**

JWT를 검증하거나 Redis와 같은 공유 Session 저장소를 사용한다.

**2. 서버 로컬 메모리에 중요한 상태를 저장하지 않기**

예를 들어 서버 메모리에 장바구니 데이터를 저장하면 요청을 처리하는 서버에 따라 결과가 달라질 수 있다.

**3. 공유 저장소 활용**

DB, Redis, Object Storage 등을 이용해 여러 서버가 필요한 데이터에 접근하도록 한다.

**4. 파일 저장 위치 분리**

사용자 업로드 파일을 서버 로컬 디스크에만 저장하면 다른 서버에서 접근하지 못할 수 있다.

S3와 같은 Object Storage를 활용할 수 있다.

### Stateless의 장점

- 서버를 추가하거나 제거하기 쉽다.
- 특정 서버에 장애가 발생해도 다른 서버가 요청을 처리할 수 있다.
- Load Balancer가 요청을 자유롭게 분배할 수 있다.
- Auto Scaling에 유리하다.

단, Stateless Server도 DB나 Redis 같은 외부 저장소에 의존할 수 있다.

따라서 **애플리케이션 서버가 Stateless라는 사실이 전체 시스템에 상태가 없다는 의미는 아니다.**

---

## 4. Replication

> Replication은 데이터를 여러 서버에 복제하여 가용성을 높이거나 읽기 부하를 분산하는 기술이다.

대표적으로 데이터베이스에서 Primary-Replica 구조를 사용한다.

### Primary-Replica 구조

```text
               Application
                    │
             ┌──────┴──────┐
             ▼             ▼
          Write           Read
             │             │
             ▼             ▼
          Primary       Replica
             │             ▲
             └─ Replication┘
```

일반적으로 Primary에서 데이터 변경을 처리하고 Replica에서 조회를 수행한다.

### Replication의 목적

**1. 읽기 성능 향상**

여러 Replica에 조회 요청을 분산할 수 있다.

```text
Read Request
      │
      ▼
Load Balancer
  ├─ Replica A
  ├─ Replica B
  └─ Replica C
```

**2. 가용성 향상**

Primary에 장애가 발생했을 때 Replica를 새로운 Primary로 승격하는 Failover 구성을 만들 수 있다.

**3. 데이터 복제**

여러 서버에 데이터 사본을 유지하여 장애 대응 능력을 높인다.

단, Replication은 백업을 완전히 대체하지 않는다. 잘못된 DELETE나 데이터 손상도 Replica에 전파될 수 있기 때문이다.

### Synchronous / Asynchronous Replication

**Synchronous Replication**

Replica의 복제 확인을 기다린 후 쓰기 작업을 완료하는 방식이다.

```text
Primary
   │
   ├─ 데이터 변경
   │
   ├─ Replica 복제 확인
   │
   └─ 완료 응답
```

데이터 복제의 안정성을 높일 수 있지만 응답 지연이 증가할 수 있다.

**Asynchronous Replication**

Primary가 Replica의 복제 완료를 기다리지 않고 쓰기 작업을 완료하는 방식이다.

```text
Primary
   │
   ├─ 데이터 변경
   │
   ├─ 완료 응답
   │
   └─ Replica에 변경 사항 전파
```

쓰기 지연을 줄일 수 있지만 Primary와 Replica 사이에 데이터 반영 시점 차이가 발생할 수 있다.

### Replication Lag

> Replication Lag은 Primary에서 변경된 데이터가 Replica에 반영되기까지 발생하는 지연이다.

```text
1. 사용자 프로필 수정
        ↓
2. Primary에 UPDATE
        ↓
3. 수정 성공 응답
        ↓
4. Replica에서 프로필 조회
        ↓
5. 이전 데이터 반환 가능
```

이를 해결하기 위한 대표적인 방법은 다음과 같다.

- 중요한 수정 직후에는 Primary에서 조회
- 일정 시간 동안 동일 사용자의 읽기를 Primary로 전달
- 복제 지연을 모니터링하여 Read Routing 조정
- 강한 일관성이 필요한 작업은 Primary에서 처리

Replication은 읽기 처리량과 가용성을 높일 수 있지만, **Replica의 데이터가 항상 Primary와 동일한 시점의 데이터라고 보장하지는 않는다.**

---

## 5. MQ (Message Queue)

> Message Queue는 시스템 사이에서 Message를 비동기적으로 전달하고 처리하기 위한 메시징 기술이다.

서비스 간 직접 호출 대신 Queue를 통해 작업을 전달할 수 있다.

### MQ의 기본 구조

```text
Producer
   │
   │ Message 발행
   ▼
Message Queue
   │
   │ Message 전달
   ▼
Consumer
   │
   └─ 작업 처리
```

| 구성 요소 | 역할 |
|---|---|
| Producer | Message 생성 및 발행 |
| Broker | Message 저장 및 전달 |
| Consumer | Message 수신 및 처리 |
| Queue | Message를 대기시키는 논리적 공간 |

대표적인 기술로 RabbitMQ, Apache Kafka 등이 있다.

다만 Kafka는 전통적인 Queue보다 분산 Event Log에 가까운 구조이며, Consumer Group과 Offset을 기반으로 메시지를 처리한다.

### MQ를 사용하는 이유

**1. 서비스 간 결합도 감소**

직접 호출 방식에서는 상대 서비스의 응답에 의존한다.

```text
Order Service
     │
     ▼
Notification Service
```

MQ를 사용하면 주문 서비스는 메시지를 발행하고 알림 서비스는 독립적으로 처리할 수 있다.

```text
Order Service
     │
     ▼
Message Queue
     │
     ▼
Notification Service
```

**2. 비동기 처리**

이메일 발송이나 알림 전송처럼 즉시 완료할 필요가 없는 작업을 별도로 처리할 수 있다.

**3. 트래픽 완충**

짧은 시간에 많은 요청이 발생해도 Queue에 작업을 적재하고 Consumer가 처리 가능한 속도로 소비할 수 있다.

```text
Producer: 초당 1,000건
          ↓
       Message Queue
          ↓
Consumer: 초당 300건
```

단, 유입 속도가 처리 속도보다 지속적으로 높으면 Queue가 계속 증가하므로 Consumer 확장이나 유입량 제어가 필요하다.

### MQ 사용 시 고려사항

**1. Message 유실**

메시지 저장 및 전달 과정에서 장애가 발생할 수 있다.

Durable Queue, Persistent Message, Acknowledgment 등의 기능을 활용해 유실 위험을 줄인다.

**2. 중복 처리**

메시지가 재전달되면 동일한 작업이 여러 번 실행될 수 있다.

따라서 Consumer는 가능하면 멱등성을 보장하도록 설계해야 한다.

```text
Message ID: 123
       ↓
이미 처리한 Message인가?
       │
   ┌───┴───┐
   ▼       ▼
  YES      NO
   │       │
 무시    작업 처리
```

**3. 순서 보장**

메시지 처리 순서는 Broker, Partition, Consumer 구성에 따라 달라진다.

Kafka는 동일 Partition 내의 메시지 순서를 보장하지만 서로 다른 Partition 사이의 전체 순서를 보장하지 않는다.

**4. 재시도 및 DLQ**

처리에 실패한 메시지는 재시도할 수 있다.

반복적으로 실패하는 메시지는 Dead Letter Queue(DLQ)로 분리하여 확인할 수 있다.

```text
Message Queue
      │
      ▼
   Consumer
      │
   처리 실패
      │
      ▼
    Retry
      │
  반복 실패
      │
      ▼
     DLQ
```

### DB Transaction과 MQ의 정합성

DB 저장과 메시지 발행은 서로 다른 시스템에서 이루어질 수 있다.

```text
1. 주문 DB 저장 성공
2. Message 발행 실패
```

이 경우 주문은 생성되었지만 후속 작업이 실행되지 않을 수 있다.

이를 해결하는 대표적인 방법이 **Transactional Outbox Pattern**이다.

```text
DB Transaction
   ├─ 주문 데이터 저장
   └─ Outbox 이벤트 저장
           ↓
         Commit
           ↓
   별도 Publisher
           ↓
      Message Broker
```

주문 데이터와 Outbox 이벤트를 동일한 DB Transaction으로 저장하여 데이터 변경과 이벤트 기록의 원자성을 확보한다.

단, 메시지 발행 과정에서 중복이 발생할 수 있으므로 Consumer의 멱등성도 함께 고려해야 한다.

---

## 6. Sync / Async

> 동기(Synchronous)와 비동기(Asynchronous)는 작업을 요청한 측과 작업 결과를 처리하는 측의 실행 흐름이 어떻게 연결되는지를 나타내는 개념이다.

### Synchronous (동기)

요청한 작업의 완료와 결과를 확인하는 흐름이 연결되어 있는 방식이다.

```text
Client                   Server
  │                         │
  │──── Request ───────────>│
  │                         │
  │                    작업 처리
  │                         │
  │<─── Response ───────────│
  │                         │
  ▼                         │
다음 작업
```

일반적인 동기 HTTP 호출에서는 응답이 반환될 때까지 호출 측이 결과를 기다린다.

### Asynchronous (비동기)

요청한 작업이 완료되기를 기다리지 않고 다른 작업을 진행할 수 있는 방식이다.

```text
Client                   Server
  │                         │
  │──── 작업 요청 ──────────>│
  │                         │
  │<─── 접수 응답 ───────────│
  │                         │
  ├─ 다른 작업 수행         │
  │                         ├─ 작업 처리
  │                         │
  │<─── 완료 알림 ───────────│
```

비동기 작업의 결과는 Callback, Future, Event, Message 등을 통해 전달할 수 있다.

### Blocking / Non-Blocking

동기/비동기와 Blocking/Non-Blocking은 서로 다른 개념이다.

**Blocking**

작업이 완료될 때까지 호출한 Thread의 실행이 대기하는 방식이다.

**Non-Blocking**

작업이 즉시 완료되지 않더라도 호출한 Thread가 다른 작업을 수행할 수 있도록 제어를 반환하는 방식이다.

| 구분 | 핵심 |
|---|---|
| Sync | 작업 완료와 결과 처리의 흐름이 연결됨 |
| Async | 작업 완료를 기다리지 않고 다른 작업 진행 가능 |
| Blocking | 호출한 Thread가 대기 |
| Non-Blocking | 호출한 Thread가 대기하지 않음 |

### Sync/Async와 Blocking/Non-Blocking의 조합

| 조합 | 설명 |
|---|---|
| Sync + Blocking | 결과가 나올 때까지 Thread가 대기 |
| Sync + Non-Blocking | 결과를 확인하면서 다른 작업 수행 가능 |
| Async + Blocking | 비동기 작업을 시작하지만 특정 단계에서 Thread가 대기 |
| Async + Non-Blocking | 작업을 요청하고 Thread가 다른 작업 수행 |

예를 들어 비동기 API를 호출하더라도 결과에 대해 `get()`을 호출하여 대기하면 해당 지점에서는 Blocking이 발생할 수 있다.

### Spring에서의 비동기 처리

Spring에서는 `@Async`를 이용해 메서드를 별도 Executor에서 실행할 수 있다.

```java
@Service
public class NotificationService {

    @Async
    public void sendEmail(String email) {
        // 이메일 발송
    }
}
```

```java
notificationService.sendEmail(email);
```

호출한 Thread는 이메일 발송 완료를 기다리지 않고 다음 작업을 진행할 수 있다.

다만 `@Async`는 기본적으로 Spring Proxy 기반으로 동작하므로 같은 클래스 내부에서 직접 호출하면 비동기 처리가 적용되지 않을 수 있다.

또한 별도 Thread에서 실행되므로 호출한 Thread의 Transaction Context가 자동으로 공유되지 않는다.

### @Async와 MQ의 차이

| 구분 | @Async | MQ |
|---|---|---|
| 실행 위치 | 일반적으로 애플리케이션 내부 | 별도 Consumer |
| 작업 전달 | 메서드 호출 | Message 발행 |
| 서버 장애 | 실행 중인 작업 유실 가능 | Broker 설정에 따라 복구 가능 |
| 확장성 | Executor 및 서버 자원에 의존 | Consumer 독립 확장 가능 |
| 운영 복잡도 | 상대적으로 낮음 | Broker 운영 및 메시지 관리 필요 |

단순한 비동기 작업은 `@Async`로 처리할 수 있지만, 작업의 안정적인 전달과 재처리, 독립적인 확장이 중요하다면 MQ를 고려할 수 있다.

---

## 7. Scale-out 환경에서의 주요 고려사항

서버를 여러 대로 확장하면 단일 서버에서는 드러나지 않았던 문제가 발생할 수 있다.

### 1. Session 공유

```text
Server A → Session 저장
Server B → Session 없음
```

Redis와 같은 공유 Session 저장소 또는 Stateless 인증 구조를 고려해야 한다.

### 2. 동시성 제어

여러 서버가 동일한 데이터를 수정할 수 있다.

```text
Server A ──┐
           ├── Product Stock UPDATE
Server B ──┘
```

JVM의 `synchronized`는 동일한 JVM 내부의 Thread만 제어하므로 서버 간 동시성 문제를 해결할 수 없다.

분산 환경에서는 다음과 같은 방법을 고려할 수 있다.

- DB 비관적 Lock
- DB 낙관적 Lock
- 조건부 UPDATE
- Redis 기반 분산 Lock

단, 분산 Lock을 사용하더라도 데이터베이스의 원자성과 정합성을 별도로 고려해야 한다.

### 3. Scheduler 중복 실행

여러 서버에서 동일한 Scheduler가 실행될 수 있다.

```text
Server A → 정산 Scheduler 실행
Server B → 정산 Scheduler 실행
```

동일한 작업이 중복 실행되면 중복 정산이나 상태 변경이 발생할 수 있다.

이를 방지하기 위해 분산 Lock, DB 기반 작업 선점, 단일 Worker 등의 방식을 사용할 수 있다.

### 4. Cache 일관성

각 서버가 로컬 Cache를 사용하면 서로 다른 데이터를 보유할 수 있다.

```text
Server A Cache → Stock 10
Server B Cache → Stock 8
```

Redis와 같은 공유 Cache를 사용하거나 Cache Invalidation 전략을 적용해야 한다.

공유 Cache를 사용하더라도 DB와 Cache 사이의 데이터 불일치 가능성은 별도로 관리해야 한다.

### 5. 장애 전파 방지

분산 시스템에서는 한 서비스의 장애가 다른 서비스로 전파될 수 있다.

대표적인 대응 방법은 다음과 같다.

| 방법 | 목적 |
|---|---|
| Timeout | 무한정 응답을 기다리지 않음 |
| Retry | 일시적인 장애 복구 |
| Circuit Breaker | 장애 서비스에 대한 반복 호출 제한 |
| Bulkhead | 자원 격리를 통한 장애 전파 방지 |
| Rate Limiting | 과도한 요청 제한 |

Retry는 시스템 부하를 증가시키거나 중복 처리를 유발할 수 있으므로 횟수, 간격, 멱등성을 고려해야 한다.

### 핵심 정리

| 키워드 | 핵심 개념 |
|---|---|
| Scale-up | 단일 서버의 성능 확장 |
| Scale-out | 서버 수를 늘려 처리 능력 확장 |
| Load Balancing | 여러 서버에 요청 분산 |
| Stateless Server | 특정 서버의 로컬 상태에 의존하지 않는 구조 |
| Replication | 데이터 복제를 통한 읽기 분산 및 가용성 향상 |
| MQ | 메시지를 통한 비동기 작업 전달 및 시스템 결합도 감소 |
| Sync / Async | 작업 완료와 결과 처리의 실행 흐름 구분 |

**Scale-out의 핵심은 서버 수를 늘리는 것 자체가 아니라, 어떤 서버가 요청을 처리하더라도 데이터 정합성과 서비스 동작을 유지할 수 있도록 설계하는 것이다.**
