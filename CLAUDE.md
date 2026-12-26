# 반딧불 홈페이지 (www.littlelight.or.kr) — Claude 작업 안내

사용자는 비개발자다. 설명은 한국어로 쉽게. 업무시스템 웹앱(`jmk-beep/bandibul-hub`)과 같은 대화에서 함께 관리한다.

## 구조
- **화면(공개 사이트)**: 이 저장소 루트의 `index.html`·`app.js`·`style.css`(+ 직원 로그인 `staff.js`·`staff.css`). GitHub Pages(`CNAME` = www.littlelight.or.kr)로 서비스.
  데이터는 Apps Script 웹앱 exec 주소(`index.html`의 `window.BDB_EXEC_URL`)에서 `?action=…` JSON으로 받는다 (`app.js` `apiGet`).
- **서버(Apps Script)**: `apps-script/Code.gs` — 홈페이지 시트(「홈페이지(알림마당식)」, 업무허브 `CONFIG.HOME_FILE_ID`)에 붙은 프로젝트의 **보관용 사본**.
  탭: Announcements(공지사항·채용공고·식단표·활동계획) · Stories(반딧불이야기: 소소한일상·특별한날·나눔동행·배움·열린운영·소식지) · Calendar · Holidays · Newsletter · Gallery.
  공개 요청 `PUBLIC_ACTIONS_`(doGet `action`), 직원 글쓰기 `staffActions_`(doPost, Firebase 로그인 토큰 확인).
  캐시 1시간(`CACHE_KEY_*`). 시트를 직접 고치면 `clearAllCaches` 실행 또는 `?action=refreshStories`(반딧불이야기 목록만).
- `apps-script/CafeImport.gs`: 다음카페 글 → 소소한일상 옮기기 (편집기에서 실행만, 배포 불필요).
- Stories 줄: Date·CreatedAt은 진짜 날짜, Views는 숫자여야 목록에 보인다 (글자로 넣으면 안 보임). Content는 `<div>문단</div>` + `<img src="https://drive.google.com/thumbnail?id=…&amp;sz=w1200" class="content-resizable-img">`, 사진은 '링크가 있는 모든 사용자' 공유.

## 반영(배포) 흐름 — 업무허브와 다름
- **화면 파일**: `feature/…` 브랜치에 커밋·push → PR → **사용자가 GitHub에서 Merge** → 1~2분 뒤 사이트 반영 (브라우저에 옛 파일이 남으면 Ctrl+F5).
- **Code.gs**: 저장소에 넣어도 서버에 반영되지 않는다. 사용자가 Apps Script 편집기에 붙여 넣고 **배포 → 배포 관리 → ✏️ → 새 버전 → 배포**. 바뀐 부분만 정확히 어디에 넣을지 안내한다.
- 이 작업 환경에서는 www.littlelight.or.kr·script.google.com 접속이 막혀 있어 실제 사이트는 사용자가 확인한다.

## 업무허브와의 연결
- 업무허브 `동기화.gs`가 일정·휴일을 홈페이지 시트 Calendar 등에 쓴다.
- 업무허브 `사진.gs`(`STORY`)가 사진첩 앨범을 Stories 탭에 쓰고 `STORY.SITE_EXEC?action=refreshStories`를 부른다. 분류 이름은 양쪽이 같아야 한다.
- `app/`: 휴대폰 홈 화면 챗봇 「반디온」(아이콘 app/icon-*.png, 카카오톡 등 앱 안 브라우저와 안드로이드 삼성 인터넷은 크롬으로 다시 엶(크롬이 없으면 `?stay=1`로 그대로), 설치 안내, 고르기 칸은 칩(6개까지)·아래 목록, 파일 칸(type file, 카드에 여러 개: 사진은 줄여서 `file` 요청(칸 이름 field), read 칸의 첫 파일은 AI가 읽어 직접 안 고친 칸을 채움, 작은 그림·빼기), 입력줄 [+](그림 단추, 갤러리에서 여러 장)는 바로 보내지 않고 입력칸 위에 미리 보기(`PEND`, 빼기)를 띄우고, 어떤 업무인지 적어 [보내기]를 누르면 첫 장을 `photo` 요청(AI가 영수증·공문을 알아보고 카드를 띄움), 나머지는 그 카드의 사진 칸에 이어 올림(`box._add`), 마이크도 그림 단추)(www.littlelight.or.kr/app/). 업무허브 저장소 `chat/`의 챗봇 창구 exec 주소(`app/index.html` `BDB_CHAT_URL`)에 POST. 로그인·AI·저장은 업무허브 `앱.gs`.
- 오른쪽 도구모음 「업무시스템」 버튼 = 업무허브 웹앱 주소 (`app.js` `WORK_SYSTEM_URL`).
