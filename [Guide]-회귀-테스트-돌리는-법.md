PR 올리기 전에 "원래 통과하던 테스트가 내 변경 때문에 깨졌는지"를 확인하는 방법.
도구: scripts/test-status.sh

# 왜 하나
- 테스트를 하나 고치려고 공용 함수(vm_do_claim_page, check_address 등)를 바꾸면, 상관없어 보이던 다른 테스트가 깨질 수 있음
- make check는 "몇 개 실패"만 알려 줌. 그중 원래부터 실패하던 것(아직 안 만든 fork, mmap 등)과 내가 새로 깨뜨린 것이 섞여 있어서 구분이 안 됨
- --diff는 "main에서는 통과했는데 지금 실패하는 것"만 골라 줌 → 내가 깨뜨린 것만 보임
- 예: check_address를 SPT 기준으로 바꿨을 때 read/write 테스트가 그대로 통과하는지 이걸로 확인함

# 언제 하나
- PR 올리기 직전
- main을 받아서(pull) 내 브랜치에 합친 직후
- 공용 함수(vm.c, syscall.c, process.c 등)를 고친 직후

# 0. 준비
스크립트는 저장소 맨 위 scripts/ 폴더에 있음. 모든 명령은 pintos/vm/build 에서 실행함.

    cd /workspaces/w08-pintos-vm-team/pintos/vm/build
    pwd        → .../pintos/vm/build 가 나와야 함

scripts/ 폴더가 없으면 main을 받거나(git pull team main), 도구 브랜치에서 가져옴

    git fetch team eungi/debug-tools
    git checkout team/eungi/debug-tools -- scripts/

# 1. 기준 만들기 (main 결과)
main에서 한 번 돌려서 "통과하던 목록"을 저장함

    git switch main
    git pull team main
    cd pintos/vm/build
    make clean
    cd .. && make && cd build
    make check
    ../../../scripts/test-status.sh --save main.txt

- main.txt에는 PASS한 테스트 이름만 한 줄씩 저장됨
- main이 바뀌면(다른 PR 머지) 다시 만듦

# 2. 내 브랜치 돌리기

    git switch 내-브랜치
    cd pintos/vm/build
    make clean
    cd .. && make && cd build
    make check

make clean을 하면 결과 파일도 지워짐. main.txt는 지워지지 않음

# 3. 비교

    ../../../scripts/test-status.sh --diff main.txt

출력 예시

    == 회귀 (기준에서 PASS → 지금 FAIL)
      없음
    == 새로 통과 (기준에 없음 → 지금 PASS)
      tests/vm/lazy-anon
      tests/vm/pt-write-code2

- 회귀: 원래 통과했는데 지금 실패 → 내 변경을 의심할 것. dbg-test.sh로 그 테스트만 다시 봄
- 새로 통과: 이번 작업으로 고친 테스트
- 회귀가 있으면 스크립트가 exit 1로 끝남

# PR에 적을 것
테스트 칸에 --diff 결과 한 줄만 적으면 됨

    - main 대비 회귀: 없음 (test-status.sh --diff)

# 4. 회귀가 나오면: 그 테스트만 자세히 보기

    ../../../scripts/dbg-test.sh tests/vm/lazy-anon

- 기대(.ck) / 실제 출력 / 차이를 한 화면에 보여 줌
- 값을 확인하고 싶으면 코드에 [dbg]로 시작하는 printf를 넣고 다시 실행
  예: printf ("[dbg] fault addr=%p write=%d\n", addr, write);
- [dbg] 줄은 테스트 출력과 순서대로 섞여서 나옴
- 다 보면 지우기: ../../../scripts/dbg-test.sh --check  ("없음"이 나와야 함)

printf 없이 보고 싶으면 (gdb 필요: sudo apt-get install -y gdb)

    ../../../scripts/gdb-trace.sh tests/vm/lazy-anon

- fault 핸들러, claim, 시스템 콜 등의 호출과 인자를 자동으로 찍음
- 추적할 함수는 scripts/trace/vm.gdb에 한 줄씩 추가

실제 사용 예: [실제 사용 예: [Troubleshooting] TS-001 pt-write-code2](https://github.com/donghwanoh97/w09-10-pintos-vm-team/wiki/%5BTS%5D-001-pt-write-code2 )


# 자주 나는 문제

**"test-status.sh: No such file or directory"**
- 원인: build 폴더가 아닌 곳에서 실행함
- 해결: cd pintos/vm/build 후 다시

**"No rule to make target 'clean'"**
- 원인: build 폴더가 아님
- 해결: 위와 같음

**"N of 141 tests failed." 다음 줄에 "Error 1"**
- 원인: 빌드 에러 아님. 실패 테스트가 있으면 make check가 일부러 냄
- 해결: 무시하고 3번(비교)으로

**회귀에 alarm-simultaneous 같은 타이머 테스트가 가끔 나옴**
- 원인: 타이밍에 따라 가끔 실패함
- 해결: 그 테스트만 다시 돌림

      rm -f tests/threads/alarm-simultaneous.result
      make tests/threads/alarm-simultaneous.result

**결과가 예전 그대로임**
- 원인: 결과 파일이 남아 있어서 다시 안 돌림
- 해결: make clean 후 다시
