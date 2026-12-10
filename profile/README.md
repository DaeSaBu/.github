# 🦴 멍코치 (MeongCoach) — 내 손 안의 AI 훈련사

<img src="images/banner.jpg" width="100%" alt="강아지 훈련 막막할 때 — AI 분석·맞춤 추천, 전문가 참여" />

초보 보호자가 **전문가가 만든 커리큘럼**을 한 단계씩 따라 하고, 훈련 영상을 올리면 **AI가 행동을 분석**해 주며, 막히면 **훈련사에게 1:1로 물어볼 수 있는** 반려견 교육 앱입니다.

<a href="https://apps.apple.com/us/app/%EB%A9%8D%EC%BD%94%EC%B9%98-ai%EA%B0%80-%EB%B6%84%EC%84%9D%ED%95%98%EA%B3%A0-%EC%B6%94%EC%B2%9C%ED%95%98%EB%8A%94-%EB%A7%9E%EC%B6%A4%ED%98%95-%EA%B0%95%EC%95%84%EC%A7%80-%ED%9B%88%EB%A0%A8-%EC%95%B1/id6807482156">App Store</a> · <a href="https://play.google.com/store/apps/details?id=com.daesabu.meongcoach&hl=ko">Google Play</a>

## 목차

1. [프로젝트 개요](#-프로젝트-개요)
2. [기획 배경과 문제 정의](#-기획-배경과-문제-정의)
3. [주요 기능](#-주요-기능)
4. [성과](#-성과)
5. [AI 행동 분석 품질 검증](#-ai-행동-분석-품질-검증)
6. [진행 과정](#-진행-과정)
7. [기술 스택과 시스템 구성](#-기술-스택과-시스템-구성)
8. [저장소 안내](#-저장소-안내)
9. [팀 소개](#-팀-소개)

## 📋 프로젝트 개요

| 항목 | 내용 |
|---|---|
| 프로젝트명 | 멍코치 (MeongCoach) |
| 팀명 | 대사부 (DaeSaBu) |
| 과정 | 2026 AI·SW마에스트로 제17기 부산센터 창업트랙 |
| 개발 기간 | 2026.07.05 ~ (운영 중) |
| 출시 | iOS 2026.09.13 · Android 2026.10.04 |
| 대상 | 생후 24개월 이하 반려견을 키우는 초보 보호자 |

## 💡 기획 배경과 문제 정의

### 기획 배경

- 반려동물 양육 가구는 꾸준히 늘고 있지만, 양육자의 **18.2%가 양육 포기나 파양을 고민한 적이 있고 그 이유 1위는 행동문제**입니다.
- 행동문제의 상당수는 타고난 기질보다 **적절한 시기의 교육과 사회화가 없었던 데서** 생깁니다. 생후 2~24개월은 사회화와 생활습관이 형성되는 시기입니다.
- 부산 전포동 당근 동네 커뮤니티에 "12개월 미만 반려견 교육에 어려움을 겪는 분들을 돕는다"는 글을 올리자 하루 약 **20건**의 문의가 들어왔습니다.

### 문제 정의

부산 시민공원 보호자 인터뷰(10명), 연수생 인터뷰(5명), 자체 설문(33명), 방문 훈련사와 반려동물학과 교수 자문으로 세 가지 문제를 확인했습니다.

| 문제 | 보호자의 목소리 |
|---|---|
| **정보 파편화** | "정보가 너무 많고 내 강아지에게 맞는 훈련을 찾기 어려워요" |
| **후속 지원 부재** | "유튜브 보고 해봤는데 훈련이 잘 안 되더라고요" |
| **비용 장벽** | "훈련사한테 맡기려고 했는데 너무 비싸서 포기했어요" |

- 반려견 교육 앱 사용 의향 **88.5%**
- 자가 훈련 경험자의 **94.1%**가 YouTube를 활용했지만, 그중 **64.7%**는 "내 반려견에게 그대로 적용하기 어렵다"고 답했습니다.

멍코치는 **내 강아지에게 맞춘 교육**, **전문가와 함께하는 교육**, **합리적인 가격**을 함께 갖추는 것을 목표로 합니다.

## ✨ 주요 기능

<table>
  <tr>
    <td align="center"><img src="images/plan.png" width="200" alt="맞춤 플랜" /></td>
    <td align="center"><img src="images/curriculum.png" width="200" alt="커리큘럼" /></td>
    <td align="center"><img src="images/ai-report.png" width="200" alt="AI 행동 분석 리포트" /></td>
    <td align="center"><img src="images/support.png" width="200" alt="훈련사 1:1 상담" /></td>
  </tr>
  <tr>
    <td align="center"><b>맞춤 플랜</b></td>
    <td align="center"><b>전문가 커리큘럼</b></td>
    <td align="center"><b>AI 행동 분석</b></td>
    <td align="center"><b>훈련사 1:1 상담</b></td>
  </tr>
</table>

| 기능 | 설명 |
|---|---|
| **맞춤 플랜** | 가르치고 싶은 교육을 최대 3개 고르고 고민을 적으면, AI가 내 강아지에 맞춘 훈련 순서를 만들어 줍니다. |
| **전문가 커리큘럼** | 훈련사 시연 영상과 짧은 설명으로 레슨을 한 단계씩 따라 하고, 레슨을 마치면 다음 단계가 열립니다. |
| **AI 행동 분석** | 10초~5분 훈련 영상과 상황 한 줄을 올리면, AI가 자세·동작 → 행동 패턴 → 솔루션 순서로 분석한 리포트를 보내 줍니다. |
| **훈련사 1:1 상담 · 커뮤니티** | 레슨에서 막힌 부분을 훈련사에게 바로 묻고, 보호자 커뮤니티(멍쓰레드)에서 경험을 나눕니다. |

## 📈 성과

> 2026.11.30 기준

| 지표 | 결과 |
|---|---|
| 가입자 | **3,876명** (목표 1,500명의 2.6배) |
| 누적 설치 | **4,566건** |
| 11월 월간 리텐션 | **32%** |
| 교육 만족도 (앱 내 설문) | **87.1%** |
| 스토어 평점 | **4.5 이상** (App Store 4.5 · Google Play 4.6) |
| 교육 영상 | **585편** 제작 (12주간 11회 촬영) |

반려동물학과 교수, 현직 훈련사와 함께 콘텐츠를 만들고 자문 평가를 받았으며, 동명대학교 · 신안산대학교 · 한국애견협회 · 케어해줄개와 업무협약(MOU)을 맺었습니다.

<table>
  <tr>
    <td align="center"><img src="images/mou/dongmyung.jpg" width="380" alt="동명대학교 MOU" /></td>
    <td align="center"><img src="images/mou/shinansan.jpg" width="380" alt="신안산대학교 MOU" /></td>
  </tr>
  <tr>
    <td align="center">동명대학교</td>
    <td align="center">신안산대학교</td>
  </tr>
  <tr>
    <td align="center"><img src="images/mou/kkc.jpg" width="380" alt="한국애견협회 MOU" /></td>
    <td align="center"><img src="images/mou/careheajulgae.jpg" width="380" alt="케어해줄개 MOU" /></td>
  </tr>
  <tr>
    <td align="center">한국애견협회</td>
    <td align="center">케어해줄개</td>
  </tr>
</table>

### 📰 언론 보도

<img src="images/press/busan-ilbo.jpg" width="480" alt="부산일보 멍코치 동명대 협력 기사" />

| 날짜 | 매체 | 기사 |
|---|---|---|
| 2026.10.26 | 서울신문 | [반려견 교육 사각지대 해소 나선 ‘멍코치’, 초보 보호자 위한 교육 가이드 공개](https://www.seoul.co.kr/news/economy/2026/10/26/20261026500117) |
| 2026.10.27 | E동아 | [초보 보호자도 쉽게 따라 하는 반려견 교육… ‘멍코치’, 단계별 커리큘럼 선보여](https://edu.donga.com/news/articleView.html?idxno=113211) |
| 2026.10.28 | 부산일보 | [동명대 애견미용·행동교육전공, AI 반려견 교육 플랫폼 ‘멍코치’와 협력](https://www.busan.com/view/busan/view.php?code=2026102817360576470) |
| 2026.10.28 | 데일리경제 | [멍코치, 동명대학교 반려동물케어학부와 산학협력 MOU 체결](https://www.kdpress.co.kr/news/articleView.html?idxno=209562) |
| 2026.10.28 | 대한경제 | [동명대, AI 반려견 교육 플랫폼과 산학협력… 실무역량 강화 (부산·경남 대학 브리핑)](https://www.dnews.co.kr/uhtml/view.jsp?idxno=202610281501429000597) |
| 2026.10.29 | 베리타스알파 | [동명대 애견미용/행동교육전공 AI 반려견 교육 플랫폼 '멍코치'와 산학 협력](https://www.veritas-a.com/news/articleView.html?idxno=634083) |

## 🤖 AI 행동 분석 품질 검증

AI 분석 결과를 실제 전문가 판단과 비교해 검증하고 개선했습니다.

1. **평가셋 구성**: 실제 사용자 영상과 별도 수집 영상으로 **66건** 평가셋을 만들었습니다.
2. **전문가 채점**: 반려동물학과 교수와 훈련사가 해석·솔루션·추천 항목을 점수로 매기고 보완 의견을 남겼습니다.
3. **개선과 재검증**: 낮은 점수와 의견을 중심으로 모델과 프롬프트를 바꾸고, 같은 영상으로 블라인드 비교한 뒤 운영에 반영했습니다.

| 지표 | 결과 |
|---|---|
| 전문가 채점 평균 | **4.78 / 5** (목표 4점) |
| 분석 시간 (중앙값) | 19.1초 → **11.6초** (39% 단축) |
| 출력 토큰 | 3,020개 → **1,620개** (46% 감소) |
| 건당 분석 원가 | **24% 절감** (같은 프롬프트 기준) |
| 전문가 상담이 필요한데 놓친 오판 | 6건 → **1건** |

## 🗓 진행 과정

| 날짜 | 내용 |
|---|---|
| 2026.06 | 보호자 설문 · 인터뷰로 문제 검증 |
| 2026.06.26 | AI·SW마에스트로 기획심의 발표 |
| 2026.09.13 | **iOS 출시** |
| 2026.09.19 | 중간 발표 |
| 2026.10.04 | **Android 출시** |
| 2026.10.16 ~ 10.23 | 보호자 베타테스트 |
| 2026.10.17 | UI/UX 개편 |
| 2026.10.27 | 커뮤니티 오픈 |
| 2026.11.16 | 훈련사 1:1 상담 오픈 |
| 2026.11.19 | 한국애견협회 업무협약 |
| 2026.11.20 ~ 11.21 | 메가주(일산 킨텍스) 부스 운영 |
| 2026.12.04 | 최종 발표 |

## 🛠 기술 스택과 시스템 구성

| 영역 | 기술 |
|---|---|
| App | React Native · Expo · TypeScript |
| Server | Java 25 · Spring Boot 4.1 · Spring Modulith · Spring Data JPA · QueryDSL · Flyway |
| Database | PostgreSQL (Amazon Aurora) |
| AI | Gemini API · Google Cloud Pub/Sub · Google Cloud Storage |
| Storage | Cloudflare R2 (이미지) · Google Cloud Storage (영상) |
| Payment | RevenueCat |
| Infra · Ops | AWS ECS · Terraform · GitHub Actions · Sentry · CloudWatch |
| Test · Docs | JUnit 5 · Testcontainers · ArchUnit · Spring REST Docs |

```mermaid
flowchart LR
    App["모바일 앱<br/>(React Native · Expo)"]
    Server["멍코치 서버<br/>(Spring Boot · AWS ECS)"]
    DB[("PostgreSQL<br/>(Aurora)")]
    R2["Cloudflare R2<br/>이미지"]
    GCS["Google Cloud Storage<br/>영상"]
    PubSub["Cloud Pub/Sub"]
    Gemini["Gemini<br/>영상 분석 · 플랜 생성"]
    RC["RevenueCat<br/>인앱 결제"]

    App -->|"REST API"| Server
    App -->|"presigned URL 직접 업로드"| R2
    App -->|"presigned URL 직접 업로드"| GCS
    App --> RC
    Server --> DB
    GCS -->|"업로드 완료 이벤트"| PubSub
    PubSub --> Server
    Server -->|"분석 · 플랜 생성 요청"| Gemini
```

AI 분석은 수십 초가 걸리기 때문에, 영상 업로드 완료 이벤트를 Pub/Sub으로 받아 비동기로 처리합니다. 이미지와 영상은 서버를 거치지 않고 앱이 스토리지에 직접 올립니다. 서버 설계는 [meongcoach-BE README](https://github.com/DaeSaBu/meongcoach-BE)에 자세히 정리했습니다.

## 📂 저장소 안내

| 저장소 | 설명 | 공개 |
|---|---|---|
| [meongcoach-BE](https://github.com/DaeSaBu/meongcoach-BE) | 백엔드 API 서버 (Spring Boot, 모듈러 모놀리스) | 공개 |
| meongcoach-FE | iOS · Android 앱 (React Native · Expo) | 비공개 |
| Infrastructure | 애플리케이션 설계 문서와 인프라 | 비공개 |
| meongcoach-intro | 랜딩 페이지 | 비공개 |
| meongcoach-kb | 교육 콘텐츠 제작용 지식 베이스 | 비공개 |
| LLM-Wiki | 팀 위키 | 비공개 |
| meongcoach-blog-auto-posting | 블로그 · 쓰레드 자동 포스팅 도구 | 비공개 |

## 👥 팀 소개

<table>
  <tr>
    <td align="center" width="240">
      <a href="https://github.com/hyeonZIP"><img src="https://github.com/hyeonZIP.png?size=200" width="110" alt="임재현" /></a><br/>
      <b>임재현</b><br/>
      <a href="https://github.com/hyeonZIP">@hyeonZIP</a><br/>
      <sub>PM · 백엔드</sub><br/>
      <sub>일정 관리, 서버 · AI · 결제</sub>
    </td>
    <td align="center" width="240">
      <a href="https://github.com/lucie-perusonari"><img src="https://github.com/lucie-perusonari.png?size=200" width="110" alt="박재성" /></a><br/>
      <b>박재성</b><br/>
      <a href="https://github.com/lucie-perusonari">@lucie-perusonari</a><br/>
      <sub>프런트엔드 · 인프라 · 마케팅</sub><br/>
      <sub>배포, 지표, 광고 · 베타 운영</sub>
    </td>
    <td align="center" width="240">
      <a href="https://github.com/yeolleb"><img src="https://github.com/yeolleb.png?size=200" width="110" alt="이호용" /></a><br/>
      <b>이호용</b><br/>
      <a href="https://github.com/yeolleb">@yeolleb</a><br/>
      <sub>기획 · 디자인 · 영업</sub><br/>
      <sub>기획, 디자인, 콘텐츠, 영업</sub>
    </td>
  </tr>
</table>

---

> 이 성과는 2026년도 과학기술정보통신부의 재원으로 정보통신기획평가원의 지원을 받아 수행된 결과물임(IITP-2026-AI·SW마에스트로과정)  
This work was supported by the Institute of Information & Communications Technology Planning & Evaluation(IITP)
grant funded by the Ministry of Science and ICT(MSIT) (IITP -2026 -AI·SW Maestro training course)
