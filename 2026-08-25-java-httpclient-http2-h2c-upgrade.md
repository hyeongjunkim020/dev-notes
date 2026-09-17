# Java `HttpClient` 의 기본값은 HTTP/2 다 — 평문 h2c 업그레이드가 만드는 타임아웃

> 2026-08-25 학습 정리. `curl` 로는 멀쩡히 200 이 오는 엔드포인트가 Java 표준 `HttpClient` 로만 타임아웃 나는 현상을 추적한 기록. 범인은 서버도 방화벽도 아니라 **클라이언트가 묻지도 않고 HTTP/2 로 업그레이드를 시도한다**는 것이었다. 아래 요청 덤프와 실행 결과는 전부 직접 돌려 확인한 값이고, 포트·경로는 재현용 예시다.

---

## 1. 증상 — 같은 URL, 도구에 따라 갈리는 결과

| 클라이언트 | 결과 |
|---|---|
| `curl http://host:port/api/ping` | 200 |
| 브라우저 | 200 |
| Java `HttpClient.newHttpClient()` | **타임아웃** |

여기서 흔히 빠지는 오진이 두 개다.

- "서버가 죽었나?" — 아니다. 다른 클라이언트는 다 된다.
- "서버 로그를 보자" — **서버 로그에는 요청이 도달한 것처럼 찍힐 수 있다.** 그래서 서버 쪽만 보면 "요청 왔고 잘 처리했는데?"가 된다. 뒤에서 실측으로 보인다.

## 2. 원인 — 기본 버전이 HTTP_2 이고, 평문에서는 업그레이드를 시도한다

Java 11 부터 들어온 `java.net.http.HttpClient` 는 **기본 버전이 `HTTP_2`** 다.

```java
System.out.println(HttpClient.newHttpClient().version());
```

```
HTTP_2
```

TLS 위에서는 ALPN 으로 협상하니 문제가 없다. 그런데 평문 `http://` 에서는 ALPN 이 없으므로, 클라이언트는 RFC 7540 의 **h2c 업그레이드**(HTTP/1.1 요청에 업그레이드 헤더를 실어 "HTTP/2 로 바꿀 수 있으면 바꾸자"고 제안하는 방식)를 쓴다. 클라이언트가 실제로 보내는 바이트를 raw TCP 서버로 받아 찍어 보면 이렇다.

```
===== 클라이언트가 보낸 요청 =====
GET /api/ping HTTP/1.1
Connection: Upgrade, HTTP2-Settings
Host: localhost:18081
HTTP2-Settings: AAEAAEAAAAIAAAAAAAMAAAAAAAQBAAAAAAUAAEAAAAYABgAA
Upgrade: h2c
User-Agent: Java-http-client/21.0.5
```

같은 클라이언트에 `.version(HttpClient.Version.HTTP_1_1)` 만 준 요청은 이렇다.

```
===== 클라이언트가 보낸 요청 =====
GET /api/ping HTTP/1.1
Host: localhost:18081
User-Agent: Java-http-client/21.0.5
```

차이는 세 줄(`Connection`, `Upgrade`, `HTTP2-Settings`)뿐이다. 이 세 줄이 문제를 만든다.

### `curl` 로 재현되지 않는 이유

`curl` 은 평문에서 기본이 HTTP/1.1 이고 업그레이드 헤더를 붙이지 않는다. 그래서 **"curl 로 되니까 서버는 정상"이라는 결론이 성립하지 않는다.** 재현하려면 도구가 아니라 **와이어에 실제로 나가는 바이트**를 비교해야 한다. 위처럼 raw TCP 서버로 받아 찍는 방법이 가장 확실하다.

## 3. 대부분의 서버에서는 무해하다

업그레이드 제안은 "할 수 있으면"이라는 제안이라, 서버가 무시하면 그냥 HTTP/1.1 로 응답하고 클라이언트도 조용히 따라간다. 업그레이드 헤더에 관심 없는 평범한 Node `http` 서버로 보낸 결과다.

```
[A] 기본(HTTP_2)    -> OK status=200 version=HTTP_1_1 body=ok
[B] HTTP_1_1 고정   -> OK status=200 version=HTTP_1_1 body=ok

--- 서버 로그 ---
[server] request 이벤트 도달: GET /api/ping upgrade헤더= h2c
[server] request 이벤트 도달: GET /api/ping upgrade헤더= undefined
```

응답의 `version` 이 둘 다 `HTTP_1_1` 인 게 포인트다. 클라이언트는 HTTP/2 를 원했지만 **폴백에 성공**했다. 그래서 이 함정은 평소에 안 보인다. 어쩌다 만나는 특정 상대에서만 터진다.

## 4. 깨지는 두 가지 상대

### 4-1. `Upgrade` 헤더를 다른 용도로 가로채는 서버

Node `http` 서버는 `Connection: Upgrade` 가 붙은 요청을 `upgrade` 이벤트로 넘긴다. WebSocket 을 같이 서비스하는 앱은 이 이벤트에 리스너를 달아 둔다. 그 리스너는 WebSocket 핸드셰이크를 기대하므로 `h2c` 는 처리하지 못하고, 요청은 **일반 요청 핸들러에 도달하지 못한 채 방치된다.**

