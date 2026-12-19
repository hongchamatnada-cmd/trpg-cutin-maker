# SESSION MOTION

코코포리아 세션용 텍스트 애니메이션 제작 도구입니다. 텍스트를 입력하고 기본 프리셋을 선택해 무한 반복 APNG 또는 Animated WebP로 내보낼 수 있습니다.

## 기능
- 텍스트 입력 및 여러 줄 문구
- Noto Sans KR / Noto Serif KR 등 글꼴, 크기, 굵기, 자간, 행간 설정
- 페이드 / 슬라이드 / 확대 / 타이핑 / 펄스 프리셋
- 글자색, 외곽선, 그림자 설정
- 투명 또는 단색 배경, 캔버스 크기, 정렬 설정
- APNG 풀컬러 / 256색 / 128색 / 64색 출력
- Animated WebP 품질 조절
- 모든 출력물 무한 반복
- 파일은 브라우저 안에서 생성되며 별도 업로드 서버를 사용하지 않습니다.

## GitHub Pages 배포
1. 저장소의 **Settings → Pages**를 엽니다.
2. **Build and deployment → Deploy from a branch**를 선택합니다.
3. Branch를 `main`, 폴더를 `/(root)`로 지정하고 저장합니다.
4. 배포가 끝나면 `https://hongchamatnada-cmd.github.io/trpg-cutin-maker/`에서 접속합니다.

## 사용 라이브러리
- APNG: [UPNG.js](https://github.com/photopea/UPNG.js)
- Animated WebP: [wasm-webp](https://www.npmjs.com/package/wasm-webp)
- 웹폰트: Google Fonts

최초 실행 시 CDN 라이브러리와 웹폰트를 불러오기 위해 인터넷 연결이 필요합니다.
