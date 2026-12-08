# 리눅스 기초 치트시트

리눅스 명령어와 개념을 **직접 쳐 보면서** 남기는 실습 기록입니다.
외우려고 하지 않고, 하루에 배운 것을 3줄로 줄여 남기는 방식으로 진행합니다.

## 학습 소스

| 소스 | 내용 |
|---|---|
| 유랑인의 리눅스 기초 (2강~) | 파일·디렉터리, 권한, 프로세스, 패키지 |
| IT기초탄탄 | 서버 운영 기초 개념 정리 |
| JSLinux (bellard.org/jslinux) | 브라우저에서 바로 명령어 연습 |

## 기록 형식

하루 한 번, 아래 4줄만 적습니다. 길게 쓰지 않는 것이 규칙입니다.

```markdown
## YYYY-MM-DD

**오늘 배운 명령어 3줄**
1. `ls -al` — 숨김 파일까지 권한·소유자와 함께 보기
2. `chmod 644 file` — 소유자 rw / 그룹·기타 r 로 권한 변경
3. `ps aux | grep nginx` — 실행 중인 프로세스 중 nginx 찾기

**막힌 거 1줄**
- `chmod +x` 를 했는데도 실행이 안 됨 → 스크립트 첫 줄 shebang 확인 필요
```

## 명령어 메모 (누적)

| 명령 | 하는 일 | 자주 쓰는 형태 |
|---|---|---|
| `pwd` | 현재 경로 | `pwd` |
| `ls` | 목록 보기 | `ls -al`, `ls -lh` |
| `cd` | 이동 | `cd /var/log` |
| `cp` / `mv` / `rm` | 복사 / 이동 / 삭제 | `cp -r dir1 dir2` |
| `cat` / `less` | 파일 내용 보기 | `less /var/log/syslog` |
| `chmod` / `chown` | 권한 / 소유자 변경 | `chmod 644 f`, `chown ubuntu:f f` |
| `ps` / `top` | 프로세스 확인 | `ps aux \| grep java` |
| `ss` | 열려 있는 포트 확인 | `ss -tulnp` |
| `df` / `du` | 디스크 / 폴더 용량 | `df -h`, `du -sh *` |
| `journalctl` | 시스템 로그 조회 | `journalctl -u nginx -f` |
| `tail` | 로그 실시간 추적 | `tail -f access.log` |
| `systemctl` | 서비스 관리 | `systemctl status nginx` |

> ⚠️ `rm -rf` 는 되돌릴 수 없습니다. 경로를 두 번 확인하는 습관부터.

## 일지

<!-- 아래에 날짜별로 기록을 추가합니다. -->

_아직 기록 없음 (학습 시작 후 추가)_
