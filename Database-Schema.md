<html>
<body>
<!--StartFragment--><html><head></head><body><h1>비트코인 모의투자 웹페이지 데이터베이스 모델 설명</h1>
<p>이 문서는 비트코인 모의투자 웹페이지를 위한 데이터베이스 스키마를 설명합니다. PostgreSQL 데이터베이스와 Prisma ORM을 사용하여 구현되었습니다.</p>
<h2>데이터베이스 모델 구조</h2>

모델 | 설명 | 주요 필드 | 관계
-- | -- | -- | --
User | 사용자 계정 정보 | id, username, email, password, balance | Portfolio, Trade, Order와 1:N 관계
Portfolio | 사용자의 코인 보유 정보 | userId, coinId, quantity, avgPrice | User와 N:1 관계
Trade | 체결된 거래 내역 | userId, coinId, type, quantity, price, fee | User와 N:1 관계, Order와 N:1 관계
Order | 주문 정보 (미체결 포함) | userId, coinId, type, orderType, quantity, price | User와 N:1 관계, Trade와 1:N 관계
MarketData | 코인 시장 데이터 캐싱 | coinId, currentPrice, high24h, low24h | 관계 없음


<h2>모델 상세 설명</h2>
<h3>User 모델</h3>
<p>사용자 계정과 관련된 모든 정보를 저장합니다. 각 사용자는 고유한 사용자명과 이메일을 가지며, 초기 잔액 1,000만원이 지급됩니다.</p>
<h3>Portfolio 모델</h3>
<p>사용자가 보유한 각 코인의 정보를 저장합니다. 한 사용자가 같은 코인에 대해 여러 포트폴리오를 가질 수 없도록 <code>userId</code>와 <code>coinId</code>의 조합은 고유해야 합니다. 평균 매수가와 보유 수량은 거래가 발생할 때마다 업데이트됩니다.</p>
<h3>Trade 모델</h3>
<p>모든 거래 내역을 기록합니다. 각 거래는 매수(BUY) 또는 매도(SELL) 유형을 가지며, 거래량, 가격, 수수료, 총액 등의 정보를 포함합니다. 주문(Order)과 연결될 수 있습니다.</p>
<h3>Order 모델</h3>
<p>사용자의 주문 정보를 저장합니다. 주문은 시장가(MARKET) 또는 지정가(LIMIT) 방식으로 이루어질 수 있으며, 주문 상태는 대기중(PENDING), 부분 체결(PARTIAL), 완료(COMPLETED), 취소(CANCELLED) 중 하나입니다.</p>
<h3>MarketData 모델</h3>
<p>실시간 시장 데이터를 캐싱하여 서버 부하를 줄이고 API 호출 횟수를 최소화합니다. 각 코인의 현재 가격, 24시간 최고가/최저가, 거래량, 변동률 등을 저장합니다.</p>
<h2>데이터 관계 흐름</h2>
<ol>
<li>사용자(User)는 여러 개의 포트폴리오(Portfolio)를 가질 수 있습니다.</li>
<li>사용자는 여러 주문(Order)을 생성할 수 있습니다.</li>
<li>주문이 체결되면 거래(Trade) 기록이 생성됩니다.</li>
<li>주문은 여러 거래로 나눠질 수 있습니다(부분 체결의 경우).</li>
<li>포트폴리오는 거래 내역을 기반으로 업데이트됩니다.</li>
</ol>
<h2>구현 시 고려사항</h2>
<ol>
<li><strong>트랜잭션 관리</strong>: 주문 생성, 체결, 잔액 변경, 포트폴리오 업데이트는 모두 하나의 트랜잭션으로 처리되어야 합니다.</li>
<li><strong>인덱싱</strong>: 조회 성능을 위해 <code>userId</code>, <code>coinId</code> 등 자주 사용되는 필드에 인덱스를 생성해야 합니다.</li>
<li><strong>데이터 정합성</strong>: 사용자 잔액과 포트폴리오 가치의 합은 항상 일관되게 유지되어야 합니다.</li>
<li><strong>보안</strong>: 비밀번호는 반드시 해시화하여 저장해야 합니다.</li>
<li><strong>시장 데이터 갱신</strong>: <code>MarketData</code> 모델은 주기적으로 업비트 API에서 최신 정보를 가져와 업데이트해야 합니다.</li>
</ol></body></html><!--EndFragment-->
</body>
</html>