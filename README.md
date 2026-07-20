# 루미엘라 Vercel 대시보드

## 현재 상태
- 이 폴더는 Vercel 배포용으로 정리된 정적 웹 대시보드입니다.
- 원본 ZIP: Obsidian `02_Work/루미엘라/루미엘라_웹용_실시간_대시보드.zip`
- 진입 파일: `index.html`
- Vercel 설정: `vercel.json`

## 로컬 확인
```bash
cd /Users/younjisuk/lumiela-vercel-dashboard
python3 -m http.server 4173
# 브라우저: http://localhost:4173
```

## Vercel 연결/배포
Vercel 로그인 후 아래 명령을 실행합니다.

```bash
cd /Users/younjisuk/lumiela-vercel-dashboard
npx vercel login
npx vercel --prod
```

처음 연결 질문 권장 답변:
- Set up and deploy? `Y`
- Which scope? 폐하 Vercel 계정 선택
- Link to existing project? 기존 프로젝트가 없으면 `N`
- Project name: `lumiela-dashboard` 또는 `lumiela-control-tower`
- Directory: `./`
- Build command: 비워두기 또는 None
- Output directory: `./`

## Google Sheet 실시간 연결
`index.html` 안의 아래 영역에 각 Google Sheet 탭 CSV 게시 URL을 입력합니다.

```js
const CONFIG = {
  refreshSeconds: 60,
  csvUrls: {
    '01_Master': '',
    '02_Legal': '',
    '03_Product': '',
    '04_Vendors': '',
    '05_Budget': '',
    '06_Marketing': '',
    '07_Decisions': ''
  }
};
```

## 보안
공개 대시보드에는 주민번호, 계좌번호, 인감증명서, 계약서 원본 링크, 상세 견적서 원본 등 민감정보를 넣지 마세요.
