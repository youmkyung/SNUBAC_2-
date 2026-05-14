# W01 — Ubuntu 터미널과 shell

**실습 일자:** 2026-05-12
**관련 뉴스레터:** `../../newsletter/W01-*`

## 미션 결과
`hello.txt`:
shell=/bin/bash pid=1137981 note=cd는 builtin, ls는 외부 바이너리

## 핵심 개념
- **3계층 구조**: 터미널 에뮬레이터 → pty(master/slave) → shell
- **cd는 builtin**: 부모 셸의 작업 디렉터리를 바꿔야 하므로 자식 프로세스로 분리하면 의미가 없음
- **ls는 외부 바이너리**: fork로 자식을 만들고 자식이 execve로 `/usr/bin/ls`를 적재. 부모 셸은 영향받지 않음

## 검증 결과
| 명령 | 결과 |
| --- | --- |
| `echo $SHELL` | `/bin/bash` |
| `getent passwd $USER` | 일치 확인 ✓ |
| `type cd` | shell builtin |
| `type ls` | aliased to `ls --color=auto` |
| `file /bin/bash` | ELF 64-bit 실행 파일 |

→ cd와 ls의 차이를 본인 환경에서 직접 확인 완료.


