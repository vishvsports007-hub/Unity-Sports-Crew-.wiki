<link href="https://fonts.googleapis.com/css2?family=Oswald:wght@300;400;500;600;700&display=swap" rel="stylesheet">
<div id="usc">
<style>
#usc{--ink:#0b0b0b;--o1:#ff5e00;--o2:#ff9a1f;--o3:#ffc15a;--ot:#e85500;--txt:#3a3a3a;--mut:#5f5f5f;--soft:#fff3e8;--wa:#25d366;
font-family:"Oswald","Arial Narrow",Impact,Arial,sans-serif;font-size:17px;color:var(--txt);line-height:1.6;background:#fff;overflow:hidden;box-sizing:border-box;text-align:left;position:relative}
#usc *{box-sizing:border-box}
#usc h1,#usc h2,#usc h3{margin:0 0 12px;font-weight:700;text-transform:uppercase;letter-spacing:1px;line-height:1.1;color:var(--ink)}
#usc h2{font-size:clamp(1.8rem,6vw,2.8rem)}
#usc p{margin:0 0 14px}
#usc img[src=""]{display:none}
#usc .wrap{max-width:1000px;margin:0 auto;padding:0 20px}
#usc .og{background-image:linear-gradient(90deg,var(--o1),#ffb000,var(--o1));background-size:200% 100%;background-repeat:repeat-x;-webkit-background-clip:text;background-clip:text;color:transparent;-webkit-text-fill-color:transparent;animation:uscShine 4s linear infinite}
@keyframes uscShine{to{background-position:200% 0}}
#usc .mono{font-size:.85rem;letter-spacing:3px;text-transform:uppercase;color:var(--ot);font-weight:500}
@keyframes uscUp{from{opacity:0;transform:translateY(18px)}to{opacity:1;transform:none}}
@keyframes uscGlow{0%,100%{box-shadow:0 0 16px rgba(255,120,0,.35)}50%{box-shadow:0 0 42px rgba(255,120,0,.75)}}
#usc .pgr{position:absolute;opacity:0;width:1px;height:1px;pointer-events:none}
#usc .page{display:none}
#usc .page.on{display:block;animation:uscUp .6s ease both}

/* buttons */
#usc .btn{display:inline-flex;align-items:center;justify-content:center;gap:8px;padding:13px 28px;border-radius:999px;border:2px solid transparent;background:linear-gradient(135deg,var(--o1),var(--o2) 60%,var(--o3));color:var(--ink);font-family:inherit;font-weight:600;font-size:.95rem;letter-spacing:1px;text-transform:uppercase;text-decoration:none;cursor:pointer;transition:transform .2s,box-shadow .2s}
#usc .btn:hover{transform:translateY(-2px);box-shadow:0 8px 20px rgba(255,94,0,.35)}
#usc .btn.line{background:#fff;border-color:var(--o2)}
#usc .btn.wab{background:var(--wa);color:#04210f;animation:uscRing 2.6s ease-out infinite}
@keyframes uscRing{0%{box-shadow:0 0 0 0 rgba(37,211,102,.55)}70%,100%{box-shadow:0 0 0 14px rgba(37,211,102,0)}}
#usc .back{display:inline-block;margin:26px 0 8px;cursor:pointer;font-family:inherit;font-size:.95rem;text-transform:uppercase;letter-spacing:1px;font-weight:500;padding:8px 16px;border-radius:999px;border:2px solid var(--o2);background:#fff;color:var(--ink)}
#usc .back:hover{background:var(--soft)}

/* top bar */
#usc .top{background:var(--ink);border-bottom:4px solid transparent;border-image:linear-gradient(90deg,var(--o1),var(--o3)) 1}
#usc .top .wrap{display:flex;align-items:center;justify-content:space-between;gap:10px;flex-wrap:wrap;padding-top:10px;padding-bottom:10px}
#usc .brand{display:flex;align-items:center;gap:10px;font-size:1.15rem;font-weight:700;text-transform:uppercase;letter-spacing:1.5px;color:#fff}
#usc .brand b{color:var(--o2)}
#usc .lg{width:44px;height:44px;border-radius:50%;border:2px solid var(--o2);background:#fff;object-fit:cover;transition:transform .5s}
#usc .brand:hover .lg{transform:rotate(360deg)}
#usc .nav{display:flex;gap:8px;flex-wrap:wrap}
#usc .nav button{cursor:pointer;font-family:inherit;background:transparent;font-size:.9rem;text-transform:uppercase;letter-spacing:1px;font-weight:500;padding:7px 14px;border-radius:999px;border:1px solid rgba(255,154,31,.7);color:#ffd9ad;transition:background .2s}
#usc .nav button:hover{background:rgba(255,154,31,.2)}
#usc .nav button.on{background:linear-gradient(135deg,var(--o1),var(--o3));color:var(--ink);border-color:transparent;font-weight:600}

