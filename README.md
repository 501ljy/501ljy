# 안녕하세요, 이준용입니다 👋

사람들에게 꼭 필요하고 오래 사랑받는 IT 제품과 서비스를 만드는 데 관심이 있습니다. 프로덕트 디자이너(UX/UI)로 성장하고 있어요.

이메일 : [501ljy@naver.com](mailto:501ljy@naver.com)  
노션 : [바로가기](https://junyong123.notion.site/UX-UI-Product-Design-4228985d04d380f0aecac89443be452b)  
포트폴리오 : [바로가기](https://ljy501.cafe24.com/포트폴리오.pdf)

</br></br>

## 대표 프로젝트

## 가보자GO - 목적지가 미정인 여행자를 위한 AI 기반 아시아 여행 탐색 및 추천

**팀 및 기여** : 4인 팀에서 UX/UI 디자인과 프론트엔드 담당  
**작업 범위** : 문제 정의, 여행지 탐색과 항공권 선택 흐름 설계, Figma 프로토타이핑, 반응형 웹 퍼블리싱  
**플랫폼** : Web · Mobile Web

[웹사이트 보기](https://ljy501.cafe24.com/gaboja-go-main) · [Figma 디자인 보기](https://www.figma.com/design/M73Tb0qhNXzZdj1SsIRg4g/가보자GO---Design?node-id=0-1&t=DsvSIDmii7FtzswX-1)

</br></br>

### 주요 화면

**메인페이지**

![가보자GO 메인 화면의 데스크톱·태블릿·모바일 레이아웃](assets/gaboja-go/main.png)

**AI 채팅**

![가보자GO AI 채팅의 데스크톱·태블릿·모바일 항공권 추천 화면](assets/gaboja-go/ai-chat.png)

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

가보자GO는 **여행 의향이나 일부 조건은 있지만 목적지가 구체적으로 정해지지 않은 사용자가, 조건에 맞는 여행지를 발견하고 비교해 선택하도록 돕는 서비스**로 정의했습니다. 프로젝트의 목표는 AI 챗봇을 만드는 것이 아니라, 사용자가 조건 입력부터 후보 비교와 항공권 선택까지 이어갈 수 있는 경험을 구축하고 핵심 가설을 검증할 수 있게 하는 것입니다.

#### 가보자GO의 핵심 사용자

가보자GO는 **한국에서 출발하는 아시아 자유여행을 직접 계획하고, 일정·기간·예산 중 일부는 대략 정했지만 첫 검색 시점에 목적지 도시를 확정하지 않은 여행자**를 핵심 사용자로 정의했습니다. 동남아처럼 넓은 지역만 생각해 둔 사람, 국가만 정한 채 도시를 고민하는 사람, 여러 도시를 실제 후보로 두고 비교하는 사람이 여기에 포함됩니다.

> **탐색 상황 예시** — “인천에서 출발해 3박 4일 다녀오고 싶어요. 왕복 항공권은 70만 원 이하로 생각 중인데, 이 조건이면 어느 도시가 괜찮을까요?”

이 사용자가 하려는 일은 **지금 정해 둔 조건으로 갈 수 있는 도시를 찾고, 항공권 가격과 출도착 시간을 비교해 실제로 고려할 만한 후보를 좁히는 것**입니다.

- **목적지를 열어 둔 채 탐색하는 행동이 관찰됐습니다.** Expedia Group과 Luth Research의 2023년 7개 시장 온라인 여행 예약자 조사에서 **59%**가 여행 초기 특정 목적지를 정하지 않았거나 여러 목적지를 고려했습니다. 한국은 조사에 포함되지 않았으며, 이 수치는 여행 초기의 탐색 행동을 이해하는 참고 근거로 활용했습니다. [Expedia Group·Luth Research, *The Path to Purchase*](https://partner.expediagroup.com/content/dam/unified/partner/documents/reports/2023-reports/report-path-to-Purchase-2023-final_en-us.pdf#page=10)
- **한국 여행자에게도 항공권 가격은 목적지를 고르는 기준 중 하나였습니다.** Skyscanner의 2023–2024 조사에서 2024년 해외여행 목적지를 정할 때 가장 큰 영향을 주는 비용 항목으로 한국 응답자의 **24%**가 항공권 비용을, **26%**가 숙박 비용을 꼽았습니다. 목적지를 탐색하는 단계에서 후보별 항공권 가격을 함께 보여주는 설계의 참고 근거로 삼았습니다. [Skyscanner, *Horizons 2023–2024*, 20쪽](https://www.partners.skyscanner.net/hubfs/Skyscanner%20Horizons%202023-2024.pdf#page=20)

이 배경을 바탕으로, 오픈서베이에서는 여행자가 **어떤 조건을 정한 상태로 탐색을 시작했고, 후보를 찾고 비교하는 과정에서 어느 단계가 가장 어려웠는지** 살펴봤습니다.

#### 설문에서 관찰한 현상

최근 6개월 안에 해외 자유여행의 여행지와 항공권을 직접 알아본 오픈서베이 패널 응답자 213명을 대상으로 조사했습니다. 설문은 과거 경험에 대한 자기보고이므로 사용자 행동의 인과관계나 가보자GO의 성과를 증명하지는 않습니다.

|조사 항목|응답 결과|이 결과가 말해주는 범위|
|-|-|-|
|탐색 시작 시 정해 둔 여행 조건 (Q2, n=213)|<strong>73.7%</strong>가 일정·기간·예산 중 하나 이상을 정해 두었습니다.|일부 조건을 가진 채 탐색을 시작하는 응답자가 많았습니다.|
|구체적인 목적지 결정 정도 (Q3, n=213)|<strong>35.2%</strong>는 국가만 정하고 도시·지역은 정하지 않았고, <strong>19.7%</strong>는 목적지 없이 알아봤습니다. 한 곳을 정한 응답자는 <strong>16.0%</strong>, 두 곳 이상을 비교한 응답자는 <strong>28.6%</strong>였습니다.|목적지가 도시·지역 수준까지 정해지지 않은 응답이 확인됐습니다. 단, 목적지 미정 응답자만의 어려움을 별도로 측정한 결과는 아닙니다.|
|가장 어려웠던 탐색 단계 (Q6, n=213)|<strong>후보 비교(35.2%)</strong>, <strong>조건에 맞는 후보 찾기(28.2%)</strong>, <strong>나에게 맞는지 판단하기(18.3%)</strong> 순이었습니다.|응답자가 어려움으로 꼽은 단계는 후보 발견과 비교에 집중됐습니다.|
|결정 지연과 함께 경험한 행동 (Q5, 항목별 n=213)|가격·시간을 다시 확인한 응답의 <strong>39.4%</strong>, 검색 조건을 다시 수정·입력한 응답의 <strong>33.3%</strong>가 해당 행동 때문에 결정이 늦어졌다고 답했습니다.|재확인과 조건 수정이 일부 응답자에게 지연 경험과 함께 나타났습니다. 원인이라는 뜻은 아닙니다.|
|결정을 못했거나 늦춘 가장 큰 이유 (Q8, n=74)|일정 미확정 <strong>35.1%</strong>, 여행지·항공권 정보 비교의 어려움 <strong>29.7%</strong>, 가격·예산 불일치 <strong>27.0%</strong>였습니다.|결정을 늦춘 응답자 안에서도 일정 불확정이 가장 많았습니다. 모든 지연을 검색 UX만으로 해결할 수 있다고 볼 수 없습니다.|

*출처 · 오픈서베이 「해외 자유여행 목적지와 항공권 탐색 조사」 보고서 및 결과 PDF. 전체 n=213, 표본오차 ±6.71%p(95% 신뢰수준). Q8은 해당 문항 응답자 n=74.*

#### 현상에서 문제와 원인 가설로

설문은 **후보를 찾고 비교하는 단계가 어렵다는 응답**을 보여줍니다. 이를 바탕으로 목적지 미정 사용자의 문제를 다음과 같이 가설로 정의했습니다.

> **문제 가설** : 여행 의향과 일부 조건이 있어도 목적지를 구체화하지 못한 사용자는 조건에 맞는 후보를 찾고, 후보 간 차이를 판단해 선택하는 데 어려움을 겪을 수 있다.

아래 원인들은 설문으로 입증된 사실이 아니라 검증할 설명 후보입니다. Q6·Q5 결과는 후보 비교와 재확인 행동의 관련성을 보여줄 뿐, 각 요인이 어려움을 일으킨다는 인과관계는 추가 검증이 필요합니다.

```mermaid
flowchart TB
    subgraph EVIDENCE\["1 · 설문에서 확인한 현상"]
        direction LR
        E1\["목적지 미정<br/>국가만 결정 35.2%<br/>목적지 없이 탐색 16.0%"]
        E2\["어려웠던 단계<br/>후보 비교 35.2%<br/>후보 찾기 28.2%"]
        E3\["지연과 함께 나타난 행동<br/>가격·시간 재확인 39.4%<br/>조건 재입력 33.3%"]
    end

    P\["2 · 문제 가설<br/>일부 조건은 있지만 유효 후보를<br/>발견·비교·선택하기 어렵다"]

    subgraph CAUSES\["3 · 가능한 원인과 대안 설명"]
        direction LR
        C1\["A · 모호한 여행 니즈를<br/>검색 조건으로 바꾸기 어렵다"]
        C2\["B · 여행지와 항공권을<br/>같은 기준으로 비교하기 어렵다"]
        C3\["C · 일정 미확정 등<br/>검색 UX 밖의 요인"]
    end

    R\["4 · 필요한 경험<br/>조건 확인·수정과 후보별<br/>가격·시간·추천 근거 비교"]
    S\["5 · 솔루션 후보<br/>AI 대화와 조건 검색을 연결하고<br/>전환해도 입력 조건 유지"]
    T\["6 · 비교 검증<br/>유효 후보 확보율 · 선택 완료율<br/>조건 오류 · 과업 중단"]
    ALT\["대안 설명으로 기록<br/>제품이 해결할 수 있는 범위를 구분"]

    E1 --> P
    E2 --> P
    E3 -. "연관성 단서" .-> P
    P --> C1
    P --> C2
    P --> C3
    C1 --> R
    C2 --> R
    C3 -.-> ALT
    R --> S --> T

    classDef evidence fill:#EFF6FF,stroke:#3B82F6,color:#1E3A8A,stroke-width:1.5px
    classDef problem fill:#FFF7E6,stroke:#E6A23C,color:#7A4B00,stroke-width:2px
    classDef cause fill:#F3F0FF,stroke:#8B75D7,color:#433477,stroke-width:1.5px
    classDef experience fill:#ECFDF5,stroke:#35A879,color:#145A3B,stroke-width:1.5px
    classDef solution fill:#E8F7F4,stroke:#159A85,color:#0C574B,stroke-width:2px
    classDef validation fill:#F0F4F8,stroke:#64748B,color:#263445,stroke-width:1.5px
    classDef caveat fill:#FFF1F2,stroke:#E87986,color:#7F2631,stroke-dasharray:4 3
    class E1,E2,E3 evidence
    class P problem
    class C1,C2,C3 cause
    class R experience
    class S solution
    class T validation
    class ALT caveat
```

#### 원인 가설에서 디자인 결정으로

|원인·요인 가설|필요한 해결 조건|설계 결정과 검증 질문|
|-|-|-|
|사용자는 여행 의향을 검색 폼의 출발지·일정·예산·취향으로 옮기기 어려울 수 있습니다.|자연어로 시작하되, 필수 조건을 확인하고 수정할 수 있어야 합니다.|AI가 해석한 조건을 요약해 확인·수정하게 하고 일반 조건 검색도 제공합니다. AI가 조건을 정확히 파악하는지, 수정 과정이 이해되는지 테스트합니다.|
|후보와 항공권 정보가 분리되어 비교 기준을 다시 세우게 될 수 있습니다.|후보별 추천 이유와 가격·시간·항공사 정보를 같은 기준으로 비교해야 합니다.|대표 후보 2\~3개를 먼저 비교하도록 설계했습니다. 후보 수와 정보 구성이 실제 선택을 돕는지 테스트합니다.|
|일정 미확정 등 검색 경험 외 요인도 결정 지연에 영향을 줄 수 있습니다.|확정되지 않은 조건을 고정값처럼 다루지 않고, 조건 수정과 재탐색을 허용해야 합니다.|검색 조건을 유지·편집할 수 있게 하고, 일정 미정 사용자가 막히는 지점을 별도로 기록합니다.|

따라서 AI 챗봇은 **채택이 입증된 검증된 솔루션이 아니라 솔루션 후보**입니다. 자연어 해석, 맥락 유지, 후속 질문이 핵심 요구에 도움이 되는지 확인하고, 일반 조건 검색이나 단계형 취향 진단보다 실제 과업에서 나은지 비교해야 합니다. AI 사용이 모든 사용자에게 유리하다고 전제하지 않고 두 검색 경로를 함께 제공합니다. 추가로 사용성 테스트에서 사용자가 AI 검색을 진행하다 조건 검색으로 전환하며 AI 대화를 통해 입력했던 정보가 사라져 당황한 상황을 확인했습니다. 이에 AI 검색에 입력·확인한 출발지, 일정, 예산 등의 조건 정보가 조건 검색 탭에도 연동해 맥락을 유지하도록 설계했습니다. 사용자는 검색 방식을 바꿔도 조건을 다시 입력하지 않고 기존 조건을 확인·수정해 탐색을 이어갈 수 있어, 탐색 흐름과 맥락을 유지하도록 했습니다.

#### 목표와 성공 지표

이번 구축 단계의 성공은 전환율 개선이나 이탈률 감소와 같은 그로스와 관련된 목표보다, 핵심 흐름을 구현하고 목적지 미정 사용자가 유효 후보를 찾고 선택하는지 검증하는 데 중점을 둡니다.

* **핵심 지표 · 유효 후보 확보율** — 과업을 시작한 적격 사용자 중 예산·일정의 필수 조건을 만족하는 후보를 1개 이상 확인하고, 자신에게 맞는 이유를 설명한 사용자 비율입니다.
* **후속 지표 · 후보 확보 후 선택 완료율** — 유효 후보를 확인한 사용자 중 최종 후보를 선택하고 선택 이유를 설명한 비율입니다.
* **진단 지표** — 첫 유효 후보까지 걸린 시간, 조건 수정·재입력 횟수, 후보 비교 과업 완료 여부와 선택 확신도를 봅니다.
* **가드레일** — 예산·일정 불일치 후보, AI 조건 해석 오류, 가격·시간 데이터 누락, API 실패와 응답 지연을 기록합니다.

핵심 지표의 분모는 과업을 시작한 적격 사용자, 분자는 위 기준을 만족한 사용자로 정의합니다. 실제 사용자 과업 테스트에서 기준선과 관찰 결과를 먼저 확보하고, AI 검색과 일반 조건 검색의 비교는 같은 과업과 조건으로 진행합니다. 아직 가보자GO 사용성 테스트의 결과나 KPI 개선 수치는 확보하지 않았으므로, 설계·구현 결과와 검증 계획을 분리해 제시합니다.

#### 포지셔닝과 MVP 범위

Skyscanner, Google Flights, KAYAK을 비교해 목적지 미정 상태에서의 탐색, 복합 조건 반영, 추천 근거와 항공권 정보 비교를 살펴봤습니다. 가보자GO는 예산과 일정은 대략 정했지만 목적지가 정해지지 않은 아시아 여행자를 위한 **여행지·항공권 탐색 및 비교 서비스**로 포지셔닝했습니다

MVP는 **여행 의향 입력 → 누락 조건 확인 → 조건 요약·수정 → 여행지·항공권 후보 비교 → 가는 편·오는 편 선택 → 최종 예약** 흐름입니다. 사주·MBTI 기반 탐색은 보조 경로로 두고, 핵심 가설 검증에서는 AI 검색과 일반 조건 검색을 비교합니다.

Figma로 화면 흐름을 만들고, 웹 퍼블리싱에서 AI 검색 팝업과 조건 요약, 항공권 목록의 조건 편집·필터, 가는 편·오는 편 선택 상태와 요약 UI를 구현했습니다. API 설계에서는 자연어를 검색 조건으로 바꾸는 단계와 항공권 데이터를 조회하는 단계를 나눴습니다. 사용자가 해석된 조건을 확인한 뒤 조회 결과를 비교하도록 하기 위한 구조입니다.

</br></br>

### 정보구조(IA)와 데이터 모델(ERD)

**서비스 정보구조(IA)**

```mermaid
flowchart TB
    HOME\["홈"]

    subgraph SEARCH\["핵심 검색 여정"]
        direction LR
        AI\["AI 검색<br/>자연어 조건 입력·확인"]
        FORM\["조건 검색<br/>조건 확인·수정"]
        FLIGHTS\["항공권 목록<br/>필터 · 가는 편·오는 편"]
        BOOKING\["예약 요약<br/>항공편·판매처 비교"]
        PARTNER\["외부 예약처"]

        AI --> FLIGHTS
        FORM --> FLIGHTS
        AI -. "검색 방식 전환<br/>입력 조건 유지" .-> FORM
        FLIGHTS --> BOOKING --> PARTNER
    end

    subgraph DISCOVERY\["여행지 콘텐츠 탐색"]
        direction LR
        PICKS\["추천 여행지"]
        COUNTRIES\["아시아 국가"]
        DETAIL\["여행지 상세<br/>소개 · 음식 · 명소"]
        COUNTRIES --> DETAIL
    end

    subgraph PERSONAL\["계정과 저장"]
        direction LR
        WISHLIST\["위시리스트<br/>항공권 · 음식 · 명소"]
        ACCOUNT\["로그인 · 회원가입"]
    end

    HOME --> AI
    HOME --> FORM
    HOME --> PICKS
    HOME --> COUNTRIES
    PICKS --> FLIGHTS
    HOME --> WISHLIST
    HOME --> ACCOUNT

    classDef home fill:#172B4D,stroke:#172B4D,color:#FFFFFF,stroke-width:2px
    classDef search fill:#EAF2FF,stroke:#4C78C8,color:#1E3A66,stroke-width:1.5px
    classDef flight fill:#EAF7F4,stroke:#27917D,color:#14594E,stroke-width:1.5px
    classDef content fill:#FFF4E8,stroke:#D68A3A,color:#704111,stroke-width:1.5px
    classDef utility fill:#F2F4F7,stroke:#7B8794,color:#35404A,stroke-width:1.5px
    class HOME home
    class AI,FORM search
    class FLIGHTS,BOOKING,PARTNER flight
    class PICKS,COUNTRIES,DETAIL content
    class WISHLIST,ACCOUNT utility
```

**팀 공동 설계 ERD**

팀원과 함께 사용자, 채팅, 항공권 검색 조건, 공항·목적지, 위시리스트 데이터의 관계를 설계했습니다.

[![가보자GO 엔터티 관계 다이어그램](assets/gaboja-go/erd.jpg)](assets/gaboja-go/erd.jpg)

</br></br>

### 사용자 테스트 설계와 결과

설문에서 확인한 현상이 목적지 미정 사용자에게도 나타나는지 확인하기 위해, 최근 목적지를 정하지 않은 상태에서 해외 자유여행을 준비한 사람을 대상으로 인터뷰와 과업 테스트를 설계했습니다. 인터뷰에서는 후보를 어디서 찾았고 어떤 정보를 반복 확인했으며 왜 결정을 미뤘는지 묻습니다. 과업 테스트에서는 같은 예산·일정으로 기존 검색 방식과 프로토타입을 사용해 후보를 찾고 왕복 항공권을 고르게 합니다.

|비교 과업|관찰할 행동과 지표|
|-|-|
|AI 검색과 일반 조건 검색|유효 후보 확보율, 첫 유효 후보 발견 시간, 조건 재입력, 중단 지점|
|전체 목록과 대표 후보 2\~3개|후보 간 차이를 설명하는 데 걸린 시간, 비교·선택 완료, 선택 확신도|
|오는편 화면에서 가는편 요약 표시 여부|왕복 선택 완료율, 이전 단계로 돌아간 횟수, 모바일 화면의 정보 밀도|

테스트 결과는 아직 확보하지 않았습니다. 소규모 과업 테스트는 사용 흐름과 실패 지점을 찾는 데 사용하고, 전체 사용자 전환율이나 시장 성과로 일반화하지 않습니다. 실제 결과와 가설 판단은 테스트 후 추가합니다.

**현재까지의 결과** : Figma로 화면을 설계하고 반응형 웹으로 구현했습니다. 백엔드를 연동해 SerpAPI로 Google Flights의 항공권 검색 결과를 조회하고, Gemini API로 AI 챗봇에서 자연어 검색 조건을 처리하도록 구성했습니다. 사이트는 GitHub Pages에 배포했습니다. 모바일 항공권 목록에서는 검색 조건을 수정하고 가는 편과 오는 편을 선택할 수 있습니다. GA4와 GTM을 웹 코드에 적용해 방문 데이터를 추적하고 있으며, 검색과 항공권 선택 등 주요 행동을 측정하기 위한 이벤트를 설계할 계획입니다.

</br></br>

### 사용 도구와 기술

|도구·기술|프로젝트에서의 쓰임|
|-|-|
|<img src="https://raw.githubusercontent.com/lobehub/lobe-icons/refs/heads/master/packages/static-avatar/avatars/figma.webp" alt="" width="15" height="15"> Figma Design|사용자 흐름, 와이어프레임, 반응형 UI와 컴포넌트를 설계했습니다. 항공권 카드, 검색 팝업, 선택 요약처럼 상태 변화가 있는 화면을 정리했습니다.|
|<img src="https://raw.githubusercontent.com/lobehub/lobe-icons/refs/heads/master/packages/static-avatar/avatars/figma.webp" alt="" width="15" height="15"> Figma Make|검색, 팝업, 화면 전환의 인터랙션을 빠르게 프로토타이핑하고 구현 방향을 확인했습니다.|
|<img src="https://raw.githubusercontent.com/lobehub/lobe-icons/refs/heads/master/packages/static-avatar/avatars/figma.webp" alt="" width="15" height="15"> Figma Sites|디자인 결과를 웹 형태로 확인하고 공유하는 데 활용했습니다.|
|<img src="https://thumb.wikimedia.org/wikipedia/commons/thumb/a/af/Adobe\\\_Photoshop\\\_CC\\\_icon.svg/3840px-Adobe\\\_Photoshop\\\_CC\\\_icon.svg.png?utm\\\_source=ko.wikipedia.org\\\&amp;utm\\\_campaign=index\\\&amp;utm\\\_content=thumbnail" alt="" width="15" height="15"> Photoshop|프로젝트의 시각 자료 편집에 활용했습니다.|
|<img src="https://stock.mk.co.kr/photos/20230131/AKR20230130074900017\\\_01\\\_i\\\_P4.jpg" alt="" width="15" height="15"> Codex|디자인 시안을 바탕으로 HTML·CSS·JavaScript를 수정하고, 반응형 레이아웃과 모션을 구현하며 화면별 동작을 점검하는 데 활용했습니다.|
|<img src="https://stock.mk.co.kr/photos/20230131/AKR20230130074900017\\\_01\\\_i\\\_P4.jpg" alt="" width="15" height="15"> ChatGPT · <img src="https://www.joint.now/mcp/img/claude.webp" alt="" width="15" height="15"> Claude|ChatGPT로 문제 가설, 사용자 흐름, 문구와 실험 설계를 구체화했습니다. Claude로 요구사항, 코드·문서를 검토하고 구현 대안을 탐색했습니다.|
|<img src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.16.0/icons/vscode/vscode-original.svg" alt="" width="15" height="15"> VS Code · <img src="https://api.iconify.design/simple-icons/git.svg?color=%23717D8F" alt="" width="15" height="15"> Git · <img src="https://i.namu.wiki/i/nJLEdQCIL5c8XMh7dYQW-bcX8BkLqKZGw0R2fOMDX2IKQadQAWZipD2OeV7158IXJo1eVcy4XiCOTiKvjtsESg.webp" alt="" width="15" height="15"> GitHub|로컬 코드 편집과 디버깅, 변경 이력 관리 및 팀 협업에 활용했습니다.|
|<img src="https://api.iconify.design/simple-icons/html5.svg?color=%23717D8F" alt="" width="15" height="15"> HTML · <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.16.0/icons/css3/css3-original.svg" alt="" width="15" height="15"> CSS · <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.16.0/icons/javascript/javascript-original.svg" alt="" width="15" height="15"> JavaScript|HTML로 페이지와 카드·드로어 구조를 구성하고, CSS로 반응형 레이아웃과 상태·모션을 구현했습니다. JavaScript로 조건 수정, 필터, 항공권 선택 및 요약 상태를 연결했습니다.|
|<img src="https://api.iconify.design/simple-icons/react.svg?color=%23717D8F" alt="" width="15" height="15"> React · <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.16.0/icons/typescript/typescript-original.svg" alt="" width="15" height="15"> TypeScript · <img src="https://api.iconify.design/simple-icons/tailwindcss.svg?color=%23717D8F" alt="" width="15" height="15"> Tailwind CSS|화면과 상태를 재사용 가능한 컴포넌트로 관리하기 위해 팀 프론트엔드 기술 방향으로 검토했습니다. 공개 항공권 목록 퍼블리싱은 HTML·CSS·JavaScript 기반입니다.|
|<img src="https://api.iconify.design/simple-icons/googlegemini.svg?color=%23717D8F" alt="" width="15" height="15"> Gemini API|자연어에서 일정·예산·출발지 등 검색 조건을 추출하고, 누락 조건을 확인하는 AI 검색 흐름에 활용하는 구조를 설계했습니다.|
|<img src="https://api.iconify.design/lucide/search.svg?color=%23717D8F" alt="" width="15" height="15"> SerpAPI|Google Flights 검색 결과에서 운임·항공사·출도착 시각 등의 데이터를 조회하고, 왕복 조합과 외부 예약 옵션을 확인하는 팀 API 흐름에 활용했습니다.|
|<img src="https://api.iconify.design/simple-icons/springboot.svg?color=%23717D8F" alt="" width="15" height="15"> Spring Boot · <img src="https://api.iconify.design/simple-icons/fastapi.svg?color=%23717D8F" alt="" width="15" height="15"> FastAPI · <img src="https://api.iconify.design/simple-icons/redis.svg?color=%23717D8F" alt="" width="15" height="15"> Redis|팀 문서에서 Spring Boot는 서비스 API, FastAPI는 AI 조건 해석, Redis는 항공권 조회 결과 캐시를 위한 구조로 정의했습니다.|
|<img src="https://api.iconify.design/lucide/server.svg?color=%23717D8F" alt="" width="15" height="15"> AWS EC2 · <img src="https://api.iconify.design/lucide/database.svg?color=%23717D8F" alt="" width="15" height="15"> S3 · <img src="https://api.iconify.design/lucide/cloud.svg?color=%23717D8F" alt="" width="15" height="15"> CloudFront|팀 문서에서 EC2는 서버 실행 환경, S3와 CloudFront는 여행지 이미지 저장·전달을 위한 구성으로 다뤘습니다.|
|<img src="https://yt3.googleusercontent.com/XvUwy\\\_rJvZc62RI3\\\_dF8pfsEStLtibMPw-JQqPx-6UxMwaAI\\\_-tY-nkcDKplr-OijNvAkxRLEe0=s900-c-k-c0x00ffffff-no-rj" alt="" width="15" height="15"> Notion · <img src="https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQ2dCHCuMPENPO-fHl9tqtmbnldsdjONvc30nVEnvVGW2laM-uuXZBEw2c\\\&amp;s=10" alt="" width="15" height="15"> GA4 · <img src="https://img.icons8.com/color/1200/google-tag-manager.jpg" alt="" width="15" height="15"> GTM|Notion에 MVP 범위, 서비스 플로우, 회의 결정과 API 명세를 정리했습니다. GA4와 GTM은 웹 방문과 주요 사용자 행동을 측정할 기반을 마련하는 데 활용했습니다.|

</br></br>

### 회고

초기에는 AI 항공권 추천을 중심으로 서비스를 설명했습니다. 경쟁 서비스를 살펴보면서 목적지 미정 탐색이 가능한지보다, **조건에 맞는 후보를 얼마나 쉽게 발견하고 왜 선택했는지 설명할 수 있는지**가 더 구체적인 설계 질문이 됐습니다. 이 판단을 바탕으로 AI 조건 확인, 후보 비교, 왕복 선택에 디자인과 구현 범위를 집중했습니다.

다음 검증에서는 후보 확보율과 확보 후 선택 완료율을 함께 살펴볼 계획입니다. 후보를 찾는 단계에서 막히면 조건 입력과 추천 적합도를, 후보는 찾았지만 선택이 어렵다면 비교 정보와 선택 흐름을 먼저 개선합니다.

