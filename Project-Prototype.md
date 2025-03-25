# 비트코인 모의투자 웹페이지 프로토타입 계획서

## 1. 프로젝트 개요

비트코인 모의투자 플랫폼은 사용자가 실제 자금을 사용하지 않고 비트코인 거래를 연습할 수 있는 웹 애플리케이션입니다. 업비트 API를 통해 실시간 시세를 제공하고, 사용자는 가상 자금으로 매수/매도를 경험하며 투자 전략을 테스트할 수 있습니다.

## 2. 기술 스택

- **프런트엔드**: Next.js, TypeScript, Tailwind CSS
- **백엔드**: Next.js API Routes
- **데이터베이스**: PostgreSQL (Prisma ORM 활용)
- **API 연동**: 업비트 API
- **차트 라이브러리**: TradingView Lightweight Charts 또는 Recharts
- **상태 관리**: React Context API 또는 Zustand
- **인증**: NextAuth.js

## 3. 주요 기능

### 3.1 사용자 관리
- 회원가입/로그인/로그아웃
- 사용자 프로필 관리
- 초기 가상 자금 지급 (예: 10,000,000원)

### 3.2 시세 정보
- 업비트 API를 활용한 실시간 비트코인 시세 표시
- 24시간 변동률, 고가/저가 정보 제공
- 주요 코인 시세 리스트 제공

### 3.3 차트 분석
- 캔들스틱 차트 구현 (1분, 5분, 15분, 1시간, 4시간, 일봉)
- 거래량 지표 표시
- 기본적인 기술적 분석 도구 제공 (이동평균선 등)

### 3.4 모의투자 기능
- 시장가/지정가 주문 기능
- 현재 보유 자산 현황 표시
- 미체결 주문 관리
- 주문 이력 조회
- 수수료 계산 및 표시 (업비트 실제 수수료율 적용)

### 3.5 성과 분석
- 수익률 통계
- 거래 기록 분석
- 손익 그래프
- 투자 성과 리포트

## 4. 데이터베이스 스키마 설계

### User 테이블
```prisma
model User {
  id        String   @id @default(uuid())
  email     String   @unique
  password  String
  name      String?
  balance   Float    @default(10000000) // 초기 자금 1천만원
  createdAt DateTime @default(now())
  updatedAt DateTime @updatedAt
  portfolios Portfolio[]
  trades     Trade[]
}
```

### Portfolio 테이블
```prisma
model Portfolio {
  id       String @id @default(uuid())
  userId   String
  user     User   @relation(fields: [userId], references: [id])
  coinId   String // 예: 'BTC'
  quantity Float
  avgPrice Float
  createdAt DateTime @default(now())
  updatedAt DateTime @updatedAt
}
```

### Trade 테이블
```prisma
model Trade {
  id         String  @id @default(uuid())
  userId     String
  user       User    @relation(fields: [userId], references: [id])
  coinId     String  // 예: 'BTC'
  type       String  // 'BUY' or 'SELL'
  quantity   Float
  price      Float
  fee        Float
  total      Float
  status     String  @default("COMPLETED") // 'PENDING', 'COMPLETED', 'CANCELLED'
  createdAt  DateTime @default(now())
  completedAt DateTime?
}
```

## 5. 페이지 구성

### 5.1 메인 페이지
- 로그인/회원가입 링크
- 주요 코인 시세 정보
- 서비스 소개

### 5.2 대시보드 페이지
- 현재 자산 요약
- 보유 중인 코인 목록
- 최근 거래 기록
- 성과 그래프

### 5.3 거래 페이지
- 실시간 시세 차트
- 매수/매도 주문 양식
- 미체결 주문 목록
- 주문 내역

### 5.4 포트폴리오 페이지
- 자산 분포 차트
- 수익률 통계
- 거래 기록 필터링 및 검색
- 성과 분석 리포트

### 5.5 설정 페이지
- 사용자 정보 관리
- 알림 설정
- 보안 설정

## 6. API 설계

### 6.1 외부 API
- 업비트 API를 활용한 시세 조회
  - WebSocket을 통한 실시간 시세 업데이트
  - REST API를 통한 과거 데이터 조회

### 6.2 내부 API 엔드포인트
- `/api/auth` - 인증 관련 API
- `/api/user` - 사용자 정보 관리
- `/api/market` - 시장 데이터 캐싱 및 제공
- `/api/trade` - 모의 거래 처리
- `/api/portfolio` - 포트폴리오 정보 제공
- `/api/analytics` - 거래 분석 데이터 제공

## 7. 주요 컴포넌트

### 7.1 레이아웃 컴포넌트
- `Header` - 네비게이션 및 사용자 정보
- `Sidebar` - 메뉴 및 요약 정보
- `Footer` - 서비스 정보 및 링크

### 7.2 공통 컴포넌트
- `CoinPrice` - 코인 가격 표시
- `PriceChange` - 가격 변동 표시
- `CandlestickChart` - 캔들스틱 차트
- `OrderForm` - 주문 양식
- `AssetSummary` - 자산 요약
- `TradeHistory` - 거래 내역

## 8. 수수료 모델

업비트의 실제 수수료 모델을 적용합니다:
- 거래 수수료: 0.05% (메이커/테이커)
- 입출금 수수료: 코인별 차등 적용

## 9. 개발 단계

### 9.1 초기 설정 (1주)
- 프로젝트 구조 설정
- 데이터베이스 스키마 구현
- 기본 레이아웃 구성

### 9.2 핵심 기능 개발 (2주)
- 사용자 인증 구현
- 업비트 API 연동
- 기본 거래 기능 구현

### 9.3 UI/UX 개선 (1주)
- 반응형 디자인 적용
- 차트 컴포넌트 최적화
- 사용자 경험 개선

### 9.4 테스트 및 배포 (1주)
- 통합 테스트
- 버그 수정
- 최종 배포

## 10. 추가 고려 사항

### 10.1 확장성
- 다양한 코인 추가 지원
- 다른 거래소 API 통합 가능성
- 고급 거래 기능 (스탑 로스, 익절 등)

### 10.2 성능 최적화
- 실시간 데이터 처리 최적화
- 서버 사이드 렌더링 활용
- 캐싱 전략 수립

### 10.3 보안
- API 키 관리
- 사용자 데이터 보호
- 권한 관리

## 11. 결론

이 프로토타입은 Next.js, TypeScript, PostgreSQL을 활용하여 업비트 API 기반의 비트코인 모의투자 플랫폼을 구현하는 방안을 제시합니다. 실시간 시세 정보, 차트 분석, 모의 거래 기능, 수수료 계산, 성과 분석 등 핵심 기능을 통해 사용자가 실제 투자 위험 없이 가상 환경에서 비트코인 거래를 경험할 수 있습니다.