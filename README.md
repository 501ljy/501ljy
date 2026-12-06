# 안녕하세요, 이준용입니다 👋

사람들에게 꼭 필요하고 오래 사랑받는 IT 제품과 서비스를 만드는 데 관심이 있습니다. 프로덕트 디자이너(UX/UI)로 성장하고 있어요.

이메일 : [501ljy@naver.com](mailto:501ljy@naver.com)  
노션 : [바로가기](https://junyong123.notion.site/UX-UI-Product-Design-4228985d04d380f0aecac89443be452b)  
포트폴리오 : [바로가기](https://ljy501.cafe24.com/%ED%8F%AC%ED%8A%B8%ED%8F%B4%EB%A6%AC%EC%98%A4.pdf)

</br></br>

## 대표 프로젝트

## 가보자GO - 목적지가 미정인 여행자를 위한 AI 기반 아시아 여행 탐색 및 추천

**팀 및 기여** : 4인 팀에서 UX/UI 디자인과 프론트엔드 담당  
**작업 범위** : 문제 정의, 여행지 탐색과 항공권 선택 흐름 설계, Figma 프로토타이핑, 반응형 웹 퍼블리싱  
**플랫폼** : Web · Mobile Web

[웹사이트 보기](https://ljy501.cafe24.com/gaboja-go-main) · [Figma 디자인 보기](https://www.figma.com/design/M73Tb0qhNXzZdj1SsIRg4g/%EA%B0%80%EB%B3%B4%EC%9E%90GO---Design?node-id=0-1&t=DsvSIDmii7FtzswX-1)

</br></br>

### 주요 화면

![가보자GO 메인 화면의 데스크톱·태블릿·모바일 레이아웃](assets/gaboja-go/main.png)

<details>
<summary>항공권 목록·예약처 비교·여행지 상세 화면 보기</summary>

**항공권 목록**

![항공권 목록과 검색 필터의 데스크톱·태블릿·모바일 레이아웃](assets/gaboja-go/flight-ticket.png)

**예약처 비교**

![왕복 일정 요약과 예약처별 가격을 보여주는 반응형 화면](assets/gaboja-go/booking.png)

**일본 여행지 상세**

![일본의 관광명소와 대표 음식을 소개하는 반응형 화면](assets/gaboja-go/japan.png)

**싱가포르 여행지 상세**

![싱가포르의 관광명소와 대표 음식을 소개하는 반응형 화면](assets/gaboja-go/singapore.png)

</details>

</br></br>

### 문제 정의와 목표

예산과 여행 시기는 대략 정했지만 목적지를 정하지 못한 아시아 여행자는 여러 여행지의 항공권과 여행 정보를 반복해서 검색합니다. 이때 탐색이 지연되는 이유를 **조건에 맞는 후보를 찾기 어려운 상황**과 **후보를 찾은 뒤에도 선택하기 어려운 상황**으로 나눠 살펴봤습니다. 경쟁 서비스 조사에서 목적지 미정 탐색을 지원하는 사례를 확인했고, 예산·일정·취향을 함께 반영해 후보를 좁히고 선택 근거를 보여주는 경험에 집중했습니다.

목표는 사용자가 자신의 조건에 맞고 실제로 고려할 만한 여행지와 항공권을 발견한 뒤, 이유를 설명할 수 있는 선택을 하도록 돕는 것입니다.

- **핵심 지표 : 유효 후보 확보율** — 적격 사용자 중 예산·일정에 맞고 실제로 고려할 이유를 설명할 수 있는 후보를 1개 이상 찾은 비율입니다. 탐색 단계에서 실질적인 선택지가 생겼는지 판단하는 데 사용합니다.
- **후속 지표 : 후보 확보 후 선택 완료율** — 유효 후보를 찾은 사용자 중 최종 후보를 고른 비율입니다. 후보 발견과 최종 결정 중 어느 단계에 개선이 필요한지 판단합니다.
- **보조 지표** — 첫 유효 후보 발견 시간, 조건 재입력 횟수, 왕복 선택 완료율, 추천 후보의 조건 불일치율을 확인하도록 설계했습니다.

</br></br>

### 오픈서베이 설문으로 확인한 탐색 문제

2026년 12월 5일, 최근 6개월 내 해외 자유여행의 여행지와 항공권을 직접 알아본 오픈서베이 응답자 **213명**을 대상으로, 탐색을 어떻게 시작했고 어느 단계에서 어려움을 겪었는지 조사했습니다.

| 확인한 내용 | 주요 응답 |
| --- | --- |
| 탐색을 시작할 때 정해진 조건과 목적지 (Q2·Q3, n=213) | <strong>73.7%</strong>는 일정·기간·예산 중 하나 이상을 정해 둔 상태였습니다. 목적지에 대해서는 <strong>35.2%</strong>가 국가만 정했고, <strong>28.6%</strong>가 구체적인 후보 두 곳 이상을 비교했으며, <strong>19.7%</strong>는 구체적인 목적지를 정하지 못했습니다. |
| 가장 어려웠던 단계 (Q6, n=213) | <strong>후보 비교(35.2%)</strong>가 가장 많이 선택됐고, <strong>조건에 맞는 후보 찾기(28.2%)</strong>가 뒤를 이었습니다. |
| 결정을 어렵게 하거나 늦춘 행동 (Q5, 항목별 n=213) | <strong>39.4%</strong>는 가격이나 시간을 다시 확인하는 일이, <strong>33.3%</strong>는 검색 조건을 다시 수정하거나 입력하는 일이 결정에 부담을 줬다고 답했습니다. |
| 결정이 늦어지거나 미뤄진 가장 큰 이유 (Q8, 해당 응답자 n=74) | <strong>일정 미확정(35.1%)</strong>, <strong>여행지·항공권 정보 비교의 어려움(29.7%)</strong>, <strong>가격·예산 불일치(27.0%)</strong> 순이었습니다. |

이 결과를 바탕으로 **조건에 맞는 후보를 찾는 단계와 후보를 비교하는 단계**를 함께 개선할 과제로 잡았습니다. 예산과 일정을 유지한 채 조건을 수정할 수 있게 하고, 후보별 가격·시간·추천 이유를 같은 기준으로 비교하는 흐름을 우선 검증할 계획입니다. 설문은 과거 탐색 경험에 대한 자기보고이며, 가보자GO에서의 후보 확보율과 선택 완료율은 아래 과업 테스트에서 측정할 예정입니다.

*출처 · 오픈서베이 「해외 자유여행 목적지와 항공권 탐색 조사」 결과 PDF 2–7쪽 및 보고서.*

</br></br>

### 경쟁 서비스 분석과 포지셔닝

**경쟁 서비스 분석** : Skyscanner, Google Flights, KAYAK을 비교 대상으로 삼았습니다. 목적지를 정하지 않은 상태에서 탐색을 시작할 수 있는지, 예산·일정·취향을 함께 반영할 수 있는지, 추천 이유와 항공권 정보를 비교해 선택까지 이어갈 수 있는지를 살펴봤습니다.

**가보자GO 포지셔닝** : 예산과 일정은 대략 정했지만 어디로 갈지 고민하는 아시아 여행자를 위한 **여행지·항공권 탐색 및 비교 서비스**입니다. 자연어로 받은 조건을 사용자가 확인 및 수정하고, 대표 후보 2~3개를 추천 이유, 근거와 항공권 정보를 함께 비교하도록 설계했습니다. 기존 검색 방식과 비교해 조건에 맞는 유효 후보를 더 쉽게 찾는지 검증할 계획입니다.

</br></br>

### 원인 가설과 디자인 의사결정

| 원인 가설 | 검토한 대안 | 선택한 설계와 이유 |
| --- | --- | --- |
| 여행 의향은 있지만 출발지·일정·예산·취향을 검색 폼에 맞춰 입력하기 어렵다. | 조건 폼만 제공하기 / 자연어를 받자마자 검색하기 | 자연어를 받되, 부족한 조건만 질문하고 해석한 조건을 확인·수정할 수 있게 설계했습니다. 일반 조건 검색도 제공해 구체적인 조건을 이미 아는 사용자에게 직접 입력 경로를 열어뒀습니다. |
| 여행지 정보와 항공권 조건이 흩어져 있어 후보마다 검색을 반복하고 비교 기준을 다시 세워야 한다. | 전체 목록부터 펼치기 / 대표 후보부터 비교하기 | 대표 후보 2~3개에 추천 이유와 가격·시간·항공사 정보를 함께 보여주도록 설계했습니다. 적은 수의 후보로 비교를 시작하게 하고, 적정 후보 수는 과업 테스트로 확인하도록 했습니다. |
| 오는편을 고를 때 앞서 선택한 가는편의 조건을 다시 확인해야 한다. | 단계만 전환하기 / 가는편 요약을 함께 보여주기 | 오는편 목록에서 가는편의 핵심 조건을 요약했습니다. 짧은 요약으로 왕복 조합의 맥락을 유지하고, 모바일 목록에서 차지하는 공간도 테스트 항목에 포함했습니다. |

</br></br>

### 핵심 가설과 MVP

**핵심 가설** · 자연어로 여행 조건을 입력하고, 조건에 맞는 대표 후보와 추천 이유를 함께 확인하면 일반 검색보다 적은 반복 검색으로 비교할 만한 후보를 찾을 수 있습니다.

MVP는 **여행 의향 입력 → 누락 조건 확인 → 조건 요약·수정 → 여행지·항공권 후보 비교 → 가는편·오는편 선택 → 최종 요약** 흐름으로 설계했습니다. 사주·MBTI 기반 탐색은 여행 아이디어를 얻는 보조 경로로 두고, 핵심 가설은 AI 검색과 일반 조건 검색을 비교해 검증하도록 했습니다.

Figma로 화면 흐름을 만들고, 웹 퍼블리싱에서는 AI 검색 팝업과 조건 요약, 항공권 목록의 조건 편집·필터, 가는편·오는편 선택 상태와 요약 UI를 구현했습니다. API 설계에서는 자연어를 검색 조건으로 바꾸는 단계와 항공권 데이터를 조회하는 단계를 나눴습니다. 사용자가 해석한 조건을 먼저 확인하고, 그 조건을 바탕으로 조회 결과를 비교할 수 있게 하기 위한 구조입니다.

</br></br>

### 정보구조(IA)와 데이터 모델(ERD)

**서비스 정보구조(IA)**

```mermaid
flowchart TB
    HOME["메인 페이지"]
    HEADER["공통 헤더"]

    HOME --> SEARCH["검색 탭<br/>AI 검색 · 조건 검색<br/>사주 검색 · MBTI 검색"]
    HOME --> PICKS["여기 가볼까?<br/>추천 여행지 카드"]
    HOME --> COUNTRIES["아시아 국가 둘러보기<br/>국가 카드"]

    SEARCH -->|AI 검색| AI["AI 항공권 추천 팝업"]
    SEARCH -->|조건 검색| FLIGHTS["항공권 목록<br/>검색 조건 수정 · 필터 · 정렬<br/>가는 편·오는 편 선택"]
    AI -->|항공권 목록 보기| FLIGHTS
    PICKS -->|여행지 카드 선택| FLIGHTS

    FLIGHTS -->|항공편 선택| BOOK["예약하기<br/>항공편 확인 · 판매처별 가격 비교"]
    BOOK -->|판매처 선택| OUT["외부 예약 사이트"]

    COUNTRIES -->|국가 카드 선택| DETAIL["둘러보기 상세<br/>국가 소개 · 히어로 배너"]
    DETAIL --> FOOD["대표음식 카드"]
    DETAIL --> SPOTS["관광명소 카드"]

    HEADER --> WISH["위시리스트<br/>항공권 · 관광명소 · 음식 탭"]
    HEADER --> AUTH["로그인 · 회원가입 팝업"]
```

**팀 공동 설계 ERD**

팀원과 함께 사용자, 채팅, 항공권 검색 조건, 공항·목적지, 위시리스트 데이터의 관계를 설계했습니다.

[![가보자GO 엔터티 관계 다이어그램](assets/gaboja-go/erd.jpg)](assets/gaboja-go/erd.jpg)

</br></br>

### 사용자 테스트 설계와 결과

최근 목적지를 정하지 않은 상태에서 해외 자유여행을 준비한 사람을 대상으로 인터뷰와 과업 테스트를 설계했습니다. 인터뷰에서는 최근 여행을 계획할 때 후보를 어디서 찾았고, 어떤 정보를 반복 확인했으며, 왜 결정을 미뤘는지 묻습니다. 과업 테스트에서는 같은 예산·일정으로 기존 검색 방식과 프로토타입을 사용해 후보를 찾고 왕복 항공권을 고르게 합니다.

| 비교 과업 | 관찰할 행동과 지표 |
| --- | --- |
| AI 검색과 일반 조건 검색 | 유효 후보 확보율, 첫 유효 후보 발견 시간, 조건 재입력, 중단 지점 |
| 전체 목록과 대표 후보 2~3개 | 후보 간 차이를 설명하는 데 걸린 시간, 비교·선택 완료, 선택 확신도 |
| 오는편 화면에서 가는편 요약 표시 여부 | 왕복 선택 완료율, 이전 단계로 돌아간 횟수, 모바일 화면의 정보 밀도 |

**현재까지의 결과** : Figma로 화면을 설계하고 반응형 웹으로 구현했습니다. 백엔드를 연동해 SerpAPI로 Google Flights의 항공권 검색 결과를 조회하고, Gemini API로 AI 챗봇에서 자연어 검색 조건을 처리하도록 구성했습니다. 사이트는 GitHub Pages에 배포했습니다. 모바일 항공권 목록에서는 검색 조건을 수정하고 가는 편과 오는 편을 선택할 수 있습니다. GA4와 GTM을 웹 코드에 적용해 방문 데이터를 추적하고 있으며, 검색과 항공권 선택 등 주요 행동을 측정하기 위한 이벤트를 설계할 계획입니다.

</br></br>

### 사용 도구와 기술

| 도구·기술 | 프로젝트에서의 쓰임 |
| --- | --- |
| <img src="https://raw.githubusercontent.com/lobehub/lobe-icons/refs/heads/master/packages/static-avatar/avatars/figma.webp" alt="" width="15" height="15">&nbsp;Figma Design | 사용자 흐름, 와이어프레임, 반응형 UI와 컴포넌트를 설계했습니다. 항공권 카드, 검색 팝업, 선택 요약처럼 상태 변화가 있는 화면을 정리했습니다. |
| <img src="https://raw.githubusercontent.com/lobehub/lobe-icons/refs/heads/master/packages/static-avatar/avatars/figma.webp" alt="" width="15" height="15">&nbsp;Figma Make | 검색, 팝업, 화면 전환의 인터랙션을 빠르게 프로토타이핑하고 구현 방향을 확인했습니다. |
| <img src="https://raw.githubusercontent.com/lobehub/lobe-icons/refs/heads/master/packages/static-avatar/avatars/figma.webp" alt="" width="15" height="15">&nbsp;Figma Sites | 디자인 결과를 웹 형태로 확인하고 공유하는 데 활용했습니다. |
| <img src="https://thumb.wikimedia.org/wikipedia/commons/thumb/a/af/Adobe_Photoshop_CC_icon.svg/3840px-Adobe_Photoshop_CC_icon.svg.png?utm_source=ko.wikipedia.org&amp;utm_campaign=index&amp;utm_content=thumbnail" alt="" width="15" height="15">&nbsp;Photoshop | 프로젝트의 시각 자료 편집에 활용했습니다. |
| <img src="https://stock.mk.co.kr/photos/20230131/AKR20230130074900017_01_i_P4.jpg" alt="" width="15" height="15">&nbsp;Codex | 디자인 시안을 바탕으로 HTML·CSS·JavaScript를 수정하고, 반응형 레이아웃과 모션을 구현하며 화면별 동작을 점검하는 데 활용했습니다. |
| <img src="https://stock.mk.co.kr/photos/20230131/AKR20230130074900017_01_i_P4.jpg" alt="" width="15" height="15">&nbsp;ChatGPT · <img src="https://www.joint.now/mcp/img/claude.webp" alt="" width="15" height="15">&nbsp;Claude | ChatGPT로 문제 가설, 사용자 흐름, 문구와 실험 설계를 구체화했습니다. Claude로 요구사항, 코드·문서를 검토하고 구현 대안을 탐색했습니다. |
| <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.16.0/icons/vscode/vscode-original.svg" alt="" width="15" height="15">&nbsp;VS Code · <img src="https://api.iconify.design/simple-icons/git.svg?color=%23717D8F" alt="" width="15" height="15">&nbsp;Git · <img src="https://i.namu.wiki/i/nJLEdQCIL5c8XMh7dYQW-bcX8BkLqKZGw0R2fOMDX2IKQadQAWZipD2OeV7158IXJo1eVcy4XiCOTiKvjtsESg.webp" alt="" width="15" height="15">&nbsp;GitHub | 로컬 코드 편집과 디버깅, 변경 이력 관리 및 팀 협업에 활용했습니다. |
| <img src="https://api.iconify.design/simple-icons/html5.svg?color=%23717D8F" alt="" width="15" height="15">&nbsp;HTML · <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.16.0/icons/css3/css3-original.svg" alt="" width="15" height="15">&nbsp;CSS · <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.16.0/icons/javascript/javascript-original.svg" alt="" width="15" height="15">&nbsp;JavaScript | HTML로 페이지와 카드·드로어 구조를 구성하고, CSS로 반응형 레이아웃과 상태·모션을 구현했습니다. JavaScript로 조건 수정, 필터, 항공권 선택 및 요약 상태를 연결했습니다. |
| <img src="https://api.iconify.design/simple-icons/react.svg?color=%23717D8F" alt="" width="15" height="15">&nbsp;React · <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.16.0/icons/typescript/typescript-original.svg" alt="" width="15" height="15">&nbsp;TypeScript · <img src="https://api.iconify.design/simple-icons/tailwindcss.svg?color=%23717D8F" alt="" width="15" height="15">&nbsp;Tailwind CSS | 화면과 상태를 재사용 가능한 컴포넌트로 관리하기 위해 팀 프론트엔드 기술 방향으로 검토했습니다. 공개 항공권 목록 퍼블리싱은 HTML·CSS·JavaScript 기반입니다. |
| <img src="https://api.iconify.design/simple-icons/googlegemini.svg?color=%23717D8F" alt="" width="15" height="15">&nbsp;Gemini API | 자연어에서 일정·예산·출발지 등 검색 조건을 추출하고, 누락 조건을 확인하는 AI 검색 흐름에 활용하는 구조를 설계했습니다. |
| <img src="https://api.iconify.design/lucide/search.svg?color=%23717D8F" alt="" width="15" height="15">&nbsp;SerpAPI | Google Flights 검색 결과에서 운임·항공사·출도착 시각 등의 데이터를 조회하고, 왕복 조합과 외부 예약 옵션을 확인하는 팀 API 흐름에 활용했습니다. |
| <img src="https://api.iconify.design/simple-icons/springboot.svg?color=%23717D8F" alt="" width="15" height="15">&nbsp;Spring Boot · <img src="https://api.iconify.design/simple-icons/fastapi.svg?color=%23717D8F" alt="" width="15" height="15">&nbsp;FastAPI · <img src="https://api.iconify.design/simple-icons/redis.svg?color=%23717D8F" alt="" width="15" height="15">&nbsp;Redis | 팀 문서에서 Spring Boot는 서비스 API, FastAPI는 AI 조건 해석, Redis는 항공권 조회 결과 캐시를 위한 구조로 정의했습니다. |
| <img src="https://api.iconify.design/lucide/server.svg?color=%23717D8F" alt="" width="15" height="15">&nbsp;AWS EC2 · <img src="https://api.iconify.design/lucide/database.svg?color=%23717D8F" alt="" width="15" height="15">&nbsp;S3 · <img src="https://api.iconify.design/lucide/cloud.svg?color=%23717D8F" alt="" width="15" height="15">&nbsp;CloudFront | 팀 문서에서 EC2는 서버 실행 환경, S3와 CloudFront는 여행지 이미지 저장·전달을 위한 구성으로 다뤘습니다. |
| <img src="https://yt3.googleusercontent.com/XvUwy_rJvZc62RI3_dF8pfsEStLtibMPw-JQqPx-6UxMwaAI_-tY-nkcDKplr-OijNvAkxRLEe0=s900-c-k-c0x00ffffff-no-rj" alt="" width="15" height="15">&nbsp;Notion · <img src="https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQ2dCHCuMPENPO-fHl9tqtmbnldsdjONvc30nVEnvVGW2laM-uuXZBEw2c&amp;s=10" alt="" width="15" height="15">&nbsp;GA4 · <img src="https://img.icons8.com/color/1200/google-tag-manager.jpg" alt="" width="15" height="15">&nbsp;GTM | Notion에 MVP 범위, 서비스 플로우, 회의 결정과 API 명세를 정리했습니다. GA4와 GTM은 웹 방문과 주요 사용자 행동을 측정할 기반을 마련하는 데 활용했습니다. |

</br></br>

### 회고

초기에는 AI 항공권 추천을 중심으로 서비스를 설명했습니다. 경쟁 서비스를 살펴보면서 목적지 미정 탐색이 가능한지보다, **조건에 맞는 후보를 얼마나 쉽게 발견하고 왜 선택했는지 설명할 수 있는지**가 더 구체적인 설계 질문이 됐습니다. 이 판단을 바탕으로 AI 조건 확인, 후보 비교, 왕복 선택에 디자인과 구현 범위를 집중했습니다.

다음 검증에서는 후보 확보율과 확보 후 선택 완료율을 함께 살펴볼 계획입니다. 후보를 찾는 단계에서 막히면 조건 입력과 추천 적합도를, 후보는 찾았지만 선택이 어렵다면 비교 정보와 선택 흐름을 먼저 개선합니다.
