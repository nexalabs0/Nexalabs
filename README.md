<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Nexa Labs — Landing pages que convertem</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Anton&family=Inter:wght@400;500;600;700;800&family=JetBrains+Mono:wght@400;500;600&display=swap" rel="stylesheet">
<style>
  :root{
    --magenta:#E626F2;
    --ink:#0D0B12;
    --ink-soft:#17131E;
    --cream:#FDF6EC;
    --muted:#8A8390;
    --line:rgba(13,11,18,0.12);
    --line-dark:rgba(253,246,236,0.14);
  }
  *{margin:0;padding:0;box-sizing:border-box;}
  html{scroll-behavior:smooth;}
  body{background:var(--cream);color:var(--ink);font-family:'Inter',sans-serif;overflow-x:hidden;}
  @media (prefers-reduced-motion: reduce){*{animation-duration:0.01ms !important;animation-iteration-count:1 !important;transition-duration:0.01ms !important;scroll-behavior:auto !important;}}
  h1,h2,h3,.display{font-family:'Anton',sans-serif;font-weight:400;text-transform:uppercase;letter-spacing:0.01em;line-height:0.95;}
  .mono{font-family:'JetBrains Mono',monospace;letter-spacing:0.12em;text-transform:uppercase;}
  a{color:inherit;text-decoration:none;}
  .wrap{max-width:1180px;margin:0 auto;padding:0 32px;}
  :focus-visible{outline:2px solid var(--magenta);outline-offset:3px;}
  img{display:block;max-width:100%;}

  nav{position:sticky;top:0;z-index:50;background:rgba(253,246,236,0.86);backdrop-filter:blur(10px);border-bottom:1px solid var(--line);}
  nav .wrap{display:flex;align-items:center;justify-content:space-between;height:72px;}
  .logo-img{height:34px;width:auto;border-radius:6px;}
  .nav-cta{background:var(--ink);color:var(--cream);font-family:'JetBrains Mono',monospace;font-size:13px;letter-spacing:0.08em;text-transform:uppercase;padding:11px 22px;border-radius:100px;transition:background 0.2s ease;}
  .nav-cta:hover{background:var(--magenta);}

  .hero{position:relative;background:var(--ink);color:var(--cream);padding:120px 0 100px;overflow:hidden;isolation:isolate;}
  .hero::before{content:"";position:absolute;inset:0;background:radial-gradient(ellipse 800px 500px at 15% -10%, rgba(230,38,242,0.35), transparent 60%),radial-gradient(ellipse 600px 400px at 100% 110%, rgba(230,38,242,0.22), transparent 60%);z-index:-1;}
  .eyebrow{display:inline-flex;align-items:center;gap:10px;font-family:'JetBrains Mono',monospace;font-size:12.5px;letter-spacing:0.16em;text-transform:uppercase;color:var(--magenta);margin-bottom:26px;}
  .eyebrow .bar{width:26px;height:1px;background:var(--magenta);}
  .hero h1{font-size:clamp(38px, 8vw, 96px);max-width:920px;}
  .hero h1 em{font-style:normal;color:var(--magenta);}
  .hero p.sub{max-width:560px;font-size:18px;line-height:1.6;color:rgba(253,246,236,0.72);margin-top:28px;}
  .hero-actions{display:flex;align-items:center;gap:24px;margin-top:44px;flex-wrap:wrap;}
  .btn-primary{background:var(--magenta);color:var(--ink);font-family:'JetBrains Mono',monospace;font-size:13.5px;font-weight:600;letter-spacing:0.08em;text-transform:uppercase;padding:17px 34px;border-radius:100px;display:inline-block;transition:transform 0.2s ease, box-shadow 0.2s ease;}
  .btn-primary:hover{transform:translateY(-2px);box-shadow:0 8px 24px rgba(230,38,242,0.35);}
  .btn-ghost{font-family:'JetBrains Mono',monospace;font-size:13px;letter-spacing:0.06em;color:rgba(253,246,236,0.8);border-bottom:1px solid var(--line-dark);padding-bottom:4px;}
  .hero-stats{display:grid;grid-template-columns:repeat(3,auto);gap:56px;margin-top:80px;padding-top:36px;border-top:1px solid var(--line-dark);max-width:720px;}
  .stat-num{font-family:'Anton',sans-serif;font-size:36px;color:var(--cream);}
  .stat-label{font-family:'JetBrains Mono',monospace;font-size:11.5px;letter-spacing:0.08em;text-transform:uppercase;color:var(--muted);margin-top:6px;}
  @media (max-width:640px){.hero-stats{grid-template-columns:1fr;gap:28px;}}

  section{position:relative;z-index:1;padding:110px 0;}
  @media (max-width:640px){section{padding:72px 0;}}
  .section-head{display:flex;justify-content:space-between;align-items:flex-end;gap:40px;margin-bottom:64px;flex-wrap:wrap;}
  .section-eyebrow{font-family:'JetBrains Mono',monospace;font-size:12px;letter-spacing:0.14em;text-transform:uppercase;color:var(--magenta);margin-bottom:14px;display:block;}
  .section-head h2{font-size:clamp(28px,4.2vw,50px);max-width:560px;}
  .section-head p{max-width:360px;color:var(--muted);font-size:15.5px;line-height:1.65;}

  .method{background:var(--cream);}
  .method-grid{display:grid;grid-template-columns:repeat(4,1fr);gap:1px;background:var(--line);border:1px solid var(--line);}
  .method-card{background:var(--cream);padding:36px 28px;position:relative;}
  .method-id{font-family:'JetBrains Mono',monospace;font-size:12px;color:var(--magenta);letter-spacing:0.1em;}
  .method-card h3{font-family:'Anton',sans-serif;text-transform:uppercase;font-size:21px;margin:20px 0 12px;line-height:1.15;}
  .method-card p{font-size:14px;color:var(--muted);line-height:1.6;}
  @media (max-width:860px){.method-grid{grid-template-columns:repeat(2,1fr);}}
  @media (max-width:560px){.method-grid{grid-template-columns:1fr;}}

  .portfolio{background:var(--ink);color:var(--cream);}
  .portfolio .section-head p{color:rgba(253,246,236,0.55);}
  .case-grid{display:grid;grid-template-columns:1fr 1fr;gap:28px;}
  @media (max-width:860px){.case-grid{grid-template-columns:1fr;}}
  .case-card{border:1px solid var(--line-dark);border-radius:14px;overflow:hidden;background:var(--ink-soft);transition:transform 0.3s ease, border-color 0.3s ease;}
  .case-card:hover{transform:translateY(-6px);border-color:rgba(230,38,242,0.4);}
  .case-mock{height:220px;position:relative;display:flex;align-items:center;justify-content:center;overflow:hidden;}
  .case-mock .browser-bar{position:absolute;top:0;left:0;right:0;height:30px;background:rgba(0,0,0,0.25);display:flex;align-items:center;gap:6px;padding:0 14px;z-index:2;}
  .browser-bar span{width:8px;height:8px;border-radius:50%;background:rgba(255,255,255,0.35);}
  .mock-a{background:linear-gradient(160deg,#3a2c04,#1c1500 70%);}
  .mock-a .mock-content{color:#F2C744;font-family:'Anton',sans-serif;text-align:center;padding-top:20px;}
  .mock-a .mock-content .tag{font-family:'JetBrains Mono',monospace;font-size:10px;letter-spacing:0.14em;color:rgba(242,199,68,0.6);margin-bottom:8px;text-transform:uppercase;}
  .mock-a .mock-content h4{font-size:28px;}
  .mock-a .mock-btn{margin-top:16px;display:inline-block;background:#F2C744;color:#1c1500;font-family:'JetBrains Mono',monospace;font-size:10px;letter-spacing:0.08em;padding:8px 18px;border-radius:4px;text-transform:uppercase;}
  .case-photo{width:100%;height:100%;object-fit:cover;object-position:top center;}
  .case-info{padding:26px 28px 30px;}
  .case-info .case-eyebrow{font-family:'JetBrains Mono',monospace;font-size:11px;letter-spacing:0.1em;text-transform:uppercase;color:var(--magenta);margin-bottom:10px;display:block;}
  .case-info h3{font-size:20px;margin-bottom:10px;}
  .case-info p{font-size:14px;color:rgba(253,246,236,0.6);line-height:1.6;margin-bottom:18px;}
  .case-metrics{display:flex;gap:24px;}
  .case-metrics div{font-family:'JetBrains Mono',monospace;}
  .case-metrics .num{font-size:20px;color:var(--cream);font-weight:600;}
  .case-metrics .lbl{font-size:10px;color:rgba(253,246,236,0.4);letter-spacing:0.06em;text-transform:uppercase;margin-top:2px;}

  .proof{background:var(--cream);}
  .quote-grid{display:grid;grid-template-columns:repeat(3,1fr);gap:1px;background:var(--line);border:1px solid var(--line);}
  @media (max-width:900px){.quote-grid{grid-template-columns:1fr;}}
  .quote-card{background:var(--cream);padding:34px 30px;}
  .quote-card p{font-size:15.5px;line-height:1.65;margin-bottom:22px;}
  .quote-who{display:flex;align-items:center;gap:12px;}
  .avatar{width:36px;height:36px;border-radius:50%;background:var(--magenta);display:flex;align-items:center;justify-content:center;font-family:'Anton',sans-serif;color:var(--ink);font-size:14px;}
  .quote-who .name{font-size:13.5px;font-weight:600;}
  .quote-who .role{font-size:12px;color:var(--muted);}

  .final{background:var(--magenta);color:var(--ink);text-align:center;padding:130px 0;position:relative;overflow:hidden;}
  .final h2{font-size:clamp(32px,6.5vw,68px);max-width:760px;margin:0 auto 26px;}
  .final p{max-width:480px;margin:0 auto 40px;font-size:16.5px;color:rgba(13,11,18,0.7);}
  .btn-dark{background:var(--ink);color:var(--cream);font-family:'JetBrains Mono',monospace;font-size:13.5px;font-weight:600;letter-spacing:0.08em;text-transform:uppercase;padding:18px 38px;border-radius:100px;display:inline-block;transition:transform 0.2s ease;}
  .btn-dark:hover{transform:translateY(-2px);}

  footer{background:var(--ink);color:rgba(253,246,236,0.5);padding:40px 0;position:relative;overflow:hidden;}
  footer .wrap{display:flex;justify-content:space-between;align-items:center;flex-wrap:wrap;gap:16px;position:relative;z-index:1;}
  .footer-logo-img{height:26px;width:auto;opacity:0.9;}
  footer .mono{font-size:11px;letter-spacing:0.08em;}
  .footer-watermark{position:absolute;right:-40px;top:50%;transform:translateY(-50%);height:260px;width:auto;opacity:0.06;pointer-events:none;}
</style>
</head>
<body>

<nav>
  <div class="wrap">
    <img class="logo-img" src="data:image/png;base64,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# Nexalabs
Nexa labs 