/* hero */
#usc .hero{position:relative;text-align:center;padding:54px 0 150px;background:radial-gradient(ellipse 70% 75% at 10% 0,rgba(255,94,0,.18),transparent),radial-gradient(ellipse 60% 70% at 100% 0,rgba(255,154,31,.2),transparent),#fff}
#usc .herologo{width:130px;height:130px;border-radius:50%;border:4px solid var(--o2);background:#fff;object-fit:cover;display:block;margin:0 auto 18px;animation:uscGlow 3s ease-in-out infinite,uscFloat 4s ease-in-out infinite}
@keyframes uscFloat{0%,100%{transform:translateY(0)}50%{transform:translateY(-10px)}}
#usc .hero h1{font-size:clamp(2.6rem,11vw,5rem);margin:6px 0 12px}
#usc .lead{color:var(--mut);max-width:44ch;margin:0 auto 6px;font-size:1.15rem;font-weight:300}
#usc .hero .wrap>*{animation:uscUp .7s 2.7s both}
#usc .cta{position:relative;overflow:hidden;display:inline-flex;align-items:center;gap:14px;max-width:100%;margin:18px 8px 0;padding:14px 28px 14px 16px;border:0;border-radius:999px;background:linear-gradient(135deg,var(--o1),var(--o2) 60%,var(--o3));color:var(--ink);font-family:inherit;text-align:left;cursor:pointer;box-shadow:0 10px 26px rgba(255,94,0,.35);transition:transform .2s}
#usc .hero .cta{animation:uscUp .7s 2.9s both,uscCta 2.4s 3.7s ease-in-out infinite}
@keyframes uscCta{0%,100%{box-shadow:0 10px 26px rgba(255,94,0,.35)}50%{box-shadow:0 10px 42px rgba(255,94,0,.7)}}
#usc .cta:hover{transform:translateY(-3px)}
#usc .cta:after{content:"";position:absolute;top:0;left:-70%;width:50%;height:100%;background:linear-gradient(100deg,transparent,rgba(255,255,255,.55),transparent);transform:skewX(-20deg);animation:uscSweep 3.2s ease-in-out infinite}
@keyframes uscSweep{0%,55%{left:-70%}100%{left:130%}}
#usc .cta small{display:block;font-size:.8rem;letter-spacing:3px;text-transform:uppercase;font-weight:500}
#usc .cta strong{display:block;font-size:clamp(1rem,4.6vw,1.35rem);text-transform:uppercase;letter-spacing:1px;font-weight:700}
#usc .clogo{width:62px;height:62px;flex:none;object-fit:contain;border-radius:50%;background:#fff;padding:3px;border:2px solid var(--ink)}

/* basketball */
#usc .bwrap{position:absolute;left:50%;bottom:10px;width:64px;height:76px;margin-left:-32px;pointer-events:none;animation:uscUp .7s 3.2s both}
#usc .bball{position:absolute;left:0;bottom:12px;width:64px;height:64px;animation:uscBounce 1.2s infinite}
#usc .bball svg{display:block;width:100%;height:100%;animation:uscSpin 2.4s linear infinite}
#usc .bshadow{position:absolute;left:8px;bottom:2px;width:48px;height:10px;border-radius:50%;background:rgba(0,0,0,.25);animation:uscShadow 1.2s ease-in-out infinite}
@keyframes uscBounce{0%{transform:translateY(0);animation-timing-function:cubic-bezier(.2,.6,.4,1)}50%{transform:translateY(-56px);animation-timing-function:cubic-bezier(.6,0,.8,.4)}100%{transform:translateY(0)}}
@keyframes uscSpin{to{transform:rotate(360deg)}}
@keyframes uscShadow{0%,100%{transform:scale(1);opacity:.35}50%{transform:scale(.55);opacity:.12}}

