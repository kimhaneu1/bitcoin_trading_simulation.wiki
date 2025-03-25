src/
├── app/               // Next.js App Router 진입점 (pages 대체)
│   ├── layout.tsx     // 전체 앱 공통 레이아웃
│   ├── page.tsx       // 루트 메인 페이지 (ex. 로그인, 랜딩 등)
│   ├── dashboard/     // 시세 보기, 사용자 대시보드
│   ├── trade/         // 거래 기능 (매수/매도)
│   ├── portfolio/     // 보유 자산 보기
│   ├── settings/      // 사용자 설정
│   └── api/           // 서버 API 라우트 (Next.js route handlers)
│       ├── coins/     // 업비트 시세 연동
│       ├── auth/      // 로그인/회원가입
│       ├── trade/     // 거래 로직 처리
│       ├── user/      // 사용자 정보
│       └── portfolio/ // 포트폴리오 연동
├── components/        // 재사용 가능한 UI 컴포넌트
│   ├── Header.tsx
│   ├── Sidebar.tsx
│   ├── Chart.tsx
│   └── OrderForm.tsx
├── lib/               // 외부 API 연동, 유틸 함수, Prisma client 등
│   ├── prisma.ts      // Prisma 클라이언트 인스턴스
│   ├── upbit.ts       // 업비트 API 호출 함수
│   └── utils.ts       // 기타 유틸 함수
├── styles/            // 전역 스타일 / Tailwind 설정 등
│   └── globals.css
├── types/             // TypeScript 인터페이스/타입 정의
│   └── index.ts
