<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="description" content="Unity Sports Crew - Play, Support, Volunteer, Grow">
<title>Unity Sports Crew</title>

<link href="https://fonts.googleapis.com/css2?family=Oswald:wght@300;400;500;600;700&display=swap" rel="stylesheet">

<style>
:root{
  --ink:#0b0b0b;
  --o1:#ff5e00;
  --o2:#ff9a1f;
  --o3:#ffc15a;
  --ot:#e85500;
  --txt:#3a3a3a;
  --mut:#5f5f5f;
  --soft:#fff3e8;
  --wa:#25d366;
}

*{box-sizing:border-box}

html{
  scroll-behavior:smooth;
}

body{
  margin:0;
  background:#fff;
  font-family:"Oswald","Arial Narrow",Impact,Arial,sans-serif;
}

#usc{
  font-size:17px;
  color:var(--txt);
  line-height:1.6;
  background:#fff;
  overflow:hidden;
  text-align:left;
  position:relative;
}

#usc h1,#usc h2,#usc h3{
  margin:0 0 12px;
  font-weight:700;
  text-transform:uppercase;
  letter-spacing:1px;
  line-height:1.1;
  color:var(--ink);
}

#usc h2{
  font-size:clamp(1.8rem,6vw,2.8rem);
}

#usc p{
  margin:0 0 14px;
}

#usc .wrap{
  max-width:1000px;
  margin:0 auto;
  padding:0 20px;
}

#usc .og{
  background:linear-gradient(90deg,var(--o1),#ffb000,var(--o1));
  background-size:200% 100%;
  -webkit-background-clip:text;
  background-clip:text;
  color:transparent;
  -webkit-text-fill-color:transparent;
  animation:shine 4s linear infinite;
}

@keyframes shine{
  to{background-position:200% 0}
}

#usc .mono{
  font-size:.85rem;
  letter-spacing:3px;
  text-transform:uppercase;
  color:var(--ot);
  font-weight:500;
}

@keyframes up{
  from{
    opacity:0;
    transform:translateY(18px);
  }
  to{
    opacity:1;
    transform:none;
  }
}

@keyframes glow{
  0%,100%{
    box-shadow:0 0 16px rgba(255,120,0,.35);
  }
  50%{
    box-shadow:0 0 42px rgba(255,120,0,.75);
  }
}

.pgr{
  position:absolute;
  opacity:0;
  width:1px;
  height:1px;
  pointer-events:none;
}

.page{
  display:none;
}

.page.on{
  display:block;
  animation:up .6s ease both;
}

/* BUTTONS */

.btn{
  display:inline-flex;
  align-items:center;
  justify-content:center;
  gap:8px;
  padding:13px 28px;
  border-radius:999px;
  border:2px solid transparent;
  background:linear-gradient(
    135deg,
    var(--o1),
    var(--o2) 60%,
    var(--o3)
  );
  color:var(--ink);
  font-family:inherit;
  font-weight:600;
  font-size:.95rem;
  letter-spacing:1px;
  text-transform:uppercase;
  text-decoration:none;
  cursor:pointer;
  transition:.2s;
}

.btn:hover{
  transform:translateY(-2px);
  box-shadow:0 8px 20px rgba(255,94,0,.35);
}

.btn.line{
  background:#fff;
  border-color:var(--o2);
}

.btn.wab{
  background:var(--wa);
  color:#04210f;
  animation:ring 2.6s ease-out infinite;
}

@keyframes ring{
  0%{
    box-shadow:0 0 0 0 rgba(37,211,102,.55);
  }
  70%,100%{
    box-shadow:0 0 0 14px rgba(37,211,102,0);
  }
}

.back{
  display:inline-block;
  margin:26px 0 8px;
  cursor:pointer;
  font-family:inherit;
  font-size:.95rem;
  text-transform:uppercase;
  letter-spacing:1px;
  font-weight:500;
  padding:8px 16px;
  border-radius:999px;
  border:2px solid var(--o2);
  background:#fff;
  color:var(--ink);
}

.back:hover{
  background:var(--soft);
}

/* TOP BAR */