/* sections + cards */
#usc .sec{padding:44px 0}
#usc .sec.soft{background:var(--soft)}
#usc .card{position:relative;border:1px solid rgba(255,94,0,.3);border-radius:18px;padding:30px 24px 26px;background:#fff;box-shadow:0 10px 28px rgba(0,0,0,.08);overflow:hidden;transition:transform .3s,box-shadow .3s}
#usc .card:hover{transform:translateY(-6px);box-shadow:0 18px 38px rgba(255,94,0,.22)}
#usc .card:before{content:"";position:absolute;left:0;right:0;top:0;height:6px;background:linear-gradient(90deg,var(--o1),var(--o3))}
#usc .card p,#usc .card li{font-weight:300;font-size:1.05rem}
#usc .card ul{margin:0;padding:0;list-style:none}
#usc .card li{position:relative;padding-left:24px;margin-bottom:8px}
#usc .card li:before{content:"";position:absolute;left:0;top:.62em;width:10px;height:10px;border-radius:3px;background:linear-gradient(135deg,var(--o1),var(--o3));transform:rotate(45deg)}
#usc .card.dk{background:var(--ink);border-color:var(--ink)}
#usc .card.dk h2,#usc .card.dk h3{color:#fff}
#usc .card.dk p,#usc .card.dk li{color:#d9d9d9}
#usc .two{display:grid;grid-template-columns:1fr;gap:18px;margin-top:18px}
#usc .stats{display:grid;grid-template-columns:repeat(2,1fr);gap:14px}
#usc .stat{text-align:center;padding:26px 10px 20px}
#usc .stat b{display:block;font-size:2.6rem;line-height:1;font-weight:700;background:linear-gradient(90deg,var(--o1),#ff8a00);-webkit-background-clip:text;background-clip:text;color:transparent;-webkit-text-fill-color:transparent}
#usc .stat span{display:block;margin-top:8px;font-size:.8rem;letter-spacing:1.5px;text-transform:uppercase;color:var(--mut)}
#usc .hg{display:grid;grid-template-columns:1fr;gap:14px;margin-top:18px}
#usc .hg .card{padding:26px 20px 20px}
#usc .hg h3{font-size:1.15rem;margin-bottom:6px}
#usc .hg p{font-size:.95rem;margin:0}

/* join form */
#usc .fg{margin-bottom:14px}
#usc .lab{display:block;font-size:.8rem;letter-spacing:1.5px;text-transform:uppercase;color:var(--ot);font-weight:500;margin-bottom:6px}
#usc .fg input{width:100%;height:50px;border:2px solid #f0d9c3;border-radius:12px;padding:0 14px;font-family:inherit;font-size:1rem;color:var(--ink);background:#fff;outline:none}
#usc .fg input:focus{border-color:var(--o1)}
#usc .note{margin:12px 0 0;color:var(--mut);font-size:.85rem;font-weight:300}

/* event page */
#usc .head{text-align:center;padding:10px 0 4px}
#usc .head h2{font-size:clamp(2rem,8vw,3.6rem)}
#usc .kmk{display:block;width:100%;max-width:260px;margin:18px auto 10px}
#usc .chips{display:flex;justify-content:center;gap:10px;flex-wrap:wrap;margin-top:14px}
#usc .chip{padding:8px 16px;border:1px solid rgba(255,94,0,.35);border-radius:999px;background:var(--soft);font-size:.9rem;color:var(--ink)}
#usc .btnrow{display:flex;gap:10px;flex-wrap:wrap;margin-top:6px}

