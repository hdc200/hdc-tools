# 현대큐비클 도구모음 — 자동 업데이트 배포용

모든 배포 파일은 `hdc-tools/` 폴더 안에 있습니다.

도구모음.exe 가 `hdc-tools/download/latest.json` 을 읽어 새 판이 있으면 팝업으로 알리고 [지금 업데이트]로 바뀝니다.

## 새 판 올리는 법
1. 새 exe 를 `hdc-tools/download/HDCtools_v1.6.0.exe` 처럼 판 번호를 붙여 넣기 (영문 이름만)
2. `hdc-tools/download/latest.json` 의 version · file · size · sha256 · notes 고치기
3. main 에 올리면 끝 (각 PC는 켤 때 확인)

## 옛 경로(`download/`) — 전환 기간 동안 유지
v1.5.1 이하가 깔린 PC는 아직 옛 주소 `download/latest.json` 을 읽습니다.
새 경로를 읽는 판이 나오면 그 판을 **양쪽**(`download/` 와 `hdc-tools/download/`)에 올려 주세요.
모든 PC가 그 판으로 올라간 뒤에 루트의 `download/` 폴더를 지우면 됩니다.

이 저장소는 공개입니다. 회사 자료·비공개 도구(시뮬레이터·원가 등)는 넣지 마세요 — 그런 도구는 비공개 저장소 + Cloudflare Access 로 둡니다.
