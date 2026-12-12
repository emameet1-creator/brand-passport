<!DOCTYPE html>
<html lang="sk">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Brand Passport</title>
<meta name="claude:search" content="Brand Passport je hra o medzinárodnom marketingu: hráč vyberie slovenský produkt a trh (Japonsko alebo USA) a v siedmich kolách a jednej kríze prispôsobuje značku zahraničnému trhu. Na konci dostane vízum s pečiatkou, index adaptácie značky, strategický profil a odporúčanie. Vyzerá ako cestovný pas so zlatou obálkou, ochranným vzorom a strojovo čitateľným riadkom. Obsahuje aj režim skupinového vyhodnotenia s rebríčkom.">
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Unbounded:wght@500;700;800&family=Inter:wght@400;500;600;700&family=Space+Mono:wght@400;700&display=swap">
<style>
/* VOICE: a bright, playful travel app; friendly, quick, confident.
   IDEA: the game is a passport. Cover, visa pages with security guilloche, ID photos, stamps, machine-readable zone.
   PICTURE: the product pack as a passport photo / on a stage, changing with each decision; the final visa page with a stamp.
   COLOUR and TYPE: Slovak passport burgundy #8C1D2E with gold foil #FFD23F, on light app surfaces; market accent crimson (Tokyo) or blue (New York). Unbounded display, Inter text, Space Mono for the MRZ only.
   LAYOUT: one centred column (max 560px), one decision per screen; the presenter board widens to 1040px. */