.top{
  background:var(--ink);
  border-bottom:4px solid transparent;
  border-image:linear-gradient(
    90deg,
    var(--o1),
    var(--o3)
  ) 1;
}

.top .wrap{
  display:flex;
  align-items:center;
  justify-content:space-between;
  gap:10px;
  flex-wrap:wrap;
  padding-top:10px;
  padding-bottom:10px;
}

.brand{
  display:flex;
  align-items:center;
  gap:10px;
  font-size:1.15rem;
  font-weight:700;
  text-transform:uppercase;
  letter-spacing:1.5px;
  color:#fff;
}

.brand b{
  color:var(--o2);
}

.lg{
  width:44px;
  height:44px;
  border-radius:50%;
  border:2px solid var(--o2);
  background:#fff;
  object-fit:cover;
  transition:transform .5s;
}

.brand:hover .lg{
  transform:rotate(360deg);
}

.nav{
  display:flex;
  gap:8px;
  flex-wrap:wrap;
}

.nav button{
  cursor:pointer;
  font-family:inherit;
  background:transparent;
  font-size:.9rem;
  text-transform:uppercase;
  letter-spacing:1px;
  font-weight:500;
  padding:7px 14px;
  border-radius:999px;
  border:1px solid rgba(255,154,31,.7);
  color:#ffd9ad;
  transition:.2s;
}

.nav button:hover{
  background:rgba(255,154,31,.2);
}

.nav button.on{
  background:linear-gradient(
    135deg,
    var(--o1),
    var(--o3)
  );
  color:var(--ink);
  border-color:transparent;
  font-weight:600;
}

/* HERO */

.hero{
  position:relative;
  text-align:center;
  padding:54px 0 150px;
  background:
    radial-gradient(
      ellipse 70% 75% at 10% 0,
      rgba(255,94,0,.18),
      transparent
    ),
    radial-gradient(
      ellipse 60% 70% at 100% 0,
      rgba(255,154,31,.2),
      transparent
    ),
    #fff;
}

.herologo{
  width:130px;
  height:130px;
  border-radius:50%;
  border:4px solid var(--o2);
  background:#fff;
  object-fit:cover;
  display:block;
  margin:0 auto 18px;
  animation:
    glow 3s ease-in-out infinite,
    float 4s ease-in-out infinite;
}

@keyframes float{
  0%,100%{transform:translateY(0)}
  50%{transform:translateY(-10px)}
}

.hero h1{
  font-size:clamp(2.6rem,11vw,5rem);
  margin:6px 0 12px;
}

.lead{
  color:var(--mut);
  max-width:44ch;
  margin:0 auto 6px;
  font-size:1.15rem;
  font-weight:300;
}

.hero .wrap>*{
  animation:up .7s 2.7s both;
}

.cta{
  position:relative;
  overflow:hidden;
  display:inline-flex;
  align-items:center;
  gap:14px;
  max-width:100%;
  margin:18px 8px 0;
  padding:14px 28px 14px 16px;
  border:0;
  border-radius:999px;
  background:linear-gradient(
    135deg,
    var(--o1),
    var(--o2) 60%,
    var(--o3)
  );
  color:var(--ink);
  font-family:inherit;
  text-align:left;
  cursor:pointer;
  box-shadow:0 10px 26px rgba(255,94,0,.35);
  transition:transform .2s;
}

.cta:hover{
  transform:translateY(-3px);
}

.cta:after{
  content:"";
  position:absolute;
  top:0;
  left:-70%;
  width:50%;
  height:100%;
  background:linear-gradient(
    100deg,
    transparent,
    rgba(255,255,255,.55),
    transparent
  );
  transform:skewX(-20deg);
  animation:sweep 3.2s ease-in-out infinite;
}

@keyframes sweep{
  0%,55%{left:-70%}
  100%{left:130%}
}

.cta small{
  display:block;
  font-size:.8rem;
  letter-spacing:3px;
  text-transform:uppercase;
  font-weight:500;
}

.cta strong{
  display:block;
  font-size:clamp(1rem,4.6vw,1.35rem);
  text-transform:uppercase;
  letter-spacing:1px;
  font-weight:700;
}

