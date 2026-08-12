# `docker restart` 는 recreate 가 아니다 — 멱등하지 않은 entrypoint 가 만드는 무로그 즉사 루프

> 2026-08-12 학습 정리. "재시작만 하면 컨테이너가 로그 한 줄 없이 죽고 무한 재시작에 빠지는데, 컨테이너를 지우고 새로 만들면 멀쩡하다"는 현상의 원인을 끝까지 추적한 기록. 범인은 앱도 DB도 아니라 **entrypoint 스크립트가 두 번째 실행을 견디지 못한다**는 것이었다. [컨테이너 설정파일 노트](2026-07-23-container-bind-mount-config-editing.md)가 "설정을 어떻게 고치나" 편이라면, 이건 "고친 다음 어떻게 반영하나"에서 밟는 함정 편이다. 아래 재현 코드와 출력은 전부 직접 돌려 확인한 값이고, 경로·이름은 일반 예시다.

---

## 1. 세 가지 재기동은 서로 다른 일을 한다

같은 "재기동"이라는 말로 부르지만 실제로 하는 일이 다르다. 이 표가 이 노트의 전부다.

| 명령 | 컨테이너 | 쓰기 레이어 | entrypoint |
|---|---|---|---|
| `docker restart` | **같은 것** 재사용 | **보존** | 다시 실행 |
| `docker compose up -d` | 설정·이미지 변경 있을 때만 새로 | 새로 만들면 초기화 | 다시 실행 |
| `up -d --force-recreate` | 무조건 새 것 | **초기화** | 다시 실행 |
| `down` → `up -d` | 무조건 새 것 | **초기화** | 다시 실행 |

핵심은 두 칸이다.

- **entrypoint 는 어느 경우든 다시 실행된다.** restart 를 "멈췄던 프로세스를 이어서 깨우는 것"으로 생각하면 틀린다. stop + start 이고, start 는 entrypoint 를 처음부터 다시 돌린다.
- **restart 는 컨테이너 쓰기 레이어를 지우지 않는다.** 지난 실행이 컨테이너 안에 만들어 둔 파일이 그대로 남아 있는 상태에서 entrypoint 가 다시 돈다.

이 둘이 겹치는 지점이 함정이다. **entrypoint 가 "깨끗한 상태"를 전제로 쓰여 있으면, restart 는 그 전제가 깨진 채로 스크립트를 다시 실행한다.**

### 쓰기 레이어와 볼륨을 섞지 말 것

"recreate 하면 초기화된다"는 **컨테이너 쓰기 레이어에 있는 경로**에만 해당한다. 볼륨이나 bind mount 로 붙은 경로는 컨테이너를 지워도 남는다. 그래서 문제의 파일이 볼륨 위에 있으면 recreate 로도 안 고쳐진다 — 그 경우엔 볼륨 안의 파일을 직접 치워야 한다. 어느 쪽인지는 `docker inspect` 의 `Mounts` 로 확인한다.

## 2. 멱등하지 않은 entrypoint 의 전형 — 아카이브 풀기

```sh
#!/bin/sh
set -e

mkdir -p /tmp/work
cd /tmp/work
unzip -q /opt/payload.zip 2>/dev/null     # ← 여기

echo "[entrypoint] extracted, starting app"
exec sleep 3600
```

첫 기동엔 아무 문제가 없다. `/tmp/work` 가 비어 있으니 그냥 풀린다. 두 번째 실행에서는 파일이 이미 있고, `unzip` 은 기존 파일을 만나면 **되묻는다**.

```
replace f.txt? [y]es, [n]o, [A]ll, [N]one, [r]ename:
```

컨테이너에는 이 물음에 답할 stdin 이 없다. 그래서:

```
$ unzip a.zip </dev/null ; echo "exit=$?"
Archive:  a.zip                                                  ← stdout
replace f.txt? [y]es, [n]o, [A]ll, [N]one, [r]ename:  NULL       ← stderr
(EOF or read error, treating as "[N]one" ...)                     ← stderr
exit=1
```

실측 결과 두 가지가 중요하다.

- **종료코드가 1** 이다. 아무것도 안 풀고 실패로 끝난다.
- **프롬프트와 EOF 안내는 stderr 로 나간다.** stdout 에는 `Archive: …` 배너 한 줄만 남는다.

## 3. 그래서 로그에 아무것도 안 남는다

위 스크립트에 두 장치가 겹쳐 있다.

- `2>/dev/null` — 죽은 이유가 적힌 유일한 문장(stderr)을 버린다. `-q` 까지 붙어 있으면 stdout 배너도 없어서 정말 한 줄도 안 남는다.
- `set -e` — unzip 이 1 로 끝나는 순간 스크립트가 즉사한다. 그 아래 `echo "[entrypoint] …"` 는 **실행되지 않는다.** 진단용 로그를 실패 지점보다 아래에 두면 실패했을 때 못 본다.

여기에 `restart: always` 가 붙으면 죽고 → 다시 뜨고 → 또 죽는 무한 루프가 된다. 겉으로 보이는 증상은 "이유 없이 계속 재시작하는 컨테이너"뿐이다.

### 로그가 오히려 사람을 속인다

`docker logs` 는 컨테이너 수명 동안의 출력을 **누적**해서 보여준다. restart 는 컨테이너를 새로 만들지 않으므로 **첫 기동 때 찍힌 정상 로그가 계속 남아 있다.** 그래서 로그를 열면 `[entrypoint] extracted, starting app` 이 보이고 "정상 기동했다는데?" 하고 헷갈린다. 실제로는 그 줄이 몇 시간 전 첫 기동 때 찍힌 것이고, 재시작 시도들은 한 줄도 못 찍은 것이다. `docker logs -t` 로 시각을 붙여 보면 마지막 줄의 시각이 지금이 아니라는 게 드러난다.

