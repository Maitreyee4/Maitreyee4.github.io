<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Maitreyee Hatwalne | Senior Presales Engineer — HCLS & AI/ML</title>
<meta name="description" content="Senior Presales Engineer specialising in Healthcare, Life Sciences, AI/ML and Generative AI. Based in Pune, open to remote opportunities.">
<style>
  :root {
    --teal: #006D77;
    --teal-light: #83C5BE;
    --teal-bg: #EDF6F9;
    --dark: #22223B;
    --mid: #4A4E69;
    --muted: #6c757d;
    --light: #f8f9fa;
    --white: #ffffff;
    --border: #e0e0e0;
    --orange: #FF6B35;
    --purple: #4A4E69;
  }
  * { margin: 0; padding: 0; box-sizing: border-box; }
  html { scroll-behavior: smooth; }
  body { font-family: 'Segoe UI', system-ui, -apple-system, sans-serif; color: var(--dark); background: var(--white); line-height: 1.7; }

  /* NAV */
  nav {
    position: sticky; top: 0; z-index: 100;
    background: rgba(255,255,255,0.95); backdrop-filter: blur(8px);
    border-bottom: 1px solid var(--border);
    display: flex; align-items: center; justify-content: space-between;
    padding: 0 5%; height: 64px;
  }
  .nav-logo { font-size: 1.1rem; font-weight: 700; color: var(--teal); letter-spacing: -0.3px; }
  .nav-links { display: flex; gap: 2rem; list-style: none; }
  .nav-links a { text-decoration: none; color: var(--mid); font-size: 0.9rem; font-weight: 500; transition: color 0.2s; }
  .nav-links a:hover { color: var(--teal); }
  .nav-cta { background: var(--teal); color: white; padding: 8px 20px; border-radius: 6px; text-decoration: none; font-size: 0.88rem; font-weight: 600; transition: background 0.2s; }
  .nav-cta:hover { background: #005560; }
  .hamburger { display: none; cursor: pointer; flex-direction: column; gap: 5px; }
  .hamburger span { display: block; width: 22px; height: 2px; background: var(--dark); border-radius: 2px; }

  /* HERO */
  .hero {
    min-height: 92vh; display: flex; align-items: center;
    background: linear-gradient(135deg, #006D77 0%, #004D54 60%, #22223B 100%);
    padding: 80px 5% 60px; position: relative; overflow: hidden;
  }
  .hero::before {
    content: ''; position: absolute; top: -80px; right: -80px;
    width: 500px; height: 500px; border-radius: 50%;
    background: rgba(131,197,190,0.08); pointer-events: none;
  }
  .hero::after {
    content: ''; position: absolute; bottom: -120px; left: -60px;
    width: 400px; height: 400px; border-radius: 50%;
    background: rgba(255,107,53,0.06); pointer-events: none;
  }
  .hero-content { max-width: 680px; position: relative; z-index: 1; }
  .hero-badge { display: inline-flex; align-items: center; gap: 7px; background: rgba(131,197,190,0.2); border: 1px solid rgba(131,197,190,0.35); color: var(--teal-light); padding: 6px 14px; border-radius: 20px; font-size: 0.82rem; font-weight: 600; letter-spacing: 0.4px; margin-bottom: 1.5rem; }
  .hero-badge-dot { width: 7px; height: 7px; border-radius: 50%; background: #83C5BE; animation: pulse 2s infinite; }
  @keyframes pulse { 0%,100%{opacity:1;} 50%{opacity:0.4;} }
  .hero h1 { font-size: clamp(2.2rem, 5vw, 3.2rem); font-weight: 800; color: white; line-height: 1.15; margin-bottom: 1rem; letter-spacing: -0.5px; }
  .hero h1 span { color: var(--teal-light); }
  .hero-tagline { font-size: 1.1rem; color: rgba(255,255,255,0.75); margin-bottom: 2rem; max-width: 540px; }
  .hero-tags { display: flex; flex-wrap: wrap; gap: 10px; margin-bottom: 2.5rem; }
  .hero-tag { background: rgba(255,255,255,0.1); border: 1px solid rgba(255,255,255,0.2); color: rgba(255,255,255,0.85); padding: 5px 14px; border-radius: 20px; font-size: 0.82rem; }
  .hero-btns { display: flex; gap: 14px; flex-wrap: wrap; }
  .btn-primary { background: white; color: var(--teal); padding: 13px 28px; border-radius: 8px; font-weight: 700; text-decoration: none; font-size: 0.95rem; transition: all 0.2s; }
  .btn-primary:hover { background: var(--teal-bg); transform: translateY(-1px); }
  .btn-secondary { background: transparent; color: white; border: 1.5px solid rgba(255,255,255,0.4); padding: 12px 28px; border-radius: 8px; font-weight: 600; text-decoration: none; font-size: 0.95rem; transition: all 0.2s; }
  .btn-secondary:hover { border-color: white; background: rgba(255,255,255,0.08); }
  .hero-stats { display: flex; gap: 2.5rem; margin-top: 3rem; padding-top: 2rem; border-top: 1px solid rgba(255,255,255,0.12); flex-wrap: wrap; }
  .hero-stat-num { font-size: 1.8rem; font-weight: 800; color: white; display: block; }
  .hero-stat-label { font-size: 0.8rem; color: rgba(255,255,255,0.6); }

  /* SECTIONS */
  section { padding: 80px 5%; }
  .section-label { font-size: 0.78rem; font-weight: 700; letter-spacing: 1.5px; text-transform: uppercase; color: var(--teal); margin-bottom: 0.6rem; }
  .section-title { font-size: clamp(1.6rem, 3vw, 2.2rem); font-weight: 800; color: var(--dark); margin-bottom: 0.8rem; letter-spacing: -0.3px; }
  .section-sub { font-size: 1rem; color: var(--muted); max-width: 560px; }
  .section-head { margin-bottom: 3rem; }
  .center { text-align: center; }
  .center .section-sub { margin: 0 auto; }

  /* ABOUT */
  .about { background: var(--light); }
  .about-grid { display: grid; grid-template-columns: 1fr 1.4fr; gap: 4rem; align-items: center; }
  .about-avatar { width: 280px; height: 280px; border-radius: 50%; background: linear-gradient(135deg, var(--teal), #004D54); display: flex; align-items: center; justify-content: center; font-size: 5rem; color: white; margin: 0 auto; border: 6px solid var(--teal-bg); }
  .about-right p { color: var(--mid); margin-bottom: 1rem; font-size: 0.98rem; }
  .about-highlights { display: grid; grid-template-columns: 1fr 1fr; gap: 12px; margin-top: 1.5rem; }
  .about-chip { background: var(--teal-bg); border: 1px solid rgba(0,109,119,0.2); padding: 8px 14px; border-radius: 6px; font-size: 0.83rem; font-weight: 600; color: var(--teal); }

  /* WINS */
  .wins-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(300px, 1fr)); gap: 1.5rem; }
  .win-card { background: white; border: 1px solid var(--border); border-radius: 12px; padding: 1.5rem; transition: all 0.25s; position: relative; overflow: hidden; }
  .win-card::before { content: ''; position: absolute; top: 0; left: 0; right: 0; height: 4px; background: var(--teal); border-radius: 12px 12px 0 0; }
  .win-card:hover { transform: translateY(-4px); box-shadow: 0 12px 32px rgba(0,109,119,0.12); border-color: var(--teal-light); }
  .win-icon { font-size: 1.8rem; margin-bottom: 0.8rem; }
  .win-title { font-size: 1rem; font-weight: 700; color: var(--dark); margin-bottom: 0.5rem; }
  .win-desc { font-size: 0.88rem; color: var(--muted); margin-bottom: 1rem; line-height: 1.6; }
  .win-metric { background: var(--teal-bg); border-left: 3px solid var(--teal); padding: 8px 12px; border-radius: 0 6px 6px 0; font-size: 0.83rem; font-weight: 600; color: var(--teal); }

  /* SERVICES */
  .services { background: var(--light); }
  .services-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(250px, 1fr)); gap: 1.5rem; }
  .service-card { background: white; border: 1px solid var(--border); border-radius: 12px; padding: 1.8rem; transition: all 0.25s; }
  .service-card:hover { border-color: var(--teal); box-shadow: 0 8px 24px rgba(0,109,119,0.1); }
  .service-icon { width: 48px; height: 48px; border-radius: 10px; background: var(--teal-bg); display: flex; align-items: center; justify-content: center; font-size: 1.4rem; margin-bottom: 1rem; }
  .service-title { font-size: 1rem; font-weight: 700; color: var(--dark); margin-bottom: 0.5rem; }
  .service-desc { font-size: 0.87rem; color: var(--muted); line-height: 1.6; }
  .service-tags { display: flex; flex-wrap: wrap; gap: 6px; margin-top: 1rem; }
  .service-tag { background: var(--teal-bg); color: var(--teal); padding: 3px 10px; border-radius: 20px; font-size: 0.75rem; font-weight: 600; }

  /* RESUME */
  .resume-section { }
  .timeline { position: relative; padding-left: 2rem; }
  .timeline::before { content: ''; position: absolute; left: 0; top: 8px; bottom: 0; width: 2px; background: var(--teal-light); }
  .timeline-item { position: relative; margin-bottom: 2.5rem; }
  .timeline-dot { width: 14px; height: 14px; border-radius: 50%; background: var(--teal); border: 3px solid white; box-shadow: 0 0 0 2px var(--teal); position: absolute; left: -2.43rem; top: 4px; }
  .timeline-date { font-size: 0.78rem; font-weight: 700; color: var(--teal); letter-spacing: 0.5px; text-transform: uppercase; margin-bottom: 0.3rem; }
  .timeline-role { font-size: 1.05rem; font-weight: 700; color: var(--dark); }
  .timeline-company { font-size: 0.9rem; color: var(--mid); font-weight: 600; margin-bottom: 0.6rem; }
  .timeline-points { list-style: none; }
  .timeline-points li { font-size: 0.88rem; color: var(--muted); padding: 3px 0 3px 16px; position: relative; line-height: 1.5; }
  .timeline-points li::before { content: '→'; position: absolute; left: 0; color: var(--teal); font-size: 0.8rem; }
  .skills-grid { display: grid; grid-template-columns: repeat(auto-fill, minmax(120px, 1fr)); gap: 10px; margin-top: 2rem; }
  .skill-pill { background: var(--teal-bg); border: 1px solid rgba(0,109,119,0.2); color: var(--teal); padding: 7px 12px; border-radius: 6px; font-size: 0.8rem; font-weight: 600; text-align: center; }
  .cert-grid { display: flex; gap: 1rem; flex-wrap: wrap; margin-top: 1.5rem; }
  .cert-card { background: white; border: 1px solid var(--border); border-radius: 10px; padding: 1rem 1.5rem; display: flex; align-items: center; gap: 12px; }
  .cert-badge { width: 42px; height: 42px; border-radius: 50%; background: #FFF8E1; display: flex; align-items: center; justify-content: center; font-size: 1.3rem; }
  .cert-name { font-size: 0.88rem; font-weight: 700; color: var(--dark); }
  .cert-issuer { font-size: 0.78rem; color: var(--muted); }
  .resume-download { display: inline-flex; align-items: center; gap: 8px; background: var(--teal); color: white; padding: 12px 24px; border-radius: 8px; font-weight: 700; text-decoration: none; font-size: 0.92rem; margin-top: 2rem; transition: background 0.2s; }
  .resume-download:hover { background: #005560; }
  .resume-grid { display: grid; grid-template-columns: 1.2fr 1fr; gap: 4rem; }

  /* CONTACT */
  .contact { background: linear-gradient(135deg, #006D77, #22223B); color: white; text-align: center; }
  .contact .section-label { color: var(--teal-light); }
  .contact .section-title { color: white; }
  .contact .section-sub { color: rgba(255,255,255,0.7); }
  .contact-links { display: flex; gap: 1rem; justify-content: center; flex-wrap: wrap; margin-top: 2rem; }
  .contact-btn { display: inline-flex; align-items: center; gap: 8px; padding: 13px 24px; border-radius: 8px; font-weight: 700; text-decoration: none; font-size: 0.92rem; transition: all 0.2s; }
  .contact-btn-primary { background: white; color: var(--teal); }
  .contact-btn-primary:hover { background: var(--teal-bg); transform: translateY(-1px); }
  .contact-btn-secondary { background: transparent; color: white; border: 1.5px solid rgba(255,255,255,0.35); }
  .contact-btn-secondary:hover { background: rgba(255,255,255,0.1); border-color: white; }
  .contact-detail { font-size: 0.9rem; color: rgba(255,255,255,0.6); margin-top: 1.5rem; }

  /* FOOTER */
  footer { background: var(--dark); color: rgba(255,255,255,0.5); text-align: center; padding: 1.5rem; font-size: 0.82rem; }

  /* RESPONSIVE */
  @media (max-width: 768px) {
    .nav-links { display: none; }
    .hamburger { display: flex; }
    .about-grid { grid-template-columns: 1fr; text-align: center; gap: 2rem; }
    .about-highlights { grid-template-columns: 1fr; }
    .resume-grid { grid-template-columns: 1fr; gap: 2rem; }
    .hero-stats { gap: 1.5rem; }
    section { padding: 60px 5%; }
  }
</style>
</head>
<body>

<!-- NAV -->
<nav>
  <div class="nav-logo">Maitreyee Hatwalne</div>
  <ul class="nav-links">
    <li><a href="#about">About</a></li>
    <li><a href="#wins">Quick Wins</a></li>
    <li><a href="#services">Services</a></li>
    <li><a href="#resume">Resume</a></li>
    <li><a href="#contact">Contact</a></li>
  </ul>
  <a href="mailto:hatwalnemaitreyee@gmail.com" class="nav-cta">Hire Me</a>
  <div class="hamburger" onclick="this.classList.toggle('open')">
    <span></span><span></span><span></span>
  </div>
</nav>

<!-- HERO -->
<section class="hero" id="home">
  <div class="hero-content">
    <div class="hero-badge">
      <div class="hero-badge-dot"></div>
      Open to Remote & Pune Opportunities
    </div>
    <h1>Senior Presales Engineer<br><span>in HCLS & AI/ML</span></h1>
    <p class="hero-tagline">I bridge the gap between cutting-edge AI solutions and healthcare clients — turning complex technology into compelling business outcomes.</p>
    <div class="hero-tags">
      <span class="hero-tag">Healthcare & Life Sciences</span>
      <span class="hero-tag">Generative AI</span>
      <span class="hero-tag">RFP Leadership</span>
      <span class="hero-tag">Solution Design</span>
      <span class="hero-tag">Google Cloud ACE</span>
    </div>
    <div class="hero-btns">
      <a href="#wins" class="btn-primary">View My Wins</a>
      <a href="#contact" class="btn-secondary">Get In Touch</a>
    </div>
    <div class="hero-stats">
      <div>
        <span class="hero-stat-num">3+</span>
        <span class="hero-stat-label">Years HCLS Presales</span>
      </div>
      <div>
        <span class="hero-stat-num">50+</span>
        <span class="hero-stat-label">RFPs / RFIs Delivered</span>
      </div>
      <div>
        <span class="hero-stat-num">8.98</span>
        <span class="hero-stat-label">B.E. CGPA</span>
      </div>
      <div>
        <span class="hero-stat-num">2</span>
        <span class="hero-stat-label">Google Certifications</span>
      </div>
    </div>
  </div>
</section>

<!-- ABOUT -->
<section class="about" id="about">
  <div class="about-grid">
    <div style="text-align:center;">
      <div class="about-avatar">MH</div>
      <p style="margin-top:1rem; font-size:0.85rem; color:var(--muted);">Pune, Maharashtra · Remote-Ready</p>
      <p style="font-size:0.85rem; color:var(--muted);">9075304387 · hatwalnemaitreyee@gmail.com</p>
    </div>
    <div class="about-right">
      <div class="section-label">About Me</div>
      <h2 class="section-title">Where Healthcare Meets AI Strategy</h2>
      <p>I'm a Senior Presales Engineer at Quantiphi Analytics Solutions, where I've been driving end-to-end presales for Healthcare, Life Sciences, and AI/ML solutions since 2022 — straight out of engineering with a 8.98 CGPA from PCCOE.</p>
      <p>My work lives at the intersection of technical depth and business storytelling. I craft RFPs, lead solution design workshops, build proof-of-concepts, and turn a client's messy problem into a crisp pitch deck that wins deals.</p>
      <p>I hold a <strong>Google Associate Cloud Engineer</strong> certification and completed the <strong>Google Gen AI Learning Path</strong> — and I won Quantiphi's <strong>Kaizen Fish Eye Award</strong> for exceptional problem-solving and cross-team impact.</p>
      <div class="about-highlights">
        <div class="about-chip">🏆 Kaizen Fish Eye Award</div>
        <div class="about-chip">☁️ Google ACE Certified</div>
        <div class="about-chip">🤖 GenAI Learning Path</div>
        <div class="about-chip">🏥 HCLS Domain Expert</div>
        <div class="about-chip">📊 RFP &amp; Proposal Leader</div>
        <div class="about-chip">🔬 Life Sciences Focus</div>
      </div>
    </div>
  </div>
</section>

<!-- QUICK WINS -->
<section id="wins">
  <div class="section-head center">
    <div class="section-label">Impact Stories</div>
    <h2 class="section-title">Quick Wins & Client Impact</h2>
    <p class="section-sub">Real outcomes I've driven for healthcare and life sciences clients through presales leadership.</p>
  </div>
  <div class="wins-grid">
    <div class="win-card">
      <div class="win-icon">🏥</div>
      <div class="win-title">End-to-End HCLS RFP Leadership</div>
      <div class="win-desc">Led complete RFI/RFP/RFQ lifecycle for a major healthcare analytics opportunity — from requirements gathering and solution architecture to final pitch deck and executive presentation.</div>
      <div class="win-metric">✓ Secured new business for Quantiphi's HCLS practice</div>
    </div>
    <div class="win-card">
      <div class="win-icon">💊</div>
      <div class="win-title">Pharma Account Management Excellence</div>
      <div class="win-desc">Managed multiple pharma accounts simultaneously — maintaining updated collaterals, dashboards, and project reports while overseeing financials and preventing client escalations.</div>
      <div class="win-metric">✓ Zero escalations through proactive reporting</div>
    </div>
    <div class="win-card">
      <div class="win-icon">🤖</div>
      <div class="win-title">GenAI Solution Positioning</div>
      <div class="win-desc">Leveraged emerging Generative AI capabilities to craft differentiated proposals for HCLS clients — positioning LLM-based solutions for clinical note summarization and prior auth automation.</div>
      <div class="win-metric">✓ Led GenAI narrative for 10+ client engagements</div>
    </div>
    <div class="win-card">
      <div class="win-icon">⚙️</div>
      <div class="win-title">Proposal Process Optimisation</div>
      <div class="win-desc">Redesigned internal proposal workflows, improving consistency, quality, and turnaround speed. Created reusable SOW templates, pitch decks, and technical documentation frameworks.</div>
      <div class="win-metric">✓ Measurably improved proposal quality & client satisfaction</div>
    </div>
    <div class="win-card">
      <div class="win-icon">🤝</div>
      <div class="win-title">Cross-Functional Deal Orchestration</div>
      <div class="win-desc">Spearheaded collaboration across Sales, Presales, Product, and Engineering teams to build client-centric solutions — acting as the connective tissue across functions in complex deals.</div>
      <div class="win-metric">✓ Reduced handoff friction across 4 departments</div>
    </div>
    <div class="win-card" style="border-color: #FFD700; --tw-border: #FFD700;">
      <div style="position:absolute; top:0; left:0; right:0; height:4px; background: linear-gradient(90deg, #FFD700, #FFA500); border-radius: 12px 12px 0 0;"></div>
      <div class="win-icon">🏆</div>
      <div class="win-title">Kaizen Fish Eye Award — Quantiphi</div>
      <div class="win-desc">Company-wide recognition for exceptional problem-solving, innovation, and cross-team collaboration — driving impactful solutions and measurable contribution to organisational success.</div>
      <div class="win-metric" style="background: #FFF8E1; border-left-color: #FFA500; color: #854F0B;">✓ Top award at Quantiphi Analytics Solutions</div>
    </div>
  </div>
</section>

<!-- SERVICES -->
<section class="services" id="services">
  <div class="section-head center">
    <div class="section-label">What I Bring</div>
    <h2 class="section-title">Services & Capabilities</h2>
    <p class="section-sub">Core presales capabilities I deliver across the full sales cycle in HCLS and AI/ML contexts.</p>
  </div>
  <div class="services-grid">
    <div class="service-card">
      <div class="service-icon">📋</div>
      <div class="service-title">RFP / RFI / RFQ Management</div>
      <div class="service-desc">End-to-end ownership of competitive response processes — from initial review and solution mapping to final submission and client presentation.</div>
      <div class="service-tags">
        <span class="service-tag">HCLS Domain</span>
        <span class="service-tag">Proposal Writing</span>
        <span class="service-tag">SOW Creation</span>
      </div>
    </div>
    <div class="service-card">
      <div class="service-icon">🎯</div>
      <div class="service-title">Solution Design & Demo Engineering</div>
      <div class="service-desc">Tailored solution architecture and live demonstrations aligned to client-specific healthcare workflows — from clinical NLP to claims analytics and GenAI applications.</div>
      <div class="service-tags">
        <span class="service-tag">AI/ML</span>
        <span class="service-tag">GenAI</span>
        <span class="service-tag">GCP</span>
      </div>
    </div>
    <div class="service-card">
      <div class="service-icon">💼</div>
      <div class="service-title">Strategic Account Management</div>
      <div class="service-desc">Building and sustaining long-term client relationships in pharma, payer, and provider segments — with a focus on expansion, retention, and escalation prevention.</div>
      <div class="service-tags">
        <span class="service-tag">Pharma</span>
        <span class="service-tag">Payer/Provider</span>
        <span class="service-tag">CRM</span>
      </div>
    </div>
    <div class="service-card">
      <div class="service-icon">📊</div>
      <div class="service-title">Business Development & Marketing</div>
      <div class="service-desc">Creating marketing assets — brochures, webinar content, flyers — and driving pipeline through outreach, partnerships, and event-based strategies.</div>
      <div class="service-tags">
        <span class="service-tag">Pipeline Growth</span>
        <span class="service-tag">Enablement</span>
        <span class="service-tag">Content</span>
      </div>
    </div>
    <div class="service-card">
      <div class="service-icon">🔍</div>
      <div class="service-title">Requirements Gathering & Discovery</div>
      <div class="service-desc">Structured discovery to translate complex client needs into technical documentation — requirements workshops, stakeholder mapping, and Statements of Work.</div>
      <div class="service-tags">
        <span class="service-tag">Discovery</span>
        <span class="service-tag">SOW</span>
        <span class="service-tag">Stakeholder Mgmt</span>
      </div>
    </div>
    <div class="service-card">
      <div class="service-icon">☁️</div>
      <div class="service-title">Cloud & AI/ML Expertise</div>
      <div class="service-desc">Deep working knowledge of Google Cloud Platform, AI/ML frameworks, and Generative AI — enough to position, demo, and defend architectures with technical buyers.</div>
      <div class="service-tags">
        <span class="service-tag">Google Cloud ACE</span>
        <span class="service-tag">Vertex AI</span>
        <span class="service-tag">GenAI</span>
      </div>
    </div>
  </div>
</section>

<!-- RESUME -->
<section id="resume">
  <div class="section-head">
    <div class="section-label">Career Journey</div>
    <h2 class="section-title">Resume & Experience</h2>
    <p class="section-sub">3+ years of progressive presales growth in healthcare and AI/ML technology.</p>
  </div>
  <div class="resume-grid">
    <div>
      <h3 style="font-size:1rem; font-weight:700; color:var(--dark); margin-bottom:1.5rem; padding-bottom:0.5rem; border-bottom:2px solid var(--teal);">Work Experience</h3>
      <div class="timeline">
        <div class="timeline-item">
          <div class="timeline-dot"></div>
          <div class="timeline-date">Jul 2022 — Present</div>
          <div class="timeline-role">Senior Sales / Presales Engineer</div>
          <div class="timeline-company">Quantiphi Analytics Solutions</div>
          <ul class="timeline-points">
            <li>Led end-to-end RFI, RFP, and RFQ processes for HCLS and AI/ML solutions</li>
            <li>Gathered client requirements and created SOWs, pitch decks, and proposals</li>
            <li>Spearheaded cross-functional collaboration across Sales, Product, and Engineering</li>
            <li>Drove revenue through customised account strategies in healthcare and pharma</li>
            <li>Positioned GenAI and AI/ML solutions for clinical and life sciences clients</li>
          </ul>
        </div>
        <div class="timeline-item">
          <div class="timeline-dot"></div>
          <div class="timeline-date">Jul 2022 — Present</div>
          <div class="timeline-role">Sales Business Analyst</div>
          <div class="timeline-company">Quantiphi Analytics Solutions</div>
          <ul class="timeline-points">
            <li>Managed pharma accounts with dashboards, collaterals, and financial reporting</li>
            <li>Drove new revenue through partnerships, outreach, and event strategies</li>
            <li>Managed Azure DevOps for project tracking and escalation prevention</li>
          </ul>
        </div>
        <div class="timeline-item">
          <div class="timeline-dot"></div>
          <div class="timeline-date">2018 — 2022</div>
          <div class="timeline-role">B.E. Engineering</div>
          <div class="timeline-company">Pimpri Chinchwad College of Engineering · CGPA 8.98</div>
        </div>
      </div>
    </div>
    <div>
      <h3 style="font-size:1rem; font-weight:700; color:var(--dark); margin-bottom:1.5rem; padding-bottom:0.5rem; border-bottom:2px solid var(--teal);">Key Skills</h3>
      <div class="skills-grid">
        <div class="skill-pill">Sales Planning</div>
        <div class="skill-pill">RFP / RFI</div>
        <div class="skill-pill">AI / ML</div>
        <div class="skill-pill">GenAI</div>
        <div class="skill-pill">Google Cloud</div>
        <div class="skill-pill">HCLS Domain</div>
        <div class="skill-pill">Life Sciences</div>
        <div class="skill-pill">Account Mgmt</div>
        <div class="skill-pill">Demo Design</div>
        <div class="skill-pill">Proposal Writing</div>
        <div class="skill-pill">Requirements</div>
        <div class="skill-pill">Azure DevOps</div>
        <div class="skill-pill">MySQL</div>
        <div class="skill-pill">MS Office</div>
        <div class="skill-pill">G Suite</div>
        <div class="skill-pill">Stakeholder Mgmt</div>
      </div>
      <h3 style="font-size:1rem; font-weight:700; color:var(--dark); margin: 2rem 0 1rem; padding-bottom:0.5rem; border-bottom:2px solid var(--teal);">Certifications</h3>
      <div class="cert-grid" style="flex-direction:column;">
        <div class="cert-card">
          <div class="cert-badge">☁️</div>
          <div>
            <div class="cert-name">Google Associate Cloud Engineer</div>
            <div class="cert-issuer">Google Cloud · Valid until Aug 2026</div>
          </div>
        </div>
        <div class="cert-card">
          <div class="cert-badge">🤖</div>
          <div>
            <div class="cert-name">Google Gen AI Learning Path</div>
            <div class="cert-issuer">Google Cloud</div>
          </div>
        </div>
        <div class="cert-card" style="border-color:#FFD700;">
          <div class="cert-badge">🏆</div>
          <div>
            <div class="cert-name">Kaizen Fish Eye Award</div>
            <div class="cert-issuer">Quantiphi Analytics Solutions</div>
          </div>
        </div>
      </div>
      <a href="#contact" class="resume-download">⬇ Download Full Resume</a>
    </div>
  </div>
</section>

<!-- CONTACT -->
<section class="contact" id="contact">
  <div class="section-label">Let's Connect</div>
  <h2 class="section-title" style="margin-bottom:0.8rem;">Ready to Work Together?</h2>
  <p class="section-sub" style="margin:0 auto 0.8rem;">Available for Senior Presales Engineer roles — remote or Pune-based. Let's talk HCLS, AI/ML, and how I can drive revenue for your team.</p>
  <p class="contact-detail">📍 Pune, Maharashtra · 📞 9075304387 · ✉️ hatwalnemaitreyee@gmail.com</p>
  <div class="contact-links">
    <a href="mailto:hatwalnemaitreyee@gmail.com" class="contact-btn contact-btn-primary">✉️ Email Me</a>
    <a href="https://www.linkedin.com/in/maitreyee-hatwalne-188127218/" target="_blank" class="contact-btn contact-btn-secondary">LinkedIn Profile</a>
  </div>
</section>

<!-- FOOTER -->
<footer>
  <p>© 2025 Maitreyee Hatwalne · Senior Presales Engineer — HCLS & AI/ML · Pune, India</p>
</footer>

</body>
</html>
