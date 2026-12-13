# Nyabia

**sftblw's AI-generated slop products**

[Nyabia 홈페이지](https://nyabia.github.io/)의 정적 소스입니다.
브랜드 소개와 공개 제품을 안내합니다. 기능·다운로드·버전 정보는
[NyatiDraw](https://nyabia.github.io/nyatidraw/)와
[NyatiLake](https://nyabia.github.io/nyatilake/)의 제품 페이지에서 관리합니다.

## 편집과 확인

- `index.html`: 공개 문구와 제품 링크
- `styles.css`: 반응형 레이아웃, 모션 감소·키보드 포커스 지원
- `assets/`: 브랜드 심벌과 제품 캡처
- `artwork/share-card.html`: 링크 공유 이미지의 편집 가능한 원본
- `.github/workflows/pages.yml`: main push → GitHub Pages 배포

빌드 도구와 런타임 JavaScript, 외부 폰트, 분석 스크립트는 사용하지 않습니다.
로컬 미리보기는 저장소에서 `python -m http.server 8772 --bind 127.0.0.1`을 실행합니다.
변경 후 PC·모바일 화면, 키보드 탐색, 외부 링크와 실제 Pages 배포를 확인합니다.
화면 배치만 검사하는 자동 테스트 모음은 두지 않습니다.

새 제품은 `index.html`의 `.catalog`에 `article.product`를 추가하고,
제품 바로가기에서 새 `id`로 연결합니다. 아이콘과 화면 이미지는 `assets/`에
넣고 배포 워크플로의 공개 파일 목록에 추가합니다. 열 수는 화면 폭에 맞춰 바뀝니다.

`assets/nyatidraw-editor.png`는 웹 실험판에서 샘플 PNG를 연 실제 캡처입니다.
`assets/sample-study.svg`는 기존 NyatiDraw 소개용 벡터 그림을 바탕으로 만든
샘플 원본으로, 캡처의 그림을 앱에서 직접 그렸다고 주장하지 않습니다.
`assets/nyatilake.svg`와 `assets/nyatilake-timeline.webp`는 NyatiLake 제품
페이지의 아이콘과 예시 계정으로 구성한 타임라인입니다.
개인 그림·계정 정보·로컬 경로가 있는 화면은 사용하지 않습니다.

Nyabia의 심벌은 고양이 코끝에 앉은 나비입니다. `assets/mark.svg`를 원본으로
사용하며 `assets/mark.png`는 512px 내보내기입니다. 공유 이미지는
`artwork/share-card.html`의 `main` 요소를 1200×630px로 캡처한
`assets/share-card.png`입니다. 두 PNG 모두 원본을 브라우저로 렌더링해 갱신합니다.

## AI 사용

코드, 문구와 샘플 벡터는 생성형 AI의 도움을 받아 작성했습니다.
NyatiDraw의 이미지 생성 기능을 소개하는 페이지가 아닙니다.
