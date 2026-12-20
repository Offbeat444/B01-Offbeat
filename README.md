# RUMOR · 거짓말이 자라는 마을

![RUMOR 타이틀 화면](docs/images/title.png)

소문이 현실이 되는 저주받은 마을에서 7일을 버티는 카드 조합 전략 게임입니다. 카드 세 장으로 소문을 만들어 주민에게 속삭이면, 그 소문이 마을 지도에 실제로 나타나 돈을 벌고 위험도 키웁니다.

**Campus War: AI Game Build** · B조 B01 Offbeat · 2026년 12월 20일 · 서울대학교 39동

## 게임 방법

![3일차 메인 화면: 마을 지도, 손패 6장, 소문 장부](docs/images/main.png)

1. **카드 고르기** — 매일 받는 6장에서 장소·대상·속성을 한 장씩 고릅니다.
2. **주민 고르기** — 누구에게 속삭이느냐에 따라 수익과 위험이 달라집니다.
3. **소문 퍼뜨리기** — 예상 수익과 위험을 확인하고 확정하면 소문이 현실이 됩니다.
4. **상점과 납부** — 강화 상품을 사고, 그날의 몫을 냅니다.

| 일차 | 1 | 2 | 3 | 4 | 5 | 6 | 7 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 납부액 | 50G | 100G | 200G | 400G | 700G | 1,000G | 1,500G |

7일 치를 모두 내면 **탈출**합니다. 돈이 모자라면 **파산**, 위험도가 100%가 되면 마을이 **붕괴**합니다.

| 주민 | 효과 |
| --- | --- |
| 상인 | 기본 수익의 10% 추가(최소 50G), 위험 +5%p |
| 사제 | 위험 −5%p. 황금 카드나 이틀 연속 선택 불가 |
| 아이 | 50% 확률로 기본 수익의 30% 추가, 실패하면 위험 +10%p |

<details>
<summary><b>특수 소문 6종 보기 (스포일러)</b></summary>

| | 소문 | 조합 | 효과 | 위험 |
| --- | --- | --- | --- | --- |
| <img src="public/assets/objects/obj-golden_tree.png" width="48" alt=""> | 황금 나무 | 숲 + 황금 + 증식 | 매일 황금 1개 생산 | 매일 +5%p |
| <img src="public/assets/objects/obj-gold_eater.png" width="48" alt=""> | 황금 포식자 | 숲 + 괴물 + 탐욕 | 황금 1개를 보석 1개로 변환 | 매일 +8%p |
| <img src="public/assets/objects/obj-infinite_crystal.png" width="48" alt=""> | 무한 수정 | 광산 + 보석 + 복제 | 보석 판매가 ×2 | 매일 +6%p |
| <img src="public/assets/objects/obj-sacred_well.png" width="48" alt=""> | 신성한 우물 | 우물 + 물 + 치유 | 마을의 위험을 낮춤 | 매일 −40%p |
| <img src="public/assets/objects/obj-cursed_market.png" width="48" alt=""> | 저주받은 시장 | 시장 + 황금 + 저주 | 즉시 600G, 다음 날 시장 카드 제외 | +25%p |
| <img src="public/assets/objects/obj-tree_of_time.png" width="48" alt=""> | 시간의 나무 | 탑 + 고목 + 저주 | 당일 지속 생산 수익 ×2 | +8%p |

나무가 만든 황금을 포식자가 보석으로 바꾸고, 수정이 보석 값을 올립니다. 이렇게 소문끼리 이어지는 연쇄가 핵심입니다.

</details>

![파산 엔딩: 찢어진 장부와 마을에 남은 이야기](docs/images/ending.png)

<sub>화면 이미지는 Figma 디자인 시안이며 실제 게임 화면과 일부 다를 수 있습니다.</sub>

## AI가 하는 일

OpenAI `gpt-5.4-mini`가 소문 문장, 주민 대사, 오늘의 단서, 엔딩의 마을 이야기를 씁니다. 카드 지급, 수익, 위험도, 승패는 모두 게임 코드가 계산합니다. 키가 없거나 AI 응답이 실패하면 기본 문장으로 바뀌어 끝까지 플레이할 수 있습니다.

## 실행하기

Node.js 24와 npm이 필요합니다.

```sh
git clone https://github.com/Offbeat444/B01-Offbeat.git
cd B01-Offbeat
npm ci
npm run dev
```

터미널에 표시된 주소를 여세요. 주소 끝에 `?gallery`를 붙이면 UI 컴포넌트를 볼 수 있습니다.

AI 문장을 쓰려면 [.env.example](.env.example)을 `.env`로 복사해 `OPENAI_API_KEY`를 넣고 개발 서버를 다시 시작하세요.

| 명령 | 용도 |
| --- | --- |
| `npm test` | 전체 테스트 |
| `npm run build` | 타입 검사와 빌드 |
| `npm run preview` | 빌드 결과 확인 |
| `npm run sim` | 밸런스 시뮬레이션 |

## 구조

React · TypeScript · Vite로 만들었습니다.

```text
src/game/     게임 규칙 (순수 함수)
src/shared/   타입과 밸런스 수치
src/app/      상태 저장소와 화면 연결
src/ui/       화면과 컴포넌트
src/ai/       AI 문장 요청과 기본 문장
server/ api/  AI 서버와 Vercel 함수
scripts/      시뮬레이션과 검증 도구
docs/         기획, 명세, 검증 보고서
```

더 보기: [게임 규칙](docs/GDD.Rmd) · [기획서](docs/기획서.Rmd) · [게임 API](docs/game-api.md) · [밸런스 시뮬레이션](docs/reports/simulation.md) · [발표 자료](docs/presentation/RUMOR-Final.pdf)

## 팀 Offbeat

| 이름 | 담당 |
| --- | --- |
| 이예주 | AI |
| 김수민 | 게임 로직 |
| 한주원 | 디자인 · 프론트엔드(시각) |
| 조여언 | 프론트엔드(기능) · 통합 |
