# 이름규칙(AOP)으로 거는 Spring 트랜잭션 — `@Transactional` 없이 도는 원리

> 2026-07-20 학습 정리. 어떤 Spring 코드베이스를 읽다가 "`@Transactional`이 거의 안 보이는데 트랜잭션은 도는" 설정을 보고 파고든 기록. 클래스/메서드 **이름 규칙**만으로 AOP가 트랜잭션을 자동으로 씌우는 방식과, 그 방식이 가진 함정 정리. 순수 Spring 기술 학습(예시 클래스명은 전부 일반 가상 이름).

---

## 1. 한 줄 멘탈 모델

> **`@Transactional`을 (거의) 쓰지 않고, 클래스 이름과 메서드 이름 접두어만으로 AOP가 트랜잭션을 자동으로 씌운다.**

Spring에는 `NameMatchTransactionAttributeSource` + `AspectJExpressionPointcut`를 조합해 "이름 규칙"으로 트랜잭션을 일괄 적용하는 방식이 있다. 두 가지가 각각 다른 것을 결정한다.

| 무엇이 | 무엇을 결정하나 | 결정 기준 |
|---|---|---|
| **포인트컷** | *누가* 트랜잭션 프록시로 감싸지나 | **클래스 이름** (`*Service`, `*Biz`) |
| **이름 매핑** | 감싼 뒤 *무슨* 트랜잭션이 걸리나 | **메서드 이름 접두어** (`get`, `create`, …) |

두 조건을 **모두** 만족해야 트랜잭션이 걸린다. 클래스 이름이 맞아도 메서드 접두어가 목록에 없으면 트랜잭션 경계가 생기지 않는다 — 이게 이 설계의 가장 큰 함정이고 3장에서 다룬다.

---

## 2. 어떻게 매칭되나

### 2-1. 포인트컷 — 누가 감싸지나

두 개의 어드바이저가 클래스 이름 접미사로 대상을 가린다고 하자.

| 어드바이저 | 대상 클래스 | 적용되는 접두어 |
|---|---|---|
| `txAdvice` | 이름이 **`Service`로 끝나는** 것 | 읽기전용 여러 종 + 쓰기 여러 종 |
| `newTxAdvice` | 이름이 **`Biz`로 끝나는** 것 | **`newTx` 하나뿐** |

두 그룹의 커버 범위가 **비대칭**이라는 점을 기억하자(함정의 뿌리).

### 2-2. 접두어 → 트랜잭션 속성 매핑 (예시 규칙)

```java
// NameMatchTransactionAttributeSource 예시
Properties p = new Properties();
p.setProperty("get*",    "PROPAGATION_REQUIRED,readOnly");
p.setProperty("find*",   "PROPAGATION_REQUIRED,readOnly");
p.setProperty("create*", "PROPAGATION_REQUIRED,-Exception");   // -Exception = 롤백 규칙
p.setProperty("update*", "PROPAGATION_REQUIRED,-Exception");
p.setProperty("delete*", "PROPAGATION_REQUIRED,-Exception");
p.setProperty("newTx*",    "PROPAGATION_REQUIRES_NEW,-Exception");
```

| 트랜잭션 종류 | 걸리는 클래스 | 인식하는 접두어(예) | 전파 | 롤백 |
|---|---|---|---|---|
| **읽기전용** | `*Service` | `get` `find` `select` `list` `search` `count` | REQUIRED + readOnly | 기본 |
| **쓰기** | `*Service` | `create` `insert` `update` `delete` `generate` | REQUIRED | `Exception` 전부 |
| **newTx(독립)** | `*Biz` | `newTx` | **REQUIRES_NEW** | `Exception` 전부 |

- **REQUIRED**: 상위 트랜잭션 있으면 편승, 없으면 새로 시작 (기본).
- **REQUIRES_NEW**: 항상 독립된 새 트랜잭션 (→ 4장).
- **롤백 `Exception` 전부**: Spring 기본은 `RuntimeException`/`Error`만 롤백하지만, `-Exception`을 명시하면 **체크 예외(`IOException`, `SQLException` 등)까지 롤백**한다.

