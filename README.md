# 현대큐비클 도구모음 — 자동 업데이트 배포용

도구모음.exe 가 `download/latest.json` 을 읽어 새 판이 있으면 팝업으로 알리고 [지금 업데이트]로 바뀝니다.

## 새 판 올리는 법
1. 새 exe 를 `download/HDCtools_v1.3.0.exe` 처럼 판 번호를 붙여 넣기 (영문 이름만)
2. `download/latest.json` 의 version · file · size · sha256 · notes 고치기
3. main 에 올리면 끝 (각 PC는 켤 때 확인)

이 저장소는 공개입니다. 회사 자료·비공개 도구(시뮬레이터·원가 등)는 넣지 마세요 — 그런 도구는 비공개 저장소 + Cloudflare Access 로 둡니다.
