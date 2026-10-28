PR 올리기 전에 "원래 통과하던 테스트가 내 변경 때문에 깨졌는지"를 확인하는 방법. 도구: scripts/test-status.sh

언제 하나
PR 올리기 직전
main을 받아서(pull) 내 브랜치에 합친 직후
공용 함수(vm.c, syscall.c, process.c 등)를 고친 직후
0. 준비

스크립트는 저장소 맨 위 scripts/ 폴더에 있음. 모든 명령은 pintos/vm/build 에서 실행함.

cd /workspaces/w08-pintos-vm-team/pintos/vm/build
pwd        → .../pintos/vm/build 가 나와야 함

scripts/ 폴더가 없으면 main을 받거나(git pull team main), 도구 브랜치에서 가져옴

git fetch team eungi/debug-tools
git checkout team/eungi/debug-tools -- scripts/
1. 기준 만들기 (main 결과)

main에서 한 번 돌려서 "통과하던 목록"을 저장함

git switch main
git pull team main
cd pintos/vm/build
make clean
cd .. && make && cd build
make check
../../../scripts/test-status.sh --save main.txt
main.txt에는 PASS한 테스트 이름만 한 줄씩 저장됨
main이 바뀌면(다른 PR 머지) 다시 만듦
2. 내 브랜치 돌리기
git switch 내-브랜치
cd pintos/vm/build
make clean
cd .. && make && cd build
make check

make clean을 하면 결과 파일도 지워짐. main.txt는 지워지지 않음

3. 비교
../../../scripts/test-status.sh --diff main.txt

출력 예시

== 회귀 (기준에서 PASS → 지금 FAIL)
  없음
== 새로 통과 (기준에 없음 → 지금 PASS)
  tests/vm/lazy-anon
  tests/vm/pt-write-code2
회귀: 원래 통과했는데 지금 실패 → 내 변경을 의심할 것. dbg-test.sh로 그 테스트만 다시 봄
새로 통과: 이번 작업으로 고친 테스트
회귀가 있으면 스크립트가 exit 1로 끝남