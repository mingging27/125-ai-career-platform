<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:FFB347,100:FF7A59&height=200&section=header&text=125%20%EC%9D%BC%EC%9D%B4%EC%9A%94!&fontSize=46&fontColor=ffffff&desc=%EA%B2%BD%EB%A0%A5%20%EB%8B%A8%EC%A0%88%20%EC%A4%91%EC%9E%A5%EB%85%84%EC%9D%84%20%EC%9C%84%ED%95%9C%20AI%20%EC%BB%A4%EB%A6%AC%EC%96%B4%20%ED%94%8C%EB%9E%AB%ED%8F%BC&descSize=18&descAlignY=72" width="100%"/>

**한 번 더 시작해, 두 번째 기회를, 다섯 가지 가능성으로**

덕성여대 개발 동아리 Corner 4기 정규 프로젝트 · 팀 솔브잇(SolveIt)

<br/>

<img src="https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black"/>
<img src="https://img.shields.io/badge/MUI-007FFF?style=flat-square&logo=mui&logoColor=white"/>
<img src="https://img.shields.io/badge/styled--components-DB7093?style=flat-square&logo=styledcomponents&logoColor=white"/>
<img src="https://img.shields.io/badge/Axios-5A29E4?style=flat-square&logo=axios&logoColor=white"/>
<img src="https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white"/>
<img src="https://img.shields.io/badge/Express-000000?style=flat-square&logo=express&logoColor=white"/>
<img src="https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white"/>
<img src="https://img.shields.io/badge/OpenAI%20API-412991?style=flat-square&logo=openai&logoColor=white"/>

</div>

<br/>

## 📌 프로젝트 개요

