# dev-notes

개발하면서 배운 것들을 정리하는 개인 학습 노트.

## 목록

- ["없음"을 "허용"으로 읽지 마라 — 캐시 미스가 권한 검사를 무력화하는 방식](2026-09-18-empty-is-not-allow-fail-open-cache-miss.md) — 2026-09-18
- [설정값은 언제 박히는가 — 빌드 시점 주입과 런타임 주입](2026-09-15-build-time-vs-runtime-config-injection.md) — 2026-09-15
- [감시 지표는 "이름이 약속한 것"을 재야 한다 — 포트 핑에서 실제 로그인 왕복으로](2026-09-14-healthcheck-should-measure-what-it-promises.md) — 2026-09-14
- [LDAP bind 실패는 전부 `49` 로 온다 — "비밀번호는 맞는데 로그인이 안 됩니다"의 정체](2026-09-10-ldap-bind-failures-all-return-49.md) — 2026-09-10
- [쿠키는 이름만으로 지워지지 않는다 — 삭제 쿠키의 Path/Domain 일치 규칙](2026-08-27-cookie-deletion-path-domain-match.md) — 2026-08-27
- [Java `HttpClient` 의 기본값은 HTTP/2 다 — 평문 h2c 업그레이드가 만드는 타임아웃](2026-08-25-java-httpclient-http2-h2c-upgrade.md) — 2026-08-25
- [`git push` 는 브랜치 하나가 아니라 "거기서 도달 가능한 모든 커밋"을 올린다](2026-08-13-git-push-sends-reachable-ancestors.md) — 2026-08-13
- [`docker restart` 는 recreate 가 아니다 — 멱등하지 않은 entrypoint 가 만드는 무로그 즉사 루프](2026-08-12-docker-restart-vs-recreate-idempotent-entrypoint.md) — 2026-08-12
- [SSR 에러 리다이렉트 루프 해부 — 실패를 '/'로 보내면 브라우저가 멈춘다](2026-07-29-ssr-error-redirect-loop.md) — 2026-07-29
- [트랜잭션 전파를 타임라인 한 장으로 — REQUIRED 편승과 REQUIRES_NEW 독립 커밋](2026-07-27-transaction-propagation-timeline.md) — 2026-07-27
- [컨테이너 설정파일은 호스트에서 고친다 — bind mount 역산과 무중단 반영 루틴](2026-07-23-container-bind-mount-config-editing.md) — 2026-07-23
- [헤더 주입형 SSO와 SSR 멀티홉 함정 — 리버스 프록시로 신원 바꿔치기](2026-07-22-header-injection-sso-and-ssr-multi-hop.md) — 2026-07-22
- [이름규칙(AOP)으로 거는 Spring 트랜잭션 — `@Transactional` 없이 도는 원리](2026-07-20-spring-name-convention-aop-transactions.md) — 2026-07-20
- [같은 해시, 다른 표기 — 비교하는 3가지 방법과 바이트 비교](2026-07-15-hash-compare-three-ways-and-byte-comparison.md) — 2026-07-15
- [Node.js + mysql2: 커넥션 풀은 lazy — "DB 연결 성공" 로그를 제대로 찍기](2026-07-10-mysql2-pool-lazy-connection-log.md) — 2026-07-10
- [문자열 인코딩 정리 — 바이트, hex, base64, 그리고 해시 대조](2026-07-09-encoding-hex-base64-hashing.md) — 2026-07-09
- [로컬에서 두 서버를 동시에 브레이크포인트 디버깅하기 (Spring ↔ Node 목서버)](2026-07-08-dual-process-debugging.md) — 2026-07-08
