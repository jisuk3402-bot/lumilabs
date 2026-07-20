# 루미엘라 실시간 웹 대시보드 배포 가이드

## 결론
가장 쉬운 운영 방식은 **Google Sheet = 팀원들이 수정하는 원본**, **웹 대시보드 = 자동으로 읽어서 보여주는 화면**입니다.

## 1단계. Google Sheet 만들기
1. Google Drive에서 새 Google Sheet 생성
2. 아래 CSV 7개를 각각 탭으로 가져오기
   - `01_Master.csv`
   - `02_Legal.csv`
   - `03_Product.csv`
   - `04_Vendors.csv`
   - `05_Budget.csv`
   - `06_Marketing.csv`
   - `07_Decisions.csv`
3. 탭 이름을 CSV 파일명과 동일하게 맞추기

## 2단계. 팀원 권한 설정
- 대표/부대표/운영자는 Google Sheet 편집자
- 외부 공유용 대시보드는 보기 전용
- 공개 대시보드에 민감정보 금지

## 3단계. Sheet를 웹 대시보드 데이터로 게시
1. Google Sheet에서 `파일` → `공유` → `웹에 게시`
2. 각 탭을 하나씩 선택
3. 형식은 `쉼표로 구분된 값(.csv)` 선택
4. 게시 후 생성된 CSV URL을 복사

## 4단계. index.html에 CSV URL 입력
`index.html`에서 아래 부분을 찾습니다.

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

각 빈칸에 게시된 CSV URL을 붙여넣습니다.

## 5단계. 웹에 올리기
### 가장 쉬운 방법: Netlify Drop
1. https://app.netlify.com/drop 접속
2. `web_dashboard` 폴더를 드래그 앤 드롭
3. 생성된 `https://...netlify.app` 주소를 팀원에게 공유

### 대안: GitHub Pages
1. GitHub 저장소 생성
2. `index.html` 업로드
3. Settings → Pages → Deploy from branch 활성화

## 업데이트 방식
- 팀원이 Google Sheet 수정
- 웹 대시보드는 60초마다 자동 갱신
- `지금 새로고침` 버튼으로 즉시 반영 확인 가능

## 민감정보 운영 원칙
대시보드는 팀 공유/외부 공유 가능성이 있으므로 다음 정보는 넣지 않습니다.
- 주민등록번호
- 인감증명서 원본
- 계좌번호
- 계약서 원본 링크
- 상세 견적서 원본
- 개인 전화번호/주소

민감자료는 Google Drive 비공개 폴더에 따로 두고, 대시보드에는 “확인 완료/대기/링크는 내부 보관” 정도만 기록합니다.
