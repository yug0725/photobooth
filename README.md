# TAG ONE · White Christmas Photobooth

태그원(청주 성안길) 화이트 크리스마스 패키지에 넣는 종이 코스터 뒷면 QR로 여는 웹 포토부스입니다.
앱 설치나 로그인 없이 브라우저에서 바로 열립니다.

**https://yug0725.github.io/photobooth/**

## 쓰는 법

1. `📸 카메라로 찍기` 또는 `🖼️ 앨범에서 1장`으로 사진을 넣습니다.
   - 기본 화면은 **크리스마스 폴라로이드 1컷** — 사진 1장이면 바로 완성됩니다.
   - `세로 1×4 스트립`, `2×2 포토카드`로 바꾸면 4장을 넣고 썸네일 칸을 눌러 한 컷씩 바꿀 수 있습니다.
2. 폴라로이드 프레임 4종 중 하나를 고릅니다.
   - 🤍 오트밀 리본 · 🌿 포레스트 레이스 · 🍒 버건디 홀리 · ❄️ 화이트 스노우
   - 4컷 레이아웃에서는 퍼 프레임(앙고라 스노우 퍼 / 산타 화이트 퍼 / 크림 퍼 & 실버)을 고릅니다.
3. 하단 날짜(자동 입력, 변경 가능)와 한 줄 메모(기본 `merry christmas`, 픽셀 폰트)를 넣습니다.
4. `💾 저장하기` — 아이폰·안드로이드는 공유 창이 열리고 ‘이미지 저장’을 고르면 사진 앱에 저장됩니다.
   저장이 막히는 인앱 브라우저(인스타그램 등)에서는 `이미지 새 창에서 열기`를 눌러 사진을 길게 눌러 저장합니다.

- 폴라로이드 저장 해상도: 1080×1320 (`tagone-christmas-polaroid.png`)
- 4컷 저장 해상도: 900×2160 또는 1200×1620 (`kwonsebi-white-christmas-4cut.png`)

## 구조

- `index.html` — 페이지 전체(HTML/CSS/JS 한 파일). 사진은 서버로 전송되지 않고 브라우저 안에서만 합성됩니다.
- 폰트: Google Fonts(Pinyon Script · Cormorant Garamond · Silkscreen · Press Start 2P)와 Galmuri11(jsDelivr CDN).
  폰트가 로드되면 `document.fonts`로 감지해 캔버스를 한 번 더 그립니다.
- 외부 라이브러리 없음. GitHub Pages(브랜치 `gh-pages`, 루트)로 배포됩니다.

## 배포

- GitHub Pages 소스 브랜치는 **`gh-pages`** 입니다. `main`을 수정한 뒤에는 `git push origin main:gh-pages` 로 두 브랜치를 함께 맞춰야 사이트에 반영됩니다.
- 푸시 후 30초~1분 안에 https://yug0725.github.io/photobooth/ 에 반영됩니다.

## 참고

- QR 이미지: `yug0725.github.io/photobooth/` (오류 복원 등급 H)
- 인쇄용 시안은 권세비의 컨셉상점 작업 폴더에 있습니다.
