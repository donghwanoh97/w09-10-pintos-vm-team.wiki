상태: 원인 파악 (해결 코드 반영 전)
테스트: tests/vm/pt-write-code2
이슈: #77   담당: @onekindalpha   해결 PR: (반영 후 기입)
상세 기록: https://app.notion.com/p/szloveleesz/4074d1a35702807c81e5faa626abeeeb

## 증상
read(handle, (void *) test_main, 1) 후에도 프로세스가 살아남음

    - pt-write-code2: exit(-1)
    + (pt-write-code2) survived reading data into code segment: FAILED
    + pt-write-code2: exit(1)

## 원인
코드 페이지는 읽기 전용으로 매핑되지만, CR0_WP가 꺼져 있어서 커널(ring 0)의 쓰기는 하드웨어가 막지 않음.
그래서 page fault가 나지 않고, fault 핸들러의 writable 검사까지 갈 기회가 없음.
시스템 콜 입구(check_buffer)는 주소가 SPT에 있는지만 보고 쓰기 가능 여부는 보지 않았음.

## 근거
- [로그] dbg-test.sh 결과

      [dbg] fault addr=0x400bed user=1 write=0 not_present=1    ← 코드 페이지 claim (읽기 전용)
      (pt-write-code2) open "sample.txt"
      [dbg] read buf=0x400000 page=0x8004243198 writable=0      ← read 버퍼 = 코드 페이지
      (pt-write-code2) survived reading data into code segment: FAILED

  read와 survived 사이에 fault 줄이 없음 → 커널 쓰기가 막히지 않음
- [코드] threads/start.S: CR0에 PE, PG만 켬. CR0_WP는 threads/loader.S에 정의만 있음
- [코드] readelf -lW tests/vm/pt-write-code2: 코드 세그먼트 권한 R E → load_segment가 writable=false로 예약

## 해결
1. 디버그 로그로 버퍼 페이지의 writable 값을 찍어서, 읽기 전용(writable=0)인데도 커널 쓰기가 통과하는 걸 확인함
2. userprog/syscall.c의 SYS_READ에서 check_buffer 바로 아래에, 버퍼 주소로 SPT에서 page를 찾아 writable이 false면 sys_exit(-1) 하는 검사를 넣음

       check_buffer(buffer, size);
       #ifdef VM
       struct page *bp = spt_find_page (&thread_current ()->spt, buffer);
       if (bp != NULL && !bp->writable)
           sys_exit(-1);
       #endif

   - check_buffer 뒤에 둔 이유: 주소가 NULL이거나 커널 영역이면 check_buffer가 먼저 걸러 줌
   - fd 0(키보드) 분기보다 앞에 둬서 키보드 입력 경로도 같이 막힘
   - #ifdef VM: SPT는 VM 빌드에만 있어서 userprog 빌드가 깨지지 않게 함
3. 확인용 디버그 출력을 지우고(dbg-test.sh --check) 다시 실행 → pt-write-code2 PASS
4. 남은 점: 지금은 버퍼의 첫 페이지만 확인함. 여러 페이지에 걸친 버퍼는 페이지마다 확인하도록 확장 예정 (PR #159 남은 작업)
<img width="300" height="31" alt="스크린샷 2026-10-29 오전 4 04 19" src="https://github.com/user-attachments/assets/2d756845-92cc-45b6-834f-794db988cf04" />

## 배운 것
- 사용자 모드 쓰기(pt-write-code)는 하드웨어가 막지만, 커널 모드 쓰기는 막지 않음 → 커널이 대신 쓰는 경로는 소프트웨어로 검사해야 함
- "주소가 유효한가"와 "쓸 수 있는가"는 다른 검사