> **심화 — 실제 빈은 `*ServiceImpl`인데 왜 `*Service` 패턴에 잡히나?**
> 실 빈은 구현체(`Impl`)다. 포인트컷 `*Service`는 글자상 `Impl`을 매칭하지 않지만, Spring AOP가 **구현한 인터페이스(`FooService`)의 메서드까지 검사**하기 때문에 프록시가 씌워진다. 실무 함의: **인터페이스에 선언된 메서드만** 트랜잭션 후보다. 인터페이스에 없고 구현체에만 있는 메서드는 매칭 방식이 달라질 수 있다.

---

## 3. ⚠️ 이름규칙의 함정 — "목록에 없으면 안 걸린다"

### 3-1. catch-all(`*`)이 없다

접두어 맵에 `"*"` 같은 **기본값 키가 없으면**, 매칭되는 접두어가 없는 메서드는 **그 어드바이스가 새 트랜잭션 경계를 만들지 않는다.**

### 3-2. 정확한 위험 = "무조건 비트랜잭션"이 아니라 "원자성 상실"

오해하기 쉬운 지점. 정확히는:

```
미커버 접두어 메서드를 호출했을 때
├─ 상위에 이미 트랜잭션이 있으면  → 거기에 편승 (문제 없음)
└─ 최외곽에서 직접 호출되면        → 새 경계 없음
       └─ 내부에서 부르는 하위 create*/update* 들이
          각자 자기 REQUIRED 트랜잭션을 열고 "개별 커밋"
          → 중간 실패 시 일부만 커밋 = 다단계 원자성 상실
```

즉 "모든 쓰기가 트랜잭션 0"이 아니라, **여러 단계 쓰기가 하나로 묶이지 않는 것**이 핵심 위험이다. 특히 **컨트롤러·스케줄러·인터셉터가 직접 호출**하는 진입점에서 위험하다(이들은 트랜잭션 경계가 아님 → 6장).

### 3-3. 두 가지 갭 유형

- **유형 A — `*Service`의 미커버 접두어**: 경계여야 하는데 접두어가 목록 밖이라 경계가 안 생김.
  예) `executeReport()`, `syncCatalog()` — `execute*`/`sync*`가 목록에 없으면 무경계.
- **유형 B — `*Biz`의 `newTx` 아닌 메서드**: `*Biz`는 `newTx`만 커버. `*Biz`의 `create/update…`는 **원래 상위 `*Service` 트랜잭션에 편승하도록 설계**된 것. 하지만 `*Biz`를 트랜잭션 밖에서 직접 부르면 무경계.

### 3-4. 개발자 안전 규칙 ✅

1. **쓰기 메서드는 반드시 커버되는 접두어(`create`/`insert`/`update`/`delete`/`generate`)로 시작**하라. 읽기는 `get`/`find`/`select` 등.
2. **`*Biz`를 트랜잭션 밖(컨트롤러·스케줄러·인터셉터)에서 직접 호출**해야 한다면, 그 메서드는 `newTx`로 시작해야 독립 트랜잭션이 걸린다.
3. 다단계 쓰기는 반드시 **커버되는 `*Service` 메서드 하나 안에** 넣어라. 컨트롤러에서 여러 서비스를 순차 호출하면 원자성이 없다.

> `do`/`process`/`handle`/`save`/`apply`/`send`/`export`/`add` 처럼 **흔히 쓰지만 목록에 없을 법한** 접두어가 특히 위험하다. 이름 하나 잘못 골라서 트랜잭션이 통째로 안 걸릴 수 있다.

---

## 4. `newTx` = REQUIRES_NEW — 독립 트랜잭션

### 4-1. 무슨 뜻인가

