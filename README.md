# 웹 기반 X-ray 뷰어 및 병변 어노테이션 툴

순수 HTML5 / CSS3 / Vanilla JavaScript / Canvas 2D API로 만든 의료 영상 뷰어입니다. 외부 라이브러리와 서버 없이 동작하며, 판독 기록은 브라우저 `localStorage`에 저장됩니다.

## 실행

- 로컬: `index.html`을 브라우저에서 바로 열거나, 폴더에서 `python -m http.server 8000` 실행 후 http://localhost:8000 접속
- 배포: https://youjin1101.github.io/viewer/ (저장소 **Settings → Pages → Branch: `main` / `(root)`**)

## 구조

```
index.html              시맨틱 HTML5 마크업
static/css/style.css    고대비(WCAG 2.1 AA) 스타일
static/js/sampleXray.js 가상 흉부 X-ray Canvas 생성기
static/js/canvasViewer.js 픽셀 필터, Zoom/Pan, 측정 자/병변 박스 드로잉
static/js/storage.js    localStorage 기반 판독 기록 저장소 (검증 포함)
static/js/main.js       앱 상태, 모달/포커스 관리, 키보드 단축키
```

## 참고

- 판독 기록은 사용 중인 브라우저에만 저장되며, 영상 파일은 저장하지 않고 정규화 좌표(0~1)만 저장합니다.
- 샘플 X-ray는 프로그래밍으로 생성한 가상 영상이며 실제 진단에 사용할 수 없습니다.