.clogo{
  width:62px;
  height:62px;
  flex:none;
  object-fit:contain;
  border-radius:50%;
  background:#fff;
  padding:3px;
  border:2px solid var(--ink);
}

/* BASKETBALL */

.bwrap{
  position:absolute;
  left:50%;
  bottom:10px;
  width:64px;
  height:76px;
  margin-left:-32px;
  pointer-events:none;
}

.bball{
  position:absolute;
  left:0;
  bottom:12px;
  width:64px;
  height:64px;
  animation:bounce 1.2s infinite;
}

.bball svg{
  display:block;
  width:100%;
  height:100%;
  animation:spin 2.4s linear infinite;
}

.bshadow{
  position:absolute;
  left:8px;
  bottom:2px;
  width:48px;
  height:10px;
  border-radius:50%;
  background:rgba(0,0,0,.25);
  animation:shadow 1.2s ease-in-out infinite;
}

@keyframes bounce{
  0%{
    transform:translateY(0);
  }
  50%{
    transform:translateY(-56px);
  }
  100%{
    transform:translateY(0);
  }
}

@keyframes spin{
  to{transform:rotate(360deg)}
}

@keyframes shadow{
  0%,100%{
    transform:scale(1);
    opacity:.35;
  }
  50%{
    transform:scale(.55);
    opacity:.12;
  }
}

/* SECTIONS */

.sec{
  padding:44px 0;
}

.sec.soft{
  background:var(--soft);
}

.card{
  position:relative;
  border:1px solid rgba(255,94,0,.3);
  border-radius:18px;
  padding:30px 24px 26px;
  background:#fff;
  box-shadow:0 10px 28px rgba(0,0,0,.08);
  overflow:hidden;
  transition:.3s;
}

.card:hover{
  transform:translateY(-6px);
  box-shadow:0 18px 38px rgba(255,94,0,.22);
}

.card:before{
  content:"";
  position:absolute;
  left:0;
  right:0;
  top:0;
  height:6px;
  background:linear-gradient(
    90deg,
    var(--o1),
    var(--o3)
  );
}

.card p,
.card li{
  font-weight:300;
  font-size:1.05rem;
}

.card ul{
  margin:0;
  padding:0;
  list-style:none;
}

.card li{
  position:relative;
  padding-left:24px;
  margin-bottom:8px;
}

.card li:before{
  content:"";
  position:absolute;
  left:0;
  top:.62em;
  width:10px;
  height:10px;
  border-radius:3px;
  background:linear-gradient(
    135deg,
    var(--o1),
    var(--o3)
  );
  transform:rotate(45deg);
}

.card.dk{
  background:var(--ink);
  border-color:var(--ink);
}

.card.dk h2,
.card.dk h3{
  color:#fff;
}

.card.dk p,
.card.dk li{
  color:#d9d9d9;
}

.two{
  display:grid;
  grid-template-columns:1fr;
  gap:18px;
  margin-top:18px;
}

.stats{
  display:grid;
  grid-template-columns:repeat(2,1fr);
  gap:14px;
}

.stat{
  text-align:center;
  padding:26px 10px 20px;
}

.stat b{
  display:block;
  font-size:2.6rem;
  line-height:1;
  font-weight:700;
  background:linear-gradient(
    90deg,
    var(--o1),
    #ff8a00
  );
  -webkit-background-clip:text;
  background-clip:text;
  color:transparent;
  -webkit-text-fill-color:transparent;
}

.stat span{
  display:block;
  margin-top:8px;
  font-size:.8rem;
  letter-spacing:1.5px;
  text-transform:uppercase;
  color:var(--mut);
}

.hg{
  display:grid;
  grid-template-columns:1fr;
  gap:14px;
  margin-top:18px;
}

.hg .card{
  padding:26px 20px 20px;
}

.hg h3{
  font-size:1.15rem;
  margin-bottom:6px;
}

.hg p{
  font-size:.95rem;
  margin:0;
}

/* FORM */

.fg{
  margin-bottom:14px;
}

