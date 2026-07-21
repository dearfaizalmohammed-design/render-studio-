# render-studio-

<!DOCTYPE html>

<html lang="en">

<head>

<meta charset="UTF-8">

<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>Render Studio â€” Web Design & Development</title>

<meta name="description" content="Render Studio designs and builds custom websites for small businesses and startups. One team, from first sketch to shipped site.">

<meta name="theme-color" content="#FFFFFF" media="(prefers-color-scheme: light)">

<meta name="theme-color" content="#0E0E1A" media="(prefers-color-scheme: dark)">

<link rel="icon" href="data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 28 28'%3E%3Crect x='2' y='2' width='18' height='18' rx='6' fill='%232B36F0'/%3E%3Crect x='8' y='8' width='18' height='18' rx='6' fill='%23FF4438' opacity='0.85'/%3E%3C/svg%3E">

<link rel="preconnect" href="https://api.fontshare.com">

<link rel="stylesheet" href="https://api.fontshare.com/v2/css?f[]=clash-display@600,700&f[]=satoshi@400,500,700&display=swap">

<link rel="preconnect" href="https://fonts.googleapis.com">

<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>

<link href="https://fonts.googleapis.com/css2?family=JetBrains+Mono:wght@400;500;600&display=swap" rel="stylesheet">

