# W01 — Ubuntu 터미널과 shell

## 1. 이번 주 개념

**터미널 에뮬레이터 (terminal emulator)**
1) 정의 — 과거 시리얼 케이블로 호스트에 붙던 물리 터미널(VT100 등)을 GUI 환경에서 소프트웨어로 모사하는 프로그램. (예: GNOME Terminal, tmux 의 pane)
2) 설계 배경 — Unix 초기에는 텍스트 입출력 장치가 별도 하드웨어였다. GUI 시대로 넘어오면서도 그 위에서 동작하던 모든 도구의 입출력 규약(ANSI escape sequence, VT100 control code)을 보존해야 했기에, 윈도우 한 칸을 가짜 터미널처럼 쓰는 계층을 분리했다.
3) 동작 방식 — 커널이 제공하는 `pty(7)` (pseudo-terminal) 한 쌍(master/slave)을 연다. 사용자의 키 입력은 master 로 들어가 slave 로 흘러가고, slave 에 stdin 이 연결된 shell 이 그것을 읽는다. shell 의 stdout/stderr 는 같은 slave 로 출력되어 master 로 빠져나오고, GUI 프로그램이 그 바이트열을 글리프로 그린다.

**shell**
1) 정의 — 사용자가 입력한 명령 문자열을 토큰화·해석하고, 그 결과를 자식 프로세스 실행 또는 builtin 동작으로 옮기는 명령 인터프리터.
2) 설계 배경 — `fork(2)` / `execve(2)` / `wait(2)` 같은 시스템콜을 매번 직접 호출하는 것은 비효율적이라, 짧은 문법으로 프로세스 생성·파이프 연결·리다이렉션을 표현할 수 있는 사용자 공간 계층이 필요했다. 또 커널과 분리된 일반 프로그램이라 교체 가능해야 했다.
3) 동작 방식 — REPL 구조. ① 프롬프트 출력 → 한 줄 read. ② 파싱 후 builtin 여부 판별. ③ 외부 명령이면 `fork()` 로 자식을 만든 뒤 자식이 `execve()` 로 바이너리를 적재. 부모는 `wait()` 로 종료를 기다리고 exit code 를 `$?` 에 저장. ④ 다시 ①로.

**bash (Bourne-Again Shell)**
1) 정의 — GNU 프로젝트의 POSIX 호환 shell. Ubuntu 24.04 의 기본 로그인 shell.
2) 설계 배경 — 기존 `sh` (Bourne shell) 스크립트 호환성을 유지하면서 히스토리, alias, programmable tab completion 같은 인터랙티브 편의 기능을 더하기 위해 만들어졌다.
3) 동작 방식 — 스크립트 모드(비대화)와 인터랙티브 모드를 구분한다. 인터랙티브 모드에서는 GNU readline 라이브러리가 행 편집·히스토리·tab 완성을 담당하고, 스크립트 모드에서는 그 계층 없이 토큰 스트림을 순서대로 실행한다.

## 2. 이번 주 미션

`~/SNUBAC_2/week01/hello.txt` 파일을 만든다. 이 파일에는 본인의 로그인 shell 경로, 현재 shell 프로세스의 PID, 그리고 `type cd` 와 `type ls` 의 출력이 왜 다른지(builtin vs 외부 명령)를 한 줄로 설명한 메모가 들어가야 한다.

## 3. CLI 실습

```bash
# 현재 로그인 shell 의 경로 (보통 /bin/bash)
echo $SHELL

# 지금 켜져 있는 shell 프로세스의 PID 와 실행 파일
ps -p $$

# /bin/bash 가 어떤 형식의 파일인지 확인 (ELF 64-bit 실행 파일이어야 함)
file /bin/bash

# cd 는 shell 내부 명령(builtin) 이라 외부 바이너리가 없다
type cd

# ls 는 별도 바이너리. 실제 경로(/usr/bin/ls)가 출력된다
type ls

# 이번 주 작업 디렉터리 생성 및 이동
mkdir -p ~/SNUBAC_2/week01 && cd ~/SNUBAC_2/week01

# 표준 출력 리다이렉션으로 결과물 파일 작성
echo "shell=$SHELL pid=$$ note=cd는 builtin, ls는 외부 바이너리" > hello.txt

# 작성 결과 확인
cat hello.txt

# (복구 예시) 잘못 만든 파일을 지우려면 — 제출본인 hello.txt 에는 쓰지 말 것
# rm <지울_파일명>
```

