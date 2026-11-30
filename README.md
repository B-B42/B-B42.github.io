<!DOCTYPE html>
<html lang="ko">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>데스맵 (DeathMap) - 인디 게임 실시간 밸런스 테스트 도구</title>
<style>
  :root {
    --bg-dark: #0F172A;
    --card-bg: #1E293B;
    --card-border: #334155;
    --primary-red: #EF4444;
    --primary-red-hover: #DC2626;
    --accent-orange: #F97316;
    --text-main: #F8FAFC;
    --text-muted: #94A3B8;
  }

  * {
    box-sizing: border-box;
    margin: 0;
    padding: 0;
    font-family: 'Pretendard', -apple-system, BlinkMacSystemFont, 'Malgun Gothic', sans-serif;
  }

  body {
    background-color: var(--bg-dark);
    color: var(--text-main);
    line-height: 1.6;
    overflow-x: hidden;
  }

  a {
    text-decoration: none;
  }

  .container {
    max-width: 1080px;
    margin: 0 auto;
    padding: 0 20px;
  }

  /* Navigation */
  header {
    border-bottom: 1px solid var(--card-border);
    padding: 18px 0;
    position: sticky;
    top: 0;
    background-color: rgba(15, 23, 42, 0.9);
    backdrop-filter: blur(8px);
    z-index: 100;
  }

  .nav-wrap {
    display: flex;
    justify-content: space-between;
    align-items: center;
  }

  .logo {
    font-size: 1.4rem;
    font-weight: 800;
    color: var(--text-main);
    display: flex;
    align-items: center;
    gap: 8px;
  }

  .logo-dot {
    width: 12px;
    height: 12px;
    background-color: var(--primary-red);
    border-radius: 50%;
    box-shadow: 0 0 10px var(--primary-red);
  }

  .nav-btn {
    background-color: rgba(239, 68, 68, 0.15);
    color: var(--primary-red);
    border: 1px solid var(--primary-red);
    padding: 8px 16px;
    border-radius: 8px;
    font-size: 0.9rem;
    font-weight: 600;
    transition: all 0.2s;
  }

  .nav-btn:hover {
    background-color: var(--primary-red);
    color: #fff;
  }

  /* Hero Section */
  .hero {
    padding: 80px 0 60px;
    text-align: center;
  }

  .badge {
    display: inline-block;
    background-color: rgba(239, 68, 68, 0.15);
    color: #FCA5A5;
    padding: 6px 14px;
    border-radius: 20px;
    font-size: 0.85rem;
    font-weight: 600;
    margin-bottom: 20px;
    border: 1px solid rgba(239, 68, 68, 0.3);
  }

  .hero h1 {
    font-size: 2.6rem;
    font-weight: 800;
    line-height: 1.25;
    margin-bottom: 20px;
    letter-spacing: -0.02em;
  }

  .hero h1 span {
    color: var(--primary-red);
  }

  .hero p {
    color: var(--text-muted);
    font-size: 1.15rem;
    max-width: 680px;
    margin: 0 auto 36px;
  }

  .cta-button {
    display: inline-block;
    background-color: var(--primary-red);
    color: #FFFFFF;
    font-size: 1.1rem;
    font-weight: 700;
    padding: 16px 36px;
    border-radius: 12px;
    box-shadow: 0 8px 25px rgba(239, 68, 68, 0.4);
    transition: transform 0.2s, background-color 0.2s;
  }

  .cta-button:hover {
    background-color: var(--primary-red-hover);
    transform: translateY(-2px);
  }

  /* Heatmap Preview Mockup */
  .mockup-box {
    margin: 56px auto 0;
    background-color: var(--card-bg);
    border: 1px solid var(--card-border);
    border-radius: 16px;
    padding: 24px;
    max-width: 820px;
    box-shadow: 0 20px 40px rgba(0, 0, 0, 0.4);
  }

  .mockup-header {
    display: flex;
    justify-content: space-between;
    align-items: center;
    margin-bottom: 16px;
    font-size: 0.9rem;
    color: var(--text-muted);
  }

  .heatmap-canvas {
    position: relative;
    height: 260px;
    background: linear-gradient(90deg, #162033 1px, transparent 1px),
                linear-gradient(#162033 1px, transparent 1px);
    background-size: 24px 24px;
    background-color: #0B1120;
    border-radius: 10px;
    overflow: hidden;
    display: flex;
    align-items: center;
    justify-content: center;
  }

  .heat-spot-1 {
    position: absolute;
    width: 140px;
    height: 140px;
    top: 25%;
    left: 58%;
    background: radial-gradient(circle, rgba(239, 68, 68, 0.85) 0%, rgba(249, 115, 22, 0.4) 45%, transparent 70%);
    border-radius: 50%;
  }

  .heat-spot-2 {
    position: absolute;
    width: 90px;
    height: 90px;
    top: 52%;
    left: 26%;
    background: radial-gradient(circle, rgba(249, 115, 22, 0.7) 0%, transparent 70%);
    border-radius: 50%;
  }

  .heat-label {
    position: absolute;
    top: 20%;
    left: 63%;
    background-color: rgba(15, 23, 42, 0.92);
    border: 1px solid var(--primary-red);
    color: #FCA5A5;
    padding: 6px 12px;
    border-radius: 8px;
    font-size: 0.82rem;
    font-weight: 700;
  }

  /* Section Common */
  section {
    padding: 72px 0;
  }

  .section-title {
    text-align: center;
    font-size: 1.9rem;
    font-weight: 800;
    margin-bottom: 14px;
  }

  .section-sub {
    text-align: center;
    color: var(--text-muted);
    margin-bottom: 48px;
  }

  /* Grid Cards */
  .grid-3 {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 24px;
  }

  .grid-2 {
    display: grid;
    grid-template-columns: repeat(2, 1fr);
    gap: 24px;
  }

  .card {
    background-color: var(--card-bg);
    border: 1px solid var(--card-border);
    border-radius: 14px;
    padding: 28px;
  }

  .card h3 {
    font-size: 1.2rem;
    margin-bottom: 12px;
    color: var(--text-main);
  }

  .card p {
    color: var(--text-muted);
    font-size: 0.96rem;
  }

  .pain-quote {
    color: #FCA5A5;
    font-weight: 700;
    font-size: 1.05rem;
    margin-bottom: 10px;
    display: block;
  }

  /* Code Snippet */
  .code-box {
    background-color: #0B1120;
    border: 1px solid #334155;
    padding: 14px;
    border-radius: 8px;
    font-family: monospace;
    font-size: 0.85rem;
    color: #38BDF8;
    margin-top: 14px;
    overflow-x: auto;
  }

  /* Pricing */
  .price-card {
    text-align: center;
    position: relative;
  }

  .price-card.featured {
    border: 2px solid var(--primary-red);
  }

  .price-tag {
    font-size: 1.8rem;
    font-weight: 800;
    margin: 16px 0;
    color: var(--text-main);
  }

  .price-desc {
    list-style: none;
    color: var(--text-muted);
    font-size: 0.92rem;
    margin-bottom: 20px;
  }

  .price-desc li {
    margin-bottom: 8px;
  }

  /* Testimonials */
  .review-author {
    margin-top: 16px;
    font-size: 0.88rem;
    color: var(--primary-red);
    font-weight: 600;
  }

  /* FAQ Accordion */
  .faq-item {
    background-color: var(--card-bg);
    border: 1px solid var(--card-border);
    border-radius: 12px;
    margin-bottom: 14px;
    overflow: hidden;
  }

  .faq-question {
    width: 100%;
    background: none;
    border: none;
    color: var(--text-main);
    text-align: left;
    padding: 20px 24px;
    font-size: 1.05rem;
    font-weight: 700;
    cursor: pointer;
    display: flex;
    justify-content: space-between;
    align-items: center;
  }

  .faq-answer {
    padding: 0 24px 20px;
    color: var(--text-muted);
    font-size: 0.95rem;
    display: none;
  }

  .faq-item.active .faq-answer {
    display: block;
  }

  /* Bottom CTA & Footer */
  .bottom-cta {
    background: linear-gradient(135deg, #1E293B 0%, #0F172A 100%);
    border-top: 1px solid var(--card-border);
    text-align: center;
    padding: 72px 20px;
  }

  footer {
    text-align: center;
    padding: 28px;
    color: var(--text-muted);
    font-size: 0.85rem;
    border-top: 1px solid var(--card-border);
  }

  /* Responsive */
  @media (max-width: 768px) {
    .hero h1 {
      font-size: 1.9rem;
    }
    .grid-3, .grid-2 {
      grid-template-columns: 1fr;
    }
    .cta-button {
      width: 100%;
      padding: 16px 20px;
    }
  }
</style>
</head>
<body>

<header>
  <div class="container nav-wrap">
    <div class="logo">
      <span class="logo-dot"></span>
      DeathMap
    </div>
    <a href="https://docs.google.com/forms/d/e/1FAIpQLSfAqZKNIL5r6SX3603jNX_UbESVSMSEjSYTzigOGaDn0mWpmw/viewform?usp=dialog" target="_blank" class="nav-btn">무료 체험 신청</a>
  </div>
</header>

<section class="hero">
  <div class="container">
    <span class="badge">1~2인 인디 게임 개발자 전용 실시간 밸런스 QA 툴</span>
    <h1>유저가 어디서 죽는지,<br><span>10초 만에 빨간 점</span>으로 확인하세요.</h1>
    <p>CBT 끝나고 테스터들 플레이 영상 10시간째 돌려보면서 엑셀에 사망 위치 적고 계신가요? 유니티 코드 한 줄로 끝내는 데이터 기반 밸런스 테스트 도구, 데스맵입니다.</p>
    <a href="https://docs.google.com/forms/d/e/1FAIpQLSfAqZKNIL5r6SX3603jNX_UbESVSMSEjSYTzigOGaDn0mWpmw/viewform?usp=dialog" target="_blank" class="cta-button">첫 테스터 30명 무료 분석 신청하기</a>

    <div class="mockup-box">
      <div class="mockup-header">
        <span>Stage 03 - Boss Corridor Heatmap</span>
        <span>총 사망 로그: 1,420건</span>
      </div>
      <div class="heatmap-canvas">
        <div class="heat-spot-2"></div>
        <div class="heat-spot-1"></div>
        <div class="heat-label">이탈 위험 구간 (사망률 68%)</div>
      </div>
    </div>
  </div>
</section>

<section>
  <div class="container">
    <h2 class="section-title">혼자서 개발하기도 벅찬데, QA까지 감으로 하시나요?</h2>
    <p class="section-sub">인디 게임 개발자가 테스트 기간마다 겪는 반복적인 고통을 끝냅니다.</p>
    <div class="grid-3">
      <div class="card">
        <span class="pain-quote">"여기 너무 억까 같아요"</span>
        <h3>모호한 텍스트 피드백</h3>
        <p>디스코드에 남겨진 주관적인 불만만으로는 정확히 맵의 어느 발판, 어떤 몬스터 패턴에서 유저가 죽는지 파악할 수 없습니다.</p>
      </div>
      <div class="card">
        <span class="pain-quote">"영상 돌려보다 밤새웠어요"</span>
        <h3>끝없는 영상 분석 노가다</h3>
        <p>유저 10명의 플레이 녹화본만 돌려봐도 하루가 통째로 날아갑니다. 정작 중요한 다음 스테이지 개발 시간마저 뺏기게 됩니다.</p>
      </div>
      <div class="card">
        <span class="pain-quote">"매달 구독료 내기엔 부담돼요"</span>
        <h3>무겁고 비싼 상용 분석 툴</h3>
        <p>대형 게임사용 분석 툴은 세팅이 복잡하고 매월 고정 구독료가 발생해, 특정 기간에만 CBT를 여는 1인 개발자에게 맞지 않습니다.</p>
      </div>
    </div>
  </div>
</section>

<section>
  <div class="container">
    <h2 class="section-title">데스맵(DeathMap)의 핵심 기능</h2>
    <p class="section-sub">복잡한 서버 구축 없이 단 3분 만에 내 게임에 붙일 수 있습니다.</p>
    <div class="grid-2">
      <div class="card">
        <h3>1. 유니티(Unity) C# 코드 한 줄 연동</h3>
        <p>플레이어 사망 이벤트에 제공되는 스크립트 한 줄만 복사해 붙여넣으세요. 비동기 경량 전송 방식으로 게임 프레임에 전혀 영향을 주지 않습니다.</p>
        <div class="code-box">DeathMap.LogDeath(stageId, transform.position);</div>
      </div>
      <div class="card">
        <h3>2. 직관적인 사망 히트맵 & 클리어 타임</h3>
        <p>유저들이 떼죽음 당하는 '폐사 구간'과 구간별 평균 체류 시간을 웹 대시보드에서 직관적인 붉은색 히트맵과 그래프로 즉시 확인하세요.</p>
      </div>
    </div>

    <div class="grid-3" style="margin-top: 32px;">
      <div class="card price-card">
        <h3>Free 스타터</h3>
        <div class="price-tag">0원</div>
        <ul class="price-desc">
          <li>테스터 30명 로그 수집</li>
          <li>1개 스테이지 사망 히트맵</li>
          <li>기본 클리어 타임 통계</li>
        </ul>
      </div>
      <div class="card price-card featured">
        <h3>Basic CBT 패키지</h3>
        <div class="price-tag">29,000원 <span style="font-size:0.9rem; font-weight:400;">/ 1회</span></div>
        <ul class="price-desc">
          <li>테스터 200명 로그 수집</li>
          <li>전체 스테이지 히트맵 지원</li>
          <li>구독 없는 1회성 테스트 결제</li>
        </ul>
      </div>
      <div class="card price-card">
        <h3>Pro CBT 패키지</h3>
        <div class="price-tag">49,000원 <span style="font-size:0.9rem; font-weight:400;">/ 1회</span></div>
        <ul class="price-desc">
          <li>테스터 1,000명 로그 수집</li>
          <li>이탈률 퍼널 분석 & PDF 리포트</li>
          <li>패치 전후 데이터 비교 기능</li>
        </ul>
      </div>
    </div>
  </div>
</section>

<section>
  <div class="container">
    <h2 class="section-title">먼저 경험한 개발자들의 이야기</h2>
    <p class="section-sub">데이터로 밸런스를 잡은 인디 개발자들의 실제 후기입니다.</p>
    <div class="grid-2">
      <div class="card">
        <p>"이전 데모 때는 테스터 영상을 8시간씩 돌려보며 엑셀에 죽은 위치를 적었습니다. 데스맵을 붙이고 나서는 3스테이지 점프 구간에서 유저 70%가 이탈한다는 걸 히트맵으로 10초 만에 발견해 바로 수정했습니다."</p>
        <div class="review-author">- 1인 액션 플랫포머 개발자 박도진 님</div>
      </div>
      <div class="card">
        <p>"졸업작품 전시회를 앞두고 팀원들끼리 난이도 의견이 갈려 막막했는데, 데스맵으로 시연 데이터를 뽑아보니 감이 아닌 객관적 수치로 보스 체력을 조정할 수 있었습니다. 학생 팀에게 딱 맞는 가격과 기능입니다."</p>
        <div class="review-author">- 게임소프트웨어학과 졸업작품 팀장 이OO 님</div>
      </div>
    </div>
  </div>
</section>

<section>
  <div class="container" style="max-width: 760px;">
    <h2 class="section-title">자주 묻는 질문 (FAQ)</h2>
    <p class="section-sub">도입 전 궁금하신 내용을 확인해 보세요.</p>

    <div class="faq-item active">
      <button class="faq-question">Q1. 외부 스크립트를 넣으면 게임 프레임이 떨어지거나 렉이 걸리지 않나요? <span>+</span></button>
      <div class="faq-answer">전혀 걱정하지 않으셔도 됩니다. 데스맵 스크립트는 게임 메인 루프에 영향을 주지 않는 비동기(Async) 방식으로 작동하며, 사망 이벤트 발생 시에만 아주 가벼운 텍스트 데이터를 전송하도록 최적화되어 있습니다.</div>
    </div>

    <div class="faq-item">
      <button class="faq-question">Q2. 유니티(Unity) 외에 다른 게임 엔진도 지원하나요? <span>+</span></button>
      <div class="faq-answer">현재 가장 많은 인디 개발자가 사용하는 유니티(C#) 전용 패키지를 우선 지원하며, REST API 엔드포인트를 함께 제공하므로 언리얼 엔진이나 고도(Godot) 엔진에서도 간단한 HTTP 요청으로 연동하실 수 있습니다.</div>
    </div>

    <div class="faq-item">
      <button class="faq-question">Q3. 무료 티어(테스터 30명)는 사용 기간 제한이 있나요? <span>+</span></button>
      <div class="faq-answer">기간 제한 없이 테스터 30명 분량의 로그가 쌓일 때까지 무료로 사용하실 수 있습니다. 먼저 무료 티어로 내 게임에 잘 작동하는지 충분히 테스트해 보신 뒤, 대규모 CBT를 열 때 1회성 패키지로 업그레이드하시면 됩니다.</div>
    </div>
  </div>
</section>

<div class="bottom-cta">
  <div class="container">
    <h2 style="font-size: 2rem; font-weight: 800; margin-bottom: 16px;">감으로 잡는 밸런스는 이제 그만두세요.</h2>
    <p style="color: var(--text-muted); margin-bottom: 32px;">지금 사전 신청하시면 첫 테스트 테스터 30명 무료 분석 권한과 연동 가이드를 바로 보내드립니다.</p>
    <a href="https://docs.google.com/forms/d/e/1FAIpQLSfAqZKNIL5r6SX3603jNX_UbESVSMSEjSYTzigOGaDn0mWpmw/viewform?usp=dialog" target="_blank" class="cta-button">첫 테스터 30명 무료 분석 신청하기</a>
  </div>
</div>

<footer>
  <div class="container">
    © 2026 DeathMap. All rights reserved.
  </div>
</footer>

<script>
  document.querySelectorAll('.faq-question').forEach(button => {
    button.addEventListener('click', () => {
      const item = button.parentElement;
      item.classList.toggle('active');
    });
  });
</script>

</body>
</html>
