<html>
<body>
<!--StartFragment--><html><head></head><body><h1>🖼️ 화면 설계서 (모의투자 웹앱)</h1>
<blockquote>
<p>Figma 없이 GitHub Wiki에서 UI를 텍스트 기반으로 설계합니다.</p>
</blockquote>
<hr>
<h2>📱 주요 화면 목록</h2>
<h3>1. 📊 대시보드 (홈)</h3>
<ul>
<li>
<p><strong>URL</strong>: <code inline="">/</code></p>
</li>
<li>
<p><strong>구성 요소</strong>:</p>
<ul>
<li>
<p>상단: 내 총자산, 수익률</p>
</li>
<li>
<p>시세 카드 (보유 중인 코인 위주)</p>
</li>
<li>
<p>실시간 체결 로그 (최신 거래 5건)</p>
</li>
<li>
<p>"매수하기", "매도하기" 버튼</p>
</li>
</ul>
</li>
</ul>
<hr>
<h3>2. 💸 매수/매도 모달</h3>
<ul>
<li>
<p><strong>트리거</strong>: 대시보드에서 매수/매도 버튼 클릭</p>
</li>
<li>
<p><strong>구성 요소</strong>:</p>
<ul>
<li>
<p>현재 시세 표시</p>
</li>
<li>
<p>입력 폼 (수량, 금액 입력 가능)</p>
</li>
<li>
<p>예상 수수료 및 체결 금액 미리보기</p>
</li>
<li>
<p>"매수" 또는 "매도" 버튼 (확정)</p>
</li>
<li>
<p>거래 실행 시 확인 모달</p>
</li>
</ul>
</li>
</ul>
<hr>
<h3>3. 📁 포트폴리오</h3>
<ul>
<li>
<p><strong>URL</strong>: <code inline="">/portfolio</code></p>
</li>
<li>
<p><strong>구성 요소</strong>:</p>
<ul>
<li>
<p>자산 리스트 (코인별 보유 수량, 평가금액, 평균단가, 수익률)</p>
</li>
<li>
<p>전체 수익률 요약 그래프</p>
</li>
<li>
<p>정렬 기능 (수익률순, 보유량순 등)</p>
</li>
</ul>
</li>
</ul>
<hr>
<h3>4. 📈 차트 및 기록</h3>
<ul>
<li>
<p><strong>URL</strong>: <code inline="">/history</code></p>
</li>
<li>
<p><strong>구성 요소</strong>:</p>
<ul>
<li>
<p>기간별 수익률 차트 (일/주/월)</p>
</li>
<li>
<p>매수/매도 내역 테이블 (날짜, 코인, 수량, 단가, 수익률 등)</p>
</li>
<li>
<p>CSV 다운로드 버튼</p>
</li>
</ul>
</li>
</ul>
<hr>
<h3>5. 🏆 랭킹</h3>
<ul>
<li>
<p><strong>URL</strong>: <code inline="">/ranking</code></p>
</li>
<li>
<p><strong>구성 요소</strong>:</p>
<ul>
<li>
<p>사용자 수익률 랭킹 테이블 (닉네임, 총 수익률, 보유 자산)</p>
</li>
<li>
<p>내 순위 하이라이트</p>
</li>
<li>
<p>비로그인 상태면 "임시 사용자"로 표시</p>
</li>
</ul>
</li>
</ul>
<hr>
<h3>6. ⚙️ 설정</h3>
<ul>
<li>
<p><strong>URL</strong>: <code inline="">/settings</code></p>
</li>
<li>
<p><strong>구성 요소</strong>:</p>
<ul>
<li>
<p>초기 자산 설정 (예: 1,000,000 KRW)</p>
</li>
<li>
<p>데이터 초기화 버튼</p>
</li>
<li>
<p>다크모드 스위치</p>
</li>
</ul>
</li>
</ul>
<hr>
<h2>📅 개발 스케줄 기준 화면 리스트</h2>

주차 | 작업 내용 | 포함되는 화면
-- | -- | --
1주차 | 기본 구조 세팅, 시세 조회 API 연동 | 대시보드, 매수/매도 모달
2주차 | 포트폴리오 관리 로직 구현 | 포트폴리오
3주차 | 실시간 체결 반영 및 수익률 계산 | 대시보드, 차트/기록
4주차 | 차트 시각화, 거래 내역 테이블 구현 | 기록
5주차 | 랭킹 시스템, 정렬/필터 기능 추가 | 랭킹
6주차 | 설정 페이지, 다크모드, 리팩토링 | 설정, 전체 UI 다듬기


<hr>
<blockquote>
<p>작성일: 2025-03-26<br>
작성자: ChatGPT (사용자 요청에 따라 텍스트 기반 UI 설계 제공)</p>
</blockquote></body></html><!--EndFragment-->
</body>
</html>