```
바깥 트랜잭션 진행 중
   │
   ├─ newTx 메서드 진입 → 바깥을 잠시 보류(suspend)
   │                      → 별도 커넥션으로 새 트랜잭션 시작
   │                      → 독립적으로 커밋/롤백
   │
   └─ 바깥이 나중에 롤백돼도, 이미 커밋된 newTx 결과는 살아남음
```

용도: **본 흐름이 실패해도 반드시 남겨야 하는 기록** (감사 로그, 실패 카운트 등).

### 4-2. 교과서 예시 — 실패 카운트

로그인에서 비밀번호가 틀리면:
1. `newTxUpdateFailCount()`(REQUIRES_NEW)로 **실패 카운트 +1을 독립 커밋**
2. 직후 예외를 던져 **바깥 트랜잭션은 롤백**

→ 본 작업은 실패(롤백)했지만 실패 카운트 증가는 남는다. 이게 REQUIRES_NEW의 존재 이유다.

### 4-3. self-invocation 함정 (newTx 버전)

- **`newTx`가 `*Service`에 있으면 아예 안 걸린다.** `newTx`는 `*Biz`만 커버하기 때문. 이름은 "독립 트랜잭션"을 암시해도 실제론 트랜잭션이 안 붙는다.
- **같은 빈 내부에서 `this.newTx…()`로 자기 호출하면** 프록시를 우회해 REQUIRES_NEW가 무시된다. 반드시 **다른 빈(주입된 프록시)을 거쳐** 호출해야 한다.

> **심화 — 커넥션 풀 주의**: REQUIRES_NEW는 바깥 커넥션을 반납하지 않은 채 풀에서 하나를 더 꺼낸다. "바깥 REQUIRED 안에서 newTx 호출"이 겹치면 스레드당 커넥션 2개를 동시 점유한다. 작은 풀에서 동시 요청이 몰리면 고갈 위험이 있다.

---

## 5. 트랜잭션이 관장하는 DB 범위 (멀티 DataSource)

### 5-1. DataSource가 2개여도 트랜잭션은 1개만 관장할 수 있다

| DataSource | 트랜잭션 관장? |
|---|---|
| 주 DB (`@Primary`) | ✅ 이 트랜잭션 매니저의 대상 |
| 보조 DB (다른 호스트) | ❌ 트랜잭션 밖 (auto-commit) |

트랜잭션 매니저 빈을 명시하지 않으면 **Spring Boot 자동설정**이 `@Primary` DataSource에 대해 하나 만든다. 그래서 트랜잭션은 **주 DB 하나만** 관장한다.

### 5-2. 멀티 DB 원자성은 없다

- 이 설정은 JTA/XA 글로벌 트랜잭션이 **아니다** (단일 자원 매니저).
- 한 메서드에서 주 DB 쓰기 + 보조 DB 쓰기를 함께 하면, 주 DB가 롤백돼도 **이미 커밋된 보조 DB 쪽은 안 되돌아간다.**
- 진짜 멀티 DB 원자성이 필요하면 JTA/XA나 saga/보상 트랜잭션 같은 별도 설계가 필요하다.

### 5-3. 타임아웃이 너무 길면 스멜

트랜잭션 타임아웃은 원래 "행(hang)된 트랜잭션이 커넥션·락을 무한정 잡는 것"을 끊는 안전밸브다. 이 값을 수 시간(예: 12시간)처럼 크게 잡으면 사실상 "타임아웃 없음"이라, **누수된 트랜잭션 하나가 반나절 넘게 커넥션과 락을 점유**할 수 있다. 길수록 안전한 게 아니라 위험하다.