## 4. Claude Code 프롬프트 3종

**개념 이해용** — TOP-LEFT 또는 BOTTOM-LEFT 의 Claude Code pane 에 붙여넣는다.
```
Ubuntu 24.04 환경에서 터미널 에뮬레이터, shell, bash 의 역할 차이를
pty(7) (pseudo-terminal) 와 fork(2) / execve(2) 시스템콜 관점에서
설명해주세요. 사용자가 키를 한 번 누르고 그 글자가 화면에 나타나기까지
거치는 경로(키 입력 → 커널 → PTY master → PTY slave → shell → stdout
→ PTY master → 터미널 에뮬레이터 → 화면)를 단계별로 보여주세요.
```

**에러 해결용**
```
bash 에서 명령을 입력했더니 `bash: foo: command not found` 가 떴습니다.
shell 이 외부 명령을 찾을 때 사용하는 절차(PATH 환경변수, hash table,
$PATH 검색 순서)를 설명하고, 이 에러가 발생하는 가능한 원인 3가지와
각 원인을 진단할 수 있는 명령(`echo $PATH`, `which`, `hash -r` 등)을
알려주세요.
```

**결과물 초안용**
```
~/SNUBAC_2/week01/hello.txt 의 초안을 만들어주세요. 다음 3가지가
한 파일에 들어가야 합니다:
  1) 내가 쓰는 shell 의 경로 ($SHELL 값)
  2) 현재 shell 프로세스의 PID
  3) `type cd` 와 `type ls` 출력의 차이를 한 문장으로 설명
각 항목은 `# ` 으로 시작하는 주석 라인으로 구분해주세요.
실제 값은 placeholder (<...>) 로 두고, 값을 채워넣는 명령도
주석으로 같이 적어주세요.
```

## 5. Codex 팁

이번 주 실습에는 `>` (덮어쓰기 redirection) 와 `rm` 이 등장한다. TOP-RIGHT 의 Codex 에게 *"이 명령 시퀀스를 `~` 또는 `~/SNUBAC_2/week01` 에서 실행했을 때 의도하지 않은 파일을 덮어쓰거나 지울 가능성이 있는가?"* 를 물어 안전성을 검증시킨다. Codex 는 `>` 가 기존 파일을 무조건 truncate 하는 점, `rm` 이 휴지통을 거치지 않는 점을 지적해 줄 것이다.

## 6. git commit 가이드

```bash
# SNUBAC_2 저장소 루트로 이동
cd ~/SNUBAC_2

# 이번 주 작업 디렉터리 생성 (이미 있으면 무시)
mkdir -p week01

# 이번 주 작업 디렉터리로 이동
cd week01

# 결과물 hello.txt 는 이미 만들어져 있다고 가정
# (없으면 § 3 CLI 실습의 echo 명령으로 생성)

# 변경 사항 stage
git add .

# 회차·주제를 명시한 커밋 메시지
git commit -m "W01: Ubuntu 터미널과 shell"

# 원격 main 브랜치로 push
git push origin main
```

## 7. Confluence 학습 기록 템플릿

```markdown
### W01 — Ubuntu 터미널과 shell  (YYYY-MM-DD)

- **이해된 것**
  - 
  - 

- **이해 안 된 것 / 더 파볼 것**
  - 
  - 

- **커밋 여부**: SNUBAC_2 에 커밋함 (예 / 아니오)
  - 커밋 해시: `<git rev-parse --short HEAD 결과>`
  - 파일: `week01/hello.txt`
```

## 8. 개인 리뷰 체크리스트

- [ ] `echo $SHELL` 의 출력값이 `/etc/passwd` 에서 본인 사용자 줄의 마지막 필드와 일치하는지 직접 확인했다.
- [ ] `type cd` 와 `type ls` 의 출력이 왜 한쪽은 `builtin`, 다른 한쪽은 절대 경로로 갈리는지 fork/execve 관점에서 한 문장으로 설명할 수 있다.
- [ ] PTY 가 master/slave 한 쌍으로 설계된 이유(단일 fd 가 아닌 이유)를, 터미널 에뮬레이터와 shell 이 각각 어느 쪽에 붙는지 짚어가며 한 문장으로 설명할 수 있다.