/* contact (black) */
#usc .contact{background:radial-gradient(circle at 90% 0,rgba(255,94,0,.3),transparent 50%),var(--ink);border-top:5px solid transparent;border-image:linear-gradient(90deg,var(--o1),var(--o3)) 1;padding:50px 0 44px;color:#d9d9d9}
#usc .contact h2{color:#fff}
#usc .contact .mono{color:var(--o3)}
#usc .sub{color:#bdbdbd;font-weight:300;margin-bottom:6px}
#usc .grp{display:block;margin:22px 0 12px}
#usc .vgrid{display:grid;grid-template-columns:1fr;gap:14px}
#usc .vcard{display:flex;flex-direction:column;gap:14px;border:1px solid rgba(255,154,31,.5);border-radius:16px;padding:20px;background:#171717;transition:transform .3s,box-shadow .3s}
#usc .vcard:hover{transform:translateY(-6px);box-shadow:0 14px 30px rgba(255,154,31,.3)}
#usc .vtop{display:flex;align-items:center;gap:14px}
#usc .av{width:52px;height:52px;border-radius:50%;display:grid;place-items:center;flex:none;font-size:1.5rem;font-weight:700;color:var(--ink);background:linear-gradient(135deg,var(--o1),var(--o3))}
#usc .vcard strong{display:block;font-size:1.25rem;text-transform:uppercase;letter-spacing:1px;color:#fff;line-height:1.2}
#usc .vcard .num{color:#bdbdbd;font-weight:300}
#usc .mail{display:block;margin-top:22px;text-align:center;text-decoration:none;border:2px solid var(--o2);border-radius:16px;padding:18px;word-break:break-word}
#usc .mail small{display:block;color:var(--o3);letter-spacing:3px;text-transform:uppercase;font-size:.8rem}
#usc .mail strong{font-size:1.3rem;color:#fff;letter-spacing:1px}
#usc .foot{text-align:center;padding:16px 16px 76px;background:linear-gradient(90deg,var(--o1),var(--o3));color:var(--ink);font-size:.95rem;letter-spacing:1px;text-transform:uppercase;font-weight:500}
#usc .foot b{font-weight:700}

/* pop-up + bottom button */
#usc .pop{display:none;position:fixed;inset:0;z-index:9999;align-items:center;justify-content:center;padding:20px;background:rgba(0,0,0,.65)}
#usc #usc-pop:checked ~ .pop{display:flex}
#usc #usc-pop:checked ~ .fab{display:none}
#usc .pbg{position:absolute;inset:0;cursor:pointer}
#usc .pbox{position:relative;width:100%;max-width:440px;max-height:90vh;overflow:auto;text-align:center;background:#fff;border-radius:20px;border:3px solid var(--o2);padding:34px 24px 26px;box-shadow:0 20px 60px rgba(0,0,0,.5);animation:uscPop .5s cubic-bezier(.2,1.4,.4,1) both}
@keyframes uscPop{from{opacity:0;transform:scale(.8) translateY(20px)}to{opacity:1;transform:none}}
#usc .pbox:before{content:"";position:absolute;left:0;right:0;top:0;height:8px;background:linear-gradient(90deg,var(--o1),var(--o3))}
#usc .pbox h2{font-size:clamp(1.7rem,7vw,2.3rem);margin:8px 0 10px}
#usc .pbox p{color:var(--mut);font-weight:300;font-size:1.05rem}
#usc .plogo{display:block;width:130px;max-width:55%;height:auto;margin:0 auto 8px}
#usc .pclose{position:absolute;top:14px;right:12px;width:36px;height:36px;display:grid;place-items:center;border-radius:50%;background:var(--ink);color:#fff;font-size:1.3rem;line-height:1;cursor:pointer}
#usc .pclose:hover{background:var(--ot)}
#usc .fab{position:fixed;left:50%;bottom:16px;transform:translateX(-50%);z-index:9998;padding:12px 28px;border-radius:999px;background:linear-gradient(135deg,var(--o1),var(--o2) 60%,var(--o3));color:var(--ink);font-weight:700;text-transform:uppercase;letter-spacing:1px;font-size:.95rem;white-space:nowrap;max-width:calc(100% - 24px);cursor:pointer;box-shadow:0 8px 24px rgba(255,94,0,.5);animation:uscBob 2.4s ease-in-out infinite}
@keyframes uscBob{0%,100%{transform:translateX(-50%) translateY(0)}50%{transform:translateX(-50%) translateY(-6px)}}