.lab{
  display:block;
  font-size:.8rem;
  letter-spacing:1.5px;
  text-transform:uppercase;
  color:var(--ot);
  font-weight:500;
  margin-bottom:6px;
}

.fg input{
  width:100%;
  height:50px;
  border:2px solid #f0d9c3;
  border-radius:12px;
  padding:0 14px;
  font-family:inherit;
  font-size:1rem;
  color:var(--ink);
  background:#fff;
  outline:none;
}

.fg input:focus{
  border-color:var(--o1);
}

.note{
  margin:12px 0 0;
  color:var(--mut);
  font-size:.85rem;
  font-weight:300;
}

/* EVENT */

.head{
  text-align:center;
  padding:10px 0 4px;
}

.head h2{
  font-size:clamp(2rem,8vw,3.6rem);
}

.kmk{
  display:block;
  width:100%;
  max-width:260px;
  margin:18px auto 10px;
}

.chips{
  display:flex;
  justify-content:center;
  gap:10px;
  flex-wrap:wrap;
  margin-top:14px;
}

.chip{
  padding:8px 16px;
  border:1px solid rgba(255,94,0,.35);
  border-radius:999px;
  background:var(--soft);
  font-size:.9rem;
  color:var(--ink);
}

.btnrow{
  display:flex;
  gap:10px;
  flex-wrap:wrap;
  margin-top:6px;
}

/* CONTACT */

.contact{
  background:
    radial-gradient(
      circle at 90% 0,
      rgba(255,94,0,.3),
      transparent 50%
    ),
    var(--ink);
  border-top:5px solid transparent;
  border-image:linear-gradient(
    90deg,
    var(--o1),
    var(--o3)
  ) 1;
  padding:50px 0 44px;
  color:#d9d9d9;
}

.contact h2{
  color:#fff;
}

.contact .mono{
  color:var(--o3);
}

.sub{
  color:#bdbdbd;
  font-weight:300;
  margin-bottom:6px;
}

.grp{
  display:block;
  margin:22px 0 12px;
}

.vgrid{
  display:grid;
  grid-template-columns:1fr;
  gap:14px;
}

.vcard{
  display:flex;
  flex-direction:column;
  gap:14px;
  border:1px solid rgba(255,154,31,.5);
  border-radius:16px;
  padding:20px;
  background:#171717;
  transition:.3s;
}

.vcard:hover{
  transform:translateY(-6px);
  box-shadow:0 14px 30px rgba(255,154,31,.3);
}

.vtop{
  display:flex;
  align-items:center;
  gap:14px;
}

.av{
  width:52px;
  height:52px;
  border-radius:50%;
  display:grid;
  place-items:center;
  flex:none;
  font-size:1.5rem;
  font-weight:700;
  color:var(--ink);
  background:linear-gradient(
    135deg,
    var(--o1),
    var(--o3)
  );
}

.vcard strong{
  display:block;
  font-size:1.25rem;
  text-transform:uppercase;
  letter-spacing:1px;
  color:#fff;
  line-height:1.2;
}

.vcard .num{
  color:#bdbdbd;
  font-weight:300;
  display:block;
}

.mail{
  display:block;
  margin-top:22px;
  text-align:center;
  text-decoration:none;
  border:2px solid var(--o2);
  border-radius:16px;
  padding:18px;
  word-break:break-word;
}

.mail small{
  display:block;
  color:var(--o3);
  letter-spacing:3px;
  text-transform:uppercase;
  font-size:.8rem;
}

.mail strong{
  font-size:1.3rem;
  color:#fff;
  letter-spacing:1px;
}

.foot{
  text-align:center;
  padding:16px 16px 76px;
  background:linear-gradient(
    90deg,
    var(--o1),
    var(--o3)
  );
  color:var(--ink);
  font-size:.95rem;
  letter-spacing:1px;
  text-transform:uppercase;
  font-weight:500;
}

/* POPUP */

.pop{
  display:none;
  position:fixed;
  inset:0;
  z-index:9999;
  align-items:center;
  justify-content:center;
  padding:20px;
  background:rgba(0,0,0,.65);
}

#usc-pop:checked ~ .pop{
  display:flex;
}

