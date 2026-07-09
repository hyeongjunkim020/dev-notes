# 문자열 인코딩 정리 — 바이트, hex, base64, 그리고 해시 대조

> 2026-07-09 학습 정리. "저장된 비밀번호 해시"와 "전송받은 비밀번호 해시"를 대조하는 로직을 보다가 hex와 base64가 헷갈려서 바닥부터 다시 정리했다. 순수 기술 학습 기록(예시 코드는 Node.js 기준).

## 한 줄 요약

바이트(binary)가 원본이고, **hex와 base64는 그 바이트를 사람이 읽을 수 있는 글자로 옮기는 두 가지 표기법**일 뿐이다. 그래서 서로 "직접 변환"되는 게 아니라 항상 **바이트를 거쳐서** 변환된다.

## 1. hex가 뭔가

16진수 표기. 0~9 다음 10~15를 `a`~`f`로 쓴다. 컴퓨터 데이터의 기본 단위인 **1바이트(0~255)가 hex 딱 2자리(`00`~`ff`)로 떨어져서** 바이트 덩어리를 적기에 편하다.

```js
const bytes = Buffer.from("Hi!", "utf8"); // 3바이트
console.log([...bytes]);                  // [ 72, 105, 33 ]  (10진수)
console.log(bytes.toString("hex"));       // "486921"         (바이트당 2자리)
// 72 -> 48, 105 -> 69, 33 -> 21
```

## 2. hex vs base64 — 같은 바이트, 다른 표기

- **hex**: 바이트 1개 → 2자리 (그래서 길다)
- **base64**: 바이트 3개 → 4자리 (그래서 더 짧다). 문자셋은 `A–Z a–z 0–9 + /`, 남는 자리는 `=` 패딩

```js
const bytes = Buffer.from("myPassword1!", "utf8"); // 12바이트
console.log(bytes.toString("hex"));    // 6d7950617373776f726431...  (24자)
console.log(bytes.toString("base64")); // bXlQYXNzd29yZDEh            (16자)

// 둘 다 "같은 12바이트"를 적은 것 -> 디코드하면 원본으로 복귀
console.log(Buffer.from(bytes.toString("hex"), "hex").toString());       // myPassword1!
console.log(Buffer.from(bytes.toString("base64"), "base64").toString()); // myPassword1!
```

글자도 길이도 다르지만, 되돌리면 똑같은 원본이 나온다.

## 3. 해시 + 인코딩 조합: 저장은 hex, 전송은 base64

실무에서 자주 만나는 조합:

- 저장소엔 `hex(sha256(pw))` (64자)로 저장
- 네트워크로는 `base64(sha256(pw))` (44자)로 전송

**둘은 같은 32바이트 해시를 다른 표기로 적은 것**이라, 대조하려면 **양쪽을 같은 형태로 통일**해야 한다.

```js
const crypto = require("crypto");
const pw = "myPassword1!";

const stored = crypto.createHash("sha256").update(pw).digest("hex");    // 저장형(hex, 64자)
const sent   = crypto.createHash("sha256").update(pw).digest("base64"); // 전송형(base64, 44자)

// 전송값(base64)을 저장값(hex)과 비교하려면:
//   base64 디코드 -> 원본 32바이트 -> hex 인코딩
const sentAsHex = Buffer.from(sent, "base64").toString("hex");
console.log(sentAsHex === stored); // true

// 바이트로 통일해서 비교해도 동일
console.log(Buffer.from(stored, "hex").equals(Buffer.from(sent, "base64"))); // true
```

포인트: **base64 디코드는 hex를 주지 않는다.** 원본 바이트를 주고, 거기서 다시 `toString("hex")`를 해야 hex가 된다(2단계).

## 4. 인코딩(가역) vs 해싱(단방향)

- **인코딩(hex/base64)**: 표기 변환일 뿐이라 **되돌릴 수 있다.** base64 디코드는 "base64 인코딩 직전 상태(= 원본 바이트)"로의 롤백이다.
- **해싱(sha256)**: **단방향.** 해시값에서 원본을 되돌리는 함수는 없다.

