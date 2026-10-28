<head></head><p dir="ltr" style="caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">테스트가 실패했고 원인 파악에 시간이 걸린 문제를 Report로 남기는 곳. 짧게 끝나는 건 테스트 이슈 댓글(3줄)로만 남기고, 여기에는 올리지 않음.</p><h1 dir="ltr" style="caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">쓰는 법</h1><ol dir="ltr" style="caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><li>테스트 이슈에 담당자(Assignees)를 지정함 → Report의 "담당"</li><li>해결하면 [Troubleshooting] TS-번호 페이지를 아래 템플릿으로 만듦</li><li>이 목록 표에 한 줄 추가</li><li>테스트 이슈에 Report 링크를 댓글로 남기고, 해결 PR에서 Closes #이슈번호</li></ol><p dir="ltr" style="caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">번호는 TS-001부터 순서대로. 제목은 "TS-번호 테스트 이름: 증상 한 줄"</p><h1 dir="ltr" style="caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">목록</h1><div dir="ltr" style="caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">
번호 | 테스트 | 이슈 | 담당 | 상태 | 해결 PR | 단계
-- | -- | -- | -- | -- | -- | --
TS-001 | pt-write-code2 | #77 | @onekindalpha | 원인 파악 | (반영 후) | 10/28 lazy·stack·보호

</div><p dir="ltr" style="caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">상태: 조사 중 / 원인 파악 / 해결</p><h1 dir="ltr" style="caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">Report 템플릿</h1><div role="group" aria-label="Code" tabindex="0" dir="ltr" style="caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><div><div></div></div><div><pre style="color: rgb(234, 236, 240); background: none; font-family: var(--font-mono);"><code style="color: rgb(234, 236, 240); background: none; font-family: var(--font-mono); white-space: pre-wrap;">상태: 조사 중 / 원인 파악 / 해결
테스트: tests/...
이슈: #번호   담당: @아이디   해결 PR: #번호
상세 기록: (Notion 등 개인 기록 링크)

## 증상
(dbg-test.sh "차이" 칸 그대로)

## 원인
(한두 문장)

## 근거
- [로그] (dbg-test.sh 출력, [dbg] 줄)
- [코드] (파일, 함수, 줄)
- [문서] (KAIST 문서 인용)

## 해결
(무엇을 어디에 바꿨나. 관련 위키 규칙이 있으면 번호)

## 배운 것
(다른 테스트에도 적용되는 점 한두 줄)</code></pre></div></div>