/* plane with banner */
#usc .plane{position:fixed;left:0;top:12vh;width:min(86vw,360px);z-index:9997;pointer-events:none;transform:translateX(-105%);animation:uscPlane 22s linear 3.6s infinite backwards}
#usc .plane svg{display:block;width:100%;height:auto;overflow:visible;filter:drop-shadow(0 6px 6px rgba(0,0,0,.25));animation:uscBobY 2s ease-in-out infinite alternate}
#usc .plane .bn{transform-origin:250px 51px;animation:uscFlap .6s ease-in-out infinite alternate}
#usc .plane .prop{transform-origin:426px 54px;animation:uscProp .08s linear infinite alternate}
@keyframes uscPlane{0%{transform:translateX(-105%)}72%,100%{transform:translateX(calc(100vw + 5%))}}
@keyframes uscBobY{from{transform:translateY(-8px) rotate(-1deg)}to{transform:translateY(8px) rotate(1deg)}}
@keyframes uscFlap{from{transform:skewY(-4deg) scaleX(.97)}to{transform:skewY(4deg) scaleX(1)}}
@keyframes uscProp{from{transform:scaleY(1)}to{transform:scaleY(.25)}}

/* intro: sports blast, then page slides up */
#usc .intro{position:fixed;inset:0;z-index:10001;cursor:pointer;animation:uscOut .01s 3.4s forwards}
#usc .sl{position:absolute;inset:0;display:flex;flex-direction:column;align-items:center;justify-content:center;gap:10px;padding:20px;text-align:center;border-bottom-left-radius:50% 60px;border-bottom-right-radius:50% 60px}
#usc .s2{background:linear-gradient(180deg,var(--o3),var(--o1));animation:uscSlide .9s cubic-bezier(.77,0,.18,1) 2.45s forwards}
#usc .s1{background:radial-gradient(circle at 50% 40%,#2a1200,var(--ink) 70%);animation:uscSlide .9s cubic-bezier(.77,0,.18,1) 2.2s forwards}
#usc .il{width:110px;height:110px;border-radius:50%;border:3px solid var(--o2);background:#fff;object-fit:cover;z-index:2;animation:uscZoom .8s .2s cubic-bezier(.2,1.4,.4,1) both,uscGlow 2s 1s ease-in-out infinite}
#usc .s1 b{font-size:clamp(1.6rem,7vw,2.4rem);text-transform:uppercase;letter-spacing:4px;color:#fff;z-index:2;animation:uscUp .7s .6s both}
#usc .s1 b i{font-style:normal;color:var(--o2)}
#usc .s1 .mono{color:var(--o3);z-index:2;animation:uscUp .7s .9s both}
#usc .bar{width:min(60vw,240px);height:4px;border-radius:4px;background:rgba(255,255,255,.18);overflow:hidden;margin-top:14px;z-index:2}
#usc .bar i{display:block;height:100%;background:linear-gradient(90deg,var(--o1),var(--o3));transform-origin:left;animation:uscBar 1.7s .5s ease-in-out both}
#usc .sp{position:absolute;left:50%;top:50%;width:52px;height:52px;margin:-62px 0 0 -26px;font-size:40px;line-height:52px;text-align:center;opacity:0;animation:uscBlast 1.5s cubic-bezier(.15,.75,.25,1) both}
@keyframes uscBlast{0%{opacity:0;transform:translate(0,0) scale(.2)}15%{opacity:1;transform:translate(calc(var(--x)*.3),calc(var(--y)*.3)) scale(1.2)}75%{opacity:1}100%{opacity:0;transform:translate(var(--x),var(--y)) scale(.9) rotate(var(--r))}}
@keyframes uscSlide{to{transform:translateY(-100%)}}
@keyframes uscZoom{from{transform:scale(0);opacity:0}to{transform:scale(1);opacity:1}}
@keyframes uscBar{from{transform:scaleX(0)}to{transform:scaleX(1)}}
@keyframes uscOut{to{visibility:hidden}}

