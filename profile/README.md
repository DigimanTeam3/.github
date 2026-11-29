# DigiMan

서울의 축제·전시·팝업을 찾아가는 일본인을 위한 모바일 웹 앱입니다.

행사 하나를 「기차표 한 장」으로 표현해, 찾기 → 개찰(현장 도착 인증) → 기록(경험 카드)까지 하나의 흐름으로 이어 줍니다.

- 서비스: https://digiman-frontend.vercel.app
- API 문서: https://digimanteam3.github.io/Backend/
- API 목록과 구현 현황: https://github.com/DigimanTeam3/Backend/issues/3

## 할 수 있는 일

| 흐름 | 내용 |
| --- | --- |
| 찾기 | 서울의 행사 444건(11/29 기준)을 표 목록, 3D 지도, 검색으로 봅니다. 행사 정보와 주최사는 일본어로도 제공합니다. |
| AI 창구 | 음성이나 글로 물으면 조건에 맞는 행사를 「발권된 표」로 추천하고, 답을 음성으로 읽어 줍니다. |
| 동행 | 같이 갈 사람을 모집하고 신청·수락합니다. 댓글과 채팅, 프로필(사진·이모지·자기소개)이 있습니다. |
| 개찰 | 현장에서 위치를 확인한 뒤 표를 찢어 참가를 인증합니다. |
| 기록 | 미션(사진·글)을 끝내면 뱃지와 폴라로이드 경험 카드가 남고, 스티커를 붙여 공유합니다. |
| 알림 | LINE으로 로그인하고, 저장한 조건에 맞는 새 행사가 나오면 LINE 메시지를 받습니다. |
| 파트너 | 주최자·기관용 웹 화면(`/admin`)이 있습니다. |

## 구성

```mermaid
flowchart LR
    U["여행자<br/>모바일 브라우저 · LINE 앱"] --> FE["Frontend<br/>React · Vite · Vercel"]
    FE -->|"/api"| BE["Backend<br/>FastAPI"]
    BE --> DB[("Supabase<br/>Postgres · Storage")]
    BE --> LINE["LINE Login<br/>Messaging API"]
    BE --> AI["OpenAI · ElevenLabs<br/>음성 인식 · 추천 · 음성 합성"]
    P["데이터 파이프라인<br/>수집 · 일본어 번역 · 미션 배정"] --> DB
    SRC["서울 열린데이터광장<br/>한국관광공사 TourAPI · 팝업 정보"] --> P
```

- 화면과 서버는 API 모양을 먼저 맞추고 따로 개발했습니다. 프론트는 같은 모양의 mock으로, 백엔드는 로컬 Supabase 스택으로 확인합니다.
- 행사 데이터는 공공 데이터에서 수집해 일본어로 번역하고, 번역 결과는 원문과 대조(숫자, 주소의 구 이름, 길이)한 뒤에만 저장합니다.
- 이미지 파일을 늘리지 않도록 프로필 사진은 LINE의 사진 주소나 이모지 하나로 둡니다.

## 레포지토리

| 레포 | 내용 | 스택 |
| --- | --- | --- |
| [Frontend](https://github.com/DigimanTeam3/Frontend) | 모바일 웹 앱 (화면 문구 일본어), 파트너 웹 | React 19, TypeScript, Vite, Tailwind CSS, MapLibre |
| [Backend](https://github.com/DigimanTeam3/Backend) | API 서버 (48개 API), 데이터 파이프라인 | Python 3.12, FastAPI, Supabase (Postgres · Storage), OpenAI, ElevenLabs, LINE |

## 품질 관리

- **Frontend**: 모든 변경에 정적 분석·코드 형식·타입 검사(GitHub Actions)를 돌리고, 화면 단위 PR을 서로 교차 리뷰한 뒤 합칩니다.
- **Backend**: 모든 변경은 전체 테스트(2,540개), 린트, API 문서 비교(기존 응답의 삭제·변경 0건), 로컬 Supabase 스택 E2E(488개), 독립 리뷰를 통과한 뒤에만 실서버에 반영합니다.

## 팀원

| GitHub | 역할 |
| --- | --- |
| [@Ohjackson](https://github.com/Ohjackson) | Frontend · Tech Lead · UI/UX Design |
| [@coomind](https://github.com/coomind) | Frontend · Experience Engineering · QA |
| [@PJH720](https://github.com/PJH720) | Backend · API · Data Pipeline · Deployment |
| [@Jokyo0612](https://github.com/Jokyo0612) | PM |
| [@letstakeabreak](https://github.com/letstakeabreak) | |