:root{color-scheme:light dark;--bg:light-dark(#F3F4FA,#0F1222);--paper:light-dark(#FFFFFF,#1A1E33);--ink:light-dark(#16162E,#F1F2F8);--soft:light-dark(#5D6079,#AEB2C8);--line:light-dark(#E3E5EF,#2C3150);--navy:#0B4EA2;--gold:#F2B705;--gold2:#FFD23F;--brand:#E8213A;--mint:#F2B705;--acc:#E8213A;--acc-ink:#fff;--good:light-dark(#0E9F6E,#5BE0AE);--bad:light-dark(#D7263D,#FF8A98);--guil:light-dark(rgba(140,29,46,.05),rgba(255,210,63,.05));--shadow:0 1px 2px rgba(22,22,46,.05),0 12px 30px -16px rgba(22,22,46,.22)}
:root[data-theme=light]{color-scheme:light}:root[data-theme=dark]{color-scheme:dark}
body.us{--acc:#2F6BFF}
*{box-sizing:border-box;min-width:0}
body{margin:0;background:var(--bg);color:var(--ink);font:16px/1.55 Inter,system-ui,sans-serif;overflow-x:clip;min-height:100vh}
h1,h2,h3{font-family:Unbounded,Inter,sans-serif;margin:0;line-height:1.08;text-wrap:balance;font-weight:700;letter-spacing:-.01em}
button{font:inherit;color:inherit}
@media (prefers-reduced-motion:reduce){*,*::before,*::after{animation:none!important;transition:none!important}}

.wrap{max-width:560px;margin:0 auto;padding:18px 16px 56px}
.wide{max-width:1040px}
.bar-top{display:flex;align-items:center;justify-content:space-between;gap:12px;margin-bottom:18px;font-size:13px;color:var(--soft)}
.mark{display:flex;align-items:center;gap:9px;font-family:Unbounded,sans-serif;font-weight:700;font-size:14px;color:var(--ink)}
.mark svg{width:28px;height:28px;color:var(--brand)}
.link{background:none;border:0;color:var(--soft);text-decoration:underline;text-underline-offset:3px;cursor:pointer;padding:10px 0;min-height:44px;font-size:14px}
.btn{display:block;width:100%;min-height:58px;border-radius:18px;border:1px solid var(--line);background:var(--paper);padding:15px 16px;text-align:left;cursor:pointer;box-shadow:var(--shadow);transition:border-color .15s,transform .15s}
.btn:hover{border-color:var(--acc);transform:translateY(-1px)}
.btn:active{transform:translateY(1px)}
.btn:focus-visible,.link:focus-visible,input:focus-visible,summary:focus-visible{outline:3px solid var(--navy);outline-offset:2px}
.btn.primary{background:var(--acc);border-color:var(--acc);color:var(--acc-ink);text-align:center;font-weight:700;letter-spacing:.01em;box-shadow:0 14px 28px -14px var(--acc)}
.btn.ghost{background:transparent;box-shadow:none;text-align:center}
.label{font-size:13px;color:var(--soft);margin:0 0 8px;font-weight:600}
.fine{font-size:12.5px;color:var(--soft);margin:14px 0 0}
.mrz{font-family:"Space Mono",monospace;font-size:11.5px;letter-spacing:.14em;line-height:1.55;white-space:nowrap;overflow:hidden;color:#FFD23F;opacity:.85}
.mrz.dark{color:var(--soft);opacity:1;border-top:1px dashed var(--line);padding-top:10px;margin-top:16px}

/* cover */
.cover{position:relative;overflow:hidden;border-radius:14px 32px 32px 14px;background:linear-gradient(165deg,#B8243F 0%,#961B34 100%);color:#fff;padding:30px 26px 40px 40px;box-shadow:0 26px 50px -26px rgba(150,27,52,.65),inset 12px 0 0 rgba(0,0,0,.10);display:grid;gap:14px;min-height:min(560px,76vh);align-content:space-between;animation:rise .6s ease}
.cover::before{content:"";position:absolute;inset:0;background:repeating-radial-gradient(circle at 50% 34%,transparent 0 13px,rgba(255,210,63,.07) 13px 14px);-webkit-mask:radial-gradient(circle at 50% 34%,#000 0 120px,transparent 230px);mask:radial-gradient(circle at 50% 34%,#000 0 120px,transparent 230px);pointer-events:none}
.cover>*{position:relative}
.cover-top{margin:0;font-size:13px;font-weight:600;color:#FFD23F}
.emblem{width:112px;height:112px;color:#FFD23F;filter:none;opacity:.95;justify-self:center;margin:6px 0}
.cover-title{font-size:clamp(42px,12vw,62px);font-weight:800;line-height:.95;text-align:center;color:#FFD23F;text-shadow:0 4px 0 rgba(120,0,15,.22)}
.cover-sub{margin:0;text-align:center;color:#FFF6D6;opacity:.95;max-width:28ch;justify-self:center}
.chip-ico{width:42px;height:28px;color:#FFD23F;justify-self:center}
@keyframes rise{from{opacity:0;transform:translateY(14px) rotate(-.6deg)}}
.modes{display:grid;gap:10px;margin-top:22px}
.mode{display:grid;grid-template-columns:auto 1fr auto;gap:14px;align-items:center}
.mode .ico{width:48px;height:48px;border-radius:14px;display:grid;place-items:center;background:var(--brand);color:#fff}
.mode.g .ico{background:#2F6BFF}
.mode .ico svg{width:22px;height:22px}
.mode b{display:block;font-size:16px}
.mode small{color:var(--soft);font-size:13.5px}
.mode .arr{width:18px;height:18px;color:var(--soft)}

/* passport page */
.page{position:relative;background:var(--paper);border:1px solid var(--line);border-radius:22px;padding:20px 20px 16px;box-shadow:var(--shadow);overflow:hidden;animation:rise .45s ease}
.page::before{content:"";position:absolute;inset:0;background:repeating-radial-gradient(circle at 110% -10%,transparent 0 13px,var(--guil) 13px 14px),repeating-linear-gradient(115deg,transparent 0 22px,var(--guil) 22px 23px);pointer-events:none}
.page>*{position:relative}
.page-head{display:flex;justify-content:space-between;font-size:11.5px;letter-spacing:.14em;text-transform:uppercase;color:var(--soft);border-bottom:1px solid var(--line);padding-bottom:10px;margin-bottom:16px}
.page-head b{color:var(--acc);font-weight:700}
.page h2{font-size:clamp(24px,6.4vw,30px)}
.lead{color:var(--soft);margin:8px 0 0}

/* id cards (products) */
.ids{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:12px;margin-top:16px}
.idcard{padding:12px;display:grid;gap:10px;background:var(--paper)}
.photo{border-radius:12px;background:linear-gradient(180deg,light-dark(#E9EEF4,#1A2546),light-dark(#F6F4EE,#141E39));border:1px solid var(--line);display:grid;place-items:center;aspect-ratio:4/5;overflow:hidden;position:relative}
.photo svg{width:88%;height:auto}
.photo::after{content:"";position:absolute;inset:6px;border:1px dashed var(--line);border-radius:8px;pointer-events:none}
.idf{display:grid;grid-template-columns:auto 1fr;gap:2px 8px;font-size:12.5px;align-items:baseline}
.idf small{color:var(--soft);font-size:10.5px;text-transform:uppercase;letter-spacing:.1em}
.idf b{font-family:Unbounded,sans-serif;font-size:15px;grid-column:1/-1;margin-bottom:4px}

/* visas (markets) */
.visas{display:grid;gap:12px;margin-top:16px}
.visa{position:relative;overflow:hidden;padding:0;display:grid;grid-template-columns:1fr 128px;min-height:150px}
.visa .vt{padding:18px;display:grid;gap:6px;align-content:center}
.visa b{font-family:Unbounded,sans-serif;font-size:24px}
.visa .pill{justify-self:start;font-size:12px;border-radius:99px;padding:3px 10px;font-weight:600}
.visa.jp .pill{background:rgba(200,16,46,.10);color:#B0142B}.visa.us .pill{background:rgba(47,107,255,.12);color:#1F4FD1}
.visa .scene{height:100%;display:grid;place-items:end center}
.visa.jp .scene{background:linear-gradient(180deg,#FFF0F0,#FFC9CB)}.visa.us .scene{background:linear-gradient(180deg,#E6EEFF,#B3C9FF)}
.visa .scene svg{width:128px;height:150px}
.visa.jp:hover{border-color:#E8213A}.visa.us:hover{border-color:#2F6BFF}

/* brief */
.fields{display:grid;gap:12px;margin:16px 0 0}
.fields div{display:grid;gap:2px;padding-bottom:12px;border-bottom:1px solid var(--line)}
.fields small{font-size:11px;letter-spacing:.12em;text-transform:uppercase;color:var(--soft)}
.note{font-size:13px;color:var(--soft);border-left:3px solid var(--gold2);padding-left:10px;margin:14px 0 0}

/* game */
.game{display:grid;gap:14px}
.stamps{display:flex;gap:6px;justify-content:space-between}
.st{flex:1;aspect-ratio:1;max-width:40px;border-radius:50%;border:1.5px dashed var(--line);display:grid;place-items:center;font-size:11px;font-weight:700;color:var(--soft);font-family:Unbounded,sans-serif}
.st.now{border-style:solid;border-color:var(--acc);color:var(--acc)}
.st.done{border:none;background:var(--acc);color:var(--acc-ink);transform:rotate(-8deg)}
.st.done.bad{background:var(--soft)}
.stage{position:relative;border-radius:26px;overflow:hidden;border:1px solid var(--line);background:radial-gradient(70% 60% at 50% 38%,color-mix(in oklab,var(--acc) 16%,var(--paper)),var(--paper) 72%);box-shadow:var(--shadow);display:grid;justify-items:center;padding:16px 10px 10px}
.stage::before{content:"";position:absolute;left:0;right:0;bottom:0;height:34%;background:linear-gradient(180deg,transparent,color-mix(in oklab,var(--ink) 5%,transparent))}
.stage svg{position:relative;width:min(230px,60vw);height:auto;animation:pop .45s ease}
.chips{position:relative;display:flex;flex-wrap:wrap;gap:6px;justify-content:center;padding:6px}
.chip{font-size:12px;border-radius:99px;padding:3px 10px;background:var(--paper);border:1px solid var(--line);color:var(--soft)}
.trust{display:grid;grid-template-columns:auto 1fr auto;gap:12px;align-items:center;font-size:13px;color:var(--soft)}
.trust .tb{height:8px;border-radius:99px;background:var(--line);overflow:hidden}
.trust .tb i{display:block;height:100%;border-radius:99px;background:linear-gradient(90deg,#FFD23F,var(--acc));transition:width .6s cubic-bezier(.2,.8,.2,1)}
.trust b{font-family:Unbounded,sans-serif;color:var(--ink);font-size:15px}
.q{padding:4px 2px}
.q .label{color:var(--acc)}
.q h2{font-size:clamp(22px,5.8vw,27px)}
.q p{margin:8px 0 0;color:var(--soft);font-size:14.5px}
.opts{display:grid;gap:10px}
.opt{display:grid;grid-template-columns:auto 1fr;gap:14px;align-items:center}
.opt .k{width:34px;height:34px;border-radius:50%;border:1.5px solid var(--acc);color:var(--acc);display:grid;place-items:center;font-family:Unbounded,sans-serif;font-size:13px;font-weight:700;transition:background .15s,color .15s}
.opt:hover .k{background:var(--acc);color:var(--acc-ink)}
.fb{border-radius:20px;padding:18px;background:var(--paper);border:1px solid var(--line);display:grid;gap:8px;box-shadow:var(--shadow);animation:pop .35s ease;position:relative;overflow:hidden}
.fb .v{font-family:Unbounded,sans-serif;font-weight:700;font-size:17px}
.fb.good .v{color:var(--good)}.fb.bad .v{color:var(--bad)}
.fb .th{font-size:12.5px;color:var(--soft);border-top:1px dashed var(--line);padding-top:8px}
.fb .mini{position:absolute;right:-8px;top:-8px;width:74px;height:74px;border-radius:50%;border:2px solid currentColor;display:grid;place-items:center;font-family:Unbounded,sans-serif;font-weight:800;font-size:20px;transform:rotate(-14deg);opacity:.18}
.fb.good .mini{color:var(--good)}.fb.bad .mini{color:var(--bad)}.fb.mid .mini{color:var(--gold)}
@keyframes pop{from{opacity:0;transform:translateY(8px) scale(.985)}}
.crisis{border-radius:22px;padding:20px;color:#fff;background:repeating-linear-gradient(135deg,rgba(255,255,255,.07) 0 12px,transparent 12px 24px),var(--acc);display:grid;gap:8px;box-shadow:0 18px 34px -18px var(--acc)}
.crisis small{font-size:12px;letter-spacing:.14em;text-transform:uppercase;opacity:.9}
.crisis .tm{font-family:Unbounded,sans-serif;font-size:52px;font-weight:800;line-height:1}
.crisis b{font-size:18px;line-height:1.35}

/* result */
.result{display:grid;gap:14px}
.visa-page{padding-bottom:14px}
.vbody{display:grid;grid-template-columns:132px 1fr;gap:16px;align-items:start}
.vbody .photo{aspect-ratio:3/4}
.vf{display:grid;gap:8px;margin:0}
.vf div{display:grid}
.vf dt{font-size:10.5px;letter-spacing:.12em;text-transform:uppercase;color:var(--soft)}
.vf dd{margin:0;font-weight:600}
.vf .idx{font-family:Unbounded,sans-serif;font-size:30px;font-weight:800;color:var(--acc);line-height:1.1}
.vstamp{position:absolute;right:14px;top:58px;width:132px;height:132px;border-radius:50%;border:3px double currentColor;color:var(--acc);display:grid;place-items:center;text-align:center;font-family:Unbounded,sans-serif;font-size:10.5px;letter-spacing:.06em;line-height:1.25;padding:14px;transform:rotate(-12deg);animation:stamp .55s cubic-bezier(.2,1.4,.4,1) .25s both;mix-blend-mode:multiply;opacity:.92;background:radial-gradient(circle,transparent 58%,color-mix(in oklab,currentColor 7%,transparent) 59%)}
.vstamp b{display:block;font-size:15px;font-weight:800;margin:3px 0}
.vstamp.mid{color:#A88424}.vstamp.low{color:var(--soft)}
@media (prefers-color-scheme:dark){.vstamp{mix-blend-mode:normal}}
@keyframes stamp{from{opacity:0;transform:rotate(-12deg) scale(1.8)}}
@media(max-width:480px){.vbody{grid-template-columns:104px 1fr}.vstamp{position:relative;right:auto;top:auto;margin:10px 6px 0 auto;width:116px;height:116px;font-size:9.5px}.vstamp b{font-size:13px}}
.card{background:var(--paper);border:1px solid var(--line);border-radius:22px;padding:20px;box-shadow:var(--shadow)}
.card h3{font-size:20px}
.compare{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:12px;margin-top:12px}
.compare figure{margin:0;display:grid;gap:6px;text-align:center;font-size:13px;color:var(--soft)}
.compare .after .photo{border:2px solid var(--acc)}
.compare .after figcaption{color:var(--ink);font-weight:700}
.prof{display:grid;grid-template-columns:auto 1fr;gap:16px;align-items:center}
.ring{width:104px;height:104px;border-radius:50%;display:grid;place-items:center;background:conic-gradient(var(--acc) calc(var(--v)*1%),var(--line) 0)}
.ring span{width:82px;height:82px;border-radius:50%;background:var(--paper);display:grid;place-items:center;font-family:Unbounded,sans-serif;font-size:26px;font-weight:800}
.dims{display:grid;gap:11px;margin-top:12px}
.dim .dr{display:flex;justify-content:space-between;font-size:14px;margin-bottom:4px}
.dim .tb{height:8px;border-radius:99px;background:var(--line);overflow:hidden}
.dim .tb i{display:block;height:100%;background:var(--acc);border-radius:99px}
.codebox{font-family:"Space Mono",monospace;font-weight:700;font-size:28px;letter-spacing:.12em;text-align:center;padding:14px;border-radius:16px;background:var(--acc);color:#fff;white-space:nowrap}
.review{list-style:none;margin:12px 0 0;padding:0;display:grid;gap:8px}
.review li{display:grid;grid-template-columns:auto 1fr;gap:10px;font-size:14px;border-top:1px solid var(--line);padding-top:8px}
.tag{font-size:12px;font-weight:700;border-radius:8px;padding:2px 8px;height:fit-content;white-space:nowrap;background:var(--line)}
.tag.G{background:var(--good);color:var(--paper)}
.ask{text-align:center;background:linear-gradient(180deg,#8C1D2E 0 10px,#FFD23F 10px 14px,var(--paper) 14px);color:var(--ink);padding-top:46px}
.ask h2{font-size:clamp(20px,5.6vw,26px);color:var(--ink)}
.ask p{color:#5A4A00;margin:8px 0 0;font-size:13px}
.row2{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:10px}
details summary{cursor:pointer;font-weight:600;min-height:28px}

/* board */
.board{display:grid;gap:18px}
.bgrid{display:grid;grid-template-columns:minmax(0,1fr) minmax(0,1.5fr);gap:18px;align-items:start}
@media(max-width:780px){.bgrid{grid-template-columns:minmax(0,1fr)}}
.field{display:grid;gap:6px;margin:12px 0}
input{font:inherit;font-size:16px;min-height:50px;border-radius:12px;border:1px solid var(--line);background:var(--paper);color:var(--ink);padding:10px 12px;width:100%}
#gc{font-family:"Space Mono",monospace;letter-spacing:.1em;text-transform:uppercase}
.podium{display:grid;grid-template-columns:repeat(3,minmax(0,1fr));gap:10px;align-items:end;text-align:center;min-height:230px}
.pod{border-radius:18px 18px 6px 6px;background:var(--navy);color:#fff;padding:12px 8px;display:grid;gap:4px;align-content:start;position:relative}
.pod .medal{width:46px;height:46px;border-radius:50%;margin:-34px auto 4px;display:grid;place-items:center;font-family:Unbounded,sans-serif;font-weight:800;color:#16162E;background:linear-gradient(180deg,#FFE680,#FFC300);box-shadow:0 6px 14px -6px rgba(0,0,0,.4)}
.pod.p2 .medal{background:linear-gradient(180deg,#F1F2F5,#AEB4BF)}.pod.p3 .medal{background:linear-gradient(180deg,#F0C9A2,#B9824E)}
.pod b{font-family:Unbounded,sans-serif;font-size:26px;color:#fff}
.pod.p1{background:#E8213A}.pod.p3{background:#F2B705}
.pod span{font-size:13px;overflow-wrap:anywhere}
.pod.p1{min-height:190px}.pod.p2{min-height:150px}.pod.p3{min-height:120px}
.awards{display:grid;grid-template-columns:repeat(auto-fit,minmax(210px,1fr));gap:10px}
.award{display:grid;grid-template-columns:auto 1fr;gap:12px;align-items:center}
.award .seal{width:46px;height:46px;border-radius:14px;background:rgba(184,137,42,.15);color:#9A6B00;display:grid;place-items:center}
.award .seal svg{width:22px;height:22px}
.award b{display:block;font-family:Unbounded,sans-serif;font-size:15px}
.award small{color:var(--soft);font-size:12.5px;display:block}
table{width:100%;border-collapse:collapse;font-size:14px}
th,td{padding:10px 6px;border-bottom:1px solid var(--line);text-align:left}
th{font-size:11px;letter-spacing:.1em;text-transform:uppercase;color:var(--soft);font-weight:600}
td.n,th.n{text-align:right;white-space:nowrap}
.err{color:var(--bad);font-size:14px;min-height:20px;margin:6px 0 0}
.confirm{display:flex;gap:8px;flex-wrap:wrap;align-items:center;font-size:14px}
.confirm .btn{width:auto;display:inline-block;min-height:44px;padding:10px 14px}
@media(max-width:600px){table{font-size:13px}.hide-s{display:none}}
</style>
<style>
body.jp{--acc:#E8213A}
@keyframes foil{0%,100%{background-position:0% 0}50%{background-position:100% 0}}
.cover::after{content:"";position:absolute;inset:14px 14px 14px 26px;border:1px solid rgba(255,210,63,.35);border-radius:6px 22px 22px 6px;pointer-events:none}
.cover .sheen{display:none}
@keyframes sheen{0%{background-position:120% 0}60%,100%{background-position:-60% 0}}
.cover-top{text-align:center}
</style>
<style>
.cover{padding-left:68px}
.cover::after{inset:14px 14px 14px 60px}
.orn{position:absolute;left:28px;top:22px;bottom:22px;width:22px;background:url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='22' height='44' viewBox='0 0 22 44' fill='none' stroke='%23FFD23F' stroke-width='1.3'%3E%3Cpath d='M11 3l7 8-7 8-7-8z'/%3E%3Ccircle cx='11' cy='11' r='1.6' fill='%23FFD23F' stroke='none'/%3E%3Cpath d='M4 25l7 6 7-6M4 32l7 6 7-6'/%3E%3Cpath d='M1.5 0v44M20.5 0v44' stroke-width='.8'/%3E%3C/svg%3E") repeat-y center top/22px 44px;opacity:.9;pointer-events:none}
.orn-h{height:12px;width:150px;justify-self:center;background:url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='24' height='12' viewBox='0 0 24 12' fill='none' stroke='%23FFD23F' stroke-width='1.3'%3E%3Cpath d='M0 10l6-7 6 7 6-7 6 7'/%3E%3Ccircle cx='12' cy='8' r='1.2' fill='%23FFD23F' stroke='none'/%3E%3C/svg%3E") repeat-x left center/24px 12px;opacity:.85}
.stickers{position:relative;justify-self:end;width:200px;height:150px;margin:-6px -6px -10px 0;pointer-events:none}
.stk{position:absolute;display:grid;place-items:center;align-content:center;text-align:center;font-family:Unbounded,sans-serif;font-weight:700;line-height:1.15;box-shadow:0 8px 16px -8px rgba(30,0,8,.6);animation:stick .5s cubic-bezier(.2,1.4,.4,1) both}
.stk small{font-family:Inter,sans-serif;font-weight:600;font-size:8.5px;letter-spacing:.14em}
.s1{width:98px;height:98px;border-radius:50%;background:#E63946;color:#fff;right:74px;top:0;--r:-14deg;transform:rotate(var(--r));outline:1.5px dashed rgba(255,255,255,.75);outline-offset:-8px;animation-delay:.35s}
.s1 b{font-size:15px}
.s2{width:116px;height:60px;border-radius:10px;background:#2E6BD8;color:#fff;right:2px;top:62px;--r:9deg;transform:rotate(var(--r));outline:1.5px solid rgba(255,255,255,.55);outline-offset:-5px;animation-delay:.5s}
.s2 b{font-size:13px}
.s3{padding:6px 12px;border-radius:99px;background:#FFF6D6;color:#7A1D2C;font-size:9.5px;right:104px;top:116px;--r:-5deg;transform:rotate(var(--r));animation-delay:.65s}
@keyframes stick{from{opacity:0;transform:rotate(var(--r)) scale(1.5)}}
@media(max-width:380px){.stickers{transform:scale(.85);transform-origin:right center}}
</style>
<style>
.cover{padding-left:40px}
.cover::after{inset:14px 14px 14px 26px}
.world{width:calc(100% + 34px);height:auto;margin:14px -14px 6px -20px}
.world .arc{animation:dash 2.4s linear infinite}
@keyframes dash{to{stroke-dashoffset:-20}}
.route-l{margin:0;text-align:center;font-size:13px;color:#FFD23F;font-weight:600}
.cover::before{-webkit-mask:none;mask:none;background:repeating-radial-gradient(circle at 50% 40%,transparent 0 15px,rgba(255,210,63,.045) 15px 16px)}
</style>
</head>
<body>
<main id="app" class="wrap" aria-live="polite"><p style="color:#888">Načítava sa…</p></main>
<style>.cta{position:sticky;bottom:12px;z-index:5}.photo{background:linear-gradient(180deg,light-dark(#F7EFE6,#2A1E2A),light-dark(#FFFFFF,#1A1E33))}</style>
<script>
{
/* ---------- DATA ---------- */
const P = {
  F:{id:'F',name:'Fatra',cat:'minerálna voda',shape:'bottle',desc:'Prémiová slovenská minerálka z Turca.',premium:true,
     base:{glass:'#CFE6EE',label:'#FFFFFF',ink:'#0F3A4A',line:'minerálna voda'},
     adapt:{J:'Menšia sklenená fľaša v darčekovom balení',U:'Sklenená fľaša pre reštaurácie, k jedlu'},
     badge:{J:'Darček',U:'K jedlu'},
     claim:{J:'Vzácny prameň z Turca, v obmedzenom množstve',U:'Mineral-rich sparkling water from Slovakia'},
     claimShort:{J:'Vzácny prameň',U:'Mineral-rich'},
     story:{J:'Rare spring · Slovakia',U:'Sparkling · Slovakia'},
     subtitle:'Slovak Mineral Water'},
  H:{id:'H',name:'Horalky',cat:'oblátka',shape:'wafer',desc:'Obľúbená oblátka s arašidovou náplňou.',premium:false,
     base:{glass:'#E7C98F',label:'#FFFFFF',ink:'#5A3410',line:'oblátky'},
     adapt:{J:'Menšie, jednotlivo balené kúsky a limitovaná príchuť matcha',U:'Viacbalenie a výrazné označenie arašidov'},
     badge:{J:'Matcha',U:'Multipack'},
     claim:{J:'Tradičná európska oblátka, starostlivo vyrobená',U:'The wafer Slovaks grew up with'},
     claimShort:{J:'Európska tradícia',U:'Slovak favourite'},
     story:{J:'European wafer',U:'The Mountain Wafer'},
     subtitle:'The Mountain Wafer'},
  D:{id:'D',name:'DRU',cat:'slané tyčinky',shape:'box',desc:'Slané tyčinky vyrábané od roku 1969.',premium:false,
     base:{glass:'#E2B04A',label:'#FFFFFF',ink:'#6A2B12',line:'slané tyčinky'},
     adapt:{J:'Originál a k nemu limitovaná príchuť wasabi',U:'Väčšie rodinné balenie'},
     badge:{J:'Wasabi',U:'Family size'},
     claim:{J:'Tajná receptúra, ktorú pozná len pár ľudí',U:'The crunch Slovakia has loved since 1969'},
     claimShort:{J:'Tajný recept',U:'Since 1969'},
     story:{J:'Since 1969 · Slovakia',U:'Salted Sticks since 1969'},
     subtitle:'Slovak Salted Sticks'},
  T:{id:'T',name:'TatraTea',cat:'čajový likér',shape:'liqueur',desc:'Likér na báze čaju a bylín z Tatier.',premium:true,
     base:{glass:'#3B2A1E',label:'#F4EEDF',ink:'#2B1B10',line:'čajový likér'},
     adapt:{J:'Menšie fľaštičky v darčekovej krabičke',U:'Menšie fľaše a recepty na koktejly'},
     badge:{J:'Darček',U:'Cocktails'},
     claim:{J:'Čajová kultúra stretáva európske hory',U:'Herbal tea liqueur from the Tatra Mountains'},
     claimShort:{J:'Čaj a hory',U:'Herbal liqueur'},
     story:{J:'Tea liqueur · Tatra',U:'Herbal Tea Liqueur'},
     subtitle:'Herbal Tea Liqueur'}
};
const M = {
  J:{id:'J',name:'Japonsko',city:'Tokio',cls:'',cur:'¥',
     facts:[['Komunikácia (Hall)','Vysoký kontext: dôležité je aj to, čo sa nepovie.'],['Typ kultúry (Lewis)','Reaktívna: najprv počúvať, potom reagovať.'],['Hodnoty (Hofstede)','Silné vyhýbanie sa neistote a dlhodobá orientácia: zákazník chce dôkaz kvality.'],['Skutočný príklad','Lokálne príchute KitKatu, napríklad matcha, sú známy vzor adaptácie produktu.']]},
  U:{id:'U',name:'USA',city:'New York',cls:'us',cur:'$',
     facts:[['Komunikácia (Hall)','Nízky kontext: čo nie je povedané alebo napísané, neplatí.'],['Typ kultúry (Lewis)','Lineárne aktívna: plán, priamosť, čas sú peniaze.'],['Hodnoty (Hofstede)','Vysoký individualizmus: reklama hovorí o benefite pre jednotlivca.'],['Skutočný príklad','Prísne pravidlá pre tvrdenia v reklame a pre predaj alkoholu.']]}
};
const SEG = {
  FJ:'Zákazníci vo veku 30 – 55 rokov, ktorí kupujú prémiové darčeky a európske špeciality.',
  FU:'Reštaurácie a zákazníci delikates, ktorí hľadajú prémiovú vodu k jedlu.',
  HJ:'Mladí ľudia v mestách, ktorí radi skúšajú zahraničné sladkosti, a kupujúci darčekov.',
  HU:'Rodiny a zákazníci e-shopov s európskymi sladkosťami.',
  DJ:'Dospelí, ktorí si dajú snack k pivu, a fanúšikovia európskych špecialít.',
  DU:'Rodiny a fanúšikovia športu, ktorí kupujú snacky k zápasom.',
  TJ:'Dospelí, ktorí kupujú alkohol ako darček, a bary s európskou ponukou.',
  TU:'Barmani a hostia koktejlových barov, výhradne plnoletí (21+).'
};
const REC = {
  FJ:['Prémiová vzácnosť','Ponechať oceňovaný dizajn a príbeh prameňa, prispôsobiť darčekové balenie a predaj v obchodných domoch. Vstúpiť cez distribútora prémiových nápojov.'],
  FU:['Prémiová voda k jedlu','Ponechať sklo a európsky pôvod, claim postaviť na doložiteľných faktoch o minerálnych látkach a predávať cez reštaurácie a delikatesy.'],
  HJ:['Európsky darček','Ponechať názov a príbeh, prispôsobiť veľkosť kúskov, darčekové balenie a pridať limitovanú lokálnu príchuť.'],
  HU:['Nostalgický snack zo strednej Európy','Ponechať názov s anglickým podnadpisom, prispôsobiť viacbalenie, výrazné označenie alergénov a predaj online.'],
  DJ:['Špecialita, nie cenový konkurent','Ponechať originál a príbeh tajnej receptúry, doplniť limitovanú lokálnu príchuť a predaj k pivu.'],
  DU:['Snack k zápasu s tradíciou od roku 1969','Ponechať značku s popisným podnadpisom, prispôsobiť rodinné balenie a konkurenčnú cenu.'],
  TJ:['Čajová kultúra stretáva Tatry','Ponechať príbeh hôr a bylín, jasne označiť, že ide o likér, a predávať ako prémiový darček.'],
  TU:['Nová surovina pre koktejlové bary','Ponechať pôvod, vstúpiť cez dovozcu a distribútora, reklamu robiť len pre plnoletých a bez zdravotných tvrdení.']
};
const DIMS = [['Vstup na trh',[0]],['Produkt a obal',[1,2]],['Komunikácia',[3,5]],['Cena',[4]],['Pôvod a riziko',[6,7]]];

/* Each round: title, hint, theory, options {S,A,G} -> fn(p,m) returns {t,pts,fb} */
const R = [
 {title:'Ako vstúpite na trh?',hint:'Rozhoduješ, kto bude produkt v krajine predávať a koľko peňazí a kontroly riskuješ.',theory:()=>'Formy vstupu na trh · model CAGE',
  o:{G:(p,m)=>({t:'Export cez miestneho distribútora, značka zostáva naša',pts:2,fb:'Miestny distribútor pozná trh, obchody aj pravidlá a značka ostáva vaša. Čím je trh vzdialenejší (CAGE), tým viac miestny partner pomôže.'}),
     S:(p,m)=>p.id==='T'&&m.id==='U'?{t:'Predávať priamo zo Slovenska cez vlastný e-shop',pts:-1,fb:'V USA sa alkohol bežne predáva cez dovozcu a distribútora. Priamy predaj z e-shopu naráža na pravidlá jednotlivých štátov.'}:{t:'Predávať priamo zo Slovenska cez vlastný e-shop',pts:0,fb:'Máte plnú kontrolu, ale bez miestneho partnera sa do obchodov dostanete ťažko a pomaly.'},
     A:(p,m)=>p.id==='F'?{t:'Predať licenciu: miestna firma bude Fatru vyrábať aj predávať',pts:-1,fb:'Minerálka je viazaná na svoj prameň. Vyrábať ju inde jednoducho nejde.'}:{t:`Predať licenciu: miestna firma bude ${p.name} vyrábať aj predávať po svojom`,pts:-1,fb:'Je to rýchle a lacné, ale strácate kontrolu nad kvalitou a príbehom značky.'}}},
 {title:'Čo zmeníte na samotnom produkte?',hint:'Môžeš zmeniť chuť, veľkosť alebo balenie, aby produkt sedel miestnym zvykom.',theory:()=>'Adaptácia produktu',
  o:{G:(p,m)=>({t:p.adapt[m.id],pts:2,fb:'Produkt ste prispôsobili zvykom trhu a jadro značky ostalo. Takto pracujú značky, ktoré v zahraničí uspeli.'}),
     S:(p,m)=>({t:'Nič nemeniť, rovnaký produkt ako doma',pts:0,fb:'Rovnaký produkt sa vyrába lacnejšie, ale nesedí miestnym zvykom. Zákazník nemá dôvod siahnuť práve po ňom.'}),
     A:(p,m)=>({t:'Úplne nový produkt podľa miestneho vkusu',pts:-1,fb:`Nový produkt stratil to, prečo je ${p.name} výnimočný. Teraz súperíte s miestnymi značkami na ich ihrisku.`})}},
 {title:'Aký bude obal a názov?',hint:'Obal je prvé, čo zákazník uvidí. Rozhoduješ, či nechať slovenský vzhľad, alebo ho prispôsobiť.',theory:()=>'Štandardizácia vs. adaptácia obalu',
  o:{G:(p,m)=>({t:m.id==='J'?'Pôvodný názov a dizajn, doplnený japonským popisom a krátkym príbehom':`Pôvodný názov s anglickým podnadpisom: „${p.name} – ${p.subtitle}“`,pts:2,fb:'Zachovali ste identitu a doplnili miestne prvky. Zákazník rozumie, čo kupuje, a značka ostáva rozpoznateľná.'}),
     S:(p,m)=>({t:'Slovenský obal a názov bez zmeny',pts:0,fb:'Slovenský text na cudzom regáli takmer nikto neprečíta. Zákazník netuší, čo kupuje.'}),
     A:(p,m)=>({t:'Nový miestny názov a dizajn, slovenský pôvod zmizne',pts:-1,fb:'Nový názov zmazal históriu značky. Začínate od nuly a pôvod, ktorý predáva, sa stratil.'})}},
 {title:'Akým claimom produkt predstavíte?',hint:'Claim je krátka veta, ktorou značka hovorí, prečo si ju kúpiť.',theory:m=>m.id==='J'?'Hall: vysoko kontextová komunikácia':'Hall: nízko kontextová komunikácia · regulácia tvrdení v reklame',
  o:{G:(p,m)=>({t:`„${p.claim[m.id]}“`,pts:2,fb:m.id==='J'?'Vo vysoko kontextovej kultúre predáva atmosféra, pôvod a detail, nie superlatívy.':'Nízko kontextová kultúra chce jasný benefit a pôvod v jednej vete. A toto tvrdenie sa dá doložiť.'}),
     S:(p,m)=>m.id==='J'?{t:`„Najlepší ${p.cat} na svete!“ (preložený slovenský slogan)`,pts:-1,fb:'Superlatív pôsobí v Japonsku nadnesene a nedôveryhodne.'}:{t:'Doslovný preklad slovenského sloganu',pts:0,fb:'Doslovný preklad znie v angličtine nemotorne a zákazníkovi nič nepovie.'},
     A:(p,m)=>m.id==='J'?{t:'Tváriť sa ako domáca japonská značka',pts:0,fb:'Je to riskantné. Keď zákazník zistí, odkiaľ produkt je, stratíte jeho dôveru.'}:{t:`„Najzdravší ${p.cat} na svete!“`,pts:-1,fb:'Nedokázateľné zdravotné tvrdenie je v USA právne riziko. Firmy sa za zavádzajúcu reklamu súdia.'}}},
 {title:'Akú zvolíte cenovú stratégiu?',hint:'Prémiová cena je vyššia a pôsobí kvalitne. Konkurenčná je podobná ako u ostatných. Najnižšia cena má rýchlo získať zákazníkov.',theory:()=>'Cenová stratégia',
  o:{G:(p,m)=>m.id==='J'?{t:'Prémiová cena s darčekovým balením (za pekné balenie na darček sa platí viac)',pts:2,fb:'Dovoz z Európy môže byť v Japonsku prémiový a darčekové balenie využíva kultúru omiyage, darčekov z ciest.'}:(p.premium?{t:'Prémiová cena ako európsky import (vyššia cena signalizuje kvalitu)',pts:2,fb:'Európsky import unesie prémiovú cenu, ak ju podporí príbeh a správny kanál.'}:{t:'Konkurenčná cena za viacbalenie (viac kusov za výhodnejšiu cenu)',pts:2,fb:'Bežný snack musí byť cenovo dostupný. Viacbalenie zodpovedá americkým nákupným zvykom.'}),
     S:(p,m)=>({t:'Rovnaká cena ako na Slovensku, len prepočítaná',pts:0,fb:'Prepočítaná slovenská cena ignoruje náklady na dovoz aj to, ako trh vníma hodnotu.'}),
     A:(p,m)=>({t:'Najlacnejšia na regáli, aby sme prebili miestne značky',pts:-1,fb:'Cenová vojna s miestnymi značkami je pre malého dovozcu prehra a nízka cena spochybní kvalitu.'})}},
 {title:'Kde sa bude predávať a aká bude reklama?',hint:'Kanál je miesto, kde sa produkt predáva. Reklama môže predávať pocitom alebo faktami.',theory:m=>m.id==='J'?'Distribúcia · Hofstede a Hall v reklame':'Distribúcia · individualizmus v reklame',
  o:{G:(p,m)=>{const t={FJ:'Obchodné domy a reštaurácie, tichá vizuálna reklama s atmosférou',HJ:'Obchody s dovozom a darčekové obchody, vizuál s príbehom',DJ:'Obchody s dovozom a bary, snack k pivu s príbehom tradície',TJ:'Obchodné domy a bary s európskou ponukou, elegantná vizuálna reklama',FU:'Reštaurácie a delikatesy, reklama s benefitom a recenziami',HU:'E-commerce a európske delikatesy, sociálne siete',DU:'Supermarkety a reklama k športovým prenosom',TU:'Koktejlové bary cez distribútora, reklama len pre plnoletých (21+)'}[p.id+m.id];
       const fb=p.id==='T'&&m.id==='U'?'Bary cez distribútora a reklama len pre plnoletých: presne tak sa v USA buduje značka alkoholu.':(m.id==='J'?'Kanál zodpovedá pozícii značky a reklama, ktorá predáva pocitom a príbehom, sedí vysoko kontextovej kultúre.':'Kanál zodpovedá pozícii značky a reklama s jasným benefitom sedí individualistickej, nízko kontextovej kultúre.');
       return {t,pts:2,fb};},
     S:(p,m)=>({t:'Predaj v slovenských komunitách, slovenská reklama s titulkami',pts:0,fb:'Slovenské komunity sú malý trh. K bežným zákazníkom sa značka nedostane.'}),
     A:(p,m)=>m.id==='J'?{t:'Masívna TV kampaň vo všetkých konbini (večierkach) od prvého dňa',pts:-1,fb:'Masívna kampaň hneď na začiatku je drahá a neznámej značke zatiaľ nikto neverí.'}:{t:'Discountové reťazce a reklama postavená na zľavách',pts:-1,fb:'Zľavy a discount urobia z neznámej značky lacný tovar.'}}},
 {title:'Ako budete pracovať s pôvodom?',hint:'To, z akej krajiny produkt pochádza, mení, ako ho ľudia vnímajú. Niekde pôvod pomáha, inde ho treba vysvetliť.',theory:()=>'Country-of-origin efekt',
  o:{G:(p,m)=>m.id==='J'?{t:'„Slovakia, Europe“ ako dôkaz kvality, s malou mapkou',pts:2,fb:'Slovensko mnohí nepoznajú, Európa a pôvod však signalizujú kvalitu.'}:{t:'„Imported from Slovakia, Europe“ menším písmom',pts:2,fb:'Slovo „imported“ podporí prémiu a Európa pomôže tým, ktorí Slovensko nepoznajú.'},
     S:(p,m)=>({t:'Veľká nálepka „Made in Slovakia“ na prednej strane',pts:0,fb:'Veľké „Made in Slovakia“ bez kontextu zákazníkovi veľa nepovie.'}),
     A:(p,m)=>({t:'Pôvod schovať, nech to pôsobí ako miestny produkt',pts:-1,fb:'Schovaný pôvod pripravil značku o príbeh a o dôkaz kvality.'})}}
];
const CR = {
  FJ:{s:'Dopyt prekročil kapacitu prameňa. Distribútor chce dvojnásobok.',G:['Limitované série a čakacia listina, vzácnosť ako súčasť príbehu',2,'Vzácnosť ste premenili na hodnotu značky a nesľúbili ste nemožné.'],S:['Nič nemeniť a predávať, kým zásoby vydržia',0,'Nič ste nepokazili, ale nevyužili ste príležitosť.'],A:['Sľúbiť distribútorovi dvojnásobné dodávky',-2,'Sľub, ktorý nesplníte, zničí dôveru partnera aj zákazníka.']},
  FU:{s:'Novinárka sa pýta na vyšší obsah sodíka vo vode.',G:['Otvorene vysvetliť zloženie a ponúkať vodu k jedlu',2,'Transparentnosť buduje dôveru a pozícia „k jedlu“ dáva zloženiu zmysel.'],S:['Neodpovedať a počkať, kým to utíchne',-2,'V nízko kontextovej kultúre mlčanie pôsobí, že niečo skrývate.'],A:['Prestať zdôrazňovať pôvod a premenovať produkt',0,'Problém ste obišli, ale stratili ste príbeh značky.']},
  HJ:{s:'Veľký obchodný reťazec chce, aby ste zmenili názov.',G:['Ponechať názov, doplniť japonský popis a krátky príbeh',2,'Identitu ste zachovali a obchodníkovi ste vyšli v ústrety.'],S:['Odmietnuť akúkoľvek zmenu',0,'Značku ste ochránili, ale riskujete stratu partnera.'],A:['Vymyslieť úplne nový japonský názov',-2,'Nový názov zmazal všetko, čo značku odlišuje.']},
  HU:{s:'Zákazník si nevšimol malé upozornenie na arašidy.',G:['Ihneď zväčšiť označenie alergénov a otvorene to komunikovať',2,'Zdravie zákazníka je na prvom mieste a otvorenosť chráni značku.'],S:['Trvať na tom, že upozornenie na obale je',-2,'Formálne máte pravdu, ale zákazníci aj médiá to vnímajú ako ľahostajnosť.'],A:['Stiahnuť produkt z celého trhu',0,'Je to bezpečné, ale drahé a zbytočne radikálne.']},
  DJ:{s:'Miestny konkurent znížil ceny tyčiniek o polovicu.',G:['Držať pozíciu špeciality a posilniť príbeh tradície',2,'Proti veľkým miestnym značkám nevyhráte cenou, ale príbehom.'],S:['Nereagovať vôbec',0,'Pozíciu ste udržali, ale nevyužili ste šancu ju posilniť.'],A:['Znížiť cenu pod náklady',-2,'Cenová vojna, ktorú nemôžete vyhrať, a strata na každom balení.']},
  DU:{s:'Distribútor chce iný názov, lebo „DRU“ nikto nevie vysloviť.',G:['Ponechať DRU a pridať popisný podnadpis',2,'Značka ostala a podnadpis zákazníkovi hneď povie, čo kupuje.'],S:['Nemeniť nič',0,'Značku ste ochránili, ale problém s porozumením ostal.'],A:['Zrušiť značku a vymyslieť americkú',-2,'Stratili ste tradíciu od roku 1969, ktorá je najsilnejším argumentom.']},
  TJ:{s:'Zákazníci si mysleli, že kupujú čaj, nie alkohol.',G:['Ihneď upraviť etiketu a jasne označiť, že ide o likér',2,'Bezpečnosť a jasná komunikácia sú pri alkohole nevyhnutné.'],S:['Brať to ako zaujímavosť a nechať tak',-2,'Pri alkohole je takáto zámena vážny problém a riziko pre značku.'],A:['Premenovať na „Tatra Liqueur“ a čaj z názvu vypustiť',0,'Problém ste vyriešili, ale prišli ste o spojenie s čajovou kultúrou.']},
  TU:{s:'Influencerka v reklame vyzerá ako študentka pod 21 rokov.',G:['Stiahnuť reklamu a spolupracovať len s jasne dospelými',2,'Reklama na alkohol nesmie osloviť neplnoletých. Rýchla reakcia chráni značku.'],S:['Nechať reklamu, influencerka má veľa sledovateľov',-2,'Toto je vážne porušenie pravidiel reklamy na alkohol.'],A:['Prestať robiť akúkoľvek reklamu',0,'Je to bezpečné, ale bez reklamy značku nikto nespozná.']}
};
const MIN=-9, MAX=16;
/* ---------- ICONS ---------- */
const EMBLEM=`<svg class="emblem" viewBox="0 0 120 120" aria-hidden="true"><circle cx="60" cy="60" r="56" fill="none" stroke="currentColor" stroke-width="2"/><circle cx="60" cy="60" r="48" fill="none" stroke="currentColor" stroke-width="1" stroke-dasharray="2 4"/><g fill="none" stroke="currentColor" stroke-width="2"><circle cx="60" cy="60" r="26"/><path d="M34 60h52M60 34c8 8 11 17 11 26s-3 18-11 26c-8-8-11-17-11-26s3-18 11-26z"/><path d="M38 47h44M38 73h44" stroke-width="1.2"/></g><path d="M60 13l2.2 4.4 4.8.7-3.5 3.4.8 4.8-4.3-2.3-4.3 2.3.8-4.8-3.5-3.4 4.8-.7z" fill="currentColor"/></svg>`;
const WORLD=`<svg class="world" viewBox="0 0 400 220" aria-label="Mapa sveta s trasou z Bratislavy do Tokia a New Yorku" role="img"><defs><pattern id="dots" width="5" height="5" patternUnits="userSpaceOnUse"><circle cx="2.5" cy="2.5" r="1.25" fill="#FFD23F"/></pattern></defs>
<g fill="url(#dots)" opacity=".75"><path d="M30 42l40-14 46 2 30 18-8 18-22 10-12 22-14-4-12-20-22-10-18-8z"/><path d="M104 118l22 4 8 26-12 38-12 6-6-36z"/><path d="M182 44l32-6 14 14-12 16-22 2-14-10z"/><path d="M186 80l46-2 16 28-14 44-18 16-12-36-20-26z"/><path d="M226 34l76-12 52 16-4 32-26 14-22 18-30-10-26-16-22-16z"/><path d="M352 58l6-4 4 14-7 8z"/><path d="M312 140l38-6 12 26-32 10-20-12z"/></g>
<path class="arc" d="M208 60 Q285 -6 355 66" fill="none" stroke="#FFD23F" stroke-width="2" stroke-dasharray="5 5"/>
<path class="arc" d="M208 60 Q160 4 110 66" fill="none" stroke="#FFD23F" stroke-width="2" stroke-dasharray="5 5"/>
<g fill="#FFF3D6"><path d="M283 26l12 3-4 4-3-1-2 6-3-1 1-6z" transform="rotate(14 288 30)"/><path d="M160 30l-12 3 4 4 3-1 2 6 3-1-1-6z" transform="rotate(-14 155 32)"/></g>
<circle cx="208" cy="60" r="9" fill="#FFD23F" opacity=".25"><animate attributeName="r" values="6;12;6" dur="3s" repeatCount="indefinite"/></circle>
<circle cx="208" cy="60" r="4.5" fill="#FFF3D6"/><circle cx="355" cy="66" r="6" fill="#fff" stroke="#FFD23F" stroke-width="2"/><circle cx="110" cy="66" r="6" fill="#5B8CFF" stroke="#fff" stroke-width="1.5"/>
<g font-family="Inter,sans-serif" font-size="11" font-weight="600" fill="#FFF6D6"><text x="208" y="80" text-anchor="middle">BTS</text><text x="355" y="88" text-anchor="middle" fill="#fff">TYO</text><text x="110" y="88" text-anchor="middle" fill="#fff">NYC</text></g></svg>`;
const MARK=`<svg viewBox="0 0 120 120" aria-hidden="true"><circle cx="60" cy="60" r="54" fill="currentColor"/><g fill="none" stroke="#fff" stroke-width="7"><circle cx="60" cy="60" r="28"/><path d="M32 60h56M60 32c9 9 12 18 12 28s-3 19-12 28c-9-9-12-18-12-28s3-19 12-28z" stroke-width="5"/></g></svg>`;
const CHIP=`<svg class="chip-ico" viewBox="0 0 40 26" aria-hidden="true"><rect x="1" y="1" width="38" height="24" rx="3" fill="none" stroke="currentColor" stroke-width="1.6"/><circle cx="20" cy="13" r="6" fill="none" stroke="currentColor" stroke-width="1.6"/><path d="M1 13h13M26 13h13" stroke="currentColor" stroke-width="1.6"/></svg>`;
const I_USER=`<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" aria-hidden="true"><circle cx="12" cy="8" r="4"/><path d="M4 21c1.5-4 4.5-6 8-6s6.5 2 8 6"/></svg>`;
const I_GROUP=`<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" aria-hidden="true"><circle cx="9" cy="8" r="3.5"/><circle cx="17" cy="9.5" r="2.8"/><path d="M2.5 20c1-3.6 3.6-5.5 6.5-5.5s5.5 1.9 6.5 5.5M15 14.6c2.6-.3 5 1.2 6.2 4.4"/></svg>`;
const I_ARR=`<svg class="arr" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" aria-hidden="true"><path d="M9 5l7 7-7 7"/></svg>`;
const I_AWARD=`<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" aria-hidden="true"><circle cx="12" cy="9" r="6"/><path d="M8.5 14l-1.5 7 5-3 5 3-1.5-7"/></svg>`;
const SCENE_J=`<svg viewBox="0 0 128 150" aria-hidden="true"><circle cx="78" cy="52" r="26" fill="#E8213A"/><path d="M0 150l40-56 26 30 22-36 40 62z" fill="#fff" opacity=".7"/><g stroke="#C8141C" stroke-width="5" fill="none"><path d="M28 150V106M56 150V106"/><path d="M18 100h48M22 110h40"/></g></svg>`;
const SCENE_U=`<svg viewBox="0 0 128 150" aria-hidden="true"><circle cx="94" cy="40" r="14" fill="#EE1C25" opacity=".8"/><path d="M8 150V104h14v46M24 150V82h16v68M42 150V58h6V44h6v14h6v92M62 150V92h16v58M80 150V72h14v78M96 150V108h24v42" fill="#2F6BFF"/><path d="M47 44V34" stroke="#2F6BFF" stroke-width="2"/></svg>`;

/* ---------- STATE ---------- */
const app=document.getElementById('app');
let S={mode:'solo',name:'',p:null,m:null,step:0,picks:[],order:null,answered:null,timer:null,left:60};
const esc=s=>String(s).replace(/[&<>"']/g,c=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c]));
const shuffle=a=>{const b=a.slice();for(let i=b.length-1;i>0;i--){const j=Math.floor(Math.random()*(i+1));[b[i],b[j]]=[b[j],b[i]]}return b};
const store={get(){try{return JSON.parse(localStorage.getItem('bp-group')||'[]')}catch(e){return []}},set(v){try{localStorage.setItem('bp-group',JSON.stringify(v))}catch(e){}}};
let group=store.get();
const mrz=(s,n=30)=>esc(s.normalize('NFD').replace(/[̀-ͯ]/g,'').toUpperCase().replace(/[^A-Z0-9]+/g,'<').padEnd(n,'<').slice(0,n));
const today=()=>new Date().toLocaleDateString('sk-SK');
function bar(extra=''){return `<div class="bar-top"><span class="mark">${MARK}Brand Passport</span>${extra}</div>`}
function setAcc(){document.body.classList.toggle('us',S.m==='U');document.body.classList.toggle('jp',S.m==='J')}
function page(head,num,inner,mz=''){return `<section class="page"><div class="page-head"><span>${head}</span><b>${num}</b></div>${inner}${mz?`<div class="mrz dark">${mz}</div>`:''}</section>`}
/* ---------- PACK SVG ---------- */
function packSVG(pid,mid,picks,opts={}){
  const p=P[pid],b=p.base,tg=i=>picks[i]&&picks[i].tag;
  const acc=mid==='U'?'#2F6BFF':'#E8213A';
  const pack=tg(2);
  let name=p.name,line=b.line,lab=b.label,ink=b.ink;
  if(pack==='A'){name='NOVÁ ZNAČKA';line='miestny výrobok';lab='#EDEDED';ink='#6B6B6B'}
  if(pack==='G'){line=mid==='J'?p.story.J:p.subtitle}
  if(pack==='S'){line=b.line}
  const c=tg(3);let claim='';
  if(c==='G')claim=p.claimShort[mid];else if(c==='S')claim=mid==='J'?'Najlepší na svete!':'(preložený slogan)';else if(c==='A')claim=mid==='J'?'(štýl domácej značky)':'Najzdravší na svete!';
  const pr=tg(4);let price='';
  if(pr==='G')price=mid==='J'?'¥ prémium':(p.premium?'$ prémium':'$ multipack');else if(pr==='S')price='€ prepočet';else if(pr==='A')price='výpredaj';
  const coo=tg(6),ad=tg(1);
  const L={bottle:{x:62,y:150,w:116,h:96},liqueur:{x:60,y:156,w:120,h:92},wafer:{x:58,y:120,w:124,h:80},box:{x:62,y:128,w:116,h:118}}[p.shape];
  let body='';
  if(p.shape==='bottle')body=`<path d="M104 30h32v26c0 10 26 22 26 52v170c0 12-8 20-20 20H98c-12 0-20-8-20-20V108c0-30 26-42 26-52z" fill="${b.glass}" stroke="${b.ink}" stroke-opacity=".25"/><rect x="102" y="18" width="36" height="16" rx="3" fill="${b.ink}"/><path d="M92 120v150" stroke="#fff" stroke-opacity=".55" stroke-width="5" stroke-linecap="round"/>`;
  if(p.shape==='liqueur')body=`<rect x="106" y="22" width="28" height="26" rx="3" fill="#1C140E"/><path d="M110 48h20v34c0 6 40 10 40 30v168c0 10-8 18-18 18H88c-10 0-18-8-18-18V112c0-20 40-24 40-30z" fill="${b.glass}"/><path d="M86 124v150" stroke="#fff" stroke-opacity=".25" stroke-width="5" stroke-linecap="round"/>`;
  if(p.shape==='wafer')body=`<path d="M20 100l8-6 8 6 8-6v132l-8-6-8 6-8-6z" fill="${b.glass}" opacity=".85"/><path d="M220 100l-8-6-8 6-8-6v132l8-6 8 6 8-6z" fill="${b.glass}" opacity=".85"/><rect x="40" y="94" width="160" height="132" rx="10" fill="${b.glass}"/><path d="M40 210h160" stroke="${b.ink}" stroke-opacity=".2"/>`;
  if(p.shape==='box')body=`${[0,1,2,3,4,5].map(i=>`<rect x="${78+i*15}" y="${38+(i%3)*8}" width="7" height="70" rx="3" fill="#D99A3C"/>`).join('')}<rect x="54" y="92" width="132" height="200" rx="8" fill="${b.glass}"/><path d="M54 120h132" stroke="${b.ink}" stroke-opacity=".2"/>`;
  const words=claim?claim.split(' '):[];let c1='',c2='';words.forEach(w=>{if((c1+' '+w).trim().length<=18&&!c2)c1=(c1+' '+w).trim();else c2=(c2+' '+w).trim()});
  const cx=L.x+L.w/2;
  let lbl=`<rect x="${L.x+2}" y="${L.y+3}" width="${L.w}" height="${L.h}" rx="8" fill="#000" opacity=".12"/><rect x="${L.x}" y="${L.y}" width="${L.w}" height="${L.h}" rx="8" fill="${lab}"/><rect x="${L.x}" y="${L.y}" width="${L.w}" height="5" rx="2" fill="${acc}" opacity="${pack==='A'?0:.9}"/>
  <text x="${cx}" y="${L.y+30}" text-anchor="middle" font-family="Archivo,sans-serif" font-weight="800" font-size="${name.length>9?15:21}" fill="${ink}">${esc(name)}</text>
  <text x="${cx}" y="${L.y+47}" text-anchor="middle" font-family="Inter,sans-serif" font-size="9.5" fill="${ink}" opacity=".75">${esc(line)}</text>`;
  if(claim)lbl+=`<text x="${cx}" y="${L.y+66}" text-anchor="middle" font-family="Inter,sans-serif" font-style="italic" font-size="9.5" fill="${acc}">${esc(c1)}</text>${c2?`<text x="${cx}" y="${L.y+78}" text-anchor="middle" font-family="Inter,sans-serif" font-style="italic" font-size="9.5" fill="${acc}">${esc(c2.slice(0,22))}</text>`:''}`;
  if(coo==='G')lbl+=`<text x="${cx}" y="${L.y+L.h-8}" text-anchor="middle" font-family="Inter,sans-serif" font-size="8" fill="${ink}" opacity=".7">${mid==='U'?'Imported from Slovakia, Europe':'Slovakia · Europe'}</text>`;
  let extra='';
  if(coo==='S')extra+=`<circle cx="${L.x+L.w-4}" cy="${L.y-6}" r="26" fill="#0B4EA2"/><text x="${L.x+L.w-4}" y="${L.y-9}" text-anchor="middle" font-family="Archivo,sans-serif" font-weight="800" font-size="7.5" fill="#fff">MADE IN</text><text x="${L.x+L.w-4}" y="${L.y+1}" text-anchor="middle" font-family="Archivo,sans-serif" font-weight="800" font-size="7.5" fill="#fff">SLOVAKIA</text>`;
  if(ad==='G'||ad==='A'){const t=ad==='G'?p.badge[mid]:'Nový produkt';extra+=`<rect x="${L.x-14}" y="${L.y+L.h+10}" width="${Math.max(64,t.length*7+16)}" height="20" rx="10" fill="${acc}"/><text x="${L.x-14+Math.max(64,t.length*7+16)/2}" y="${L.y+L.h+24}" text-anchor="middle" font-family="Inter,sans-serif" font-weight="600" font-size="10" fill="#fff">${esc(t)}</text>`}
  if(price)extra+=`<g transform="translate(176 ${L.y+L.h-4}) rotate(8)"><path d="M0 0h52l10 12-10 12H0z" fill="#FFF8E1" stroke="#C9A227"/><circle cx="8" cy="12" r="3" fill="#C9A227"/><text x="32" y="16" text-anchor="middle" font-family="Inter,sans-serif" font-weight="600" font-size="9" fill="#5A4300">${esc(price)}</text></g>`;
  const title=opts.title||`Obal ${p.name}`;
  const gid='g'+pid;
  const shine=`<defs><linearGradient id="${gid}" x1="0" x2="1"><stop offset="0" stop-color="#fff" stop-opacity="0"/><stop offset=".35" stop-color="#fff" stop-opacity=".28"/><stop offset=".6" stop-color="#fff" stop-opacity="0"/><stop offset="1" stop-color="#000" stop-opacity=".18"/></linearGradient></defs>`;
  const over={bottle:`<path d="M104 56c0 10-26 22-26 52v170c0 12 8 20 20 20h44c12 0 20-8 20-20V108c0-30-26-42-26-52z" fill="url(#${gid})"/>`,liqueur:`<path d="M110 82c0 6-40 10-40 30v168c0 10 8 18 18 18h64c10 0 18-8 18-18V112c0-20-40-24-40-30z" fill="url(#${gid})"/>`,wafer:`<rect x="40" y="94" width="160" height="132" rx="10" fill="url(#${gid})"/>`,box:`<rect x="54" y="92" width="132" height="200" rx="8" fill="url(#${gid})"/>`}[p.shape];
  return `<svg viewBox="0 0 240 320" role="img" aria-label="${esc(title)}">${shine}<ellipse cx="120" cy="306" rx="74" ry="9" fill="currentColor" opacity=".10"/>${body}${over}${lbl}${extra}</svg>`;
}

/* ---------- SCORING ---------- */
function totals(picks){
  const pts=picks.reduce((a,x)=>a+x.pts,0);
  const idx=Math.round(Math.max(0,Math.min(100,(pts-MIN)/(MAX-MIN)*100)));
  const trust=Math.max(0,Math.min(10,5+pts));
  const dims=DIMS.map(([n,ids])=>{let mn=0,mx=0,v=0;ids.forEach(i=>{const pk=picks[i];if(!pk)return;v+=pk.pts;mn+=i===7?-2:-1;mx+=2});return [n,mx>mn?Math.round((v-mn)/(mx-mn)*100):0]});
  const cnt={S:0,A:0,G:0};picks.forEach(x=>cnt[x.tag]++);
  const maxc=Math.max(cnt.S,cnt.A,cnt.G);const lead=['G','S','A'].filter(k=>cnt[k]===maxc);
  const prof=lead.length>1?'X':lead[0];
  return {pts,idx,trust,dims,cnt,prof};
}
const PROF={G:['Geocentrik (glokálny)','Globálna značka, lokálny príbeh. Zachovali ste identitu a prispôsobili to, čo zákazník vidí a cíti.'],S:['Etnocentrik','To, čo funguje doma, funguje všade? Vaša značka vyzerá v cudzine rovnako ako doma a zákazník ju obišiel.'],A:['Polycentrik','Prispôsobili ste všetko, aj to, prečo by si značku niekto kúpil. Na regáli je nový produkt bez príbehu.'],X:['Na ceste ku glokalizácii','Vaše rozhodnutia sa delia medzi viac prístupov. Skúste druhý trh a hľadajte rovnováhu medzi identitou a adaptáciou.']};
function verdict(i){return i>=80?['Deal closed','Predstavenstvo schvaľuje uvedenie na trh.']:i>=55?['Skúsme to s pilotom','Predstavenstvo schvaľuje menší test na trhu.']:['Lost in translation','Značka sa v cudzej kultúre stratila.']}
function codeOf(t){const comm=Math.round(t.dims[2][1]/100*9);const cr=S.picks[7].pts===2?2:S.picks[7].pts===0?1:0;return `${S.p}${S.m}-${t.idx}-${comm}-${cr}`}

/* ---------- VIEWS ---------- */
function home(){
  S.m=null;setAcc();app.className='wrap';
  app.innerHTML=bar(`<button class="link" data-go="board">Vyhodnotenie skupiny</button>`)+`
  <section class="cover">
    <p class="cover-top">Medzinárodný marketing · hra</p>
    ${WORLD}
    <div style="display:grid;gap:12px"><h1 class="cover-title">Brand<br>Passport</h1><p class="cover-sub">Uveď slovenskú značku do sveta a nestrať sa v kultúre.</p></div>
    <p class="route-l">Bratislava · <span style="color:#fff">Tokio</span> · <span style="color:#fff">New York</span></p>
    <div class="mrz">${mrz('P SVK BRAND PASSPORT')}<br>${mrz('4 PRODUKTY 2 TRHY 8 MISII')}</div>
  </section>
  <section class="modes">
    <p class="label">Ako chceš hrať?</p>
    <button class="btn mode" data-mode="solo"><span class="ico">${I_USER}</span><span><b>Individuálne</b><small>Vlastná misia a vlastné vyhodnotenie</small></span>${I_ARR}</button>
    <button class="btn mode g" data-mode="group"><span class="ico">${I_GROUP}</span><span><b>Skupinová hra</b><small>Na konci kód do spoločného rebríčka</small></span>${I_ARR}</button>
    <p class="fine">Študentský projekt, nie je spojený s vlastníkmi značiek. Krízy v hre sú hypotetické situácie.</p>
  </section>`;
}
function nameView(){
  const g=S.mode==='group';
  app.innerHTML=bar()+page('Držiteľ pasu','01',`<h2>Ako sa voláš?</h2><p class="lead">${g?'Meno alebo prezývka sa zobrazí v skupinovom rebríčku.':'Meno sa zobrazí v tvojom víze na konci hry. Môžeš ho aj preskočiť.'}</p>
  <form id="nf"><div class="field"><label for="nm">Meno alebo prezývka</label><input id="nm" maxlength="24" autocomplete="off" value="${esc(S.name)}" ${g?'required':''} placeholder="napr. Ema"></div>
  <button class="btn primary" type="submit">Pokračovať</button>${g?'':'<button class="btn ghost" type="button" data-skip="1" style="margin-top:8px">Preskočiť</button>'}</form>`)+`<button class="link" data-go="home">Späť</button>`;
  document.getElementById('nm').focus();
}
function productView(){
  app.innerHTML=bar(S.name?`<span>${esc(S.name)}</span>`:'')+page('Výber značky','02',`<h2>Vyber produkt</h2><p class="lead">Ktorú slovenskú značku vezmeš do sveta?</p>
  <div class="ids">${Object.values(P).map(p=>`<button class="btn idcard" data-p="${p.id}"><div class="photo">${packSVG(p.id,'J',[],{title:p.name})}</div><div class="idf"><b>${esc(p.name)}</b><small>Kat.</small><span>${esc(p.cat)}</span><small>Pôvod</small><span>SVK</span></div></button>`).join('')}</div>`)+`<button class="link" data-go="home">Späť</button>`;
}
function marketView(){
  app.innerHTML=bar(`<span>${esc(P[S.p].name)}</span>`)+page('Výber trhu','03',`<h2>Kam letíš?</h2><p class="lead">Vyber trh, na ktorý uvedieš ${esc(P[S.p].name)}.</p>
  <div class="visas">${Object.values(M).map(m=>`<button class="btn visa ${m.id==='J'?'jp':'us'}" data-m="${m.id}"><span class="vt"><b>${m.name}</b><span class="muted">${m.city}</span><span class="pill">${m.id==='J'?'Vysoko kontextová kultúra':'Nízko kontextová kultúra'}</span></span><span class="scene">${m.id==='J'?SCENE_J:SCENE_U}</span></button>`).join('')}</div>`)+`<button class="link" data-go="product">Späť</button>`;
}
function briefView(){
  setAcc();const m=M[S.m],p=P[S.p];
  app.innerHTML=bar(`<span>${esc(m.city)}</span>`)+page('Karta trhu','04',`<h2>${esc(p.name)} letí do krajiny ${esc(m.name)}</h2>
  <div class="fields">${m.facts.map(f=>`<div><small>${esc(f[0])}</small><span>${esc(f[1])}</span></div>`).join('')}<div><small>Cieľový zákazník</small><span>${esc(SEG[S.p+S.m])}</span></div></div>
  <p class="note">Ide o zovšeobecnenie trhu, nie o stereotyp o každom zákazníkovi.</p>`)+`<button class="btn primary cta" data-go="play" style="margin-top:14px">Spustiť misiu</button>`;
}
function stampsBar(){return `<div class="stamps" aria-label="Postup: kolo ${S.step+1} z 8">${Array.from({length:8},(_,i)=>{const pk=S.picks[i];const cls=pk&&i<S.step?' done'+(pk.pts<0?' bad':''):i===S.step?' now':'';return `<span class="st${cls}">${i===7?'!':pk&&i<S.step?(pk.pts>0?'✓':pk.pts<0?'×':'–'):i}</span>`}).join('')}</div>`}
function trustBar(){const t=Math.max(0,Math.min(10,5+S.picks.reduce((a,x)=>a+x.pts,0)));return `<div class="trust"><span>Dôvera</span><div class="tb"><i style="width:${t*10}%"></i></div><span><b>${t}</b>/10</span></div>`}
function stage(){
  const ch=[],pk=S.picks;
  if(pk[0])ch.push(pk[0].tag==='G'?'distribútor':pk[0].tag==='S'?'vlastný e-shop':'licencia');
  if(pk[5])ch.push(pk[5].tag==='G'?'správny kanál':pk[5].tag==='S'?'slovenské komunity':S.m==='J'?'masívna kampaň':'discount');
  return `<div class="stage">${packSVG(S.p,S.m,S.picks)}${ch.length?`<div class="chips">${ch.map(c=>`<span class="chip">${esc(c)}</span>`).join('')}</div>`:''}</div>`;
}
function play(){
  setAcc();const p=P[S.p],m=M[S.m];
  if(S.step>=8)return result();
  const crisis=S.step===7;
  if(!S.order)S.order=shuffle(['S','A','G']);
  let q,opts;
  if(crisis){const c=CR[S.p+S.m];q={title:c.s,theory:'Riadenie rizík'};opts=S.order.map(k=>({k,t:c[k][0]}))}
  else{const r=R[S.step];q={title:r.title,hint:r.hint,theory:r.theory(m)};opts=S.order.map(k=>({k,...r.o[k](p,m)}))}
  const a=S.answered;
  app.innerHTML=bar(`<span>${esc(p.name)} · ${esc(m.city)}</span>`)+`<section class="game">${stampsBar()}${stage()}${trustBar()}
  ${crisis?`<div class="crisis"><small>Kríza · hypotetická situácia</small><span class="tm" id="tm">${S.left}</span><b>${esc(q.title)}</b><small style="text-transform:none;letter-spacing:0">Máš 60 sekúnd. Ak nestihneš, platí najhoršia možnosť.</small></div>`:`<div class="q"><p class="label">Kolo ${S.step} z 6</p><h2>${esc(q.title)}</h2><p>${esc(q.hint)}</p></div>`}
  ${a?fbBlock(a,q):`<div class="opts">${opts.map((o,i)=>`<button class="btn opt" data-pick="${o.k}"><span class="k">${'ABC'[i]}</span><span>${esc(o.t)}</span></button>`).join('')}</div>`}
  </section>`;
  if(crisis&&!a)startTimer();
}
function fbBlock(a,q){
  const cls=a.pts>0?'good':a.pts<0?'bad':'mid';
  const v=a.pts>0?`+${a.pts} · výborná voľba`:a.pts<0?`${a.pts} · toto značke uškodilo`:'0 · kompromis';
  return `<div class="fb ${cls}"><span class="mini">${a.pts>0?'+'+a.pts:a.pts}</span><span class="v">${v}</span><span>${esc(a.fb)}</span><span class="th">Teória: ${esc(q.theory)}</span></div>
  <button class="btn primary cta" data-next="1">${S.step===7?'Získať vízum':'Ďalej'}</button>`;
}
function startTimer(){
  clearInterval(S.timer);
  S.timer=setInterval(()=>{S.left--;const el=document.getElementById('tm');if(el)el.textContent=S.left;
    if(S.left<=0){clearInterval(S.timer);const c=CR[S.p+S.m];const worst=['S','A','G'].reduce((w,k)=>c[k][1]<c[w][1]?k:w,'G');choose(worst,true)}},1000);
}
function choose(k,timeout){
  clearInterval(S.timer);
  const p=P[S.p],m=M[S.m];let o;
  if(S.step===7){const c=CR[S.p+S.m];o={t:c[k][0],pts:c[k][1],fb:(timeout?'Čas vypršal. ':'')+c[k][2]}}
  else o=R[S.step].o[k](p,m);
  S.picks[S.step]={tag:k,pts:o.pts,t:o.t,fb:o.fb};S.answered=S.picks[S.step];play();
}
function next(){S.step++;S.order=null;S.answered=null;S.left=60;play();window.scrollTo({top:0,behavior:'smooth'})}

function result(){
  setAcc();const p=P[S.p],m=M[S.m],t=totals(S.picks),pr=PROF[t.prof],vd=verdict(t.idx),rec=REC[S.p+S.m];
  const code=codeOf(t);
  const labels=['Vstup na trh','Produkt','Obal a názov','Claim','Cena','Kanál a reklama','Pôvod','Kríza'];
  const tagName={G:'Glokalizácia',S:'Štandardizácia',A:'Úplná adaptácia'};
  const sc=t.idx>=80?'':t.idx>=55?'mid':'low';
  app.innerHTML=bar(`<span>${esc(p.name)} · ${esc(m.city)}</span>`)+`<section class="result">
  <section class="page visa-page"><div class="page-head"><span>Vízum · ${esc(m.name)}</span><b>${today()}</b></div>
    <div class="vbody"><div class="photo">${packSVG(S.p,S.m,S.picks,{title:'Tvoj finálny produkt'})}</div>
    <dl class="vf"><div><dt>Držiteľ</dt><dd>${esc(S.name||'Hráč')}</dd></div><div><dt>Produkt</dt><dd>${esc(p.name)}</dd></div><div><dt>Trh</dt><dd>${esc(m.name)}, ${esc(m.city)}</dd></div><div><dt>Profil</dt><dd>${esc(pr[0])}</dd></div><div><dt>Index</dt><dd class="idx">${t.idx}</dd></div></dl></div>
    <div class="vstamp ${sc}">${esc(m.city.toUpperCase())}<b>${esc(vd[0].toUpperCase())}</b>${today()}</div>
    <div class="mrz dark">${mrz('V '+m.city+' '+p.name+' '+(S.name||'HRAC'))}<br>${mrz(code.replace(/-/g,' '))}</div>
  </section>
  <div class="card"><h3>Tvoj finálny produkt</h3><div class="compare"><figure><div class="photo">${packSVG(S.p,S.m,[],{title:'Pôvodný slovenský obal'})}</div><figcaption>Pred: slovenský originál</figcaption></figure><figure class="after"><div class="photo">${packSVG(S.p,S.m,S.picks,{title:'Tvoja verzia pre trh'})}</div><figcaption>Po: tvoja verzia</figcaption></figure></div></div>
  <div class="card prof"><div class="ring" style="--v:${t.idx}"><span>${t.idx}</span></div><div><p class="label" style="margin:0">Strategický profil</p><h3>${esc(pr[0])}</h3><p class="lead" style="font-size:14px">${esc(pr[1])}</p></div></div>
  <div class="card"><h3>${esc(vd[0])}</h3><p class="lead" style="font-size:14px">${esc(vd[1])} Dôvera zákazníka ${t.trust}/10.</p><div class="dims">${t.dims.map(d=>`<div class="dim"><div class="dr"><span>${esc(d[0])}</span><b>${d[1]}</b></div><div class="tb"><i style="width:${d[1]}%"></i></div></div>`).join('')}</div></div>
  <div class="card"><p class="label">Odporúčanie predstavenstva</p><h3>${esc(rec[0])}</h3><p style="margin:8px 0 0">${esc(rec[1])}</p><p class="note">Štandardizovať to, čo tvorí identitu značky, a adaptovať to, čo zákazník vidí a cíti. To je glokalizácia.</p></div>
  ${S.mode==='group'?`<div class="card"><p class="label">Kód do skupinového rebríčka</p><div class="codebox">${esc(code)}</div><p class="fine" style="text-align:center">${esc(S.name)}, nadiktuj kód prezentujúcemu.</p></div>`:''}
  <details class="card"><summary>Prehľad rozhodnutí</summary><ul class="review">${S.picks.map((x,i)=>`<li><span class="tag ${x.tag}">${x.pts>0?'+':''}${x.pts}</span><span><b>${labels[i]}:</b> ${esc(x.t)}<br><span class="muted small" style="color:var(--soft);font-size:13px">${tagName[x.tag]}</span></span></li>`).join('')}</ul></details>
  <div class="card ask"><h2>Prečo sme toto všetko museli meniť?</h2></div>
  <div class="row2"><button class="btn primary" data-again="m">Druhý trh</button><button class="btn ghost" data-again="p">Iný produkt</button></div>
  <button class="link" data-go="home">Na úvod</button></section>`;
}

/* ---------- GROUP BOARD ---------- */
function parseCode(c){const r=/^\s*([FHDT])\s*([JU])\s*-?\s*(\d{1,3})\s*-?\s*(\d)\s*-?\s*([012])\s*$/i.exec(c||'');if(!r)return null;const idx=+r[3];if(idx>100)return null;return {p:r[1].toUpperCase(),m:r[2].toUpperCase(),idx,comm:+r[4],cr:+r[5]}}
function board(msg=''){
  S.m=null;setAcc();app.className='wrap wide';
  const list=group.slice().sort((a,b)=>b.idx-a.idx||a.t-b.t);
  const pod=[list[1],list[0],list[2]];
  const awards=[];
  if(list.length){awards.push(['Najlepší glokalizátor',list[0],`index ${list[0].idx}`]);
    const k=list.slice().sort((a,b)=>b.comm-a.comm||b.idx-a.idx)[0];awards.push(['Kultúrny diplomat',k,`komunikácia ${k.comm}/9`]);
    const c=list.find(x=>x.cr===2);if(c)awards.push(['Krízový manažér',c,'najlepšia reakcia na krízu']);
    Object.values(P).forEach(p=>{const w=list.find(x=>x.p===p.id);if(w)awards.push([`Najlepší: ${p.name}`,w,`${M[w.m].name}, index ${w.idx}`])});}
  app.innerHTML=bar(`<button class="link" data-go="home">Na úvod</button>`)+`<section class="board">
  <div><p class="label">Režim pre prezentujúceho</p><h1 style="font-size:clamp(30px,6vw,46px)">Vyhodnotenie skupiny</h1></div>
  <div class="bgrid">
   ${page('Hraničná kontrola','+',`<h3 style="font-size:20px">Pridať výsledok</h3><form id="gf"><div class="field"><label for="gn">Meno hráča</label><input id="gn" maxlength="24" autocomplete="off" required></div>
    <div class="field"><label for="gc">Kód z víza (napr. FJ-87-6-2)</label><input id="gc" autocomplete="off" autocapitalize="characters" required></div>
    <button class="btn primary" type="submit">Pridať do rebríčka</button><p class="err" id="ge">${esc(msg)}</p></form>
    <p class="fine">Výsledky sa ukladajú len v tomto prehliadači.</p><div id="clr">${list.length?'<button class="link" data-clear="1">Vymazať všetky výsledky</button>':''}</div>`)}
   <div class="card">${list.length?`<div class="podium">${pod.map((x,i)=>{const r=[2,1,3][i];return x?`<div class="pod p${r}"><span class="medal">${r}</span><b>${x.idx}</b><span>${esc(x.name)}</span><span style="opacity:.8;font-size:12px">${esc(P[x.p].name)} · ${esc(M[x.m].city)}</span></div>`:'<div></div>'}).join('')}</div>`:'<p class="lead">Zatiaľ žiadne výsledky. Pridaj prvého hráča.</p>'}</div>
  </div>
  ${awards.length?`<div><h3 style="font-size:20px;margin-bottom:10px">Ceny</h3><div class="awards">${awards.map(a=>`<div class="card award"><span class="seal">${I_AWARD}</span><span><small>${esc(a[0])}</small><b>${esc(a[1].name)}</b><small>${esc(a[2])}</small></span></div>`).join('')}</div></div>`:''}
  ${list.length?`<div class="card" style="overflow-x:auto"><table><thead><tr><th>#</th><th>Hráč</th><th>Produkt</th><th class="hide-s">Trh</th><th class="n">Index</th><th class="n hide-s">Komunikácia</th><th class="hide-s">Kríza</th><th></th></tr></thead><tbody>${list.map((x,i)=>`<tr><td>${i+1}</td><td>${esc(x.name)}</td><td>${esc(P[x.p].name)}</td><td class="hide-s">${esc(M[x.m].name)}</td><td class="n"><b>${x.idx}</b></td><td class="n hide-s">${x.comm}/9</td><td class="hide-s">${['zlá','kompromis','výborná'][x.cr]}</td><td><button class="link" data-del="${x.t}" aria-label="Odstrániť ${esc(x.name)}">Odstrániť</button></td></tr>`).join('')}</tbody></table></div>`:''}
  </section>`;
}

/* ---------- EVENTS ---------- */
app.addEventListener('click',e=>{
  const b=e.target.closest('button');if(!b)return;
  if(b.dataset.go){const g=b.dataset.go;clearInterval(S.timer);
    if(g==='home')home();else if(g==='board')board();else if(g==='product')productView();
    else if(g==='play'){S.step=0;S.picks=[];S.order=null;S.answered=null;S.left=60;play()}window.scrollTo({top:0});return}
  if(b.dataset.mode){S.mode=b.dataset.mode;nameView();return}
  if(b.dataset.skip){S.name='';productView();return}
  if(b.dataset.p){S.p=b.dataset.p;marketView();window.scrollTo({top:0});return}
  if(b.dataset.m){S.m=b.dataset.m;briefView();window.scrollTo({top:0});return}
  if(b.dataset.pick&&!S.answered){choose(b.dataset.pick);return}
  if(b.dataset.next){next();return}
  if(b.dataset.again){if(b.dataset.again==='m'){S.m=S.m==='J'?'U':'J';briefView()}else productView();window.scrollTo({top:0});return}
  if(b.dataset.del){group=group.filter(x=>String(x.t)!==b.dataset.del);store.set(group);board();return}
  if(b.dataset.clear){document.getElementById('clr').innerHTML=`<div class="confirm"><span>Naozaj vymazať všetky výsledky?</span><button class="btn" data-clearyes="1">Áno, vymazať</button><button class="btn ghost" data-clearno="1">Zrušiť</button></div>`;return}
  if(b.dataset.clearyes){group=[];store.set(group);board();return}
  if(b.dataset.clearno){board();return}
});
app.addEventListener('submit',e=>{
  e.preventDefault();
  if(e.target.id==='nf'){S.name=document.getElementById('nm').value.trim();if(S.mode==='group'&&!S.name)return;productView();return}
  if(e.target.id==='gf'){const n=document.getElementById('gn').value.trim(),c=parseCode(document.getElementById('gc').value);
    if(!n)return;if(!c){board('Kód nesedí. Má tvar napríklad FJ-87-6-2.');return}
    group.push({name:n,...c,t:Date.now()});store.set(group);board();document.getElementById('gn').focus()}
});
home();
}
</script>
</body>
</html>
