하수악취 용어사전

구성
- index.html        : 검색 화면 (HTML, CSS, JavaScript 한 파일)
- data/words.json   : 물통합표준단어
- data/domains.json : 물통합표준도메인
- data/codes.json   : 물통합표준코드목록
- data/terms.json   : 물통합용어목록
- data/sewer.json   : 하수악취표준용어

실행 방법
index.html을 더블클릭해서 열면 브라우저 보안 때문에 data 폴더의 JSON을 읽지 못합니다.
아래처럼 간단한 웹서버로 열어 주세요.

  1) 압축을 푼 폴더에서 터미널(명령 프롬프트)을 엽니다.
  2) python -m http.server 8000
  3) 브라우저에서 http://localhost:8000 접속

사내 웹서버(Apache, Nginx, IIS 등)나 GitHub Pages에 폴더째 올려도 그대로 동작합니다.