```
pw ──sha256(단방향)──▶ 32바이트 해시 ──hex/base64(가역)──▶ 글자
       ✗ 못 되돌림                        ↕ 디코드로 되돌림
```

그래서 base64 디코드로 갈 수 있는 최대치는 "해시값"까지고, 원본 비밀번호로는 절대 못 간다.

또 하나: **디코딩은 인코딩과 짝이 맞아야 한다.** base64로 인코딩한 값을 hex로 디코딩하면 엉뚱한 결과가 나온다.

```js
Buffer.from("bXlQYXNzd29yZDEh", "hex").length; // 0  (base64 문자열엔 hex에 없는 글자가 많아 파싱 실패)
```

## 5. base64를 URL 쿼리로 넘길 때 `+` 함정

base64 문자셋엔 `+`가 들어가는데, URL 쿼리의 `+`는 많은 서버가 **공백으로 디코드**한다. 그래서 base64를 URL로 그대로 실으면 수신 측에서 값이 손상될 수 있다.

- 대응: 수신 측에서 공백을 `+`로 복원하거나, 애초에 **URL-safe base64(`-`/`_`)** 를 쓰거나, 명시적으로 퍼센트 인코딩할 것.

```js
// 흔한 방어 패턴: 디코드 전에 공백을 +로 복원
const raw = incoming.replace(/ /g, "+");
const bytes = Buffer.from(raw, "base64");
```

## 6. 커넥션 풀은 lazy — "연결 성공" 로그는 실제 연결 이벤트에서

Node의 `mysql2` `createPool()`은 **호출만으로는 실제 DB에 연결하지 않는다(lazy).** 실제 연결은 첫 쿼리가 나갈 때 열린다. 그래서 "연결 성공"을 `createPool` 직후에 찍으면 **설정이 틀려도 성공으로 찍히는 거짓 로그**가 된다.

```js
const pool = mysql.createPool(config); // 통로 준비만. 아직 실제 연결 X
let logged = false;
pool.on("connection", () => {          // 실제 물리 연결이 열리는 순간 호출됨
  if (!logged) { logged = true; console.log("DB 연결 성공"); }
});
```

- 이벤트 방식이면 로그가 **실제 연결 시점**에 붙고, 풀 생성 함수를 동기로 유지할 수 있어 동시 요청에도 풀이 한 번만 만들어진다.
- 대안으로 `getConnection()`을 직접 호출해 확인할 수도 있지만, 그러면 함수가 `async`가 되면서 "존재 체크 ~ 대입" 사이에 다른 요청이 끼어 **풀이 중복 생성되는 레이스**가 생길 수 있다.

## 7. (일반) enum switch에 null을 넣으면 NPE

Java에서 입력을 enum으로 매핑하는 함수가 **매칭 실패 시 null을 반환**하고 그 값을 `switch`에 넣으면, `switch`는 case 비교 전에 내부적으로 `.ordinal()`을 호출하므로 **NullPointerException**이 난다. 심지어 `default:`가 있어도 **null은 default로 가지 않고 그 전에 터진다.**

```java
Color c = parse(input); // 매칭 실패 시 null 을 반환한다면...
switch (c) {            // c == null 이면 여기서 NPE (아래 default 도 못 잡음)
    case RED: ...; break;
    default:  ...;      // null 은 여기 도달하지 못함
}
```

- 교훈: 매핑 실패를 표현할 땐 **null 대신 `UNKNOWN` 같은 enum 상수를 반환**하거나, switch 앞에 **null 가드**를 둘 것.

## 배운 점

- 인코딩 혼란은 "바이트가 원본, hex/base64는 표기법"이라는 한 문장으로 정리된다. 대조는 결국 **표기법 통일**이 전부.
- 로그 한 줄도 "언제가 진짜 그 사건인가"를 따져야 한다 — lazy 연결에서 "연결 성공"은 연결이 실제로 열리는 순간에만 참이다.
- "매칭 실패 = null"은 편하지만, null이 흘러가 enum switch·역참조에서 터지는 함정을 만든다. 실패도 하나의 값(enum 상수)으로 명시하는 게 안전하다.
