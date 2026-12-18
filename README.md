# 아이노스 악보함

키별(A~G)로 분류한 아이노스 찬양 악보 440곡을 모아 보는 정적 웹페이지입니다.
GitHub Pages(`https://jtom-park.github.io/ainos-sheets/`)에서 바로 열 수 있도록 외부 파일·스프라이트 의존성 없이 `index.html` 하나로 동작합니다.

## 주요 기능

- **440곡 전체 목록** — 키 배지, 곡명, `수정본`·`부분` 태그
- **곡 클릭** → 해당 PDF의 공개 Google Drive 링크(`https://drive.google.com/file/d/{ID}/view`)를 새 탭으로 열기
- **상단 `구글 드라이브 폴더 열기`** → [악보 폴더](https://drive.google.com/drive/folders/13YXphwwCb7uj-gTIDcYOlOppRsjtrdvE)
- **필터** — 전체 보기 / `[수정]만` / `유튜브 있음`
- **검색** — 곡명 실시간 검색 (한/영, 대소문자 구분 없음)
- **키 탭** — 전체·A~G 각 키별 곡수 표시
- **레퍼런스 유튜브 URL** — 곡별로 추가·수정·삭제, 유튜브가 있으면 빨간 `유튜브` 재생 링크 표시
- **다크/라이트 모드** — `prefers-color-scheme` 자동 대응, 모바일·PC 반응형

## 레퍼런스 유튜브 URL

### 1) 모든 방문자에게 보이는 공용 링크 (저장소에 커밋)

`index.html`의 `PRELOADED_YT` 객체에 Google Drive 파일 ID를 키로 넣습니다.

```js
const PRELOADED_YT = {
  "1pgXTLMhvgqTKzsL3B-1F1rc5LDOOEDKO": "https://youtu.be/XXXXXXXXXXX",
};
```

파일 ID는 각 곡의 PDF 링크 `https://drive.google.com/file/d/{파일 ID}/view`에서 확인할 수 있습니다. 수정 후 `main` 브랜치에 커밋·푸시하면 GitHub Pages에 반영됩니다.

### 2) 이 브라우저에만 저장하는 개인 링크

곡 행의 `+ 유튜브` 버튼 → URL 입력 → 저장. `localStorage`의 `yt_{파일 ID}`에 저장되며, 같은 브라우저에서만 보입니다. 공용 링크가 있는 곡은 개인 링크가 우선하며, 삭제하면 그 브라우저에서는 링크가 숨겨집니다(공용 링크 자체는 저장소에 그대로 유지).
