<!-- portfolio:features:start -->
## 미래창업지원단 관리 시스템 — 창업지원단 웹사이트·사업비 관리

> 창업지원단 웹사이트와 Wave 창업팀 사업비(지원금·장학금) 집행·검증을 관리하는 웹 시스템임

대학 창업지원단의 운영자와 Wave 창업팀을 위해 센터 소개, 창업 프로그램, 공지·Q&A 게시판과 팀별 사업비 집행 관리를 한 시스템으로 묶었다. 사용자 사이트는 Next.js, API는 Express·MongoDB로 만들었고 역할(일반·Wave·관리자)별로 접근을 나눈다. 관리자용 예산 대시보드는 팀 유형별 예산을 배정하고 비목별 규정(건당 한도·총액 비율)을 넘는 집행에 경고를 띄운다. 별도로 Sequelize 기반 창업팀 자금 관리 대시보드와 공식 홈페이지 CMS 개편 작업 기록이 있다.

- **기간:** 2026.04.07 – 2026.09.10
- **형태:** 개인 프로젝트 · 대외활동
- **내 역할:** 설계·프론트엔드·백엔드·배포 설정 전담, 커밋 25/25
- **진행 상태:** 동작하는 프로토타입
- **저장소:** [yosei_venture_frontend](https://github.com/hyunsung213/yosei_venture_frontend) (프론트엔드) · [yonsei_venture_backend](https://github.com/hyunsung213/yonsei_venture_backend) (백엔드) · [yonsei_venture_dashboard_frontend](https://github.com/hyunsung213/yonsei_venture_dashboard_frontend) (프론트엔드) · [yonsei_venture_dashboard_backend](https://github.com/hyunsung213/yonsei_venture_dashboard_backend) (백엔드)
- **이 저장소:** 프론트엔드

### 주요 기능

#### 창업지원단 웹사이트

- **센터 소개 관리** — 인사말·비전·연혁·조직도·시설·오시는 길(Google 지도) 페이지를 제공한다. 내용은 키(where)별 JSON으로 저장되며 관리자가 화면의 편집기에서 바로 수정한다.
- **창업 프로그램 목록·달력** — 창업 프로그램을 페이지 단위 목록과 월간 달력으로 보여주고, 상세 화면에서 포스터·첨부파일·신청 링크·정원을 표시한다. 관리자는 포스터 1장과 첨부 10개까지 올려 프로그램을 등록·수정·삭제한다.
- **공지·언론보도** — Wave 사업 공지와 커뮤니티 공지를 나눠 게시하고 HWP·PDF·오피스 첨부파일을 붙인다. 언론보도는 대표 이미지와 함께 카드 목록으로 보여준다.
- **Q&A 게시판** — Wave 사업 Q&A와 커뮤니티 Q&A를 분리해 운영한다. 관리자가 답변을 입력하면 상태가 '답변 완료'로 바뀌고, 글에 댓글을 달 수 있다.
- **메인 화면** — 메인 화면에 최신 프로그램·공지 아카이브, 지원 절차, 진행 중인 프로그램 현황 섹션을 API 데이터로 보여준다.
- **회원·마이페이지** — 회원가입, 로그인, 이메일 찾기, 메일 링크로 하는 비밀번호 재설정, 로그인 상태 비밀번호 변경을 제공한다. 마이페이지에서 본인 정보를 수정한다.

#### Wave 팀 사업비 관리

- **팀 페이지·잔액 표시** — Wave 팀원은 팀 정보와 이미지를 편집하고, 최종 검수·승인된 사용액을 배정 잔고에서 뺀 남은 금액을 본다.
- **사용 내역 신청** — 사무용품·홍보물·회의비 등 6개 비목 중 하나를 골라 금액·용도와 집행 전후 증빙 파일을 올린다. 내역은 임시저장→신청→검토→증빙→검수 단계와 승인 상태로 관리되고, 입력 시 비목별 한도를 안내한다.
- **사용계획서 제출·승인** — 팀마다 엑셀 사용계획서 1건을 올리고 관리자가 승인·대기·반려로 상태를 바꾼다. 관리자는 전체 팀 또는 팀별로 계획서 수정 권한을 켜고 끈다.
- **관리자 팀·회원 관리** — 관리자 대시보드에서 팀을 만들어 회원을 배정하고, 팀별 계획서 상태를 확인하며, 회원 목록을 조회·수정·삭제한다.

#### 관리자 예산 대시보드

- **팀별 예산 요약** — 지원금·인재장학금을 상·하반기로 나눠 배정하고 팀별 확정 사용액과 잔액을 표로 보여준다. 팀 유형별 묶음, 팀명 검색, 요약 복사를 지원한다.
- **비목 규정 경고** — 사용 내역을 등록하면 건당 50만 원 미만, 사무용품 30%·회의비 15% 누적 한도, 재료비 1만 원 이상, 용역비 사전 협의 같은 규정을 검사해 경고를 붙인다.
- **하반기 예산 일괄 반영** — 확인 문구를 입력해야 실행되며, 모든 팀의 총액을 상반기+하반기 금액으로 한 번에 갱신한다(MongoDB 파이프라인 업데이트).
- **팀 정리·명단 가져오기** — 팀 이름으로 삭제하면 계획서·사용 내역·예산을 함께 지우고 다른 팀에 속하지 않은 회원만 삭제한다. 팀 명단 가져오기와 유형별 기본 예산 적용은 스크립트로 처리한다.

#### 창업팀 자금 관리 대시보드(별도 시스템)

- **유형·반기별 예산 자동 배정** — 팀을 만들면 팀 유형(Wave-혁신·Series·Lab·Local)과 반기에 맞는 지원금·인재장학금을 자동으로 넣고, 반기 전환 때 규칙대로 다시 설정한다.
- **지출 검증** — 집행 내역을 저장할 때 용도별 건당 한도와 지원금 대비 비율을 검사하고, 잔액을 넘는 지출은 거부한다.
- **집행 내역 조회·복사** — 용도·자금 종류·기간으로 집행 내역을 거르고, 엑셀에 붙여넣기 좋은 schema+rows 형식으로 내려준다. 팀 상세 화면에서 품명 검색과 클립보드 복사를 지원한다.
- **팀 목록·일괄 등록** — 등록 창업팀 목록을 검색하고 모달로 팀을 추가·수정·삭제한다. 팀분류·팀명 JSON으로 팀을 한꺼번에 등록하는 API와 스크립트가 있다.

#### 인증·보안·인프라

- **JWT 인증·계정 잠금** — 액세스 토큰과 해시로 저장하는 리프레시 토큰을 발급하고 로그아웃 때 폐기한다. 로그인 5회 실패 시 15분 잠그고, 가입 시 이메일·전화번호 형식과 비밀번호 강도를 검사한다.
- **역할별 접근 제어** — 일반·Wave·관리자 3개 역할을 두고, 프론트는 최소 역할(minRole)로 화면을 막으며, 예산 관리 API는 별도 관리자 토큰으로 보호한다.
- **파일 업로드** — 업로드 필드마다 확장자와 개수를 정해 받고, 깨진 한글 파일명을 복원해 저장한다. 초기 버전은 Cloudflare R2에, 현재 로컬 버전은 서버 디스크에 저장해 정적 경로로 제공한다.
- **Docker 배포 구성** — Nginx·MongoDB·API 3개 컨테이너 Compose 구성과 Rocky Linux 배포 가이드를 갖췄다. 자금 관리 대시보드는 PostgreSQL 컨테이너와 함께 띄운다.

#### 공식 홈페이지 개편

- **홈페이지 디자인 시안** — 메인·소개·사업 안내·미디어·공지·뉴스레터 6개 화면을 정적 HTML 시안으로 만들었다.
- **CMS 메뉴·페이지 개편** — 학교 CMS(JiniWorks XE)에서 대분류를 7개에서 5개로 줄이면서 세부 메뉴 34개는 옮겨서 보존하고, 5개 대분류 페이지에 시안 기반 본문과 자체 헤더를 넣었다.

### 구조

- 사용자 사이트: Next.js 16(App Router) + React 19 + Tailwind CSS + Axios — 센터 소개·프로그램·게시판·Wave 팀 화면, /api 요청을 백엔드로 rewrite
- 관리자 예산 대시보드: Next.js 15 단일 페이지(TSX) + 백엔드 내장 정적 관리자 클라이언트(/admin)
- 백엔드: Node.js + Express + Mongoose(MVC) — 13개 라우터(auth·user·team·program·notice·qa·news·place·comment·etc·plan·usage·admin), Multer 업로드, Nodemailer 메일
- DB: MongoDB(사용자·팀·프로그램·게시글·계획서·사용 내역·예산)
- 자금 관리 대시보드(별도): Next.js 16 + React 19 프론트, Express 5 + Sequelize 백엔드(SQLite 기본, Docker는 PostgreSQL)
- 배포 설정: Docker Compose(Nginx 리버스 프록시 + MongoDB + API), Rocky Linux 배포 가이드

### 기술 스택

`Next.js` · `React` · `TypeScript` · `Tailwind CSS` · `Node.js` · `Express` · `MongoDB` · `Mongoose` · `Sequelize` · `PostgreSQL` · `SQLite` · `JWT` · `Docker` · `Nginx`

<!-- portfolio:features:end -->

This is a [Next.js](https://nextjs.org) project bootstrapped with [`create-next-app`](https://nextjs.org/docs/app/api-reference/cli/create-next-app).

## Getting Started

First, run the development server:

```bash
npm run dev
# or
yarn dev
# or
pnpm dev
# or
bun dev
```

Open [http://localhost:3000](http://localhost:3000) with your browser to see the result.

You can start editing the page by modifying `app/page.tsx`. The page auto-updates as you edit the file.

This project uses [`next/font`](https://nextjs.org/docs/app/building-your-application/optimizing/fonts) to automatically optimize and load [Geist](https://vercel.com/font), a new font family for Vercel.

## Learn More

To learn more about Next.js, take a look at the following resources:

- [Next.js Documentation](https://nextjs.org/docs) - learn about Next.js features and API.
- [Learn Next.js](https://nextjs.org/learn) - an interactive Next.js tutorial.

You can check out [the Next.js GitHub repository](https://github.com/vercel/next.js) - your feedback and contributions are welcome!

## Deploy on Vercel

The easiest way to deploy your Next.js app is to use the [Vercel Platform](https://vercel.com/new?utm_medium=default-template&filter=next.js&utm_source=create-next-app&utm_campaign=create-next-app-readme) from the creators of Next.js.

Check out our [Next.js deployment documentation](https://nextjs.org/docs/app/building-your-application/deploying) for more details.
