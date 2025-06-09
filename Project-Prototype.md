<html>
<body>
<!--StartFragment--><html><head></head><body><h1>📘 모의투자 서비스 개발 계획서</h1>
<h2>🌟 프로젝트 개요</h2>
<ul>
<li>
<p><strong>목표</strong>: 한국 사용자들을 위한 실시간 암호화폐 모의투자 웹 애플리케이션 제작</p>
</li>
<li>
<p><strong>호출 기능</strong>:</p>
<ul>
<li>
<p>실시간 시세 기반 가상 매수/매도 기능</p>
</li>
<li>
<p>수수료(업비트 기준 0.05%) 반영한 수익률 계산</p>
</li>
<li>
<p>포트폴리오 및 결제 내역 관리</p>
</li>
<li>
<p>차트 시각화 및 투자 랭킹 시스템</p>
</li>
</ul>
</li>
</ul>
<h2>🔧 기술 스택</h2>
<h3>프론트엔드</h3>
<ul>
<li>
<p><strong>프레임워크</strong>: Next.js (React, TypeScript)</p>
</li>
<li>
<p><strong>스타일링</strong>: Tailwind CSS</p>
</li>
<li>
<p><strong>상태 관리</strong>: React Context 또는 Zustand (추후 결정)</p>
</li>
<li>
<p><strong>차트 라이브러리</strong>: Recharts 또는 Coin chart.js</p>
</li>
<li>
<p><strong>데이터 저장 (초기)</strong>: localStorage</p>
</li>
<li>
<p><strong>서버리스 확장 고려</strong>: Supabase, Firebase 등</p>
</li>
</ul>
<h3>백엔드</h3>
<ul>
<li>
<p><strong>프레임워크</strong>: Spring Boot (Java 21)</p>
</li>
<li>
<p><strong>데이터베이스</strong>: MySQL + JPA(Hibernate)</p>
</li>
<li>
<p><strong>API 문서화</strong>: Springdoc OpenAPI + Swagger UI</p>
</li>
<li>
<p><strong>보안 및 인증</strong>: Spring Security + JWT (사용자 인증 및 인가 계획 포함)</p>
</li>
<li>
<p><strong>업비트 API 연동</strong>: Spring WebClient 사용한 REST &amp; WebSocket 연동</p>
</li>
<li>
<p><strong>배포 환경</strong>: AWS EC2 기반 수동 배포 (Swagger 접속 확인: <a href="http://13.125.210.125:8080/swagger-ui/index.html">http://13.125.210.125:8080/swagger-ui/index.html</a>)</p>
</li>
</ul>
<h2>📖 주요 기능 상세</h2>
<h3>1. 시세 조회</h3>
<ul>
<li>
<p>업비트 REST API로 가격 및 변동률 정보 가져오기</p>
</li>
<li>
<p><code inline="">/api/upbit/ticker</code> 엔드포인트 구성</p>
</li>
</ul>
<h3>2. 가상 매수/매도 시뮬레이션</h3>
<ul>
<li>
<p>입력된 가격/수량으로 매수/매도 시뮬레이션 수행</p>
</li>
<li>
<p>수수료 자동 계산 (0.05%)</p>
</li>
<li>
<p>체결가 기준으로 수익률 계산 및 기록</p>
</li>
</ul>
<h3>3. 포트폴리오 관리</h3>
<ul>
<li>
<p>보유 자산, 평균단가, 평가금액, 손익률 등 계산</p>
</li>
<li>
<p>가상 잔고 설정 기능 (예: 초기 1,000,000 KRW)</p>
</li>
<li>
<p>매매 내역 목록화</p>
</li>
</ul>
<h3>4. 실시간 체결 데이터</h3>
<ul>
<li>
<p>업비트 WebSocket API를 활용한 실시간 체결 정보 수신</p>
</li>
<li>
<p>실시간 반영된 가격으로 매매 타이밍 분석 가능</p>
</li>
</ul>
<h3>5. 체튼 및 시각화</h3>
<ul>
<li>
<p>Coin chart.js 또는 Recharts 활용 예정</p>
</li>
<li>
<p>일별 수익률, 누적 수익률 등 시각화</p>
</li>
</ul>
<h3>6. 투자 랭킹 시스템</h3>
<ul>
<li>
<p>사용자 간 수익률 비교</p>
</li>
<li>
<p>상위 랭커 표시 (local 기준 또는 추후 사용자 인증 도입 시 글로벌 랭킹 고려)</p>
</li>
</ul>
<h2>폴더 구조 예시</h2>
<pre><code>/src
├── components
│   ├── TickerCard.tsx
│   ├── Portfolio.tsx
│   └── TradeModal.tsx
├── pages
│   ├── index.tsx
│   └── api
│       └── upbit
│           ├── ticker.ts
│           ├── orderbook.ts
│           └── websocket.ts
├── utils
│   ├── feeCalculator.ts
│   └── upbitApi.ts
├── types
│   └── trade.ts
</code></pre>
<h2>✅ 개발 단계 계획</h2>

단계 | 내용 | 기간
-- | -- | --
1단계 | 프로젝트 초기 구조 설정 (Next.js, Tailwind 세팅) | 1일
2단계 | 업비트 API 연동 및 시세 조회 기능 구현 | 1~2일
3단계 | 매수/매도 시뮬레이션 + 수수료 계산 로직 | 2일
4단계 | 포트폴리오 및 거래 내역 관리 | 2일
5단계 | 실시간 WebSocket 체결 데이터 연동 | 2~3일
6단계 | UI 개선 및 차트 시각화 | 2일
7단계 | 투자 랭킹 시스템 및 리팩토링 | 2일


<h2>🤐 확장 아이디어</h2>
<ul>
<li>
<p>로그인 + 사용자 인증 (Firebase Auth 등)</p>
</li>
<li>
<p>서버리스 DB를 통한 유저별 기록 저장</p>
</li>
<li>
<p>트레이딩 전략 백테스트 기능</p>
</li>
<li>
<p>모바일 앱 대응 (React Native 또는 PWA)</p>
</li>
</ul></body></html><!--EndFragment-->
</body>
</html>