#usc-pop:checked ~ .fab{
  display:none;
}

.pbg{
  position:absolute;
  inset:0;
  cursor:pointer;
}

.pbox{
  position:relative;
  width:100%;
  max-width:440px;
  max-height:90vh;
  overflow:auto;
  text-align:center;
  background:#fff;
  border-radius:20px;
  border:3px solid var(--o2);
  padding:34px 24px 26px;
  box-shadow:0 20px 60px rgba(0,0,0,.5);
  animation:pop .5s cubic-bezier(.2,1.4,.4,1) both;
}

@keyframes pop{
  from{
    opacity:0;
    transform:scale(.8) translateY(20px);
  }
  to{
    opacity:1;
    transform:none;
  }
}

.pbox:before{
  content:"";
  position:absolute;
  left:0;
  right:0;
  top:0;
  height:8px;
  background:linear-gradient(
    90deg,
    var(--o1),
    var(--o3)
  );
}

.pbox h2{
  font-size:clamp(1.7rem,7vw,2.3rem);
  margin:8px 0 10px;
}

.pbox p{
  color:var(--mut);
  font-weight:300;
  font-size:1.05rem;
}

.plogo{
  display:block;
  width:130px;
  max-width:55%;
  height:auto;
  margin:0 auto 8px;
}

.pclose{
  position:absolute;
  top:14px;
  right:12px;
  width:36px;
  height:36px;
  display:grid;
  place-items:center;
  border-radius:50%;
  background:var(--ink);
  color:#fff;
  font-size:1.3rem;
  line-height:1;
  cursor:pointer;
}

/* BOTTOM BUTTON */

.fab{
  position:fixed;
  left:50%;
  bottom:16px;
  transform:translateX(-50%);
  z-index:9998;
  padding:12px 28px;
  border-radius:999px;
  background:linear-gradient(
    135deg,
    var(--o1),
    var(--o2) 60%,
    var(--o3)
  );
  color:var(--ink);
  font-weight:700;
  text-transform:uppercase;
  letter-spacing:1px;
  font-size:.95rem;
  white-space:nowrap;
  max-width:calc(100% - 24px);
  cursor:pointer;
  box-shadow:0 8px 24px rgba(255,94,0,.5);
  animation:bob 2.4s ease-in-out infinite;
}

@keyframes bob{
  0%,100%{
    transform:translateX(-50%) translateY(0);
  }
  50%{
    transform:translateX(-50%) translateY(-6px);
  }
}

/* FLYING PLANE */

.plane{
  position:fixed;
  left:0;
  top:12vh;
  width:min(86vw,360px);
  z-index:9997;
  pointer-events:none;
  transform:translateX(-105%);
  animation:plane 22s linear 3.6s infinite backwards;
}

.plane svg{
  display:block;
  width:100%;
  height:auto;
  overflow:visible;
  filter:drop-shadow(0 6px 6px rgba(0,0,0,.25));
  animation:planeBob 2s ease-in-out infinite alternate;
}

.plane .bn{
  transform-origin:250px 51px;
  animation:flap .6s ease-in-out infinite alternate;
}

.plane .prop{
  transform-origin:426px 54px;
  animation:prop .08s linear infinite alternate;
}

@keyframes plane{
  0%{
    transform:translateX(-105%);
  }
  72%,100%{
    transform:translateX(calc(100vw + 5%));
  }
}

@keyframes planeBob{
  from{
    transform:translateY(-8px) rotate(-1deg);
  }
  to{
    transform:translateY(8px) rotate(1deg);
  }
}

@keyframes flap{
  from{
    transform:skewY(-4deg) scaleX(.97);
  }
  to{
    transform:skewY(4deg) scaleX(1);
  }
}

@keyframes prop{
  from{transform:scaleY(1)}
  to{transform:scaleY(.25)}
}

/* INTRO */

.intro{
  position:fixed;
  inset:0;
  z-index:10001;
  cursor:pointer;
  animation:out .01s 3.4s forwards;
}