> **심화 — `readOnly`의 실제 효과는 ORM에 따라 다르다**: JPA/Hibernate에선 `readOnly=true`가 flush 생략 등 최적화를 준다. 하지만 **MyBatis**를 쓰면 그 ORM 이득이 **없다**. 실효는 (1) JDBC 드라이버 읽기전용 힌트 (2) 의도의 문서화 (3) 읽기 복제본 라우팅 훅 정도. DB 서버가 실제로 쓰기를 차단하는지는 드라이버/버전/옵션에 따라 다르므로, "읽기전용 메서드에서 실수한 INSERT가 반드시 막힌다"고 단정하면 안 된다.

---

## 6. AOP 공통 함정 (이름규칙이든 `@Transactional`이든 동일)

1. **self-invocation (같은 빈 내부 `this.메서드()`)**
   프록시를 우회하므로 접두어 규칙·`@Transactional`·`REQUIRES_NEW`가 **전부 무시**된다. 속성을 적용하려면 다른 빈(또는 주입된 자기 프록시)을 거쳐야 한다.

2. **Controller / Interceptor / Scheduler / `@Async`는 트랜잭션 경계가 아니다**
   `*Controller`·인터셉터는 `*Service`/`*Biz` 패턴이 아니라 AOP에 매칭되지 않는다. 여기서 시작하는 다건 쓰기는 원자성이 없다(→ 3장).

3. **private / package-private / final 은 프록시 불가**
   Boot 기본 프록시는 CGLIB. private·package-private 메서드는 프록시가 못 씌우고, `final` 클래스/메서드도 CGLIB로 프록시 불가. 트랜잭션 메서드에 `final`을 붙이면 조용히 무효가 된다.

4. **`@Transactional`과 이름규칙을 섞을 때 롤백 의도 충돌 주의**
   이름규칙 롤백을 `Exception` 전부로 잡아뒀는데 `@Transactional`을 그냥 붙이면, `@Transactional` 기본은 unchecked만 롤백이라 **판정이 엇갈릴 수 있다**. 섞을 땐 `rollbackFor`를 맞춰라.

5. **혼동 금지 — `@TransactionalEventListener`는 트랜잭션을 *거는* 게 아니다**
   커밋 단계에 이벤트를 태우는 훅일 뿐, 트랜잭션 경계와 무관하다.

---

## 7. 개발자 체크리스트

- [ ] 새 메서드의 이름 접두어가 **커버 목록에 있는가?** (읽기 / 쓰기 / newTx)
- [ ] 쓰기 메서드인데 `do`/`process`/`handle`/`save`/`apply` 등으로 시작하지 않는가? → **트랜잭션 안 걸림**.
- [ ] 다단계 쓰기를 **하나의 커버된 `*Service` 메서드** 안에 넣었는가?
- [ ] `*Biz`를 트랜잭션 밖에서 직접 부른다면 그 메서드는 `newTx`로 시작하는가?
- [ ] 같은 빈 안에서 `this.xxx()`로 트랜잭션 메서드를 부르지 않는가? (self-invocation 무효)
- [ ] 컨트롤러/인터셉터/스케줄러/`@Async`에서 시작하는 다건 쓰기가 아닌가?
- [ ] 두 DataSource를 한 메서드에서 함께 쓰지 않는가? (**멀티 DB 원자성 없음**)
- [ ] `@Transactional`을 새로 붙일 때 롤백 규칙이 이름규칙과 맞는가?

## 배운 점

- "`@Transactional`이 안 보인다 = 트랜잭션이 없다"가 아니다. **이름 규칙 AOP**라는 다른 메커니즘이 있을 수 있다. 설정 클래스를 먼저 찾아보자.
- 이 방식의 최대 리스크는 "트랜잭션이 아예 없음"이 아니라 **"여러 쓰기가 하나로 안 묶임(원자성 상실)"** 이다. 조용해서 더 위험하다.
- 메서드 **이름 접두어 하나**가 트랜잭션 유무를 가른다 — 규칙 기반 설정에선 네이밍이 곧 동작이다.
- AOP 프록시 함정(self-invocation·private·final·컨트롤러 비경계)은 어떤 트랜잭션 방식이든 공통이다.