@media(min-width:760px){
#usc .two{grid-template-columns:1fr 1fr}
#usc .stats{grid-template-columns:repeat(4,1fr)}
#usc .hg{grid-template-columns:repeat(4,1fr)}
#usc .vgrid{grid-template-columns:repeat(3,1fr)}}
@media(prefers-reduced-motion:reduce){#usc *{animation:none!important;transition:none!important}#usc .intro,#usc .plane{display:none!important}}
</style>

<input class="pgr" type="checkbox" id="usc-pop">

<!-- INTRO -->
<div class="intro" aria-hidden="true">
  <div class="sl s2"></div>
  <div class="sl s1">
    <span class="sp" style="--x:-140px;--y:-190px;--r:-25deg;animation-delay:.5s">⚽</span>
    <span class="sp" style="--x:140px;--y:-190px;--r:25deg;animation-delay:.57s">🏀</span>
    <span class="sp" style="--x:-150px;--y:20px;--r:-30deg;animation-delay:.64s">🏐</span>
    <span class="sp" style="--x:150px;--y:20px;--r:30deg;animation-delay:.71s">🏸</span>
    <span class="sp" style="--x:-110px;--y:210px;--r:-20deg;animation-delay:.78s">🏆</span>
    <span class="sp" style="--x:110px;--y:210px;--r:20deg;animation-delay:.85s">🥊</span>
    <span class="sp" style="--x:0px;--y:-250px;--r:0deg;animation-delay:.92s">🏏</span>
    <span class="sp" style="--x:0px;--y:250px;--r:0deg;animation-delay:.99s">🎾</span>
    <img class="il" src="https://drive.google.com/thumbnail?id=1GicXTRQ8mtRmPd5RfqKAJ1D5TzzKirP0&amp;sz=w600" alt="" onerror="this.style.display='none'">
    <b>Unity <i>Sports</i> Crew</b>
    <span class="mono">Play · Support · Volunteer · Grow</span>
    <div class="bar"><i></i></div>
  </div>
</div>

<!-- TOP BAR -->
<div class="top" id="usc-top"><div class="wrap">
  <div class="brand"><img class="lg" src="https://drive.google.com/thumbnail?id=1GicXTRQ8mtRmPd5RfqKAJ1D5TzzKirP0&amp;sz=w600" alt="Unity Sports Crew logo" onerror="this.style.display='none'"><span>Unity <b>Sports</b> Crew</span></div>
  <div class="nav">
    <button data-p="home" class="on" onclick="uscGo('home')">Home</button>
    <button data-p="about" onclick="uscGo('about')">About</button>
    <button data-p="event" onclick="uscGo('event')">Upcoming events</button>
    <button data-p="contact" onclick="uscGo('contact')">Contact</button>
  </div>
</div></div>

<!-- ================= HOME ================= -->
<div class="page on" id="usc-home">
  <header class="hero"><div class="wrap">
    <img class="herologo" src="https://drive.google.com/thumbnail?id=1GicXTRQ8mtRmPd5RfqKAJ1D5TzzKirP0&amp;sz=w600" alt="Unity Sports Crew logo" onerror="this.style.display='none'">
    <span class="mono">Play · Support · Volunteer · Grow</span>
    <h1>More <span class="og">hands.</span><br>More service.</h1>
    <p class="lead">A community of sports volunteers who show up and keep every game running.</p>
    <button class="cta" onclick="uscGo('event')"><img class="clogo" src="https://drive.google.com/thumbnail?id=1leg9bQDXL5Q6bbyXZT565qaPT-eFWbcv&amp;sz=w600" alt="" onerror="this.style.display='none'"><span><small>Upcoming events</small><strong>Special Khel Mahakumbh 2026</strong></span></button>
    <button class="btn line" style="margin-top:18px" onclick="document.getElementById('usc-join').scrollIntoView({behavior:'smooth'})">Join our team</button>
  </div>
  <div class="bwrap" aria-hidden="true"><div class="bball"><svg viewBox="0 0 100 100"><circle cx="50" cy="50" r="46" fill="#ff7a1a" stroke="#0b0b0b" stroke-width="4"/><path d="M50 4V96M4 50H96M17 17C38 33 38 67 17 83M83 17C62 33 62 67 83 83" fill="none" stroke="#0b0b0b" stroke-width="4" stroke-linecap="round"/></svg></div><div class="bshadow"></div></div>
  </header>

  <div class="sec"><div class="wrap">
    <div class="stats">
      <div class="card stat"><b data-t="500">0</b><span>Total volunteers</span></div>
      <div class="card stat"><b data-t="25">0</b><span>Total events</span></div>
      <div class="card stat"><b data-t="1000">