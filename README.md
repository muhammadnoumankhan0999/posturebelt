<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>PostureFix Pro | Pakistan #1 Posture Correction Belt | COD Available</title>
  <meta name="description" content="Back pain aur jhuka hua posture? PostureFix Pro belt se sirf 30 din mein perfect posture pao. Cash on Delivery. Free Delivery. 03455654770" />
  <style>
    *,*::before,*::after{box-sizing:border-box;margin:0;padding:0}
    :root{
      --blue:#0066ff;--blue-dk:#0044cc;--blue-lt:#4d94ff;
      --navy:#0a1628;--navy2:#0d1f3c;
      --green:#00c853;--green-dk:#009624;
      --yellow:#ffb300;--red:#e53935;
      --white:#fff;--g100:#f8fafc;--g200:#e2e8f0;--g500:#64748b;--g700:#334155;
      --text:#1a202c;
    }
    html{scroll-behavior:smooth}
    body{font-family:-apple-system,BlinkMacSystemFont,"Segoe UI",Roboto,Arial,sans-serif;color:var(--text);background:#fff;overflow-x:hidden}
    a{text-decoration:none}

    /* ANIMATIONS */
    @keyframes fadeInUp{from{opacity:0;transform:translateY(40px)}to{opacity:1;transform:translateY(0)}}
    @keyframes fadeIn{from{opacity:0}to{opacity:1}}
    @keyframes pulse{0%,100%{transform:scale(1)}50%{transform:scale(1.05)}}
    @keyframes float{0%,100%{transform:translateY(0)}50%{transform:translateY(-12px)}}
    @keyframes blink{0%,100%{opacity:1}50%{opacity:.4}}
    @keyframes bounceIn{0%{transform:scale(.5);opacity:0}60%{transform:scale(1.1)}100%{transform:scale(1);opacity:1}}
    @keyframes shimmer{0%{background-position:-200% center}100%{background-position:200% center}}

    .reveal{opacity:0;transform:translateY(30px);transition:opacity .6s ease,transform .6s ease}
    .reveal.visible{opacity:1;transform:translateY(0)}
    .reveal-l{opacity:0;transform:translateX(-40px);transition:opacity .7s ease,transform .7s ease}
    .reveal-l.visible{opacity:1;transform:translateX(0)}
    .reveal-r{opacity:0;transform:translateX(40px);transition:opacity .7s ease,transform .7s ease}
    .reveal-r.visible{opacity:1;transform:translateX(0)}

    /* LAYOUT */
    .container{max-width:1100px;margin:0 auto;padding:0 1.25rem}
    .section{padding:5rem 0}

    /* PROGRESS BAR */
    #progressBar{position:fixed;top:0;left:0;height:3px;background:linear-gradient(90deg,var(--blue),var(--green));z-index:9999;width:0;transition:width .1s}

    /* FLOATING WHATSAPP */
    .wa-float{position:fixed;bottom:1.5rem;right:1.5rem;z-index:9998;display:flex;flex-direction:column;align-items:flex-end;gap:.5rem}
    .wa-label{background:var(--navy);color:#fff;font-size:.75rem;font-weight:700;padding:.4rem .85rem;border-radius:8px;white-space:nowrap;animation:fadeIn 1s ease 2s both}
    .wa-btn{width:58px;height:58px;background:#25d366;border-radius:50%;display:flex;align-items:center;justify-content:center;box-shadow:0 4px 20px rgba(37,211,102,.5);animation:bounceIn .6s ease 1.5s both;transition:transform .2s;position:relative}
    .wa-btn:hover{transform:scale(1.1)}
    .wa-btn svg{width:30px;height:30px;fill:#fff}
    .wa-pulse{position:absolute;inset:0;border-radius:50%;background:#25d366;opacity:.35;animation:pulse 2s ease infinite}

    /* LIVE COUNTER */
    .live-ctr{position:fixed;bottom:5.5rem;left:1.5rem;background:#fff;border-radius:12px;padding:.6rem 1rem;font-size:.78rem;font-weight:600;color:var(--navy);box-shadow:0 4px 20px rgba(0,0,0,.12);z-index:997;display:flex;align-items:center;gap:.4rem;animation:fadeIn 1s ease 3s both}
    .live-dot{width:8px;height:8px;background:var(--green);border-radius:50%;animation:blink 1s ease infinite}

    /* TOP BAR */
    .topbar{background:var(--navy);color:#fff;text-align:center;padding:.5rem 1rem;font-size:.8rem;font-weight:500}
    .topbar b{color:var(--yellow)}

    /* HEADER */
    header{position:sticky;top:0;z-index:1000;background:#fff;border-bottom:1px solid var(--g200);box-shadow:0 2px 16px rgba(0,0,0,.06)}
    .hdr{display:flex;justify-content:space-between;align-items:center;padding:.85rem 1.25rem;max-width:1100px;margin:0 auto}
    .logo{font-size:1.4rem;font-weight:900;color:var(--navy);letter-spacing:-.03em}
    .logo span{color:var(--blue)}
    .logo-sub{font-size:.6rem;color:var(--g500);letter-spacing:.08em;text-transform:uppercase}
    .hdr-right{display:flex;align-items:center;gap:1rem}
    .hdr-phone{display:flex;align-items:center;gap:.4rem;color:var(--navy);font-weight:700;font-size:.95rem}
    .hdr-phone svg{width:16px;height:16px;fill:var(--blue)}
    .hdr-cta{background:var(--green);color:#fff;padding:.6rem 1.2rem;border-radius:8px;font-weight:700;font-size:.85rem;display:flex;align-items:center;gap:.4rem;box-shadow:0 2px 12px rgba(0,200,83,.35);transition:background .2s,transform .15s}
    .hdr-cta:hover{background:var(--green-dk);transform:translateY(-1px)}
    .hdr-cta svg{width:16px;height:16px;fill:#fff}

    /* HERO */
    .hero{background:linear-gradient(135deg,var(--navy) 0%,#0d2a5e 55%,#1a3a6e 100%);color:#fff;padding:4.5rem 0 3.5rem;position:relative;overflow:hidden}
    .hero::before{content:'';position:absolute;inset:0;background-image:radial-gradient(rgba(77,148,255,.08) 1px,transparent 1px);background-size:30px 30px}
    .hero-inner{display:grid;grid-template-columns:1fr 1fr;gap:3rem;align-items:center;position:relative}
    .hero-badge{display:inline-flex;align-items:center;gap:.5rem;background:rgba(255,179,0,.15);border:1px solid rgba(255,179,0,.4);color:var(--yellow);padding:.4rem 1rem;border-radius:999px;font-size:.78rem;font-weight:700;text-transform:uppercase;letter-spacing:.05em;margin-bottom:1.25rem;animation:fadeInUp .5s ease both}
    .badge-dot{width:8px;height:8px;background:var(--yellow);border-radius:50%;animation:blink 1.2s ease infinite}
    .hero h1{font-size:clamp(2rem,4.5vw,3.3rem);font-weight:900;line-height:1.1;letter-spacing:-.03em;margin-bottom:1.25rem;animation:fadeInUp .6s ease .1s both}
    .hero h1 .hl{background:linear-gradient(135deg,#4d94ff,#00c8ff);-webkit-background-clip:text;-webkit-text-fill-color:transparent}
    .hero-sub{font-size:1rem;color:rgba(255,255,255,.72);margin-bottom:1.5rem;line-height:1.7;animation:fadeInUp .6s ease .2s both}
    .hero-checks{list-style:none;display:flex;flex-direction:column;gap:.55rem;margin-bottom:1.75rem;animation:fadeInUp .6s ease .25s both}
    .hero-checks li{display:flex;align-items:center;gap:.6rem;font-size:.93rem;color:rgba(255,255,255,.88)}
    .hero-checks li::before{content:'✓';width:22px;height:22px;min-width:22px;background:var(--green);border-radius:50%;display:flex;align-items:center;justify-content:center;font-size:.72rem;font-weight:900}
    .price-box{background:rgba(255,255,255,.07);border:1px solid rgba(255,255,255,.15);border-radius:16px;padding:1.25rem 1.5rem;margin-bottom:1.5rem;animation:fadeInUp .6s ease .3s both}
    .price-row{display:flex;align-items:baseline;gap:.75rem;margin-bottom:.35rem}
    .price-now{font-size:2.2rem;font-weight:900}
    .price-was{font-size:1.1rem;color:rgba(255,255,255,.4);text-decoration:line-through}
    .price-off{background:var(--red);color:#fff;font-size:.75rem;font-weight:800;padding:.2rem .5rem;border-radius:4px}
    .price-note{font-size:.78rem;color:rgba(255,255,255,.55)}
    .hero-ctas{display:flex;flex-direction:column;gap:.75rem;animation:fadeInUp .6s ease .35s both}
    .btn-call{background:linear-gradient(135deg,var(--green),var(--green-dk));color:#fff;border:none;padding:1rem 1.75rem;border-radius:12px;font-size:1.05rem;font-weight:800;cursor:pointer;display:flex;align-items:center;justify-content:center;gap:.5rem;box-shadow:0 6px 24px rgba(0,200,83,.4);transition:transform .15s,box-shadow .15s;animation:pulse 2.5s ease infinite 2s}
    .btn-call:hover{transform:translateY(-2px);box-shadow:0 10px 32px rgba(0,200,83,.55);animation:none}
    .btn-wa{background:#25d366;color:#fff;border:none;padding:.9rem 1.75rem;border-radius:12px;font-size:.95rem;font-weight:700;cursor:pointer;display:flex;align-items:center;justify-content:center;gap:.5rem;box-shadow:0 4px 16px rgba(37,211,102,.35);transition:transform .15s}
    .btn-wa:hover{transform:translateY(-2px)}
    .btn-wa svg,.btn-call svg{width:20px;height:20px;fill:#fff}
    .hero-trust{display:flex;gap:1rem;margin-top:1.25rem;flex-wrap:wrap;animation:fadeInUp .6s ease .45s both}
    .trust-chip{display:flex;align-items:center;gap:.3rem;font-size:.78rem;color:rgba(255,255,255,.7)}
    .trust-chip::before{content:'✓';color:var(--green);font-weight:900}

    /* HERO VISUAL */
    .hero-visual{display:flex;flex-direction:column;align-items:center;gap:1.5rem;animation:fadeIn .8s ease .3s both}
    .product-ring{width:280px;height:280px;background:linear-gradient(135deg,rgba(77,148,255,.18),rgba(0,200,255,.08));border:2px solid rgba(77,148,255,.25);border-radius:50%;display:flex;align-items:center;justify-content:center;position:relative;animation:float 4s ease infinite}
    .product-ring-inner{width:195px;height:195px;background:linear-gradient(135deg,rgba(77,148,255,.12),rgba(0,200,255,.05));border:1.5px solid rgba(77,148,255,.2);border-radius:50%;display:flex;align-items:center;justify-content:center;font-size:5.5rem}
    .float-badge{position:absolute;background:#fff;border-radius:10px;padding:.45rem .75rem;font-size:.76rem;font-weight:700;color:var(--navy);box-shadow:0 4px 16px rgba(0,0,0,.18);display:flex;align-items:center;gap:.3rem}
    .fb1{top:16px;right:-8px}
    .fb2{bottom:28px;left:-18px}
    .ba-row{display:flex;gap:.75rem;width:100%;max-width:280px}
    .ba{flex:1;border-radius:12px;padding:1rem;text-align:center}
    .ba.b{background:rgba(229,57,53,.1);border:1px solid rgba(229,57,53,.25)}
    .ba.a{background:rgba(0,200,83,.1);border:1px solid rgba(0,200,83,.25)}
    .ba-icon{font-size:2rem;margin-bottom:.4rem}
    .ba-lbl{font-size:.8rem;font-weight:700}
    .ba.b .ba-lbl{color:#ff6b6b}
    .ba.a .ba-lbl{color:#4cff91}
    .ba-desc{font-size:.7rem;color:rgba(255,255,255,.55);margin-top:.2rem}

    /* COUNTDOWN */
    .countdown{background:linear-gradient(135deg,#c62828,#e53935);color:#fff;padding:1rem}
    .cd-inner{display:flex;align-items:center;justify-content:center;gap:1.5rem;flex-wrap:wrap;max-width:1100px;margin:0 auto;padding:0 1.25rem}
    .cd-text{font-size:.95rem;font-weight:700}
    .cd-text b{color:var(--yellow)}
    .cd-timer{display:flex;gap:.5rem}
    .cd-unit{display:flex;flex-direction:column;align-items:center;background:rgba(255,255,255,.15);border-radius:8px;padding:.4rem .75rem;min-width:52px}
    .cd-num{font-size:1.6rem;font-weight:900;line-height:1}
    .cd-lbl{font-size:.58rem;text-transform:uppercase;opacity:.8}
    .cd-sep{font-size:1.5rem;font-weight:900;padding-top:.35rem}

    /* TRUST BAR */
    .trust-bar{background:var(--g100);border-bottom:1px solid var(--g200);padding:1.25rem 0}
    .trust-bar-inner{display:flex;justify-content:center;gap:2.5rem;flex-wrap:wrap;max-width:1100px;margin:0 auto;padding:0 1.25rem}
    .ti{display:flex;align-items:center;gap:.6rem}
    .ti-icon{width:38px;height:38px;border-radius:50%;display:flex;align-items:center;justify-content:center;font-size:1.2rem}
    .ti-icon.g{background:rgba(0,200,83,.12)}
    .ti-icon.b{background:rgba(0,102,255,.1)}
    .ti-icon.y{background:rgba(255,179,0,.12)}
    .ti-icon.r{background:rgba(229,57,53,.1)}
    .ti-txt strong{display:block;font-size:.88rem;font-weight:700;color:var(--navy)}
    .ti-txt span{font-size:.73rem;color:var(--g500)}

    /* STATS */
    .stats{background:var(--navy);padding:2rem 0}
    .stats-inner{display:flex;justify-content:space-around;flex-wrap:wrap;gap:1.5rem;max-width:1100px;margin:0 auto;padding:0 1.25rem}
    .stat{text-align:center}
    .stat-n{font-size:2.2rem;font-weight:900;color:var(--blue-lt);line-height:1;margin-bottom:.3rem}
    .stat-l{font-size:.8rem;color:rgba(255,255,255,.55)}

    /* SECTION HEADINGS */
    .tag{display:inline-block;background:rgba(0,102,255,.1);color:var(--blue);font-size:.78rem;font-weight:700;text-transform:uppercase;letter-spacing:.1em;padding:.35rem 1rem;border-radius:999px;margin-bottom:.9rem}
    .sec-title{font-size:clamp(1.7rem,4vw,2.7rem);font-weight:800;line-height:1.2;letter-spacing:-.02em;color:var(--navy);margin-bottom:.9rem}
    .sec-sub{font-size:1rem;color:var(--g500);line-height:1.7}

    /* PROBLEM */
    .prob-section{background:#fff}
    .prob-grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(175px,1fr));gap:1.25rem;margin-top:2.5rem}
    .prob-card{background:var(--g100);border:1px solid var(--g200);border-radius:14px;padding:1.5rem;text-align:center;transition:transform .2s,box-shadow .2s}
    .prob-card:hover{transform:translateY(-4px);box-shadow:0 8px 24px rgba(0,0,0,.08)}
    .prob-icon{font-size:2.5rem;margin-bottom:.75rem}
    .prob-card h4{font-size:.92rem;font-weight:700;color:var(--navy);margin-bottom:.35rem}
    .prob-card p{font-size:.8rem;color:var(--g500);line-height:1.55}

    /* SOLUTION */
    .sol-section{background:linear-gradient(135deg,var(--g100),#fff)}
    .sol-inner{display:grid;grid-template-columns:1fr 1fr;gap:4rem;align-items:center}
    .sol-visual{display:flex;flex-direction:column;align-items:center;gap:1.25rem}
    .spine-card{width:260px;background:linear-gradient(135deg,#e8f4ff,#dbeeff);border:2px solid rgba(0,102,255,.15);border-radius:24px;padding:2rem;text-align:center;position:relative}
    .spine-card .badge-g{position:absolute;top:-12px;right:-12px;background:var(--green);color:#fff;padding:.45rem .85rem;border-radius:10px;font-size:.75rem;font-weight:700;box-shadow:0 4px 12px rgba(0,200,83,.4)}
    .spine-emoji{font-size:4.5rem;margin-bottom:.75rem}
    .spine-lbl{font-size:.85rem;font-weight:700;color:var(--blue)}
    .sol-list{list-style:none;display:flex;flex-direction:column;gap:1rem;margin-top:1.5rem}
    .sol-li{display:flex;gap:.85rem;align-items:flex-start}
    .sol-icon{width:42px;height:42px;min-width:42px;background:rgba(0,102,255,.1);border-radius:10px;display:flex;align-items:center;justify-content:center;font-size:1.2rem;margin-top:.1rem}
    .sol-txt strong{display:block;font-size:.93rem;font-weight:700;color:var(--navy);margin-bottom:.2rem}
    .sol-txt span{font-size:.82rem;color:var(--g500);line-height:1.55}

    /* FEATURES */
    .feat-section{background:var(--navy);color:#fff}
    .feat-section .sec-title{color:#fff}
    .feat-section .sec-sub{color:rgba(255,255,255,.55)}
    .feat-grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(215px,1fr));gap:1.25rem;margin-top:2.5rem}
    .feat-card{background:rgba(255,255,255,.05);border:1px solid rgba(255,255,255,.1);border-radius:16px;padding:1.75rem;transition:background .2s,border-color .2s,transform .2s}
    .feat-card:hover{background:rgba(77,148,255,.12);border-color:rgba(77,148,255,.35);transform:translateY(-4px)}
    .feat-icon{font-size:2rem;margin-bottom:1rem}
    .feat-card h4{font-size:.97rem;font-weight:700;margin-bottom:.5rem}
    .feat-card p{font-size:.82rem;color:rgba(255,255,255,.58);line-height:1.6}

    /* HOW IT WORKS */
    .how-section{background:#fff}
    .steps{display:grid;grid-template-columns:repeat(auto-fit,minmax(200px,1fr));gap:2rem;margin-top:3rem}
    .step{text-align:center}
    .step-num{width:56px;height:56px;background:linear-gradient(135deg,var(--blue),var(--blue-dk));color:#fff;border-radius:50%;display:flex;align-items:center;justify-content:center;font-size:1.4rem;font-weight:900;margin:0 auto 1.25rem;box-shadow:0 4px 16px rgba(0,102,255,.35)}
    .step-ico{font-size:2.5rem;margin-bottom:.75rem}
    .step h4{font-size:.97rem;font-weight:700;color:var(--navy);margin-bottom:.5rem}
    .step p{font-size:.83rem;color:var(--g500);line-height:1.6}

    /* TESTIMONIALS */
    .testi-section{background:var(--g100)}
    .rev-header{display:flex;align-items:center;gap:1.5rem;flex-wrap:wrap;margin-bottom:2.5rem}
    .rating-big{font-size:4rem;font-weight:900;color:var(--navy);line-height:1}
    .stars{color:var(--yellow);font-size:1.4rem}
    .rating-ct{font-size:.8rem;color:var(--g500)}
    .rating-bars{flex:1;min-width:200px}
    .rbar-row{display:flex;align-items:center;gap:.75rem;margin-bottom:.4rem}
    .rbar-row span:first-child{font-size:.76rem;color:var(--g500);white-space:nowrap}
    .rbar{flex:1;height:8px;background:var(--g200);border-radius:4px;overflow:hidden}
    .rbar-fill{height:100%;background:var(--yellow);border-radius:4px;width:0;transition:width 1.5s ease .5s}
    .rbar-row span:last-child{font-size:.76rem;color:var(--g500);width:28px;text-align:right}
    .revs-grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(280px,1fr));gap:1.25rem}
    .rev-card{background:#fff;border-radius:16px;padding:1.5rem;box-shadow:0 2px 12px rgba(0,0,0,.06);transition:transform .2s,box-shadow .2s}
    .rev-card:hover{transform:translateY(-4px);box-shadow:0 8px 24px rgba(0,0,0,.1)}
    .rev-top{display:flex;justify-content:space-between;align-items:flex-start;margin-bottom:.85rem}
    .rev-info{display:flex;align-items:center;gap:.7rem}
    .rev-av{width:42px;height:42px;border-radius:50%;display:flex;align-items:center;justify-content:center;font-size:1.2rem;font-weight:700;color:#fff}
    .rev-name{font-size:.88rem;font-weight:700;color:var(--navy)}
    .rev-city{font-size:.73rem;color:var(--g500)}
    .rev-stars{color:var(--yellow);font-size:.9rem}
    .rev-text{font-size:.85rem;color:var(--g700);line-height:1.65}
    .rev-date{font-size:.72rem;color:var(--g500);margin-top:.75rem}

    /* OFFER */
    .offer-section{background:linear-gradient(135deg,#1a0533,#0d0d2e,#0a1628);color:#fff;padding:5rem 0;text-align:center;position:relative;overflow:hidden}
    .offer-section::before{content:'';position:absolute;width:700px;height:700px;background:radial-gradient(circle,rgba(0,102,255,.12),transparent 70%);top:-200px;left:50%;transform:translateX(-50%)}
    .offer-inner{position:relative}
    .offer-tag{background:rgba(255,179,0,.15);color:var(--yellow);border:1px solid rgba(255,179,0,.3)}
    .offer-price-box{display:inline-flex;align-items:center;gap:1.5rem;background:rgba(255,255,255,.06);border:1px solid rgba(255,255,255,.12);border-radius:20px;padding:1.5rem 2.5rem;margin:1.5rem 0 2rem;flex-wrap:wrap;justify-content:center}
    .offer-main{font-size:3.5rem;font-weight:900}
    .offer-was{font-size:1.2rem;text-decoration:line-through;color:rgba(255,255,255,.35)}
    .offer-badge{background:var(--red);color:#fff;padding:.5rem 1rem;border-radius:10px;font-size:1rem;font-weight:800}
    .offer-perks{display:flex;justify-content:center;gap:2rem;flex-wrap:wrap;margin-bottom:2rem}
    .offer-perk{display:flex;align-items:center;gap:.5rem;font-size:.9rem;color:rgba(255,255,255,.8)}
    .offer-ctas{display:flex;justify-content:center;gap:1rem;flex-wrap:wrap}
    .stock-warn{display:inline-block;background:rgba(229,57,53,.15);border:1px solid rgba(229,57,53,.3);color:#ff6b6b;padding:.5rem 1.25rem;border-radius:8px;font-size:.85rem;font-weight:600;margin-top:1.5rem;animation:blink 1.8s ease infinite}

    /* FAQ */
    .faq-section{background:#fff}
    .faq-list{max-width:720px;margin:2.5rem auto 0}
    .faq-item{border:1px solid var(--g200);border-radius:12px;margin-bottom:.75rem;overflow:hidden;transition:box-shadow .2s}
    .faq-item.open{box-shadow:0 4px 16px rgba(0,102,255,.1);border-color:rgba(0,102,255,.3)}
    .faq-q{width:100%;text-align:left;background:none;border:none;padding:1.1rem 1.25rem;font-size:.93rem;font-weight:700;color:var(--navy);cursor:pointer;display:flex;justify-content:space-between;align-items:center;gap:1rem;transition:background .15s}
    .faq-item.open .faq-q{background:rgba(0,102,255,.04);color:var(--blue)}
    .faq-ico{width:24px;height:24px;border-radius:50%;background:var(--g200);display:flex;align-items:center;justify-content:center;font-size:1.1rem;flex-shrink:0;transition:transform .3s,background .2s;line-height:1}
    .faq-item.open .faq-ico{transform:rotate(45deg);background:var(--blue);color:#fff}
    .faq-a{max-height:0;overflow:hidden;transition:max-height .4s ease,padding .3s;padding:0 1.25rem;font-size:.86rem;color:var(--g500);line-height:1.7}
    .faq-item.open .faq-a{max-height:220px;padding:0 1.25rem 1.1rem}

    /* FINAL CTA */
    .final-cta{background:linear-gradient(135deg,var(--blue-dk),var(--blue));color:#fff;text-align:center;padding:5rem 0}
    .final-phone{font-size:2rem;font-weight:900;margin-bottom:1.5rem;display:flex;align-items:center;justify-content:center;gap:.5rem}
    .final-phone a{color:#fff}
    .final-ctas{display:flex;justify-content:center;gap:1rem;flex-wrap:wrap}
    .perks-row{display:flex;justify-content:center;gap:2rem;flex-wrap:wrap;margin-top:2rem}
    .perk-chip{display:flex;align-items:center;gap:.4rem;color:rgba(255,255,255,.72);font-size:.85rem}

    /* FOOTER */
    footer{background:var(--navy);color:rgba(255,255,255,.45);text-align:center;padding:2rem 1.25rem;font-size:.8rem}
    footer strong{color:rgba(255,255,255,.8)}
    footer a{color:rgba(255,255,255,.5)}

    /* RESPONSIVE */
    @media(max-width:768px){
      .hero-inner{grid-template-columns:1fr;gap:2rem}
      .hero-visual{order:-1}
      .product-ring{width:210px;height:210px}
      .product-ring-inner{width:145px;height:145px;font-size:3.8rem}
      .fb1,.fb2{display:none}
      .sol-inner{grid-template-columns:1fr}
      .hdr-phone{display:none}
      .live-ctr{display:none}
      .offer-main{font-size:2.5rem}
    }
    @media(max-width:480px){
      .trust-bar-inner{gap:1.25rem}
      .cd-inner{gap:.75rem}
    }
  </style>
</head>
<body>

<div id="progressBar"></div>

<!-- FLOATING WHATSAPP -->
<div class="wa-float">
  <div class="wa-label">Order karo WhatsApp pe!</div>
  <a href="https://wa.me/923455654770?text=Assalam%20o%20Alaikum!%20PostureFix%20Pro%20belt%20order%20karni%20hai." class="wa-btn" target="_blank" rel="noopener">
    <div class="wa-pulse"></div>
    <svg viewBox="0 0 24 24"><path d="M17.472 14.382c-.297-.149-1.758-.867-2.03-.967-.273-.099-.471-.148-.67.15-.197.297-.767.966-.94 1.164-.173.199-.347.223-.644.075-.297-.15-1.255-.463-2.39-1.475-.883-.788-1.48-1.761-1.653-2.059-.173-.297-.018-.458.13-.606.134-.133.298-.347.446-.52.149-.174.198-.298.298-.497.099-.198.05-.371-.025-.52-.075-.149-.669-1.612-.916-2.207-.242-.579-.487-.5-.669-.51-.173-.008-.371-.01-.57-.01-.198 0-.52.074-.792.372-.272.297-1.04 1.016-1.04 2.479 0 1.462 1.065 2.875 1.213 3.074.149.198 2.096 3.2 5.077 4.487.709.306 1.262.489 1.694.625.712.227 1.36.195 1.871.118.571-.085 1.758-.719 2.006-1.413.248-.694.248-1.289.173-1.413-.074-.124-.272-.198-.57-.347m-5.421 7.403h-.004a9.87 9.87 0 01-5.031-1.378l-.361-.214-3.741.982.998-3.648-.235-.374a9.86 9.86 0 01-1.51-5.26c.001-5.45 4.436-9.884 9.888-9.884 2.64 0 5.122 1.03 6.988 2.898a9.825 9.825 0 012.893 6.994c-.003 5.45-4.437 9.884-9.885 9.884m8.413-18.297A11.815 11.815 0 0012.05 0C5.495 0 .16 5.335.157 11.892c0 2.096.547 4.142 1.588 5.945L.057 24l6.305-1.654a11.882 11.882 0 005.683 1.448h.005c6.554 0 11.89-5.335 11.893-11.893a11.821 11.821 0 00-3.48-8.413z"/></svg>
  </a>
</div>

<!-- LIVE COUNTER -->
<div class="live-ctr">
  <div class="live-dot"></div>
  <span id="liveV">24</span> log abhi dekh rahe hain
</div>

<!-- TOP BAR -->
<div class="topbar">
  🔥 <b>Sirf Aaj:</b> 55% OFF + Free Delivery puri Pakistan mein &nbsp;|&nbsp; Call: <b>03455654770</b>
</div>

<!-- HEADER -->
<header>
  <div class="hdr">
    <div>
      <div class="logo">Posture<span>Fix</span> Pro</div>
      <div class="logo-sub">Pakistan's #1 Posture Belt</div>
    </div>
    <div class="hdr-right">
      <a href="tel:03455654770" class="hdr-phone">
        <svg viewBox="0 0 24 24"><path d="M6.62 10.79c1.44 2.83 3.76 5.14 6.59 6.59l2.2-2.2c.27-.27.67-.36 1.02-.24 1.12.37 2.33.57 3.57.57.55 0 1 .45 1 1V20c0 .55-.45 1-1 1-9.39 0-17-7.61-17-17 0-.55.45-1 1-1h3.5c.55 0 1 .45 1 1 0 1.25.2 2.45.57 3.57.11.35.03.74-.25 1.02l-2.2 2.2z"/></svg>
        03455654770
      </a>
      <a href="https://wa.me/923455654770?text=Assalam%20o%20Alaikum!%20PostureFix%20Pro%20order%20karni%20hai." class="hdr-cta" target="_blank">
        <svg viewBox="0 0 24 24"><path d="M17.472 14.382c-.297-.149-1.758-.867-2.03-.967-.273-.099-.471-.148-.67.15-.197.297-.767.966-.94 1.164-.173.199-.347.223-.644.075-.297-.15-1.255-.463-2.39-1.475-.883-.788-1.48-1.761-1.653-2.059-.173-.297-.018-.458.13-.606.134-.133.298-.347.446-.52.149-.174.198-.298.298-.497.099-.198.05-.371-.025-.52-.075-.149-.669-1.612-.916-2.207-.242-.579-.487-.5-.669-.51-.173-.008-.371-.01-.57-.01-.198 0-.52.074-.792.372-.272.297-1.04 1.016-1.04 2.479 0 1.462 1.065 2.875 1.213 3.074.149.198 2.096 3.2 5.077 4.487.709.306 1.262.489 1.694.625.712.227 1.36.195 1.871.118.571-.085 1.758-.719 2.006-1.413.248-.694.248-1.289.173-1.413-.074-.124-.272-.198-.57-.347m-5.421 7.403h-.004a9.87 9.87 0 01-5.031-1.378l-.361-.214-3.741.982.998-3.648-.235-.374a9.86 9.86 0 01-1.51-5.26c.001-5.45 4.436-9.884 9.888-9.884 2.64 0 5.122 1.03 6.988 2.898a9.825 9.825 0 012.893 6.994c-.003 5.45-4.437 9.884-9.885 9.884m8.413-18.297A11.815 11.815 0 0012.05 0C5.495 0 .16 5.335.157 11.892c0 2.096.547 4.142 1.588 5.945L.057 24l6.305-1.654a11.882 11.882 0 005.683 1.448h.005c6.554 0 11.89-5.335 11.893-11.893a11.821 11.821 0 00-3.48-8.413z"/></svg>
        WhatsApp Order
      </a>
    </div>
  </div>
</header>

<!-- HERO -->
<section class="hero">
  <div class="hero-inner container">
    <div>
      <div class="hero-badge"><div class="badge-dot"></div> Pakistan #1 Bestseller</div>
      <h1>Back Pain aur<br>Jhuka Posture?<br><span class="hl">Ab Bilkul Khatam!</span></h1>
      <p class="hero-sub">PostureFix Pro Belt — scientifically designed taaki aapki kamar seedhi ho jaye, dard gayab ho jaye, aur confidence wapas aaye. Sirf 30 din mein guaranteed results!</p>
      <ul class="hero-checks">
        <li>Back aur shoulder pain se instant relief</li>
        <li>Office, ghar, college — har jagah pehno</li>
        <li>Fully adjustable — S se XXL tak</li>
        <li>Breathable fabric — pura din comfortable</li>
        <li>Doctor recommended design</li>
      </ul>
      <div class="price-box">
        <div class="price-row">
          <div class="price-now">Rs. 1,799</div>
          <div class="price-was">Rs. 3,999</div>
          <div class="price-off">55% OFF</div>
        </div>
        <div class="price-note">💳 Cash on Delivery &nbsp;•&nbsp; Free Delivery Pakistan-wide</div>
      </div>
      <div class="hero-ctas">
        <a href="tel:03455654770" class="btn-call">
          <svg viewBox="0 0 24 24"><path d="M6.62 10.79c1.44 2.83 3.76 5.14 6.59 6.59l2.2-2.2c.27-.27.67-.36 1.02-.24 1.12.37 2.33.57 3.57.57.55 0 1 .45 1 1V20c0 .55-.45 1-1 1-9.39 0-17-7.61-17-17 0-.55.45-1 1-1h3.5c.55 0 1 .45 1 1 0 1.25.2 2.45.57 3.57.11.35.03.74-.25 1.02l-2.2 2.2z"/></svg>
          📞 Abhi Call Karo: 03455654770
        </a>
        <a href="https://wa.me/923455654770?text=Assalam%20o%20Alaikum!%20PostureFix%20Pro%20belt%20order%20karni%20hai.%20Price%20aur%20delivery%20batayein." class="btn-wa" target="_blank">
          <svg viewBox="0 0 24 24"><path d="M17.472 14.382c-.297-.149-1.758-.867-2.03-.967-.273-.099-.471-.148-.67.15-.197.297-.767.966-.94 1.164-.173.199-.347.223-.644.075-.297-.15-1.255-.463-2.39-1.475-.883-.788-1.48-1.761-1.653-2.059-.173-.297-.018-.458.13-.606.134-.133.298-.347.446-.52.149-.174.198-.298.298-.497.099-.198.05-.371-.025-.52-.075-.149-.669-1.612-.916-2.207-.242-.579-.487-.5-.669-.51-.173-.008-.371-.01-.57-.01-.198 0-.52.074-.792.372-.272.297-1.04 1.016-1.04 2.479 0 1.462 1.065 2.875 1.213 3.074.149.198 2.096 3.2 5.077 4.487.709.306 1.262.489 1.694.625.712.227 1.36.195 1.871.118.571-.085 1.758-.719 2.006-1.413.248-.694.248-1.289.173-1.413-.074-.124-.272-.198-.57-.347m-5.421 7.403h-.004a9.87 9.87 0 01-5.031-1.378l-.361-.214-3.741.982.998-3.648-.235-.374a9.86 9.86 0 01-1.51-5.26c.001-5.45 4.436-9.884 9.888-9.884 2.64 0 5.122 1.03 6.988 2.898a9.825 9.825 0 012.893 6.994c-.003 5.45-4.437 9.884-9.885 9.884m8.413-18.297A11.815 11.815 0 0012.05 0C5.495 0 .16 5.335.157 11.892c0 2.096.547 4.142 1.588 5.945L.057 24l6.305-1.654a11.882 11.882 0 005.683 1.448h.005c6.554 0 11.89-5.335 11.893-11.893a11.821 11.821 0 00-3.48-8.413z"/></svg>
          WhatsApp pe Order Karo
        </a>
      </div>
      <div class="hero-trust">
        <span class="trust-chip">Cash on Delivery</span>
        <span class="trust-chip">Free Delivery</span>
        <span class="trust-chip">30-Day Guarantee</span>
        <span class="trust-chip">Genuine Product</span>
      </div>
    </div>
    <div class="hero-visual">
      <div class="product-ring">
        <div class="product-ring-inner">🦺</div>
        <div class="float-badge fb1">⭐ 4.9/5 Rating</div>
        <div class="float-badge fb2">✅ Doctor Approved</div>
      </div>
      <div class="ba-row">
        <div class="ba b">
          <div class="ba-icon">😩</div>
          <div class="ba-lbl">Pehle</div>
          <div class="ba-desc">Jhuka posture, dard, thakan</div>
        </div>
        <div class="ba a">
          <div class="ba-icon">😎</div>
          <div class="ba-lbl">Baad Mein</div>
          <div class="ba-desc">Seedha posture, dard khatam!</div>
        </div>
      </div>
    </div>
  </div>
</section>

<!-- COUNTDOWN -->
<div class="countdown">
  <div class="cd-inner">
    <div class="cd-text">🔥 Yeh <b>Special Offer</b> khatam hone wali hai — Jaldi karo!</div>
    <div class="cd-timer">
      <div class="cd-unit"><div class="cd-num" id="cdH">05</div><div class="cd-lbl">Ghante</div></div>
      <div class="cd-sep">:</div>
      <div class="cd-unit"><div class="cd-num" id="cdM">47</div><div class="cd-lbl">Minute</div></div>
      <div class="cd-sep">:</div>
      <div class="cd-unit"><div class="cd-num" id="cdS">33</div><div class="cd-lbl">Second</div></div>
    </div>
  </div>
</div>

<!-- TRUST BAR -->
<div class="trust-bar">
  <div class="trust-bar-inner">
    <div class="ti"><div class="ti-icon g">📦</div><div class="ti-txt"><strong>Cash on Delivery</strong><span>Pehle maal, phir payment</span></div></div>
    <div class="ti"><div class="ti-icon b">🚚</div><div class="ti-txt"><strong>Free Delivery</strong><span>Puri Pakistan mein</span></div></div>
    <div class="ti"><div class="ti-icon y">🏆</div><div class="ti-txt"><strong>100% Genuine</strong><span>Quality guaranteed</span></div></div>
    <div class="ti"><div class="ti-icon r">🔄</div><div class="ti-txt"><strong>30-Day Return</strong><span>Koi risk nahi</span></div></div>
    <div class="ti"><div class="ti-icon g">⚡</div><div class="ti-txt"><strong>Fast Delivery</strong><span>2–3 din mein ghar pe</span></div></div>
  </div>
</div>

<!-- STATS -->
<div class="stats">
  <div class="stats-inner">
    <div class="stat reveal"><div class="stat-n"><span class="counter" data-t="15000">0</span>+</div><div class="stat-l">Khush Customers</div></div>
    <div class="stat reveal"><div class="stat-n"><span class="counter" data-t="30">0</span> Din</div><div class="stat-l">Mein Results Guaranteed</div></div>
    <div class="stat reveal"><div class="stat-n"><span class="counter" data-t="98">0</span>%</div><div class="stat-l">Customer Satisfaction</div></div>
    <div class="stat reveal"><div class="stat-n"><span class="counter" data-t="100">0</span>+</div><div class="stat-l">Cities mein Delivery</div></div>
  </div>
</div>

<!-- PROBLEM SECTION -->
<section class="section prob-section">
  <div class="container" style="text-align:center">
    <div class="reveal">
      <div class="tag">Yeh Aapka Masla Hai?</div>
      <h2 class="sec-title">Pakistan mein lakhon log in problems se pareshan hain</h2>
      <p class="sec-sub" style="max-width:540px;margin:0 auto">Office, mobile, ya ghalat posture — yeh sab milkar aapki health kharab kar rahe hain.</p>
    </div>
    <div class="prob-grid">
      <div class="prob-card reveal"><div class="prob-icon">😣</div><h4>Kamar Dard</h4><p>Ghanton baithne ke baad kamar mein tez dard jo kaam karne nahi deta</p></div>
      <div class="prob-card reveal"><div class="prob-icon">📱</div><h4>Mobile Neck</h4><p>Gardan neeche jhuka ke mobile dekhna — gardan aur shoulder mein chronic dard</p></div>
      <div class="prob-card reveal"><div class="prob-icon">💻</div><h4>Office Posture</h4><p>Laptop ke saamne ghanton jhuka kar kaam karna spine ko damage kar raha hai</p></div>
      <div class="prob-card reveal"><div class="prob-icon">😴</div><h4>Hamesha Thakan</h4><p>Ghalat posture se energy waste hoti hai, din bhar thaka hua mahsoos karte ho</p></div>
      <div class="prob-card reveal"><div class="prob-icon">😔</div><h4>Confidence Kam</h4><p>Jhuka hua posture aapki personality aur confidence ko neecha karta hai</p></div>
      <div class="prob-card reveal"><div class="prob-icon">🤕</div><h4>Baar Baar Headache</h4><p>Ghalat posture se blood flow affect hota hai, headaches ka silsila nahi ruka</p></div>
    </div>
  </div>
</section>

<!-- SOLUTION SECTION -->
<section class="section sol-section">
  <div class="container">
    <div class="sol-inner">
      <div class="sol-visual reveal-l">
        <div class="spine-card">
          <div class="badge-g">✓ Clinically Proven</div>
          <div class="spine-emoji">🦴</div>
          <div class="spine-lbl">Biomechanically engineered posture support system</div>
        </div>
        <div class="ba-row" style="max-width:260px">
          <div class="ba b" style="background:rgba(229,57,53,.08);border-color:rgba(229,57,53,.2)">
            <div class="ba-icon" style="font-size:1.75rem">📉</div>
            <div class="ba-lbl" style="color:var(--red)">Ghalat Posture</div>
            <div class="ba-desc" style="color:var(--g500)">Spine bent, muscles stressed</div>
          </div>
          <div class="ba a" style="background:rgba(0,200,83,.08);border-color:rgba(0,200,83,.2)">
            <div class="ba-icon" style="font-size:1.75rem">📈</div>
            <div class="ba-lbl" style="color:var(--green-dk)">PostureFix Pro</div>
            <div class="ba-desc" style="color:var(--g500)">Spine aligned, pain free!</div>
          </div>
        </div>
      </div>
      <div class="reveal-r">
        <div class="tag">Solution</div>
        <h2 class="sec-title">PostureFix Pro kaam kaise karta hai?</h2>
        <p class="sec-sub">Sirf pehno aur feel karo farq — pehle din se hi!</p>
        <ul class="sol-list">
          <li><div class="sol-icon">🎯</div><div class="sol-txt"><strong>Instant Alignment</strong><span>Belt pehnte hi shoulders automatically peeche aa jaate hain aur spine perfectly align ho jaati hai</span></div></li>
          <li><div class="sol-icon">💪</div><div class="sol-txt"><strong>Muscle Memory Build Karta Hai</strong><span>Daily use se aapki muscles ko seedha rehne ki aadat pad jaati hai — permanently!</span></div></li>
          <li><div class="sol-icon">🌬️</div><div class="sol-txt"><strong>Breathable &amp; Comfortable</strong><span>Premium breathable fabric — Pakistan ki garmi mein bhi pura din aaram se pehnein</span></div></li>
          <li><div class="sol-icon">📏</div><div class="sol-txt"><strong>Fully Adjustable</strong><span>S se XXL tak — har size ke liye perfect fit. Men aur women dono ke liye</span></div></li>
          <li><div class="sol-icon">🔬</div><div class="sol-txt"><strong>Doctor Recommended</strong><span>Orthopedic doctors ki taraf se approved design — 100% safe aur effective</span></div></li>
        </ul>
      </div>
    </div>
  </div>
</section>

<!-- FEATURES -->
<section class="section feat-section">
  <div class="container">
    <div style="text-align:center;max-width:580px;margin:0 auto" class="reveal">
      <div class="tag" style="background:rgba(77,148,255,.15);color:#4d94ff">Features</div>
      <h2 class="sec-title">Kyun PostureFix Pro Pakistan ka #1 choice hai?</h2>
      <p class="sec-sub" style="color:rgba(255,255,255,.55)">Har feature carefully design kiya gaya aapki maximum benefit ke liye</p>
    </div>
    <div class="feat-grid">
      <div class="feat-card reveal"><div class="feat-icon">🏗️</div><h4>Medical-Grade Support</h4><p>Hospital-grade material jo aapki spine ko proper support deta hai — orthopedic approval ke saath</p></div>
      <div class="feat-card reveal"><div class="feat-icon">🌡️</div><h4>Pakistan Climate Ke Liye</h4><p>Garmi mein bhi comfortable — breathable mesh fabric jo sweat absorb kare aur cool rakhe</p></div>
      <div class="feat-card reveal"><div class="feat-icon">⚡</div><h4>Instant Pain Relief</h4><p>Pehnte hi 15–20 minute mein kamar aur shoulder dard mein significant farq mahsoos karen</p></div>
      <div class="feat-card reveal"><div class="feat-icon">🎽</div><h4>Invisible Under Clothes</h4><p>Kapron ke neeche nazar nahi aata — office, college, shaadi — har jagah confidently pehno</p></div>
      <div class="feat-card reveal"><div class="feat-icon">🔧</div><h4>Easy to Wear</h4><p>30 second mein pehno utaro — koi help ki zaroorat nahi, self-adjustable design</p></div>
      <div class="feat-card reveal"><div class="feat-icon">♾️</div><h4>Durable &amp; Long-Lasting</h4><p>Premium quality materials — barson tak use karo, shape aur effectiveness maintain rahegi</p></div>
    </div>
  </div>
</section>

<!-- HOW IT WORKS -->
<section class="section how-section">
  <div class="container" style="text-align:center">
    <div class="reveal">
      <div class="tag">3 Simple Steps</div>
      <h2 class="sec-title">Order karna bilkul aasaan hai!</h2>
      <p class="sec-sub" style="max-width:520px;margin:0 auto">Order se delivery tak — sab kuch simple aur transparent</p>
    </div>
    <div class="steps">
      <div class="step reveal"><div class="step-num">1</div><div class="step-ico">📞</div><h4>Call ya WhatsApp Karo</h4><p>03455654770 pe call ya WhatsApp karo. Apna naam aur address batao. Bas 2 minute!</p></div>
      <div class="step reveal"><div class="step-num">2</div><div class="step-ico">🚚</div><h4>Ghar Baithe Intezaar Karo</h4><p>Hamara courier 2–3 din mein aapke ghar pe pahunch jaayega — Pakistan ke har sheher mein</p></div>
      <div class="step reveal"><div class="step-num">3</div><div class="step-ico">💰</div><h4>Parcel Dekho, Paise Do</h4><p>Cash on Delivery — pehle parcel check karo, phir payment karo. Zero risk!</p></div>
    </div>
  </div>
</section>

<!-- TESTIMONIALS -->
<section class="section testi-section">
  <div class="container">
    <div style="text-align:center;max-width:580px;margin:0 auto" class="reveal">
      <div class="tag">Real Reviews</div>
      <h2 class="sec-title">15,000+ Pakistani customers bol rahe hain...</h2>
    </div>
    <div class="rev-header reveal" style="margin-top:2rem">
      <div style="text-align:center">
        <div class="rating-big">4.9</div>
        <div class="stars">★★★★★</div>
        <div class="rating-ct">15,000+ reviews</div>
      </div>
      <div class="rating-bars">
        <div class="rbar-row"><span>5 ⭐</span><div class="rbar"><div class="rbar-fill" style="--w:90%"></div></div><span>90%</span></div>
        <div class="rbar-row"><span>4 ⭐</span><div class="rbar"><div class="rbar-fill" style="--w:7%"></div></div><span>7%</span></div>
        <div class="rbar-row"><span>3 ⭐</span><div class="rbar"><div class="rbar-fill" style="--w:2%"></div></div><span>2%</span></div>
        <div class="rbar-row"><span>2 ⭐</span><div class="rbar"><div class="rbar-fill" style="--w:1%"></div></div><span>1%</span></div>
        <div class="rbar-row"><span>1 ⭐</span><div class="rbar"><div class="rbar-fill" style="--w:0%"></div></div><span>0%</span></div>
      </div>
    </div>
    <div class="revs-grid">
      <div class="rev-card reveal">
        <div class="rev-top">
          <div class="rev-info"><div class="rev-av" style="background:linear-gradient(135deg,#0066ff,#0044cc)">A</div><div><div class="rev-name">Ahmed Raza</div><div class="rev-city">📍 Lahore &nbsp;✅ Verified</div></div></div>
          <div class="rev-stars">★★★★★</div>
        </div>
        <div class="rev-text">"3 saal se kamar dard tha, herbal oil se le ke doctor tak sab try kiya. PostureFix Pro ne pehle hafte mein hi farq dikha diya! Ab office mein ghanton kaam karta hoon bina kisi problem ke. Best investment!"</div>
        <div class="rev-date">15 June 2026 — Verified Purchase</div>
      </div>
      <div class="rev-card reveal">
        <div class="rev-top">
          <div class="rev-info"><div class="rev-av" style="background:linear-gradient(135deg,#e91e63,#c2185b)">F</div><div><div class="rev-name">Fatima Malik</div><div class="rev-city">📍 Karachi &nbsp;✅ Verified</div></div></div>
          <div class="rev-stars">★★★★★</div>
        </div>
        <div class="rev-text">"Main teacher hoon, puri din khadi rehti hoon. Belt ne meri life badal di — gardan aur kamar ka dard almost khatam ho gaya. Ek mahine mein results! Highly recommended for all teachers!"</div>
        <div class="rev-date">20 June 2026 — Verified Purchase</div>
      </div>
      <div class="rev-card reveal">
        <div class="rev-top">
          <div class="rev-info"><div class="rev-av" style="background:linear-gradient(135deg,#4caf50,#388e3c)">U</div><div><div class="rev-name">Usman Khan</div><div class="rev-city">📍 Islamabad &nbsp;✅ Verified</div></div></div>
          <div class="rev-stars">★★★★★</div>
        </div>
        <div class="rev-text">"Software engineer hoon, 10 ghante laptop pe kaam karta hoon. Belt bahut comfortable hai, kapron ke neeche dikhai nahi deti. COD ke saath aaya toh bilkul confident tha. Quality bohat acha hai!"</div>
        <div class="rev-date">22 June 2026 — Verified Purchase</div>
      </div>
      <div class="rev-card reveal">
        <div class="rev-top">
          <div class="rev-info"><div class="rev-av" style="background:linear-gradient(135deg,#ff9800,#f57c00)">S</div><div><div class="rev-name">Sara Hussain</div><div class="rev-city">📍 Faisalabad &nbsp;✅ Verified</div></div></div>
          <div class="rev-stars">★★★★★</div>
        </div>
        <div class="rev-text">"2 hafton mein headaches aur shoulder pain dono khatam! Meri sister ne bhi order kar li. Dono bahut khush hain. COD tha toh try karna easy tha — koi risk hi nahi tha!"</div>
        <div class="rev-date">25 June 2026 — Verified Purchase</div>
      </div>
      <div class="rev-card reveal">
        <div class="rev-top">
          <div class="rev-info"><div class="rev-av" style="background:linear-gradient(135deg,#9c27b0,#7b1fa2)">Z</div><div><div class="rev-name">Zubair Ahmed</div><div class="rev-city">📍 Rawalpindi &nbsp;✅ Verified</div></div></div>
          <div class="rev-stars">★★★★★</div>
        </div>
        <div class="rev-text">"Delivery 2 din mein Rawalpindi aa gayi — impressed! Quality mein koi compromise nahi. Posture already improve ho raha hai. COD tha toh order karna bahut easy tha."</div>
        <div class="rev-date">27 June 2026 — Verified Purchase</div>
      </div>
      <div class="rev-card reveal">
        <div class="rev-top">
          <div class="rev-info"><div class="rev-av" style="background:linear-gradient(135deg,#00bcd4,#0097a7)">N</div><div><div class="rev-name">Nadia Iqbal</div><div class="rev-city">📍 Multan &nbsp;✅ Verified</div></div></div>
          <div class="rev-stars">★★★★★</div>
        </div>
        <div class="rev-text">"Pehle dar tha ke Pakistan mein quality nahi milti online. Par yeh belt sach mein amazing hai! Hamare ghar mein 3 members use kar rahe hain. Sab khush hain!"</div>
        <div class="rev-date">26 June 2026 — Verified Purchase</div>
      </div>
    </div>
  </div>
</section>

<!-- SPECIAL OFFER -->
<section class="offer-section">
  <div class="container offer-inner">
    <div class="reveal">
      <div class="tag offer-tag">⚡ Sirf Aaj Ki Offer</div>
      <h2 class="sec-title" style="color:#fff;max-width:600px;margin:.5rem auto">Abhi Order Karo — Special Price Pa Lo!</h2>
      <p style="color:rgba(255,255,255,.6);margin-bottom:1.5rem">Yeh price limited time ke liye hai. Stock bhi limited hai!</p>
      <div class="offer-price-box">
        <div><div style="font-size:.82rem;color:rgba(255,255,255,.5);margin-bottom:.2rem">Aaj ki price</div><div class="offer-main">Rs. 1,799</div></div>
        <div><div class="offer-was">Rs. 3,999</div><div class="offer-badge">55% OFF</div></div>
        <div style="text-align:left;font-size:.85rem;color:rgba(255,255,255,.72);line-height:1.9">✅ Free Delivery included<br>✅ Cash on Delivery<br>✅ 30-day guarantee</div>
      </div>
      <div class="offer-perks">
        <div class="offer-perk">📦 COD Available</div>
        <div class="offer-perk">🚚 Free Delivery</div>
        <div class="offer-perk">🔄 Return Policy</div>
        <div class="offer-perk">💯 Genuine Product</div>
      </div>
      <div class="offer-ctas">
        <a href="tel:03455654770" class="btn-call" style="font-size:1.05rem;padding:1.1rem 2rem">📞 03455654770 — Abhi Call Karo</a>
        <a href="https://wa.me/923455654770?text=Assalam%20o%20Alaikum!%20Aaj%20ki%20special%20offer%20pe%20PostureFix%20Pro%20order%20karna%20chahta%20hoon." class="btn-wa" style="font-size:.95rem;padding:1rem 1.75rem" target="_blank">
          <svg viewBox="0 0 24 24"><path d="M17.472 14.382c-.297-.149-1.758-.867-2.03-.967-.273-.099-.471-.148-.67.15-.197.297-.767.966-.94 1.164-.173.199-.347.223-.644.075-.297-.15-1.255-.463-2.39-1.475-.883-.788-1.48-1.761-1.653-2.059-.173-.297-.018-.458.13-.606.134-.133.298-.347.446-.52.149-.174.198-.298.298-.497.099-.198.05-.371-.025-.52-.075-.149-.669-1.612-.916-2.207-.242-.579-.487-.5-.669-.51-.173-.008-.371-.01-.57-.01-.198 0-.52.074-.792.372-.272.297-1.04 1.016-1.04 2.479 0 1.462 1.065 2.875 1.213 3.074.149.198 2.096 3.2 5.077 4.487.709.306 1.262.489 1.694.625.712.227 1.36.195 1.871.118.571-.085 1.758-.719 2.006-1.413.248-.694.248-1.289.173-1.413-.074-.124-.272-.198-.57-.347m-5.421 7.403h-.004a9.87 9.87 0 01-5.031-1.378l-.361-.214-3.741.982.998-3.648-.235-.374a9.86 9.86 0 01-1.51-5.26c.001-5.45 4.436-9.884 9.888-9.884 2.64 0 5.122 1.03 6.988 2.898a9.825 9.825 0 012.893 6.994c-.003 5.45-4.437 9.884-9.885 9.884m8.413-18.297A11.815 11.815 0 0012.05 0C5.495 0 .16 5.335.157 11.892c0 2.096.547 4.142 1.588 5.945L.057 24l6.305-1.654a11.882 11.882 0 005.683 1.448h.005c6.554 0 11.89-5.335 11.893-11.893a11.821 11.821 0 00-3.48-8.413z"/></svg>
          WhatsApp Order
        </a>
      </div>
      <div class="stock-warn">⚠️ Sirf 47 pieces bache hain! Jaldi karo!</div>
    </div>
  </div>
</section>

<!-- FAQ -->
<section class="section faq-section">
  <div class="container">
    <div style="text-align:center;max-width:580px;margin:0 auto" class="reveal">
      <div class="tag">FAQ</div>
      <h2 class="sec-title">Aksar Puche Gaye Sawaal</h2>
    </div>
    <div class="faq-list">
      <div class="faq-item reveal"><button class="faq-q">Kya Cash on Delivery available hai?<div class="faq-ico">+</div></button><div class="faq-a">Ji bilkul! Hum poori Pakistan mein COD provide karte hain. Delivery ke waqt courier ko cash dein — pehle se koi payment nahi. 100% safe!</div></div>
      <div class="faq-item reveal"><button class="faq-q">Delivery kitne din mein aayegi?<div class="faq-ico">+</div></button><div class="faq-a">Lahore, Karachi, Islamabad, Rawalpindi mein 1–2 din. Baaki shehron mein 2–3 din. Peshawar, Multan, Faisalabad, Quetta, Sialkot — sab jagah deliver karte hain!</div></div>
      <div class="faq-item reveal"><button class="faq-q">Kya results guarantee hain?<div class="faq-ico">+</div></button><div class="faq-a">Haan! 30 din mein improvement nahi mili toh product wapas karen aur poora paisa wapas milega. Zero risk guarantee!</div></div>
      <div class="faq-item reveal"><button class="faq-q">Kya size mere liye fit hogi?<div class="faq-ico">+</div></button><div class="faq-a">PostureFix Pro fully adjustable hai — S se XXXL tak. Men aur women dono ke liye. Order karte waqt apna size batao ya WhatsApp pe pooch lo — hum guide karenge.</div></div>
      <div class="faq-item reveal"><button class="faq-q">Din mein kitni der pehnnna chahiye?<div class="faq-ico">+</div></button><div class="faq-a">Pehle hafte mein 1–2 ghante daily se shuru karein, phir aaista aaista 4–6 ghante barhaein. 30–60 din mein muscles khud seedhi rehne lagti hain.</div></div>
      <div class="faq-item reveal"><button class="faq-q">Kya yeh product genuine hai?<div class="faq-ico">+</div></button><div class="faq-a">100% genuine product. Hum directly import karte hain aur quality check ke baad deliver karte hain. Koi fake product nahi. COD ka option is liye bhi hai taake aap pehle dekh sako.</div></div>
    </div>
  </div>
</section>

<!-- FINAL CTA -->
<section class="final-cta">
  <div class="container reveal">
    <div class="tag" style="background:rgba(255,255,255,.15);color:#fff">Akhri Mauka</div>
    <h2 class="sec-title" style="color:#fff;max-width:580px;margin:.5rem auto 1rem">Kal Ka Wait Mat Karo — Abhi Order Karo!</h2>
    <p class="sec-sub" style="color:rgba(255,255,255,.72);max-width:500px;margin:0 auto 2rem">15,000+ Pakistanis apni zindagi badal chuke hain. Aap kab badloge?</p>
    <div class="final-phone">📞 <a href="tel:03455654770">03455654770</a></div>
    <div class="final-ctas">
      <a href="tel:03455654770" class="btn-call" style="font-size:1.05rem;padding:1.1rem 2.25rem">📞 Abhi Call Karo</a>
      <a href="https://wa.me/923455654770?text=Assalam%20o%20Alaikum!%20PostureFix%20Pro%20order%20karna%20chahta%20hoon." class="btn-wa" style="padding:1rem 2rem" target="_blank">
        <svg viewBox="0 0 24 24"><path d="M17.472 14.382c-.297-.149-1.758-.867-2.03-.967-.273-.099-.471-.148-.67.15-.197.297-.767.966-.94 1.164-.173.199-.347.223-.644.075-.297-.15-1.255-.463-2.39-1.475-.883-.788-1.48-1.761-1.653-2.059-.173-.297-.018-.458.13-.606.134-.133.298-.347.446-.52.149-.174.198-.298.298-.497.099-.198.05-.371-.025-.52-.075-.149-.669-1.612-.916-2.207-.242-.579-.487-.5-.669-.51-.173-.008-.371-.01-.57-.01-.198 0-.52.074-.792.372-.272.297-1.04 1.016-1.04 2.479 0 1.462 1.065 2.875 1.213 3.074.149.198 2.096 3.2 5.077 4.487.709.306 1.262.489 1.694.625.712.227 1.36.195 1.871.118.571-.085 1.758-.719 2.006-1.413.248-.694.248-1.289.173-1.413-.074-.124-.272-.198-.57-.347m-5.421 7.403h-.004a9.87 9.87 0 01-5.031-1.378l-.361-.214-3.741.982.998-3.648-.235-.374a9.86 9.86 0 01-1.51-5.26c.001-5.45 4.436-9.884 9.888-9.884 2.64 0 5.122 1.03 6.988 2.898a9.825 9.825 0 012.893 6.994c-.003 5.45-4.437 9.884-9.885 9.884m8.413-18.297A11.815 11.815 0 0012.05 0C5.495 0 .16 5.335.157 11.892c0 2.096.547 4.142 1.588 5.945L.057 24l6.305-1.654a11.882 11.882 0 005.683 1.448h.005c6.554 0 11.89-5.335 11.893-11.893a11.821 11.821 0 00-3.48-8.413z"/></svg>
        WhatsApp Order
      </a>
    </div>
    <div class="perks-row">
      <div class="perk-chip">✅ Cash on Delivery</div>
      <div class="perk-chip">🚚 Free Delivery</div>
      <div class="perk-chip">🔄 30-Day Guarantee</div>
      <div class="perk-chip">💯 Genuine Product</div>
    </div>
  </div>
</section>

<!-- FOOTER -->
<footer>
  <div class="container">
    <strong>PostureFix Pro Pakistan</strong> — Pakistan Ka #1 Posture Correction Belt<br>
    <div style="margin-top:.5rem">
      📞 <a href="tel:03455654770">03455654770</a> &nbsp;|&nbsp;
      💬 <a href="https://wa.me/923455654770" target="_blank">WhatsApp</a> &nbsp;|&nbsp;
      Delivery: Karachi, Lahore, Islamabad, Rawalpindi, Multan, Faisalabad, Peshawar &amp; All Pakistan
    </div>
    <div style="margin-top:.75rem;font-size:.73rem;color:rgba(255,255,255,.25)">© 2026 PostureFix Pro. All rights reserved. | COD Available Across Pakistan</div>
  </div>
</footer>

<script>
  // SCROLL PROGRESS BAR
  window.addEventListener('scroll', () => {
    const p = window.scrollY / (document.documentElement.scrollHeight - window.innerHeight) * 100;
    document.getElementById('progressBar').style.width = p + '%';
  });

  // REVEAL ON SCROLL
  const io = new IntersectionObserver((entries) => {
    entries.forEach((e, i) => {
      if (!e.isIntersecting) return;
      setTimeout(() => e.target.classList.add('visible'), i * 70);
      e.target.querySelectorAll('.rbar-fill').forEach(b => b.style.width = b.style.getPropertyValue('--w'));
      e.target.querySelectorAll('.counter').forEach(animCounter);
      io.unobserve(e.target);
    });
  }, { threshold: 0.1, rootMargin: '0px 0px -40px 0px' });
  document.querySelectorAll('.reveal,.reveal-l,.reveal-r').forEach(el => io.observe(el));

  // COUNTER ANIMATION
  function animCounter(el) {
    const target = parseInt(el.dataset.t);
    const dur = 2000, start = performance.now();
    const tick = (now) => {
      const prog = Math.min((now - start) / dur, 1);
      const ease = 1 - Math.pow(1 - prog, 3);
      el.textContent = Math.floor(ease * target).toLocaleString();
      if (prog < 1) requestAnimationFrame(tick);
      else el.textContent = target.toLocaleString();
    };
    requestAnimationFrame(tick);
  }

  // COUNTDOWN TIMER (persists via localStorage)
  (function() {
    const key = 'pf_end';
    let end = parseInt(localStorage.getItem(key) || 0);
    if (!end || end < Date.now()) {
      end = Date.now() + (5 * 3600 + 47 * 60 + 33) * 1000;
      localStorage.setItem(key, end);
    }
    function tick() {
      const left = Math.max(0, end - Date.now());
      document.getElementById('cdH').textContent = String(Math.floor(left / 3600000)).padStart(2, '0');
      document.getElementById('cdM').textContent = String(Math.floor(left % 3600000 / 60000)).padStart(2, '0');
      document.getElementById('cdS').textContent = String(Math.floor(left % 60000 / 1000)).padStart(2, '0');
    }
    tick(); setInterval(tick, 1000);
  })();

  // LIVE VIEWERS
  let v = Math.floor(Math.random() * 15) + 18;
  document.getElementById('liveV').textContent = v;
  setInterval(() => {
    v = Math.max(10, Math.min(55, v + Math.floor(Math.random() * 5) - 2));
    document.getElementById('liveV').textContent = v;
  }, 4000);

  // FAQ ACCORDION
  document.querySelectorAll('.faq-q').forEach(btn => {
    btn.addEventListener('click', () => {
      const item = btn.parentElement;
      const open = item.classList.contains('open');
      document.querySelectorAll('.faq-item').forEach(i => i.classList.remove('open'));
      if (!open) item.classList.add('open');
    });
  });
</script>
</body>
</html>