| 항목 | 내용 |
| :-- | :-- |
| **기간** | 2025.05 ~ 2025.08 (개발 2025.05.12 ~ 2025.08.22, 최종발표 2025.08.20) |
| **소속** | 덕성여자대학교 개발 동아리 Corner 4기 정규 프로젝트 1팀 |
| **팀 구성** | 5명 (PM·백엔드 1, 백엔드 2, 프론트엔드 1, 디자인·프론트엔드 1) |
| **내 역할** | **프론트엔드** · AI 이력서 리터칭 기능, 회원가입·로그인, 공통 헤더·목록 컴포넌트 · 최종발표회 발표 |
| **원본 레포** | [koh0074/125](https://github.com/koh0074/125) (팀 레포, 이 레포는 포크) |

<br/>

## 💡 기획 배경

새 일자리를 찾는 중장년층은 많지만, 기존 일자리 플랫폼은 대부분 청년층을 대상으로 해요. 중장년이 참여할 수 있는 교육이나 맞춤 지원 정보는 직접 찾아다녀야 하고, 경력 단절 기간은 서류에서 약점이 되기 쉬워요.

**125 일이요!** 는 디지털이 낯선 부모님 세대도 쉽게 정보를 얻고 이력서 작성에 도움을 받을 수 있도록, AI로 이력서를 다듬고 면접 예상 질문을 뽑고 중장년에게 맞는 채용·교육 정보를 한곳에 모은 서비스예요.

<br/>

## 🗓️ 진행 과정

| 기간 | 내용 |
| :-- | :-- |
| 2025.05.08 | 주제 회의, 기능 분담 |
| 2025.05.15 ~ 05.24 | Figma로 UI 디자인 (5/24 디자인 피드백) |
| 2025.05.25 ~ 07.20 | React로 프론트엔드 화면 개발, 7/20 프론트 코드 통합 |
| 2025.07.21 ~ 08.20 | 백엔드 API 연동 |
| 2025.08.20 | Corner 정규 프로젝트 최종발표회 발표·시연 |

## ✨ 주요 기능

| 기능 | 설명 |
| :-- | :-- |
| 📝 **AI 이력서 리터칭** | 5단계로 이력서를 작성하고, AI가 부족한 부분과 경력 단절 보완 방법을 피드백 |
| 🎤 **면접 예상 질문** | 완성한 이력서를 바탕으로 AI가 예상 질문과 답변 방향을 추천 |
| 💼 **구인·구직 게시판** | 중장년 대상 채용 공고 목록·상세 |
| 📊 **정보 게시판** | 취업 시장 트렌드, 중장년 직무 추천, 디지털 기술 교육 정보 (크롤링) |
| 💬 **커뮤니티** | 구직 후기·꿀팁 글쓰기, 댓글·좋아요·스크랩 |
| 👤 **마이페이지** | 프로필, 지원 현황, 스크랩한 게시물, 계정 관리 |

<br/>

## 🙋‍♀️ 내가 맡은 부분

> 프론트엔드 최종 코드(`app-125/src`) 약 8,500줄 중 **약 4,400줄(52%)** 이 제 커밋이에요. (`git blame` 기준)<br/>
> 팀 레포 커밋 119개 중 32개 · 2025.06.20 ~ 2025.08.22

**1. AI 이력서 리터칭 (기획·UI 디자인부터 담당)**
- 로그인·회원가입, 이력서 생성·조회·목록 화면을 Figma로 직접 디자인 (알바몬·알바천국 참고)
- 이력서 작성 1~5단계 페이지 (`Create1~5`): 입력할 정보가 많아 **멀티 스텝 폼**으로 설계, `react-step-progress-bar`로 진행률 표시
  - 회원 정보 → 학력·경력 → 희망 근무 지역·직종 → 자격증·어학 성적 → 자기소개 순서로 나눠 입력 부담을 줄임
  - 회원 정보 불러오기 API로 이름·연락처 등을 자동으로 채움
- 이력서 목록·상세 조회·수정·삭제 (`ResumeList`, `Detail`, `Edit`)
- 이력서 상세 화면의 **AI 피드백**과 **면접 예상 질문** 영역 (`Question`, `Recommend`), `framer-motion`으로 질문 카드 애니메이션
- 이력서 작성 예시 페이지 (`Example`)
- 이력서 생성·수정·조회·삭제, AI 피드백 API 연동 (axios)

**2. 회원 인증**
- 회원가입·로그인 화면과 API 연동, 로그아웃, 토큰이 없을 때 이력서 작성 접근 막기

**3. 공통 UI**
- 공통 헤더, 목록 공통 컴포넌트 (`List`, `ListContent`): 이력서·예상 질문 목록에서 타입만 바꿔 재사용, MUI Pagination 적용

**4. 통합·마무리 (최종발표 직전)**
- 커뮤니티·정보 게시판 스크랩 생성·삭제·여부 확인, 좋아요 상태 보정
- 메인페이지 이력서 경로, 트렌드 상세, 회원정보 수정 시 전화번호 오류 등 버그 수정

**5. 최종발표회 발표** (2025.08.20, 발표자 2명 중 1명)

<br/>

## 🖥️ 구현 화면 (내가 맡은 부분)

| 로그인 | 회원가입 |
| :--: | :--: |
| <img src="docs/screenshots/01-login.png" width="400"/> | <img src="docs/screenshots/02-signup.png" width="400"/> |
| **이력서 목록** | **이력서 작성 1단계 (회원 정보)** |
| <img src="docs/screenshots/03-resume-list.png" width="400"/> | <img src="docs/screenshots/04-resume-create-1.png" width="400"/> |
| **이력서 작성 2단계 (학력·경력)** | **이력서 작성 3단계 (희망 근무 조건)** |
| <img src="docs/screenshots/05-resume-create-2.png" width="400"/> | <img src="docs/screenshots/06-resume-create-3.png" width="400"/> |
| **이력서 작성 5단계 (자기소개)** | **이력서 상세 조회** |
| <img src="docs/screenshots/07-resume-create-5.png" width="400"/> | <img src="docs/screenshots/08-resume-detail.png" width="400"/> |
| **AI 피드백 (잘된 부분·부족한 부분)** | **AI 면접 예상 질문** |
| <img src="docs/screenshots/09-ai-feedback.png" width="400"/> | <img src="docs/screenshots/10-interview-questions.png" width="400"/> |
| **강점·약점, 추천 키워드** | |
| <img src="docs/screenshots/11-strength-keywords.png" width="400"/> | |

<details>
<summary><b>전체 화면 구성과 담당</b></summary>

| 구분 | 화면 | 담당 |
| :-- | :-- | :-- |
| 인증 | 회원가입 · 로그인 | 박민주 |
| 이력서 | 이력서 목록 · 작성 1~5단계 · 상세(AI 피드백, 예상 질문) · 수정 · 작성 예시 | 박민주 |
| 메인 | 메인페이지 | 강효정 |
| 구인·구직 | 채용 공고 목록 · 상세 | 강효정 |
| 정보 게시판 | 취업 시장 트렌드 · 중장년 직무 추천 · 디지털 기술 교육 | 강효정 |
| 커뮤니티 | 글 목록 · 작성 · 조회 · 수정 | 강효정 |
| 마이페이지 | 프로필 · 지원 현황 · 스크랩 · 계정 관리 | 강효정 |

</details>

<br/>

## 🛠️ 기술 스택

| 분야 | 사용 기술 |
| :-- | :-- |
| **Frontend** | React 19, React Router 7, MUI, styled-components, axios, framer-motion |
| **Backend** | Node.js, Express, Sequelize, MySQL, JWT |
| **AI·데이터** | OpenAI API (이력서 피드백·예상 질문), Puppeteer (교육·채용 정보 크롤링) |
| **협업** | GitHub, Notion, Figma, Discord |

<br/>

## 👥 팀원

| <img src="https://github.com/gcongK.png" width="90"/> | <img src="https://github.com/sksmsyena.png" width="90"/> | <img src="https://github.com/koh0074.png" width="90"/> | <img src="https://github.com/mingging27.png" width="90"/> | <img src="https://github.com/ahyohyo.png" width="90"/> |
| :--: | :--: | :--: | :--: | :--: |
| 김가빈 | 정예나 | 고화현 | **박민주** | 강효정 |
| PM · Backend | Backend | Backend | **Frontend** | Design · Frontend |
| [@gcongK](https://github.com/gcongK) | [@sksmsyena](https://github.com/sksmsyena) | [@koh0074](https://github.com/koh0074) | [@mingging27](https://github.com/mingging27) | [@ahyohyo](https://github.com/ahyohyo) |
| 크롤링, AI 피드백 구조화, 스크랩 | 회원·이력서 API | 커뮤니티·마이페이지 API, 레포 관리 | 이력서·인증 화면, API 연동 | 디자인, 게시판·커뮤니티·마이페이지 화면 |

<br/>

## 📁 폴더 구조

```
125
├── app-125/          # React 프론트엔드
│   └── src/
│       ├── pages/    # resume, community, infoboard, mypage, recruit, Login, Signup
│       ├── components/
│       └── api/
└── server/           # Express 백엔드
    ├── routes/ controllers/ services/ models/
    └── utils/crawler/
```

## ▶️ 실행 방법

```bash
# 백엔드 (MySQL, OpenAI API 키 등 .env 필요)
cd server && npm install && node app.js

# 프론트엔드
cd app-125 && npm install && npm start
```

<br/>

## 💬 최종발표 피드백과 회고

**받은 피드백**
- 중장년층 대상 서비스인데 글씨가 작다.
- 시연에서는 회원가입·로그인을 생략하고 핵심 기능을 자세히 보여주는 편이 좋다.
- 직접 배포까지 해보면 좋겠다.
- 다른 서비스와의 차별점은 표보다 어떤 점에서 나은지 설명하는 편이 낫다.

**배운 점**
- 이전 프로젝트에서는 Spring 백엔드와 협업했는데, 이번에는 Node.js 백엔드와 처음으로 API 연동을 끝까지 해냈어요.
- 입력 항목이 많은 화면을 멀티 스텝 폼과 공통 컴포넌트로 나눠 관리하는 방법을 익혔어요.

<br/>

## 🗂️ 기록

- 노션 팀 페이지: 회의록, 기능 분담(5/19), API 명세, 프론트 화면별 진행표
- Corner 공유 드라이브: 발표 자료·피드백 요청서(2025.08.17), 최종발표회 영상(2025.08.20), 월간 회고록
- 블로그: 정규 프로젝트 후기 (2025.08.24)
