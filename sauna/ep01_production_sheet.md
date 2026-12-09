# 남탕 사우나 리뷰 EP01 제작 시트 (테스트용 · 임의 스케치 사우나)

상태: [내부 제안] · 이름·가격·시간은 **예시**
원칙: 실촬영은 **건물 외관·입구만**. 탕 내부는 **전부 AI 픽셀 이미지**. 온도·탕 개수·배치는 스케치(=실제)와 동일하게.

---

## 0. 캐릭터 (먼저 1장 생성 → 모든 컷에 레퍼런스로 사용)

- 가칭: **탕돌이** (이름 미정)
- 레퍼런스 계정 '우나'(단발·흰 민소매·성별 모호)와 겹치지 않게: **짧은 스포츠머리 성인 남자, 양머리 수건, 허리에 흰 수건, 살짝 통통, 무심한 표정**

```
Pixel art character sheet, 16-bit retro game style, a Korean adult man mascot with short buzz-cut black hair, wearing a white towel folded into a "lamb head" shape on his head, white towel wrapped around his waist, slightly chubby, deadpan calm expression, rosy cheeks from heat. Front view, side view, sitting pose, standing in water up to chest. Clean flat background, consistent proportions, chibi 2.5-head ratio.
```

---

## 1. 썸네일 (커버)

- 배경: 실제 외관 사진(어둡게 30%)
- 글씨: **형광 초록 하이라이트 박스 + 검정 굵은 고딕, 2줄, 화면 중앙 하단**
- 포인트: 픽셀 캐릭터 얼굴 or 🧖‍♂️ 픽셀 이모지 1개

문구 후보 (택1)
1. **여친은 모르는 / 남탕 라벤더탕 사우나**  ← 추천 (남탕 차별점 + 여성 공유 유도)
2. 여탕보다 좋았던 / 남탕 사우나 1곳
3. 남탕에 라벤더탕이 / 있다고?

---

## 2. 컷 구성 (약 25초 · 9:16)

| 컷 | 초 | 소스 | 화면 | 자막 |
|---|---|---|---|---|
| 1 | 0–2 | **실촬영** | 건물 외관 → 입구로 걸어 들어가는 POV | 여친이 여탕 후기 보고 데려왔는데 |
| 2 | 2–4 | 실촬영 | 입구 문 열리는 순간 | 남탕이 더 좋았던 곳 |
| 3 | 4–7 | AI | 탕 전체 아이소메트릭 지도 | 구조부터 보면 |
| 4 | 7–10 | AI | 건식사우나 90도 | 건식 90도 · 습식 80도 둘 다 있음 |
| 5 | 10–13 | AI | 급냉탕 온도판 | 급냉탕 ○도라고 써있지만… |
| 6 | 13–15 | AI | 급냉탕 리액션(얼어붙은 캐릭터) | 체감은 더 차가움 |
| 7 | 15–18 | AI | 라벤더탕 43도 열탕 | 남탕에 라벤더탕이 있다고? |
| 8 | 18–21 | AI | 누워서 쉬는 베드 | 냉탕 다음엔 여기 누우면 끝 |
| 9 | 21–25 | AI+텍스트 | 루틴 카드 + 정보(예시) | 건식 8분 → 급냉 1분 → 누워서 10분 ×3 |

자막 스타일: 픽셀/둥근 굵은 폰트, 흰 글씨 + 검정 그림자, 화면 중앙
음악: 레트로·시티팝 계열 (인스타 내 라이선스 음원만 사용)

---

## 3. AI 이미지 프롬프트 (컷별 · 캐릭터 시트를 레퍼런스로 첨부)

공통 앞부분 (모든 프롬프트 앞에 붙이기)
```
Pixel art, 16-bit retro game style, vertical 9:16, cozy Korean public bathhouse (men's side), soft warm lighting, steam particles, the same mascot character from the reference image,
```

**컷3 · 전체 지도**
```
isometric top-down view of the whole bathhouse floor: top wall row with dry sauna room (sign 90°C), wet steam sauna room (sign 80°C), plunge cold pool (sign ○°C), cold pool (sign 23°C); center three round pools side by side labeled green tea bath 40°C, lavender hot bath 43°C (purple water), warm bath 38°C; left side two long seated shower counters with stools on both sides; bottom-left four standing showers; top-right three scrub massage beds; bottom-right four lounge beds; entrance door at bottom center. Tiny mascot walking in from the entrance.
```

**컷4 · 건식사우나 90도**
```
inside a wooden dry sauna with tiered benches, digital thermometer showing 90°C on the wall, hot stones heater with glowing coals, mascot sitting on the top bench hugging knees, sweat drops.
```

**컷5 · 급냉탕 온도판**
```
small tiled plunge pool with very clear icy blue water, red LED temperature display on the wall showing ○°C, frosty mist on the surface, stainless handrail in foreground, mascot standing at the edge hesitating.
```

**컷6 · 급냉탕 리액션**
```
mascot submerged up to the shoulders in the icy plunge pool, frozen shocked face, tiny ice crystals around, comedic shiver lines.
```

**컷7 · 라벤더탕**
```
large round hot pool with lavender purple water, small sign "43°C", thick steam, dried lavender bundles on the pool edge, mascot relaxing with eyes closed, towel on head.
```

**컷8 · 휴식 베드**
```
row of four reclining lounge beds against a tiled wall, soft dim light, mascot lying on one bed with a towel on stomach, peaceful "zzz" bubble.
```

**컷9 · 루틴 카드 배경**
```
mascot sitting on a stool holding a banana milk bottle, simple bathhouse background slightly blurred, empty space at the top half for text.
```

> ○°C = 급냉탕 온도 확정 후 기입 (13 또는 18)
> 이미지 안 글자(온도판 숫자 등)가 깨지면 숫자는 편집 단계에서 자막/스티커로 덮기

---

## 4. 캡션 초안

```
여친이 여탕 후기 보고 데려온 사우나, 정작 남탕이 더 좋았던 곳 🧖‍♂️

✔ 건식 90도 · 습식 80도
✔ 급냉탕 ○도 / 냉탕 23도
✔ 녹차탕 40 · 라벤더 열탕 43 · 온탕 38
✔ 누워 쉬는 베드 · 세신 가능

📍 (예시) ○○동 ○○사우나
💰 (예시) 입장 ○,○○○원 / ⏰ 05:00–22:00

남탕 기준 사우나 리뷰는 저장해두고 남친한테 보내주세요
#남탕사우나 #사우나리뷰 #사우나추천 #목욕탕추천 #냉탕 #사우나루틴
```

---

## 5. 실촬영 체크리스트 (외관·입구만)

- [ ] 건물 전경 3초 (간판 보이게)
- [ ] 입구까지 걸어가는 POV 3초
- [ ] 입구 문 열리는 순간 2초
- [ ] 행인·차량번호 얼굴 노출 없는지 확인
- [ ] 가격표·영업시간 안내판 사진 (정보 확인용, 영상 미사용)
- ❌ 탈의실·탕 내부 촬영 금지
