
<img width="2000" height="1117" alt="image" src="https://github.com/user-attachments/assets/8a8712dc-3095-482d-9101-906970c784a9" />

상태: 제안 (10/28 리뷰에서 합의 예정)

**1. [실패 처리 기준]**

실패가 생기면 "누구 때문에 생겼나"로 처리를 정한다.

1. 사용자가 잘못한 경우 (잘못된 주소, 읽기 전용에 쓰기 등)
→ 함수는 false/NULL만 돌려준다
→ 프로세스 종료(exit(-1))는 page_fault, 시스템 콜 같은 입구에서만 한다
→ 이런 경우에 ASSERT를 쓰면 사용자가 OS를 죽일 수 있으니 쓰지 않는다
(예: spt_find_page의 ASSERT(va) → NULL 접근 테스트에서 커널 패닉)
2. 우리 코드에 버그가 있는 경우 (절대 일어나면 안 되는 상태)
→ ASSERT로 검사한다
3. 버그는 아닌데 더 진행할 방법이 없는 경우 (커널 메모리 부족)
→ PANIC("이유")로 멈춘다 (예: hash_init 실패, struct frame malloc 실패)
4. 버그는 아니고 다른 방법이 있는 경우 (user pool 가득 참 → 나중에 swap으로 해결)
→ false/NULL을 돌려준다

ASSERT와 PANIC은 둘 다 커널을 멈추지만,
로그를 볼 때 "버그"인지 "자원 부족"인지 구분하려고 나눠 쓴다.

**2. [함수 안에서 부른 함수가 실패했을 때]**

1. 결과를 꼭 확인한다
    - bool이나 포인터를 돌려주는 함수는 결과를 무시하지 않는다
    - 예: spt_insert_page, pml4_set_page, swap_in, hash_init
2. 내가 받은 것만, 받은 순서의 반대로 되돌린다
    - 부른 함수 안에서 받은 자원은 그 함수가 정리한다 (나는 내가 받은 것만)
    - 예: vm_do_claim_page
    받은 순서: frame 받기 → 매핑 → 연결 → 내용 채우기
    swap_in 실패 시: 연결 끊기 → 매핑 지우기 → frame 반납 (반대 순서)
3. 정리한 다음 실패를 위로 그대로 돌려준다
    - 여기서 종료(exit)하지 않는다
    - 끝낼지 말지는 입구(page_fault, 시스템 콜)가 정한다
4. 여러 함수를 거쳐 전달되는 자원은 "누가 해제하는지"를 미리 정한다
    - 성공했을 때 해제하는 곳 하나, 실패했을 때 해제하는 곳 하나
    - 둘이면 double free, 없으면 누수
    - 예: lazy loading의 aux (load_segment가 malloc → lazy_load_segment가 사용 → 누가 free?)

## 관련 PR
- [#156 feat: SPT + Frame 구현](https://github.com/donghwanoh97/w09-10-pintos-vm-team/pull/156)
- (참고) #152, #154는 #156으로 통합되어 닫음

## 계기
- [#152 리뷰](https://github.com/donghwanoh97/w09-10-pintos-vm-team/pull/152): "하지만 이를 ASSERT로 커널 범위에서 검사하게 되면 어떻게 될까요?" → 규칙 1번
- [#152 리뷰](https://github.com/donghwanoh97/w09-10-pintos-vm-team/pull/152): "페이지 폴트가 발생한 경우에서 va는 페이지 정렬이 처리 된 주소 값일까요?" → spt_find_page 안에서 pg_round_down

## 관련 이슈
- [#149 SPT 설계 및 구현](https://github.com/donghwanoh97/w09-10-pintos-vm-team/issues/149)
- [#150 프레임 및 폴트 핸들러 설계 및 구현](https://github.com/donghwanoh97/w09-10-pintos-vm-team/issues/150)
- [#65 bad-read](https://github.com/donghwanoh97/w09-10-pintos-vm-team/issues/65): NULL 접근 테스트. spt_find_page의 ASSERT(va)가 있으면 커널 패닉이 날 것을 리뷰에서 발견하고 제거 → 규칙 1번(사용자 입력에 ASSERT 금지)의 계기
- [#74 pt-bad-addr](https://github.com/donghwanoh97/w09-10-pintos-vm-team/issues/74): 잘못된 주소 접근 시 false → page_fault에서 exit(-1)