.sl{
  position:absolute;
  inset:0;
  display:flex;
  flex-direction:column;
  align-items:center;
  justify-content:center;
  gap:10px;
  padding:20px;
  text-align:center;
  border-bottom-left-radius:50% 60px;
  border-bottom-right-radius:50% 60px;
}

.s2{
  background:linear-gradient(
    180deg,
    var(--o3),
    var(--o1)
  );
  animation:slide .9s cubic-bezier(.77,0,.18,1) 2.45s forwards;
}

.s1{
  background:radial-gradient(
    circle at 50% 40%,
    #2a1200,
    var(--ink) 70%
  );
  animation:slide .9s cubic-bezier(.77,0,.18,1) 2.2s forwards;
}

.il{
  width:110px;
  height:110px;
  border-radius:50%;
  border:3px solid var(--o2);
  background:#fff;
  object-fit:cover;
  z-index:2;
  animation:
    zoom .8s .2s cubic-bezier(.2,1.4,.4,1) both,
    glow 2s 1s ease-in-out infinite;
}

.s1 b{
  font-size:clamp(1.6rem,7vw,2.4rem);
  text-transform:uppercase;
  letter-spacing:4px;
  color:#fff;
  z-index:2;
  animation:up .7s .6s both;
}

.s1 b i{
  font-style:normal;
  color:var(--o2);
}

.s1 .mono{
  color:var(--o3);
  z-index:2;
  animation:up .7s .9s both;
}

.bar{
  width:min(60vw,240px);
  height:4px;
  border-radius:4px;
  background:rgba(255,255,255,.18);
  overflow:hidden;
  margin-top:14px;
  z-index:2;
}

.bar i{
  display:block;
  height:100%;
  background:linear-gradient(
    90deg,
    var(--o1),
    var(--o3)
  );
  transform-origin:left;
  animation:bar 1.7s .5s ease-in-out both;
}

.sp{
  position:absolute;
  left:50%;
  top:50%;
  width:52px;
  height:52px;
  margin:-62px 0 0 -26px;
  font-size:40px;
  line-height:52px;
  text-align:center;
  opacity:0;
  animation:blast 1.5s cubic-bezier(.15,.75,.25,1) both;
}

@keyframes blast{
  0%{
    opacity:0;
    transform:translate(0,0) scale(.2);
  }
  15%{
    opacity:1;
    transform:
      translate(
        calc(var(--x)*.3),
        calc(var(--y)*.3)
      )
      scale(1.2);
  }
  75%{
    opacity:1;
  }
  100%{
    opacity:0;
    transform:
      translate(var(--x),var(--y))
      scale(.9)
      rotate(var(--r));
  }
}

@keyframes slide{
  to{
    transform:translateY(-100%);
  }
}

@keyframes zoom{
  from{
    transform:scale(0);
    opacity:0;
  }
  to{
    transform:scale(1);
    opacity:1;
  }
}

@keyframes bar{
  from{
    transform:scaleX(0);
  }
  to{
    transform:scaleX(1);
  }
}

@keyframes out{
  to{
    visibility:hidden;
  }
}

/* MOBILE */

@media(min-width:760px){

  .two{
    grid-template-columns:1fr 1fr;
  }

  .stats{
    grid-template-columns:repeat(4,1fr);
  }

  .hg{
    grid-template-columns:repeat(4,1fr);
  }

  .vgrid{
    grid-template-columns:repeat(3,1fr);
  }

}

@media(max-width:600px){

  .top .wrap{
    justify-content:center;
  }

  .brand{
    width:100%;
    justify-content:center;
  }

  .nav{
    justify-content:center;
  }

  .nav button{
    font-size:.75rem;
    padding:6px 10px;
  }

  .cta{
    width:calc(100% - 16px);
    justify-content:flex-start;
  }

  .fab{
    font-size:.78rem;
    padding:11px 18px;
  }

}

@media(prefers-reduced-motion:reduce){

  #usc *{
    animation:none!important;
    transition:none!important;
  }

  .intro,
  .plane{
    display:none!important;
  }

}
</style>
</head>

<body>

<div id="usc">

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

    <img
      class="il"
      src="https://drive.google.com/thumbnail?i