## 4. 직접 재현하기

`alpine` 하나로 재현된다.

```dockerfile
FROM alpine:3.20
RUN apk add --no-cache unzip
COPY payload.zip /opt/payload.zip
COPY entrypoint-bug.sh /entrypoint-bug.sh
RUN chmod +x /entrypoint-bug.sh
ENTRYPOINT ["/entrypoint-bug.sh"]
```

```shell
docker build -t restart-repro:demo .
docker run -d --restart always --name repro restart-repro:demo
```

실제 출력이다.

```
=== [1] 첫 기동
  status=running exit=0 restarts=0
  logs: [entrypoint] extracted, starting app

=== [2] docker restart 한 방
  종료코드(docker wait) = 1
  logs: [entrypoint] extracted, starting app      ← 첫 기동 때 줄, 새 줄은 0개
  status=restarting exit=1 restarts=2             ← 계속 증가 = 루프

=== [3] docker exec 로 안을 보려 하면
  Error response from daemon: Container … is restarting, wait until the container is running

=== [4] rm → run (recreate) 으로는?
  status=running exit=0 restarts=0                ← 쓰기 레이어 초기화되어 정상
```

`unzip -oq`(무조건 덮어쓰기) 로 고친 버전은 restart 를 몇 번 해도 버틴다.

```
1차기동:    status=running restarts=0
restart 1회: status=running exit=0 restarts=0
restart 2회: status=running exit=0 restarts=0
logs:
  [entrypoint] extracted, starting app
  [entrypoint] extracted, starting app
  [entrypoint] extracted, starting app           ← restart 마다 entrypoint 가 다시 돈 증거
```

마지막 3줄이 1절의 주장을 그대로 보여준다. restart 는 프로세스를 이어서 깨우는 게 아니라 entrypoint 를 처음부터 다시 실행한다.

## 5. 진단과 대처

이 조합이 보이면 같은 병이다.

```shell
docker inspect --format 'exit={{.State.ExitCode}} restarts={{.RestartCount}} status={{.State.Status}}' <이름>
```

> `docker logs` 에 새 줄이 안 붙는다 + `ExitCode=1` + `RestartCount` 가 계속 오른다

**당장 살리기** — 쓰기 레이어를 비우는 쪽으로 재기동한다.

```shell
docker compose up -d --force-recreate <서비스>      # 그 서비스만 새 컨테이너로
docker compose down && docker compose up -d        # 의존 순서까지 다시 세울 때
```

**원인 고치기** — entrypoint 를 멱등하게 만든다. 몇 번 실행되든 같은 결과가 나와야 한다.

```sh
unzip -oq /opt/payload.zip        # 되묻지 않고 덮어쓴다
# 더 확실히 하려면 풀기 전에 대상 디렉터리를 비운다 (-o 는 지난 실행의 잔존 파일을 지우지 않는다)
rm -rf /tmp/work && mkdir -p /tmp/work
```

**고친 스크립트는 새 이미지를 빌드해 배포해야 효력이 생긴다.** entrypoint 는 이미지 안에 들어 있어서, 고친 파일이 아직 배포되지 않은 서버에서는 여전히 옛 스크립트가 돈다. 그 사이에는 단일 `docker restart` 를 쓰지 않는 게 안전하다.

**앞으로 안 밟기** — entrypoint 를 쓸 때 습관 세 개.

- 상태를 만드는 명령에는 되묻지 않는 옵션을 준다 (`unzip -o`, `mkdir -p`, `ln -sf`, `cp -f`).
- 진단 로그는 실패 가능한 명령보다 **위에** 둔다. `set -e` 아래에서는 실패 지점 아래 로그가 영원히 안 찍힌다.
- 실패 원인을 `2>/dev/null` 로 버리지 않는다. 조용하게 만들고 싶으면 도구의 `-q` 를 쓰고 stderr 는 살려 둔다.

## 배운 점

- **restart 와 recreate 는 다른 명령이다.** restart 는 같은 컨테이너를 재사용해 쓰기 레이어를 보존하고, recreate 는 새 컨테이너를 만들어 초기화한다. "재시작해봤는데 안 돼서 다시 만들었더니 되네"는 우연이 아니라 이 차이다.
- **어느 쪽이든 entrypoint 는 처음부터 다시 실행된다.** 그래서 entrypoint 는 멱등해야 한다. 첫 실행만 상정한 스크립트는 재시작을 만나는 순간 시한폭탄이 된다.
- **`set -e` + 실패 지점 아래의 로그 + `2>/dev/null` 은 최악의 조합이다.** 죽은 이유를 스스로 지운다. 무로그 즉사를 만나면 앱 코드보다 entrypoint 와 리다이렉션을 먼저 본다.
- 대화형 프롬프트를 띄우는 도구는 stdin 없는 환경에서 EOF 를 만나 **실패로 끝난다**(unzip 은 exit 1). 사람이 쓰던 명령을 스크립트로 옮길 때 되묻는 옵션을 그대로 두면 여기서 터진다.
- "초기화된다"는 쓰기 레이어 한정이다. 볼륨·bind mount 의 파일은 recreate 로도 안 지워진다 — `docker inspect` 의 `Mounts` 로 어느 쪽인지 먼저 확인한다.