```js
srv.on('upgrade', (req, socket) => {
  // WebSocket 핸드셰이크를 기대하는 코드. h2c 는 여기서 길을 잃는다
});
```

```
[A] 기본(HTTP_2)   -> 실패 HttpTimeoutException: request timed out
[B] HTTP_1_1 고정  -> OK status=200 version=HTTP_1_1

--- 서버 로그 ---
[server] upgrade 이벤트로 가로채짐: h2c -> request 핸들러 도달 안 함
[server] request 핸들러 도달: /api/ping
```

1절에서 말한 오진의 정체가 이 로그다. 서버 로그에 요청이 **찍히기는 한다**. 다만 찍힌 줄이 "정상 처리"가 아니라 "다른 경로로 새어 나갔다"는 뜻인데, 로그 문구만 보면 구분이 안 된다.

### 4-2. 101 은 보내면서 HTTP/2 를 말하지는 못하는 중간 구간

프록시나 직접 만든 스텁이 업그레이드 헤더를 보고 `101 Switching Protocols` 만 돌려주고 정작 HTTP/2 프레임을 보내지 않으면, 클라이언트는 프로토콜을 바꾼 채로 영원히 기다린다.

```
[A] 기본(HTTP_2)   -> 실패 HttpTimeoutException: request timed out
[B] HTTP_1_1 고정  -> OK status=200 version=HTTP_1_1

--- 서버 로그 ---
[server] h2c 요청 -> 101 만 보내고 HTTP/2 프레임은 안 보냄
[server] 평범한 HTTP/1.1 요청 -> 200
```

두 케이스 모두 증상이 **똑같은 타임아웃**이고, HTTP_1_1 로 고정하면 즉시 200 이다. 이 비대칭이 진단의 결정적 단서다.

## 5. 진단 순서

1. **클라이언트 버전을 찍어 본다.** `client.version()` 이 `HTTP_2` 인지. 명시하지 않았다면 그렇다.
2. **와이어를 본다.** 상대 주소 대신 raw TCP 서버(`net.createServer`)로 요청을 돌려 `Upgrade: h2c` 가 붙는지 확인한다. 라이브러리 로그보다 이게 빠르다.
3. **버전만 바꿔 A/B 한다.** 같은 코드에서 `.version(HTTP_1_1)` 만 준 요청이 성공하면 원인은 확정이다.
4. `curl` 결과는 반례가 아니다. 굳이 `curl` 로 재현하려면 `--http2` 를 준다.

`-Djdk.httpclient.HttpClient.log=requests,headers` 로 JDK 클라이언트 자체 로그를 켜는 방법도 있다. 다만 실제로 나간 바이트를 보는 것만큼 확실하지는 않다.

## 6. 대처

**클라이언트에서 고정한다** — 상대가 HTTP/1.1 만 말하는 것을 아는 경우의 정답이다.

```java
HttpClient client = HttpClient.newBuilder()
    .version(HttpClient.Version.HTTP_1_1)   // 평문 h2c 업그레이드 시도를 아예 안 함
    .connectTimeout(Duration.ofSeconds(2))
    .build();
```

- **클라이언트를 재사용하라.** 버전은 `HttpClient` 단위 설정이다. 요청마다 새로 만드는 코드에서는 한 곳만 고쳐도 다른 곳에서 또 터진다.
- **타임아웃을 반드시 준다.** 기본값은 무한 대기다. 위 케이스들이 "느리다"가 아니라 "멈춘다"로 나타난 이유가 이것이다. `connectTimeout`(연결)과 요청의 `timeout`(응답)은 다른 값이므로 둘 다 준다.
- **서버를 고칠 수 있다면** `upgrade` 리스너에서 `h2c` 를 걸러 일반 처리로 보내거나, 진짜 HTTP/2 를 지원하게 만든다. 중간 프록시라면 `Upgrade`/`Connection` 헤더를 통과시키지 않는 설정도 방법이다.

## 배운 점

- **`HttpClient.newHttpClient()` 는 기본이 HTTP/2 다.** 평문 통신에서는 매 첫 요청에 h2c 업그레이드 제안이 실려 나간다. 버전을 명시하지 않는 것은 "아무거나"가 아니라 "HTTP/2 를 우선 시도"라는 선택이다.
- **"curl 로 되는데 코드로 안 된다"는 서버 문제가 아닐 수 있다.** 도구마다 기본 프로토콜과 기본 헤더가 다르다. 비교는 도구 이름이 아니라 와이어 레벨에서 해야 한다.
- **`Upgrade` 헤더는 WebSocket 만의 것이 아니다.** WebSocket 을 서비스하는 서버는 h2c 제안도 같은 문을 두드린다는 사실을 모르고 만들어져 있는 경우가 많다.
- **성공적인 폴백은 함정을 숨긴다.** 대부분의 상대에서 조용히 HTTP/1.1 로 내려가기 때문에, 문제가 드러나는 건 특정 상대와 붙는 순간뿐이다. 그래서 "어제까진 됐는데"가 성립한다.
- **타임아웃 없는 HTTP 호출은 장애를 진단 불가능한 형태로 바꾼다.** 예외 종류(`HttpTimeoutException` vs `ConnectException`)만으로도 연결 문제와 프로토콜 문제를 나눌 수 있는데, 무한 대기는 그 정보조차 주지 않는다.