<style>

  :root{

    --canvas:#FFFFFF;

    --canvas-alt:#F1F2F6;

    --ink:#0E0E1A;

    --ink-soft:rgba(14,14,26,.64);

    --ink-faint:rgba(14,14,26,.4);

    --cobalt:#2B36F0;

    --cobalt-dark:#1C25B0;

    --flame:#FF4438;

    --zest:#FFD84D;

    --line:rgba(14,14,26,.12);

    --canvas-line:rgba(255,255,255,.18);



    --font-display:'Clash Display','Satoshi',system-ui,sans-serif;

    --font-body:'Satoshi',system-ui,-apple-system,sans-serif;

    --font-mono:'JetBrains Mono',ui-monospace,'SFMono-Regular',monospace;



    --r-sm:10px;

    --r-md:20px;

    --r-lg:28px;

    --r-pill:999px;

    --ease:cubic-bezier(.16,1,.3,1);

    --shadow:0 24px 48px -24px rgba(14,14,26,.28);

    --nav-h:84px;

  }



  *,*::before,*::after{box-sizing:border-box;margin:0;padding:0}

  html{scroll-behavior:smooth}

  body{

    font-family:var(--font-body);

    background:var(--canvas);

    color:var(--ink);

    line-height:1.6;

    -webkit-font-smoothing:antialiased;

    overflow-x:hidden;

  }

  img,svg{display:block;max-width:100%}

  a{color:inherit;text-decoration:none}

  ul,ol{list-style:none}

  section{scroll-margin-top:var(--nav-h)}

  ::selection{background:var(--cobalt);color:#fff}



  h1,h2,h3{font-family:var(--font-display);font-weight:600;letter-spacing:-.02em;line-height:1.02}



  .visually-hidden {

    position: absolute; width: 1px; height: 1px; padding: 0; margin: -1px; overflow: hidden; clip: rect(0, 0, 0, 0); white-space: nowrap; border: 0;

  }



  .eyebrow{

    font-family:var(--font-mono);

    font-size:.78rem;

    letter-spacing:.08em;

    text-transform:uppercase;

    color:var(--cobalt);

    margin-bottom:16px;

    display:inline-block;

  }



  .section-inner{max-width:1180px;margin:0 auto;padding:0 32px}

  .section{padding:120px 0}

  .section-title{font-size:clamp(2rem,1.5rem + 2vw,3.1rem);max-width:14ch;margin-bottom:20px}

  .section-title.light{color:#fff}

  .section-lede{color:var(--ink-soft);font-size:1.1rem;max-width:52ch}



  a:focus-visible,button:focus-visible,input:focus-visible{outline:2px solid var(--cobalt);outline-offset:3px;border-radius:4px}



  /* ---------- buttons ---------- */

  .btn{

    display:inline-flex;align-items:center;gap:8px;

    font-family:var(--font-body);font-weight:700;font-size:.95rem;

    padding:15px 26px;border-radius:var(--r-pill);

    transition:transform .3s var(--ease),background .3s var(--ease),box-shadow .3s var(--ease);

    white-space:nowrap;border:1px solid transparent;cursor:pointer;

  }

  .btn-primary{background:var(--ink);color:#fff}

  .btn-primary:hover{background:var(--cobalt);transform:translateY(-2px);box-shadow:var(--shadow)}

  .btn-ghost{background:transparent;color:var(--ink);border-color:var(--line)}

  .btn-ghost:hover{border-color:var(--ink);transform:translateY(-2px)}

  .btn-light{background:#fff;color:var(--ink)}

  .btn-light:hover{transform:translateY(-2px);box-shadow:0 24px 48px -20px rgba(0,0,0,.35)}



  /* ---------- nav ---------- */

  .nav{

    position:sticky;top:0;z-index:100;

    background:rgba(255,255,255,.78);

    backdrop-filter:blur(14px);-webkit-backdrop-filter:blur(14px);

    border-bottom:1px solid var(--line);

  }

  .nav-inner{

    max-width:1180px;margin:0 auto;padding:0 32px;height:var(--nav-h);

    display:flex;align-items:center;justify-content:space-between;gap:24px;

  }

  .logo{display:flex;align-items:center;gap:10px;font-family:var(--font-display);font-weight:700;font-size:1.15rem}

  .logo-sub{font-family:var(--font-mono);font-weight:500;font-size:.62rem;letter-spacing:.1em;text-transform:uppercase;color:var(--ink-soft);display:block;margin-top:-2px}

  .nav-links{display:flex;align-items:center;gap:36px}

  .nav-links a{font-size:.95rem;font-weight:500;position:relative;padding:4px 0}

  .nav-links a::after{content:"";position:absolute;left:0;bottom:0;width:0;height:2px;background:var(--cobalt);transition:width .3s var(--ease)}

  .nav-links a:hover::after{width:100%}

  .nav-cta{display:inline-flex}

  .nav-toggle{display:none;flex-direction:column;justify-content:center;gap:5px;width:40px;height:40px;background:none;border:none;cursor:pointer}

  .nav-toggle span{display:block;width:22px;height:2px;background:var(--ink);transition:transform .3s var(--ease),opacity .3s var(--ease)}

  .nav-toggle.open span:nth-child(1){transform:translateY(7px) rotate(45deg)}

  .nav-toggle.open span:nth-child(2){opacity:0}

  .nav-toggle.open span:nth-child(3){transform:translateY(-7px) rotate(-45deg)}

  .nav-mobile{

    display:none;flex-direction:column;gap:4px;padding:8px 32px 28px;

    max-height:0;overflow:hidden;transition:max-height .35s var(--ease);

  }

  .nav-mobile.open{max-height:400px}

  .nav-mobile a{padding:12px 0;font-size:1.05rem;font-weight:500;border-bottom:1px solid var(--line)}

  .nav-mobile .btn{margin-top:16px;justify-content:center}



  /* ---------- hero ---------- */

  .hero{padding:88px 0 0;position:relative}

  .hero-inner{max-width:1180px;margin:0 auto;padding:0 32px;position:relative}

  .hero-title{font-size:clamp(2.6rem,2rem + 4vw,5.6rem);max-width:15ch}

  .hero-highlight{color:var(--cobalt)}

  .hero-sub{font-size:1.15rem;color:var(--ink-soft);max-width:46ch;margin:28px 0 36px}

  .hero-actions{display:flex;gap:16px;flex-wrap:wrap;margin-bottom:96px}



  .chip{

    position:absolute;

    font-family:var(--font-mono);font-size:.78rem;font-weight:500;

    background:#fff;border:1px solid var(--line);border-radius:var(--r-sm);

    padding:9px 14px;box-shadow:var(--shadow);

    display:flex;align-items:center;gap:8px;

    animation:bob 6s ease-in-out infinite;

  }

  .chip-dot{width:9px;height:9px;border-radius:50%;flex-shrink:0}

  .chip-1{top:2%;right:6%;animation-delay:0s}

  .chip-1 .chip-dot{background:var(--cobalt)}

  .chip-2{top:32%;right:-1%;animation-delay:1.4s}

  .chip-2 .chip-dot{background:var(--flame)}

  .chip-3{top:58%;right:14%;animation-delay:2.8s}

  .chip-3 .chip-dot{background:var(--zest)}

  .chip-4{top:8%;left:62%;animation-delay:.7s}

  @keyframes bob{0%,100%{transform:translateY(0)}50%{transform:translateY(-10px)}}

  @media (max-width:1080px){.chip{display:none}}



  .marquee{overflow:hidden;border-top:1px solid var(--line);border-bottom:1px solid var(--line);padding:20px 0}

  .marquee-track{display:flex;gap:28px;width:max-content;animation:marquee 30s linear infinite}

  .marquee:hover .marquee-track,

  .marquee:focus-within .marquee-track{animation-play-state:paused}

  .marquee-track span{font-family:var(--font-mono);font-size:.82rem;letter-spacing:.06em;text-transform:uppercase;color:var(--ink-soft);white-space:nowrap}

  @keyframes marquee{from{transform:translateX(0)}to{transform:translateX(-50%)}}



  /* ---------- tag ---------- */

  .tag{

    display:inline-flex;font-family:var(--font-mono);font-size:.75rem;

    color:var(--cobalt);background:rgba(43,54,240,.08);border:1px solid rgba(43,54,240,.22);

    padding:5px 12px;border-radius:var(--r-pill);

  }



  /* ---------- services ---------- */

  .grid-services{display:grid;grid-template-columns:1fr 1fr;gap:24px;margin-top:56px}

  .card-service{

    padding:36px;border:1px solid var(--line);border-radius:var(--r-lg);

    transition:transform .35s var(--ease),box-shadow .35s var(--ease),border-color .35s var(--ease);

  }

  .card-service:hover{transform:translateY(-6px);box-shadow:var(--shadow);border-color:transparent}

  .card-service h3{font-size:1.4rem;margin:18px 0 10px}

  .card-service p{color:var(--ink-soft)}



  /* ---------- process ---------- */

  .process-list{margin-top:56px;border-top:1px solid var(--line)}

  .process-list li{

    display:flex;gap:32px;align-items:flex-start;padding:36px 0;border-bottom:1px solid var(--line);

  }

  .step-num{font-family:var(--font-mono);font-size:.95rem;color:#D93A2C;font-weight:600;padding-top:6px;flex-shrink:0;width:2.5ch}

  .process-list h3{font-size:1.35rem;margin-bottom:8px}

  .process-list p{color:var(--ink-soft);max-width:56ch}



  /* ---------- work ---------- */

  .grid-work{display:grid;grid-template-columns:repeat(3,1fr);gap:28px;margin-top:56px}

  .card-work{border-radius:var(--r-lg);overflow:hidden;border:1px solid var(--line);transition:transform .35s var(--ease),box-shadow .35s var(--ease)}

  .card-work:hover{transform:translateY(-6px);box-shadow:var(--shadow)}

  .work-frame{aspect-ratio:4/3;display:flex;flex-direction:column;overflow:hidden}

  .work-frame img{

    width:100%;height:100%;object-fit:cover;

    transition:transform 0.6s var(--ease);

  }

  .card-work:hover .work-frame img{

    transform:scale(1.05);

  }

  .frame-dots{display:flex;gap:6px;padding:14px 16px;background:rgba(255,255,255,.5);position:absolute;z-index:2}

  .frame-dots span{width:8px;height:8px;border-radius:50%;background:rgba(14,14,26,.25)}

  .work-frame-fallback{position:relative;flex:1;display:flex;flex-direction:column}

  .frame-body{flex:1}

  .frame-1 .frame-body{background:linear-gradient(135deg,var(--flame),var(--zest))}

  .frame-2 .frame-body{background:repeating-linear-gradient(115deg,var(--cobalt) 0 34px,#4C55FF 34px 68px)}

  .frame-3 .frame-body{background:linear-gradient(to right,var(--ink) 55%,var(--canvas-alt) 55%)}

  .work-meta{padding:22px}

  .work-meta h3{font-size:1.2rem;margin-bottom:4px}

  .work-type{color:var(--ink-soft);font-size:.92rem;margin-bottom:12px}



  /* ---------- why band ---------- */

  .why-band{background:var(--ink);color:#fff;padding:110px 0}

  .grid-why{display:grid;grid-template-columns:repeat(3,1fr);gap:36px;margin-top:56px}

  .why-item h3{font-size:1.4rem;margin-bottom:12px;color:var(--zest)}

  .why-item p{color:rgba(255,255,255,.68)}



  /* ---------- testimonials ---------- */

  .grid-testimonials{display:grid;grid-template-columns:1fr 1fr;gap:28px;margin-top:56px}

  blockquote{padding:36px;background:var(--canvas-alt);border-radius:var(--r-lg)}

  blockquote p{font-family:var(--font-display);font-weight:600;font-size:1.3rem;letter-spacing:-.01em;line-height:1.3;margin-bottom:20px}

  blockquote cite{font-family:var(--font-mono);font-size:.82rem;color:var(--ink-soft);font-style:normal}



  /* ---------- cta band ---------- */

  .cta-band{background:var(--cobalt);color:#fff;padding:110px 0}

  .cta-inner{text-align:center;display:flex;flex-direction:column;align-items:center}

  .cta-inner h2{font-size:clamp(2.2rem,1.8rem + 2.4vw,3.6rem);max-width:16ch}

  .cta-inner p{color:rgba(255,255,255,.82);font-size:1.1rem;max-width:44ch;margin:20px 0 24px}



  /* ---------- contact form ---------- */

  .contact-form{width:100%;max-width:480px;margin-top:12px}

  .form-group{display:flex;gap:8px;background:#fff;padding:8px;border-radius:var(--r-pill)}

  .form-group input{flex:1;border:none;background:transparent;padding:12px 20px;font-family:var(--font-body);font-size:1rem;color:var(--ink);outline:none}

  .form-group .btn{padding:12px 28px}

  @media (max-width:480px){

    .form-group{flex-direction:column;border-radius:var(--r-md);background:transparent;padding:0;gap:12px}

    .form-group input{background:#fff;border-radius:var(--r-pill);text-align:center;padding:14px 20px}

  }



  /* ---------- footer ---------- */

  .footer{background:var(--ink);color:#fff;padding:90px 0 0}

  .footer-inner{display:flex;justify-content:space-between;gap:48px;padding-bottom:64px;flex-wrap:wrap}

  .footer-brand .logo{color:#fff}

  .footer-brand p{color:rgba(255,255,255,.6);margin:20px 0 16px;max-width:34ch}

  .footer-brand a{font-family:var(--font-mono);font-size:.9rem;border-bottom:1px solid rgba(255,255,255,.3)}

  .footer-links{display:flex;gap:64px}

  .footer-links h4{font-family:var(--font-mono);font-size:.75rem;letter-spacing:.08em;text-transform:uppercase;color:rgba(255,255,255,.5);margin-bottom:16px;font-weight:500}

  .footer-links a{display:block;color:rgba(255,255,255,.8);padding:6px 0;font-size:.95rem}

  .footer-links a:hover{color:var(--zest)}

  .footer-bottom{

    border-top:1px solid rgba(255,255,255,.14);padding:26px 32px;

    max-width:1180px;margin:0 auto;

    display:flex;justify-content:space-between;flex-wrap:wrap;gap:8px;

    font-family:var(--font-mono);font-size:.78rem;color:rgba(255,255,255,.5);

  }



  /* ---------- reveal ---------- */

  .reveal{opacity:0;transform:translateY(28px);transition:opacity .7s var(--ease),transform .7s var(--ease)}

  .reveal.in-view{opacity:1;transform:translateY(0)}



  @media (prefers-reduced-motion:reduce){

    *,*::before,*::after{animation-duration:.001ms!important;animation-iteration-count:1!important;transition-duration:.001ms!important}

    html{scroll-behavior:auto}

  }



  /* ---------- responsive ---------- */

  @media (max-width:980px){

    .grid-services{grid-template-columns:1fr}

    .grid-work{grid-template-columns:1fr 1fr}

    .grid-why{grid-template-columns:1fr}

    .grid-why > *{padding-bottom:28px;border-bottom:1px solid rgba(255,255,255,.14)}

    .grid-testimonials{grid-template-columns:1fr}

  }

  @media (max-width:860px){

    .nav-links,.nav-cta{display:none}

    .nav-toggle{display:flex}

    .nav-mobile{display:flex}

  }

  @media (max-width:720px){

    .section{padding:80px 0}

    .section-inner{padding:0 22px}

    .hero-inner{padding:0 22px}

    .hero-actions{margin-bottom:64px}

    .grid-work{grid-template-columns:1fr}

    .footer-inner{padding-bottom:48px}

    .footer-links{gap:40px}

    .process-list li{gap:20px}

    .why-band,.cta-band{padding:80px 0}

  }

</style>

</head>

<body>



<header class="nav">

  <div class="nav-inner">

    <a href="#top" class="logo" aria-label="Render Studio home">

      <svg width="26" height="26" viewBox="0 0 28 28" aria-hidden="true"><rect x="2" y="2" width="18" height="18" rx="6" fill="#2B36F0"/><rect x="8" y="8" width="18" height="18" rx="6" fill="#FF4438" opacity="0.85"/></svg>

      <span>Render<span class="logo-sub">Studio</span></span>

    </a>

    <nav class="nav-links" aria-label="Primary">

      <a href="#work">Work</a>

      <a href="#services">Services</a>

      <a href="#process">Process</a>

      <a href="#contact">Contact</a>

    </nav>

    <a href="#contact" class="btn btn-primary nav-cta">Start a project</a>

    <button class="nav-toggle" id="navToggle" aria-label="Open menu" aria-expanded="false">

      <span></span><span></span><span></span>

    </button>

  </div>

  <div class="nav-mobile" id="navMobile">

    <a href="#work">Work</a>

    <a href="#services">Services</a>

    <a href="#process">Process</a>

    <a href="#contact">Contact</a>

    <a href="#contact" class="btn btn-primary">Start a project</a>

  </div>

</header>



<main>

  <section class="hero" id="top">

    <div class="hero-inner">

      <p class="eyebrow">// currently booking new projects</p>

      <h1 class="hero-title">Design and development, <span class="hero-highlight">under one roof.</span></h1>

      <p class="hero-sub">Render Studio designs and builds custom websites for small businesses and startups â€” one team, start to finish. No handoffs, no lost-in-translation redesigns.</p>

      <div class="hero-actions">

        <a href="#contact" class="btn btn-primary">Start a project</a>

        <a href="#work" class="btn btn-ghost">See our work â†“</a>

      </div>



      <div class="chip chip-1"><span class="chip-dot"></span>#2B36F0</div>

      <div class="chip chip-2"><span class="chip-dot"></span>16 / 24 / 40px</div>

      <div class="chip chip-3"><span class="chip-dot"></span>240ms ease-out</div>

      <div class="chip chip-4">1440 Ã— 1024</div>

    </div>

    <div class="marquee" aria-hidden="true">

      <div class="marquee-track">

        <span>HTML</span><span>Â·</span><span>CSS</span><span>Â·</span><span>JavaScript</span><span>Â·</span><span>React</span><span>Â·</span><span>Shopify</span><span>Â·</span><span>Webflow</span><span>Â·</span><span>WordPress</span><span>Â·</span><span>Figma</span><span>Â·</span>

        <span>HTML</span><span>Â·</span><span>CSS</span><span>Â·</span><span>JavaScript</span><span>Â·</span><span>React</span><span>Â·</span><span>Shopify</span><span>Â·</span><span>Webflow</span><span>Â·</span><span>WordPress</span><span>Â·</span><span>Figma</span><span>Â·</span>

      </div>

    </div>

  </section>



  <section class="section" id="services">

    <div class="section-inner">

      <p class="eyebrow reveal">/services</p>

      <h2 class="section-title reveal">Two disciplines. One team.</h2>

      <div class="grid-services">

        <article class="card-service reveal">

          <span class="tag">&lt;design&gt;</span>

          <h3>Web Design</h3>

          <p>Custom interfaces built around how your customers actually browse and buy â€” not a recycled template.</p>

        </article>

        <article class="card-service reveal">

          <span class="tag">&lt;build&gt;</span>

          <h3>Development</h3>

          <p>Hand-coded front ends and clean back-end integrations. Fast to load, easy to maintain, built to last.</p>

        </article>

        <article class="card-service reveal">

          <span class="tag">&lt;shop&gt;</span>

          <h3>E-commerce</h3>

          <p>Product pages, checkout flows, and payment integrations that turn browsers into buyers.</p>

        </article>

        <article class="card-service reveal">

          <span class="tag">&lt;care&gt;</span>

          <h3>Care & Maintenance</h3>

          <p>Updates, backups, and small fixes after launch, so your site keeps working while you run your business.</p>

        </article>

      </div>

    </div>

  </section>



  <section class="section" id="process" style="background:var(--canvas-alt)">

    <div class="section-inner">

      <p class="eyebrow reveal">/process</p>

      <h2 class="section-title reveal">How a project runs</h2>

      <ol class="process-list">

        <li class="reveal"><span class="step-num">01</span><div><h3>Discover</h3><p>We start with your business, your customers, and what the site actually needs to do.</p></div></li>

        <li class="reveal"><span class="step-num">02</span><div><h3>Design</h3><p>Wireframes, then high-fidelity screens. You see and approve the direction before any code is written.</p></div></li>

        <li class="reveal"><span class="step-num">03</span><div><h3>Build</h3><p>Hand-coded, responsive, and tested across devices â€” by the same team that designed it.</p></div></li>

        <li class="reveal" style="border-bottom:none"><span class="step-num">04</span><div><h3>Launch</h3><p>We ship it, check it, and hand over everything you need to keep it running.</p></div></li>

      </ol>

    </div>

  </section>



  <section class="section" id="work">

    <div class="section-inner">

      <p class="eyebrow reveal">/work</p>

      <h2 class="section-title reveal">Selected projects</h2>

      <div class="grid-work">

        <article class="card-work reveal">

          <div class="work-frame">

            <div class="work-frame-fallback frame-1"><div class="frame-dots"><span></span><span></span><span></span></div><div class="frame-body"></div></div>

          </div>

          <div class="work-meta"><h3>Aurora Coffee Co.</h3><p class="work-type">Brand site + online ordering</p><span class="tag">&lt;design + build&gt;</span></div>

        </article>

        <article class="card-work reveal">

          <div class="work-frame">

            <div class="work-frame-fallback frame-2"><div class="frame-dots"><span></span><span></span><span></span></div><div class="frame-body"></div></div>

          </div>

          <div class="work-meta"><h3>Meridian Fitness</h3><p class="work-type">Studio booking platform</p><span class="tag">&lt;build&gt;</span></div>

        </article>

        <article class="card-work reveal">

          <div class="work-frame">

            <div class="work-frame-fallback frame-3"><div class="frame-dots"><span></span><span></span><span></span></div><div class="frame-body"></div></div>

          </div>

          <div class="work-meta"><h3>Northfield & Co.</h3><p class="work-type">E-commerce relaunch</p><span class="tag">&lt;shop&gt;</span></div>

        </article>

      </div>

    </div>

  </section>



  <section class="why-band">

    <div class="section-inner">

      <p class="eyebrow reveal" style="color:var(--zest)">/why render</p>

      <h2 class="section-title light reveal">Why teams work with us</h2>

      <div class="grid-why">

        <div class="why-item reveal"><h3>One team</h3><p>The same people design and build your site â€” nothing gets lost between handoffs.</p></div>

        <div class="why-item reveal"><h3>Hand-coded</h3><p>No bloated page builders. Clean code that loads fast and scores well on performance.</p></div>

        <div class="why-item reveal"><h3>Straight talk</h3><p>Clear timelines and honest scope â€” you'll always know what's happening and when.</p></div>

      </div>

    </div>

  </section>



  <section class="section" id="testimonials">

    <div class="section-inner">

      <p class="eyebrow reveal">/kind words</p>

      <div class="grid-testimonials">

        <blockquote class="reveal">

          <p>"They asked better questions about our business than any developer we'd talked to before writing a line of code."</p>

          <cite>â€” Founder, Aurora Coffee Co.</cite>

        </blockquote>

        <blockquote class="reveal">

          <p>"Our booking page finally works the way we actually run classes."</p>

          <cite>â€” Owner, Meridian Fitness</cite>

        </blockquote>

      </div>

    </div>

  </section>



  <section class="cta-band" id="contact">

    <div class="section-inner cta-inner">

      <h2 class="reveal">Have a project in mind?</h2>

      <p class="reveal">Tell us what you're building. We'll reply within a couple of days with next steps.</p>

      

      <form class="contact-form reveal" action="#" method="POST" onsubmit="event.preventDefault(); alert('Thanks for reaching out! We will be in touch shortly.');">

        <div class="form-group">

          <label for="email" class="visually-hidden">Email Address</label>

          <input type="email" id="email" name="email" placeholder="hello@yourcompany.com" required>

          <button type="submit" class="btn btn-primary">Get Started</button>

        </div>

      </form>

    </div>

  </section>

</main>



<footer class="footer">

  <div class="section-inner footer-inner">

    <div class="footer-brand">

      <a href="#top" class="logo" aria-label="Render Studio home">

        <svg width="26" height="26" viewBox="0 0 28 28" aria-hidden="true"><rect x="2" y="2" width="18" height="18" rx="6" fill="#2B36F0"/><rect x="8" y="8" width="18" height="18" rx="6" fill="#FF4438" opacity="0.85"/></svg>

        <span>Render Studio</span>

      </a>

      <p>Web design and development studio.<br>Based in India, working with clients everywhere.</p>

      <a href="mailto:hello@renderstudio.co">hello@renderstudio.co</a>

    </div>

    <div class="footer-links">

      <div>

        <h4>Sitemap</h4>

        <a href="#work">Work</a>

        <a href="#services">Services</a>

        <a href="#process">Process</a>

      </div>

      <div>

        <h4>Elsewhere</h4>

        <a href="#">Instagram</a>

        <a href="#">LinkedIn</a>

        <a href="#">X / Twitter</a>

      </div>

    </div>

  </div>

  <div class="footer-bottom">

    <p>Â© 2026 Render Studio. All rights reserved.</p>

    <p>Designed &amp; built by Render Studio.</p>

  </div>

</footer>



<script>

  // mobile nav toggle

  const navToggle = document.getElementById('navToggle');

  const navMobile = document.getElementById('navMobile');

  navToggle.addEventListener('click', () => {

    const isOpen = navMobile.classList.toggle('open');

    navToggle.classList.toggle('open', isOpen);

    navToggle.setAttribute('aria-expanded', isOpen);

  });

  navMobile.querySelectorAll('a').forEach(a => a.addEventListener('click', () => {

    navMobile.classList.remove('open');

    navToggle.classList.remove('open');

    navToggle.setAttribute('aria-expanded', 'false');

  }));



  // scroll reveal

  const reveals = document.querySelectorAll('.reveal');

  if ('IntersectionObserver' in window) {

    const io = new IntersectionObserver((entries) => {

      entries.forEach(entry => {

        if (entry.isIntersecting) {

          entry.target.classList.add('in-view');

          io.unobserve(entry.target);

        }

      });

    }, { threshold: 0.15, rootMargin: '0px 0px -40px 0px' });

    reveals.forEach(el => io.observe(el));

  } else {

    reveals.forEach(el => el.classList.add('in-view'));

  }

</script>



</body>

</html>
