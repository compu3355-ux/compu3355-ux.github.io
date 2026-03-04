<!DOCTYPE html>
<html lang="ko">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>커뮤니케이션 프로토콜</title>
<link href="https://fonts.googleapis.com/css2?family=Noto+Sans+KR:wght@300;400;500;600;700;900&display=swap" rel="stylesheet">
<style>
  *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

  :root {
    --bg: #F7F8FA;
    --surface: #FFFFFF;
    --surface2: #F2F4F8;
    --border: #E8EBF0;
    --text-primary: #191F28;
    --text-secondary: #6B7684;
    --text-tertiary: #B0B8C1;
    --blue: #3182F6;
    --blue-light: #EBF3FE;
    --blue-dark: #1B64DA;
    --green: #20C997;
    --green-light: #E6FBF5;
    --orange: #FF7B29;
    --orange-light: #FFF2E8;
    --purple: #6C5CE7;
    --purple-light: #F0EEFE;
    --red: #F04452;
    --red-light: #FEE8EA;
    --yellow: #FFC107;
    --yellow-light: #FFF8E1;
    --radius-sm: 8px;
    --radius-md: 12px;
    --radius-lg: 16px;
    --radius-xl: 20px;
    --shadow-sm: 0 1px 3px rgba(0,0,0,0.06);
    --shadow-md: 0 4px 16px rgba(0,0,0,0.08);
    --shadow-lg: 0 8px 32px rgba(0,0,0,0.10);
  }

  html { scroll-behavior: smooth; }

  body {
    font-family: 'Noto Sans KR', -apple-system, sans-serif;
    background: var(--bg);
    color: var(--text-primary);
    line-height: 1.6;
    font-size: 15px;
  }

  /* ── NAV ── */
  .nav {
    position: fixed; top: 0; left: 0; right: 0; z-index: 100;
    background: rgba(247,248,250,0.88);
    backdrop-filter: blur(16px);
    border-bottom: 1px solid var(--border);
    padding: 0 32px;
    height: 56px;
    display: flex; align-items: center; justify-content: space-between;
  }
  .nav-logo { font-size: 13px; font-weight: 700; color: var(--text-primary); letter-spacing: -0.3px; }
  .nav-links { display: flex; gap: 4px; }
  .nav-links a {
    font-size: 12px; font-weight: 500; color: var(--text-secondary);
    text-decoration: none; padding: 6px 10px; border-radius: 8px; transition: all 0.15s;
  }
  .nav-links a:hover { background: var(--surface); color: var(--text-primary); }

  /* ── LAYOUT ── */
  .container { max-width: 780px; margin: 0 auto; padding: 80px 24px 120px; }

  /* ── HERO ── */
  .hero { padding: 48px 0 56px; }
  .hero-badge {
    display: inline-flex; align-items: center; gap: 6px;
    background: var(--blue-light); color: var(--blue);
    font-size: 12px; font-weight: 600; padding: 5px 10px;
    border-radius: 100px; margin-bottom: 20px; letter-spacing: 0.2px;
  }
  .hero-badge span { font-size: 14px; }
  .hero h1 {
    font-size: 36px; font-weight: 900; letter-spacing: -1.2px; line-height: 1.2;
    color: var(--text-primary); margin-bottom: 14px;
  }
  .hero h1 em { color: var(--blue); font-style: normal; }
  .hero p { font-size: 16px; color: var(--text-secondary); line-height: 1.7; max-width: 560px; }

  /* ── NOTICE BOX ── */
  .notice {
    background: var(--green-light); border: 1px solid rgba(32,201,151,0.3);
    border-radius: var(--radius-lg); padding: 18px 20px; margin-bottom: 48px;
    display: flex; gap: 14px; align-items: flex-start;
  }
  .notice-icon { font-size: 20px; flex-shrink: 0; margin-top: 1px; }
  .notice-text p:first-child { font-size: 13px; font-weight: 700; color: #0D9B73; margin-bottom: 4px; }
  .notice-text p:last-child { font-size: 13px; color: #157A5E; line-height: 1.6; }

  /* ── SECTION ── */
  .section { margin-bottom: 56px; }
  .section-header {
    display: flex; align-items: center; gap: 12px;
    margin-bottom: 20px; padding-bottom: 16px;
    border-bottom: 2px solid var(--text-primary);
  }
  .section-num {
    width: 32px; height: 32px; border-radius: 10px;
    background: var(--text-primary); color: white;
    display: flex; align-items: center; justify-content: center;
    font-size: 14px; font-weight: 800; flex-shrink: 0;
  }
  .section-title { font-size: 20px; font-weight: 800; letter-spacing: -0.5px; }
  .section-desc { font-size: 14px; color: var(--text-secondary); margin-bottom: 20px; line-height: 1.6; }

  /* ── CARD ── */
  .card {
    background: var(--surface);
    border-radius: var(--radius-lg);
    border: 1px solid var(--border);
    overflow: hidden;
    box-shadow: var(--shadow-sm);
    margin-bottom: 12px;
  }
  .card-header {
    padding: 16px 20px 14px;
    display: flex; align-items: center; gap: 10px;
    border-bottom: 1px solid var(--border);
  }
  .card-icon {
    width: 34px; height: 34px; border-radius: 10px;
    display: flex; align-items: center; justify-content: center;
    font-size: 16px; flex-shrink: 0;
  }
  .card-header-text { }
  .card-label { font-size: 11px; font-weight: 600; color: var(--text-tertiary); letter-spacing: 0.5px; text-transform: uppercase; }
  .card-title { font-size: 15px; font-weight: 700; letter-spacing: -0.3px; color: var(--text-primary); }
  .card-body { padding: 16px 20px; }

  /* ── ROW ── */
  .row {
    display: flex; gap: 0;
    border-bottom: 1px solid var(--border);
    align-items: flex-start;
  }
  .row:last-child { border-bottom: none; }
  .row-key {
    width: 110px; flex-shrink: 0;
    font-size: 12px; font-weight: 600; color: var(--text-secondary);
    padding: 12px 0 12px; line-height: 1.4;
  }
  .row-val {
    flex: 1; font-size: 14px; color: var(--text-primary);
    padding: 12px 0 12px 12px; line-height: 1.6;
    border-left: 1px solid var(--border);
  }

  /* ── TAG ── */
  .tag {
    display: inline-flex; align-items: center;
    font-size: 12px; font-weight: 600; padding: 3px 9px;
    border-radius: 100px; margin: 2px 3px 2px 0;
  }
  .tag-blue { background: var(--blue-light); color: var(--blue-dark); }
  .tag-green { background: var(--green-light); color: #0D9B73; }
  .tag-orange { background: var(--orange-light); color: #C85B14; }
  .tag-purple { background: var(--purple-light); color: #4830C4; }
  .tag-red { background: var(--red-light); color: #C9222E; }
  .tag-gray { background: var(--surface2); color: var(--text-secondary); }
  .tag-yellow { background: var(--yellow-light); color: #8A6200; }

  /* ── ALERT ── */
  .alert {
    border-radius: var(--radius-md); padding: 14px 16px;
    display: flex; gap: 10px; align-items: flex-start; margin: 12px 0;
  }
  .alert-blue { background: var(--blue-light); border: 1px solid rgba(49,130,246,0.2); }
  .alert-orange { background: var(--orange-light); border: 1px solid rgba(255,123,41,0.2); }
  .alert-red { background: var(--red-light); border: 1px solid rgba(240,68,82,0.2); }
  .alert-green { background: var(--green-light); border: 1px solid rgba(32,201,151,0.2); }
  .alert-yellow { background: var(--yellow-light); border: 1px solid rgba(255,193,7,0.25); }
  .alert-icon { font-size: 15px; flex-shrink: 0; margin-top: 1px; }
  .alert-body { font-size: 13px; line-height: 1.6; }
  .alert-body strong { font-weight: 700; display: block; margin-bottom: 2px; }
  .alert-blue .alert-body { color: var(--blue-dark); }
  .alert-orange .alert-body { color: #C85B14; }
  .alert-red .alert-body { color: #C9222E; }
  .alert-green .alert-body { color: #0D9B73; }
  .alert-yellow .alert-body { color: #8A6200; }

  /* ── GRID ── */
  .grid-2 { display: grid; grid-template-columns: 1fr 1fr; gap: 12px; }
  .grid-3 { display: grid; grid-template-columns: 1fr 1fr 1fr; gap: 12px; }

  /* ── STEP CARD ── */
  .step-list { display: flex; flex-direction: column; gap: 0; }
  .step-item {
    display: flex; gap: 16px; position: relative;
    padding-bottom: 28px;
  }
  .step-item:last-child { padding-bottom: 0; }
  .step-left { display: flex; flex-direction: column; align-items: center; gap: 0; flex-shrink: 0; }
  .step-circle {
    width: 36px; height: 36px; border-radius: 50%;
    background: var(--blue); color: white;
    display: flex; align-items: center; justify-content: center;
    font-size: 13px; font-weight: 800; flex-shrink: 0;
    position: relative; z-index: 1;
  }
  .step-line {
    width: 2px; flex: 1; background: var(--border);
    margin-top: 4px; min-height: 20px;
  }
  .step-item:last-child .step-line { display: none; }
  .step-content { padding-top: 6px; }
  .step-name { font-size: 15px; font-weight: 700; letter-spacing: -0.3px; margin-bottom: 8px; }
  .step-details { font-size: 13px; color: var(--text-secondary); line-height: 1.7; }
  .step-tags { display: flex; flex-wrap: wrap; gap: 4px; margin-top: 8px; }

  /* ── TABLE ── */
  .tbl { width: 100%; border-collapse: collapse; font-size: 13px; }
  .tbl th {
    background: var(--surface2); padding: 10px 14px;
    font-size: 12px; font-weight: 700; color: var(--text-secondary);
    text-align: left; border-bottom: 1px solid var(--border);
    letter-spacing: 0.2px;
  }
  .tbl td {
    padding: 11px 14px; border-bottom: 1px solid var(--border);
    color: var(--text-primary); line-height: 1.5; vertical-align: top;
  }
  .tbl tr:last-child td { border-bottom: none; }
  .tbl tr:hover td { background: var(--surface2); }

  /* ── DO DONT ── */
  .do-dont { display: grid; grid-template-columns: 1fr 1fr; gap: 12px; }
  .do-card, .dont-card {
    border-radius: var(--radius-md); padding: 16px;
    border: 1px solid;
  }
  .do-card { background: var(--green-light); border-color: rgba(32,201,151,0.25); }
  .dont-card { background: var(--red-light); border-color: rgba(240,68,82,0.2); }
  .do-header, .dont-header {
    font-size: 12px; font-weight: 800; margin-bottom: 12px;
    display: flex; align-items: center; gap: 6px; letter-spacing: 0.3px;
  }
  .do-header { color: #0D9B73; }
  .dont-header { color: #C9222E; }
  .do-item, .dont-item {
    font-size: 13px; line-height: 1.6; padding: 7px 0;
    border-bottom: 1px solid;
  }
  .do-item { color: #157A5E; border-color: rgba(32,201,151,0.15); }
  .dont-item { color: #A8212B; border-color: rgba(240,68,82,0.1); }
  .do-item:last-child, .dont-item:last-child { border-bottom: none; padding-bottom: 0; }

  /* ── FLOW ── */
  .flow {
    display: flex; align-items: center; gap: 8px;
    background: var(--surface); border: 1px solid var(--border);
    border-radius: var(--radius-lg); padding: 16px 20px;
    flex-wrap: wrap;
  }
  .flow-step {
    background: var(--blue-light); color: var(--blue-dark);
    border-radius: var(--radius-sm); padding: 8px 14px;
    font-size: 13px; font-weight: 700; white-space: nowrap;
  }
  .flow-arrow { color: var(--text-tertiary); font-size: 14px; font-weight: 300; }

  /* ── CHECK LIST ── */
  .checklist { display: flex; flex-direction: column; gap: 0; }
  .check-item {
    display: flex; align-items: flex-start; gap: 12px;
    padding: 13px 0; border-bottom: 1px solid var(--border);
  }
  .check-item:last-child { border-bottom: none; }
  .check-box {
    width: 20px; height: 20px; border-radius: 6px;
    border: 2px solid var(--border); flex-shrink: 0; margin-top: 1px;
    background: var(--surface);
  }
  .check-text { font-size: 14px; color: var(--text-primary); line-height: 1.5; }
  .check-note { font-size: 12px; color: var(--text-tertiary); margin-top: 3px; }

  /* ── RESPONSE TIME CARDS ── */
  .time-grid { display: grid; grid-template-columns: repeat(2, 1fr); gap: 10px; }
  .time-card {
    background: var(--surface); border: 1px solid var(--border);
    border-radius: var(--radius-md); padding: 16px;
  }
  .time-situation { font-size: 12px; color: var(--text-secondary); font-weight: 500; margin-bottom: 6px; }
  .time-value { font-size: 24px; font-weight: 900; letter-spacing: -0.8px; color: var(--text-primary); margin-bottom: 3px; }
  .time-note { font-size: 11px; color: var(--text-tertiary); }
  .time-card.urgent .time-value { color: var(--red); }
  .time-card.priority .time-value { color: var(--blue); }

  /* ── TEMPLATE LIST ── */
  .template-list { display: flex; flex-direction: column; gap: 8px; }
  .template-item {
    background: var(--surface); border: 1px solid var(--border);
    border-radius: var(--radius-md); padding: 14px 16px;
    display: flex; align-items: center; gap: 14px;
  }
  .template-num {
    width: 42px; flex-shrink: 0;
    font-size: 11px; font-weight: 800; color: var(--text-tertiary);
    letter-spacing: 0.5px;
  }
  .template-info { flex: 1; }
  .template-name { font-size: 14px; font-weight: 700; letter-spacing: -0.2px; }
  .template-when { font-size: 12px; color: var(--text-secondary); margin-top: 2px; }
  .template-to { font-size: 11px; }

  /* ── DIVIDER ── */
  .divider { height: 1px; background: var(--border); margin: 40px 0; }

  /* ── FOOTER ── */
  .footer {
    text-align: center; padding: 40px 0 0;
    border-top: 1px solid var(--border);
    font-size: 13px; color: var(--text-tertiary);
    line-height: 1.8;
  }

  @media (max-width: 600px) {
    .grid-2, .grid-3, .do-dont, .time-grid { grid-template-columns: 1fr; }
    .nav-links { display: none; }
    .hero h1 { font-size: 28px; }
    .flow { gap: 6px; }
  }
</style>
</head>
<body>

<!-- NAV -->
<nav class="nav">
  <div class="nav-logo">📋 커뮤니케이션 프로토콜</div>
  <div class="nav-links">
    <a href="#stakeholders">이해관계자</a>
    <a href="#process">단계별 프로세스</a>
    <a href="#channels">채널 운영</a>
    <a href="#templates">템플릿</a>
    <a href="#brand">브랜드</a>
    <a href="#crisis">위기 대응</a>
  </div>
</nav>

<div class="container">

  <!-- HERO -->
  <div class="hero">
    <div class="hero-badge"><span>🎨</span> 글로벌 미디어 아트 어워드</div>
    <h1>커뮤니케이션<br><em>프로토콜</em></h1>
    <p>오픈콜 이후 지원자·아티스트·심사위원과의 모든 소통 기준을 담은 실무 가이드입니다.</p>
  </div>

  <!-- VH 어워드 안내 -->
  <div class="notice">
    <div class="notice-icon">📌</div>
    <div class="notice-text">
      <p>VH 어워드 활용 안내</p>
      <p>이 프로토콜은 VH 어워드 기존 방식과 함께 검토·보완하여 사용하세요. 문서 곳곳의 <strong>[ VH 확인 ]</strong> 항목을 기존 운영 방식으로 업데이트하면 됩니다.</p>
    </div>
  </div>


  <!-- ① 이해관계자별 소통 가이드 -->
  <div class="section" id="stakeholders">
    <div class="section-header">
      <div class="section-num">1</div>
      <div class="section-title">이해관계자별 소통 가이드</div>
    </div>
    <p class="section-desc">오픈콜 이후 핵심 대상 3그룹. 역할과 기대치가 다르므로 톤과 원칙을 구분해서 적용합니다.</p>

    <!-- 지원자 -->
    <div class="card" style="margin-bottom: 16px;">
      <div class="card-header">
        <div class="card-icon" style="background: var(--blue-light); font-size: 18px;">🙋</div>
        <div class="card-header-text">
          <div class="card-label">Applicants</div>
          <div class="card-title">지원자</div>
        </div>
        <div style="margin-left: auto; display: flex; gap: 6px;">
          <span class="tag tag-blue">명확함</span>
          <span class="tag tag-blue">공정성</span>
          <span class="tag tag-blue">응원</span>
        </div>
      </div>
      <div class="card-body">
        <div class="row"><div class="row-key">핵심 원칙</div><div class="row-val">FAQ 기반 일관된 답변 · 기술 오류 즉각 안내 · 개별 심사평 공개 불가</div></div>
        <div class="row"><div class="row-key">언어 원칙</div><div class="row-val">국/영문 병기 · 마감 기한은 KST / UTC 함께 표기</div></div>
        <div class="row"><div class="row-key">응답 시간</div><div class="row-val">이메일 <strong>영업일 24시간 이내</strong> · 기술 오류 <strong>2시간 이내</strong></div></div>
        <div class="row"><div class="row-key">주요 접점</div><div class="row-val">
          <div style="display:flex; flex-wrap:wrap; gap:6px; align-items:center;">
            <span class="tag tag-gray">공모 공고</span>→<span class="tag tag-gray">접수 확인</span>→<span class="tag tag-gray">심사 중 안내</span>→<span class="tag tag-gray">결과 통보</span>
          </div>
        </div></div>
        <div class="row" style="border-bottom:none;">
          <div class="row-key" style="color: var(--orange);">⚠️ 주의</div>
          <div class="row-val">
            <div class="alert alert-orange">
              <div class="alert-icon">✉️</div>
              <div class="alert-body"><strong>미선정자 커뮤니케이션은 어워드의 품격을 결정합니다</strong>'감사 + 격려' 구조 유지. 이유 문의 시 → "내부 심사 기준상 개별 피드백 공유가 어렵습니다"</div>
            </div>
          </div>
        </div>
      </div>
    </div>

    <!-- 아티스트 -->
    <div class="card" style="margin-bottom: 16px;">
      <div class="card-header">
        <div class="card-icon" style="background: var(--green-light); font-size: 18px;">🎨</div>
        <div class="card-header-text">
          <div class="card-label">Finalists · Winners</div>
          <div class="card-title">아티스트</div>
        </div>
        <div style="margin-left: auto; display: flex; gap: 6px;">
          <span class="tag tag-green">파트너십</span>
          <span class="tag tag-green">예우</span>
          <span class="tag tag-green">전문성</span>
        </div>
      </div>
      <div class="card-body">
        <div class="row"><div class="row-key">핵심 원칙</div><div class="row-val">1:1 전담 소통 창구 지정 · Tech Spec 협의 기록 별도 관리 · 모든 주요 결정 이메일 백업</div></div>
        <div class="row"><div class="row-key">언어 원칙</div><div class="row-val">국/영문 병기 · 공식 이메일 우선 · 해외 아티스트 WhatsApp 병행 가능</div></div>
        <div class="row"><div class="row-key">응답 시간</div><div class="row-val">이메일 <strong>영업일 24시간 이내</strong> · 전시·제작 긴급 <strong>당일 대응</strong></div></div>
        <div class="row"><div class="row-key">주요 접점</div><div class="row-val">
          <div style="display:flex; flex-wrap:wrap; gap:6px; align-items:center;">
            <span class="tag tag-gray">선정 통보</span>→<span class="tag tag-gray">오리엔테이션</span>→<span class="tag tag-gray">Tech Spec 협의</span>→<span class="tag tag-gray">전시/시상식</span>
          </div>
        </div></div>
        <div class="row" style="border-bottom:none;"><div class="row-key" style="color: var(--yellow);">[ VH 확인 ]</div><div class="row-val" style="color: var(--text-secondary);">기존 VH 어워드 아티스트 온보딩 방식 및 Tech Spec 양식 검토 필요</div></div>
      </div>
    </div>

    <!-- 심사위원 -->
    <div class="card">
      <div class="card-header">
        <div class="card-icon" style="background: var(--purple-light); font-size: 18px;">⚖️</div>
        <div class="card-header-text">
          <div class="card-label">Jurors</div>
          <div class="card-title">심사위원</div>
        </div>
        <div style="margin-left: auto; display: flex; gap: 6px;">
          <span class="tag tag-purple">최상위 예우</span>
          <span class="tag tag-purple">간결함</span>
          <span class="tag tag-purple">효율</span>
        </div>
      </div>
      <div class="card-body">
        <div class="row"><div class="row-key">핵심 원칙</div><div class="row-val">다중 리마인더 발송 (1주 전 / 3일 전 / 당일) · 심사 가이드북 사전 배포 · 플랫폼 접속 가이드 제공</div></div>
        <div class="row"><div class="row-key">언어 원칙</div><div class="row-val">국/영문 병기 · 불필요한 내용 최소화 · 간결하게</div></div>
        <div class="row"><div class="row-key">응답 시간</div><div class="row-val">모든 문의 <strong>2시간 이내</strong> 우선 대응</div></div>
        <div class="row"><div class="row-key">주요 접점</div><div class="row-val">
          <div style="display:flex; flex-wrap:wrap; gap:6px; align-items:center;">
            <span class="tag tag-gray">위촉 안내</span>→<span class="tag tag-gray">가이드북 배포</span>→<span class="tag tag-gray">플랫폼 안내</span>→<span class="tag tag-gray">마감 리마인더</span>
          </div>
        </div></div>
        <div class="row" style="border-bottom:none;"><div class="row-key" style="color: var(--yellow);">[ VH 확인 ]</div><div class="row-val" style="color: var(--text-secondary);">심사 플랫폼(Awardforce 등) 및 기존 심사 가이드북 검토 필요</div></div>
      </div>
    </div>
  </div>


  <!-- ② 오픈콜 단계별 프로세스 -->
  <div class="section" id="process">
    <div class="section-header">
      <div class="section-num">2</div>
      <div class="section-title">오픈콜 단계별 프로세스</div>
    </div>
    <p class="section-desc">각 단계에서 발송해야 할 커뮤니케이션 항목과 담당자를 명시합니다. 체크리스트로 활용하세요.</p>

    <div class="step-list">

      <div class="step-item">
        <div class="step-left">
          <div class="step-circle">1</div>
          <div class="step-line"></div>
        </div>
        <div class="step-content">
          <div class="step-name">공모 진행 중</div>
          <div class="step-details">공모 공고 배포 · Q&A 업데이트 · 마감 리마인더 (KST / UTC 함께 표기)</div>
          <div class="step-tags">
            <span class="tag tag-gray">홈페이지</span>
            <span class="tag tag-gray">SNS</span>
            <span class="tag tag-gray">이메일</span>
            <span class="tag tag-blue">담당: 실무자</span>
          </div>
        </div>
      </div>

      <div class="step-item">
        <div class="step-left">
          <div class="step-circle">2</div>
          <div class="step-line"></div>
        </div>
        <div class="step-content">
          <div class="step-name">접수 마감</div>
          <div class="step-details">접수 확인 자동/수동 회신 · 서류 누락 안내 · 심사위원 플랫폼 접속 가이드 발송</div>
          <div class="step-tags">
            <span class="tag tag-gray">이메일</span>
            <span class="tag tag-blue">담당: 실무자 · PM</span>
          </div>
        </div>
      </div>

      <div class="step-item">
        <div class="step-left">
          <div class="step-circle">3</div>
          <div class="step-line"></div>
        </div>
        <div class="step-content">
          <div class="step-name">심사 진행 중</div>
          <div class="step-details">심사 마감 리마인더 · 심사위원 긴급 문의 즉각 대응 · (지원자 별도 안내 최소화)</div>
          <div class="step-tags">
            <span class="tag tag-gray">이메일</span>
            <span class="tag tag-gray">전화 · 카톡</span>
            <span class="tag tag-purple">담당: PM · 디렉터</span>
          </div>
          <div class="alert alert-blue" style="margin-top: 10px;">
            <div class="alert-icon">💡</div>
            <div class="alert-body">심사 기간 중 심사위원 리마인더는 <strong>1주 전 → 3일 전 → 당일</strong> 3단계로 발송합니다.</div>
          </div>
        </div>
      </div>

      <div class="step-item">
        <div class="step-left">
          <div class="step-circle">4</div>
          <div class="step-line"></div>
        </div>
        <div class="step-content">
          <div class="step-name">결과 발표</div>
          <div class="step-details">선정자: 개별 유선 + 이메일 연락 → 오리엔테이션 일정 공유<br>미선정자: 감사 + 격려 메일 발송<br>공식 결과: 홈페이지 · SNS 동시 발표</div>
          <div class="step-tags">
            <span class="tag tag-gray">이메일</span>
            <span class="tag tag-gray">공식 채널</span>
            <span class="tag tag-green">담당: PM · 실무자</span>
          </div>
        </div>
      </div>

      <div class="step-item">
        <div class="step-left">
          <div class="step-circle">5</div>
        </div>
        <div class="step-content">
          <div class="step-name">수상 이후</div>
          <div class="step-details">아티스트 오리엔테이션 · Tech Spec 협의 기록 관리 · 전시/시상식 세부 안내</div>
          <div class="step-tags">
            <span class="tag tag-gray">이메일</span>
            <span class="tag tag-gray">미팅</span>
            <span class="tag tag-green">담당: PM · 실무자</span>
          </div>
        </div>
      </div>

    </div>
  </div>


  <!-- ③ 채널 운영 프로토콜 -->
  <div class="section" id="channels">
    <div class="section-header">
      <div class="section-num">3</div>
      <div class="section-title">채널 운영 프로토콜</div>
    </div>

    <p class="section-desc">이메일이 모든 공식 커뮤니케이션의 최종 근거입니다. 나머지 채널은 보조 수단으로 사용하되, 중요 결정은 반드시 이메일로 백업합니다.</p>

    <div class="card" style="margin-bottom: 20px;">
      <div class="card-body" style="padding: 0;">
        <table class="tbl">
          <thead>
            <tr><th>채널</th><th>대상</th><th>용도</th><th>주의사항</th></tr>
          </thead>
          <tbody>
            <tr><td><strong>📧 이메일</strong></td><td>전 이해관계자</td><td>공식 커뮤니케이션 최종 근거</td><td>중요 결정은 반드시 이메일 백업</td></tr>
            <tr><td><strong>💬 슬랙/카톡</strong></td><td>내부 팀</td><td>실시간 공유, 긴급 전파</td><td>공식 결정사항은 이메일 재확인</td></tr>
            <tr><td><strong>📱 WhatsApp</strong></td><td>해외 아티스트·심사위원</td><td>유연한 소통 (보조)</td><td>중요 내용은 이메일 백업 필수</td></tr>
            <tr><td><strong>📩 SNS DM</strong></td><td>지원자 일반 문의</td><td>간단 안내 (보조)</td><td>개인정보 요청 시 이메일로 유도</td></tr>
            <tr><td><strong>🌐 공식 홈페이지</strong></td><td>지원자 전체</td><td>공고, FAQ, 결과 발표</td><td>업데이트 즉시 SNS 동시 안내</td></tr>
          </tbody>
        </table>
      </div>
    </div>

    <h3 style="font-size: 16px; font-weight: 700; margin-bottom: 16px; letter-spacing: -0.3px;">⏱ 응답 시간 기준</h3>
    <div class="time-grid">
      <div class="time-card">
        <div class="time-situation">일반 이메일 문의</div>
        <div class="time-value">24h</div>
        <div class="time-note">영업일 기준 · 주말·공휴일 제외</div>
      </div>
      <div class="time-card priority">
        <div class="time-situation">심사위원 문의</div>
        <div class="time-value">2h</div>
        <div class="time-note">심사 기간 중 우선 대응</div>
      </div>
      <div class="time-card urgent">
        <div class="time-situation">기술 오류 접수</div>
        <div class="time-value">2h</div>
        <div class="time-note">해결 예정 시간 함께 안내</div>
      </div>
      <div class="time-card urgent">
        <div class="time-situation">아티스트 제작 긴급</div>
        <div class="time-value">당일</div>
        <div class="time-note">PM이 직접 처리</div>
      </div>
    </div>
  </div>


  <!-- ④ 이메일 템플릿 -->
  <div class="section" id="templates">
    <div class="section-header">
      <div class="section-num">4</div>
      <div class="section-title">이메일 템플릿 목록</div>
    </div>
    <p class="section-desc">모든 템플릿은 국/영문 버전을 병행 준비합니다. [ ] 안은 발송 전 필수 입력 항목입니다.</p>

    <div class="alert alert-blue" style="margin-bottom: 20px;">
      <div class="alert-icon">📝</div>
      <div class="alert-body"><strong>사용 방법</strong>각 템플릿 초안은 별도 '이메일 템플릿 모음집' 문서로 관리하거나 이 문서 하단에 부록으로 추가하는 것을 권장합니다.</div>
    </div>

    <div class="template-list">
      <div class="template-item">
        <div class="template-num">T-01</div>
        <div class="template-info">
          <div class="template-name">접수 완료 확인</div>
          <div class="template-when">접수 시 자동/수동 발송</div>
        </div>
        <span class="tag tag-blue">지원자 전체</span>
      </div>
      <div class="template-item">
        <div class="template-num">T-02</div>
        <div class="template-info">
          <div class="template-name">서류 누락 안내</div>
          <div class="template-when">접수 마감 전 확인 후 발송</div>
        </div>
        <span class="tag tag-orange">누락 지원자</span>
      </div>
      <div class="template-item">
        <div class="template-num">T-03</div>
        <div class="template-info">
          <div class="template-name">심사 진행 중 안내</div>
          <div class="template-when">접수 마감 후 1주 내</div>
        </div>
        <span class="tag tag-blue">지원자 전체</span>
      </div>
      <div class="template-item">
        <div class="template-num">T-04</div>
        <div class="template-info">
          <div class="template-name">선정 통보</div>
          <div class="template-when">결과 발표 전 개별 연락</div>
        </div>
        <span class="tag tag-green">선정자</span>
      </div>
      <div class="template-item">
        <div class="template-num">T-05</div>
        <div class="template-info">
          <div class="template-name">미선정 통보 <span style="font-size:12px; font-weight:400; color: var(--text-secondary);">— 감사 + 격려 구조</span></div>
          <div class="template-when">공식 결과 발표 후</div>
        </div>
        <span class="tag tag-gray">미선정자</span>
      </div>
      <div class="template-item">
        <div class="template-num">T-06</div>
        <div class="template-info">
          <div class="template-name">심사위원 위촉 안내 + 가이드북</div>
          <div class="template-when">심사 시작 2주 전</div>
        </div>
        <span class="tag tag-purple">심사위원</span>
      </div>
      <div class="template-item">
        <div class="template-num">T-07</div>
        <div class="template-info">
          <div class="template-name">심사 마감 리마인더</div>
          <div class="template-when">마감 1주 전 / 3일 전 / 당일</div>
        </div>
        <span class="tag tag-purple">심사위원</span>
      </div>
      <div class="template-item">
        <div class="template-num">T-08</div>
        <div class="template-info">
          <div class="template-name">일반 문의 답변</div>
          <div class="template-when">수시</div>
        </div>
        <span class="tag tag-gray">문의자</span>
      </div>
      <div class="template-item">
        <div class="template-num">T-09</div>
        <div class="template-info">
          <div class="template-name">사과 및 문제 해결 안내</div>
          <div class="template-when">오류/이슈 발생 시</div>
        </div>
        <span class="tag tag-red">영향받은 이해관계자</span>
      </div>
      <div class="template-item">
        <div class="template-num">T-10</div>
        <div class="template-info">
          <div class="template-name">지원자 마감 리마인더</div>
          <div class="template-when">마감 1주 전 / 3일 전 / 당일</div>
        </div>
        <span class="tag tag-blue">미접수 문의자 등</span>
      </div>
    </div>
  </div>


  <!-- ⑤ 브랜드 커뮤니케이션 -->
  <div class="section" id="brand">
    <div class="section-header">
      <div class="section-num">5</div>
      <div class="section-title">브랜드 커뮤니케이션</div>
    </div>

    <div class="card" style="margin-bottom: 20px;">
      <div class="card-header">
        <div class="card-icon" style="background: var(--blue-light);">💬</div>
        <div class="card-header-text">
          <div class="card-label">Brand Voice</div>
          <div class="card-title">브랜드 보이스 & Key Messages</div>
        </div>
      </div>
      <div class="card-body">
        <div class="row"><div class="row-key">핵심 메시지</div><div class="row-val"><strong>미디어 아트의 미래를 함께 만들어가는 어워드</strong></div></div>
        <div class="row"><div class="row-key">톤</div><div class="row-val">전문적이되 따뜻함 · 일방 통보보다 <strong>파트너십</strong> 강조</div></div>
        <div class="row"><div class="row-key">언어</div><div class="row-val">국/영문 병기 · 어려운 전문용어 지양 · 명확한 일정/기한 제시</div></div>
        <div class="row" style="border-bottom:none;"><div class="row-key" style="color: var(--yellow);">[ VH 확인 ]</div><div class="row-val" style="color: var(--text-secondary);">VH 어워드 기존 브랜드 보이스 및 자주 쓰던 표현 검토 후 반영</div></div>
      </div>
    </div>

    <h3 style="font-size: 16px; font-weight: 700; margin-bottom: 16px; letter-spacing: -0.3px;">✅ Do's & ❌ Don'ts</h3>
    <div class="do-dont">
      <div class="do-card">
        <div class="do-header">✅ DO — 권장</div>
        <div class="do-item">"함께 만들어가는", "창의적 도전을 응원합니다"</div>
        <div class="do-item">마감 기한 명확히 → 날짜 + 시간 + 시간대</div>
        <div class="do-item">선정/미선정 모두 감사 인사 포함</div>
        <div class="do-item">FAQ 기반 일관된 답변 유지</div>
        <div class="do-item">중요 결정은 이메일로 재확인</div>
        <div class="do-item">심사 결과 이의 제기 시 원칙적 답변</div>
      </div>
      <div class="dont-card">
        <div class="dont-header">❌ DON'T — 금지</div>
        <div class="dont-item">일방 통보조 표현 ("~하시기 바랍니다" 남발)</div>
        <div class="dont-item">불명확한 기한 ("곧", "빠른 시일 내")</div>
        <div class="dont-item">미선정자 무응답 또는 단순 거절</div>
        <div class="dont-item">담당자마다 다른 답변 제공</div>
        <div class="dont-item">카톡/슬랙으로만 결정 사항 전달</div>
        <div class="dont-item">개별 심사평 공개 또는 비공식 구두 답변</div>
      </div>
    </div>

    <div style="margin-top: 20px;">
      <h3 style="font-size: 16px; font-weight: 700; margin-bottom: 16px; letter-spacing: -0.3px;">📱 SNS 운영 기준</h3>
      <div class="card">
        <div class="card-body">
          <div class="row"><div class="row-key">포스팅 톤</div><div class="row-val">전문적 · 영감을 주는 톤 · 국/영문 병기 기본</div></div>
          <div class="row"><div class="row-key">해시태그</div><div class="row-val">공식 해시태그 + 미디어아트 관련 태그 통일 사용 <span class="tag tag-yellow">[ VH 확인: 기존 태그 목록 ]</span></div></div>
          <div class="row"><div class="row-key">댓글 응대</div><div class="row-val">긍정 댓글: 24시간 내 간단 반응 · 부정/민원성: 즉각 모니터링 → DM 유도 → 내부 보고</div></div>
          <div class="row"><div class="row-key">DM 문의</div><div class="row-val">간단 안내 가능 · 개인정보/접수 관련은 공식 이메일로 안내</div></div>
          <div class="row" style="border-bottom:none;"><div class="row-key" style="color: var(--red);">금지 사항</div><div class="row-val">심사 과정·결과 비공식 언급 · 특정 지원자 정보 노출 · 논란성 발언에 즉흥 대응</div></div>
        </div>
      </div>
    </div>
  </div>


  <!-- ⑥ 위기 대응 -->
  <div class="section" id="crisis">
    <div class="section-header">
      <div class="section-num">6</div>
      <div class="section-title">위기 대응 매뉴얼</div>
    </div>

    <h3 style="font-size: 15px; font-weight: 700; margin-bottom: 12px; letter-spacing: -0.3px;">📣 보고 체계</h3>
    <div class="flow" style="margin-bottom: 24px;">
      <div class="flow-step">실무자</div>
      <div class="flow-arrow">→</div>
      <div class="flow-step">PM</div>
      <div class="flow-arrow">→</div>
      <div class="flow-step">디렉터</div>
      <div class="flow-arrow">→</div>
      <div class="flow-step" style="background: var(--blue); color: white;">공식 입장 발표</div>
    </div>
    <div class="alert alert-orange" style="margin-bottom: 24px;">
      <div class="alert-icon">⚠️</div>
      <div class="alert-body"><strong>공식 입장은 반드시 디렉터 승인 후 발표합니다</strong>실무자와 PM은 즉각 보고에 집중하고, 외부 공식 대응은 디렉터가 결정합니다.</div>
    </div>

    <h3 style="font-size: 15px; font-weight: 700; margin-bottom: 12px; letter-spacing: -0.3px;">🚨 상황별 대응 원칙</h3>
    <div class="card">
      <div class="card-body" style="padding: 0;">
        <table class="tbl">
          <thead>
            <tr><th>상황</th><th>즉각 대응</th><th>공식 대응</th></tr>
          </thead>
          <tbody>
            <tr>
              <td><strong>민원 · 컴플레인</strong></td>
              <td>24시간 내 접수 확인 회신 · 담당자 배정</td>
              <td>원칙적 답변 유지 · 개별 심사평 공개 불가</td>
            </tr>
            <tr>
              <td><strong>심사 공정성 시비</strong></td>
              <td>즉각 내부 보고 · SNS 즉흥 대응 금지</td>
              <td>디렉터 승인 후 공식 입장 발표</td>
            </tr>
            <tr>
              <td><strong>기술 오류</strong><br><span style="font-size:11px; color: var(--text-secondary);">서버/플랫폼</span></td>
              <td>2시간 내 영향 범위 파악 · 접수 기간 연장 검토</td>
              <td>T-09 사과 템플릿 발송 · 해결 일정 안내</td>
            </tr>
            <tr>
              <td><strong>아티스트 개인 논란</strong></td>
              <td>즉각 내부 보고 · 공개 언급 보류</td>
              <td>법무/리스크 검토 후 디렉터 결정</td>
            </tr>
            <tr>
              <td><strong>개인정보 관련</strong></td>
              <td>즉각 내부 보고 · 해당 채널 접근 차단</td>
              <td>공식 사과 + 조치 사항 공지</td>
            </tr>
          </tbody>
        </table>
      </div>
    </div>
  </div>


  <!-- ⑦ 내부 운영 기반 -->
  <div class="section">
    <div class="section-header">
      <div class="section-num">7</div>
      <div class="section-title">내부 운영 기반</div>
    </div>
    <p class="section-desc">대외 커뮤니케이션의 일관성은 내부 체계에서 나옵니다.</p>

    <div class="grid-2" style="margin-bottom: 12px;">
      <div class="card">
        <div class="card-header">
          <div class="card-icon" style="background: var(--surface2);">🏢</div>
          <div class="card-header-text">
            <div class="card-label">Internal</div>
            <div class="card-title">내부 채널</div>
          </div>
        </div>
        <div class="card-body">
          <div class="row"><div class="row-key">슬랙</div><div class="row-val">프로젝트 진행 공유, 파일 전달</div></div>
          <div class="row"><div class="row-key">카톡</div><div class="row-val">즉각 알림 필요한 긴급 상황 한정</div></div>
          <div class="row" style="border-bottom:none;"><div class="row-key">이메일</div><div class="row-val">내부 공식 결정 기록</div></div>
        </div>
      </div>
      <div class="card">
        <div class="card-header">
          <div class="card-icon" style="background: var(--surface2);">📋</div>
          <div class="card-header-text">
            <div class="card-label">Operations</div>
            <div class="card-title">회의 & 보고</div>
          </div>
        </div>
        <div class="card-body">
          <div class="row"><div class="row-key">정기 회의</div><div class="row-val"><span class="tag tag-yellow">[ VH 확인: 기존 주기 ]</span></div></div>
          <div class="row"><div class="row-key">회의록</div><div class="row-val">회의 후 24시간 내 작성 → 슬랙/이메일 공유</div></div>
          <div class="row" style="border-bottom:none;"><div class="row-key">의사결정</div><div class="row-val">실무자 제안 → PM 검토 → 디렉터 최종</div></div>
        </div>
      </div>
    </div>
  </div>


  <!-- 부록: 체크리스트 -->
  <div class="section">
    <div class="section-header">
      <div class="section-num" style="background: var(--green);">✓</div>
      <div class="section-title">VH 어워드 반영 체크리스트</div>
    </div>
    <p class="section-desc">이 프로토콜을 VH 어워드에 적용하기 전, 아래 항목을 확인하고 업데이트하세요.</p>

    <div class="card">
      <div class="card-body" style="padding: 8px 20px;">
        <div class="checklist">
          <div class="check-item"><div class="check-box"></div><div><div class="check-text">아티스트 온보딩 기존 방식 검토 및 반영</div></div></div>
          <div class="check-item"><div class="check-box"></div><div><div class="check-text">심사 플랫폼(Awardforce 등) 접속 가이드 최신화</div></div></div>
          <div class="check-item"><div class="check-box"></div><div><div class="check-text">공식 해시태그 및 SNS 계정 정보 업데이트</div></div></div>
          <div class="check-item"><div class="check-box"></div><div><div class="check-text">브랜드 보이스 및 기존 공식 소개 문구 검토</div><div class="check-note">Key Message, 자주 쓰던 표현 목록 포함</div></div></div>
          <div class="check-item"><div class="check-box"></div><div><div class="check-text">이메일 템플릿 T-01 ~ T-10 국/영문 초안 작성</div></div></div>
          <div class="check-item"><div class="check-box"></div><div><div class="check-text">긴급 연락망 최신화</div><div class="check-note">실무자 · PM · 디렉터 연락처 및 백업 담당자 포함</div></div></div>
          <div class="check-item"><div class="check-box"></div><div><div class="check-text">정기 회의 일정 및 방식 확인</div></div></div>
          <div class="check-item"><div class="check-box"></div><div><div class="check-text">Tech Spec 양식 및 협의 기록 방식 확인</div><div class="check-note">작품 용량, 포맷, 전시 환경 관련 기존 양식 검토</div></div></div>
        </div>
      </div>
    </div>
  </div>


  <!-- FOOTER -->
  <div class="footer">
    <p>글로벌 미디어 아트 어워드 커뮤니케이션 프로토콜</p>
    <p style="margin-top: 4px;">VH 어워드 기존 운영 방식과 함께 검토 후 최종 확정하여 사용하세요.</p>
  </div>

</div>

</body>
</html>
