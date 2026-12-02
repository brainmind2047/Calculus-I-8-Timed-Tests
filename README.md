<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>Sopaan · Calculus I: 8 Timed Tests</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Fraunces:opsz,wght@9..144,500;9..144,700&family=Source+Sans+3:wght@400;600;700&family=IBM+Plex+Mono:wght@500;600&display=swap">
<style>
  html,body{margin:0;} img{max-width:100%;} [hidden]{display:none !important;}
  :root{
    --navy:#16264A; --navy-2:#1F3B6B; --gold:#C79A3E; --gold-soft:#F3E7C9;
    --paper:#FBF9F4; --paper-2:#F1EAD8; --card:#FFFFFF;
    --ink:#211E1A; --ink-soft:#655D4C; --rule:#E4DCC8;
    --success:#2E8B57; --success-soft:#E1F2E7;
    --danger:#BF4B45; --danger-soft:#FAE3E1;
    --locked:#C7BEA9;
    --focus:#1F3B6B;
    --accent-text:#1F3B6B; --retry-text:#8A661F;
    color-scheme:light;
  }
  @media (prefers-color-scheme: dark){
    :root:not([data-theme="light"]){
      --navy:#0E1830; --navy-2:#16264A; --gold:#E0B75B; --gold-soft:#3A2F16;
      --paper:#141210; --paper-2:#1C1914; --card:#1C1914;
      --ink:#EDE7DA; --ink-soft:#B2A996; --rule:#3A342A;
      --success:#7BC79A; --success-soft:#1B2E22;
      --danger:#E38884; --danger-soft:#331D1B;
      --locked:#4A4436;
      --focus:#E0B75B;
      --accent-text:#E0B75B; --retry-text:#E0B75B;
      color-scheme:dark;
    }
  }
  :root[data-theme="dark"]{
    --navy:#0E1830; --navy-2:#16264A; --gold:#E0B75B; --gold-soft:#3A2F16;
    --paper:#141210; --paper-2:#1C1914; --card:#1C1914;
    --ink:#EDE7DA; --ink-soft:#B2A996; --rule:#3A342A;
    --success:#7BC79A; --success-soft:#1B2E22;
    --danger:#E38884; --danger-soft:#331D1B;
    --locked:#4A4436;
    --focus:#E0B75B;
    --accent-text:#E0B75B; --retry-text:#E0B75B;
    color-scheme:dark;
  }

  *{box-sizing:border-box;}
  body{background:var(--paper); color:var(--ink); font-family:'Source Sans 3',-apple-system,'Segoe UI',sans-serif; padding-inline:0; padding-block:0;}
  h1,h2,h3{font-family:'Fraunces',Georgia,serif; text-wrap:balance; margin:0;}
  .num{font-family:'IBM Plex Mono',ui-monospace,monospace; font-variant-numeric:tabular-nums;}

  header.brand{
    background:linear-gradient(155deg,var(--navy) 0%, var(--navy-2) 100%);
    color:#F4EFDF; padding-block:calc(20px + env(safe-area-inset-top,0px)) 18px; padding-inline:20px;
  }
  .brand-row{display:flex; align-items:center; gap:12px; max-width:900px; margin:0 auto;}
  .crest{
    width:42px; height:42px; border-radius:10px; background:var(--gold); color:var(--navy);
    display:flex; align-items:center; justify-content:center; font-family:'Fraunces',serif; font-weight:700; font-size:18px; flex-shrink:0;
  }
  .brand-name{font-size:12px; letter-spacing:.08em; text-transform:uppercase; color:var(--gold); font-weight:700;}
  .series-name{font-size:19px; font-weight:700; font-family:'Fraunces',serif;}
  .chapter-eyebrow{max-width:900px; margin:14px auto 0; font-size:12px; letter-spacing:.06em; text-transform:uppercase; color:#AEB9D6;}
  .chapter-title{font-size:28px; max-width:900px; margin:2px auto 0;}
  .chapter-sub{font-size:14.5px; color:var(--gold); font-weight:700; max-width:900px; margin:3px auto 0;}

  .chapter-progress{max-width:900px; margin:14px auto 0; display:flex; align-items:center; gap:10px;}
  .cp-track{flex:1; height:6px; border-radius:99px; background:rgba(255,255,255,.18); overflow:hidden;}
  .cp-fill{height:100%; background:var(--gold); border-radius:99px; transition:width .3s ease;}
  .cp-label{font-size:11.5px; color:#CFD7EA; white-space:nowrap;}

  .tabbar{position:sticky; top:env(safe-area-inset-top,0px); z-index:15; background:var(--paper); border-bottom:1px solid var(--rule); overflow-x:auto; white-space:nowrap;}
  .tabbar-inner{max-width:900px; margin:0 auto; display:flex; padding-inline:16px;}
  .tab-btn{font-family:inherit; font-size:14px; font-weight:600; color:var(--ink-soft); background:none; border:none; padding:13px 16px; cursor:pointer; position:relative; flex-shrink:0;}
  .tab-btn.active{color:var(--accent-text);}
  .tab-btn.active::after{content:''; position:absolute; left:12px; right:12px; bottom:0; height:3px; background:var(--gold); border-radius:3px 3px 0 0;}
  .tab-count{font-size:11px; color:var(--ink-soft); margin-left:5px;}

  .slide-progress{max-width:900px; margin:0 auto; padding:10px 16px 0; display:flex; align-items:center; gap:10px;}
  .sp-track{flex:1; height:5px; border-radius:99px; background:var(--rule); overflow:hidden;}
  .sp-fill{height:100%; background:var(--accent-text); border-radius:99px; transition:width .3s ease;}
  .sp-label{font-size:12px; color:var(--ink-soft); white-space:nowrap; font-weight:600;}

  .wrap{max-width:900px; margin:0 auto; padding:16px 16px calc(110px + env(safe-area-inset-bottom,0px));}

  .qcard{background:var(--card); border:1px solid var(--rule); border-radius:14px; padding:18px;}
  .qhead{display:flex; align-items:flex-start; gap:10px; margin-bottom:10px;}
  .qnum{width:32px; height:32px; border-radius:8px; background:var(--gold-soft); color:var(--accent-text); display:flex; align-items:center; justify-content:center; font-weight:700; font-family:'Fraunces',serif; flex-shrink:0; font-size:14px;}
  .qtext{font-size:16px; line-height:1.55; flex:1;}
  .qtag{font-size:10.5px; color:var(--gold); background:var(--gold-soft); padding:2px 7px; border-radius:99px; font-weight:700; margin-left:6px; white-space:nowrap;}
  .marks-pill{font-size:11px; font-weight:700; color:var(--ink-soft); border:1px solid var(--rule); padding:3px 9px; border-radius:99px; margin-left:auto; flex-shrink:0; white-space:nowrap;}
  .step-badge{font-size:11px; font-weight:700; color:var(--accent-text); background:var(--paper-2); border:1px solid var(--rule); padding:3px 9px; border-radius:99px; display:inline-block; margin-bottom:12px;}

  .options{display:flex; flex-direction:column; gap:8px; margin-top:10px;}
  .opt{display:flex; align-items:center; gap:10px; padding:11px 12px; border:1.5px solid var(--rule); border-radius:10px; cursor:pointer; font-size:15px; background:var(--paper);}
  .opt input{accent-color:var(--navy-2);}
  .opt.is-correct{border-color:var(--success); background:var(--success-soft);}
  .opt.is-wrong{border-color:var(--danger); background:var(--danger-soft);}
  .opt.locked{cursor:not-allowed;}

  .subpart-label{font-weight:700; font-size:12.5px; color:var(--accent-text); text-transform:uppercase; letter-spacing:.03em; margin:14px 0 6px;}
  .or-divider{text-align:center; font-size:11px; font-weight:700; letter-spacing:.08em; color:var(--ink-soft); margin:8px 0;}

  .steps{display:flex; flex-direction:column; gap:10px;}
  .step-line{font-size:14.5px; line-height:1.9; background:var(--paper); border:1px dashed var(--rule); border-radius:10px; padding:9px 12px;}
  .step-line.resolved{opacity:.9;}
  .blank-input{font-family:'IBM Plex Mono',monospace; font-size:14px; border:1.5px solid var(--rule); border-radius:6px; padding:3px 8px; width:120px; background:var(--card); color:var(--ink); margin:0 2px;}
  .blank-input:focus{outline:none; border-color:var(--focus); box-shadow:0 0 0 3px var(--gold-soft);}
  .blank-input.is-correct{border-color:var(--success); background:var(--success-soft);}
  .blank-input.is-wrong{border-color:var(--danger); background:var(--danger-soft);}
  .blank-input[disabled]{opacity:.85;}
  .reveal-note{font-size:12px; color:var(--danger); padding-left:2px; margin-top:-2px;}

  .feedback{font-size:13.5px; padding:10px 12px; border-radius:9px; margin-top:14px; display:none;}
  .feedback.show{display:block;}
  .feedback.ok{background:var(--success-soft); color:var(--success);}
  .feedback.retry{background:var(--gold-soft); color:var(--retry-text);}
  .feedback.reveal{background:var(--danger-soft); color:var(--danger);}
  .feedback.err{background:var(--danger-soft); color:var(--danger);}
  .attempts-dots{display:inline-flex; gap:4px; margin-left:2px;}
  .attempts-dots span{width:6px; height:6px; border-radius:50%; background:var(--ink-soft); opacity:.3; display:inline-block;}
  .attempts-dots span.used{opacity:1; background:var(--danger);}

  .ar-box{background:var(--paper-2); border-radius:10px; padding:10px 12px; margin-bottom:12px; font-size:13px; color:var(--ink-soft);}

  .navbar{
    position:fixed; left:0; right:0; bottom:0; z-index:30; background:var(--paper);
    border-top:1px solid var(--rule); padding:10px 16px calc(10px + env(safe-area-inset-bottom,0px));
  }
  .navbar-inner{max-width:900px; margin:0 auto; display:flex; gap:8px; flex-wrap:wrap; align-items:center;}
  .btn{font-family:inherit; font-size:13.5px; font-weight:700; padding:10px 14px; border-radius:9px; border:1.5px solid var(--rule); background:var(--card); color:var(--ink); cursor:pointer;}
  .btn:hover{border-color:var(--navy-2);}
  .btn:disabled{opacity:.4; cursor:not-allowed;}
  .btn-primary{background:var(--navy-2); color:#fff; border-color:var(--navy-2);}
  .navbar .spacer{flex:1;}

  .fab{position:fixed; right:16px; bottom:calc(74px + env(safe-area-inset-bottom,0px)); background:var(--gold); color:var(--navy); border:none; border-radius:999px; padding:11px 16px; font-family:inherit; font-weight:700; font-size:13px; display:flex; align-items:center; gap:7px; cursor:pointer; box-shadow:0 6px 16px rgba(0,0,0,.18); z-index:35;}
  .fab-badge{background:rgba(255,255,255,.55); border-radius:99px; padding:1px 7px; font-size:11px;}

  .overlay{position:fixed; inset:0; background:rgba(20,18,14,.45); z-index:50; display:none; align-items:flex-end; justify-content:center;}
  .overlay.show{display:flex;}
  .palette{background:var(--card); width:min(480px,100%); max-height:78vh; overflow-y:auto; border-radius:18px 18px 0 0; padding:18px 18px calc(18px + env(safe-area-inset-bottom,0px)); border:1px solid var(--rule); border-bottom:none;}
  @media (min-width:640px){ .overlay{align-items:center;} .palette{border-radius:18px; border-bottom:1px solid var(--rule); max-height:74vh;} }
  .palette-head{display:flex; align-items:center; justify-content:space-between; margin-bottom:6px;}
  .palette-head h2{font-size:16px;}
  .palette-close{background:none; border:none; font-size:20px; color:var(--ink-soft); cursor:pointer; padding:4px;}
  .palette-legend{display:flex; gap:12px; flex-wrap:wrap; font-size:11px; color:var(--ink-soft); margin:10px 0 14px;}
  .palette-legend span{display:inline-flex; align-items:center; gap:5px;}
  .dot{width:9px; height:9px; border-radius:50%; display:inline-block;}
  .dot.correct{background:var(--success);} .dot.revealed{background:var(--danger);}
  .dot.skipped{background:var(--gold);} .dot.locked{background:var(--locked);}
  .dot.current{background:var(--navy-2);}
  .chip-grid{display:grid; grid-template-columns:repeat(auto-fill,minmax(48px,1fr)); gap:8px;}
  .chip{border:1.5px solid var(--rule); border-radius:9px; padding:8px 4px; text-align:center; font-family:'IBM Plex Mono',monospace; font-size:12.5px; font-weight:600; cursor:pointer; background:var(--paper); color:var(--ink);}
  .chip[data-status="correct"]{border-color:var(--success); background:var(--success-soft); color:var(--success);}
  .chip[data-status="revealed"]{border-color:var(--danger); background:var(--danger-soft); color:var(--danger);}
  .chip[data-status="skipped"]{border-color:var(--gold); background:var(--gold-soft); color:var(--retry-text);}
  .chip[data-status="locked"]{border-color:var(--rule); color:var(--locked); cursor:not-allowed; background:var(--paper-2);}
  .chip[data-status="current"]{outline:2px solid var(--navy-2); outline-offset:1px;}

  .toast{position:fixed; left:50%; bottom:calc(140px + env(safe-area-inset-bottom,0px)); transform:translateX(-50%); background:var(--ink); color:var(--paper); padding:9px 16px; border-radius:99px; font-size:13px; opacity:0; pointer-events:none; transition:opacity .25s ease; z-index:60;}
  .toast.show{opacity:1;}

  .done-card{text-align:center; padding:36px 20px;}
  .done-card .big{font-size:38px; margin-bottom:6px;}
  .score-pills{display:flex; gap:10px; justify-content:center; flex-wrap:wrap; margin:16px 0;}
  .score-pill{padding:8px 16px; border-radius:99px; font-size:13px; font-weight:700;}

  footer.brandfoot{max-width:900px; margin:14px auto 0; padding:0 16px calc(110px + env(safe-area-inset-bottom,0px)); text-align:center; font-size:12px; color:var(--ink-soft);}

  .mode-pill{font-family:inherit; font-size:12.5px; font-weight:700; color:var(--navy); background:var(--gold); border:none; border-radius:99px; padding:6px 14px; cursor:pointer; margin-top:12px; display:inline-flex; align-items:center; gap:6px;}
  .mode-pick{display:flex; flex-direction:column; gap:14px; padding:8px 0 24px;}
  .mode-card{background:var(--card); border:1.5px solid var(--rule); border-radius:16px; padding:22px; cursor:pointer; text-align:left;}
  .mode-card:hover{border-color:var(--navy-2);}
  .mode-card .mode-icon{font-size:26px; margin-bottom:8px;}
  .mode-card h3{font-size:18px; margin-bottom:6px;}
  .mode-card p{font-size:13.5px; color:var(--ink-soft); line-height:1.5; margin:0;}
  .quiz-hint{font-size:12.5px; color:var(--ink-soft); background:var(--paper-2); border-radius:9px; padding:8px 12px; margin-bottom:14px;}
  .review-row{border:1px solid var(--rule); border-radius:10px; padding:11px 13px; margin-bottom:10px;}
  .review-tag{font-size:11.5px; font-weight:700; margin-bottom:4px; display:block;}
  .review-tag.ok{color:var(--success);} .review-tag.bad{color:var(--danger);} .review-tag.na{color:var(--ink-soft);}
  .review-q{font-size:13.5px; margin-bottom:6px; color:var(--ink-soft);}
  .review-ans{font-size:13px; margin-bottom:2px;}

  .who-row{max-width:900px; margin:12px auto 0; display:flex; flex-wrap:wrap; gap:8px; align-items:center;}
  .who-row .mode-pill{margin-top:0;}
  .who{display:inline-flex; flex-wrap:wrap; align-items:center; gap:6px; font-size:12.5px; color:#CFD7EA;}
  .who b{color:#F4EFDF;}
  .who button{font-family:inherit; font-size:12px; font-weight:700; color:#F4EFDF; background:rgba(255,255,255,.12); border:1px solid rgba(255,255,255,.22); border-radius:99px; padding:5px 11px; cursor:pointer;}
  .who button:hover{background:rgba(255,255,255,.2);}
  .login-card{max-width:460px; margin:8px auto 0; background:var(--card); border:1px solid var(--rule); border-radius:16px; padding:22px;}
  .login-card h2{font-size:21px; margin-bottom:4px;}
  .login-card p.lead{font-size:13.5px; color:var(--ink-soft); margin:0 0 16px; line-height:1.5;}
  .fld{display:flex; flex-direction:column; gap:5px; margin-bottom:12px;}
  .fld label{font-size:12px; font-weight:700; letter-spacing:.04em; text-transform:uppercase; color:var(--ink-soft);}
  .fld input{font-family:inherit; font-size:15px; padding:10px 12px; border:1.5px solid var(--rule); border-radius:9px; background:var(--paper); color:var(--ink);}
  .fld input:focus{outline:none; border-color:var(--focus); box-shadow:0 0 0 3px var(--gold-soft);}
  .fld-row{display:grid; grid-template-columns:1fr 1fr; gap:10px;}
  .login-err{font-size:13px; color:var(--danger); background:var(--danger-soft); border-radius:8px; padding:8px 10px; margin-bottom:12px;}
  .login-note{font-size:12px; color:var(--ink-soft); margin-top:12px; line-height:1.5;}
  .known{margin:0 0 16px; display:flex; flex-direction:column; gap:6px;}
  .known-label{font-size:12px; font-weight:700; letter-spacing:.04em; text-transform:uppercase; color:var(--ink-soft);}
  .known-btn{display:flex; justify-content:space-between; align-items:center; gap:10px; text-align:left; font-family:inherit; font-size:14.5px; padding:10px 12px; border:1.5px solid var(--rule); border-radius:10px; background:var(--paper); color:var(--ink); cursor:pointer;}
  .known-btn:hover{border-color:var(--navy-2);}
  .known-btn small{font-size:12px; color:var(--ink-soft);}
  .rec-card{background:var(--card); border:1px solid var(--rule); border-radius:14px; padding:18px; margin-bottom:14px;}
  .rec-card h2{font-size:19px; margin-bottom:10px;}
  .rec-card h3{font-size:15px; margin:4px 0 8px;}
  .rec-table-wrap{overflow-x:auto;}
  .rec-table{width:100%; border-collapse:collapse; font-size:13.5px; font-variant-numeric:tabular-nums;}
  .rec-table th{text-align:left; font-size:11.5px; text-transform:uppercase; letter-spacing:.04em; color:var(--ink-soft); padding:6px 8px; border-bottom:1px solid var(--rule); white-space:nowrap;}
  .rec-table td{padding:8px; border-bottom:1px solid var(--rule); white-space:nowrap;}
  .rec-bar{display:inline-block; width:70px; height:6px; border-radius:99px; background:var(--rule); overflow:hidden; vertical-align:middle; margin-right:6px;}
  .rec-bar i{display:block; height:100%; background:var(--success);}
  .rec-empty{font-size:13.5px; color:var(--ink-soft);}
  .sec-sub{max-width:900px; margin:0 auto; padding:10px 16px 0; font-size:12.5px; font-weight:700; color:var(--accent-text); letter-spacing:.02em;}
  .opt{flex-wrap:wrap;}
  .opt-l{font-family:'IBM Plex Mono',monospace; font-size:13px; font-weight:600; color:var(--ink-soft);}
  .opt-t{flex:1; min-width:0;}
  .opt.is-chosen:not(.is-correct):not(.is-wrong){border-color:var(--navy-2); background:var(--gold-soft);}
  .opt-tag{font-size:11px; font-weight:700; padding:2px 8px; border-radius:99px; background:var(--card); border:1px solid currentColor; white-space:nowrap;}
  .opt.is-correct .opt-tag{color:var(--success);} .opt.is-wrong .opt-tag{color:var(--danger);} .opt.is-chosen:not(.is-correct):not(.is-wrong) .opt-tag{color:var(--accent-text);}
  .chosen{font-size:13.5px; margin-top:10px; padding:8px 12px; border-radius:9px;}
  .chosen.ok{background:var(--success-soft); color:var(--success);} .chosen.bad{background:var(--danger-soft); color:var(--danger);}
  .chosen + .chosen{margin-top:6px;}
  .solution{margin-top:14px; border:1px solid var(--rule); border-left:4px solid var(--gold); background:var(--paper-2); border-radius:10px; padding:12px 14px;}
  .sol-h{font-family:'Fraunces',Georgia,serif; font-weight:700; font-size:14px; color:var(--accent-text); margin-bottom:6px;}
  .sol-line{font-size:14.5px; line-height:1.7;}
  .rev-sol summary{cursor:pointer; font-size:12.5px; font-weight:700; color:var(--accent-text); margin-top:6px;}
  .rev-sol .solution{margin-top:8px;}
  .chapter-credit{max-width:900px; margin:4px auto 0; font-size:12px; color:#CFD7EA;}
  footer.brandfoot a{color:inherit;}
  .blank-input.wide{width:260px; max-width:100%; font-family:'Source Sans 3',sans-serif;}
  .blank-input.expr{width:170px; max-width:100%;}
  /*fix-layout*/ .cp-fill,.sp-fill{width:0;} .fld{min-width:0;} .fld input{width:100%; min-width:0; box-sizing:border-box;}
  .fig{margin:6px 0 10px; display:flex; justify-content:center;}
  .figsvg{width:100%; max-width:340px; height:auto; overflow:visible;}
  .figsvg .ln,.figsvg .arm{stroke:var(--ink); stroke-width:1.6; fill:none;}
  .figsvg .arm{stroke:var(--accent-text); stroke-width:2;}
  .figsvg .pt{fill:var(--ink);}
  .figsvg .lb{fill:var(--ink); font:600 13px 'Source Sans 3',sans-serif;}
  .figsvg .al{fill:var(--accent-text); font:700 12px 'Source Sans 3',sans-serif;}
  .figsvg .wg{fill:var(--gold-soft); stroke:var(--gold); stroke-width:1.2;}
  .figsvg .wg2{fill:rgba(199,154,62,.35); stroke:var(--gold); stroke-width:1.2;}
  .figsvg .ra{fill:none; stroke:var(--ink); stroke-width:1.2;}
  .figsvg .ahd{fill:var(--ink);}
  .figsvg .pr{fill:var(--paper-2); stroke:var(--ink-soft); stroke-width:1.2;}
  .figsvg .tk{stroke:var(--ink-soft); stroke-width:.8;}
  .figsvg .po{fill:var(--ink); font:600 8.5px 'IBM Plex Mono',monospace;}
  .figsvg .pi{fill:var(--danger); font:600 7.5px 'IBM Plex Mono',monospace;}
  .figsvg .sh{fill:var(--gold-soft); stroke:var(--ink); stroke-width:1.5; stroke-linejoin:round;}
  .figsvg .sh2{fill:rgba(199,154,62,.38); stroke:var(--ink); stroke-width:1.5; stroke-linejoin:round;}
  .figsvg .sh3{fill:rgba(199,154,62,.22); stroke:var(--ink); stroke-width:1.5; stroke-linejoin:round;}
  .figsvg .none{fill:none;}
  .figsvg .hid{stroke-dasharray:5 4; fill:none;}
  .figsvg .tick{stroke:var(--ink); stroke-width:1.4; fill:none;}
  .figsvg .shd{fill:var(--accent-text); fill-opacity:.55;}
  .figsvg .cell{fill:var(--card); stroke:var(--ink); stroke-width:1.1;}
  .figsvg .dr{fill:var(--danger);} .figsvg .dw{fill:var(--card); stroke:var(--ink); stroke-width:1.2;}
  .figsvg .dotfill{fill:var(--danger);}
  .tt{border-collapse:collapse; font-size:13.5px; margin:4px auto; font-variant-numeric:tabular-nums;} .tt th,.tt td{border:1px solid var(--rule); padding:4px 9px; text-align:left;} .tt th{background:var(--paper-2); font-weight:700;} .ttw{overflow-x:auto; max-width:100%;}
  .fq{display:inline-flex; flex-direction:column; vertical-align:middle; text-align:center; font-size:.82em; line-height:1.12; margin:0 2px;}
  .fq>span:first-child{border-bottom:1.5px solid currentColor; padding:0 2px;}
  .fq>span:last-child{padding:0 2px;}
  .mx{white-space:nowrap;}
  .blank-input.fr{width:110px;}
  @media (prefers-reduced-motion:reduce){ *{transition:none !important;} }
.datline{display:block;margin-top:8px;padding:8px 10px;border-radius:8px;background:var(--paper-2);font:500 14px/1.7 'IBM Plex Mono',monospace;word-spacing:2px;overflow-wrap:anywhere;}

  .theory{display:flex;flex-direction:column;gap:16px;padding-bottom:40px;}
  .hub{display:grid;grid-template-columns:1fr;gap:12px;}
  @media (min-width:640px){ .hub{grid-template-columns:repeat(3,1fr);} }
  .hub-card{background:var(--card);border:1px solid var(--rule);border-radius:14px;padding:16px;display:flex;flex-direction:column;gap:8px;}
  .hub-card h3{font-family:'Fraunces',serif;font-size:18px;margin:0;color:var(--accent-text);}
  .hub-card p{margin:0;font-size:14px;color:var(--ink-soft);line-height:1.5;}
  .hub-btns{display:flex;flex-wrap:wrap;gap:8px;margin-top:auto;}
  .hub-btn{min-height:40px;border:1.5px solid var(--rule);background:var(--paper-2);color:var(--ink);border-radius:10px;padding:8px 12px;font:600 14px 'Source Sans 3',sans-serif;cursor:pointer;text-align:left;}
  .hub-btn:hover{border-color:var(--gold);}
  .hub-btn.primary{background:var(--navy);color:#F4EFDF;border-color:var(--navy);}
  .note{background:var(--card);border:1px solid var(--rule);border-radius:14px;padding:18px;scroll-margin-top:120px;}
  .note h2{font-family:'Fraunces',serif;font-size:22px;margin:0 0 4px;color:var(--ink);}
  .note .lt{font-size:13.5px;color:var(--ink-soft);margin:0 0 12px;}
  .note .lt b{color:var(--accent-text);}
  .note h4{font:700 15px 'Source Sans 3',sans-serif;margin:16px 0 6px;color:var(--accent-text);}
  .note p,.note li{font-size:15.5px;line-height:1.6;}
  .note ul{padding-left:20px;margin:6px 0;}
  .keybox{background:var(--gold-soft);border-left:4px solid var(--gold);border-radius:8px;padding:10px 12px;margin:10px 0;font-size:15px;line-height:1.6;}
  .keybox b{color:var(--ink);}
  .ex{background:var(--paper-2);border-radius:10px;padding:12px;margin:10px 0;}
  .ex .exh{font-family:'Fraunces',serif;font-weight:700;color:var(--accent-text);margin-bottom:4px;}
  .ex .exl{font-size:15px;line-height:1.7;}
  .ttab{width:100%;border-collapse:collapse;font-size:14.5px;margin:8px 0;}
  .ttab th,.ttab td{border:1px solid var(--rule);padding:7px 8px;text-align:left;vertical-align:top;}
  .ttab th{background:var(--paper-2);}
  .tscroll{overflow-x:auto;}
  .mono{font-family:'IBM Plex Mono',monospace;font-size:.92em;}
  @media (max-width:480px){ .ttab{font-size:13.5px;} .ttab th,.ttab td{padding:6px;} }
  .note .figsvg{max-width:100%;height:auto;display:block;margin:8px auto;}


  .rep-top{display:flex;flex-wrap:wrap;gap:18px;align-items:center;justify-content:center;margin-top:8px;}
  .rep-legend{flex:1;min-width:220px;display:flex;flex-direction:column;gap:8px;}
  .rep-cap{font:700 13px 'Source Sans 3',sans-serif;color:var(--ink-soft);text-transform:uppercase;letter-spacing:.05em;}
  .rep-li{display:flex;align-items:center;gap:6px;font-size:15px;}
  .rep-n{margin-left:auto;white-space:nowrap;padding-left:8px;font-family:'IBM Plex Mono',monospace;font-weight:600;}
  .sw{display:inline-block;width:12px;height:12px;border-radius:3px;flex:none;}
  .rep-grid{display:grid;grid-template-columns:1fr;gap:12px;}
  @media (min-width:640px){ .rep-grid{grid-template-columns:1fr 1fr;} }
  .rep-card{background:var(--card);border:1px solid var(--rule);border-radius:14px;padding:14px;display:flex;flex-direction:column;gap:10px;}
  .rep-h{display:flex;align-items:center;gap:8px;font:700 16px 'Source Sans 3',sans-serif;}
  .crit{display:inline-grid;place-items:center;width:28px;height:28px;border-radius:50%;color:var(--card);font:700 15px Fraunces,serif;flex:none;}
  .rep-row{display:flex;gap:14px;align-items:center;}
  .rep-stats{display:flex;flex-direction:column;gap:5px;font-size:14.5px;}
  .rep-stats div{display:flex;align-items:center;gap:6px;}
  .rep-lvl{margin-top:4px;color:var(--accent-text);} .rep-lvl span{color:var(--ink-soft);font-size:13px;}
  .rep-note{font-size:13px;color:var(--ink-soft);}


  .skip-chips{display:flex;flex-wrap:wrap;gap:8px;justify-content:center;margin:12px 0;}
  .skip-chips .chip{min-width:48px;min-height:40px;cursor:pointer;border:1.5px solid var(--gold);background:var(--gold-soft);color:var(--retry-text);border-radius:10px;font:600 14px 'IBM Plex Mono',monospace;}
  .skip-btns{display:flex;flex-wrap:wrap;gap:10px;justify-content:center;margin-top:12px;}


  .kb-toggle{border:none;background:transparent;font-size:15px;cursor:pointer;padding:0 2px;vertical-align:middle;opacity:.7;}
  .vkb{position:fixed;left:0;right:0;bottom:0;z-index:80;background:var(--paper-2);border-top:1px solid var(--rule);box-shadow:0 -6px 20px rgba(0,0,0,.12);padding:6px 6px 8px;display:none;}
  .vkb.show{display:block;}
  .vkb-top{display:flex;justify-content:space-between;align-items:center;max-width:640px;margin:0 auto 4px;font:600 12px 'Source Sans 3',sans-serif;color:var(--ink-soft);}
  .vkb-link{border:none;background:none;color:var(--accent-text);font:600 12px 'Source Sans 3',sans-serif;cursor:pointer;text-decoration:underline;}
  .vkb-row{display:flex;gap:5px;max-width:640px;margin:0 auto 5px;}
  .vkb-k{flex:1;min-height:42px;border:1px solid var(--rule);border-radius:8px;background:var(--card);color:var(--ink);font:600 17px 'IBM Plex Mono',monospace;cursor:pointer;padding:0;}
  .vkb-k.fn{font:600 13px 'Source Sans 3',sans-serif;background:var(--gold-soft);}
  .vkb-k.done{background:var(--navy);color:#F4EFDF;border-color:var(--navy);}
  .vkb-k:active{transform:scale(.96);}
  body.kb-open .wrap{padding-bottom:360px;}
  body.kb-open .fab{display:none;}
  .tool-bar{display:flex;gap:8px;flex-wrap:wrap;margin:-4px 0 10px;}
  .tool-btn{min-height:36px;border:1.5px solid var(--gold);background:var(--gold-soft);color:var(--ink);border-radius:18px;padding:4px 12px;font:600 13.5px 'Source Sans 3',sans-serif;cursor:pointer;}
  .tool-panel{position:fixed;z-index:85;background:var(--card);border:1px solid var(--rule);border-radius:14px;box-shadow:0 10px 30px rgba(0,0,0,.25);display:none;}
  .tool-panel.show{display:block;}
  .tp-head{display:flex;align-items:center;gap:8px;padding:8px 10px;border-bottom:1px solid var(--rule);font:600 14px 'Source Sans 3',sans-serif;}
  .tp-note{font-size:12px;color:var(--ink-soft);font-weight:500;}
  .tp-x{margin-left:auto;border:1px solid var(--rule);background:var(--paper-2);color:var(--ink);border-radius:8px;min-height:32px;padding:2px 10px;cursor:pointer;font:600 13px 'Source Sans 3',sans-serif;}
  .tp-x + .tp-x{margin-left:0;}
  .calc{right:12px;bottom:84px;width:min(330px,calc(100vw - 24px));}
  body.calc-open .wrap{padding-bottom:440px;}
  body.calc-open .fab{display:none;}
  @media (max-width:640px){ .calc{left:6px;right:6px;width:auto;} .calc-keys button{min-height:36px;} }
  .calc-disp{padding:8px 12px;text-align:right;background:var(--paper-2);}
  .calc-expr{font:500 13px 'IBM Plex Mono',monospace;color:var(--ink-soft);min-height:18px;word-break:break-all;}
  .calc-res{font:600 24px 'IBM Plex Mono',monospace;color:var(--ink);word-break:break-all;}
  .calc-keys{display:grid;grid-template-columns:repeat(6,1fr);gap:5px;padding:8px;}
  .calc-keys button{min-height:40px;border:1px solid var(--rule);border-radius:8px;background:var(--card);color:var(--ink);font:600 14px 'IBM Plex Mono',monospace;cursor:pointer;padding:0;}
  .calc-keys button.fn{background:var(--gold-soft);font-family:'Source Sans 3',sans-serif;font-size:13px;}
  .calc-keys button.eq{grid-column:span 2;background:var(--navy);color:#F4EFDF;border-color:var(--navy);}
  .desmos{left:50%;top:50%;transform:translate(-50%,-50%);width:min(760px,calc(100vw - 16px));height:min(560px,calc(100vh - 90px));flex-direction:column;}
  .desmos.show{display:flex;}
  #desmosBox{flex:1;min-height:0;border-radius:0 0 14px 14px;overflow:hidden;}
  .desmos-msg{padding:24px;text-align:center;color:var(--ink-soft);}
  .chip[data-status="skipped"]{cursor:pointer;}
  .chip[data-status="answered"]{border-color:var(--accent-text);color:var(--accent-text);}


  button.crest-home{border:none;padding:0;position:relative;cursor:pointer;transition:transform .15s ease;}
  button.crest-home:hover,button.crest-home:focus-visible{transform:scale(1.06);outline:2px solid var(--gold);outline-offset:2px;}
  .crest-h{position:absolute;right:-7px;bottom:-7px;width:18px;height:18px;border-radius:50%;background:#F4EFDF;color:var(--navy);font:700 12px/18px 'Source Sans 3',sans-serif;text-align:center;box-shadow:0 1px 3px rgba(0,0,0,.3);}
  .brand .brand-row{position:relative;}
  .bmasw{position:absolute;left:50%;top:50%;transform:translate(-50%,-50%);display:flex;flex-shrink:0;white-space:nowrap;align-items:center;gap:6px;background:rgba(255,255,255,.12);border:1px solid rgba(255,255,255,.25);border-radius:99px;padding:5px 14px;color:#F4EFDF;}
  .bmasw-ic{font-size:16px;} .bmasw-t{font:600 20px 'IBM Plex Mono',monospace;letter-spacing:.02em;min-width:62px;text-align:center;}
  .bmasw-b{border:none;background:rgba(255,255,255,.18);color:#F4EFDF;border-radius:50%;width:30px;height:30px;cursor:pointer;font-size:13px;}
  .bmasw.off{display:none;}
  @media (max-width:560px){ .bmasw{position:static;transform:none;margin-left:auto;padding:4px 5px 4px 8px;gap:4px;} .bmasw-ic{display:none;} .bmasw-t{font-size:16px;min-width:48px;} .bmasw-b{width:26px;height:26px;} .brand .series-name{font-size:15px;} .brand .brand-name{font-size:10.5px;} .brand .brand-row>div:not(.bmasw){min-width:0;} }
  .bmasw-done{font:600 15px 'IBM Plex Mono',monospace;color:var(--accent-text);margin:4px 0 8px;}
  .sp-fab{position:fixed;left:14px;bottom:84px;z-index:60;border:1.5px solid var(--navy-2);background:var(--card);color:var(--ink);border-radius:99px;padding:9px 14px;font:700 14px 'Source Sans 3',sans-serif;box-shadow:0 4px 14px rgba(0,0,0,.15);cursor:pointer;}
  .sp-fab.on{background:var(--navy);color:#F4EFDF;}
  body.kb-open .sp-fab{display:none;}
  .sp-canvas{position:absolute;z-index:55;display:none;touch-action:none;cursor:crosshair;}
  .sp-canvas.passive{pointer-events:none;cursor:default;}
  .sp-bar{position:fixed;top:8px;left:8px;right:8px;margin:0 auto;width:max-content;z-index:90;display:none;align-items:center;gap:6px;background:var(--card);border:1px solid var(--rule);border-radius:14px;padding:6px 8px;box-shadow:0 6px 20px rgba(0,0,0,.2);max-width:calc(100vw - 16px);flex-wrap:wrap;justify-content:center;}
  .sp-lbl{font:700 13px 'Source Sans 3',sans-serif;color:var(--ink-soft);margin-right:2px;}
  .sp-pen,.sp-tool{width:38px;height:38px;border-radius:10px;border:1.5px solid var(--rule);background:var(--paper);cursor:pointer;display:inline-flex;align-items:center;justify-content:center;font-size:17px;padding:0;color:var(--ink);}
  .sp-pen i{width:20px;height:20px;border-radius:50%;display:block;}
  .sp-pen.on,.sp-tool.on{border-color:var(--navy-2);box-shadow:0 0 0 3px var(--gold-soft);}
  @media (max-width:560px){ .sp-lbl{display:none;} .sp-pen,.sp-tool{width:34px;height:34px;} .sp-fab span{display:none;} }

  /* larger reading sizes */
  .chapter-eyebrow{font-size:13.5px;}
  .chapter-title{font-size:36px;line-height:1.15;}
  .chapter-sub{font-size:16.5px;}
  .tab-btn{font-size:15.5px;}
  .sec-sub{font-size:15px;}
  .qtext{font-size:19px;line-height:1.55;}
  .qnum{width:36px;height:36px;font-size:16px;}
  .opt{font-size:17.5px;padding:12px 14px;}
  .step-line{font-size:17.5px;line-height:2;}
  .blank-input{font-size:16px;}
  .sol-line{font-size:16.5px;}
  .feedback{font-size:15px;}
  .note h2{font-size:28px;}
  .note h4{font-size:19px;}
  .note p,.note li{font-size:17.5px;line-height:1.65;}
  .note .lt{font-size:15.5px;}
  .ex .exh{font-size:18px;} .ex .exl{font-size:16.5px;}
  .keybox{font-size:16.5px;}
  .ttab{font-size:15.5px;}
  .hub-card h3{font-size:21px;} .hub-card p{font-size:15.5px;} .hub-btn{font-size:15px;}
  @media (max-width:480px){ .chapter-title{font-size:30px;} .qtext{font-size:18px;} .opt,.step-line{font-size:16.5px;} .note h2{font-size:24px;} .note p,.note li{font-size:16.5px;} }

  /* v4 celebration */
  .v4conf{position:fixed;inset:0;width:100vw;height:100vh;pointer-events:none;z-index:9999;}
  .v4ban{background:linear-gradient(135deg,var(--gold-soft),var(--card));border:2px solid var(--gold);border-radius:18px;padding:18px 14px 16px;margin:-4px 0 18px;text-align:center;animation:v4pop .55s cubic-bezier(.2,1.6,.4,1);}
  @keyframes v4pop{0%{transform:scale(.6);opacity:0}100%{transform:scale(1);opacity:1}}
  .v4trophy{font-size:54px;line-height:1;animation:v4bob 1.4s ease-in-out infinite;}
  @keyframes v4bob{0%,100%{transform:translateY(0) rotate(-6deg)}50%{transform:translateY(-6px) rotate(6deg)}}
  .v4h{font-size:28px;font-weight:800;color:var(--accent-text);margin-top:6px;}
  .v4m{font-size:19px;color:var(--ink);margin-top:4px;}
  .v4pills{display:flex;flex-wrap:wrap;gap:8px;justify-content:center;margin-top:12px;}
  .v4p{font-size:16px;font-weight:700;border-radius:999px;padding:6px 12px;}
  .v4p.g{background:var(--success-soft);color:var(--success);} .v4p.o{background:var(--gold-soft);color:var(--retry-text);}
  .v4p.r{background:var(--danger-soft);color:var(--danger);} .v4p.s{background:var(--rule);color:var(--ink);}
  .v4next{margin-top:14px;} .v4go{font-size:18px !important;padding:13px 20px !important;}
  .v4rec td.v4g{color:var(--success);font-weight:700;} .v4rec td.v4o{color:var(--retry-text);font-weight:700;} .v4rec td.v4r{color:var(--danger);font-weight:700;}
  .v4rec tr.v4tot td{font-weight:800;border-top:2px solid var(--rule);}
  .v4rec th{font-size:12.5px;padding:6px 3px !important;white-space:nowrap;} .v4rec td{font-size:15px;padding:7px 3px !important;text-align:center;}
  .v4rec td:first-child,.v4rec th:first-child{text-align:left;white-space:normal;min-width:92px;max-width:150px;font-size:14.5px;}
  @media(max-width:460px){ .v4left{display:none;} }
  .v4leg{font-size:14.5px;color:var(--ink-soft);margin:2px 0 8px;line-height:1.5;}
  body.v4done .fab-q,body.v4done #qFab{display:none;}
  .v4sum{font-size:16px;margin-top:10px;}
  /* v4 larger reading sizes */
  body{font-size:18px;}
  .chapter-title{font-size:38px !important;line-height:1.15;}
  .chapter-sub{font-size:17px !important;}
  .tab-btn{font-size:16.5px !important;}
  .sec-sub{font-size:16.5px !important;}
  .qtext{font-size:21px !important;line-height:1.6 !important;}
  .qnum{width:38px !important;height:38px !important;font-size:17px !important;}
  .opt{font-size:19.5px !important;padding:13px 15px !important;}
  .step-line{font-size:19.5px !important;line-height:2.1 !important;}
  .blank-input{font-size:18px !important;min-height:40px;}
  .sol-line{font-size:18px !important;line-height:1.6;}
  .feedback{font-size:16.5px !important;}
  .note h2{font-size:29px !important;}
  .note h3{font-size:22px !important;}
  .note h4{font-size:20px !important;}
  .note p,.note li,.note td,.note th{font-size:18.5px !important;line-height:1.7 !important;}
  .ex .exh{font-size:19px !important;} .ex .exl{font-size:18px !important;}
  .keybox{font-size:18px !important;}
  .hub-card p{font-size:17.5px !important;} .hub-btn{font-size:16.5px !important;}
  .review-q,.review-ans{font-size:17.5px !important;}
  .rec-table td{font-size:16px;}
  .vkb-k{font-size:19px !important;}
  .fq{font-size:0.95em;}

  /* v5 plotters */
  .plotw{background:var(--card);border:1px solid var(--rule);border-radius:12px;padding:10px;margin:6px 0 4px;}
  .plotw svg{display:block;margin:0 auto;cursor:crosshair;}
  .plw-msg{font-size:15px;color:var(--ink-soft);margin:6px 2px;}
  .plw-tools{display:flex;gap:8px;flex-wrap:wrap;margin-top:6px;}
  .plw-tools button,.plw-row button{font:600 14px 'Source Sans 3',sans-serif;border:1px solid var(--rule);background:var(--paper-2);color:var(--ink);border-radius:8px;padding:7px 10px;cursor:pointer;min-height:36px;}
  .plw-row{display:flex;align-items:center;gap:6px;flex-wrap:wrap;padding:6px;border-radius:8px;margin-top:6px;border:1px solid transparent;}
  .plw-row.sel{border-color:var(--gold);background:var(--gold-soft);}
  .plw-sw{width:14px;height:14px;border-radius:4px;display:inline-block;}
  .plw-eq{font:600 16px 'IBM Plex Mono',monospace;margin-right:4px;}
  .plw-sum{font-size:16px;margin-top:8px;} .plw-key{font-size:15px;margin-top:6px;color:var(--ink);}

  /* v6 accuracy meter */
  .accm{max-width:900px;margin:6px auto 0;padding:6px 16px;display:flex;align-items:center;gap:10px;}
  .accg{width:64px;height:38px;flex:0 0 auto;}
  .acct{display:flex;flex-direction:column;line-height:1.25;font-size:14.5px;color:var(--ink-soft);}
  .acct b{font-size:16px;color:var(--ink);} .accp{font:700 18px 'IBM Plex Mono',monospace;margin-left:4px;}
  .accp.g{color:var(--success);} .accp.o{color:var(--retry-text);} .accp.r{color:var(--danger);}
  /* v6 observations */
  .v6obs{text-align:left;background:var(--card);border:1px solid var(--rule);border-left:5px solid var(--accent-text);border-radius:14px;padding:14px 16px;margin:0 0 16px;}
  .v6h{font:700 21px 'Fraunces',Georgia,serif;color:var(--accent-text);margin-bottom:6px;}
  .v6lvl{font-size:17px;font-weight:700;padding:8px 10px;border-radius:10px;margin-bottom:8px;}
  .v6lvl.g{background:var(--success-soft);color:var(--success);} .v6lvl.o{background:var(--gold-soft);color:var(--retry-text);} .v6lvl.r{background:var(--danger-soft);color:var(--danger);}
  .v6sub{font-weight:800;font-size:15px;text-transform:uppercase;letter-spacing:.04em;color:var(--ink-soft);margin:10px 0 4px;}
  .v6ul{margin:0;padding-left:20px;} .v6ul li{font-size:17px;line-height:1.55;margin:3px 0;} .v6p{font-size:17px;margin:2px 0;}
  .v6q{font:700 14px 'IBM Plex Mono',monospace;border:1px solid var(--danger);color:var(--danger);background:var(--danger-soft);border-radius:8px;padding:3px 8px;cursor:pointer;margin:2px 2px;}
  .v6btns{display:flex;flex-direction:column;gap:6px;} .v6btns button{text-align:left;font:600 16px 'Source Sans 3',sans-serif;border:1px solid var(--rule);background:var(--paper-2);color:var(--ink);border-radius:10px;padding:9px 12px;cursor:pointer;}
  /* v6 whiteboard */
  .wb-fab{position:fixed;left:14px;bottom:calc(140px + env(safe-area-inset-bottom,0px));z-index:40;border:1px solid var(--rule);background:var(--card);color:var(--ink);border-radius:999px;padding:9px 14px;font:700 15px 'Source Sans 3',sans-serif;box-shadow:0 2px 8px rgba(0,0,0,.15);cursor:pointer;}
  @media(max-width:520px){ .wb-fab span{display:none;} .wb-fab{padding:9px 11px;} }
  .wbov{position:fixed;inset:0;z-index:9000;background:#f3f4f6;display:none;flex-direction:column;}
  .wbov.show{display:flex;} body.wb-open{overflow:hidden;}
  .wbbar{display:flex;flex-wrap:nowrap;overflow-x:auto;-webkit-overflow-scrolling:touch;align-items:center;gap:4px;padding:6px 8px;background:#fff;border-bottom:1px solid #e5e7eb;box-shadow:0 1px 4px rgba(0,0,0,.06);}
  .wbbar button{flex:0 0 auto;min-width:38px;height:38px;border:1px solid #e5e7eb;background:#fff;border-radius:9px;font:600 17px sans-serif;color:#111;cursor:pointer;}
  .wbbar button.on{border-color:#2563eb;background:#dbeafe;} .wbc{min-width:26px!important;width:26px;height:26px!important;border-radius:50%!important;border:2px solid #d1d5db!important;}
  .wbc.on{outline:3px solid #2563eb;outline-offset:1px;} .wbsep{flex:0 0 auto;width:1px;height:26px;background:#e5e7eb;margin:0 3px;}
  .wbsz{width:90px;flex:0 0 auto;} .wbpg{font:600 14px sans-serif;color:#374151;min-width:44px;text-align:center;} .wbx{padding:0 10px;font-size:15px!important;}
  .wbcv{flex:1;width:100%;min-width:0;min-height:0;touch-action:none;cursor:crosshair;display:block;background:#fff;}
  .wbbody{flex:1;display:flex;flex-direction:column;min-height:0;}
  .wbq{background:var(--paper);color:var(--ink);border-bottom:3px solid var(--gold);max-height:40vh;overflow:auto;padding:8px 12px 10px;flex:0 0 auto;}
  .wbqh{display:flex;align-items:center;justify-content:space-between;gap:8px;font-size:15px;color:var(--accent-text);margin-bottom:6px;position:sticky;top:-8px;background:var(--paper);padding:4px 0;z-index:1;}
  .wbqt{font:600 14px 'Source Sans 3',sans-serif;border:1px solid var(--rule);background:var(--card);color:var(--ink);border-radius:8px;padding:5px 10px;cursor:pointer;}
  .wbq.min{max-height:none;} .wbq.min .wbqc{display:none;}
  .wbqc .qcard{margin:0;box-shadow:none;} .wbqc .qtext{font-size:19px !important;} .wbqc input{pointer-events:none;}
  @media(min-width:860px){ .wbbody{flex-direction:row;} .wbq{width:40%;max-width:520px;max-height:none;border-bottom:0;border-right:3px solid var(--gold);} .wbq.min{width:auto;} }
  .wbin{position:fixed;z-index:9001;font:20px 'Source Sans 3',sans-serif;border:1px dashed #2563eb;background:rgba(255,255,255,.9);padding:2px 6px;min-width:140px;}

  .scatw{background:var(--card);border:1px solid var(--rule);border-radius:12px;padding:8px;margin:6px 0 4px;}
  .scatw svg{display:block;margin:0 auto;cursor:crosshair;}
  .scw-sum{font-size:15.5px;margin-top:6px;}

  .gp-hidden{position:absolute !important;width:2px !important;height:2px !important;padding:0 !important;border:0 !important;opacity:0 !important;overflow:hidden;}
  .gp-box{margin:8px 0 4px;padding:10px;border:1px solid var(--rule);border-radius:12px;background:var(--card);}
  .gp-help{font-size:15px;color:var(--ink-soft);margin-bottom:6px;line-height:1.4;}
  .gp-svg{display:block;margin:0 auto;width:100%;max-width:380px;user-select:none;-webkit-user-select:none;cursor:crosshair;}
  .gp-tools{display:flex;flex-wrap:wrap;gap:6px;align-items:center;margin-top:8px;}
  .gp-tools.gp-n{display:block;line-height:2.6;}
  .gp-b{font:600 15px 'Source Sans 3',sans-serif;border:1.5px solid var(--rule);background:var(--paper);color:var(--ink);border-radius:999px;padding:6px 12px;cursor:pointer;margin:0 3px 0 0;}
  .gp-b.on{border-color:var(--accent-text);background:var(--gold-soft);color:var(--accent-text);}
  .gp-lab{font-weight:700;margin-right:6px;}
  .gp-in{font:16px 'IBM Plex Mono',monospace;width:90px;border:1.5px solid var(--rule);border-radius:6px;padding:4px 6px;margin-right:6px;background:var(--card);color:var(--ink);}
  .gp-stat{font-size:15px;margin-top:6px;color:var(--accent-text);font-weight:600;}
  .ineq-grapher{border:2px solid var(--gold);border-radius:14px;padding:12px;margin:14px 0;background:var(--card);}
  .gr-head{font:700 19px 'Fraunces',serif;color:var(--accent-text);margin-bottom:6px;}
  .gr-row{display:flex;gap:8px;} .gr-in{flex:1;min-width:0;font:16px 'IBM Plex Mono',monospace;border:1.5px solid var(--rule);border-radius:8px;padding:8px;background:var(--paper);color:var(--ink);}
  .gr-hint{font-size:14.5px;color:var(--ink-soft);margin:6px 0;}
  .gr-cv{width:100%;max-width:420px;display:block;margin:6px auto;border:1px solid var(--rule);border-radius:8px;}
  .gr-msg{font-size:15px;color:var(--accent-text);font-weight:600;}

  header.brand{background:linear-gradient(180deg,rgba(20,20,20,.55),rgba(20,20,20,.78)),url('data:image/jpeg;base64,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') center/cover no-repeat, #2b2b2b !important;}
  .crest,button.crest-home{width:58px !important;height:54px !important;background:transparent !important;border-radius:12px !important;}
  .crest img{width:58px;height:53px;display:block;filter:drop-shadow(0 1px 2px rgba(0,0,0,.5));}
  button.crest-home .crest-h{right:-4px;bottom:-4px;}
  .brand-name{color:#F4EFDF !important;font-family:'Fraunces',Georgia,serif;font-size:13px !important;letter-spacing:.06em;}
  .series-name{color:#E8D9A8;}
  .chapter-eyebrow{color:#D9D4C7 !important;}
  .chapter-sub{color:#F1D58A !important;}

  .gnav{display:flex;flex-wrap:wrap;gap:8px;justify-content:center;margin:4px 0 14px;}
  .gnav a{display:inline-flex;align-items:center;gap:6px;padding:9px 14px;border-radius:999px;border:1.5px solid var(--gold);background:var(--gold-soft);color:var(--accent-text);font-weight:700;font-size:15.5px;text-decoration:none;}
  .gnav a.home{background:var(--navy);color:#fff;border-color:var(--navy);}

  :root{--tc:#6D28D9;--tc2:#A78BFA;--tcs:rgba(109,40,217,.10);}
  body{background:radial-gradient(circle at 12% 8%,rgba(236,72,153,.07),transparent 40%),radial-gradient(circle at 90% 30%,rgba(14,165,233,.08),transparent 42%),radial-gradient(circle at 30% 95%,rgba(16,185,129,.07),transparent 40%),var(--paper);}
  .tab-btn{border-radius:999px !important;border:2px solid var(--tcb,var(--rule)) !important;margin:4px 3px !important;transition:transform .15s,box-shadow .15s;}
  .tab-btn:hover{transform:translateY(-1px);}
  .tab-btn.active{background:var(--tcb,var(--navy)) !important;color:#fff !important;box-shadow:0 4px 12px -4px var(--tcb,#000);}
  .tab-btn.active .tab-count{background:rgba(255,255,255,.25) !important;color:#fff !important;}
  .tab-btn .tab-count{background:var(--tcbs,var(--gold-soft)) !important;}
  .qcard{border-top:6px solid var(--tc) !important;box-shadow:0 10px 28px -16px var(--tc),0 1px 0 var(--rule) !important;border-radius:20px !important;}
  .qnum,.q-num,.qno{background:linear-gradient(135deg,var(--tc),var(--tc2)) !important;color:#fff !important;}
  .btn-primary{background:linear-gradient(135deg,var(--tc),var(--tc2)) !important;border-color:var(--tc) !important;color:#fff !important;}
  .btn-primary:disabled{opacity:.45;}
  #spFill,.sp-fill{background:linear-gradient(90deg,var(--tc),var(--tc2)) !important;}
  #secSub{color:var(--tc) !important;font-weight:700;}
  .opt:hover,.option:hover,label.opt:hover{border-color:var(--tc) !important;background:var(--tcs) !important;}
  .opt.sel,.option.sel,.opt.selected,.option.selected,label.opt:has(input:checked){border-color:var(--tc) !important;background:var(--tcs) !important;box-shadow:0 0 0 2px var(--tc) inset;}
  .theory section.note{border-left:7px solid var(--nc,var(--tc));border-radius:18px;}
  .theory section.note h2{color:var(--nc,var(--accent-text));}
  .theory .hub-card{background:linear-gradient(135deg,rgba(124,58,237,.10),rgba(14,165,233,.10));border-radius:20px;}
  .lo-chip{display:inline-block;padding:3px 10px;border-radius:999px;color:#fff;font-weight:800;font-size:14px;margin-right:6px;}
  /* timer */
  .tm-bar{position:sticky;top:0;z-index:30;display:flex;align-items:center;gap:10px;background:var(--card);border:2px solid var(--tc);border-radius:14px;padding:8px 12px;margin:0 0 12px;box-shadow:0 6px 16px -10px var(--tc);}
  .tm-ic{font-size:22px}.tm-t{font:800 24px/1 'Fraunces',Georgia,serif;color:var(--tc);min-width:78px}
  .tm-track{flex:1;height:10px;border-radius:99px;background:var(--rule);overflow:hidden}.tm-fill{height:100%;background:linear-gradient(90deg,var(--tc),var(--tc2));transition:width 1s linear}
  .tm-bar.low{border-color:#DC2626;animation:tmPulse 1s infinite}.tm-bar.low .tm-t{color:#DC2626}.tm-bar.low .tm-fill{background:#DC2626}
  @keyframes tmPulse{50%{box-shadow:0 0 0 4px rgba(220,38,38,.25)}}
  @media (prefers-reduced-motion:reduce){.tm-bar.low{animation:none}}
  .tm-start{text-align:center;padding:26px 18px !important}
  .tm-start .big{font-size:54px}.tm-start h2{margin:6px 0;color:var(--tc)}
  .tm-facts{display:flex;flex-wrap:wrap;gap:8px;justify-content:center;margin:14px 0}
  .tm-facts span{background:var(--tcs);border:1.5px solid var(--tc);color:var(--ink);border-radius:999px;padding:6px 12px;font-weight:700;font-size:16px}
  .tm-note{font-size:15.5px;color:var(--ink-soft);margin:8px 0 14px}
  .tm-used{margin:6px auto 0;display:inline-block;background:var(--tcs);border-radius:999px;padding:6px 14px;font-weight:700}
  .tm-learn{background:var(--tcs);border:1.5px dashed var(--tc);border-radius:14px;padding:10px 14px;margin:0 0 12px;font-size:16px;display:flex;flex-wrap:wrap;gap:8px;align-items:center}
  /* widgets */
  .xw{background:var(--card);border:2px solid var(--nc,var(--tc));border-radius:18px;padding:14px;margin:12px 0;box-shadow:0 8px 20px -14px var(--nc,var(--tc));}
  .xw-h{font:800 18px 'Fraunces',Georgia,serif;color:var(--nc,var(--tc));margin-bottom:8px}
  .xw-row{display:flex;flex-wrap:wrap;gap:10px 16px;align-items:center;margin:6px 0}
  .xw label{font-weight:700;font-size:16px;display:flex;align-items:center;gap:8px}
  .xw input[type=range]{width:150px;accent-color:var(--nc,var(--tc))}
  .xw-big{font:800 30px/1.2 'Fraunces',Georgia,serif;margin:8px 0;word-break:break-word}
  .xw-out{font-size:18px;line-height:1.6;word-break:break-word}
  .xw-b{display:inline-flex;align-items:center;justify-content:center;min-width:44px;min-height:44px;padding:0 14px;border-radius:12px;border:2px solid var(--nc,var(--tc));background:var(--card);color:var(--ink);font-weight:800;font-size:17px;cursor:pointer}
  .xw-b:hover{background:var(--tcs)}
  .chip{display:inline-flex;align-items:center;justify-content:center;width:34px;height:34px;border-radius:10px;color:#fff;font-weight:800;margin:3px;font-size:16px;transition:all .3s}
  .chip.c1{background:#7C3AED}.chip.c2{background:#0EA5E9}.chip.c3{background:#10B981}.chip.c4{background:#F59E0B}.chip.x{opacity:.25;text-decoration:line-through;transform:scale(.85)}
  .grp{display:inline-flex;flex-wrap:wrap;border:2px dashed var(--rule);border-radius:12px;padding:2px;margin:3px}
  .tenrow{display:flex;flex-wrap:wrap;gap:4px;margin-top:8px}.tenrow span{min-width:26px;text-align:center;padding:4px 2px;border-radius:8px;background:var(--paper-2,var(--gold-soft));font-weight:700}
  .tenrow span.on{background:var(--nc,var(--tc));color:#fff}
  .sci-ok{display:inline-block;margin-top:6px;padding:5px 12px;border-radius:999px;font-weight:800}
  .sci-ok.y{background:#DCFCE7;color:#166534}.sci-ok.n{background:#FEF3C7;color:#92400E}
  .vid{margin:12px 0}
  .vid-btn{position:relative;display:block;width:100%;max-width:560px;margin:0 auto;aspect-ratio:16/9;border:0;border-radius:16px;overflow:hidden;cursor:pointer;background:#111 center/cover no-repeat;box-shadow:0 10px 24px -12px #000}
  .vid-btn::after{content:'▶';position:absolute;left:50%;top:50%;transform:translate(-50%,-50%);width:68px;height:68px;border-radius:50%;background:rgba(220,38,38,.92);color:#fff;font-size:30px;line-height:68px;text-align:center;padding-left:5px;box-sizing:border-box}
  .vid-cap{max-width:560px;margin:6px auto 0;font-size:15px;color:var(--ink-soft);display:flex;flex-wrap:wrap;gap:4px 10px;justify-content:space-between}
  .vid-cap b{color:var(--ink)} .vid-cap a{color:var(--accent-text);font-weight:700}
  .vid iframe{display:block;width:100%;max-width:560px;margin:0 auto;aspect-ratio:16/9;border:0;border-radius:16px}
  .vid-tag{display:inline-block;background:#DC2626;color:#fff;border-radius:999px;padding:2px 10px;font-weight:800;font-size:13px;margin-bottom:6px}
  .flips{display:grid;grid-template-columns:repeat(auto-fill,minmax(150px,1fr));gap:10px;margin:10px 0}
  .flipc{perspective:800px;cursor:pointer;min-height:110px}
  .flipc>div{border-radius:14px;padding:12px;min-height:110px;display:flex;align-items:center;justify-content:center;text-align:center;font-weight:700;font-size:17px;backface-visibility:hidden;transition:transform .5s;box-sizing:border-box}
  .flipc{position:relative}.flipc .ff{background:linear-gradient(135deg,var(--nc,var(--tc)),#0EA5E9);color:#fff}
  .flipc .fb{position:absolute;inset:0;background:var(--card);border:2px solid var(--nc,var(--tc));transform:rotateY(180deg)}
  .flipc.on .ff{transform:rotateY(180deg)}.flipc.on .fb{transform:rotateY(360deg)}
  .flip-hint{font-size:14px;color:var(--ink-soft)}
</style>
</head>
<body>
<header class="brand">
  <div class="brand-row">
    <div class="crest"><img src="data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAIQAAAB4CAYAAAAzFFrFAAAiZUlEQVR42u1deZwcVbX+TvfMZBICIQSTsATEQAgQUHYwbIIgEhSMqOyLyvbQh+AKylORJfhYRBRFRHiACoKgIIsgS1gjyL4vIexZSAIkJJmlu7/3R52TOXNTVV3V3TOZCVO/3/y6p6vqruee9Tv3Cgau1IukABAAFBGuwP0sAhgs/bTxBZ0k337qpFUaSAgFESkH9aJRdTSgjc02DiLS/mFcrUWdqNSJJNlU7bkMxLB00EmuS3LlkDD6yJg0kWzNsoiyjIn0I46wlGWT/CiAMQA2AbAGgAUAngXwmog86wnIr/CsdYlIheSqAE4BMBnACAAfAHgCwE9FZJo9NyBUl49ss+9fIXk7yQWMvzpJTiN5DMnB4ftZOIOupNVJPplQRxvJSXnLHrgaSAwkx5L8VzAxZZIlJYKS/u+vp0jummfiXH2/cZNfcX8d+vtMksOVgGRgpnpPTIDkViTfchygpJMTd1WUMDrdb0eZrM2iNyh3eE/LqSRwIZI8SrnJoCy6TS9bRTVxYABo6qvEoHJ8AwA3ARgJoBNAcwadSAAUAJjucBHJThG5tIpOIWqprAJgZS0jycwkgE1Uh2gPBlcAVKqZqc5S8vWXazVtleAJoJlku9O3RERIcpS2a65aSlZPgdFDlb7KGUyOF0n+O1iVea+y/rWR3CjNQnAc6aOuvkpKuW0k7yJ5EsmdSQ5LsIqawjrTrJRaOY2NW4yVZJxvpSQuuVxFn1ZuA+X/ip61kzxaB7+D9V0l/bzN6k4bFJJDSL7uiCnpmh/8P5vkdSSPJTmB5KAEc7jJicILtV03kzzOzMeemhxtw6p9QrwpERSzNFo//+N0AjaIKHZMUzIdUZ7m3qvoZ8lxjvtVqdyC5MnKKZYEdb5M8hK1jMYE9Xwzgev9h+QYv9p7gCCGuDEeop8j1MnV834Ic/2ajCK5EoAtAawJYBSAVQGMBjALwBki0klyPfUrtKpcrLedJQBFAH8UkUNINolIKcVNXQBwAYCjY+qeC2AzEZkZvDsKwHYA9gCwE4AJ7nYFwIMAbgMwA8Dl+nun1gXVeVoA3A1gt0Z6RJN8JiQnAngcwMYAZojI3N70IWxD8vck30xYxR0mh0l+2snqRlymC7zt/BNShUusQ7Kd5CKS95G8nuQr2s49nRdzGa+ocsMNSR5B8qqEPldq5WQNNOd7zzpylY4meUXMYHTqX4cOxDySo5187UxR6mohCKtz0yrKpbX7bH33Z+7eDvrbMyRbvDvY60YxZa5E8hMk/0uJspJi0lZI/k8WUzkvl3BtbY1TPHuDGHYk+Zpb7UmTbJxgZ31vGMm5VTT9vJfJ7P2TBtspliNIvqvcYbT+NkifuVrL+VbSKnaWUlN4n+S9Ti9JauPJpoT2tq7XE4pLQUTKJHcB8E8A66gML6jfI44aTb6Z8rVIZS3dvYY1MeVeUe3zQ1S3uVFEZmnbO3UlnQJgCYAfkRwJoBJyGxGhiFREpKRjIcpRmgA87XweSe27YYUItRtbIrk2yTmBXMyyev/iyjqpTh9EUh1fieMQjjsMIvlcwLGKwed5ev/XWWW9G5sNSc5SrtjhRKcfpysdey80eI489zIzd0iP6Cuu03fknEyTqe87Fr26io1yg5TLagRh/oFJ+txjocKo/SuQHKl+hw6nk2QhiqZA7ITXHSRn6PerSbY0kihUx1ldv6+qHA5xzrNG6g2Ta1zZ9vwPXZnH5HBOlVyQq1wDQZiX7wZ97rCE54rOl0CSt2YhCPfe3tqW10geT/Ickue7do1zRHELyaGNtDh6zSvpuMPdKUpTVi4xxk3QdXq/vUpAq2YO4eraWNs90wAxMSalsdzBJF/QMvep4vAqOK5nJuiXU9znY0k+rc/d7szxYr/RHfRzTJ2uZiOimxwrayH5j4ALMMZPMZXkIWrZ3BVzP5YgdLJMlv6vPnN2mtkXww2fUJ9ELCopRlRcrf+3xLju7XOUWiQk+SDJtfoNUbhOTGqAQ6nkRYcjil8GXMFjEw4M2nN4jNhahiC83NQVP1vr3yhDEMr6bPrSCXET5p47wMU8RqW5p907K6vYIMlnNfobcjfpc7gMtwKOc+zdtOdyHURxYhDf2FPjCHY9p25u35Z1SF4bY+GEBGEK2wYkDyP5a2/pVFOy3KRtqwQ6VxXionKLouMao5UQvB+kmJHrNqm3kyRfJbmh85KGUdSasKQNJybX+E2dQykO3VQLUUwJQaQkJ5I8V7GV9tvHSf6V5AdZdAh95/MBHK+ikcfmjIBeI4qL9P1LE56zCb0sjwfS6R4F5+19neQE98yqavUM7jXPY85Y/GiSe5A8UAfq+Rh8Ql6ieIzk3in1fy6INqZZGQfoOx9z77QH+slJgYwvxhGIm7A1FWVV0ujm3vq5uyKrqFbFcDNdcyrrNra/0rLeIrm/Ktzzte5XSZ7urBJZLrpDBtY3RAfolpiJzkMUpjjup/LeYgnrklzozNNKFQ5xkLbrRzEmrcHmZlhoOElEOkJp1t9OrALU+VRepdA7p4LQfJo7fxrJob2qV4TatA7MaiTHk9xElaZBMe/tS3J6DUQRcpb9XZm/zeirCAniZzH4Sx87makRznOUoD/pczNiFsb/BbjPTicqKyRPDSKkcX/FLPkTyg1KbgHYX5u24axes0iCkPYklW0z1FXdro2cq42+guRng/dHKkqINegV7TrIezot/M2U6GFacGuiI6RSQBwLEvwec0g+qqz7eJK7KPEfliKqvJ9k9zoW4DAdu8NTfC/2+0ynNOfiEk15iUGDNRMA/BLApxIeHaF/6wI4mORUAN8TkYdEZI7mNdwAYE8FhmSl5KIFmvT/oQCGVQkWJQW3HgRwJYCDg2DfIgC7A3gDwHoAtgawOaKkoE0BfET/t2sxuoC1cYO/FHQL4FQVMaMBDAewmvZJAAzWvtjvw7R/BQCDAAzRzxZXblLAcrC2862cY5OdIBwxfBIREnpVnUxqIyRm4G2QdgZwH8kjROSP+t7BAP6jRFPJGHmVegg6IIgCgEMBPAPgS1r2qwBOF5FH9Jm3AdzvxmAtncztAXxMP9dDhPyqRshAhKi6KUdb2xFljC0EMF/HbSWtM61/FX0PeYgh84C6kPbmAG5BBFUvVXlf0B0e1gTgSpJlEbkKwDySx2p5eVe3XW3ogtvnDn9riHmK/oVmtCd0AqiIyFu66h5xz64O4FEN3ScRtsEAFyKC5nVqu+chguS9qxPe7sauTZ//QEQ+cPWNUmhAa8wiqSjx3S8i7+dNNzQFOWu4dLAihWoNSXtI/Dhzojjro5TD4vi0tm01RVplAdLYu1/yThwzJ10/C9VMQK8IOm9lmq/FdJT76wlIufpOC1z5Hnn2NsnN8gJ11Wobn+WFolLZVxGBMUs1suqCUvAgAFMUPEJdJaiRS5QBdNQgKjyQpayfBmpJXFF2X9teckrbn9E9OSi8ynr/L4ZDCCyLorMwio7wllocOlZlFd0/AvAv5QZFnY9m/X6NiDzp5i3TJSIdIvJ8VupsVjdxI2Dx9v6v1JGSBztp7+7ivHTvZOQQqeHvOp1yTS73tOTc9h74MlW5bIH1JeMIyVWc6XmO5necpo62d0mO6xGz03nItsho2vXkVXaRxaG6kkY6p1TDCCIhmagYigv3uyXA/Dmh7muSwuk1xoy+oeXeGNw/NcBo1LVPRloDjmognK3iyspTnj17iWvfETna1elxCHEAmXq4hvMqbkfyJyT/pJ8TGxFjcNyhVZOAqK7xonKeZv18Vu99tRYukXUAVm4UjTmtPe/gF1UH2Z/kbQBeA3Cqsway1L1MvTpgpjtYMtFI9T8MBbAtoqSiFtV/FmgfngXwFLo2KmlTWTwNwLQ4q6VO4GxRREoa0xkL4DEAd2q5S1S3WELyGwDuADCF5C0AZjVscxPHIb7dQA7RthzFDUluH2dikdxS3dn3qRzO05/XNaJ5sOEUfXCskeECjVWQ5NdjsBEW77hMn7mqkfpSiHOo1EEQpox+neQa6vevBWbHQJfJotNYHYtIfs0Tgw7ygS5XgjkDcHH1zyZ5AcmN49z9dQKQdtc63lDFUhJAwKMV2U2Sn9d7g5IyzWppyD51IKEqbkJW0fI2bjDEvhoxvEFyy6Bvuyk0Lcya8tcCXZH3avzlBv28l+TDMQm+HUHc5Xck13QBMKlzHgxKeErSyneL+DAHqhmWFpOqRZFZWSm/Vki8hZV3cLb2tW7gKj1IDM+QHOv6tLKaaYwB7y4meatq8VvYZKaMz7qM9oY4k933pPJOqrdJHhxabjVYepsowS0yYFAGCJ4FES9QBPvZ+jm6HqIwijslByQ+aXJuc+bQUIck8l43/1epkxgeDWT6Nk4L9/2YofiIsSme2tBpFIfG3oXk5Y7IPLFdUkuehRt/A8f8OYPZbKbw+ASd7R2Sh9dEFM4mH0ry8TpYvU3SdwMqPsFleTVSgXzZkn4cqmqx3jNW/z7J75ko8+ZnFmSTI5LQctlMsRQhF7pXYxGZiMJx6I84aOLO1SbSje3p7J5YHZr6B+QiCkcMpoSNcxp4Zw26hK36b8ZgJL6mq+sehavf6gaykqOOiipU41z5kx2hGGf4p6GYHdcq1Kv8BXiRQ12sxYjwaadXFDJyB0Nj3V3tPWeNfDxGCfeLs6K4iWF1oavU8TInA2StmoVwmWIRm1Pq2kkHspyTC33WlbGrQy8ZEZ8ZEEJDoWYB5G1jx1mNKB5RB5Mk5HGIswiGsiuD/gspyqS50C3H5IdVFm4pK8cJQbOnkrzJEkX0tw0ZbX+TpqGnsXQbmPuSwq5O3l6X0US1+2e4PnxMAajeZD7Sm2g9jC6zFT5MOZ4niuviJiJGNzlYn39BPZHi/opM3rDkT1XGzbjE3qkEQbcxl8MJWqLIOu65oZrp1B5U4jcSLQchWr/S71dnkE38tuoiP8wFrwokv5BBRJUdO27RAWkl+ZBzHlVM29fV1ysAVDeWzYzS8rxz7sSAcMQ9+xV1lE3Xttt+m61xhKz60mTNL3kqg6gtZ+IQrgM/dgpRh9PGNw+e30SBru9k5BCvquezJVDC5gccZ6yTh7dWsXCsczu5Ms8OVuSJmUEgjSeKguMUzwX40C0ColjDeSO9qJ1Gco3AfN5N5+mumLGZkeJgswU72/mGJK3hm7tVXYnx+J0Y4/odTfLLJC8mead2/Al1/vyd5Fkk9wqRywqrn+cm3FbP3xyXGKWExIADeVFwleNw2+g9415X9jZnSFloG+sYWrsfCqKn9ziC6QzY/s0kv6/jOS/GlLyW5JG6wFrZtY9F2elQfk6PS9WjHEHclEBdnuU/omytNWEAhij7TtrcayyjTcjiyi4F/voCyfUZZZYnobHXd7L1PlfOq7oye1xnyKFThHtwHua8p0niMVSsFykG44eKIB+WoNyeF1NeB3XvrMQxCTxipRTNPlRUnla2tWVcLkZQx0rq2btEO+S9mHGxjw7TJ1wHP6e4g8fVbFpA8nzHHfYJBntyQwM8DQDT6Pe7XP+n62/fTcgVofv9So1pjEwwe5t8KF9dBW2MdgWeQvJb7NrkRLJQ78kZ/Qxxbuzp2uBfqp4wmVGK/jkaB3g9RwDJCOV9n5jjAaHqsBntfQgkH3AENrVHkEP1+ypEE3/8OO/qLIrOFDzHpBgnWlyaoc2n7ex/YBwDyKL4/DNnEk05p5OqksNM9c9crZaIpLR927jEmL7AHRLae7fr53WqK8Ud92DfP2C0f1exiqfS7289R7noR5R4mnOJTkabc9Ya2SwHWMIS08+0yOvMovo/pih7najKk3lSf+uee7xelFJP6hLKJQ5149amIe3/jrEGDFF9dBaO57iDic+/1Bq3KDh4VqN2kW109DK8tta2r8LuO8Z+py9yh2AFj1CRaNfhTmwvilEED8zSJ2fRXKPv7pdrLNg9lT9rnkO9uMo4Z1VWLmTb+X3g4gI7BrrNprWEm5eD2LjDjcmf3f2Pqpm+E6Md9qle1w2rhL6t3DU1mPcuyeFZuWXB4Q2BrhzEHhkDRPkJlt5n+QSFnHUW0LUJ6hMAZuvv27v7bwB4KehbX7ts7O/VTwGwifkjRORVEblZRO4Rkd8AuAxRvuclas0lBaSs3L0R5XheLyLvapnM1Cj34DsKIm30QHoiKCDa+f4BAL9DlN8pOetbmrDrTsjZyN3/t4i0KfC0r+8I+6Qbo40ArK1g2iZnRhYBnADgBQATAZyq/S4mjDUA2E4519bLwm6qA++YJvs7Nbz9aeouJw7rd3dOy8asmi853ecBd//krDIzzXSrETeSqSwn5ycGvphlNjxzz27vPLl7hYqim8P1dIxm580HKcR8v7mGFZt0GRU/CGBbETlURP7lk1f1RNpZNZZvZ160Isoit2tRxgks+D2p9WyqYg3EUHRpgb6sQhWuCQDTtb02YWs4EWJjVFaW/yCAn+rPv9fYht9r2z73U5F6jYgszCougO45CtbA6wCcgSgnoZ7DSywH9BoAB4lIpxvAtRHlPRDRgSNf1u9ZJ0OCNofHPs9OE3vUg8mir9wEwPra3gdU3mbOY2BXZnwRwA6Itkl4T0Sm6kFy1cpagq79LoAoBwQx415WjvdzADsC+CyAi0Vkbwfpq6gJbk6oP9Ul/h1rmlInKtpY/x1BOH0so43I3m+QGPqcc8C87e7vm2R3O7Y6XINBHnM4k+T3strsrl/7uSim95dskWQRBM6jd2JMz6YqFoSZ2NbewSquNnIQwuZ60VAGKF2F5Is1EkXZhVbXdp34qppNDKKWpToIYh83qDPd/Vh7nd1P/LsrpfwfVzNZuexutnH+krlqPi6Tmu8IYlgQuTwkTf9x9e7rdL3t3f1T9PfTWGd6YkiFWznnSGcNk+U3BjupRnRVNaXyC04xne7uH59AEH4wrZyHSX5Ggz6znWv9Y2mrW/9WY9dRB52KLpugHNb8KxcntMUfC7nY+SL2qsahnCfy1y7AeLTGkOZoOds1zDHnBm47ki/F4BDCY5bte5t+/scN3FZuwBrl/exGEFrX3939kxImwQbyUhfz2MLd386JkJ+msG4r53hX54nBM/doHU+HiKhgjHcNPMOfyMCdvBi+PcHx91QtzrnYB01J0sTViYg2CGtyfoSCcyz5TSsG6ecvnH/jO66eRnsNt3bf33bfx1ZRpsQpvrMUt9Gq/b3LlF2dwHKKH2QX/T4LwAUqimx/y6e0npVVQU9qw3D3/1x1qmVRBKkOqk59tkP7Y0nNEwBcr4goZtUjEtmJI4o5APZRf/ghWlErgFcQHSn4OqINrkYj2nluMYC/GkgG0YZjeSyIPNc49/0hAMfo9+10VSRp9/8GcBiiXVcmicjFqoA1a5/2BDAewEgRmR1jKVSciShaHhFlaC8mOR7RRmYEMAdA2n5POzqCmC4i85wVlHRZJvjX1NqwIx49sXXowjhORM5ULlVqFKjDs7pW841nCN6Mc0CVRsZGyg5/McjpPObgabMsrMDB44+AWuDS945idJ6oZYFbW3fXd5pjsrfWdDjQc1wduzHKJbXrK3E6gXNkPeHG55Kc0czfpcAPTFe7IY8uUZWF2/5LNhAi0iYi7wYNHEJyLeeBtMo30FVYQX2HsVaUuksuHlICsJauZCA63Mz2ZRykq7xbH3WFFkTkTUR7ZnWqv/8iAI8qhH8zRDvAAcCW6rjqdPtLlbWckcruCeA9hRPeAOB2AGvr+xeJyNXmqwh8F8bWJ7jxuSnBB5Eksgb1gBiuKWy7p1oO/1Dz7XmNqr1EPXNSn9ujzlB6FgyFT6S9zK3uh5JctoFC90yK0vq+Aobv0X7erv/fqX0NtxS2a4ELvxdS0ExnufGZlYqAjn8/zV9knPn0HoEBODNpXIaJHK8scb3ApKoV+/C64ijPZbQL/F7ub4Rr215BEspOKQ6qonPoHKxOqrfqEGOLNXflDJLrpxCjmazDnclKkufljL+Y2FrI7tsSlhwxlHS+Gn+WuKNKc4gsYfeDzyoutW8XN9h58RWeGK7VYNiQam1j1/5LL7pB/leaTI5xFg1T/MFlro9XKE70j8GfJd++q0Q6Psg1KVYZx++4/na4RVTIoNNZGd9N4aDtLvjXI0cwWiOOTGFTtjIvVWLYVzubRWT4COudJLdNaUsrg7MmHYzu2IBlfqHKBJlyV3QicZLrzzYJ71kq4wMxxFmo4gleTd3V1t/rMyqTEpNItVCz3c5ntB/EHZobs1leH0StBHF2Ru/l2zksDA+MPSVGTDUpp/iFOqBeUOznw8pFjrABVWKZ7pxnr6hrO8uxA0YYY13G1/Hs2mzUEnA3YNd2iBfpOy05ZP+5gSWwdQbvpCeGnzsE1SerifmeJoizcuRa5kFh04FIbbU3q0n4VIZyNndt/VKQQ3l+FvnsOMQoZ5Ze7oiy6ExTu87MWLYR92a6UDqCDLViRjFxrhNVn9TfWpw5LOyJg1lTCCLrnpVZNzrtDOIPls6+M7tnmJdj3Odldm1JNE0Hw4jpFidLmaZgxvS1mV0p/H/33EO/7+/aNSmr70AnbKoTae2MzimTaiJNv/8ihhiWD4jYNeozOdFNWRTIvwTEcBC7b3BazkhUpzktfD01G+3950zvSGPtbiUbQT3jnF9GbKe5urfPsMJt7I4LONd5wWKTIPsq7ryt+cudGGLCte/ktBzSMrPmWBKJlr+LU0RLOcVOhbpTvpZ1YDABP682kG7ybnZy2s7Ltq0Lfqb35pEckyavHRsfo2VZ315UAi2kcQgt47euvu2WOzHEDNbldQJoPHc42g3cug48Uws833wWI11br3AsusN0jRQWHe6N4QnCiPYPeu+5HGP218D62dmJIq+7fJHRueKbK8FYO5Zurdhnck0Cpapch9gwzvKaWgA2IDc2CKl1vRvsEWrxWJn3VJHZYY6r3wbQ+m9HML+Ycbx2C/SZC0MTVf0S82JyZQ39tFGfIoaUFVTL5HX6gXGiohG6iZV9rCv7gARgTTGFIA53Ze4Z9N0Oar87g0eywGh7RPOz2C60BaeTnBAQtR/TNgfF6/HNTmoxTQzl+y1EG5A3If8xRzaAD7ho6okull/PVdT2THEQvqsQnZ1lG6ifoYoiqwTU7BoZtNv6+6KrMy5ETUT5EZtrIK0I4AciskDvdzLapvAnWmbZYUuo77QA2IZdxz7VE7UuNpwgLE6vEc8DEEHIizmJwk6feVzLGwlgV3Ql89RzWQrBKgB+phFKAvgxuk7IGw9gP0VFNyVEEhfG/FZhdKSyudLnp7TDxuPb+n4zorO6/hRM7kRta4gZsTPLBMD+6DpcrbZB0TSBnuAQ0IEsap7AJAXFFB16p1ooWxAdJGYrbGNEp83VA/sPgT8VAAcpxlEQHSXwsFt9xxp0PYEgXnOT2uLC52ujCyqfqJgqZGBnAFtqOQLgTCVO38fBKRNtz60eVS+Vns5mL9RBcZY8MhVRbsXLugrE4RaYEs9vE5GOAPlUbmDfKtqeHximA8D57t72ACZY7kTM+7OU0AFgHff7cMch2qq04QhHOC8BuEHRUH5s5qTMg+XaPukWIfskQShRlLSR9yM6aORCRNAtw1oa+y65P+MQKzlqr/RA34pa92SSds7lP9wEFADsEzMONuDtrl3rx9wHonM+l5HVuliGIDoQ1lb6FZqsVHTiRwBMRXR2aJOOnRFB2XHMy5P8Qn2KIBynKIjIfBE5DhHwdQoinGG7dqgp+CvpADGN9TZAlygrSz5I2/o+IlSSDeYeKQTpD6f1G3qt4r5PjyESG9OtEGEuDd11na9L+15QLnkookTrFldvUTnchSJya4i6AtCatJsOq+z1VU3WogFEYdRe0CMCn9TGjUEEc9sUETC3oqLleRF5TblLGRHaGA3SH8JJJSKQ8Fm6Qm9UVk4AnyA5Uo+fDoGtSUdAevGxKEXu746uFMMXATzn9JBwMT2q7ujvIwIlr6bv/F5E/hBnYYjIkpQ+N6HrUNjeJwhH8WVtfAFAWUTeQAQrn5bA8mxw7ld53NpAxRJuQsY4pXeaTuRKiCDyGzkx4lfgEgDvqULnx2n9KhzWFofHUdzrdIByzGIqiMjLAI7UeM4qinY3EZTn/E0TzctHZMRxCzuk1aGUlznu0IN3ESXn3l+vaZVi+t1p+0Xo5L/sWP3WfmU7LtHmONdgV+Ygx/rbvMhwk9eECDxr1zNpHNCIQgmmzTjW8tjfokdj5g6lXHJ/5ZDi9f9z0LhtCBBwmguMI+oKfcpN0PqhHuBQ0bZtwTB2bdBqRPYelj2V2Or7KKIscPv9gWrKs42VOeqy+g36FUHkUEqLInKLKl5N6J4eX+tVUjFxhYg8qNyh7ExKuz6eohgaQQxBVyJMi+MgSxL0hw30HSOABTkdSMtt15u+siGX+QKOVoW0uU6i6NQyHlMHVJjF9Yj7btC3ggPBhPtArgzAMJyDHcFVguebgveKqkPNjCG6Pnn1CYJw7vC5ago+hq4En3KOgbTnm1VuTxaRRa4OK+d9N0HrABjsxFlZRNqVXXc4vWGh/rbUKSUi7wa7xth7m7o2zRGRBRnS85JlXy/utdlnQqlO255N8lMAznOePjjNuRAoZ+bIKToC/yuAo0RkfkJO5RKnwK4O4FqSL+jqL7h72zrfw8Uk5wHYTX9bQ1PvCs6CsRzLvZ27eq5rd7nWBaO+hdLy0CuW6xXkYn5KkUtZQ+yP0O3pnLJJx3AF4vikljzZY1lC9O0+s4z1H+Za6A1OIX2UKAQazNH/J6go2QHAemoZCKJYw8MAHgVwG4D73GZfscqZ+QI0j/OkHu7KreoeL6H+s78zj1099Uh/4Bae5SuxjDAxIiLvxU14NXmshPMdFQEtzsNnCmizfvfxF7tncZJCIMLs/fmIthU4U0Ta650kxXIW7MD5mP4M0j61rZAcIoEwCs4T140AnP+iknXgq01SyKX8O+4z1GeK4cTVSwxaxlAAHxGRGa7uFvWrLFYfyWg1k0si8l4j6u0vOoY/lU5WkD4V0v5P0IOabU8Ld2809aC8WsdG8CG6bNU7dn8gov0gWtRKENTvOvcAm0t1BVflRllWswsglhutO3woL5fmJuw6oKwnr5uZ98CSBnDPFV6HaLQGrujl2eqB7GiQg87HYYwDDQIwVkReybM77sCVzxavyx53UPof9gKHuLE3OcQK64eoMqFNql23NYBTfAbRXlRUj6JhQc2SMbe5ucOHYNm9qc0kbVeOMF7Nz7cA/Eo3Hx+Q7/1EwRy4gqtpgDA4ChFmclAg/yXgAHaPgTUxVO9bLGOIfn9FROYNkFg/svtJnq7JvH6/rFLMFs7hofb+L24XnJJuxh67R+WADtHHiEEjq+MQHVmU178Qjh1j/jcuMxdRzsl7QDd4Xp+9Ch9GBqGf89GViseMi8f/hb/H/V/ub4vuQ6lYOS7xeQCnA9jQjYXXHczqWKx6QZtbSAXVH1ZFd/ym+RqeA3CMwvf6jQ/iQ6tpO9OziChf00A2SwNl6NpGuV2JoxPdo5yDEcH5/WVc4U0DzQ6YnP1Mueyv5Q9wiJ7zR9g4nIIoqadVTdEh+ieIHFNQLlFB5PJejCjpZ5FyjMsRZZlbotIAZ+inRGHu7PPrdFVv2l85wworAmqZDIevGOJ2x1+S4pfwm4wv9lsY9Sefw8CVQd7roWjTg/2eym4j1nLMPlA9cwTBwNVniGIdkrdmEBGzSR63InGGgQBPgo9Cv+8I4IuIzsWy87XaEGWQ3wPgbyIyc0XCOgwQRDKnWAqbV0vE/A1lvzdDNZR3f7v+H4BuAUkEujQ+AAAAAElFTkSuQmCC" alt="Brain and Mind"></div>
    <div>
      <div class="brand-name">Brain &amp; Mind Academy</div>
      <div class="series-name">Sopaan <span style="font-weight:400;font-size:14px;color:#CFD7EA;">Practice Series</span></div>
    </div>
  </div>
  <div class="chapter-eyebrow">Calculus I · Test Series</div>
  <div class="chapter-title">Calculus I: 8 Timed Tests</div>
  <div class="chapter-sub">Test 1 → Test 8 · rising difficulty · 55 minutes each</div><div class="chapter-credit">Every test covers Sections 2.2–2.7, 3.1–3.9, 4.1–4.4, 4.6, 4.8 and 5.1–5.5</div>
  <div class="chapter-progress">
    <div class="cp-track"><div class="cp-fill" id="cpFill"></div></div>
    <div class="cp-label" id="cpLabel">0% complete</div>
  </div>
  <div class="who-row"><button class="mode-pill" id="modePill" hidden>Choose a mode</button><span class="who" id="whoBar" hidden></span></div>
</header>

<nav class="tabbar"><div class="tabbar-inner" id="tabbar"></div></nav>
<div class="sec-sub" id="secSub"></div><div class="slide-progress"><div class="sp-track"><div class="sp-fill" id="spFill"></div></div><div class="sp-label" id="spLabel">Question 1 of 49</div></div>
<div class="wrap" id="wrap"></div>
<footer class="brandfoot">Brain &amp; Mind Academy · Sopaan Practice Series · Calculus I<br>Topics follow the course schedule (Stewart, <i>Calculus</i>, Chapters 2–5). All questions and solutions are written by Brain &amp; Mind Academy.</footer>

<div class="navbar"><div class="navbar-inner" id="navbarInner"></div></div>
<button class="fab" id="paletteFab"><span>Questions</span><span class="fab-badge" id="fabBadge">0/49</span></button>

<div class="overlay" id="overlay">
  <div class="palette" role="dialog" aria-label="Question palette">
    <div class="palette-head"><h2 id="paletteTitle">Question palette</h2><button class="palette-close" id="paletteClose">&times;</button></div>
    <div class="palette-legend">
      <span><i class="dot current"></i>Current</span><span><i class="dot correct"></i>Correct</span>
      <span><i class="dot revealed"></i>Revealed</span><span><i class="dot skipped"></i>Skipped</span>
      <span><i class="dot locked"></i>Locked</span>
    </div>
    <div class="chip-grid" id="paletteBody"></div>
  </div>
</div>
<div class="toast" id="toast"></div>

<script>
(function(){
"use strict";

/* ================= audio ================= */
var audioCtx=null;
function ensureAudio(){ if(!audioCtx){ try{ audioCtx=new (window.AudioContext||window.webkitAudioContext)(); }catch(e){} } return audioCtx; }
function playTone(freqs,dur,type){
  var ctx=ensureAudio(); if(!ctx) return;
  try{
    var t0=ctx.currentTime;
    freqs.forEach(function(f,i){
      var o=ctx.createOscillator(), g=ctx.createGain();
      o.type=type||'sine'; o.frequency.value=f;
      var start=t0+i*dur;
      g.gain.setValueAtTime(0.0001,start);
      g.gain.exponentialRampToValueAtTime(0.16,start+0.02);
      g.gain.exponentialRampToValueAtTime(0.0001,start+dur);
      o.connect(g); g.connect(ctx.destination);
      o.start(start); o.stop(start+dur+0.02);
    });
  }catch(e){}
}
function playSuccess(){ playTone([523.25,659.25,783.99],0.11,'sine'); }
function playWrong(){ playTone([220,185],0.14,'square'); }
function playReveal(){ playTone([300,220],0.16,'triangle'); }

/* ================= helpers ================= */
function norm(s){
  return String(s===undefined||s===null?'':s).trim().toLowerCase().replace(/\s+/g,'')
    .replace(/[×∗*·]/g,'x').replace(/÷/g,'/').replace(/–|—|−/g,'-')
    .replace(/[²]/g,'^2').replace(/[³]/g,'^3').replace(/[⁴]/g,'^4').replace(/[⁵]/g,'^5')
    .replace(/[⁶]/g,'^6').replace(/[⁷]/g,'^7').replace(/[⁸]/g,'^8').replace(/[⁹]/g,'^9')
    .replace(/\^/g,'');
}
function parseNum(s){
  if(s===undefined||s===null) return null;
  var t=String(s).trim().replace(/,/g,'').replace(/[−–—]/g,'-').replace(/\s+/g,''); if(t==='') return null;
  var neg=false; if(t[0]==='-'){neg=true;t=t.slice(1);}
  var m=t.match(/^(\d+)\/(\d+)$/);
  if(m){ var v=parseInt(m[1],10)/parseInt(m[2],10); return neg?-v:v; }
  if(/^\d+(\.\d+)?$/.test(t)){ var v2=parseFloat(t); return neg?-v2:v2; }
  return null;
}
/* ---- expression checker: compares answers like (P-2w)/2 and P/2-w at random values ---- */
function exprPrep(s){
  return String(s).toLowerCase().replace(/\s+/g,'').replace(/^[a-z]\(x\)=/i,'').replace(/^[a-z]=/i,'').replace(/[×∗·]/g,'*').replace(/÷/g,'/').replace(/[−–—]/g,'-')
    .replace(/²/g,'^2').replace(/³/g,'^3').replace(/⁴/g,'^4').replace(/⁵/g,'^5').replace(/⁶/g,'^6').replace(/⁷/g,'^7').replace(/⁸/g,'^8').replace(/⁹/g,'^9').replace(/π/g,'#').replace(/pi/gi,'#').replace(/½/g,'(1/2)');
}
function exprCompile(src){
  var s=exprPrep(src), i=0, toks=[], absDepth=0;
  while(i<s.length){
    var ch=s[i];
    if(/[0-9.]/.test(ch)){ var j=i; while(j<s.length && /[0-9.]/.test(s[j])) j++; toks.push({k:'n',v:parseFloat(s.slice(i,j))}); i=j; continue; }
    if(/[a-zA-Z#]/.test(ch)){ toks.push({k:'v',v:ch}); i++; continue; }
    if(ch==='|'){ var pv=toks[toks.length-1]; var opn=(absDepth===0)||!pv||('+-*/^(['.indexOf(pv.k)>=0); if(opn){ absDepth++; toks.push({k:'['}); } else { absDepth--; toks.push({k:']'}); } i++; continue; }
    if('+-*/^()'.indexOf(ch)>=0){ toks.push({k:ch}); i++; continue; }
    return null;
  }
  var out=[];
  for(var t=0;t<toks.length;t++){
    var a=toks[t], b=out[out.length-1];
    if(b && (b.k==='n'||b.k==='v'||b.k===')'||b.k===']') && (a.k==='n'||a.k==='v'||a.k==='('||a.k==='[')) out.push({k:'&'});
    out.push(a);
  }
  var p=0;
  function peek(){ return out[p]; }
  function parseE(){ var n=parseT(); while(peek() && (peek().k==='+'||peek().k==='-')){ var o=out[p++].k, r=parseT(); n=(function(l,r,o){return function(e){ return o==='+'?l(e)+r(e):l(e)-r(e); };})(n,r,o); } return n; }
  function parseI(){ var n=parseU(); while(peek() && peek().k==='&'){ p++; var r=parseP(); n=(function(l,r){return function(e){ return l(e)*r(e); };})(n,r); } return n; }
  function parseT(){ var n=parseI(); while(peek() && (peek().k==='*'||peek().k==='/')){ var o=out[p++].k, r=parseI(); n=(function(l,r,o){return function(e){ return o==='*'?l(e)*r(e):l(e)/r(e); };})(n,r,o); } return n; }
  function parseU(){ if(peek() && peek().k==='-'){ p++; var u=parseU(); return function(e){ return -u(e); }; } if(peek() && peek().k==='+'){ p++; return parseU(); } return parseP(); }
  function parseP(){ var b=parseA(); if(peek() && peek().k==='^'){ p++; var x=parseU(); return function(e){ return Math.pow(b(e),x(e)); }; } return b; }
  function parseA(){
    var t=out[p++]; if(!t) throw 0;
    if(t.k==='n') return function(){ return t.v; };
    if(t.k==='v') return t.v==='#' ? function(){ return Math.PI; } : function(e){ return e[t.v]; };
    if(t.k==='('){ var n=parseE(); if(!peek()||peek().k!==')') throw 0; p++; return n; }
    if(t.k==='['){ var m=parseE(); if(!peek()||peek().k!==']') throw 0; p++; return function(e){ return Math.abs(m(e)); }; }
    throw 0;
  }
  try{ var f=parseE(); if(p!==out.length) return null; return f; }catch(e){ return null; }
}
function exprEqual(input,answer){
  var f=exprCompile(input), g=exprCompile(answer); if(!f||!g) return false;
  var hits=0;
  for(var trial=0;trial<8;trial++){
    var env={}; 'abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ'.split('').forEach(function(c){ env[c]=1.3+Math.random()*4.1; });
    var x=f(env), y=g(env);
    if(!isFinite(x)||!isFinite(y)) continue;
    if(Math.abs(x-y)>1e-7*Math.max(1,Math.abs(x),Math.abs(y))) return false;
    hits++;
  }
  return hits>=3;
}
function wordsNorm(s){ return String(s||'').toLowerCase().replace(/\band\b/g,' ').replace(/[^a-z]/g,''); }
function listNorm(s){ return (String(s||'').replace(/[−–—]/g,'-').replace(/(\d) (?=\d{3}\b)/g,'$1').match(/-?\d+(\.\d+)?/g)||[]).join(','); }
function powNorm(s){ return String(s||'').toLowerCase().replace(/\s+/g,'').replace(/[×∗*·.]/g,'x').replace(/[⁰¹²³⁴⁵⁶⁷⁸⁹]+/g,function(m){ return '^'+m.split('').map(function(c){ return '⁰¹²³⁴⁵⁶⁷⁸⁹'.indexOf(c); }).join(''); }).replace(/\^1(?!\d)/g,''); }
function fr(s){ return String(s).replace(/\{(\d+) (\d+)\/(\d+)\}/g,'<span class="mx">$1<span class="fq"><span>$2</span><span>$3</span></span></span>').replace(/\{(\d+)\/(\d+)\}/g,'<span class="fq"><span>$1</span><span>$2</span></span>'); }
function gcdI(a,b){ a=Math.abs(a); b=Math.abs(b); while(b){ var t=a%b; a=b; b=t; } return a; }
function fracParse(s){ s=String(s===undefined||s===null?'':s).trim().replace(/[\u2044\u2215\u00f7]/g,'/').replace(/\s+/g,' ').replace(/\s*\/\s*/g,'/'); var m;
  if((m=s.match(/^(-?\d+)$/))) return {v:+m[1],form:'int',n:+m[1],d:1};
  if((m=s.match(/^(-?\d+)\/(\d+)$/))){ if(+m[2]===0) return null; return {v:m[1]/m[2],form:'frac',n:+m[1],d:+m[2]}; }
  if((m=s.match(/^(-?)(\d+)(?: |\+)(\d+)\/(\d+)$/))){ if(+m[4]===0) return null; var sg=m[1]?-1:1; return {v:sg*(+m[2]+m[3]/m[4]),form:'mixed',w:sg*m[2],n:+m[3],d:+m[4]}; }
  if((m=s.match(/^-?\d*\.\d+$/))) return {v:parseFloat(s),form:'dec'};
  return null; }
function fracOK(mode,input,answer){
  if(mode==='flist'){ var A=String(input).split(/[,;]/).map(function(x){return x.trim();}).filter(Boolean), K=String(answer).split(/[,;]/).map(function(x){return x.trim();});
    if(A.length!==K.length) return false; return A.every(function(x,i){ var a=fracParse(x), k=fracParse(K[i]); return a&&k&&Math.abs(a.v-k.v)<1e-9; }); }
  var a=fracParse(input), k=fracParse(answer); if(!a||!k) return false;
  var same=Math.abs(a.v-k.v)<1e-9; if(!same) return false;
  if(mode==='fv') return true;
  if(mode==='dec') return a.form==='dec'||a.form==='int';
  if(mode==='fe') return (a.form==='frac'&&k.form==='frac'&&a.n===k.n&&a.d===k.d)||(a.form==='int'&&k.form==='int');
  if(mode==='fi') return a.form==='frac'||(a.form==='int'&&k.form==='int');
  if(mode==='fl') return a.form==='int'||(a.form==='frac'&&gcdI(a.n,a.d)===1)||(a.form==='mixed'&&a.n<a.d&&gcdI(a.n,a.d)===1);
  if(mode==='fm') return a.form==='int'||(a.form==='mixed'&&a.n>0&&a.n<a.d&&gcdI(a.n,a.d)===1);
  return false; }
function answerMatches(input,answer,accept,expr){
  if(expr==='dec'||expr==='fv'||expr==='fe'||expr==='fl'||expr==='fm'||expr==='fi'||expr==='flist'){ if(input===undefined||input===null||String(input).trim()==='') return false; return fracOK(expr,input,answer); }
  if(input===undefined||input===null||String(input).trim()==='') return false;
  if(expr==='words'){ return [answer].concat(accept||[]).some(function(a){ if(/\d/.test(a)) return norm(a)===norm(input); var w=wordsNorm(a); return w!=='' && w===wordsNorm(input); }); }
  if(expr==='list'){ return [answer].concat(accept||[]).some(function(a){ return listNorm(a)===listNorm(input); }); }
  if(expr==='pow'){ return [answer].concat(accept||[]).some(function(a){ return powNorm(a)===powNorm(input); }); }
  if(expr==='time'){ var tn=function(x){ var t=String(x).toLowerCase().replace(/[\s.]/g,'').replace(/[:h]/g,''); if(/^\d{3}(am|pm)?$/.test(t)) t='0'+t; return t; }; return [answer].concat(accept||[]).some(function(a){ return tn(a)===tn(input); }); }
  if(expr==='glist'){ var gn=function(x){ return String(x).toUpperCase().split(/[\s,;]+/).filter(Boolean).sort().join(','); }; return [answer].concat(accept||[]).some(function(a){ return gn(a)===gn(input); }); }
  if(expr==='coord'){ var cn=function(x){ return String(x).replace(/[\u2212\u2013\u2014]/g,'-').replace(/[\s()\[\]]/g,''); }; return [answer].concat(accept||[]).some(function(a){ return cn(a)===cn(input); }); }
  if(expr==='dlist'){ var dn=function(x){ return (String(x).replace(/[−–—]/g,'-').match(/-?\d*\.?\d+/g)||[]).map(Number).join(','); }; return [answer].concat(accept||[]).some(function(a){ return dn(a)===dn(input); }); }
  if(expr==='set'){ var sn=function(x){ return (String(x).match(/-?\d+/g)||[]).map(Number).sort(function(a,b){return a-b;}).join(','); }; return [answer].concat(accept||[]).some(function(a){ return sn(a)===sn(input); }); }
  if(expr==='primes'){ var pn=function(x){ var t=powNorm(x).replace(/[^0-9x^]/g,''); var out=[]; t.split('x').forEach(function(tok){ if(!tok) return; var m=tok.split('^'); var b=+m[0], e=m[1]?+m[1]:1; for(var i=0;i<e;i++) out.push(b); }); return out.sort(function(a,b){return a-b;}).join(','); }; return [answer].concat(accept||[]).some(function(a){ return pn(a)===pn(input); }); }
  if(expr==='angle'){ var an=function(x){ return String(x).toUpperCase().replace(/[^A-Z]/g,''); }; var k=an(answer), v=an(input); return v===k || v===k.split('').reverse().join(''); }
  if(expr==='trans'){ var tv=function(x){ var s=String(x).toLowerCase().replace(/[−–—]/g,'-').replace(/\b(units?|squares?|and|then|steps?|to|the|a)\b/g,' ').replace(/[,;.]/g,' '); var re=/(\d+)\s*(right|left|up|down|r|l|u|d)\b/g, m, dx=0, dy=0, n=0; while((m=re.exec(s))){ var v=+m[1], d=m[2][0]; if(d==='r')dx+=v; else if(d==='l')dx-=v; else if(d==='u')dy+=v; else dy-=v; n++; } if(!n||s.replace(re,'').replace(/\s+/g,'')!=='') return null; return dx+','+dy; }; var ti=tv(input); return ti!==null && [answer].concat(accept||[]).some(function(a){ return tv(a)===ti; }); }
  if(expr==='rot'){ var rv=function(x){ var s=String(x).toLowerCase().replace(/quarter[\s-]*turn/g,'90').replace(/half[\s-]*turn/g,'180').replace(/three[\s-]*quarter[\s-]*turn/g,'270'); var m=s.match(/\b(90|180|270)\b/); if(!m) return null; var a=+m[1]; if(a===180) return '180'; var dir=/anti|counter|acw|ccw/.test(s)?-1:(/clockwise|\bcw\b/.test(s)?1:0); if(!dir) return null; return String(((a*dir)%360+360)%360); }; var ri=rv(input); return ri!==null && ri===rv(answer); }
  if(expr==='expanded'){ var f=function(x){ return String(x).replace(/\s+/g,'').replace(/,/g,''); }; return [answer].concat(accept||[]).some(function(a){ return f(a)===f(input); }); }
  if(expr===true && input!==undefined && input!==null && String(input).trim()!==''){
    if(exprEqual(input,answer)) return true;
    var alt=String(input).replace(/\/\s*(\d+(?:\.\d+)?)\s*([a-zA-Z(])/g,'/$1*$2'); if(alt!==String(input) && exprEqual(alt,answer)) return true;
    return (accept||[]).some(function(a){ return exprEqual(input,a); });
  }
  if(input===undefined||input===null||String(input).trim()==='') return false;
  var n1=parseNum(input), n2=parseNum(answer);
  if(n1!==null && n2!==null){ if(Math.abs(n1-n2)<1e-3) return true; return (accept||[]).some(function(a){ var n3=parseNum(a); return n3!==null && Math.abs(n1-n3)<1e-3; }); }
  var cands=[answer].concat(accept||[]); var ni=norm(input);
  for(var i=0;i<cands.length;i++){ if(norm(cands[i])===ni) return true; }
  return false;
}
function esc(s){ return String(s).replace(/&/g,'&amp;').replace(/</g,'&lt;'); }

/* ================= DATA ================= */
var AR_OPTIONS = ["Both A and R are true, and R is the correct explanation of A","Both A and R are true, but R is NOT the correct explanation of A","A is true but R is false","A is false but R is true"];
var THEORY = "<div class=\"hub\"><div class=\"hub-card\"><h3>📝 Eight timed tests · 55 minutes each</h3><p>Every test covers the whole Calculus I syllabus, from limits to the substitution rule. The difficulty rises one step from each test to the next: start at Test 1 and climb.</p><div class=\"hub-btns\"><button class=\"hub-btn primary\" data-go=\"s1\">🟢 Test 1 · Foundation</button><button class=\"hub-btn\" data-go=\"s2\">🟢 Test 2 · Foundation+</button><button class=\"hub-btn\" data-go=\"s3\">🔵 Test 3 · Standard</button><button class=\"hub-btn\" data-go=\"s4\">🔵 Test 4 · Standard+</button><button class=\"hub-btn\" data-go=\"s5\">🟣 Test 5 · Exam level</button><button class=\"hub-btn\" data-go=\"s6\">🟠 Test 6 · Challenging</button><button class=\"hub-btn\" data-go=\"s7\">🔴 Test 7 · Advanced</button><button class=\"hub-btn\" data-go=\"s8\">⚫ Test 8 · Hardest</button><button class=\"hub-btn primary\" data-go=\"report\">📊 View my report</button></div></div></div><section class=\"note\" id=\"nintro\"><h2>Calculus I · Test Series</h2><div class=\"keybox\"><b>How to take a test</b><br>1. Switch to <b>Quiz mode</b> and open a test tab.<br>2. Press <b>Start</b>: a 55-minute timer begins and stays at the top of the screen.<br>3. You get <b>one try</b> per question; worked solutions appear when you finish.<br>4. When time runs out, your answers are <b>submitted automatically</b>.<br>5. Open <b>📊 My report</b> to compare your scores across the eight tests.<br><br><b>No calculator</b> unless a question asks for a rounded answer. To practise without the clock, use <b>Learning mode</b>, which allows retries.</div><h4>The difficulty ladder</h4><div class=\"tscroll\"><table class=\"ttab\"><tr><th>Test</th><th>Level</th><th>What to expect</th><th>Questions</th></tr><tr><td>🟢 1</td><td><b>Foundation</b></td><td>one-step use of a rule or definition</td><td>30 (14 MCQ, 16 typed)</td></tr><tr><td>🟢 2</td><td><b>Foundation+</b></td><td>one or two steps; simple compositions</td><td>30 (15 MCQ, 15 typed)</td></tr><tr><td>🔵 3</td><td><b>Standard</b></td><td>typical textbook exercises</td><td>30 (14 MCQ, 16 typed)</td></tr><tr><td>🔵 4</td><td><b>Standard+</b></td><td>two-step combinations of rules</td><td>30 (14 MCQ, 16 typed)</td></tr><tr><td>🟣 5</td><td><b>Exam level</b></td><td>final-exam standard</td><td>30 (15 MCQ, 15 typed)</td></tr><tr><td>🟠 6</td><td><b>Challenging</b></td><td>multi-concept problems</td><td>30 (16 MCQ, 14 typed)</td></tr><tr><td>🔴 7</td><td><b>Advanced</b></td><td>longer reasoning; harder applications</td><td>25 (11 MCQ, 14 typed)</td></tr><tr><td>⚫ 8</td><td><b>Hardest</b></td><td>honours / AP BC challenge level</td><td>25 (12 MCQ, 13 typed)</td></tr></table></div><p>Tests 7 and 8 have 25 questions, because each one takes longer. A good target is 80% before moving up a level.</p><h4>Syllabus covered in every test</h4><div class=\"tscroll\"><table class=\"ttab\"><tr><th>Block</th><th>Sections</th></tr><tr><td>Limits &amp; continuity</td><td>2.2 Limit of a function · 2.3 Limit laws · 2.4 Continuity · 2.5 Limits involving infinity</td></tr><tr><td>The derivative</td><td>2.6 Derivatives and rates of change · 2.7 The derivative as a function</td></tr><tr><td>Differentiation rules</td><td>3.1 Polynomials &amp; exponentials · 3.2 Product &amp; quotient · 3.3 Trig · 3.4 Chain rule · 3.5 Implicit · 3.6 Inverse trig · 3.7 Logarithms</td></tr><tr><td>Applications</td><td>3.8 Rates of change · 3.9 Linear approximation · 4.1 Related rates · 4.2 Max &amp; min · 4.3–4.4 Shapes of curves · 4.6 Optimization · 4.8 Antiderivatives</td></tr><tr><td>Integrals</td><td>5.1 Areas &amp; distances · 5.2 Definite integral · 5.3 Evaluating · 5.4 Fundamental Theorem · 5.5 Substitution</td></tr></table></div><h4>Typing answers</h4><ul><li>Numbers: integers, decimals or fractions, e.g. <span class=\"mono\">-4/5</span> or <span class=\"mono\">1.125</span>.</li><li>Expressions: use ^ for powers, <span class=\"mono\">sqrt( )</span>, <span class=\"mono\">e^x</span>, <span class=\"mono\">ln( )</span> and <span class=\"mono\">pi</span>. Any equivalent form is accepted.</li><li>Exact answers (like −π or 1/√3) must be typed exactly, e.g. <span class=\"mono\">-pi</span> or <span class=\"mono\">1/sqrt(3)</span>, unless the question asks you to round.</li></ul><h4>Before you start</h4><ul style=\"list-style:none;padding-left:2px\"><li>✔ I have 55 minutes free, without interruptions.</li><li>✔ I have paper and a pen for working.</li><li>✔ I will skip a question I am stuck on and come back to it.</li><li>✔ After each test I will read the worked solutions to the questions I missed.</li></ul></section>";
var REPORT = [["s1", "A", "Test 1 · Foundation"], ["s2", "B", "Test 2 · Foundation+"], ["s3", "C", "Test 3 · Standard"], ["s4", "D", "Test 4 · Standard+"], ["s5", "E", "Test 5 · Exam level"], ["s6", "F", "Test 6 · Challenging"], ["s7", "G", "Test 7 · Advanced"], ["s8", "H", "Test 8 · Hardest"]];
var SECTIONS = [{"id": "s1", "label": "Test 1 · Foundation", "sub": "30 questions · 55 minutes · Level 1 of 8: one-step use of a rule or definition", "slides": [{"kind": "blank", "p": "The graph of f is shown. Find lim<sub>x→1</sub> f(x).", "tag": "2.2 Limits", "marks": "", "flat": [{"t": "limit = __B1__", "a": {"B1": "3"}}], "sol": "As x approaches 1 from either side, the curve heads to the open circle at height 3.\nThe solid dot only tells you that f(1) = 1; the value at x = 1 does not affect the limit.\nSo lim f(x) as x→1 is 3.", "fig": "<div style=\"width:100%;max-width:340px;margin:0 auto\"><svg class=\"figsvg\" viewBox=\"0 0 300 180\" role=\"img\" aria-label=\"Graph of f: an arch from (0, 0) up to (2, 4) and down to (4, 0), with an open circle at (1, 3) and a solid dot at (1, 1)\"><line class=\"tk\" x1=\"40\" y1=\"155\" x2=\"282.0\" y2=\"155\"/><line class=\"tk\" x1=\"40\" y1=\"155\" x2=\"40\" y2=\"11.0\"/><line class=\"tk\" x1=\"95\" y1=\"152\" x2=\"95\" y2=\"158\"/><text class=\"lb\" x=\"95\" y=\"171\" text-anchor=\"middle\">1</text><line class=\"tk\" x1=\"150\" y1=\"152\" x2=\"150\" y2=\"158\"/><text class=\"lb\" x=\"150\" y=\"171\" text-anchor=\"middle\">2</text><line class=\"tk\" x1=\"205\" y1=\"152\" x2=\"205\" y2=\"158\"/><text class=\"lb\" x=\"205\" y=\"171\" text-anchor=\"middle\">3</text><line class=\"tk\" x1=\"260\" y1=\"152\" x2=\"260\" y2=\"158\"/><text class=\"lb\" x=\"260\" y=\"171\" text-anchor=\"middle\">4</text><line class=\"tk\" x1=\"37\" y1=\"123\" x2=\"43\" y2=\"123\"/><text class=\"lb\" x=\"30\" y=\"127\" text-anchor=\"middle\">1</text><line class=\"tk\" x1=\"37\" y1=\"91\" x2=\"43\" y2=\"91\"/><text class=\"lb\" x=\"30\" y=\"95\" text-anchor=\"middle\">2</text><line class=\"tk\" x1=\"37\" y1=\"59\" x2=\"43\" y2=\"59\"/><text class=\"lb\" x=\"30\" y=\"63\" text-anchor=\"middle\">3</text><line class=\"tk\" x1=\"37\" y1=\"27\" x2=\"43\" y2=\"27\"/><text class=\"lb\" x=\"30\" y=\"31\" text-anchor=\"middle\">4</text><polyline class=\"arm\" points=\"40.0,155.0 41.4,151.8 42.8,148.7 44.1,145.6 45.5,142.5 46.9,139.5 48.2,136.5 49.6,133.6 51.0,130.7 52.4,127.8 53.8,125.0 55.1,122.2 56.5,119.5 57.9,116.8 59.2,114.1 60.6,111.5 62.0,108.9 63.4,106.4 64.8,103.9 66.1,101.4 67.5,99.0 68.9,96.6 70.2,94.3 71.6,92.0 73.0,89.7 74.4,87.5 75.8,85.3 77.1,83.2 78.5,81.1 79.9,79.0 81.2,77.0 82.6,75.0 84.0,73.1 85.4,71.2 86.8,69.3 88.1,67.5 89.5,65.7 90.9,64.0 92.2,62.3 93.6,60.6 95.0,59.0 96.4,57.4 97.8,55.9 99.1,54.4 100.5,52.9 101.9,51.5 103.2,50.1 104.6,48.8 106.0,47.5 107.4,46.2 108.8,45.0 110.1,43.8 111.5,42.7 112.9,41.6 114.2,40.5 115.6,39.5 117.0,38.5 118.4,37.6 119.8,36.7 121.1,35.8 122.5,35.0 123.9,34.2 125.2,33.5 126.6,32.8 128.0,32.1 129.4,31.5 130.8,30.9 132.1,30.4 133.5,29.9 134.9,29.4 136.2,29.0 137.6,28.6 139.0,28.3 140.4,28.0 141.8,27.7 143.1,27.5 144.5,27.3 145.9,27.2 147.2,27.1 148.6,27.0 150.0,27.0 151.4,27.0 152.8,27.1 154.1,27.2 155.5,27.3 156.9,27.5 158.2,27.7 159.6,28.0 161.0,28.3 162.4,28.6 163.8,29.0 165.1,29.4 166.5,29.9 167.9,30.4 169.2,30.9 170.6,31.5 172.0,32.1 173.4,32.8 174.8,33.5 176.1,34.2 177.5,35.0 178.9,35.8 180.2,36.7 181.6,37.6 183.0,38.5 184.4,39.5 185.8,40.5 187.1,41.6 188.5,42.7 189.9,43.8 191.2,45.0 192.6,46.2 194.0,47.5 195.4,48.8 196.8,50.1 198.1,51.5 199.5,52.9 200.9,54.4 202.2,55.9 203.6,57.4 205.0,59.0 206.4,60.6 207.8,62.3 209.1,64.0 210.5,65.7 211.9,67.5 213.2,69.3 214.6,71.2 216.0,73.1 217.4,75.0 218.8,77.0 220.1,79.0 221.5,81.1 222.9,83.2 224.2,85.3 225.6,87.5 227.0,89.7 228.4,92.0 229.8,94.3 231.1,96.6 232.5,99.0 233.9,101.4 235.2,103.9 236.6,106.4 238.0,108.9 239.4,111.5 240.8,114.1 242.1,116.8 243.5,119.5 244.9,122.2 246.2,125.0 247.6,127.8 249.0,130.7 250.4,133.6 251.8,136.5 253.1,139.5 254.5,142.5 255.9,145.6 257.2,148.7 258.6,151.8 260.0,155.0\"/><circle class=\"pr\" cx=\"95\" cy=\"59\" r=\"4\"/><circle class=\"pt\" cx=\"95\" cy=\"123\" r=\"4\"/><text class=\"lb\" x=\"282.0\" y=\"171\" text-anchor=\"end\">x</text><text class=\"lb\" x=\"46\" y=\"14\" text-anchor=\"start\">y = f(x)</text></svg></div>"}, {"kind": "mcq", "text": "Evaluate lim<sub>x→2</sub> (3x² − x + 4).", "opts": ["38", "14", "6", "18"], "correct": 1, "tag": "2.3 Limit laws", "sol": "A polynomial is continuous, so substitute directly.\n3(2)² − 2 + 4 = 12 − 2 + 4 = 14.\nSquare only the 2, not 3·2: 3x² means 3·x²."}, {"kind": "blank", "p": "Evaluate lim<sub>x→4</sub> (x² − 16) / (x − 4).", "tag": "2.3 Limit laws", "marks": "", "flat": [{"t": "limit = __B1__", "a": {"B1": "8"}}], "sol": "Substitution gives 0/0, so factor the top: x² − 16 = (x − 4)(x + 4).\nCancel x − 4 (allowed, since x ≠ 4 in the limit): the expression becomes x + 4.\nSubstitute x = 4: 8."}, {"kind": "mcq", "text": "At which value of x is f(x) = (x + 1) / (x − 3) discontinuous?", "opts": ["x = 3", "x = −1", "f is continuous everywhere", "x = −3"], "correct": 0, "tag": "2.4 Continuity", "sol": "A rational function is continuous wherever its denominator is not zero.\nx − 3 = 0 at x = 3, so f is undefined, and therefore discontinuous, there.\nAt x = −1 the numerator is zero, which only makes f(−1) = 0."}, {"kind": "blank", "p": "Evaluate lim<sub>x→∞</sub> (5x² + 1) / (2x² − 3).", "tag": "2.5 Limits at ∞", "marks": "", "flat": [{"t": "limit = __B1__", "a": {"B1": "5/2"}, "accept": ["2.5"]}], "sol": "The top and bottom have the same degree, so divide both by x².\n(5 + 1/x²)/(2 − 3/x²) → 5/2 as x → ∞.\nThe graph has the horizontal asymptote y = 5/2."}, {"kind": "mcq", "text": "Evaluate lim<sub>h→0</sub> [(3 + h)² − 9] / h.", "opts": ["0", "9", "3", "6"], "correct": 3, "tag": "2.6 Derivative", "sol": "This is the derivative of f(x) = x² at x = 3, written as a limit.\nExpand: (9 + 6h + h² − 9)/h = 6 + h.\nAs h → 0 the value tends to 6, which matches f′(3) = 2·3."}, {"kind": "mcq", "text": "If f is differentiable at x = a, which statement must be true?", "opts": ["f is not continuous at x = a", "f(a) = 0", "f ′(a) ≠ 0", "f is continuous at x = a"], "correct": 3, "tag": "2.7 Differentiability", "sol": "Theorem: if f is differentiable at a, then f is continuous at a.\nThe other statements can fail: f(x) = x² + 1 is differentiable at 0 with f(0) = 1 and f′(0) = 0.\nThe converse is false: |x| is continuous at 0 but not differentiable there."}, {"kind": "blank", "p": "Differentiate f(x) = x⁴ − 3x² + 7x.", "tag": "3.1 Power rule", "marks": "", "flat": [{"t": "f ′(x) = __B1__", "a": {"B1": "4x^3-6x+7"}, "expr": "calc"}], "sol": "Use the power rule on each term: d/dx xⁿ = nxⁿ⁻¹.\nd/dx x⁴ = 4x³, d/dx (−3x²) = −6x, d/dx 7x = 7.\nf′(x) = 4x³ − 6x + 7."}, {"kind": "blank", "p": "If f(x) = 2eˣ − x³, find f ′(0).", "tag": "3.1 Exponential", "marks": "", "flat": [{"t": "f ′(0) = __B1__", "a": {"B1": "2"}}], "sol": "d/dx eˣ = eˣ and d/dx x³ = 3x², so f′(x) = 2eˣ − 3x².\nf′(0) = 2e⁰ − 0 = 2."}, {"kind": "mcq", "text": "Find d/dx [ x eˣ ].", "opts": ["eˣ + x", "eˣ(x + 1)", "eˣ", "x eˣ"], "correct": 1, "tag": "3.2 Product rule", "sol": "Product rule: (uv)′ = u′v + uv′ with u = x and v = eˣ.\n(1)eˣ + x·eˣ = eˣ(x + 1).\nThe derivative of a product is not the product of the derivatives."}, {"kind": "blank", "p": "Differentiate f(x) = 3 sin x + 2 cos x.", "tag": "3.3 Trig", "marks": "", "flat": [{"t": "f ′(x) = __B1__", "a": {"B1": "3cos(x)-2sin(x)"}, "expr": "calc"}], "sol": "d/dx sin x = cos x and d/dx cos x = −sin x.\nf′(x) = 3cos x − 2sin x. Watch the minus sign from cos x."}, {"kind": "mcq", "text": "Find d/dx [ (2x + 1)⁵ ].", "opts": ["5(2x + 1)⁴", "10x(2x + 1)⁴", "(2x + 1)⁶ / 12", "10(2x + 1)⁴"], "correct": 3, "tag": "3.4 Chain rule", "sol": "Chain rule: outer function u⁵, inner u = 2x + 1.\nd/dx = 5(2x + 1)⁴ · (2x + 1)′ = 5(2x + 1)⁴ · 2 = 10(2x + 1)⁴.\n(2x + 1)⁶/12 is an antiderivative, not the derivative."}, {"kind": "blank", "p": "The circle x² + y² = 25 passes through (3, 4). Find dy/dx at (3, 4).", "tag": "3.5 Implicit", "marks": "", "flat": [{"t": "dy/dx = __B1__", "a": {"B1": "-3/4"}, "accept": ["-0.75"]}], "sol": "Differentiate both sides with respect to x: 2x + 2y·y′ = 0.\nSolve: y′ = −x/y.\nAt (3, 4): y′ = −3/4."}, {"kind": "blank", "p": "If f(x) = arctan x, find f ′(1).", "tag": "3.6 Inverse trig", "marks": "", "flat": [{"t": "f ′(1) = __B1__", "a": {"B1": "1/2"}, "accept": ["0.5"]}], "sol": "d/dx arctan x = 1/(1 + x²).\nf′(1) = 1/(1 + 1) = 1/2."}, {"kind": "mcq", "text": "Find d/dx [ ln(5x) ].", "opts": ["1/x", "1/(5x)", "(ln 5)/x", "5/x"], "correct": 0, "tag": "3.7 Logarithms", "sol": "Chain rule: d/dx ln u = u′/u with u = 5x, so the derivative is 5/(5x) = 1/x.\nAlternatively, ln(5x) = ln 5 + ln x, and ln 5 is a constant."}, {"kind": "mcq", "text": "A particle moves along a line with position s(t) = t² − 4t + 3 (metres, t in seconds). When is the particle at rest?", "opts": ["t = 3 s", "t = 2 s", "t = 1 s", "t = 4 s"], "correct": 1, "tag": "3.8 Motion", "sol": "At rest means velocity zero. v(t) = s′(t) = 2t − 4.\n2t − 4 = 0 gives t = 2 s.\nt = 1 and t = 3 are where the position is zero, not the velocity."}, {"kind": "blank", "p": "Use the linearization of f(x) = x³ at a = 1 to estimate (1.1)³.", "tag": "3.9 Linearization", "marks": "", "flat": [{"t": "(1.1)³ ≈ __B1__", "a": {"B1": "1.3"}, "accept": ["13/10"]}], "sol": "f(1) = 1 and f′(x) = 3x², so f′(1) = 3.\nL(x) = 1 + 3(x − 1).\n(1.1)³ ≈ L(1.1) = 1 + 0.3 = 1.3 (true value 1.331)."}, {"kind": "blank", "p": "The side of a square grows at 2 cm/s. How fast is its area increasing when the side is 5 cm?", "tag": "4.1 Related rates", "marks": "", "flat": [{"t": "dA/dt = __B1__ cm²/s", "a": {"B1": "20"}}], "sol": "A = s², so dA/dt = 2s · ds/dt.\nAt s = 5: dA/dt = 2(5)(2) = 20 cm²/s."}, {"kind": "mcq", "text": "The radius of a circular ripple grows at 3 cm/s. How fast is the area inside it growing when the radius is 4 cm?", "opts": ["6π cm²/s", "24π cm²/s", "16π cm²/s", "8π cm²/s"], "correct": 1, "tag": "4.1 Related rates", "sol": "A = πr², so dA/dt = 2πr · dr/dt.\nAt r = 4: dA/dt = 2π(4)(3) = 24π cm²/s.\nForgetting dr/dt gives 8π."}, {"kind": "mcq", "text": "Find all critical numbers of f(x) = x³ − 12x.", "opts": ["x = 0 only", "x = −2 and x = 2", "x = 2 only", "x = 0 and x = ±2√3"], "correct": 1, "tag": "4.2 Critical numbers", "sol": "f′(x) = 3x² − 12 = 3(x − 2)(x + 2).\nf′ = 0 at x = 2 and x = −2, and f′ exists everywhere.\n0 and ±2√3 are where f itself is zero."}, {"kind": "blank", "p": "Find the absolute maximum value of f(x) = 4x − x² on the interval [0, 3].", "tag": "4.2 Absolute extrema", "marks": "", "flat": [{"t": "absolute maximum = __B1__", "a": {"B1": "4"}}], "sol": "f′(x) = 4 − 2x = 0 at x = 2, which is in [0, 3].\nf(0) = 0, f(2) = 4, f(3) = 3.\nThe absolute maximum is 4."}, {"kind": "mcq", "text": "The graph of f is shown. On which interval is f ′(x) &lt; 0?", "opts": ["(−∞, 2)", "(−1, 2)", "(−1, ∞)", "(−∞, −1) and (2, ∞)"], "correct": 1, "tag": "4.3 Increasing/decreasing", "sol": "f′(x) &lt; 0 exactly where the graph of f is falling.\nThe graph rises up to its peak at x = −1, falls until its valley at x = 2, then rises.\nSo f′(x) &lt; 0 on (−1, 2).", "fig": "<div style=\"width:100%;max-width:340px;margin:0 auto\"><svg class=\"figsvg\" viewBox=\"0 0 300 180\" role=\"img\" aria-label=\"Graph of f: rises to a peak at x = −1, falls to a valley at x = 2, then rises again\"><line class=\"tk\" x1=\"40.0\" y1=\"62.6\" x2=\"280.0\" y2=\"62.6\"/><line class=\"tk\" x1=\"131.0\" y1=\"152.0\" x2=\"131.0\" y2=\"22.0\"/><line class=\"tk\" x1=\"48.3\" y1=\"59.6\" x2=\"48.3\" y2=\"65.6\"/><text class=\"lb\" x=\"48.3\" y=\"55.6\" text-anchor=\"middle\">−2</text><line class=\"tk\" x1=\"89.7\" y1=\"59.6\" x2=\"89.7\" y2=\"65.6\"/><text class=\"lb\" x=\"89.7\" y=\"77.6\" text-anchor=\"middle\">−1</text><line class=\"tk\" x1=\"172.4\" y1=\"59.6\" x2=\"172.4\" y2=\"65.6\"/><text class=\"lb\" x=\"172.4\" y=\"55.6\" text-anchor=\"middle\">1</text><line class=\"tk\" x1=\"213.8\" y1=\"59.6\" x2=\"213.8\" y2=\"65.6\"/><text class=\"lb\" x=\"213.8\" y=\"55.6\" text-anchor=\"middle\">2</text><line class=\"tk\" x1=\"255.2\" y1=\"59.6\" x2=\"255.2\" y2=\"65.6\"/><text class=\"lb\" x=\"255.2\" y=\"55.6\" text-anchor=\"middle\">3</text><polyline class=\"arm\" points=\"40.0,100.9 41.1,97.5 42.3,94.3 43.4,91.1 44.6,88.0 45.7,85.1 46.9,82.2 48.0,79.4 49.2,76.8 50.3,74.2 51.5,71.7 52.6,69.3 53.8,67.0 54.9,64.7 56.1,62.6 57.2,60.6 58.4,58.6 59.5,56.7 60.7,54.9 61.8,53.2 63.0,51.6 64.1,50.0 65.3,48.6 66.4,47.2 67.6,45.9 68.7,44.6 69.9,43.4 71.0,42.4 72.2,41.3 73.3,40.4 74.4,39.5 75.6,38.7 76.7,38.0 77.9,37.3 79.0,36.7 80.2,36.2 81.3,35.7 82.5,35.3 83.6,35.0 84.8,34.7 85.9,34.5 87.1,34.3 88.2,34.2 89.4,34.2 90.5,34.2 91.7,34.3 92.8,34.4 94.0,34.6 95.1,34.8 96.3,35.1 97.4,35.4 98.6,35.8 99.7,36.2 100.9,36.7 102.0,37.2 103.2,37.8 104.3,38.4 105.5,39.1 106.6,39.8 107.7,40.5 108.9,41.3 110.0,42.1 111.2,42.9 112.3,43.8 113.5,44.8 114.6,45.7 115.8,46.7 116.9,47.7 118.1,48.8 119.2,49.9 120.4,51.0 121.5,52.2 122.7,53.3 123.8,54.5 125.0,55.8 126.1,57.0 127.3,58.3 128.4,59.6 129.6,60.9 130.7,62.2 131.9,63.6 133.0,65.0 134.2,66.4 135.3,67.8 136.5,69.2 137.6,70.6 138.8,72.1 139.9,73.5 141.0,75.0 142.2,76.5 143.3,78.0 144.5,79.5 145.6,81.0 146.8,82.5 147.9,84.0 149.1,85.5 150.2,87.1 151.4,88.6 152.5,90.1 153.7,91.6 154.8,93.1 156.0,94.7 157.1,96.2 158.3,97.7 159.4,99.2 160.6,100.7 161.7,102.2 162.9,103.6 164.0,105.1 165.2,106.6 166.3,108.0 167.5,109.4 168.6,110.9 169.8,112.3 170.9,113.6 172.1,115.0 173.2,116.4 174.3,117.7 175.5,119.0 176.6,120.3 177.8,121.6 178.9,122.8 180.1,124.0 181.2,125.2 182.4,126.4 183.5,127.5 184.7,128.6 185.8,129.7 187.0,130.7 188.1,131.7 189.3,132.7 190.4,133.7 191.6,134.6 192.7,135.5 193.9,136.3 195.0,137.1 196.2,137.9 197.3,138.6 198.5,139.3 199.6,139.9 200.8,140.5 201.9,141.1 203.1,141.6 204.2,142.0 205.4,142.4 206.5,142.8 207.6,143.1 208.8,143.4 209.9,143.6 211.1,143.7 212.2,143.8 213.4,143.9 214.5,143.9 215.7,143.8 216.8,143.7 218.0,143.5 219.1,143.2 220.3,142.9 221.4,142.6 222.6,142.2 223.7,141.7 224.9,141.1 226.0,140.5 227.2,139.8 228.3,139.0 229.5,138.2 230.6,137.3 231.8,136.3 232.9,135.3 234.1,134.2 235.2,133.0 236.4,131.7 237.5,130.3 238.7,128.9 239.8,127.4 240.9,125.8 242.1,124.2 243.2,122.4 244.4,120.6 245.5,118.7 246.7,116.7 247.8,114.6 249.0,112.4 250.1,110.2 251.3,107.8 252.4,105.4 253.6,102.9 254.7,100.2 255.9,97.5 257.0,94.7 258.2,91.8 259.3,88.8 260.5,85.7 261.6,82.5 262.8,79.2 263.9,75.8 265.1,72.3 266.2,68.7 267.4,65.0 268.5,61.2 269.7,57.2\"/><text class=\"lb\" x=\"280.0\" y=\"77.6\" text-anchor=\"end\">x</text><text class=\"al\" x=\"137.0\" y=\"14\" text-anchor=\"start\">y = f(x)</text></svg></div>"}, {"kind": "blank", "p": "Find the x-coordinate of the inflection point of f(x) = x³ − 6x².", "tag": "4.3 Concavity", "marks": "", "flat": [{"t": "x = __B1__", "a": {"B1": "2"}}], "sol": "f′(x) = 3x² − 12x and f″(x) = 6x − 12.\nf″(x) = 0 at x = 2, and f″ changes sign there (negative before, positive after).\nThe inflection point is at x = 2."}, {"kind": "blank", "p": "Two positive numbers add up to 20. What is the largest possible value of their product?", "tag": "4.6 Optimization", "marks": "", "flat": [{"t": "largest product = __B1__", "a": {"B1": "100"}}], "sol": "Call the numbers x and 20 − x. Product P = x(20 − x) = 20x − x².\nP′ = 20 − 2x = 0 at x = 10, and P″ = −2 &lt; 0, so this is a maximum.\nP = 10 · 10 = 100."}, {"kind": "mcq", "text": "Find the most general antiderivative of f(x) = 3x² − 4x + 5.", "opts": ["6x − 4 + C", "x³ − 2x² + 5x + C", "x³ − 4x² + 5x + C", "3x³ − 4x² + 5x + C"], "correct": 1, "tag": "4.8 Antiderivatives", "sol": "Reverse the power rule: xⁿ → xⁿ⁺¹/(n + 1).\n3x² → x³, −4x → −2x², 5 → 5x; add a constant C.\nCheck: d/dx (x³ − 2x² + 5x) = 3x² − 4x + 5. (6x − 4 is the derivative, not the antiderivative.)"}, {"kind": "blank", "p": "Estimate the area under y = x + 1 from x = 0 to x = 4 using 4 rectangles of equal width and <b>left</b> endpoints (as in the figure).", "tag": "5.1 Riemann sums", "marks": "", "flat": [{"t": "L₄ = __B1__", "a": {"B1": "10"}}], "sol": "Δx = (4 − 0)/4 = 1; left endpoints 0, 1, 2, 3.\nL₄ = 1·(1 + 2 + 3 + 4) = 10.\nThis underestimates the exact area 12 because the line is rising.", "fig": "<div style=\"width:100%;max-width:340px;margin:0 auto\"><svg class=\"figsvg\" viewBox=\"0 0 300 185\" role=\"img\" aria-label=\"The line y = x + 1 on 0 to 4 with four rectangles of width 1 whose heights are the line values at the left endpoints\"><rect class=\"wg\" x=\"40\" y=\"134\" width=\"55\" height=\"26\"/><rect class=\"wg\" x=\"95\" y=\"108\" width=\"55\" height=\"52\"/><rect class=\"wg\" x=\"150\" y=\"82\" width=\"55\" height=\"78\"/><rect class=\"wg\" x=\"205\" y=\"56\" width=\"55\" height=\"104\"/><line class=\"tk\" x1=\"40\" y1=\"160\" x2=\"287.5\" y2=\"160\"/><line class=\"tk\" x1=\"40\" y1=\"160\" x2=\"40\" y2=\"14.400000000000006\"/><polyline class=\"arm\" points=\"40,134 276.5,22.200000000000017\"/><text class=\"lb\" x=\"95\" y=\"175\" text-anchor=\"middle\">1</text><text class=\"lb\" x=\"150\" y=\"175\" text-anchor=\"middle\">2</text><text class=\"lb\" x=\"205\" y=\"175\" text-anchor=\"middle\">3</text><text class=\"lb\" x=\"260\" y=\"175\" text-anchor=\"middle\">4</text><text class=\"lb\" x=\"30\" y=\"138\" text-anchor=\"middle\">1</text><text class=\"lb\" x=\"30\" y=\"112\" text-anchor=\"middle\">2</text><text class=\"lb\" x=\"30\" y=\"86\" text-anchor=\"middle\">3</text><text class=\"lb\" x=\"30\" y=\"60\" text-anchor=\"middle\">4</text><text class=\"lb\" x=\"30\" y=\"34\" text-anchor=\"middle\">5</text><text class=\"lb\" x=\"287.5\" y=\"175\" text-anchor=\"end\">x</text><text class=\"al\" x=\"205.0\" y=\"19.599999999999994\" text-anchor=\"start\">y = x + 1</text></svg></div>"}, {"kind": "blank", "p": "Evaluate ∫₀² 3x² dx.", "tag": "5.3 Evaluating", "marks": "", "flat": [{"t": "value = __B1__", "a": {"B1": "8"}}], "sol": "An antiderivative of 3x² is x³.\n[x³] from 0 to 2 = 8 − 0 = 8."}, {"kind": "mcq", "text": "Let g(x) = ∫₂ˣ (t² + 3t) dt. Find g ′(x).", "opts": ["x² + 3x − 10", "x³/3 + 3x²/2", "2x + 3", "x² + 3x"], "correct": 3, "tag": "5.4 FTC", "sol": "FTC Part 1: d/dx ∫ₐˣ f(t) dt = f(x).\nSo g′(x) = x² + 3x. The lower limit 2 is a constant and does not change the derivative."}, {"kind": "mcq", "text": "Find ∫ cos(3x) dx.", "opts": ["(1/3) sin(3x) + C", "−(1/3) sin(3x) + C", "3 sin(3x) + C", "sin(3x) + C"], "correct": 0, "tag": "5.5 Substitution", "sol": "Let u = 3x, so du = 3 dx and dx = du/3.\n∫ cos u · du/3 = (1/3) sin u + C = (1/3) sin(3x) + C.\nCheck: d/dx (1/3) sin(3x) = cos(3x)."}, {"kind": "blank", "p": "Evaluate ∫₀¹ e^(2x) dx. Give the exact value.", "tag": "5.5 Substitution", "marks": "", "flat": [{"t": "value = __B1__", "a": {"B1": "(e^2-1)/2"}, "expr": "calc"}], "sol": "Let u = 2x, du = 2 dx; x = 0 → u = 0, x = 1 → u = 2.\n∫₀² (1/2)eᵘ du = (1/2)[eᵘ]₀² = (e² − 1)/2."}]}, {"id": "s2", "label": "Test 2 · Foundation+", "sub": "30 questions · 55 minutes · Level 2 of 8: one or two steps; simple compositions", "slides": [{"kind": "mcq", "text": "The graph of g is shown. Which statement is true?", "opts": ["lim<sub>x→1</sub> g(x) = 1", "lim<sub>x→3⁺</sub> g(x) = 3", "lim<sub>x→1</sub> g(x) = 3", "lim<sub>x→3</sub> g(x) = 3"], "correct": 0, "tag": "2.2 Limits", "sol": "Near x = 1 the line y = x approaches height 1 from both sides, so lim g(x) as x→1 is 1, even though g(1) = 3.\nAt x = 3 the left-hand limit is 3 but the right-hand limit is 1.\nSo lim g(x) as x→3 does not exist, and the right-hand limit is 1, not 3.", "fig": "<div style=\"width:100%;max-width:340px;margin:0 auto\"><svg class=\"figsvg\" viewBox=\"0 0 300 180\" role=\"img\" aria-label=\"Graph of g: the line y = x from (0, 0) to a solid dot at (3, 3), with an open circle at (1, 1) and a solid dot at (1, 3); then a line from an open circle at (3, 1) to a solid dot at (5, 2)\"><line class=\"tk\" x1=\"40\" y1=\"150\" x2=\"288.4\" y2=\"150\"/><line class=\"tk\" x1=\"40\" y1=\"150\" x2=\"40\" y2=\"20.400000000000006\"/><line class=\"tk\" x1=\"86\" y1=\"147\" x2=\"86\" y2=\"153\"/><text class=\"lb\" x=\"86\" y=\"166\" text-anchor=\"middle\">1</text><line class=\"tk\" x1=\"132\" y1=\"147\" x2=\"132\" y2=\"153\"/><text class=\"lb\" x=\"132\" y=\"166\" text-anchor=\"middle\">2</text><line class=\"tk\" x1=\"178\" y1=\"147\" x2=\"178\" y2=\"153\"/><text class=\"lb\" x=\"178\" y=\"166\" text-anchor=\"middle\">3</text><line class=\"tk\" x1=\"224\" y1=\"147\" x2=\"224\" y2=\"153\"/><text class=\"lb\" x=\"224\" y=\"166\" text-anchor=\"middle\">4</text><line class=\"tk\" x1=\"270\" y1=\"147\" x2=\"270\" y2=\"153\"/><text class=\"lb\" x=\"270\" y=\"166\" text-anchor=\"middle\">5</text><line class=\"tk\" x1=\"37\" y1=\"114\" x2=\"43\" y2=\"114\"/><text class=\"lb\" x=\"30\" y=\"118\" text-anchor=\"middle\">1</text><line class=\"tk\" x1=\"37\" y1=\"78\" x2=\"43\" y2=\"78\"/><text class=\"lb\" x=\"30\" y=\"82\" text-anchor=\"middle\">2</text><line class=\"tk\" x1=\"37\" y1=\"42\" x2=\"43\" y2=\"42\"/><text class=\"lb\" x=\"30\" y=\"46\" text-anchor=\"middle\">3</text><line class=\"arm\" x1=\"40\" y1=\"150\" x2=\"178\" y2=\"42\"/><line class=\"arm\" x1=\"178\" y1=\"114\" x2=\"270\" y2=\"78\"/><circle class=\"pr\" cx=\"86\" cy=\"114\" r=\"4\"/><circle class=\"pt\" cx=\"86\" cy=\"42\" r=\"4\"/><circle class=\"pt\" cx=\"178\" cy=\"42\" r=\"4\"/><circle class=\"pr\" cx=\"178\" cy=\"114\" r=\"4\"/><circle class=\"pt\" cx=\"270\" cy=\"78\" r=\"4\"/><text class=\"lb\" x=\"288.4\" y=\"166\" text-anchor=\"end\">x</text><text class=\"lb\" x=\"46\" y=\"14\" text-anchor=\"start\">y = g(x)</text></svg></div>"}, {"kind": "blank", "p": "Evaluate lim<sub>x→0</sub> sin(4x) / x.", "tag": "2.3 Trig limits", "marks": "", "flat": [{"t": "limit = __B1__", "a": {"B1": "4"}}], "sol": "Use lim sin θ / θ = 1 as θ → 0.\nsin(4x)/x = 4 · sin(4x)/(4x), and 4x → 0 as x → 0.\nThe limit is 4 · 1 = 4."}, {"kind": "mcq", "text": "Evaluate lim<sub>x→−2</sub> (x² + 5x + 6) / (x² − 4).", "opts": ["does not exist", "−1/4", "1/4", "0"], "correct": 1, "tag": "2.3 Limit laws", "sol": "Substitution gives 0/0. Factor: (x + 2)(x + 3) / [(x + 2)(x − 2)].\nCancel x + 2: (x + 3)/(x − 2).\nSubstitute x = −2: 1/(−4) = −1/4."}, {"kind": "mcq", "text": "Which equation does the Intermediate Value Theorem guarantee has a solution between x = 1 and x = 2?", "opts": ["x² − x + 1 = 0", "1/(2x − 3) = 0", "x² − 5 = 0", "x³ − 3 = 0"], "correct": 3, "tag": "2.4 IVT", "sol": "IVT needs a function continuous on [1, 2] whose values at 1 and 2 have opposite signs.\nx³ − 3 is continuous with values −2 and 5, so a root lies in (1, 2).\nx² − 5 gives −4 and −1; x² − x + 1 gives 1 and 3: no sign change.\n1/(2x − 3) changes sign but is not continuous at x = 1.5, and it is never 0."}, {"kind": "blank", "p": "Evaluate lim<sub>x→∞</sub> √(4x² + x) / (x + 1).", "tag": "2.5 Limits at ∞", "marks": "", "flat": [{"t": "limit = __B1__", "a": {"B1": "2"}}], "sol": "Divide top and bottom by x (for x &gt; 0, x = √(x²)).\nTop: √(4 + 1/x) → 2. Bottom: 1 + 1/x → 1.\nThe limit is 2."}, {"kind": "blank", "p": "The tangent line to y = x³ at the point (1, 1) crosses the y-axis at y = b. Find b.", "tag": "2.6 Tangent lines", "marks": "", "flat": [{"t": "b = __B1__", "a": {"B1": "-2"}}], "sol": "The slope is the derivative at 1: lim [(1 + h)³ − 1]/h = lim (3 + 3h + h²) = 3.\nTangent line: y − 1 = 3(x − 1), so y = 3x − 2.\nIt crosses the y-axis at b = −2."}, {"kind": "mcq", "text": "Let f(x) = x² for x ≤ 1 and f(x) = 2x − 1 for x &gt; 1. Which statement is true at x = 1?", "opts": ["f is not continuous at 1", "f is continuous but not differentiable at 1", "f ′(1) = 1", "f is differentiable at 1"], "correct": 3, "tag": "2.7 Differentiability", "sol": "Continuity: both pieces give 1 at x = 1, so f is continuous there.\nSlopes: the left piece has derivative 2x = 2 at x = 1; the right piece has slope 2.\nThe one-sided derivatives agree, so f is differentiable at 1 with f′(1) = 2."}, {"kind": "blank", "p": "Differentiate f(x) = (x² + 1) / √x. (Simplify first.)", "tag": "3.1 Power rule", "marks": "", "flat": [{"t": "f ′(x) = __B1__", "a": {"B1": "(3/2)sqrt(x)-1/(2x^(3/2))"}, "expr": "calc"}], "sol": "Divide each term by x^(1/2): f(x) = x^(3/2) + x^(−1/2).\nPower rule: f′(x) = (3/2)x^(1/2) − (1/2)x^(−3/2).\nf′(x) = (3/2)√x − 1/(2x^(3/2))."}, {"kind": "mcq", "text": "Find d/dx [ (2x − 1) / (x + 3) ].", "opts": ["7 / (x + 3)²", "−7 / (x + 3)²", "2", "(4x + 5) / (x + 3)²"], "correct": 0, "tag": "3.2 Quotient rule", "sol": "Quotient rule: [(x + 3)(2) − (2x − 1)(1)] / (x + 3)².\nTop: 2x + 6 − 2x + 1 = 7.\nAnswer: 7/(x + 3)². Reversing the order of the top gives −7."}, {"kind": "blank", "p": "Differentiate f(x) = x² cos x.", "tag": "3.3 Trig", "marks": "", "flat": [{"t": "f ′(x) = __B1__", "a": {"B1": "2xcos(x)-x^2sin(x)"}, "expr": "calc"}], "sol": "Product rule with u = x² and v = cos x: u′ = 2x, v′ = −sin x.\nf′(x) = 2x cos x + x²(−sin x) = 2x cos x − x² sin x."}, {"kind": "mcq", "text": "Find d/dx √(x² + 9).", "opts": ["1 / (2√(x² + 9))", "x / √(x² + 9)", "x√(x² + 9)", "2x / √(x² + 9)"], "correct": 1, "tag": "3.4 Chain rule", "sol": "Write it as (x² + 9)^(1/2). Chain rule: (1/2)(x² + 9)^(−1/2) · 2x.\nSimplify: x/√(x² + 9).\nForgetting the inner derivative 2x gives 1/(2√(x² + 9))."}, {"kind": "blank", "p": "If f(x) = e^(x² − 1), find f ′(1).", "tag": "3.4 Chain rule", "marks": "", "flat": [{"t": "f ′(1) = __B1__", "a": {"B1": "2"}}], "sol": "Chain rule: f′(x) = e^(x² − 1) · 2x.\nf′(1) = e⁰ · 2 = 2."}, {"kind": "blank", "p": "The curve xy + y² = 6 passes through (1, 2). Find dy/dx at (1, 2).", "tag": "3.5 Implicit", "marks": "", "flat": [{"t": "dy/dx = __B1__", "a": {"B1": "-2/5"}, "accept": ["-0.4"]}], "sol": "Differentiate implicitly (product rule on xy): y + x·y′ + 2y·y′ = 0.\nSolve: y′ = −y/(x + 2y).\nAt (1, 2): y′ = −2/(1 + 4) = −2/5."}, {"kind": "mcq", "text": "Find d/dx [ arcsin(2x) ].", "opts": ["2 / √(1 − 2x²)", "2 / √(1 − 4x²)", "1 / √(1 − 4x²)", "2 / (1 + 4x²)"], "correct": 1, "tag": "3.6 Inverse trig", "sol": "d/dx arcsin u = u′/√(1 − u²). With u = 2x: u′ = 2 and u² = 4x².\nAnswer: 2/√(1 − 4x²).\n2/(1 + 4x²) is the derivative of arctan(2x)."}, {"kind": "blank", "p": "Differentiate f(x) = ln(x eˣ) (x &gt; 0). Use the laws of logarithms first.", "tag": "3.7 Logarithms", "marks": "", "flat": [{"t": "f ′(x) = __B1__", "a": {"B1": "1/x+1"}, "expr": "calc"}], "sol": "ln(x eˣ) = ln x + ln eˣ = ln x + x.\nf′(x) = 1/x + 1."}, {"kind": "blank", "p": "A ball is thrown straight up; its height is h(t) = 40t − 5t² metres after t seconds. Find its velocity at the moment it hits the ground.", "tag": "3.8 Motion", "marks": "", "flat": [{"t": "velocity = __B1__ m/s", "a": {"B1": "-40"}}], "sol": "It hits the ground when h = 0: 5t(8 − t) = 0, so t = 8 s.\nv(t) = h′(t) = 40 − 10t, so v(8) = −40 m/s.\nThe minus sign means the ball is moving downward."}, {"kind": "mcq", "text": "Use the linearization of f(x) = ∛x at a = 8 to estimate ∛8.12.", "opts": ["2.01", "2.12", "2.005", "2.04"], "correct": 0, "tag": "3.9 Linearization", "sol": "f(8) = 2 and f′(x) = 1/(3x^(2/3)), so f′(8) = 1/(3·4) = 1/12.\nL(x) = 2 + (1/12)(x − 8).\n∛8.12 ≈ 2 + 0.12/12 = 2.01."}, {"kind": "blank", "p": "Two cars leave the same crossroads at the same time: one drives north at 30 km/h, the other east at 40 km/h. How fast is the distance between them increasing 2 hours later?", "tag": "4.1 Related rates", "marks": "", "flat": [{"t": "rate = __B1__ km/h", "a": {"B1": "50"}}], "sol": "After t hours: y = 30t north, x = 40t east, and z² = x² + y².\nAt t = 2: x = 80, y = 60, z = 100.\n2z·z′ = 2x·x′ + 2y·y′, so z′ = (80·40 + 60·30)/100 = 50 km/h."}, {"kind": "mcq", "text": "The edge of a cube grows at 2 cm/s. How fast is the volume increasing when the edge is 3 cm?", "opts": ["108 cm³/s", "27 cm³/s", "54 cm³/s", "18 cm³/s"], "correct": 2, "tag": "4.1 Related rates", "sol": "V = s³, so dV/dt = 3s² · ds/dt.\nAt s = 3: dV/dt = 3(9)(2) = 54 cm³/s.\nForgetting ds/dt gives 27."}, {"kind": "blank", "p": "Find the absolute minimum value of f(x) = x + 4/x on the interval [1, 4].", "tag": "4.2 Absolute extrema", "marks": "", "flat": [{"t": "absolute minimum = __B1__", "a": {"B1": "4"}}], "sol": "f′(x) = 1 − 4/x² = 0 gives x² = 4, so x = 2 (in [1, 4]).\nf(1) = 5, f(2) = 4, f(4) = 5.\nThe absolute minimum is 4."}, {"kind": "mcq", "text": "Find all critical numbers of f(x) = x eˣ.", "opts": ["x = 0", "x = −1", "there are none", "x = 1"], "correct": 1, "tag": "4.2 Critical numbers", "sol": "Product rule: f′(x) = eˣ + x eˣ = eˣ(x + 1).\neˣ is never zero, so f′(x) = 0 only at x = −1.\nf′ exists everywhere, so x = −1 is the only critical number."}, {"kind": "mcq", "text": "The graph of the <b>derivative</b> f ′ is shown. On which interval is f concave up?", "opts": ["(3, ∞)", "(1, ∞)", "(−1, 3)", "(−∞, −1) and (3, ∞)"], "correct": 1, "tag": "4.3 f′ graph", "sol": "f is concave up where f″ &gt; 0, that is, where f′ is increasing.\nThe graph of f′ falls until its lowest point at x = 1, then rises.\nSo f is concave up on (1, ∞). Where f′ &gt; 0 tells you where f increases, not its concavity.", "fig": "<div style=\"width:100%;max-width:340px;margin:0 auto\"><svg class=\"figsvg\" viewBox=\"0 0 300 180\" role=\"img\" aria-label=\"Graph of the derivative f prime: a U-shaped curve crossing the x-axis at −1 and 3\"><line class=\"tk\" x1=\"40.0\" y1=\"102.0\" x2=\"280.0\" y2=\"102.0\"/><line class=\"tk\" x1=\"115.0\" y1=\"152.0\" x2=\"115.0\" y2=\"22.0\"/><line class=\"tk\" x1=\"40.0\" y1=\"99.0\" x2=\"40.0\" y2=\"105.0\"/><text class=\"lb\" x=\"40.0\" y=\"117.0\" text-anchor=\"middle\">−2</text><line class=\"tk\" x1=\"77.5\" y1=\"99.0\" x2=\"77.5\" y2=\"105.0\"/><text class=\"lb\" x=\"77.5\" y=\"117.0\" text-anchor=\"middle\">−1</text><line class=\"tk\" x1=\"152.5\" y1=\"99.0\" x2=\"152.5\" y2=\"105.0\"/><text class=\"lb\" x=\"152.5\" y=\"117.0\" text-anchor=\"middle\">1</text><line class=\"tk\" x1=\"190.0\" y1=\"99.0\" x2=\"190.0\" y2=\"105.0\"/><text class=\"lb\" x=\"190.0\" y=\"117.0\" text-anchor=\"middle\">2</text><line class=\"tk\" x1=\"227.5\" y1=\"99.0\" x2=\"227.5\" y2=\"105.0\"/><text class=\"lb\" x=\"227.5\" y=\"117.0\" text-anchor=\"middle\">3</text><line class=\"tk\" x1=\"265.0\" y1=\"99.0\" x2=\"265.0\" y2=\"105.0\"/><text class=\"lb\" x=\"265.0\" y=\"117.0\" text-anchor=\"middle\">4</text><polyline class=\"arm\" points=\"40.0,52.0 41.2,53.9 42.3,55.7 43.5,57.5 44.7,59.3 45.9,61.1 47.0,62.9 48.2,64.6 49.4,66.4 50.5,68.1 51.7,69.8 52.9,71.4 54.1,73.1 55.2,74.7 56.4,76.3 57.6,77.9 58.8,79.5 59.9,81.1 61.1,82.6 62.3,84.1 63.4,85.6 64.6,87.1 65.8,88.5 67.0,90.0 68.1,91.4 69.3,92.8 70.5,94.1 71.6,95.5 72.8,96.8 74.0,98.2 75.2,99.5 76.3,100.7 77.5,102.0 78.7,103.2 79.8,104.5 81.0,105.7 82.2,106.8 83.4,108.0 84.5,109.1 85.7,110.3 86.9,111.4 88.0,112.5 89.2,113.5 90.4,114.6 91.6,115.6 92.7,116.6 93.9,117.6 95.1,118.6 96.2,119.5 97.4,120.4 98.6,121.3 99.8,122.2 100.9,123.1 102.1,123.9 103.3,124.8 104.5,125.6 105.6,126.4 106.8,127.1 108.0,127.9 109.1,128.6 110.3,129.3 111.5,130.0 112.7,130.7 113.8,131.4 115.0,132.0 116.2,132.6 117.3,133.2 118.5,133.8 119.7,134.3 120.9,134.9 122.0,135.4 123.2,135.9 124.4,136.4 125.5,136.8 126.7,137.3 127.9,137.7 129.1,138.1 130.2,138.5 131.4,138.8 132.6,139.2 133.8,139.5 134.9,139.8 136.1,140.1 137.3,140.3 138.4,140.6 139.6,140.8 140.8,141.0 142.0,141.2 143.1,141.4 144.3,141.5 145.5,141.6 146.6,141.8 147.8,141.8 149.0,141.9 150.2,142.0 151.3,142.0 152.5,142.0 153.7,142.0 154.8,142.0 156.0,141.9 157.2,141.8 158.4,141.8 159.5,141.6 160.7,141.5 161.9,141.4 163.0,141.2 164.2,141.0 165.4,140.8 166.6,140.6 167.7,140.3 168.9,140.1 170.1,139.8 171.2,139.5 172.4,139.2 173.6,138.8 174.8,138.5 175.9,138.1 177.1,137.7 178.3,137.3 179.5,136.8 180.6,136.4 181.8,135.9 183.0,135.4 184.1,134.9 185.3,134.3 186.5,133.8 187.7,133.2 188.8,132.6 190.0,132.0 191.2,131.4 192.3,130.7 193.5,130.0 194.7,129.3 195.9,128.6 197.0,127.9 198.2,127.1 199.4,126.4 200.5,125.6 201.7,124.8 202.9,123.9 204.1,123.1 205.2,122.2 206.4,121.3 207.6,120.4 208.8,119.5 209.9,118.6 211.1,117.6 212.3,116.6 213.4,115.6 214.6,114.6 215.8,113.5 217.0,112.5 218.1,111.4 219.3,110.3 220.5,109.1 221.6,108.0 222.8,106.8 224.0,105.7 225.2,104.5 226.3,103.2 227.5,102.0 228.7,100.7 229.8,99.5 231.0,98.2 232.2,96.8 233.4,95.5 234.5,94.1 235.7,92.8 236.9,91.4 238.0,90.0 239.2,88.5 240.4,87.1 241.6,85.6 242.7,84.1 243.9,82.6 245.1,81.1 246.2,79.5 247.4,77.9 248.6,76.3 249.8,74.7 250.9,73.1 252.1,71.4 253.3,69.8 254.5,68.1 255.6,66.4 256.8,64.6 258.0,62.9 259.1,61.1 260.3,59.3 261.5,57.5 262.7,55.7 263.8,53.9 265.0,52.0 266.2,50.1 267.3,48.2 268.5,46.3 269.7,44.3 270.9,42.4 272.0,40.4 273.2,38.4 274.4,36.4\"/><text class=\"lb\" x=\"280.0\" y=\"96.0\" text-anchor=\"end\">x</text><text class=\"al\" x=\"121.0\" y=\"14\" text-anchor=\"start\">y = f ′(x)</text></svg></div>"}, {"kind": "blank", "p": "Use the second derivative test to find the local maximum value of f(x) = x³ − 3x + 2.", "tag": "4.3 Second derivative test", "marks": "", "flat": [{"t": "local maximum = __B1__", "a": {"B1": "4"}}], "sol": "f′(x) = 3x² − 3 = 0 at x = ±1. f″(x) = 6x.\nf″(−1) = −6 &lt; 0, so x = −1 is a local maximum (f″(1) = 6 &gt; 0 gives a minimum).\nf(−1) = −1 + 3 + 2 = 4."}, {"kind": "blank", "p": "A farmer has 120 m of fencing to enclose a rectangular field along a straight river. No fence is needed along the river. What is the largest area that can be enclosed?", "tag": "4.6 Optimization", "marks": "", "flat": [{"t": "largest area = __B1__ m²", "a": {"B1": "1800"}}], "sol": "Let x be the two sides perpendicular to the river and y the side parallel: 2x + y = 120.\nA = x(120 − 2x) = 120x − 2x².\nA′ = 120 − 4x = 0 at x = 30 (A″ = −4 &lt; 0, a maximum), so y = 60.\nA = 30 · 60 = 1800 m²."}, {"kind": "mcq", "text": "A particle has acceleration a(t) = 6t m/s², initial velocity v(0) = 2 m/s and initial position s(0) = 1 m. Find s(2).", "opts": ["13 m", "12 m", "9 m", "21 m"], "correct": 0, "tag": "4.8 Antiderivatives", "sol": "v(t) = 3t² + C, and v(0) = 2 gives v(t) = 3t² + 2.\ns(t) = t³ + 2t + D, and s(0) = 1 gives s(t) = t³ + 2t + 1.\ns(2) = 8 + 4 + 1 = 13 m."}, {"kind": "blank", "p": "Estimate ∫₀³ (9 − x²) dx using the <b>midpoint</b> rule with 3 subintervals of equal width (as in the figure).", "tag": "5.1 Riemann sums", "marks": "", "flat": [{"t": "M₃ = __B1__", "a": {"B1": "18.25"}, "accept": ["73/4"]}], "sol": "Δx = 1; the midpoints are 0.5, 1.5 and 2.5.\nHeights: 9 − 0.25 = 8.75, 9 − 2.25 = 6.75, 9 − 6.25 = 2.75.\nM₃ = 1·(8.75 + 6.75 + 2.75) = 18.25 (the exact value is 18).", "fig": "<div style=\"width:100%;max-width:340px;margin:0 auto\"><svg class=\"figsvg\" viewBox=\"0 0 300 185\" role=\"img\" aria-label=\"The curve y = 9 minus x squared on 0 to 3 with three rectangles of width 1 whose heights are the curve values at the midpoints of the subintervals\"><rect class=\"wg\" x=\"50.0\" y=\"28.75\" width=\"70\" height=\"131.25\"/><rect class=\"wg\" x=\"120.0\" y=\"58.75\" width=\"70\" height=\"101.25\"/><rect class=\"wg\" x=\"190.0\" y=\"118.75\" width=\"70\" height=\"41.25\"/><line class=\"tk\" x1=\"50\" y1=\"160\" x2=\"288.0\" y2=\"160\"/><line class=\"tk\" x1=\"50\" y1=\"160\" x2=\"50\" y2=\"13.0\"/><polyline class=\"arm\" points=\"50.0,25.0 52.1,25.0 54.2,25.1 56.3,25.1 58.4,25.2 60.5,25.3 62.6,25.5 64.7,25.7 66.8,25.9 68.9,26.1 71.0,26.3 73.1,26.6 75.2,26.9 77.3,27.3 79.4,27.6 81.5,28.0 83.6,28.5 85.7,28.9 87.8,29.4 89.9,29.9 92.0,30.4 94.1,31.0 96.2,31.5 98.3,32.1 100.4,32.8 102.5,33.4 104.6,34.1 106.7,34.8 108.8,35.6 110.9,36.4 113.0,37.2 115.1,38.0 117.2,38.8 119.3,39.7 121.4,40.6 123.5,41.5 125.6,42.5 127.7,43.5 129.8,44.5 131.9,45.5 134.0,46.6 136.1,47.7 138.2,48.8 140.3,50.0 142.4,51.1 144.5,52.3 146.6,53.6 148.7,54.8 150.8,56.1 152.9,57.4 155.0,58.8 157.1,60.1 159.2,61.5 161.3,62.9 163.4,64.4 165.5,65.8 167.6,67.3 169.7,68.9 171.8,70.4 173.9,72.0 176.0,73.6 178.1,75.2 180.2,76.9 182.3,78.6 184.4,80.3 186.5,82.0 188.6,83.8 190.7,85.6 192.8,87.4 194.9,89.3 197.0,91.2 199.1,93.1 201.2,95.0 203.3,96.9 205.4,98.9 207.5,100.9 209.6,103.0 211.7,105.0 213.8,107.1 215.9,109.3 218.0,111.4 220.1,113.6 222.2,115.8 224.3,118.0 226.4,120.3 228.5,122.5 230.6,124.8 232.7,127.2 234.8,129.5 236.9,131.9 239.0,134.4 241.1,136.8 243.2,139.3 245.3,141.8 247.4,144.3 249.5,146.8 251.6,149.4 253.7,152.0 255.8,154.7 257.9,157.3 260.0,160.0\"/><text class=\"lb\" x=\"120\" y=\"175\" text-anchor=\"middle\">1</text><text class=\"lb\" x=\"190\" y=\"175\" text-anchor=\"middle\">2</text><text class=\"lb\" x=\"260\" y=\"175\" text-anchor=\"middle\">3</text><text class=\"lb\" x=\"40\" y=\"119\" text-anchor=\"middle\">3</text><text class=\"lb\" x=\"40\" y=\"74\" text-anchor=\"middle\">6</text><text class=\"lb\" x=\"40\" y=\"29\" text-anchor=\"middle\">9</text><circle class=\"pt\" cx=\"85.0\" cy=\"28.75\" r=\"2.5\"/><circle class=\"pt\" cx=\"155.0\" cy=\"58.75\" r=\"2.5\"/><circle class=\"pt\" cx=\"225.0\" cy=\"118.75\" r=\"2.5\"/><text class=\"lb\" x=\"288.0\" y=\"175\" text-anchor=\"end\">x</text><text class=\"al\" x=\"162.0\" y=\"22.0\" text-anchor=\"start\">y = 9 − x²</text></svg></div>"}, {"kind": "mcq", "text": "Given ∫₁⁴ f(x) dx = 6 and ∫₁⁴ g(x) dx = −2, evaluate ∫₄¹ [2f(x) + 3g(x)] dx.", "opts": ["18", "−18", "6", "−6"], "correct": 3, "tag": "5.2 Properties", "sol": "∫₁⁴ [2f + 3g] dx = 2(6) + 3(−2) = 6.\nSwapping the limits changes the sign: ∫₄¹ [2f + 3g] dx = −6."}, {"kind": "mcq", "text": "Find d/dx ∫ₓ⁵ √(t + 4) dt.", "opts": ["−√(x + 4)", "√(x + 4)", "−1 / (2√(x + 4))", "3 − √(x + 4)"], "correct": 0, "tag": "5.4 FTC", "sol": "Flip the limits: ∫ₓ⁵ √(t + 4) dt = −∫₅ˣ √(t + 4) dt.\nFTC Part 1: the derivative is −√(x + 4)."}, {"kind": "blank", "p": "Evaluate ∫₀¹ x²(x³ + 1)⁴ dx.", "tag": "5.5 Substitution", "marks": "", "flat": [{"t": "value = __B1__", "a": {"B1": "31/15"}}], "sol": "Let u = x³ + 1, du = 3x² dx; x = 0 → u = 1, x = 1 → u = 2.\n∫₁² (1/3)u⁴ du = (1/3)[u⁵/5]₁² = (32 − 1)/15 = 31/15."}, {"kind": "mcq", "text": "Evaluate ∫₀^(π/6) cos(2x) dx.", "opts": ["−√3/4", "√3/2", "1/4", "√3/4"], "correct": 3, "tag": "5.5 Substitution", "sol": "Let u = 2x, du = 2 dx; x = 0 → u = 0, x = π/6 → u = π/3.\n(1/2)∫₀^(π/3) cos u du = (1/2) sin(π/3) = (1/2)(√3/2) = √3/4.\nForgetting the 1/2 gives √3/2."}]}, {"id": "s3", "label": "Test 3 · Standard", "sub": "30 questions · 55 minutes · Level 3 of 8: typical textbook exercises", "slides": [{"kind": "mcq", "text": "The graph of f is shown. Which statement is true?", "opts": ["lim<sub>x→1</sub> f(x) = 2", "lim<sub>x→1</sub> f(x) = 3", "lim<sub>x→1⁻</sub> f(x) ≠ lim<sub>x→1⁺</sub> f(x)", "f is continuous at x = 1"], "correct": 0, "tag": "2.2 Limits from a graph", "sol": "From both sides the graph heads to the open circle at height 2, so both one-sided limits equal 2.\nHence lim f(x) as x→1 is 2.\nThe solid dot says f(1) = 3, which is not the limit, so f is not continuous at 1 (a removable discontinuity).", "fig": "<div style=\"width:100%;max-width:340px;margin:0 auto\"><svg class=\"figsvg\" viewBox=\"0 0 300 180\" role=\"img\" aria-label=\"Graph of f: a line from the origin rising to an open circle at (1, 2), a solid dot at (1, 3), and a line falling from (1, 2) to (4, 0.5)\"><line class=\"tk\" x1=\"40\" y1=\"150\" x2=\"276.5\" y2=\"150\"/><line class=\"tk\" x1=\"40\" y1=\"150\" x2=\"40\" y2=\"24.0\"/><line class=\"tk\" x1=\"95\" y1=\"147\" x2=\"95\" y2=\"153\"/><text class=\"lb\" x=\"95\" y=\"166\" text-anchor=\"middle\">1</text><line class=\"tk\" x1=\"150\" y1=\"147\" x2=\"150\" y2=\"153\"/><text class=\"lb\" x=\"150\" y=\"166\" text-anchor=\"middle\">2</text><line class=\"tk\" x1=\"205\" y1=\"147\" x2=\"205\" y2=\"153\"/><text class=\"lb\" x=\"205\" y=\"166\" text-anchor=\"middle\">3</text><line class=\"tk\" x1=\"260\" y1=\"147\" x2=\"260\" y2=\"153\"/><text class=\"lb\" x=\"260\" y=\"166\" text-anchor=\"middle\">4</text><line class=\"tk\" x1=\"37\" y1=\"115\" x2=\"43\" y2=\"115\"/><text class=\"lb\" x=\"30\" y=\"119\" text-anchor=\"middle\">1</text><line class=\"tk\" x1=\"37\" y1=\"80\" x2=\"43\" y2=\"80\"/><text class=\"lb\" x=\"30\" y=\"84\" text-anchor=\"middle\">2</text><line class=\"tk\" x1=\"37\" y1=\"45\" x2=\"43\" y2=\"45\"/><text class=\"lb\" x=\"30\" y=\"49\" text-anchor=\"middle\">3</text><line class=\"arm\" x1=\"40\" y1=\"150\" x2=\"95\" y2=\"80\"/><line class=\"arm\" x1=\"95\" y1=\"80\" x2=\"260\" y2=\"132.5\"/><circle class=\"pr\" cx=\"95\" cy=\"80\" r=\"4\"/><circle class=\"pt\" cx=\"95\" cy=\"45\" r=\"4\"/><text class=\"lb\" x=\"276.5\" y=\"166\" text-anchor=\"end\">x</text><text class=\"lb\" x=\"46\" y=\"16\" text-anchor=\"start\">y = f(x)</text></svg></div>"}, {"kind": "blank", "p": "Evaluate lim<sub>x→4</sub> (√x − 2) / (x − 4).", "tag": "2.3 Limit laws", "marks": "", "flat": [{"t": "limit = __B1__", "a": {"B1": "1/4"}, "accept": ["0.25"]}], "sol": "Direct substitution gives 0/0.\nMultiply top and bottom by √x + 2: (x − 4) / [(x − 4)(√x + 2)].\nCancel x − 4: 1/(√x + 2) → 1/(2 + 2) = 1/4."}, {"kind": "mcq", "text": "Which describes the discontinuities of f(x) = (x² − 1)/(x² − 3x + 2)?", "opts": ["infinite at both x = 1 and x = 2", "removable at x = 2, infinite at x = 1", "removable at x = 1, infinite at x = 2", "removable at both x = 1 and x = 2"], "correct": 2, "tag": "2.4 Continuity", "sol": "Factor: f(x) = (x − 1)(x + 1) / [(x − 1)(x − 2)], undefined at x = 1 and x = 2.\nFor x ≠ 1, f(x) = (x + 1)/(x − 2), so f(x) → 2/(−1) = −2 as x→1: the limit exists, so x = 1 is removable.\nAs x→2 the top tends to 3 and the bottom to 0, so f blows up: an infinite discontinuity at x = 2."}, {"kind": "blank", "p": "Evaluate lim<sub>x→∞</sub> (3x + 1) / √(4x² + x).", "tag": "2.5 Limits at ∞", "marks": "", "flat": [{"t": "limit = __B1__", "a": {"B1": "3/2"}, "accept": ["1.5"]}], "sol": "Divide top and bottom by x; for x &gt; 0, √(4x² + x)/x = √(4 + 1/x).\nThe expression becomes (3 + 1/x)/√(4 + 1/x).\nAs x→∞ this tends to 3/√4 = 3/2."}, {"kind": "mcq", "text": "Evaluate lim<sub>x→3⁻</sub> x / (x² − 9).", "opts": ["1/6", "0", "∞", "−∞"], "correct": 3, "tag": "2.5 Infinite limits", "sol": "As x→3⁻ the top tends to 3 &gt; 0.\nThe bottom (x − 3)(x + 3): x − 3 is a small negative number and x + 3 ≈ 6, so the bottom → 0 through negative values.\nPositive over a tiny negative number: the limit is −∞ (x = 3 is a vertical asymptote)."}, {"kind": "blank", "p": "Use f ′(a) = lim<sub>h→0</sub> [f(a + h) − f(a)]/h to find the slope of the tangent line to y = 2/x at the point (1, 2). Then give the y-intercept of that tangent line.", "tag": "2.6 Derivative", "marks": "", "flat": [{"t": "y-intercept = __B1__", "a": {"B1": "4"}}], "sol": "[2/(1 + h) − 2]/h = [2 − 2(1 + h)] / [h(1 + h)] = −2/(1 + h).\nAs h→0 the slope is −2.\nTangent line: y − 2 = −2(x − 1), i.e. y = −2x + 4, so the y-intercept is 4."}, {"kind": "mcq", "text": "At which x-values is f(x) = |x² − 4| <b>not</b> differentiable?", "opts": ["x = −2, 0 and 2", "x = 2 only", "x = −2 and x = 2", "x = 0 only"], "correct": 2, "tag": "2.7 Differentiability", "sol": "f is continuous everywhere, but the graph of x² − 4 is reflected upward where it is negative, on (−2, 2).\nAt x = ±2 the one-sided slopes are 2x and −2x, i.e. ±4 and ∓4: corners, so no derivative there.\nAt x = 0, f(x) = 4 − x² is smooth (slope 0): f is differentiable there."}, {"kind": "blank", "p": "Differentiate f(x) = (2x² − 5√x)/x. (Simplify first.)", "tag": "3.1 Power rule", "marks": "", "flat": [{"t": "f ′(x) = __B1__", "a": {"B1": "2+5/(2x^(3/2))"}, "expr": "calc"}], "sol": "Split the fraction: f(x) = 2x − 5x^(−1/2).\nPower rule: f′(x) = 2 + (5/2)x^(−3/2).\nf′(x) = 2 + 5/(2x^(3/2))."}, {"kind": "mcq", "text": "Find d/dx [x tan x].", "opts": ["sec² x", "tan x − x sec² x", "tan x + x sec² x", "tan x + sec² x"], "correct": 2, "tag": "3.3 Trig", "sol": "Product rule: (x)′ tan x + x (tan x)′.\n(tan x)′ = sec² x, so the result is tan x + x sec² x.\nThe derivative of a product is not the product of the derivatives (that gives sec² x)."}, {"kind": "blank", "p": "Given g(2) = 3, g ′(2) = −1, h(2) = 5 and h ′(2) = 4, find f ′(2) for f(x) = g(x)/h(x).", "tag": "3.2 Quotient rule", "marks": "", "flat": [{"t": "f ′(2) = __B1__", "a": {"B1": "-17/25"}, "accept": ["-0.68"]}], "sol": "Quotient rule: f′ = (g′h − gh′)/h².\nf′(2) = [(−1)(5) − (3)(4)] / 5² = (−5 − 12)/25 = −17/25."}, {"kind": "blank", "p": "Differentiate f(x) = x(2x + 1)⁴.", "tag": "3.4 Chain rule", "marks": "", "flat": [{"t": "f ′(x) = __B1__", "a": {"B1": "(2x+1)^3*(10x+1)"}, "expr": "calc"}], "sol": "Product rule with the chain rule for the second factor.\nd/dx (2x + 1)⁴ = 4(2x + 1)³ · 2 = 8(2x + 1)³.\nf′(x) = (2x + 1)⁴ + 8x(2x + 1)³ = (2x + 1)³[(2x + 1) + 8x] = (2x + 1)³(10x + 1)."}, {"kind": "mcq", "text": "Find d/dx √(1 + sin² x).", "opts": ["1 / (2√(1 + sin² x))", "2 sin x cos x / √(1 + sin² x)", "sin x cos x / √(1 + sin² x)", "cos x / (2√(1 + sin² x))"], "correct": 2, "tag": "3.4 Chain rule", "sol": "Outer: d/du √u = 1/(2√u) with u = 1 + sin² x.\nInner: u′ = 2 sin x cos x.\nProduct: 2 sin x cos x / (2√(1 + sin² x)) = sin x cos x / √(1 + sin² x)."}, {"kind": "blank", "p": "The curve x³ + y³ = 9 passes through (1, 2). Find dy/dx at (1, 2).", "tag": "3.5 Implicit", "marks": "", "flat": [{"t": "dy/dx = __B1__", "a": {"B1": "-1/4"}, "accept": ["-0.25"]}], "sol": "Differentiate with respect to x: 3x² + 3y²·y′ = 0.\nSolve: y′ = −x²/y².\nAt (1, 2): y′ = −1/4."}, {"kind": "mcq", "text": "Find d/dx [arctan(3x)].", "opts": ["3/(1 + 3x²)", "3/(1 + 9x²)", "3/√(1 − 9x²)", "1/(1 + 9x²)"], "correct": 1, "tag": "3.6 Inverse trig", "sol": "d/dx arctan u = u′/(1 + u²).\nWith u = 3x: u′ = 3 and u² = 9x².\nAnswer: 3/(1 + 9x²). (u′/√(1 − u²) belongs to arcsin.)"}, {"kind": "blank", "p": "Use the laws of logarithms to differentiate f(x) = ln( x³ / (x + 1) ), x &gt; 0.", "tag": "3.7 Logarithms", "marks": "", "flat": [{"t": "f ′(x) = __B1__", "a": {"B1": "3/x-1/(x+1)"}, "expr": "calc"}], "sol": "First expand: f(x) = 3 ln x − ln(x + 1).\nDifferentiate each term: f′(x) = 3/x − 1/(x + 1)."}, {"kind": "blank", "p": "A particle has position s(t) = t³ − 6t² + 9t (metres, t in seconds). Find its acceleration at the first moment its velocity is zero.", "tag": "3.8 Motion", "marks": "", "flat": [{"t": "a = __B1__ m/s²", "a": {"B1": "-6"}}], "sol": "v(t) = 3t² − 12t + 9 = 3(t − 1)(t − 3), so the velocity is first zero at t = 1.\na(t) = v′(t) = 6t − 12.\na(1) = −6 m/s²."}, {"kind": "mcq", "text": "Use the linearization of f(x) = ln x at a = 1 to estimate ln(1.04).", "opts": ["0.04", "0.4", "1.04", "0.96"], "correct": 0, "tag": "3.9 Linearization", "sol": "f(1) = ln 1 = 0 and f′(x) = 1/x, so f′(1) = 1.\nL(x) = 0 + 1·(x − 1) = x − 1.\nln(1.04) ≈ L(1.04) = 0.04 (true value 0.0392…)."}, {"kind": "blank", "p": "Air is pumped into a spherical balloon at 50 cm³/s. How fast is the radius increasing when the radius is 10 cm? (Give an exact answer.)", "tag": "4.1 Related rates", "marks": "", "flat": [{"t": "dr/dt = __B1__ cm/s", "a": {"B1": "1/(8pi)"}, "expr": "calc"}], "sol": "V = (4/3)πr³, so dV/dt = 4πr² · dr/dt.\nAt r = 10: 50 = 4π(100) · dr/dt = 400π · dr/dt.\ndr/dt = 50/(400π) = 1/(8π) ≈ 0.040 cm/s."}, {"kind": "mcq", "text": "Car A is 6 km north of an intersection, driving toward it at 60 km/h. Car B is 8 km east of the intersection, driving away from it at 30 km/h. At that moment, how is the distance between the cars changing?", "opts": ["decreasing at 12 km/h", "increasing at 12 km/h", "increasing at 60 km/h", "decreasing at 30 km/h"], "correct": 0, "tag": "4.1 Related rates", "sol": "Let y = distance of A, x = distance of B, D² = x² + y². Now x = 8, y = 6, D = 10.\ndy/dt = −60 (A approaches) and dx/dt = +30.\n2D·dD/dt = 2x·dx/dt + 2y·dy/dt, so dD/dt = (8·30 + 6·(−60))/10 = −12.\nThe distance is decreasing at 12 km/h."}, {"kind": "blank", "p": "Find the absolute maximum value of f(x) = 2x³ − 3x² − 12x + 1 on [−2, 3].", "tag": "4.2 Absolute extrema", "marks": "", "flat": [{"t": "absolute maximum = __B1__", "a": {"B1": "8"}}], "sol": "f′(x) = 6x² − 6x − 12 = 6(x − 2)(x + 1): critical numbers −1 and 2, both in [−2, 3].\nf(−2) = −3, f(−1) = 8, f(2) = −19, f(3) = −8.\nAbsolute maximum 8 (at x = −1); absolute minimum −19."}, {"kind": "mcq", "text": "Find the absolute maximum value of f(x) = x e^(−x) on [0, 2].", "opts": ["e", "1/e", "0", "2/e²"], "correct": 1, "tag": "4.2 Absolute extrema", "sol": "f′(x) = e^(−x) − x e^(−x) = (1 − x)e^(−x), zero at x = 1.\nf(0) = 0, f(1) = 1/e ≈ 0.368, f(2) = 2/e² ≈ 0.271.\nThe largest is 1/e."}, {"kind": "mcq", "text": "The graph of the <b>derivative</b> f ′ is shown. At which x does f have a local maximum?", "opts": ["x = −1", "x = 3", "x = 1", "x = −1 and x = 3"], "correct": 0, "tag": "4.3 f′ graph", "sol": "A local maximum of f is where f′ changes from positive to negative.\nf′ goes from + to − at x = −1, so f has a local maximum there.\nAt x = 3, f′ goes from − to +: a local minimum. At x = 1, f′ is lowest, which is an inflection point of f, not an extremum.", "fig": "<div style=\"width:100%;max-width:340px;margin:0 auto\"><svg class=\"figsvg\" viewBox=\"0 0 300 180\" role=\"img\" aria-label=\"Graph of the derivative f prime: an upward parabola crossing the x-axis at −1 and 3\"><line class=\"tk\" x1=\"44.0\" y1=\"94.9090909090909\" x2=\"280.0\" y2=\"94.9090909090909\"/><line class=\"tk\" x1=\"122.66666666666666\" y1=\"154.0\" x2=\"122.66666666666666\" y2=\"24.0\"/><polyline class=\"arm\" points=\"44.0,35.8 45.2,37.9 46.4,40.0 47.5,42.1 48.7,44.2 49.9,46.2 51.1,48.2 52.3,50.2 53.4,52.2 54.6,54.1 55.8,56.0 57.0,57.9 58.2,59.8 59.3,61.7 60.5,63.5 61.7,65.3 62.9,67.1 64.1,68.9 65.2,70.7 66.4,72.4 67.6,74.1 68.8,75.8 70.0,77.5 71.1,79.1 72.3,80.7 73.5,82.4 74.7,83.9 75.9,85.5 77.0,87.0 78.2,88.6 79.4,90.1 80.6,91.5 81.8,93.0 82.9,94.4 84.1,95.8 85.3,97.2 86.5,98.6 87.7,100.0 88.8,101.3 90.0,102.6 91.2,103.9 92.4,105.2 93.6,106.4 94.7,107.6 95.9,108.8 97.1,110.0 98.3,111.2 99.5,112.3 100.6,113.4 101.8,114.5 103.0,115.6 104.2,116.6 105.4,117.7 106.5,118.7 107.7,119.7 108.9,120.6 110.1,121.6 111.3,122.5 112.4,123.4 113.6,124.3 114.8,125.2 116.0,126.0 117.2,126.8 118.3,127.6 119.5,128.4 120.7,129.2 121.9,129.9 123.1,130.6 124.2,131.3 125.4,132.0 126.6,132.6 127.8,133.2 129.0,133.8 130.1,134.4 131.3,135.0 132.5,135.5 133.7,136.1 134.9,136.6 136.0,137.0 137.2,137.5 138.4,137.9 139.6,138.3 140.8,138.7 141.9,139.1 143.1,139.5 144.3,139.8 145.5,140.1 146.7,140.4 147.8,140.7 149.0,140.9 150.2,141.1 151.4,141.3 152.6,141.5 153.7,141.7 154.9,141.8 156.1,141.9 157.3,142.0 158.5,142.1 159.6,142.1 160.8,142.2 162.0,142.2 163.2,142.2 164.4,142.1 165.5,142.1 166.7,142.0 167.9,141.9 169.1,141.8 170.3,141.7 171.4,141.5 172.6,141.3 173.8,141.1 175.0,140.9 176.2,140.7 177.3,140.4 178.5,140.1 179.7,139.8 180.9,139.5 182.1,139.1 183.2,138.7 184.4,138.3 185.6,137.9 186.8,137.5 188.0,137.0 189.1,136.6 190.3,136.1 191.5,135.5 192.7,135.0 193.9,134.4 195.0,133.8 196.2,133.2 197.4,132.6 198.6,132.0 199.8,131.3 200.9,130.6 202.1,129.9 203.3,129.2 204.5,128.4 205.7,127.6 206.8,126.8 208.0,126.0 209.2,125.2 210.4,124.3 211.6,123.4 212.7,122.5 213.9,121.6 215.1,120.6 216.3,119.7 217.5,118.7 218.6,117.7 219.8,116.6 221.0,115.6 222.2,114.5 223.4,113.4 224.5,112.3 225.7,111.2 226.9,110.0 228.1,108.8 229.3,107.6 230.4,106.4 231.6,105.2 232.8,103.9 234.0,102.6 235.2,101.3 236.3,100.0 237.5,98.6 238.7,97.2 239.9,95.8 241.1,94.4 242.2,93.0 243.4,91.5 244.6,90.1 245.8,88.6 247.0,87.0 248.1,85.5 249.3,83.9 250.5,82.4 251.7,80.7 252.9,79.1 254.0,77.5 255.2,75.8 256.4,74.1 257.6,72.4 258.8,70.7 259.9,68.9 261.1,67.1 262.3,65.3 263.5,63.5 264.7,61.7 265.8,59.8 267.0,57.9 268.2,56.0 269.4,54.1 270.6,52.2 271.7,50.2 272.9,48.2 274.1,46.2 275.3,44.2 276.5,42.1 277.6,40.0 278.8,37.9 280.0,35.8\"/><line class=\"tk\" x1=\"83.3\" y1=\"91.9090909090909\" x2=\"83.3\" y2=\"97.9090909090909\"/><line class=\"tk\" x1=\"162.0\" y1=\"91.9090909090909\" x2=\"162.0\" y2=\"97.9090909090909\"/><line class=\"tk\" x1=\"201.3\" y1=\"91.9090909090909\" x2=\"201.3\" y2=\"97.9090909090909\"/><line class=\"tk\" x1=\"240.7\" y1=\"91.9090909090909\" x2=\"240.7\" y2=\"97.9090909090909\"/><text class=\"lb\" x=\"83.3\" y=\"109.9\" text-anchor=\"middle\">−1</text><text class=\"lb\" x=\"162.0\" y=\"109.9\" text-anchor=\"middle\">1</text><text class=\"lb\" x=\"240.7\" y=\"109.9\" text-anchor=\"middle\">3</text><text class=\"lb\" x=\"280.0\" y=\"88.9090909090909\" text-anchor=\"end\">x</text><text class=\"al\" x=\"128.66666666666666\" y=\"16\" text-anchor=\"start\">y = f ′(x)</text></svg></div>"}, {"kind": "blank", "p": "Find the x-coordinate of the inflection point of f(x) = x eˣ.", "tag": "4.4 Inflection points", "marks": "", "flat": [{"t": "x = __B1__", "a": {"B1": "-2"}}], "sol": "f′(x) = eˣ + x eˣ = (x + 1)eˣ.\nf″(x) = eˣ + (x + 1)eˣ = (x + 2)eˣ.\neˣ &gt; 0, so f″ changes sign only at x = −2: the inflection point is at x = −2."}, {"kind": "blank", "p": "An open-top box with a square base must have a volume of 4 m³. Find the least possible area of material (base plus four sides).", "tag": "4.6 Optimization", "marks": "", "flat": [{"t": "least area = __B1__ m²", "a": {"B1": "12"}}], "sol": "Let the base be x by x and the height h: x²h = 4, so h = 4/x².\nA = x² + 4xh = x² + 16/x.\nA′ = 2x − 16/x² = 0 gives x³ = 8, x = 2, h = 1 (A″ = 2 + 32/x³ &gt; 0, a minimum).\nA = 4 + 4(2)(1) = 4 + 8 = 12 m²."}, {"kind": "mcq", "text": "Find f if f ″(x) = 12x² − 6, f ′(0) = 1 and f(0) = 2.", "opts": ["f(x) = x⁴ − 3x² + x + 2", "f(x) = x⁴ − 6x² + x + 2", "f(x) = x⁴ − 3x² + x", "f(x) = x⁴ − 3x² + 2"], "correct": 0, "tag": "4.8 Antiderivatives", "sol": "Antidifferentiate once: f′(x) = 4x³ − 6x + C; f′(0) = 1 gives C = 1.\nAgain: f(x) = x⁴ − 3x² + x + D; f(0) = 2 gives D = 2.\nf(x) = x⁴ − 3x² + x + 2."}, {"kind": "blank", "p": "Estimate the area under y = 10 − x² from x = 0 to x = 3 using 3 rectangles of equal width and <b>left</b> endpoints (as in the figure).", "tag": "5.1 Riemann sums", "marks": "", "flat": [{"t": "estimate = __B1__", "a": {"B1": "25"}}], "sol": "Δx = (3 − 0)/3 = 1; left endpoints 0, 1, 2.\nL₃ = 1 · (f(0) + f(1) + f(2)) = 10 + 9 + 6 = 25.\nThis overestimates the exact area 21, because the curve is decreasing.", "fig": "<div style=\"width:100%;max-width:340px;margin:0 auto\"><svg class=\"figsvg\" viewBox=\"0 0 300 185\" role=\"img\" aria-label=\"The curve y = 10 minus x squared on 0 to 3 with three rectangles of width 1 whose heights are the curve values at the left endpoints\"><rect class=\"wg\" x=\"50\" y=\"30\" width=\"70\" height=\"130\"/><rect class=\"wg\" x=\"120\" y=\"43\" width=\"70\" height=\"117\"/><rect class=\"wg\" x=\"190\" y=\"82\" width=\"70\" height=\"78\"/><line class=\"tk\" x1=\"50\" y1=\"160\" x2=\"288.0\" y2=\"160\"/><line class=\"tk\" x1=\"50\" y1=\"160\" x2=\"50\" y2=\"17\"/><polyline class=\"arm\" points=\"50.0,30.0 52.2,30.0 54.3,30.0 56.5,30.1 58.7,30.2 60.9,30.3 63.0,30.4 65.2,30.6 67.4,30.8 69.5,31.0 71.7,31.2 73.9,31.5 76.0,31.8 78.2,32.1 80.4,32.4 82.6,32.8 84.7,33.2 86.9,33.6 89.1,34.0 91.2,34.5 93.4,35.0 95.6,35.5 97.7,36.0 99.9,36.6 102.1,37.2 104.2,37.8 106.4,38.4 108.6,39.1 110.8,39.8 112.9,40.5 115.1,41.2 117.3,42.0 119.4,42.8 121.6,43.6 123.8,44.4 126.0,45.3 128.1,46.2 130.3,47.1 132.5,48.0 134.6,49.0 136.8,50.0 139.0,51.0 141.1,52.0 143.3,53.1 145.5,54.2 147.7,55.3 149.8,56.4 152.0,57.6 154.2,58.8 156.3,60.0 158.5,61.2 160.7,62.5 162.8,63.8 165.0,65.1 167.2,66.4 169.4,67.8 171.5,69.2 173.7,70.6 175.9,72.0 178.0,73.5 180.2,75.0 182.4,76.5 184.5,78.0 186.7,79.6 188.9,81.2 191.1,82.8 193.2,84.4 195.4,86.1 197.6,87.8 199.7,89.5 201.9,91.2 204.1,93.0 206.2,94.8 208.4,96.6 210.6,98.4 212.8,100.3 214.9,102.2 217.1,104.1 219.3,106.0 221.4,108.0 223.6,110.0 225.8,112.0 227.9,114.0 230.1,116.1 232.3,118.2 234.4,120.3 236.6,122.4 238.8,124.6 241.0,126.7 243.1,129.0 245.3,131.2 247.5,133.5 249.6,135.7 251.8,138.1 254.0,140.4 256.1,142.7 258.3,145.1 260.5,147.5 262.7,150.0 264.8,152.4 267.0,154.9\"/><text class=\"lb\" x=\"120\" y=\"175\" text-anchor=\"middle\">1</text><text class=\"lb\" x=\"190\" y=\"175\" text-anchor=\"middle\">2</text><text class=\"lb\" x=\"260\" y=\"175\" text-anchor=\"middle\">3</text><text class=\"lb\" x=\"38\" y=\"99\" text-anchor=\"middle\">5</text><text class=\"lb\" x=\"38\" y=\"34\" text-anchor=\"middle\">10</text><text class=\"lb\" x=\"288.0\" y=\"175\" text-anchor=\"end\">x</text><text class=\"al\" x=\"162.0\" y=\"22.200000000000017\" text-anchor=\"start\">y = 10 − x²</text></svg></div>"}, {"kind": "blank", "p": "Evaluate ∫₁^e (2x + 1/x) dx.", "tag": "5.3 Evaluating", "marks": "", "flat": [{"t": "value = __B1__", "a": {"B1": "e^2"}, "expr": "calc"}], "sol": "An antiderivative is x² + ln x.\n[x² + ln x] from 1 to e = (e² + 1) − (1 + 0) = e²."}, {"kind": "mcq", "text": "Find d/dx ∫ₓ³ sin(t²) dt.", "opts": ["sin(x²)", "−sin(x²)", "sin 9 − sin(x²)", "−2x cos(x²)"], "correct": 1, "tag": "5.4 FTC", "sol": "Flip the limits: ∫ₓ³ sin(t²) dt = −∫₃ˣ sin(t²) dt.\nFTC Part 1: d/dx ∫₃ˣ sin(t²) dt = sin(x²).\nSo the answer is −sin(x²)."}, {"kind": "mcq", "text": "Find ∫ x²(x³ + 1)⁵ dx.", "opts": ["(x³ + 1)⁶/6 + C", "x³(x³ + 1)⁶/18 + C", "(x³ + 1)⁶/18 + C", "(x³ + 1)⁶/3 + C"], "correct": 2, "tag": "5.5 Substitution", "sol": "Let u = x³ + 1, so du = 3x² dx and x² dx = du/3.\n∫ (1/3)u⁵ du = u⁶/18 + C = (x³ + 1)⁶/18 + C.\nCheck: d/dx (x³ + 1)⁶/18 = 6(x³ + 1)⁵ · 3x² / 18 = x²(x³ + 1)⁵."}, {"kind": "blank", "p": "Evaluate ∫₀² x/(x² + 1) dx.", "tag": "5.5 Substitution", "marks": "", "flat": [{"t": "value = __B1__", "a": {"B1": "ln(5)/2"}, "expr": "calc"}], "sol": "Let u = x² + 1, du = 2x dx; x = 0 → u = 1, x = 2 → u = 5.\n∫₁⁵ (1/2)(1/u) du = (1/2)[ln u]₁⁵ = (1/2) ln 5."}]}, {"id": "s4", "label": "Test 4 · Standard+", "sub": "30 questions · 55 minutes · Level 4 of 8: two-step combinations of rules", "slides": [{"kind": "mcq", "text": "The graph of f on [0, 4] is shown. At which x-values in (0, 4) does lim<sub>x→a</sub> f(x) exist but f fail to be continuous at a?", "opts": ["x = 2 only", "x = 1 only", "x = 2 and x = 3", "x = 1 and x = 2"], "correct": 0, "tag": "2.2 Limits from a graph", "sol": "At x = 1: the left limit is 2 and the right limit is 3, so the limit does not exist.\nAt x = 2: both sides approach 2, so the limit is 2, but f(2) = 0.5 ≠ 2: not continuous.\nAt x = 3: the graph is unbroken, so f is continuous there.\nOnly x = 2 fits.", "fig": "<div style=\"width:100%;max-width:340px;margin:0 auto\"><svg class=\"figsvg\" viewBox=\"0 0 300 180\" role=\"img\" aria-label=\"Graph of f: a line from (0, 1) up to a solid dot at (1, 2); then a line from an open circle at (1, 3) falling to (4, 0), with an open circle at (2, 2) and a separate solid dot at (2, 0.5)\"><line class=\"tk\" x1=\"40\" y1=\"150\" x2=\"276.5\" y2=\"150\"/><line class=\"tk\" x1=\"40\" y1=\"150\" x2=\"40\" y2=\"24.0\"/><line class=\"tk\" x1=\"95\" y1=\"147\" x2=\"95\" y2=\"153\"/><text class=\"lb\" x=\"95\" y=\"166\" text-anchor=\"middle\">1</text><line class=\"tk\" x1=\"150\" y1=\"147\" x2=\"150\" y2=\"153\"/><text class=\"lb\" x=\"150\" y=\"166\" text-anchor=\"middle\">2</text><line class=\"tk\" x1=\"205\" y1=\"147\" x2=\"205\" y2=\"153\"/><text class=\"lb\" x=\"205\" y=\"166\" text-anchor=\"middle\">3</text><line class=\"tk\" x1=\"260\" y1=\"147\" x2=\"260\" y2=\"153\"/><text class=\"lb\" x=\"260\" y=\"166\" text-anchor=\"middle\">4</text><line class=\"tk\" x1=\"37\" y1=\"115\" x2=\"43\" y2=\"115\"/><text class=\"lb\" x=\"30\" y=\"119\" text-anchor=\"middle\">1</text><line class=\"tk\" x1=\"37\" y1=\"80\" x2=\"43\" y2=\"80\"/><text class=\"lb\" x=\"30\" y=\"84\" text-anchor=\"middle\">2</text><line class=\"tk\" x1=\"37\" y1=\"45\" x2=\"43\" y2=\"45\"/><text class=\"lb\" x=\"30\" y=\"49\" text-anchor=\"middle\">3</text><line class=\"arm\" x1=\"40\" y1=\"115\" x2=\"95\" y2=\"80\"/><line class=\"arm\" x1=\"95\" y1=\"45\" x2=\"260\" y2=\"150\"/><circle class=\"pt\" cx=\"95\" cy=\"80\" r=\"4\"/><circle class=\"pr\" cx=\"95\" cy=\"45\" r=\"4\"/><circle class=\"pr\" cx=\"150\" cy=\"80\" r=\"4\"/><circle class=\"pt\" cx=\"150\" cy=\"132.5\" r=\"4\"/><text class=\"lb\" x=\"276.5\" y=\"166\" text-anchor=\"end\">x</text><text class=\"lb\" x=\"46\" y=\"16\" text-anchor=\"start\">y = f(x)</text></svg></div>"}, {"kind": "blank", "p": "Evaluate lim<sub>x→0</sub> (1 − cos 4x) / x².", "tag": "2.3 Trig limits", "marks": "", "flat": [{"t": "limit = __B1__", "a": {"B1": "8"}}], "sol": "Use 1 − cos 4x = 2 sin²(2x).\nThe expression is 2 · [sin(2x)/x]² = 2 · [2 · sin(2x)/(2x)]².\nSince sin(2x)/(2x) → 1, the limit is 2 · 2² = 8."}, {"kind": "blank", "p": "Evaluate lim<sub>x→2</sub> (x³ − 8) / (x² + x − 6).", "tag": "2.3 Limit laws", "marks": "", "flat": [{"t": "limit = __B1__", "a": {"B1": "12/5"}, "accept": ["2.4"]}], "sol": "Substitution gives 0/0. Factor: x³ − 8 = (x − 2)(x² + 2x + 4) and x² + x − 6 = (x − 2)(x + 3).\nCancel x − 2: (x² + 2x + 4)/(x + 3).\nAt x = 2: 12/5."}, {"kind": "mcq", "text": "Let f(x) = tan(3x)/x for x &lt; 0 and f(x) = 2x + c for x ≥ 0. Which value of c makes f continuous at x = 0?", "opts": ["no value of c works", "3", "1/3", "0"], "correct": 1, "tag": "2.4 Continuity", "sol": "Right side: f(0) = c and the right limit is c.\nLeft side: tan(3x)/x = 3 · [sin(3x)/(3x)] · [1/cos(3x)] → 3 · 1 · 1 = 3.\nContinuity needs c = 3."}, {"kind": "mcq", "text": "Evaluate lim<sub>x→∞</sub> ( √(x² + 6x) − x ).", "opts": ["3", "∞", "0", "6"], "correct": 0, "tag": "2.5 Limits at ∞", "sol": "This is ∞ − ∞, so multiply by the conjugate: (x² + 6x − x²)/(√(x² + 6x) + x) = 6x/(√(x² + 6x) + x).\nDivide by x: 6/(√(1 + 6/x) + 1).\nAs x→∞ this tends to 6/2 = 3."}, {"kind": "blank", "p": "The limit lim<sub>h→0</sub> [sin(π/3 + h) − √3/2] / h is the derivative of some function at some number. Evaluate it.", "tag": "2.6 Derivative", "marks": "", "flat": [{"t": "limit = __B1__", "a": {"B1": "1/2"}, "accept": ["0.5"]}], "sol": "It is f′(π/3) for f(x) = sin x, because sin(π/3) = √3/2.\nf′(x) = cos x, so the limit is cos(π/3) = 1/2."}, {"kind": "mcq", "text": "Let f(x) = x³ for x ≤ 1 and f(x) = ax + b for x &gt; 1. Which values of a and b make f differentiable at x = 1?", "opts": ["a = 3, b = −1", "a = 3, b = −2", "a = 1, b = 0", "a = 3, b = 2"], "correct": 1, "tag": "2.7 Differentiability", "sol": "Differentiable implies continuous, so the pieces must meet: 1³ = a + b, i.e. a + b = 1.\nThe slopes must match: d/dx x³ = 3x² = 3 at x = 1, so a = 3.\nThen b = 1 − 3 = −2. (a = 1, b = 0 is continuous but has a corner.)"}, {"kind": "blank", "p": "The tangent line to y = 3eˣ − x² at x = 0 crosses the x-axis at what x-value?", "tag": "3.1 Exp & tangent lines", "marks": "", "flat": [{"t": "x = __B1__", "a": {"B1": "-1"}}], "sol": "At x = 0: y = 3e⁰ − 0 = 3.\ny′ = 3eˣ − 2x, so the slope at 0 is 3.\nTangent: y = 3x + 3. Setting y = 0 gives x = −1."}, {"kind": "mcq", "text": "Find d/dx [ x / √(x² + 1) ].", "opts": ["1/(x² + 1)^(3/2)", "−x²/(x² + 1)^(3/2)", "1/√(x² + 1)", "(2x² + 1)/(x² + 1)^(3/2)"], "correct": 0, "tag": "3.2 Quotient rule", "sol": "Quotient rule: [√(x² + 1) · 1 − x · x/√(x² + 1)] / (x² + 1).\nMultiply top and bottom by √(x² + 1): [(x² + 1) − x²] / (x² + 1)^(3/2).\nAnswer: 1/(x² + 1)^(3/2)."}, {"kind": "blank", "p": "If y = tan x, find y″ at x = π/4.", "tag": "3.3 Trig", "marks": "", "flat": [{"t": "y″ = __B1__", "a": {"B1": "4"}}], "sol": "y′ = sec² x = (sec x)².\nChain rule: y″ = 2 sec x · sec x tan x = 2 sec² x tan x.\nAt π/4: sec² = 2 and tan = 1, so y″ = 2 · 2 · 1 = 4."}, {"kind": "blank", "p": "Let h(x) = √(f(x²)). You know f(4) = 16 and f ′(4) = 6. Find h ′(2).", "tag": "3.4 Chain rule", "marks": "", "flat": [{"t": "h ′(2) = __B1__", "a": {"B1": "3"}}], "sol": "Chain rule twice: h′(x) = f′(x²) · 2x / (2√(f(x²))).\nAt x = 2: x² = 4, so h′(2) = 6 · 4 / (2√16) = 24/8 = 3."}, {"kind": "mcq", "text": "Find d/dx [ e^(−x) cos(2x) ].", "opts": ["−e^(−x)(cos 2x + 2 sin 2x)", "2e^(−x) sin 2x", "e^(−x)(2 sin 2x − cos 2x)", "−e^(−x)(cos 2x + sin 2x)"], "correct": 0, "tag": "3.4 Chain rule", "sol": "Product rule: (e^(−x))′ cos 2x + e^(−x)(cos 2x)′.\n(e^(−x))′ = −e^(−x) and (cos 2x)′ = −2 sin 2x.\nSum: −e^(−x) cos 2x − 2e^(−x) sin 2x = −e^(−x)(cos 2x + 2 sin 2x)."}, {"kind": "blank", "p": "The curve x² + 2xy + 3y² = 6 meets the line x = 1 at two points. Find dy/dx at the one with y &lt; 0.", "tag": "3.5 Implicit", "marks": "", "flat": [{"t": "dy/dx = __B1__", "a": {"B1": "-1/6"}}], "sol": "At x = 1: 3y² + 2y − 5 = 0, i.e. (3y + 5)(y − 1) = 0, so y = 1 or y = −5/3. Use (1, −5/3).\nDifferentiate: 2x + 2y + 2xy′ + 6yy′ = 0, so y′ = −(x + y)/(x + 3y).\nAt (1, −5/3): y′ = −(−2/3)/(−4) = −1/6."}, {"kind": "mcq", "text": "Find d/dx [ arctan(√x) ], x &gt; 0.", "opts": ["1/(2√x (1 + x²))", "√x/(2(1 + x))", "1/(1 + x)", "1/(2√x (1 + x))"], "correct": 3, "tag": "3.6 Inverse trig", "sol": "d/dx arctan u = u′/(1 + u²), with u = √x.\nu′ = 1/(2√x) and u² = x.\nAnswer: 1/(2√x (1 + x))."}, {"kind": "blank", "p": "Differentiate f(x) = x² ln(3x), x &gt; 0.", "tag": "3.7 Logarithms", "marks": "", "flat": [{"t": "f ′(x) = __B1__", "a": {"B1": "2x*ln(3x)+x"}, "expr": "calc"}], "sol": "Product rule: f′(x) = 2x ln(3x) + x² · d/dx ln(3x).\nd/dx ln(3x) = 3/(3x) = 1/x (or: ln 3x = ln 3 + ln x).\nf′(x) = 2x ln(3x) + x."}, {"kind": "mcq", "text": "A particle moves along a line with position s(t) = t³ − 9t² + 15t metres. What total distance does it travel from t = 0 to t = 6 seconds?", "opts": ["32 m", "46 m", "39 m", "18 m"], "correct": 1, "tag": "3.8 Motion", "sol": "v(t) = 3t² − 18t + 15 = 3(t − 1)(t − 5): it turns around at t = 1 and t = 5.\ns(0) = 0, s(1) = 7, s(5) = −25, s(6) = −18.\nDistance = |7 − 0| + |−25 − 7| + |−18 − (−25)| = 7 + 32 + 7 = 46 m.\n(The displacement is only −18 m.)"}, {"kind": "blank", "p": "The radius of a ball is measured as 10 cm with a possible error of 0.05 cm. Use differentials to estimate the maximum error in the computed volume.", "tag": "3.9 Differentials", "marks": "", "flat": [{"t": "error ≈ __B1__ cm³", "a": {"B1": "20pi"}, "expr": "calc"}], "sol": "V = (4/3)πr³, so dV = 4πr² dr.\nWith r = 10 and dr = 0.05: dV = 4π(100)(0.05) = 20π ≈ 62.8 cm³."}, {"kind": "blank", "p": "A water tank is an inverted cone 10 m tall with top radius 4 m. Water flows in at 2 m³/min. How fast is the water level rising when the water is 5 m deep?", "tag": "4.1 Related rates", "marks": "", "flat": [{"t": "dh/dt = __B1__ m/min", "a": {"B1": "1/(2pi)"}, "expr": "calc"}], "sol": "Similar triangles: r/h = 4/10, so r = 0.4h.\nV = (1/3)πr²h = (0.16π/3)h³, so dV/dt = 0.16πh² · dh/dt.\nAt h = 5: 2 = 0.16π(25) · dh/dt = 4π · dh/dt.\ndh/dt = 1/(2π) ≈ 0.16 m/min."}, {"kind": "mcq", "text": "The volume of a cube grows at 12 cm³/s. How fast is its surface area growing when each edge is 4 cm?", "opts": ["1/4 cm²/s", "3 cm²/s", "12 cm²/s", "24 cm²/s"], "correct": 2, "tag": "4.1 Related rates", "sol": "V = s³: 12 = 3s² · ds/dt = 48 · ds/dt, so ds/dt = 1/4 cm/s.\nS = 6s²: dS/dt = 12s · ds/dt = 12(4)(1/4) = 12 cm²/s.\n(1/4 is the rate of the edge, not of the area.)"}, {"kind": "mcq", "text": "Find the absolute maximum value of f(x) = x + 2 cos x on [0, π].", "opts": ["5π/6 − √3", "π/6 + √3", "2", "π − 2"], "correct": 1, "tag": "4.2 Absolute extrema", "sol": "f′(x) = 1 − 2 sin x = 0 gives sin x = 1/2: x = π/6 or 5π/6.\nf(0) = 2, f(π/6) = π/6 + √3 ≈ 2.26, f(5π/6) = 5π/6 − √3 ≈ 0.89, f(π) = π − 2 ≈ 1.14.\nThe absolute maximum is π/6 + √3."}, {"kind": "blank", "p": "Find the absolute minimum value of f(x) = x√(4 − x²) on [−1, 2].", "tag": "4.2 Absolute extrema", "marks": "", "flat": [{"t": "absolute minimum = __B1__", "a": {"B1": "-sqrt(3)"}, "expr": "calc"}], "sol": "f′(x) = √(4 − x²) − x²/√(4 − x²) = (4 − 2x²)/√(4 − x²); zero at x = ±√2, and only √2 lies in [−1, 2].\nf(−1) = −√3, f(√2) = √2 · √2 = 2, f(2) = 0.\nAbsolute minimum −√3 (at x = −1); absolute maximum 2."}, {"kind": "mcq", "text": "The graph of the <b>derivative</b> f ′ is shown. Where does f have a local minimum?", "opts": ["x = 1 only", "x = 0 only", "x = 2 only", "x = 0 and x = 2"], "correct": 1, "tag": "4.3 f′ graph", "sol": "A local minimum of f needs f′ to change from negative to positive.\nf′ changes from − to + at x = 0, so f has a local minimum there.\nAt x = 2, f′ touches 0 but stays positive on both sides: f keeps increasing, so there is no extremum.", "fig": "<div style=\"width:100%;max-width:340px;margin:0 auto\"><svg class=\"figsvg\" viewBox=\"0 0 300 180\" role=\"img\" aria-label=\"Graph of the derivative f prime: it rises from below through the x-axis at 0, stays above the axis, touches the axis at 2 and rises again\"><line class=\"tk\" x1=\"44.0\" y1=\"70.42857142857143\" x2=\"280.0\" y2=\"70.42857142857143\"/><line class=\"tk\" x1=\"100.19047619047619\" y1=\"154.0\" x2=\"100.19047619047619\" y2=\"24.0\"/><polyline class=\"arm\" points=\"44.0,154.0 45.2,151.1 46.4,148.3 47.5,145.5 48.7,142.8 49.9,140.1 51.1,137.5 52.3,134.9 53.4,132.4 54.6,129.9 55.8,127.5 57.0,125.2 58.2,122.9 59.3,120.6 60.5,118.4 61.7,116.3 62.9,114.2 64.1,112.1 65.2,110.1 66.4,108.2 67.6,106.3 68.8,104.4 70.0,102.6 71.1,100.8 72.3,99.1 73.5,97.4 74.7,95.8 75.9,94.2 77.0,92.7 78.2,91.2 79.4,89.7 80.6,88.3 81.8,86.9 82.9,85.6 84.1,84.3 85.3,83.1 86.5,81.8 87.7,80.7 88.8,79.5 90.0,78.4 91.2,77.4 92.4,76.3 93.6,75.3 94.7,74.4 95.9,73.5 97.1,72.6 98.3,71.7 99.5,70.9 100.6,70.1 101.8,69.4 103.0,68.7 104.2,68.0 105.4,67.3 106.5,66.7 107.7,66.1 108.9,65.5 110.1,65.0 111.3,64.5 112.4,64.0 113.6,63.5 114.8,63.1 116.0,62.7 117.2,62.3 118.3,62.0 119.5,61.7 120.7,61.4 121.9,61.1 123.1,60.8 124.2,60.6 125.4,60.4 126.6,60.2 127.8,60.0 129.0,59.9 130.1,59.8 131.3,59.7 132.5,59.6 133.7,59.5 134.9,59.5 136.0,59.4 137.2,59.4 138.4,59.4 139.6,59.4 140.8,59.5 141.9,59.5 143.1,59.6 144.3,59.7 145.5,59.8 146.7,59.9 147.8,60.0 149.0,60.1 150.2,60.2 151.4,60.4 152.6,60.6 153.7,60.7 154.9,60.9 156.1,61.1 157.3,61.3 158.5,61.5 159.6,61.7 160.8,61.9 162.0,62.2 163.2,62.4 164.4,62.6 165.5,62.9 166.7,63.1 167.9,63.4 169.1,63.6 170.3,63.9 171.4,64.1 172.6,64.4 173.8,64.6 175.0,64.9 176.2,65.2 177.3,65.4 178.5,65.7 179.7,65.9 180.9,66.2 182.1,66.4 183.2,66.7 184.4,66.9 185.6,67.2 186.8,67.4 188.0,67.6 189.1,67.9 190.3,68.1 191.5,68.3 192.7,68.5 193.9,68.7 195.0,68.9 196.2,69.1 197.4,69.3 198.6,69.4 199.8,69.6 200.9,69.7 202.1,69.8 203.3,70.0 204.5,70.1 205.7,70.2 206.8,70.2 208.0,70.3 209.2,70.4 210.4,70.4 211.6,70.4 212.7,70.4 213.9,70.4 215.1,70.4 216.3,70.3 217.5,70.3 218.6,70.2 219.8,70.1 221.0,70.0 222.2,69.8 223.4,69.7 224.5,69.5 225.7,69.3 226.9,69.1 228.1,68.8 229.3,68.5 230.4,68.3 231.6,67.9 232.8,67.6 234.0,67.2 235.2,66.8 236.3,66.4 237.5,66.0 238.7,65.5 239.9,65.0 241.1,64.4 242.2,63.9 243.4,63.3 244.6,62.7 245.8,62.0 247.0,61.3 248.1,60.6 249.3,59.9 250.5,59.1 251.7,58.3 252.9,57.5 254.0,56.6 255.2,55.7 256.4,54.7 257.6,53.7 258.8,52.7 259.9,51.7 261.1,50.6 262.3,49.4 263.5,48.3 264.7,47.1 265.8,45.8 267.0,44.5 268.2,43.2 269.4,41.9 270.6,40.4 271.7,39.0 272.9,37.5 274.1,36.0 275.3,34.4 276.5,32.8 277.6,31.1 278.8,29.4 280.0,27.6\"/><circle class=\"pt\" cx=\"100.2\" cy=\"70.4\" r=\"3\"/><text class=\"lb\" x=\"108.2\" y=\"85.4\" text-anchor=\"middle\">0</text><circle class=\"pt\" cx=\"212.6\" cy=\"70.4\" r=\"3\"/><text class=\"lb\" x=\"212.6\" y=\"85.4\" text-anchor=\"middle\">2</text><line class=\"tk\" x1=\"156.4\" y1=\"67.42857142857143\" x2=\"156.4\" y2=\"73.42857142857143\"/><text class=\"lb\" x=\"156.4\" y=\"85.4\" text-anchor=\"middle\">1</text><text class=\"lb\" x=\"280.0\" y=\"64.42857142857143\" text-anchor=\"end\">x</text><text class=\"al\" x=\"106.19047619047619\" y=\"16\" text-anchor=\"start\">y = f ′(x)</text></svg></div>"}, {"kind": "mcq", "text": "On which interval is f(x) = ln(x² + 9) concave up?", "opts": ["(−∞, −3) and (3, ∞)", "(0, ∞)", "(−3, 3)", "(−9, 9)"], "correct": 2, "tag": "4.4 Concavity", "sol": "f′(x) = 2x/(x² + 9).\nQuotient rule: f″(x) = [2(x² + 9) − 2x · 2x]/(x² + 9)² = 2(9 − x²)/(x² + 9)².\nf″ &gt; 0 exactly when x² &lt; 9: concave up on (−3, 3)."}, {"kind": "blank", "p": "A closed cylindrical can must hold 54π cm³. Find the least possible total surface area (top, bottom and side).", "tag": "4.6 Optimization", "marks": "", "flat": [{"t": "least area = __B1__ cm²", "a": {"B1": "54pi"}, "expr": "calc"}], "sol": "πr²h = 54π gives h = 54/r².\nS = 2πr² + 2πrh = 2πr² + 108π/r.\nS′ = 4πr − 108π/r² = 0 gives r³ = 27, r = 3, h = 6 (S″ &gt; 0: a minimum).\nS = 2π(9) + 2π(3)(6) = 18π + 36π = 54π cm²."}, {"kind": "blank", "p": "Given f ′(x) = 3 cos x − 2eˣ and f(0) = 1, find f(π).", "tag": "4.8 Antiderivatives", "marks": "", "flat": [{"t": "f(π) = __B1__", "a": {"B1": "3-2e^pi"}, "expr": "calc"}], "sol": "Antidifferentiate: f(x) = 3 sin x − 2eˣ + C.\nf(0) = 0 − 2 + C = 1, so C = 3.\nf(π) = 3 sin π − 2e^π + 3 = 3 − 2e^π."}, {"kind": "mcq", "text": "The graph of f, made of line segments, is shown. Evaluate ∫₀⁶ [2f(x) − 1] dx.", "opts": ["10", "3", "4", "−2"], "correct": 3, "tag": "5.2 Properties", "sol": "Signed areas: [0, 2] rectangle +4; [2, 3] triangle +1; [3, 4] triangle −1; [4, 6] triangle −2.\nSo ∫₀⁶ f(x) dx = 4 + 1 − 1 − 2 = 2.\n∫₀⁶ [2f(x) − 1] dx = 2(2) − 6 = −2.\nAreas below the axis count as negative; the constant 1 integrates to 6.", "fig": "<div style=\"width:100%;max-width:340px;margin:0 auto\"><svg class=\"figsvg\" viewBox=\"0 0 300 180\" role=\"img\" aria-label=\"Graph of f made of line segments: from (0, 2) to (2, 2), down to (4, −2), then up to (6, 0)\"><line class=\"tk\" x1=\"40\" y1=\"95\" x2=\"300.0\" y2=\"95\"/><line class=\"tk\" x1=\"40\" y1=\"173.0\" x2=\"40\" y2=\"11.0\"/><line class=\"tk\" x1=\"80\" y1=\"92\" x2=\"80\" y2=\"98\"/><text class=\"lb\" x=\"80\" y=\"110\" text-anchor=\"middle\">1</text><line class=\"tk\" x1=\"120\" y1=\"92\" x2=\"120\" y2=\"98\"/><text class=\"lb\" x=\"120\" y=\"110\" text-anchor=\"middle\">2</text><line class=\"tk\" x1=\"160\" y1=\"92\" x2=\"160\" y2=\"98\"/><text class=\"lb\" x=\"160\" y=\"89\" text-anchor=\"middle\">3</text><line class=\"tk\" x1=\"200\" y1=\"92\" x2=\"200\" y2=\"98\"/><text class=\"lb\" x=\"200\" y=\"110\" text-anchor=\"middle\">4</text><line class=\"tk\" x1=\"240\" y1=\"92\" x2=\"240\" y2=\"98\"/><text class=\"lb\" x=\"240\" y=\"110\" text-anchor=\"middle\">5</text><line class=\"tk\" x1=\"280\" y1=\"92\" x2=\"280\" y2=\"98\"/><text class=\"lb\" x=\"280\" y=\"110\" text-anchor=\"middle\">6</text><line class=\"tk\" x1=\"37\" y1=\"35\" x2=\"43\" y2=\"35\"/><text class=\"lb\" x=\"28\" y=\"39\" text-anchor=\"middle\">2</text><line class=\"tk\" x1=\"37\" y1=\"155\" x2=\"43\" y2=\"155\"/><text class=\"lb\" x=\"28\" y=\"159\" text-anchor=\"middle\">−2</text><polyline class=\"arm\" points=\"40,35 120,35 200,155 280,95\"/><text class=\"lb\" x=\"300.0\" y=\"89\" text-anchor=\"end\">x</text><text class=\"al\" x=\"46\" y=\"14\" text-anchor=\"start\">y = f(x)</text></svg></div>"}, {"kind": "blank", "p": "Evaluate ∫₁⁴ (x − 1)/√x dx.", "tag": "5.3 Evaluating", "marks": "", "flat": [{"t": "value = __B1__", "a": {"B1": "8/3"}}], "sol": "Split: (x − 1)/√x = x^(1/2) − x^(−1/2).\nAntiderivative: (2/3)x^(3/2) − 2x^(1/2).\nFrom 1 to 4: (16/3 − 4) − (2/3 − 2) = 4/3 + 4/3 = 8/3."}, {"kind": "blank", "p": "Let h(x) = ∫₀^(sin x) √(1 + t²) dt. Find h ′(π/3).", "tag": "5.4 FTC", "marks": "", "flat": [{"t": "h ′(π/3) = __B1__", "a": {"B1": "sqrt(7)/4"}, "expr": "calc"}], "sol": "FTC Part 1 with the chain rule: h′(x) = √(1 + sin² x) · cos x.\nAt π/3: sin² = 3/4 and cos = 1/2.\nh′(π/3) = √(7/4) · 1/2 = √7/4."}, {"kind": "mcq", "text": "Find ∫ cos(3x) sin⁴(3x) dx.", "opts": ["3 sin⁵(3x)/5 + C", "−cos⁵(3x)/15 + C", "sin⁵(3x)/5 + C", "sin⁵(3x)/15 + C"], "correct": 3, "tag": "5.5 Substitution", "sol": "Let u = sin(3x), du = 3 cos(3x) dx, so cos(3x) dx = du/3.\n∫ (1/3)u⁴ du = u⁵/15 + C = sin⁵(3x)/15 + C.\nForgetting the factor 3 from the inner function gives sin⁵(3x)/5."}, {"kind": "blank", "p": "Evaluate ∫₁^e (ln x)²/x dx.", "tag": "5.5 Substitution", "marks": "", "flat": [{"t": "value = __B1__", "a": {"B1": "1/3"}}], "sol": "Let u = ln x, du = dx/x; x = 1 → u = 0, x = e → u = 1.\n∫₀¹ u² du = [u³/3]₀¹ = 1/3."}]}, {"id": "s5", "label": "Test 5 · Exam level", "sub": "30 questions · 55 minutes · Level 5 of 8: final-exam standard", "slides": [{"kind": "mcq", "text": "The graph of f is shown. Which statement is true?", "opts": ["f is continuous from the right at x = 3", "lim<sub>x→1</sub> f(x) = 4", "f is continuous at x = 1", "lim<sub>x→3</sub> f(x) = 3"], "correct": 0, "tag": "2.2 Limits from a graph", "sol": "At x = 1 both sides approach 2, so the limit is 2; f(1) = 4 ≠ 2, so f is not continuous at 1.\nAt x = 3 the left side approaches 1 and the right side approaches 3, so lim f(x) as x→3 does not exist.\nThe right-hand limit at 3 is 3 and f(3) = 3, so f is continuous from the right at 3.", "fig": "<div style=\"width:100%;max-width:340px;margin:0 auto\"><svg class=\"figsvg\" viewBox=\"0 0 300 180\" role=\"img\" aria-label=\"Graph of f on 0 to 5: a line rising from the origin to an open circle at (1, 2), a solid dot at (1, 4), a line falling from (1, 2) to an open circle at (3, 1), and a line starting with a solid dot at (3, 3) falling to (5, 2)\"><line class=\"tk\" x1=\"40\" y1=\"152\" x2=\"299.20000000000005\" y2=\"152\"/><line class=\"tk\" x1=\"40\" y1=\"152\" x2=\"40\" y2=\"14.0\"/><line class=\"tk\" x1=\"88\" y1=\"149\" x2=\"88\" y2=\"155\"/><text class=\"lb\" x=\"88\" y=\"168\" text-anchor=\"middle\">1</text><line class=\"tk\" x1=\"136\" y1=\"149\" x2=\"136\" y2=\"155\"/><text class=\"lb\" x=\"136\" y=\"168\" text-anchor=\"middle\">2</text><line class=\"tk\" x1=\"184\" y1=\"149\" x2=\"184\" y2=\"155\"/><text class=\"lb\" x=\"184\" y=\"168\" text-anchor=\"middle\">3</text><line class=\"tk\" x1=\"232\" y1=\"149\" x2=\"232\" y2=\"155\"/><text class=\"lb\" x=\"232\" y=\"168\" text-anchor=\"middle\">4</text><line class=\"tk\" x1=\"280\" y1=\"149\" x2=\"280\" y2=\"155\"/><text class=\"lb\" x=\"280\" y=\"168\" text-anchor=\"middle\">5</text><line class=\"tk\" x1=\"37\" y1=\"122\" x2=\"43\" y2=\"122\"/><text class=\"lb\" x=\"30\" y=\"126\" text-anchor=\"middle\">1</text><line class=\"tk\" x1=\"37\" y1=\"92\" x2=\"43\" y2=\"92\"/><text class=\"lb\" x=\"30\" y=\"96\" text-anchor=\"middle\">2</text><line class=\"tk\" x1=\"37\" y1=\"62\" x2=\"43\" y2=\"62\"/><text class=\"lb\" x=\"30\" y=\"66\" text-anchor=\"middle\">3</text><line class=\"tk\" x1=\"37\" y1=\"32\" x2=\"43\" y2=\"32\"/><text class=\"lb\" x=\"30\" y=\"36\" text-anchor=\"middle\">4</text><line class=\"arm\" x1=\"40\" y1=\"152\" x2=\"88\" y2=\"92\"/><line class=\"arm\" x1=\"88\" y1=\"92\" x2=\"184\" y2=\"122\"/><line class=\"arm\" x1=\"184\" y1=\"62\" x2=\"280\" y2=\"92\"/><circle class=\"pr\" cx=\"88.0\" cy=\"92.0\" r=\"4\"/><circle class=\"pt\" cx=\"88.0\" cy=\"32.0\" r=\"4\"/><circle class=\"pr\" cx=\"184.0\" cy=\"122.0\" r=\"4\"/><circle class=\"pt\" cx=\"184.0\" cy=\"62.0\" r=\"4\"/><text class=\"lb\" x=\"299.20000000000005\" y=\"168\" text-anchor=\"end\">x</text><text class=\"lb\" x=\"48\" y=\"14\" text-anchor=\"start\">y = f(x)</text></svg></div>"}, {"kind": "blank", "p": "Evaluate lim<sub>x→4</sub> (√x − 2) / (x² − 16).", "tag": "2.3 Limit laws", "marks": "", "flat": [{"t": "limit = __B1__", "a": {"B1": "1/32"}, "accept": ["0.03125"]}], "sol": "Substitution gives 0/0. Write x² − 16 = (x − 4)(x + 4) and x − 4 = (√x − 2)(√x + 2).\nSo the fraction is (√x − 2)/[(√x − 2)(√x + 2)(x + 4)] = 1/[(√x + 2)(x + 4)].\nAt x = 4: 1/(4 · 8) = 1/32."}, {"kind": "mcq", "text": "Evaluate lim<sub>x→0</sub> (1 − cos 3x) / x².", "opts": ["3/2", "0", "9", "9/2"], "correct": 3, "tag": "2.3 Trig limits", "sol": "Multiply by (1 + cos 3x)/(1 + cos 3x): the top becomes 1 − cos²3x = sin²3x.\nSo the limit is lim (sin 3x / x)² · 1/(1 + cos 3x) = 3² · 1/2 = 9/2."}, {"kind": "blank", "p": "Find k so that f is continuous at x = 2:<br>f(x) = (x² + x − 6)/(x − 2) for x &lt; 2, and f(x) = kx² − k for x ≥ 2.", "tag": "2.4 Continuity", "marks": "", "flat": [{"t": "k = __B1__", "a": {"B1": "5/3"}}], "sol": "Left limit: (x² + x − 6)/(x − 2) = (x + 3)(x − 2)/(x − 2) = x + 3 → 5.\nRight limit and f(2): 4k − k = 3k.\nContinuity needs 3k = 5, so k = 5/3."}, {"kind": "mcq", "text": "Find all vertical and horizontal asymptotes of f(x) = (2x² − 2) / (x² − 3x + 2).", "opts": ["vertical x = 2 only; horizontal y = 1", "vertical x = 1 and x = 2; no horizontal asymptote", "vertical x = 2 only; horizontal y = 2", "vertical x = 1 and x = 2; horizontal y = 2"], "correct": 2, "tag": "2.5 Asymptotes", "sol": "Factor: f(x) = 2(x − 1)(x + 1)/[(x − 1)(x − 2)] = 2(x + 1)/(x − 2) for x ≠ 1.\nAt x = 1 the factor cancels, so there is a hole, not an asymptote; x = 2 is the only vertical asymptote.\nThe leading coefficients give lim f(x) = 2/1 = 2 as x→±∞: horizontal asymptote y = 2."}, {"kind": "blank", "p": "Evaluate lim<sub>h→0</sub> [sin(π/3 + h) − √3/2] / h by recognising it as a derivative.", "tag": "2.6 Derivative", "marks": "", "flat": [{"t": "limit = __B1__", "a": {"B1": "1/2"}, "accept": ["0.5"]}], "sol": "Since sin(π/3) = √3/2, this is f′(π/3) for f(x) = sin x.\nf′(x) = cos x, so the limit is cos(π/3) = 1/2."}, {"kind": "mcq", "text": "Let g(x) = |x² − 4x|. At which points of the interval (1, 5) is g <b>not</b> differentiable?", "opts": ["x = 2 only", "x = 4 only", "g is differentiable at every point of (1, 5)", "x = 2 and x = 4"], "correct": 1, "tag": "2.7 Differentiability", "sol": "x² − 4x = x(x − 4) changes sign at x = 4 (and at 0, which is outside the interval).\nNear 4 the slopes are −4 from the left (g = 4x − x²) and +4 from the right (g = x² − 4x): a corner.\nAt x = 2 the graph has a smooth turning point with g′(2) = 0, which is fine."}, {"kind": "blank", "p": "Differentiate f(x) = (2x² − 3)/√x + e^(x + 1).", "tag": "3.1 Power & exp", "marks": "", "flat": [{"t": "f ′(x) = __B1__", "a": {"B1": "3sqrt(x)+3/(2x^(3/2))+e^(x+1)"}, "expr": "calc"}], "sol": "Split the fraction: f(x) = 2x^(3/2) − 3x^(−1/2) + e^(x + 1).\nPower rule: 2 · (3/2)x^(1/2) = 3√x and −3 · (−1/2)x^(−3/2) = 3/(2x^(3/2)).\nd/dx e^(x + 1) = e^(x + 1).\nf′(x) = 3√x + 3/(2x^(3/2)) + e^(x + 1)."}, {"kind": "mcq", "text": "Find d/dx [ x eˣ / (x + 1) ].", "opts": ["x eˣ / (x + 1)²", "eˣ(1 + x)", "eˣ(x² + x + 1) / (x + 1)²", "eˣ(x² + x − 1) / (x + 1)²"], "correct": 2, "tag": "3.2 Quotient rule", "sol": "Top: d/dx (x eˣ) = eˣ + x eˣ = eˣ(x + 1) by the product rule.\nQuotient rule: [eˣ(x + 1)(x + 1) − x eˣ] / (x + 1)².\nFactor eˣ: eˣ[(x + 1)² − x]/(x + 1)² = eˣ(x² + x + 1)/(x + 1)²."}, {"kind": "blank", "p": "If f(x) = sec x tan x, find f ′(π/4).", "tag": "3.3 Trig", "marks": "", "flat": [{"t": "f ′(π/4) = __B1__", "a": {"B1": "3sqrt(2)"}, "expr": "calc"}], "sol": "Product rule: f′(x) = (sec x tan x) tan x + sec x (sec²x) = sec x tan²x + sec³x.\nAt π/4: sec = √2 and tan = 1.\nf′(π/4) = √2 · 1 + (√2)³ = √2 + 2√2 = 3√2."}, {"kind": "mcq", "text": "Find d/dx √(1 + sin²(3x)).", "opts": ["1 / (2√(1 + sin²(3x)))", "sin(3x) cos(3x) / √(1 + sin²(3x))", "3 sin(3x) cos(3x) / √(1 + sin²(3x))", "6 sin(3x) cos(3x) / √(1 + sin²(3x))"], "correct": 2, "tag": "3.4 Chain rule", "sol": "Outer: d/du √u = 1/(2√u) with u = 1 + sin²(3x).\nu′ = 2 sin(3x) · cos(3x) · 3 = 6 sin(3x) cos(3x).\nMultiply: 6 sin(3x) cos(3x) / (2√(1 + sin²3x)) = 3 sin(3x) cos(3x)/√(1 + sin²3x)."}, {"kind": "blank", "p": "Let h(x) = [f(2x)]³. You know f(1) = 2, f ′(1) = 5, f(2) = −1 and f ′(2) = 4. Find h ′(1).", "tag": "3.4 Chain rule", "marks": "", "flat": [{"t": "h ′(1) = __B1__", "a": {"B1": "24"}}], "sol": "Chain rule twice: h′(x) = 3[f(2x)]² · f′(2x) · 2.\nAt x = 1 the inside is 2x = 2: h′(1) = 3 · (−1)² · 4 · 2 = 24.\nf(1) and f′(1) are not needed."}, {"kind": "blank", "p": "The curve x²y² + y = 6 passes through (1, 2). Find dy/dx at (1, 2).", "tag": "3.5 Implicit", "marks": "", "flat": [{"t": "dy/dx = __B1__", "a": {"B1": "-8/5"}, "accept": ["-1.6"]}], "sol": "Differentiate with respect to x (product rule on x²y²): 2xy² + x²·2y·y′ + y′ = 0.\nSolve: y′ = −2xy² / (2x²y + 1).\nAt (1, 2): y′ = −8/(4 + 1) = −8/5."}, {"kind": "mcq", "text": "Find d/dx arcsin(√x) for 0 &lt; x &lt; 1.", "opts": ["√x / (2√(1 − x))", "1 / √(1 − x)", "1 / (2√x √(1 − x²))", "1 / (2√x √(1 − x))"], "correct": 3, "tag": "3.6 Inverse trig", "sol": "d/dx arcsin u = u′/√(1 − u²) with u = √x, u′ = 1/(2√x), u² = x.\nAnswer: 1/(2√x · √(1 − x))."}, {"kind": "blank", "p": "Let y = x^(ln x) for x &gt; 0. Use logarithmic differentiation to find y′ at x = e.", "tag": "3.7 Log differentiation", "marks": "", "flat": [{"t": "y′(e) = __B1__", "a": {"B1": "2"}}], "sol": "ln y = (ln x)(ln x) = (ln x)².\nDifferentiate: y′/y = 2 ln x · (1/x), so y′ = x^(ln x) · 2 ln x / x.\nAt x = e: y = e¹ = e, so y′ = e · 2 · 1/e = 2."}, {"kind": "blank", "p": "A particle moves on a line with position s(t) = t³ − 6t² + 9t (metres, t in seconds). Find the <b>total distance</b> it travels from t = 0 to t = 4.", "tag": "3.8 Motion", "marks": "", "flat": [{"t": "distance = __B1__ m", "a": {"B1": "12"}}], "sol": "v(t) = 3t² − 12t + 9 = 3(t − 1)(t − 3): the particle turns at t = 1 and t = 3.\ns(0) = 0, s(1) = 4, s(3) = 0, s(4) = 4.\nDistance = |4 − 0| + |0 − 4| + |4 − 0| = 12 m (the displacement is only 4 m)."}, {"kind": "mcq", "text": "The radius of a sphere is measured as 10 cm with a possible error of 0.05 cm. Use differentials to estimate the maximum error in the computed volume.", "opts": ["5π cm³", "(20/3)π cm³", "400π cm³", "20π cm³"], "correct": 3, "tag": "3.9 Differentials", "sol": "V = (4/3)πr³, so dV = 4πr² dr.\nWith r = 10 and dr = 0.05: dV = 4π(100)(0.05) = 20π ≈ 62.8 cm³."}, {"kind": "blank", "p": "Water is pumped at 2 m³/min into a tank shaped like an inverted cone, 10 m tall with top radius 4 m. How fast is the water level rising when the water is 5 m deep? (Answer in m/min.)", "tag": "4.1 Related rates", "marks": "", "flat": [{"t": "dh/dt = __B1__ m/min", "a": {"B1": "1/(2pi)"}, "expr": "calc"}], "sol": "Similar triangles: r/h = 4/10, so r = 2h/5.\nV = (1/3)πr²h = (1/3)π(4h²/25)h = 4πh³/75.\ndV/dt = (4πh²/25) · dh/dt. At h = 5: 2 = 4π · dh/dt.\ndh/dt = 1/(2π) ≈ 0.16 m/min."}, {"kind": "mcq", "text": "Car A is 0.6 km north of an intersection, driving south toward it at 50 km/h. Car B is 0.8 km east of the intersection, driving east at 60 km/h. At that moment, how is the distance between the cars changing?", "opts": ["increasing at 78 km/h", "increasing at 110 km/h", "increasing at 18 km/h", "decreasing at 18 km/h"], "correct": 2, "tag": "4.1 Related rates", "sol": "Let x = B's distance east and y = A's distance north: D² = x² + y², with x = 0.8, y = 0.6, D = 1.\nx′ = 60 and y′ = −50 (y is shrinking).\nD·D′ = x x′ + y y′ = 0.8(60) + 0.6(−50) = 48 − 30 = 18, so D′ = 18 km/h: increasing."}, {"kind": "blank", "p": "Find the absolute minimum value of f(x) = x − 2 sin x on [0, π].", "tag": "4.2 Absolute extrema", "marks": "", "flat": [{"t": "absolute minimum = __B1__", "a": {"B1": "pi/3-sqrt(3)"}, "expr": "calc"}], "sol": "f′(x) = 1 − 2 cos x = 0 gives cos x = 1/2, so x = π/3 in [0, π].\nf(0) = 0, f(π/3) = π/3 − 2(√3/2) = π/3 − √3 ≈ −0.685, f(π) = π.\nAbsolute minimum: π/3 − √3."}, {"kind": "mcq", "text": "Find the absolute maximum value of f(x) = x e^(−x/2) on [0, 5].", "opts": ["5/e^(5/2)", "2/e", "1/√e", "0"], "correct": 1, "tag": "4.2 Absolute extrema", "sol": "f′(x) = e^(−x/2) − (x/2)e^(−x/2) = e^(−x/2)(1 − x/2): critical number x = 2.\nf(0) = 0, f(2) = 2e^(−1) ≈ 0.736, f(5) = 5e^(−5/2) ≈ 0.410.\nAbsolute maximum 2/e."}, {"kind": "mcq", "text": "The graph of the <b>derivative</b> f ′ is shown. Which describes the local extrema of f?", "opts": ["a local minimum at x = 2 only", "a local maximum at x = −1 only", "a local minimum at x = −1 only", "a local minimum at x = −1 and a local maximum at x = 2"], "correct": 2, "tag": "4.3 f′ graph", "sol": "f′ changes from negative to positive at x = −1, so f has a local minimum there.\nAt x = 2, f′ touches 0 but stays positive on both sides, so f keeps increasing: no extremum.\nA zero of f′ alone is not enough; f′ must change sign.", "fig": "<div style=\"width:100%;max-width:340px;margin:0 auto\"><svg class=\"figsvg\" viewBox=\"0 0 300 180\" role=\"img\" aria-label=\"Graph of the derivative f prime: it crosses the x-axis upward at −1 and touches the x-axis at 2 without crossing\"><line class=\"tk\" x1=\"44.0\" y1=\"68.38461538461539\" x2=\"280.0\" y2=\"68.38461538461539\"/><line class=\"tk\" x1=\"133.05660377358492\" y1=\"156.0\" x2=\"133.05660377358492\" y2=\"22.0\"/><polyline class=\"arm\" points=\"44.0,150.8 45.2,147.6 46.4,144.4 47.5,141.3 48.7,138.2 49.9,135.3 51.1,132.3 52.3,129.5 53.4,126.7 54.6,123.9 55.8,121.2 57.0,118.6 58.2,116.0 59.3,113.5 60.5,111.1 61.7,108.7 62.9,106.3 64.1,104.1 65.2,101.8 66.4,99.7 67.6,97.6 68.8,95.5 70.0,93.5 71.1,91.5 72.3,89.6 73.5,87.8 74.7,86.0 75.9,84.2 77.0,82.5 78.2,80.8 79.4,79.2 80.6,77.7 81.8,76.2 82.9,74.7 84.1,73.3 85.3,71.9 86.5,70.6 87.7,69.3 88.8,68.1 90.0,66.9 91.2,65.7 92.4,64.6 93.6,63.5 94.7,62.5 95.9,61.5 97.1,60.6 98.3,59.7 99.5,58.8 100.6,58.0 101.8,57.2 103.0,56.4 104.2,55.7 105.4,55.0 106.5,54.3 107.7,53.7 108.9,53.1 110.1,52.6 111.3,52.1 112.4,51.6 113.6,51.1 114.8,50.7 116.0,50.3 117.2,50.0 118.3,49.6 119.5,49.3 120.7,49.1 121.9,48.8 123.1,48.6 124.2,48.4 125.4,48.2 126.6,48.1 127.8,48.0 129.0,47.9 130.1,47.8 131.3,47.8 132.5,47.8 133.7,47.8 134.9,47.8 136.0,47.8 137.2,47.9 138.4,48.0 139.6,48.1 140.8,48.2 141.9,48.3 143.1,48.5 144.3,48.7 145.5,48.9 146.7,49.1 147.8,49.3 149.0,49.5 150.2,49.8 151.4,50.0 152.6,50.3 153.7,50.6 154.9,50.9 156.1,51.2 157.3,51.5 158.5,51.8 159.6,52.2 160.8,52.5 162.0,52.9 163.2,53.2 164.4,53.6 165.5,54.0 166.7,54.4 167.9,54.8 169.1,55.2 170.3,55.6 171.4,56.0 172.6,56.4 173.8,56.8 175.0,57.2 176.2,57.6 177.3,58.0 178.5,58.4 179.7,58.8 180.9,59.2 182.1,59.6 183.2,60.0 184.4,60.4 185.6,60.8 186.8,61.2 188.0,61.6 189.1,62.0 190.3,62.4 191.5,62.8 192.7,63.1 193.9,63.5 195.0,63.8 196.2,64.2 197.4,64.5 198.6,64.8 199.8,65.1 200.9,65.4 202.1,65.7 203.3,66.0 204.5,66.3 205.7,66.5 206.8,66.8 208.0,67.0 209.2,67.2 210.4,67.4 211.6,67.6 212.7,67.7 213.9,67.9 215.1,68.0 216.3,68.1 217.5,68.2 218.6,68.3 219.8,68.3 221.0,68.4 222.2,68.4 223.4,68.4 224.5,68.3 225.7,68.3 226.9,68.2 228.1,68.1 229.3,68.0 230.4,67.8 231.6,67.6 232.8,67.4 234.0,67.2 235.2,66.9 236.3,66.6 237.5,66.3 238.7,66.0 239.9,65.6 241.1,65.2 242.2,64.7 243.4,64.3 244.6,63.8 245.8,63.2 247.0,62.7 248.1,62.1 249.3,61.4 250.5,60.8 251.7,60.1 252.9,59.3 254.0,58.5 255.2,57.7 256.4,56.9 257.6,56.0 258.8,55.0 259.9,54.1 261.1,53.1 262.3,52.0 263.5,50.9 264.7,49.8 265.8,48.6 267.0,47.4 268.2,46.1 269.4,44.8 270.6,43.4 271.7,42.0 272.9,40.6 274.1,39.1 275.3,37.6 276.5,36.0 277.6,34.3 278.8,32.7 280.0,30.9\"/><circle class=\"pt\" cx=\"88.5\" cy=\"68.4\" r=\"3\"/><text class=\"lb\" x=\"88.5\" y=\"83.4\" text-anchor=\"middle\">−1</text><circle class=\"pt\" cx=\"222.1\" cy=\"68.4\" r=\"3\"/><text class=\"lb\" x=\"222.1\" y=\"83.4\" text-anchor=\"middle\">2</text><text class=\"lb\" x=\"280.0\" y=\"62.38461538461539\" text-anchor=\"end\">x</text><text class=\"al\" x=\"139.05660377358492\" y=\"14\" text-anchor=\"start\">y = f ′(x)</text></svg></div>"}, {"kind": "mcq", "text": "On which interval is f(x) = ln(x² + 4) concave up?", "opts": ["(−∞, −2) and (2, ∞)", "(0, ∞)", "(−2, 2)", "(−4, 4)"], "correct": 2, "tag": "4.4 Concavity", "sol": "f′(x) = 2x/(x² + 4).\nQuotient rule: f″(x) = [2(x² + 4) − 2x · 2x]/(x² + 4)² = 2(4 − x²)/(x² + 4)².\nf″ &gt; 0 when x² &lt; 4: concave up on (−2, 2), with inflection points at x = ±2."}, {"kind": "blank", "p": "A rectangle is inscribed in a semicircle of radius 5, with one side along the diameter. Find the largest possible area of the rectangle.", "tag": "4.6 Optimization", "marks": "", "flat": [{"t": "largest area = __B1__", "a": {"B1": "25"}}], "sol": "Put the centre at the origin; the top corners are (±x, √(25 − x²)), so A(x) = 2x√(25 − x²) for 0 ≤ x ≤ 5.\nA′(x) = 2√(25 − x²) − 2x²/√(25 − x²) = 2(25 − 2x²)/√(25 − x²) = 0 gives x² = 25/2.\nA = 2 · (5/√2) · (5/√2) = 25 (and A = 0 at both ends, so this is the maximum)."}, {"kind": "blank", "p": "Given f ″(x) = sin x + 6x, f ′(0) = 2 and f(0) = 1, find f(π).", "tag": "4.8 Antiderivatives", "marks": "", "flat": [{"t": "f(π) = __B1__", "a": {"B1": "pi^3+3pi+1"}, "expr": "calc"}], "sol": "f′(x) = −cos x + 3x² + C₁; f′(0) = −1 + C₁ = 2, so C₁ = 3.\nf(x) = −sin x + x³ + 3x + C₂; f(0) = C₂ = 1.\nf(π) = −sin π + π³ + 3π + 1 = π³ + 3π + 1."}, {"kind": "mcq", "text": "Use the <b>midpoint</b> rule with 3 rectangles of equal width (as in the figure) to estimate the area under y = 9 − x² from x = 0 to x = 3.", "opts": ["22", "13", "18.25", "18"], "correct": 2, "tag": "5.1 Riemann sums", "sol": "Δx = 1 and the midpoints are 0.5, 1.5, 2.5.\nM₃ = 1 · [f(0.5) + f(1.5) + f(2.5)] = 8.75 + 6.75 + 2.75 = 18.25.\n(The exact area is 18; left and right endpoints would give 22 and 13.)", "fig": "<div style=\"width:100%;max-width:340px;margin:0 auto\"><svg class=\"figsvg\" viewBox=\"0 0 300 180\" role=\"img\" aria-label=\"The curve y = 9 minus x squared on 0 to 3 with three rectangles of width 1 whose heights are the curve values at the midpoints 0.5, 1.5 and 2.5\"><rect class=\"wg\" x=\"50\" y=\"37.5\" width=\"72\" height=\"122.5\"/><rect class=\"wg\" x=\"122\" y=\"65.5\" width=\"72\" height=\"94.5\"/><rect class=\"wg\" x=\"194\" y=\"121.5\" width=\"72\" height=\"38.5\"/><line class=\"tk\" x1=\"50\" y1=\"160\" x2=\"287.6\" y2=\"160\"/><line class=\"tk\" x1=\"50\" y1=\"160\" x2=\"50\" y2=\"22.799999999999983\"/><polyline class=\"arm\" points=\"50.0,34.0 52.2,34.0 54.3,34.1 56.5,34.1 58.6,34.2 60.8,34.3 63.0,34.5 65.1,34.6 67.3,34.8 69.4,35.0 71.6,35.3 73.8,35.5 75.9,35.8 78.1,36.1 80.2,36.5 82.4,36.8 84.6,37.2 86.7,37.6 88.9,38.1 91.0,38.5 93.2,39.0 95.4,39.6 97.5,40.1 99.7,40.7 101.8,41.3 104.0,41.9 106.2,42.5 108.3,43.2 110.5,43.9 112.6,44.6 114.8,45.3 117.0,46.1 119.1,46.9 121.3,47.7 123.4,48.6 125.6,49.4 127.8,50.3 129.9,51.2 132.1,52.2 134.2,53.2 136.4,54.2 138.6,55.2 140.7,56.2 142.9,57.3 145.0,58.4 147.2,59.5 149.4,60.7 151.5,61.8 153.7,63.0 155.8,64.3 158.0,65.5 160.2,66.8 162.3,68.1 164.5,69.4 166.6,70.7 168.8,72.1 171.0,73.5 173.1,74.9 175.3,76.4 177.4,77.9 179.6,79.4 181.8,80.9 183.9,82.4 186.1,84.0 188.2,85.6 190.4,87.2 192.6,88.9 194.7,90.6 196.9,92.3 199.0,94.0 201.2,95.7 203.4,97.5 205.5,99.3 207.7,101.1 209.8,103.0 212.0,104.9 214.2,106.8 216.3,108.7 218.5,110.7 220.6,112.6 222.8,114.6 225.0,116.7 227.1,118.7 229.3,120.8 231.4,122.9 233.6,125.0 235.8,127.2 237.9,129.4 240.1,131.6 242.2,133.8 244.4,136.1 246.6,138.3 248.7,140.6 250.9,143.0 253.0,145.3 255.2,147.7 257.4,150.1 259.5,152.6 261.7,155.0 263.8,157.5 266.0,160.0\"/><text class=\"lb\" x=\"122\" y=\"175\" text-anchor=\"middle\">1</text><text class=\"lb\" x=\"194\" y=\"175\" text-anchor=\"middle\">2</text><text class=\"lb\" x=\"266\" y=\"175\" text-anchor=\"middle\">3</text><text class=\"lb\" x=\"40\" y=\"122\" text-anchor=\"middle\">3</text><text class=\"lb\" x=\"40\" y=\"80\" text-anchor=\"middle\">6</text><text class=\"lb\" x=\"40\" y=\"38\" text-anchor=\"middle\">9</text><text class=\"lb\" x=\"287.6\" y=\"175\" text-anchor=\"end\">x</text><text class=\"al\" x=\"165.2\" y=\"39.60000000000001\" text-anchor=\"start\">y = 9 − x²</text></svg></div>"}, {"kind": "blank", "p": "Evaluate ∫₁ᵉ (x² + 1)/x dx.", "tag": "5.3 Evaluating", "marks": "", "flat": [{"t": "value = __B1__", "a": {"B1": "(e^2+1)/2"}, "expr": "calc"}], "sol": "Split the fraction: (x² + 1)/x = x + 1/x.\nAntiderivative: x²/2 + ln x.\n[x²/2 + ln x] from 1 to e = (e²/2 + 1) − (1/2 + 0) = (e² + 1)/2."}, {"kind": "mcq", "text": "Let F(x) = ∫₁ˣ (t² − 4)/(1 + t²) dt. On which interval is F decreasing?", "opts": ["(−2, 2)", "(0, 4)", "(−∞, −2) and (2, ∞)", "(−∞, 1)"], "correct": 0, "tag": "5.4 FTC", "sol": "FTC Part 1: F′(x) = (x² − 4)/(1 + x²).\nThe denominator is always positive, so F′ &lt; 0 exactly when x² &lt; 4.\nF is decreasing on (−2, 2). The lower limit 1 does not affect F′."}, {"kind": "blank", "p": "Evaluate ∫₁^(e²) √(ln x) / x dx.", "tag": "5.5 Substitution", "marks": "", "flat": [{"t": "value = __B1__", "a": {"B1": "4sqrt(2)/3"}, "expr": "calc"}], "sol": "Let u = ln x, du = dx/x; x = 1 → u = 0 and x = e² → u = 2.\n∫₀² u^(1/2) du = (2/3)u^(3/2) from 0 to 2 = (2/3) · 2√2 = 4√2/3."}, {"kind": "mcq", "text": "Find ∫ eˣ / (1 + eˣ) dx.", "opts": ["x − ln(1 + eˣ) + C", "ln(1 + eˣ) + C", "eˣ ln(1 + eˣ) + C", "−1/(1 + eˣ) + C"], "correct": 1, "tag": "5.5 Substitution", "sol": "Let u = 1 + eˣ, du = eˣ dx.\n∫ du/u = ln|u| + C = ln(1 + eˣ) + C (1 + eˣ &gt; 0, so no absolute value is needed).\nCheck: d/dx ln(1 + eˣ) = eˣ/(1 + eˣ)."}]}, {"id": "s6", "label": "Test 6 · Challenging", "sub": "30 questions · 55 minutes · Level 6 of 8: multi-concept problems", "slides": [{"kind": "mcq", "text": "The graph of f is shown. Which statement is true?", "opts": ["lim<sub>x→2⁻</sub> f(f(x)) = 2", "lim<sub>x→2⁺</sub> f(f(x)) = 2", "f(f(2)) = 2", "lim<sub>x→3</sub> f(f(x)) = 2"], "correct": 0, "tag": "2.2 Limits from a graph", "sol": "As x→2⁻, f(x) = x → 2 from below, and f(u) → 2 as u→2⁻, so the limit is 2.\nAs x→2⁺, f(x) = x − 1 → 1, and f(1) = 1, so that limit is 1.\nAs x→3, f(x) → 2 from below (left) or above (right), giving 2 and 1: no limit.\nf(f(2)) = f(1) = 1.", "fig": "<div style=\"width:100%;max-width:340px;margin:0 auto\"><svg class=\"figsvg\" viewBox=\"0 0 300 180\" role=\"img\" aria-label=\"Graph of f on 0 to 4: the line y = x from the origin to an open circle at (2, 2), and a line starting with a solid dot at (2, 1) rising to (4, 3)\"><line class=\"tk\" x1=\"40\" y1=\"150\" x2=\"295.20000000000005\" y2=\"150\"/><line class=\"tk\" x1=\"40\" y1=\"150\" x2=\"40\" y2=\"20.400000000000006\"/><line class=\"tk\" x1=\"98\" y1=\"147\" x2=\"98\" y2=\"153\"/><text class=\"lb\" x=\"98\" y=\"166\" text-anchor=\"middle\">1</text><line class=\"tk\" x1=\"156\" y1=\"147\" x2=\"156\" y2=\"153\"/><text class=\"lb\" x=\"156\" y=\"166\" text-anchor=\"middle\">2</text><line class=\"tk\" x1=\"214\" y1=\"147\" x2=\"214\" y2=\"153\"/><text class=\"lb\" x=\"214\" y=\"166\" text-anchor=\"middle\">3</text><line class=\"tk\" x1=\"272\" y1=\"147\" x2=\"272\" y2=\"153\"/><text class=\"lb\" x=\"272\" y=\"166\" text-anchor=\"middle\">4</text><line class=\"tk\" x1=\"37\" y1=\"114\" x2=\"43\" y2=\"114\"/><text class=\"lb\" x=\"30\" y=\"118\" text-anchor=\"middle\">1</text><line class=\"tk\" x1=\"37\" y1=\"78\" x2=\"43\" y2=\"78\"/><text class=\"lb\" x=\"30\" y=\"82\" text-anchor=\"middle\">2</text><line class=\"tk\" x1=\"37\" y1=\"42\" x2=\"43\" y2=\"42\"/><text class=\"lb\" x=\"30\" y=\"46\" text-anchor=\"middle\">3</text><line class=\"arm\" x1=\"40\" y1=\"150\" x2=\"156\" y2=\"78\"/><line class=\"arm\" x1=\"156\" y1=\"114\" x2=\"272\" y2=\"42\"/><circle class=\"pr\" cx=\"156.0\" cy=\"78.0\" r=\"4\"/><circle class=\"pt\" cx=\"156.0\" cy=\"114.0\" r=\"4\"/><text class=\"lb\" x=\"295.20000000000005\" y=\"166\" text-anchor=\"end\">x</text><text class=\"lb\" x=\"48\" y=\"14\" text-anchor=\"start\">y = f(x)</text></svg></div>"}, {"kind": "blank", "p": "Evaluate lim<sub>x→2</sub> (√(x + 7) − 3) / (√(x + 2) − 2).", "tag": "2.3 Limit laws", "marks": "", "flat": [{"t": "limit = __B1__", "a": {"B1": "2/3"}}], "sol": "Both top and bottom are 0 at x = 2, so rationalise both.\n√(x + 7) − 3 = (x − 2)/(√(x + 7) + 3) and √(x + 2) − 2 = (x − 2)/(√(x + 2) + 2).\nThe x − 2 cancels: the fraction is (√(x + 2) + 2)/(√(x + 7) + 3).\nAt x = 2: 4/6 = 2/3."}, {"kind": "mcq", "text": "Evaluate lim<sub>x→0</sub> (1 − cos 4x) / (x sin 2x).", "opts": ["8", "2", "4", "1/2"], "correct": 2, "tag": "2.3 Trig limits", "sol": "Use 1 − cos 4x = 2 sin²(2x).\nThe fraction is 2 sin²(2x)/(x sin 2x) = 2 sin(2x)/x.\nlim 2 sin(2x)/x = 2 · 2 = 4."}, {"kind": "blank", "p": "Find a and b so that f is continuous everywhere, then give a − b.<br>f(x) = (x² − x − 2)/(x − 2) for x &lt; 2; f(x) = ax² + bx for 2 ≤ x &lt; 3; f(x) = 3x − a − b for x ≥ 3.", "tag": "2.4 Continuity", "marks": "", "flat": [{"t": "a − b = __B1__", "a": {"B1": "3"}}], "sol": "At x = 2: the left limit is lim (x + 1) = 3, so 4a + 2b = 3.\nAt x = 3: 9a + 3b = 9 − a − b, so 10a + 4b = 9.\nDouble the first: 8a + 4b = 6. Subtract: 2a = 3, a = 3/2, then b = (3 − 6)/2 = −3/2.\na − b = 3/2 + 3/2 = 3."}, {"kind": "mcq", "text": "Find all horizontal and vertical asymptotes of f(x) = √(4x² + 1) / (x − 3).", "opts": ["y = 2, y = −2 and x = 3", "y = 4, y = −4 and x = 3", "y = 2 and y = −2 only", "y = 2 and x = 3 only"], "correct": 0, "tag": "2.5 Asymptotes", "sol": "Vertical: the bottom is 0 at x = 3 while the top is √37 ≠ 0, so x = 3.\nAs x→∞, divide by x = √(x²): √(4 + 1/x²)/(1 − 3/x) → 2.\nAs x→−∞, √(x²) = −x, so the top over x is −√(4 + 1/x²): the limit is −2.\nTwo horizontal asymptotes, y = 2 and y = −2, plus x = 3."}, {"kind": "blank", "p": "f is differentiable, f(3) = 4 and lim<sub>h→0</sub> [f(3 + 2h) − f(3)] / h = 10. The tangent line to y = f(x) at x = 3 crosses the x-axis at x = ?", "tag": "2.6 Derivative", "marks": "", "flat": [{"t": "x = __B1__", "a": {"B1": "11/5"}, "accept": ["2.2"]}], "sol": "Write the limit as 2 · [f(3 + 2h) − f(3)]/(2h) → 2f′(3), so 2f′(3) = 10 and f′(3) = 5.\nTangent line: y = 4 + 5(x − 3).\nSet y = 0: x − 3 = −4/5, so x = 11/5."}, {"kind": "mcq", "text": "Exactly one of these functions has a derivative at x = 0. Which one?", "opts": ["|x| cos x", "x^(4/3)", "√|x|", "x^(2/3)"], "correct": 1, "tag": "2.7 Differentiability", "sol": "Use the difference quotient [f(h) − f(0)]/h.\nx^(4/3): h^(4/3)/h = h^(1/3) → 0, so the derivative exists (it is 0).\nx^(2/3) and √|x|: the quotients h^(−1/3) and √|h|/h blow up (cusps).\n|x| cos x: the quotient → +1 from the right and −1 from the left (a corner)."}, {"kind": "mcq", "text": "If f(x) = x e^(2x), find f ″(x).", "opts": ["4e^(2x)(x + 1)", "e^(2x)(2x + 1)", "2e^(2x)(2x + 1)", "4x e^(2x)"], "correct": 0, "tag": "3.2 Product rule", "sol": "Product rule: f′(x) = e^(2x) + 2x e^(2x) = e^(2x)(1 + 2x).\nAgain: f″(x) = 2e^(2x)(1 + 2x) + e^(2x) · 2 = e^(2x)(4x + 4) = 4e^(2x)(x + 1)."}, {"kind": "blank", "p": "Find the y-intercept of the tangent line to f(x) = x² eˣ at x = 1.", "tag": "3.2 Product rule", "marks": "", "flat": [{"t": "y-intercept = __B1__", "a": {"B1": "-2e"}, "expr": "calc"}], "sol": "f(1) = e. Product rule: f′(x) = 2x eˣ + x² eˣ, so f′(1) = 3e.\nTangent line: y = e + 3e(x − 1).\nAt x = 0: y = e − 3e = −2e."}, {"kind": "mcq", "text": "Find d/dx [ sin x / (1 + cos x) ] and simplify.", "opts": ["(cos x − 1) / (1 + cos x)²", "cos x / (1 + cos x)²", "1 / (1 + cos x)", "−cot x"], "correct": 2, "tag": "3.3 Trig", "sol": "Quotient rule: [cos x (1 + cos x) − sin x(−sin x)]/(1 + cos x)².\nTop: cos x + cos²x + sin²x = cos x + 1.\nSo the derivative is (1 + cos x)/(1 + cos x)² = 1/(1 + cos x)."}, {"kind": "blank", "p": "Let h(x) = √(f(g(x))). You know g(2) = 5, g ′(2) = 3, f(5) = 9 and f ′(5) = −4. Find h ′(2).", "tag": "3.4 Chain rule", "marks": "", "flat": [{"t": "h ′(2) = __B1__", "a": {"B1": "-2"}}], "sol": "Chain rule: h′(x) = f′(g(x)) · g′(x) / (2√(f(g(x)))).\nAt x = 2: g(2) = 5, so h′(2) = f′(5) · g′(2)/(2√f(5)) = (−4)(3)/(2 · 3).\nh′(2) = −12/6 = −2."}, {"kind": "mcq", "text": "Find d/dx cos(√(x² + 1)).", "opts": ["x sin(√(x² + 1)) / √(x² + 1)", "−x sin(√(x² + 1)) / √(x² + 1)", "−sin(√(x² + 1))", "−sin(√(x² + 1)) / (2√(x² + 1))"], "correct": 1, "tag": "3.4 Chain rule", "sol": "Outer: d/du cos u = −sin u, with u = √(x² + 1).\nu′ = 2x/(2√(x² + 1)) = x/√(x² + 1).\nAnswer: −x sin(√(x² + 1))/√(x² + 1)."}, {"kind": "mcq", "text": "Find the tangent line to the curve x³ + y³ = 9xy at the point (2, 4).", "opts": ["y = (4/5)x + 12/5", "y = −(4/5)x + 28/5", "y = (4/5)x + 4", "y = (5/4)x + 3/2"], "correct": 0, "tag": "3.5 Implicit", "sol": "Check the point: 8 + 64 = 72 = 9 · 2 · 4.\nDifferentiate: 3x² + 3y²y′ = 9y + 9xy′, so y′ = (3y − x²)/(y² − 3x).\nAt (2, 4): y′ = (12 − 4)/(16 − 6) = 4/5.\nTangent: y − 4 = (4/5)(x − 2), i.e. y = (4/5)x + 12/5."}, {"kind": "blank", "p": "If f(x) = x arctan(2x), find f ′(1/2).", "tag": "3.6 Inverse trig", "marks": "", "flat": [{"t": "f ′(1/2) = __B1__", "a": {"B1": "pi/4+1/2"}, "expr": "calc"}], "sol": "Product rule with d/dx arctan(2x) = 2/(1 + 4x²): f′(x) = arctan(2x) + 2x/(1 + 4x²).\nAt x = 1/2: arctan 1 + 1/(1 + 1) = π/4 + 1/2."}, {"kind": "blank", "p": "Let y = x²(x + 1)³ / √(2x + 7). Use logarithmic differentiation to find y′(1).", "tag": "3.7 Log differentiation", "marks": "", "flat": [{"t": "y′(1) = __B1__", "a": {"B1": "244/27"}}], "sol": "ln y = 2 ln x + 3 ln(x + 1) − (1/2) ln(2x + 7).\ny′/y = 2/x + 3/(x + 1) − 1/(2x + 7).\nAt x = 1: y = 1 · 8/3 = 8/3 and y′/y = 2 + 3/2 − 1/9 = 61/18.\ny′(1) = (8/3)(61/18) = 244/27."}, {"kind": "mcq", "text": "A particle has position s(t) = t⁴ − 8t³ + 18t² for t ≥ 0. When is it <b>speeding up</b>?", "opts": ["0 &lt; t &lt; 3", "t &gt; 3 only", "0 &lt; t &lt; 1 and t &gt; 3", "1 &lt; t &lt; 3"], "correct": 2, "tag": "3.8 Motion", "sol": "v = 4t³ − 24t² + 36t = 4t(t − 3)², which is positive for t &gt; 0, t ≠ 3.\na = 12t² − 48t + 36 = 12(t − 1)(t − 3): positive for t &lt; 1 and t &gt; 3, negative on (1, 3).\nSpeeding up means v and a have the same sign: 0 &lt; t &lt; 1 and t &gt; 3."}, {"kind": "blank", "p": "Use a linear approximation of f(x) = tan x at a = π/4 to estimate tan 46°. Give the exact value of the estimate.", "tag": "3.9 Linearization", "marks": "", "flat": [{"t": "tan 46° ≈ __B1__", "a": {"B1": "1+pi/90"}, "expr": "calc"}], "sol": "f(π/4) = 1 and f′(x) = sec²x, so f′(π/4) = 2.\n46° = π/4 + π/180 (angles must be in radians).\ntan 46° ≈ 1 + 2 · π/180 = 1 + π/90 ≈ 1.0349 (true value 1.0355)."}, {"kind": "blank", "p": "A plane flies horizontally at an altitude of 3 km at 600 km/h and passes directly over a radar station. At what rate is the angle of elevation from the station to the plane <b>decreasing</b> when the horizontal distance is 4 km? (Answer in rad/h.)", "tag": "4.1 Related rates", "marks": "", "flat": [{"t": "rate = __B1__ rad/h", "a": {"B1": "72"}}], "sol": "With horizontal distance x: tan θ = 3/x.\nDifferentiate: sec²θ · θ′ = −(3/x²) · x′.\nAt x = 4: tan θ = 3/4, so sec²θ = 25/16; then θ′ = −(3/16)(600)(16/25) = −72.\nThe angle decreases at 72 rad/h."}, {"kind": "mcq", "text": "A lighthouse stands 1 km from a straight shore. Its beam turns at 2 revolutions per minute. How fast does the spot of light move along the shore at a point 2 km from the point of shore nearest the lighthouse?", "opts": ["4π/5 km/min", "20π km/min", "12π km/min", "16π km/min"], "correct": 1, "tag": "4.1 Related rates", "sol": "Let x be the distance along the shore and θ the beam angle: x = tan θ, and θ′ = 2 · 2π = 4π rad/min.\nx′ = sec²θ · θ′ = (1 + tan²θ) · 4π.\nAt x = 2: x′ = (1 + 4) · 4π = 20π km/min."}, {"kind": "blank", "p": "Find the absolute maximum value of f(x) = 2 cos x + sin 2x on [0, π/2].", "tag": "4.2 Absolute extrema", "marks": "", "flat": [{"t": "absolute maximum = __B1__", "a": {"B1": "3sqrt(3)/2"}, "expr": "calc"}], "sol": "f′(x) = −2 sin x + 2 cos 2x = −2 sin x + 2(1 − 2 sin²x) = −2(2 sin x − 1)(sin x + 1).\nf′ = 0 in [0, π/2] only when sin x = 1/2, x = π/6.\nf(0) = 2, f(π/6) = √3 + √3/2 = 3√3/2 ≈ 2.598, f(π/2) = 0.\nAbsolute maximum: 3√3/2."}, {"kind": "mcq", "text": "Find all critical numbers of g(x) = x^(4/5)(x − 4)².", "opts": ["x = 0 and 4 only", "x = 0, 4/7 and 4", "x = 0, 8/7 and 4", "x = 8/7 and 4 only"], "correct": 2, "tag": "4.2 Critical numbers", "sol": "g′(x) = (4/5)x^(−1/5)(x − 4)² + 2x^(4/5)(x − 4).\nFactor out (2/5)x^(−1/5)(x − 4): g′(x) = (2/5)x^(−1/5)(x − 4)[2(x − 4) + 5x] = (2/5)(x − 4)(7x − 8)/x^(1/5).\ng′ = 0 at x = 4 and x = 8/7; g′ does not exist at x = 0, which is in the domain.\nCritical numbers: 0, 8/7 and 4."}, {"kind": "mcq", "text": "The graph of the <b>derivative</b> f ′ on (−2, 5) is shown. Which statement about f is true?", "opts": ["f has a local maximum at x = 4 and an inflection point at x = 2", "f has a local minimum at x = 0", "f is concave up on (−1, 1)", "f has exactly one local maximum"], "correct": 0, "tag": "4.3 f′ graph", "sol": "f′ changes from + to − at x = −1 and x = 4 (local maxima) and from − to + at x = 1 (local minimum).\nf′ decreases on (−2, 0), increases on (0, 2), decreases on (2, 5): f is concave down, up, down.\nSo f has inflection points at x = 0 and x = 2, and two local maxima.\nAt x = 0, f′ is at its lowest, but f′ &lt; 0 there, so f has no extremum at 0.", "fig": "<div style=\"width:100%;max-width:340px;margin:0 auto\"><svg class=\"figsvg\" viewBox=\"0 0 300 180\" role=\"img\" aria-label=\"Graph of the derivative f prime made of straight segments through (−2, 2), (0, −2), (2, 2) and (5, −1)\"><line class=\"tk\" x1=\"33.800000000000004\" y1=\"88\" x2=\"299.0\" y2=\"88\"/><line class=\"tk\" x1=\"112\" y1=\"166.0\" x2=\"112\" y2=\"7.0\"/><line class=\"tk\" x1=\"44\" y1=\"85\" x2=\"44\" y2=\"91\"/><text class=\"lb\" x=\"44\" y=\"104\" text-anchor=\"middle\">−2</text><line class=\"tk\" x1=\"78\" y1=\"85\" x2=\"78\" y2=\"91\"/><text class=\"lb\" x=\"78\" y=\"104\" text-anchor=\"middle\">−1</text><line class=\"tk\" x1=\"146\" y1=\"85\" x2=\"146\" y2=\"91\"/><text class=\"lb\" x=\"146\" y=\"104\" text-anchor=\"middle\">1</text><line class=\"tk\" x1=\"180\" y1=\"85\" x2=\"180\" y2=\"91\"/><text class=\"lb\" x=\"180\" y=\"104\" text-anchor=\"middle\">2</text><line class=\"tk\" x1=\"214\" y1=\"85\" x2=\"214\" y2=\"91\"/><text class=\"lb\" x=\"214\" y=\"104\" text-anchor=\"middle\">3</text><line class=\"tk\" x1=\"248\" y1=\"85\" x2=\"248\" y2=\"91\"/><text class=\"lb\" x=\"248\" y=\"104\" text-anchor=\"middle\">4</text><line class=\"tk\" x1=\"282\" y1=\"85\" x2=\"282\" y2=\"91\"/><text class=\"lb\" x=\"282\" y=\"104\" text-anchor=\"middle\">5</text><line class=\"tk\" x1=\"109\" y1=\"148\" x2=\"115\" y2=\"148\"/><text class=\"lb\" x=\"100\" y=\"152\" text-anchor=\"middle\">−2</text><line class=\"tk\" x1=\"109\" y1=\"118\" x2=\"115\" y2=\"118\"/><text class=\"lb\" x=\"100\" y=\"122\" text-anchor=\"middle\">−1</text><line class=\"tk\" x1=\"109\" y1=\"58\" x2=\"115\" y2=\"58\"/><text class=\"lb\" x=\"100\" y=\"62\" text-anchor=\"middle\">1</text><line class=\"tk\" x1=\"109\" y1=\"28\" x2=\"115\" y2=\"28\"/><text class=\"lb\" x=\"100\" y=\"32\" text-anchor=\"middle\">2</text><polyline class=\"arm\" points=\"44,28 112,148 180,28 282,118\"/><text class=\"lb\" x=\"299.0\" y=\"82\" text-anchor=\"end\">x</text><text class=\"al\" x=\"118\" y=\"14\" text-anchor=\"start\">y = f ′(x)</text></svg></div>"}, {"kind": "blank", "p": "The curve y = ax³ + bx² has an inflection point at (1, 4). Find b.", "tag": "4.4 Inflection points", "marks": "", "flat": [{"t": "b = __B1__", "a": {"B1": "6"}}], "sol": "The point is on the curve: a + b = 4.\ny″ = 6ax + 2b, and y″(1) = 0: 6a + 2b = 0, so b = −3a.\nThen a − 3a = 4 gives a = −2 and b = 6.\nCheck: y″ = −12x + 12 changes sign at x = 1, so it really is an inflection point."}, {"kind": "blank", "p": "A rectangle has its base on the x-axis and its two upper corners on the parabola y = 12 − x². Find the largest possible area of the rectangle.", "tag": "4.6 Optimization", "marks": "", "flat": [{"t": "largest area = __B1__", "a": {"B1": "32"}}], "sol": "Upper corners (±x, 12 − x²) with 0 &lt; x &lt; √12: A(x) = 2x(12 − x²) = 24x − 2x³.\nA′(x) = 24 − 6x² = 0 gives x = 2; A″ = −12x &lt; 0, so this is a maximum.\nA(2) = 4 · 8 = 32."}, {"kind": "mcq", "text": "Given f ′(x) = 3√x − 2/x² for x &gt; 0 and f(1) = 2, find f(4).", "opts": ["29/2", "16", "35/2", "37/2"], "correct": 0, "tag": "4.8 Antiderivatives", "sol": "Antidifferentiate term by term: 3x^(1/2) → 2x^(3/2) and −2x^(−2) → 2x^(−1).\nf(x) = 2x^(3/2) + 2/x + C; f(1) = 4 + C = 2, so C = −2.\nf(4) = 2 · 8 + 1/2 − 2 = 29/2."}, {"kind": "mcq", "text": "Which definite integral equals lim<sub>n→∞</sub> Σ<sub>i=1</sub><sup>n</sup> (3/n)(1 + 3i/n)² ?", "opts": ["∫₁³ x² dx", "∫₁⁴ x² dx", "∫₀¹ (1 + x)² dx", "∫₀³ x² dx"], "correct": 1, "tag": "5.1 Riemann sums", "sol": "Match Δx = 3/n and xᵢ = a + iΔx = 1 + 3i/n: so a = 1 and b = a + 3 = 4.\nThe heights are f(xᵢ) = xᵢ², so f(x) = x².\nThe limit is ∫₁⁴ x² dx = (64 − 1)/3 = 21."}, {"kind": "blank", "p": "The graph of f is shown: a semicircle of radius 2 on [0, 4] and a straight segment on [4, 6]. Let g(x) = ∫₀ˣ f(t) dt. Find g(6).", "tag": "5.2 Properties", "marks": "", "flat": [{"t": "g(6) = __B1__", "a": {"B1": "2pi-2"}, "expr": "calc"}], "sol": "g(6) = ∫₀⁴ f + ∫₄⁶ f.\nThe semicircle above the axis has area (1/2)π(2)² = 2π.\nThe triangle on [4, 6] lies below the axis with area (1/2)(2)(2) = 2, so it counts as −2.\ng(6) = 2π − 2.", "fig": "<div style=\"width:100%;max-width:340px;margin:0 auto\"><svg class=\"figsvg\" viewBox=\"0 0 300 185\" role=\"img\" aria-label=\"Graph of f on 0 to 6: a semicircle of radius 2 above the x-axis from 0 to 4, then a straight line from (4, 0) down to (6, −2)\"><line class=\"tk\" x1=\"40\" y1=\"95\" x2=\"290.79999999999995\" y2=\"95\"/><line class=\"tk\" x1=\"40\" y1=\"173.0\" x2=\"40\" y2=\"14.0\"/><line class=\"tk\" x1=\"78\" y1=\"92\" x2=\"78\" y2=\"98\"/><text class=\"lb\" x=\"78\" y=\"111\" text-anchor=\"middle\">1</text><line class=\"tk\" x1=\"116\" y1=\"92\" x2=\"116\" y2=\"98\"/><text class=\"lb\" x=\"116\" y=\"111\" text-anchor=\"middle\">2</text><line class=\"tk\" x1=\"154\" y1=\"92\" x2=\"154\" y2=\"98\"/><text class=\"lb\" x=\"154\" y=\"111\" text-anchor=\"middle\">3</text><line class=\"tk\" x1=\"192\" y1=\"92\" x2=\"192\" y2=\"98\"/><text class=\"lb\" x=\"192\" y=\"111\" text-anchor=\"middle\">4</text><line class=\"tk\" x1=\"230\" y1=\"92\" x2=\"230\" y2=\"98\"/><text class=\"lb\" x=\"230\" y=\"111\" text-anchor=\"middle\">5</text><line class=\"tk\" x1=\"268\" y1=\"92\" x2=\"268\" y2=\"98\"/><text class=\"lb\" x=\"268\" y=\"111\" text-anchor=\"middle\">6</text><line class=\"tk\" x1=\"37\" y1=\"155\" x2=\"43\" y2=\"155\"/><text class=\"lb\" x=\"28\" y=\"159\" text-anchor=\"middle\">−2</text><line class=\"tk\" x1=\"37\" y1=\"125\" x2=\"43\" y2=\"125\"/><text class=\"lb\" x=\"28\" y=\"129\" text-anchor=\"middle\">−1</text><line class=\"tk\" x1=\"37\" y1=\"65\" x2=\"43\" y2=\"65\"/><text class=\"lb\" x=\"28\" y=\"69\" text-anchor=\"middle\">1</text><line class=\"tk\" x1=\"37\" y1=\"35\" x2=\"43\" y2=\"35\"/><text class=\"lb\" x=\"28\" y=\"39\" text-anchor=\"middle\">2</text><polyline class=\"arm\" points=\"40.0,95.0 41.3,84.1 42.5,79.6 43.8,76.3 45.1,73.5 46.3,71.0 47.6,68.8 48.9,66.9 50.1,65.1 51.4,63.4 52.7,61.8 53.9,60.4 55.2,59.0 56.5,57.7 57.7,56.5 59.0,55.3 60.3,54.2 61.5,53.2 62.8,52.2 64.1,51.2 65.3,50.3 66.6,49.4 67.9,48.6 69.1,47.8 70.4,47.0 71.7,46.3 72.9,45.6 74.2,44.9 75.5,44.2 76.7,43.6 78.0,43.0 79.3,42.5 80.5,41.9 81.8,41.4 83.1,40.9 84.3,40.5 85.6,40.0 86.9,39.6 88.1,39.2 89.4,38.8 90.7,38.4 91.9,38.1 93.2,37.8 94.5,37.5 95.7,37.2 97.0,36.9 98.3,36.7 99.5,36.4 100.8,36.2 102.1,36.0 103.3,35.8 104.6,35.7 105.9,35.5 107.1,35.4 108.4,35.3 109.7,35.2 110.9,35.1 112.2,35.1 113.5,35.0 114.7,35.0 116.0,35.0 117.3,35.0 118.5,35.0 119.8,35.1 121.1,35.1 122.3,35.2 123.6,35.3 124.9,35.4 126.1,35.5 127.4,35.7 128.7,35.8 129.9,36.0 131.2,36.2 132.5,36.4 133.7,36.7 135.0,36.9 136.3,37.2 137.5,37.5 138.8,37.8 140.1,38.1 141.3,38.4 142.6,38.8 143.9,39.2 145.1,39.6 146.4,40.0 147.7,40.5 148.9,40.9 150.2,41.4 151.5,41.9 152.7,42.5 154.0,43.0 155.3,43.6 156.5,44.2 157.8,44.9 159.1,45.6 160.3,46.3 161.6,47.0 162.9,47.8 164.1,48.6 165.4,49.4 166.7,50.3 167.9,51.2 169.2,52.2 170.5,53.2 171.7,54.2 173.0,55.3 174.3,56.5 175.5,57.7 176.8,59.0 178.1,60.4 179.3,61.8 180.6,63.4 181.9,65.1 183.1,66.9 184.4,68.8 185.7,71.0 186.9,73.5 188.2,76.3 189.5,79.6 190.7,84.1 192.0,95.0\"/><line class=\"arm\" x1=\"192\" y1=\"95\" x2=\"268\" y2=\"155\"/><text class=\"lb\" x=\"290.79999999999995\" y=\"89\" text-anchor=\"end\">x</text><text class=\"al\" x=\"46\" y=\"14\" text-anchor=\"start\">y = f(x)</text></svg></div>"}, {"kind": "mcq", "text": "Find d/dx ∫<sub>2x</sub><sup>x³</sup> e^(t²) dt.", "opts": ["3x² e^(x⁹) − 2e^(2x²)", "3x² e^(x⁶) − 2e^(4x²)", "3x² e^(x⁶) + 2e^(4x²)", "e^(x⁶) − e^(4x²)"], "correct": 1, "tag": "5.4 FTC", "sol": "Split at a constant: ∫_{2x}^{x³} = ∫₀^{x³} − ∫₀^{2x}.\nFTC with the chain rule: d/dx ∫₀^{x³} e^(t²) dt = e^(x⁶) · 3x², and d/dx ∫₀^{2x} e^(t²) dt = e^(4x²) · 2.\nAnswer: 3x² e^(x⁶) − 2e^(4x²)."}, {"kind": "blank", "p": "Evaluate ∫₀³ x√(x + 1) dx.", "tag": "5.5 Substitution", "marks": "", "flat": [{"t": "value = __B1__", "a": {"B1": "116/15"}}], "sol": "Let u = x + 1, so x = u − 1 and dx = du; x = 0 → u = 1, x = 3 → u = 4.\n∫₁⁴ (u − 1)u^(1/2) du = ∫₁⁴ (u^(3/2) − u^(1/2)) du = [(2/5)u^(5/2) − (2/3)u^(3/2)]₁⁴.\nAt 4: 64/5 − 16/3 = 112/15. At 1: 2/5 − 2/3 = −4/15.\nValue: 112/15 + 4/15 = 116/15."}, {"kind": "mcq", "text": "Find ∫ sin(2x) / (1 + cos²x) dx.", "opts": ["−(1/2) ln(1 + cos²x) + C", "−ln(1 + cos²x) + C", "ln(1 + cos²x) + C", "−2 arctan(cos x) + C"], "correct": 1, "tag": "5.5 Substitution", "sol": "Let u = 1 + cos²x. Then du = 2 cos x(−sin x) dx = −sin(2x) dx.\n∫ sin(2x) dx/(1 + cos²x) = ∫ −du/u = −ln|u| + C.\nSince u &gt; 0: −ln(1 + cos²x) + C."}]}, {"id": "s7", "label": "Test 7 · Advanced", "sub": "25 questions · 55 minutes · Level 7 of 8: longer reasoning; harder applications", "slides": [{"kind": "blank", "p": "Evaluate lim<sub>x→8</sub> (∛x − 2) / (x − 8).", "tag": "2.3 Limit laws", "marks": "", "flat": [{"t": "limit = __B1__", "a": {"B1": "1/12"}}], "sol": "Let u = ∛x, so x = u³ and u → 2 as x → 8.\nThe limit becomes (u − 2)/(u³ − 8) = (u − 2)/[(u − 2)(u² + 2u + 4)].\nCancel u − 2: 1/(u² + 2u + 4) → 1/(4 + 4 + 4) = 1/12."}, {"kind": "mcq", "text": "Suppose 6x − 8 ≤ f(x) ≤ x² − 2x + 8 for all x. Find lim<sub>x→4</sub> f(x).", "opts": ["0", "8", "It does not exist, because the two bounds are different functions", "16"], "correct": 3, "tag": "2.3 Squeeze theorem", "sol": "Both bounds tend to the same number: 6(4) − 8 = 16 and 16 − 8 + 8 = 16.\n(Indeed x² − 2x + 8 − (6x − 8) = (x − 4)² ≥ 0, so the bounds touch at x = 4.)\nBy the Squeeze Theorem, lim f(x) = 16. The bounds may differ elsewhere; only their limits at 4 matter."}, {"kind": "blank", "p": "Evaluate lim<sub>x→0</sub> (1 − cos 4x) / (x sin 3x).", "tag": "2.3 Trig limits", "marks": "", "flat": [{"t": "limit = __B1__", "a": {"B1": "8/3"}}], "sol": "Multiply top and bottom by 1 + cos 4x: the quotient becomes sin²(4x) / [x sin 3x (1 + cos 4x)].\nRegroup: (16/3) · [sin 4x/(4x)]² · [3x/sin 3x] · 1/(1 + cos 4x).\nThe brackets → 1 and 1/(1 + cos 4x) → 1/2.\nLimit = (16/3)(1/2) = 8/3."}, {"kind": "mcq", "text": "Which list gives <b>all</b> the asymptotes of y = (2eˣ + 3) / (eˣ − 1)?", "opts": ["y = 2 and x = 0 only", "y = 2, y = 3 and x = 0", "y = 2, y = −3 and x = 0", "y = −3 and x = 1 only"], "correct": 2, "tag": "2.5 Asymptotes", "sol": "As x → ∞, divide by eˣ: (2 + 3e⁻ˣ)/(1 − e⁻ˣ) → 2, so y = 2.\nAs x → −∞, eˣ → 0: y → 3/(−1) = −3, so y = −3.\nThe denominator is 0 when eˣ = 1, i.e. x = 0, where the top is 5 ≠ 0: vertical asymptote x = 0."}, {"kind": "blank", "p": "Use the meaning of the derivative to evaluate lim<sub>h→0</sub> (e<sup>2 + 3h</sup> − e²) / h.", "tag": "2.6 Derivative", "marks": "", "flat": [{"t": "limit = __B1__", "a": {"B1": "3e^2"}, "expr": "calc"}], "sol": "Write it as 3 · [e^(2 + k) − e²]/k with k = 3h → 0.\nThe bracket is the derivative of eˣ at x = 2, which is e².\nLimit = 3e²."}, {"kind": "mcq", "text": "Let f(x) = x|x|. Which statement is true?", "opts": ["f is not differentiable at 0 because |x| has a corner there", "f ′(0) = 1", "f ′(0) = 0, and f ′(x) = 2|x| for every x", "f ′(0) = 0 and f ″(0) = 2"], "correct": 2, "tag": "2.7 Differentiability", "sol": "From the definition: f′(0) = lim [h|h| − 0]/h = lim |h| = 0.\nFor x &gt; 0, f = x², f′ = 2x; for x &lt; 0, f = −x², f′ = −2x. Together f′(x) = 2|x|.\nf′ = 2|x| has a corner at 0, so f″(0) does not exist (one-sided values −2 and 2)."}, {"kind": "mcq", "text": "Find d⁹⁹/dx⁹⁹ [ sin(2x) ].", "opts": ["−2⁹⁹ sin(2x)", "2⁹⁹ cos(2x)", "−2⁹⁹ cos(2x)", "2⁹⁹ sin(2x)"], "correct": 2, "tag": "3.3 Higher derivatives", "sol": "Each derivative multiplies by 2 and moves sin → cos → −sin → −cos → sin (a cycle of 4).\n99 = 4 · 24 + 3, so the pattern lands on the third step: −cos(2x).\nThe factor is 2⁹⁹: the answer is −2⁹⁹ cos(2x)."}, {"kind": "mcq", "text": "If y = sec x, find y ″ at x = π/3.", "opts": ["8", "6", "14", "2√3"], "correct": 2, "tag": "3.3 Trig", "sol": "y′ = sec x tan x.\nProduct rule: y″ = (sec x tan x) tan x + sec x · sec² x = sec x tan² x + sec³ x.\nAt π/3: sec = 2 and tan = √3, so y″ = 2 · 3 + 2³ = 6 + 8 = 14."}, {"kind": "blank", "p": "f is differentiable with f(1) = 3, f(3) = 3, f ′(1) = 2 and f ′(3) = −1. Let H(x) = √(7 + [f(f(x))]²). Find H ′(1).", "tag": "3.4 Chain rule", "marks": "", "flat": [{"t": "H ′(1) = __B1__", "a": {"B1": "-3/2"}, "accept": ["-1.5"]}], "sol": "Let u = f(f(x)). Then u(1) = f(3) = 3 and u′(1) = f′(f(1)) · f′(1) = f′(3) · 2 = −2.\nH = √(7 + u²), so H′ = u u′ / √(7 + u²).\nH′(1) = 3(−2)/√16 = −6/4 = −3/2."}, {"kind": "blank", "p": "The curve 2x² + y² = 6 passes through (1, 2). Find d²y/dx² at (1, 2).", "tag": "3.5 Implicit", "marks": "", "flat": [{"t": "y ″ = __B1__", "a": {"B1": "-3/2"}, "accept": ["-1.5"]}], "sol": "Differentiate: 4x + 2y y′ = 0, so y′ = −2x/y. At (1, 2): y′ = −1.\nDifferentiate y′ = −2x/y with the quotient rule: y″ = −2(y − x y′)/y².\nAt (1, 2): y″ = −2(2 + 1)/4 = −3/2."}, {"kind": "mcq", "text": "Find d/dx [ x arcsin x + √(1 − x²) ].", "opts": ["arcsin x + 2x/√(1 − x²)", "arcsin x", "x/√(1 − x²)", "1/√(1 − x²)"], "correct": 1, "tag": "3.6 Inverse trig", "sol": "Product rule: d/dx (x arcsin x) = arcsin x + x/√(1 − x²).\nChain rule: d/dx √(1 − x²) = −2x/(2√(1 − x²)) = −x/√(1 − x²).\nThe two fractions cancel, leaving arcsin x."}, {"kind": "blank", "p": "Differentiate y = ln[ (x² + 1) / √(x² + 4) ]. (Simplify with log laws first.)", "tag": "3.7 Log derivatives", "marks": "", "flat": [{"t": "y ′ = __B1__", "a": {"B1": "2x/(x^2+1)-x/(x^2+4)"}, "expr": "calc"}], "sol": "Log laws: y = ln(x² + 1) − (1/2) ln(x² + 4).\ny′ = 2x/(x² + 1) − (1/2) · 2x/(x² + 4).\ny′ = 2x/(x² + 1) − x/(x² + 4)."}, {"kind": "blank", "p": "Let f(x) = ln(ln(ln x)) for x &gt; e. Find f ′(eᵉ). (Type e^( ) for powers of e.)", "tag": "3.7 Log derivatives", "marks": "", "flat": [{"t": "f ′(eᵉ) = __B1__", "a": {"B1": "e^(-e-1)"}, "expr": "calc"}], "sol": "Chain rule twice: f′(x) = [1/ln(ln x)] · [1/ln x] · [1/x].\nAt x = eᵉ: ln x = e and ln(ln x) = ln e = 1.\nf′(eᵉ) = 1 · (1/e) · (1/eᵉ) = e^(−e−1)."}, {"kind": "blank", "p": "Use a linear approximation of f(x) = x^(2/3) at a suitable point to estimate (7.97)^(2/3).", "tag": "3.9 Linearization", "marks": "", "flat": [{"t": "(7.97)^(2/3) ≈ __B1__", "a": {"B1": "3.99"}, "accept": ["399/100"]}], "sol": "Choose a = 8, where f(8) = 8^(2/3) = 4 is easy.\nf′(x) = (2/3)x^(−1/3), so f′(8) = (2/3)(1/2) = 1/3.\nL(x) = 4 + (1/3)(x − 8), so (7.97)^(2/3) ≈ 4 + (1/3)(−0.03) = 4 − 0.01 = 3.99."}, {"kind": "mcq", "text": "A man 1.8 m tall walks away from a 6 m street lamp at 1.4 m/s. How fast is the <b>tip</b> of his shadow moving along the ground?", "opts": ["2 m/s", "14/3 m/s", "0.6 m/s", "1.4 m/s"], "correct": 0, "tag": "4.1 Related rates", "sol": "Let x = his distance from the lamp and s = shadow length. Similar triangles: s/1.8 = (x + s)/6.\nSo 6s = 1.8x + 1.8s, giving s = 3x/7.\nThe tip is at x + s = 10x/7, so it moves at (10/7)(1.4) = 2 m/s.\n(0.6 m/s is how fast the shadow lengthens, not the speed of its tip.)"}, {"kind": "blank", "p": "A trough is 6 m long; its ends are isosceles triangles 1 m across the top and 0.5 m deep (vertex at the bottom). Water flows in at 0.3 m³/min. How fast is the water level rising when the water is 0.25 m deep?", "tag": "4.1 Related rates", "marks": "", "flat": [{"t": "rate = __B1__ m/min", "a": {"B1": "0.1"}, "accept": ["1/10"]}], "sol": "At depth h the water surface is 2h wide (width/depth = 1/0.5).\nV = 6 · (1/2)(2h)(h) = 6h², so dV/dt = 12h · dh/dt.\n0.3 = 12(0.25) · dh/dt = 3 dh/dt, so dh/dt = 0.1 m/min."}, {"kind": "blank", "p": "Find the largest possible volume of a right circular cylinder inscribed in a sphere of radius 3. (Type sqrt( ) and pi.)", "tag": "4.6 Optimization", "marks": "", "flat": [{"t": "largest volume = __B1__", "a": {"B1": "12sqrt(3)pi"}, "expr": "calc"}], "sol": "Height h, radius r: r² + (h/2)² = 9, so V = π(9 − h²/4)h for 0 &lt; h &lt; 6.\nV′ = π(9 − 3h²/4) = 0 gives h² = 12, h = 2√3 (V goes from increasing to decreasing there, so it is the maximum).\nThen r² = 9 − 3 = 6 and V = π · 6 · 2√3 = 12√3 π."}, {"kind": "mcq", "text": "f is differentiable everywhere, f(0) = −2 and f ′(x) ≤ 5 for all x. What is the largest possible value of f(4)?", "opts": ["22", "20", "18", "3"], "correct": 2, "tag": "4.2 Mean Value Theorem", "sol": "Mean Value Theorem on [0, 4]: f(4) − f(0) = f′(k) · 4 for some k in (0, 4).\nSince f′(k) ≤ 5: f(4) ≤ −2 + 5 · 4 = 18.\nf(x) = 5x − 2 reaches 18, so 18 is the largest possible value."}, {"kind": "mcq", "text": "The graph of the <b>derivative</b> f ′ is shown. On which intervals is f both <b>increasing</b> and <b>concave up</b>?", "opts": ["(−√3, −1) and (√3, ∞)", "(−√3, 0) and (√3, ∞)", "(−1, 0) and (1, √3)", "(−∞, −1) and (1, ∞)"], "correct": 0, "tag": "4.3 f′ graph", "sol": "f increasing ⇔ f′ &gt; 0: on (−√3, 0) and (√3, ∞).\nf concave up ⇔ f′ increasing: on (−∞, −1) and (1, ∞), since f′ peaks at x = −1 and bottoms out at x = 1.\nBoth at once: (−√3, −1) and (√3, ∞).", "fig": "<div style=\"width:100%;max-width:340px;margin:0 auto\"><svg class=\"figsvg\" viewBox=\"0 0 300 180\" role=\"img\" aria-label=\"Graph of the derivative f prime: an S-shaped cubic crossing the x-axis at minus root 3, 0 and root 3, with a peak above x = −1 and a trough below x = 1\"><line class=\"tk\" x1=\"30.0\" y1=\"90.0\" x2=\"270.0\" y2=\"90.0\"/><line class=\"tk\" x1=\"150.0\" y1=\"158.0\" x2=\"150.0\" y2=\"22.0\"/><line class=\"tk\" x1=\"45.7\" y1=\"87.0\" x2=\"45.7\" y2=\"93.0\"/><text class=\"lb\" x=\"45.7\" y=\"105.0\" text-anchor=\"middle\">−2</text><line class=\"tk\" x1=\"97.8\" y1=\"87.0\" x2=\"97.8\" y2=\"93.0\"/><text class=\"lb\" x=\"97.8\" y=\"105.0\" text-anchor=\"middle\">−1</text><line class=\"tk\" x1=\"202.2\" y1=\"87.0\" x2=\"202.2\" y2=\"93.0\"/><text class=\"lb\" x=\"202.2\" y=\"105.0\" text-anchor=\"middle\">1</text><line class=\"tk\" x1=\"254.3\" y1=\"87.0\" x2=\"254.3\" y2=\"93.0\"/><text class=\"lb\" x=\"254.3\" y=\"105.0\" text-anchor=\"middle\">2</text><line class=\"tk\" x1=\"147.0\" y1=\"135.3\" x2=\"153.0\" y2=\"135.3\"/><text class=\"lb\" x=\"144.0\" y=\"139.3\" text-anchor=\"end\">−4</text><line class=\"tk\" x1=\"147.0\" y1=\"44.7\" x2=\"153.0\" y2=\"44.7\"/><text class=\"lb\" x=\"144.0\" y=\"48.7\" text-anchor=\"end\">4</text><polyline class=\"arm\" points=\"30.0,149.7 31.2,146.4 32.4,143.1 33.6,140.0 34.8,136.9 36.0,133.9 37.2,131.0 38.4,128.2 39.6,125.4 40.8,122.7 42.0,120.1 43.2,117.6 44.4,115.2 45.6,112.8 46.8,110.5 48.0,108.2 49.2,106.0 50.4,103.9 51.6,101.9 52.8,99.9 54.0,98.0 55.2,96.2 56.4,94.4 57.6,92.7 58.8,91.1 60.0,89.5 61.2,88.0 62.4,86.6 63.6,85.2 64.8,83.8 66.0,82.6 67.2,81.3 68.4,80.2 69.6,79.1 70.8,78.0 72.0,77.0 73.2,76.1 74.4,75.2 75.6,74.4 76.8,73.6 78.0,72.9 79.2,72.2 80.4,71.5 81.6,71.0 82.8,70.4 84.0,69.9 85.2,69.5 86.4,69.1 87.6,68.7 88.8,68.4 90.0,68.1 91.2,67.9 92.4,67.7 93.6,67.6 94.8,67.4 96.0,67.4 97.2,67.3 98.4,67.3 99.6,67.4 100.8,67.4 102.0,67.5 103.2,67.7 104.4,67.9 105.6,68.1 106.8,68.3 108.0,68.5 109.2,68.8 110.4,69.1 111.6,69.5 112.8,69.9 114.0,70.3 115.2,70.7 116.4,71.1 117.6,71.6 118.8,72.1 120.0,72.6 121.2,73.1 122.4,73.7 123.6,74.3 124.8,74.9 126.0,75.5 127.2,76.1 128.4,76.7 129.6,77.4 130.8,78.1 132.0,78.7 133.2,79.4 134.4,80.1 135.6,80.9 136.8,81.6 138.0,82.3 139.2,83.1 140.4,83.8 141.6,84.6 142.8,85.3 144.0,86.1 145.2,86.9 146.4,87.7 147.6,88.4 148.8,89.2 150.0,90.0 151.2,90.8 152.4,91.6 153.6,92.3 154.8,93.1 156.0,93.9 157.2,94.7 158.4,95.4 159.6,96.2 160.8,96.9 162.0,97.7 163.2,98.4 164.4,99.1 165.6,99.9 166.8,100.6 168.0,101.3 169.2,101.9 170.4,102.6 171.6,103.3 172.8,103.9 174.0,104.5 175.2,105.1 176.4,105.7 177.6,106.3 178.8,106.9 180.0,107.4 181.2,107.9 182.4,108.4 183.6,108.9 184.8,109.3 186.0,109.7 187.2,110.1 188.4,110.5 189.6,110.9 190.8,111.2 192.0,111.5 193.2,111.7 194.4,111.9 195.6,112.1 196.8,112.3 198.0,112.5 199.2,112.6 200.4,112.6 201.6,112.7 202.8,112.7 204.0,112.6 205.2,112.6 206.4,112.4 207.6,112.3 208.8,112.1 210.0,111.9 211.2,111.6 212.4,111.3 213.6,110.9 214.8,110.5 216.0,110.1 217.2,109.6 218.4,109.0 219.6,108.5 220.8,107.8 222.0,107.1 223.2,106.4 224.4,105.6 225.6,104.8 226.8,103.9 228.0,103.0 229.2,102.0 230.4,100.9 231.6,99.8 232.8,98.7 234.0,97.4 235.2,96.2 236.4,94.8 237.6,93.4 238.8,92.0 240.0,90.5 241.2,88.9 242.4,87.3 243.6,85.6 244.8,83.8 246.0,82.0 247.2,80.1 248.4,78.1 249.6,76.1 250.8,74.0 252.0,71.8 253.2,69.5 254.4,67.2 255.6,64.8 256.8,62.4 258.0,59.9 259.2,57.3 260.4,54.6 261.6,51.8 262.8,49.0 264.0,46.1 265.2,43.1 266.4,40.0 267.6,36.9 268.8,33.6 270.0,30.3\"/><circle class=\"pt\" cx=\"59.6\" cy=\"90.0\" r=\"3\"/><circle class=\"pt\" cx=\"240.4\" cy=\"90.0\" r=\"3\"/><text class=\"lb\" x=\"55.6\" y=\"83.0\" text-anchor=\"end\">−√3</text><text class=\"lb\" x=\"236.4\" y=\"83.0\" text-anchor=\"end\">√3</text><text class=\"lb\" x=\"270.0\" y=\"84.0\" text-anchor=\"end\">x</text><text class=\"al\" x=\"156.0\" y=\"16\" text-anchor=\"start\">y = f ′(x)</text></svg></div>"}, {"kind": "mcq", "text": "Suppose f ′(x) = (x + 1)²(x − 2)³(x − 4). Which describes the local extrema of f?", "opts": ["Local max at x = 2, local min at x = 4, no extremum at x = −1", "Local max at x = −1 and x = 4, local min at x = 2", "Local min at x = −1, local max at x = 2, local min at x = 4", "Local min at x = 2, local max at x = 4, no extremum at x = −1"], "correct": 0, "tag": "4.3 First derivative test", "sol": "(x + 1)² ≥ 0 never changes sign, so f′ keeps its sign across x = −1: no extremum there.\nFor −1 &lt; x &lt; 2: (+)(−)(−) &gt; 0. For 2 &lt; x &lt; 4: (+)(+)(−) &lt; 0. For x &gt; 4: all positive.\nf′ goes + to − at 2 (local max) and − to + at 4 (local min)."}, {"kind": "blank", "p": "Solve the initial-value problem f ″(θ) = sin θ + cos θ, f(0) = 3, f ′(0) = 4, then find f(π). (Type pi.)", "tag": "4.8 Antiderivatives", "marks": "", "flat": [{"t": "f(π) = __B1__", "a": {"B1": "5+5pi"}, "expr": "calc"}], "sol": "f′(θ) = −cos θ + sin θ + C. f′(0) = −1 + C = 4, so C = 5.\nf(θ) = −sin θ − cos θ + 5θ + D. f(0) = −1 + D = 3, so D = 4.\nf(π) = 0 + 1 + 5π + 4 = 5 + 5π."}, {"kind": "blank", "p": "Evaluate lim<sub>n→∞</sub> Σ<sub>i=1</sub><sup>n</sup> (3/n) √(1 + 3i/n) by recognising it as a definite integral.", "tag": "5.2 Limit of a sum", "marks": "", "flat": [{"t": "limit = __B1__", "a": {"B1": "14/3"}}], "sol": "This is a right-endpoint Riemann sum with Δx = 3/n and xᵢ = 1 + 3i/n, running from 1 to 4.\nSo the limit is ∫₁⁴ √x dx.\n= (2/3)x^(3/2) from 1 to 4 = (2/3)(8 − 1) = 14/3."}, {"kind": "mcq", "text": "A particle has velocity v(t) = t² − 2t − 3 m/s for 0 ≤ t ≤ 5 (graph shown). Find its displacement and the total distance it travels.", "opts": ["Displacement 5/3 m; total distance 5/3 m", "Displacement −9 m; total distance 59/3 m", "Displacement 5/3 m; total distance 32/3 m", "Displacement 5/3 m; total distance 59/3 m"], "correct": 3, "tag": "5.4 Net change", "sol": "Antiderivative: t³/3 − t² − 3t. Displacement = ∫₀⁵ v dt = 125/3 − 25 − 15 = 5/3 m.\nv &lt; 0 on (0, 3): ∫₀³ v dt = 9 − 9 − 9 = −9, contributing 9 m.\nOn (3, 5): ∫₃⁵ v dt = 5/3 − (−9) = 32/3 m.\nTotal distance = 9 + 32/3 = 59/3 m.", "fig": "<div style=\"width:100%;max-width:340px;margin:0 auto\"><svg class=\"figsvg\" viewBox=\"0 0 300 175\" role=\"img\" aria-label=\"Graph of the velocity v(t) = t² − 2t − 3 for t from 0 to 5: it starts at −3, dips to −4 at t = 1, crosses zero at t = 3 and rises to 12 at t = 5\"><line class=\"tk\" x1=\"40\" y1=\"122.0\" x2=\"294.4\" y2=\"122.0\"/><line class=\"tk\" x1=\"40\" y1=\"164.5\" x2=\"40\" y2=\"11.5\"/><line class=\"tk\" x1=\"88\" y1=\"119.0\" x2=\"88\" y2=\"125.0\"/><text class=\"lb\" x=\"88\" y=\"137.0\" text-anchor=\"middle\">1</text><line class=\"tk\" x1=\"136\" y1=\"119.0\" x2=\"136\" y2=\"125.0\"/><text class=\"lb\" x=\"136\" y=\"137.0\" text-anchor=\"middle\">2</text><line class=\"tk\" x1=\"184\" y1=\"119.0\" x2=\"184\" y2=\"125.0\"/><text class=\"lb\" x=\"184\" y=\"137.0\" text-anchor=\"middle\">3</text><line class=\"tk\" x1=\"232\" y1=\"119.0\" x2=\"232\" y2=\"125.0\"/><text class=\"lb\" x=\"232\" y=\"137.0\" text-anchor=\"middle\">4</text><line class=\"tk\" x1=\"280\" y1=\"119.0\" x2=\"280\" y2=\"125.0\"/><text class=\"lb\" x=\"280\" y=\"137.0\" text-anchor=\"middle\">5</text><line class=\"tk\" x1=\"37\" y1=\"156.0\" x2=\"43\" y2=\"156.0\"/><text class=\"lb\" x=\"34\" y=\"160.0\" text-anchor=\"end\">−4</text><line class=\"tk\" x1=\"37\" y1=\"88.0\" x2=\"43\" y2=\"88.0\"/><text class=\"lb\" x=\"34\" y=\"92.0\" text-anchor=\"end\">4</text><line class=\"tk\" x1=\"37\" y1=\"54.0\" x2=\"43\" y2=\"54.0\"/><text class=\"lb\" x=\"34\" y=\"58.0\" text-anchor=\"end\">8</text><line class=\"tk\" x1=\"37\" y1=\"20.0\" x2=\"43\" y2=\"20.0\"/><text class=\"lb\" x=\"34\" y=\"24.0\" text-anchor=\"end\">12</text><polyline class=\"arm\" points=\"40.0,147.5 41.6,148.1 43.2,148.6 44.8,149.1 46.4,149.6 48.0,150.1 49.6,150.6 51.2,151.0 52.8,151.4 54.4,151.8 56.0,152.2 57.6,152.6 59.2,152.9 60.8,153.3 62.4,153.6 64.0,153.9 65.6,154.1 67.2,154.4 68.8,154.6 70.4,154.9 72.0,155.1 73.6,155.2 75.2,155.4 76.8,155.5 78.4,155.7 80.0,155.8 81.6,155.8 83.2,155.9 84.8,156.0 86.4,156.0 88.0,156.0 89.6,156.0 91.2,156.0 92.8,155.9 94.4,155.8 96.0,155.8 97.6,155.7 99.2,155.5 100.8,155.4 102.4,155.2 104.0,155.1 105.6,154.9 107.2,154.6 108.8,154.4 110.4,154.1 112.0,153.9 113.6,153.6 115.2,153.3 116.8,152.9 118.4,152.6 120.0,152.2 121.6,151.8 123.2,151.4 124.8,151.0 126.4,150.6 128.0,150.1 129.6,149.6 131.2,149.1 132.8,148.6 134.4,148.1 136.0,147.5 137.6,146.9 139.2,146.3 140.8,145.7 142.4,145.1 144.0,144.4 145.6,143.8 147.2,143.1 148.8,142.4 150.4,141.6 152.0,140.9 153.6,140.1 155.2,139.3 156.8,138.5 158.4,137.7 160.0,136.9 161.6,136.0 163.2,135.1 164.8,134.2 166.4,133.3 168.0,132.4 169.6,131.4 171.2,130.5 172.8,129.5 174.4,128.5 176.0,127.4 177.6,126.4 179.2,125.3 180.8,124.2 182.4,123.1 184.0,122.0 185.6,120.9 187.2,119.7 188.8,118.5 190.4,117.3 192.0,116.1 193.6,114.9 195.2,113.6 196.8,112.3 198.4,111.0 200.0,109.7 201.6,108.4 203.2,107.0 204.8,105.7 206.4,104.3 208.0,102.9 209.6,101.4 211.2,100.0 212.8,98.5 214.4,97.1 216.0,95.6 217.6,94.0 219.2,92.5 220.8,90.9 222.4,89.4 224.0,87.8 225.6,86.1 227.2,84.5 228.8,82.9 230.4,81.2 232.0,79.5 233.6,77.8 235.2,76.1 236.8,74.3 238.4,72.5 240.0,70.8 241.6,69.0 243.2,67.1 244.8,65.3 246.4,63.4 248.0,61.6 249.6,59.7 251.2,57.7 252.8,55.8 254.4,53.8 256.0,51.9 257.6,49.9 259.2,47.9 260.8,45.8 262.4,43.8 264.0,41.7 265.6,39.6 267.2,37.5 268.8,35.4 270.4,33.3 272.0,31.1 273.6,28.9 275.2,26.7 276.8,24.5 278.4,22.3 280.0,20.0\"/><text class=\"lb\" x=\"294.4\" y=\"116.0\" text-anchor=\"end\">t</text><text class=\"al\" x=\"46\" y=\"12\" text-anchor=\"start\">v(t)  (m/s)</text></svg></div>"}, {"kind": "blank", "p": "The graph of f is shown. Let g(x) = ∫₀ˣ f(t) dt for 0 ≤ x ≤ 5. Find the maximum value of g on [0, 5].", "tag": "5.4 FTC", "marks": "", "flat": [{"t": "maximum = __B1__", "a": {"B1": "3"}}], "sol": "g′(x) = f(x) (FTC part 1), so g increases while f &gt; 0 and decreases while f &lt; 0.\nf changes from + to − at x = 2, so g is largest at x = 2.\ng(2) = area of rectangle (1 × 2) + triangle (½ · 1 · 2) = 2 + 1 = 3.\n(Check the endpoint: g(5) = 3 − 1 − 4 = −2.)", "fig": "<div style=\"width:100%;max-width:340px;margin:0 auto\"><svg class=\"figsvg\" viewBox=\"0 0 300 175\" role=\"img\" aria-label=\"Graph of f on 0 to 5 made of line segments: constant 2 from t = 0 to 1, a straight line down to −2 at t = 3, then constant −2 until t = 5\"><line class=\"tk\" x1=\"86\" y1=\"162.0\" x2=\"86\" y2=\"18.0\"/><line class=\"tk\" x1=\"132\" y1=\"162.0\" x2=\"132\" y2=\"18.0\"/><line class=\"tk\" x1=\"178\" y1=\"162.0\" x2=\"178\" y2=\"18.0\"/><line class=\"tk\" x1=\"224\" y1=\"162.0\" x2=\"224\" y2=\"18.0\"/><line class=\"tk\" x1=\"270\" y1=\"162.0\" x2=\"270\" y2=\"18.0\"/><line class=\"tk\" x1=\"40\" y1=\"150\" x2=\"279.20000000000005\" y2=\"150\"/><line class=\"tk\" x1=\"40\" y1=\"120\" x2=\"279.20000000000005\" y2=\"120\"/><line class=\"tk\" x1=\"40\" y1=\"60\" x2=\"279.20000000000005\" y2=\"60\"/><line class=\"tk\" x1=\"40\" y1=\"30\" x2=\"279.20000000000005\" y2=\"30\"/><line class=\"ln\" x1=\"40\" y1=\"90\" x2=\"288.4\" y2=\"90\"/><line class=\"ln\" x1=\"40\" y1=\"165.0\" x2=\"40\" y2=\"12.0\"/><text class=\"lb\" x=\"79\" y=\"104\" text-anchor=\"middle\">1</text><text class=\"lb\" x=\"125\" y=\"104\" text-anchor=\"middle\">2</text><text class=\"lb\" x=\"171\" y=\"104\" text-anchor=\"middle\">3</text><text class=\"lb\" x=\"217\" y=\"104\" text-anchor=\"middle\">4</text><text class=\"lb\" x=\"263\" y=\"104\" text-anchor=\"middle\">5</text><text class=\"lb\" x=\"34\" y=\"154\" text-anchor=\"end\">−2</text><text class=\"lb\" x=\"34\" y=\"124\" text-anchor=\"end\">−1</text><text class=\"lb\" x=\"34\" y=\"64\" text-anchor=\"end\">1</text><text class=\"lb\" x=\"34\" y=\"34\" text-anchor=\"end\">2</text><polyline class=\"arm\" points=\"40,30 86,30 178,150 270,150\"/><text class=\"lb\" x=\"288.4\" y=\"84\" text-anchor=\"end\">t</text><text class=\"al\" x=\"95.19999999999999\" y=\"22\" text-anchor=\"start\">y = f(t)</text></svg></div>"}, {"kind": "blank", "p": "Evaluate ∫₀¹ x / (1 + x⁴) dx. (Type pi.)", "tag": "5.5 Substitution", "marks": "", "flat": [{"t": "value = __B1__", "a": {"B1": "pi/8"}, "expr": "calc"}], "sol": "Let u = x², so du = 2x dx and x dx = du/2; x⁴ = u².\nx = 0 → u = 0; x = 1 → u = 1.\n(1/2)∫₀¹ du/(1 + u²) = (1/2)[arctan u]₀¹ = (1/2)(π/4) = π/8."}]}, {"id": "s8", "label": "Test 8 · Hardest", "sub": "25 questions · 55 minutes · Level 8 of 8: honours / AP BC challenge level", "slides": [{"kind": "blank", "p": "Evaluate lim<sub>x→0</sub> (tan x − sin x) / x³ without L’Hôpital’s rule.", "tag": "2.3 Trig limits", "marks": "", "flat": [{"t": "limit = __B1__", "a": {"B1": "1/2"}, "accept": ["0.5"]}], "sol": "tan x − sin x = sin x (1/cos x − 1) = sin x (1 − cos x)/cos x.\nSo the quotient is [sin x / x] · [(1 − cos x)/x²] · [1/cos x].\n(1 − cos x)/x² = sin² x / [x²(1 + cos x)] → 1/2.\nLimit = 1 · (1/2) · 1 = 1/2."}, {"kind": "mcq", "text": "How many real solutions does 3x + 2 cos x + 5 = 0 have, and where?", "opts": ["Two, one in (−3, −2) and one in (−2, −1)", "None, because 3x + 5 and −2 cos x never meet", "Exactly one, in (−1, 0)", "Exactly one, in (−2, −1)"], "correct": 3, "tag": "2.4 IVT", "sol": "Let f(x) = 3x + 2 cos x + 5 (continuous). f(−2) = −1 + 2 cos 2 &lt; 0 and f(−1) = 2 + 2 cos 1 &gt; 0, so by the IVT there is a root in (−2, −1).\nf′(x) = 3 − 2 sin x ≥ 1 &gt; 0, so f is strictly increasing and cannot cross zero twice.\nHence exactly one real solution, and it lies in (−2, −1)."}, {"kind": "blank", "p": "Evaluate lim<sub>x→∞</sub> (1 + 3/x)<sup>2x</sup>. (Type e^( ) for powers of e.)", "tag": "2.5 Limits at ∞ (logs)", "marks": "", "flat": [{"t": "limit = __B1__", "a": {"B1": "e^6"}, "expr": "calc"}], "sol": "Let y = (1 + 3/x)^(2x). Then ln y = 2x ln(1 + 3/x) = 2 · ln(1 + 3/x) / (1/x).\nWith t = 1/x → 0⁺: ln(1 + 3t)/t → derivative of ln(1 + 3t) at 0 = 3.\nSo ln y → 6 and y → e⁶ (not 1: \"1^∞\" is indeterminate)."}, {"kind": "mcq", "text": "Evaluate lim<sub>x→∞</sub> [ √(x² + 5x) − √(x² − 3x) ].", "opts": ["4", "8", "0", "∞"], "correct": 0, "tag": "2.5 Limits at ∞", "sol": "This is ∞ − ∞, so multiply by the conjugate: [(x² + 5x) − (x² − 3x)] / [√(x² + 5x) + √(x² − 3x)].\nThe top is 8x. Divide top and bottom by x (x &gt; 0): 8 / [√(1 + 5/x) + √(1 − 3/x)].\nLimit = 8/(1 + 1) = 4."}, {"kind": "mcq", "text": "f is differentiable at 2 with f ′(2) = 5. Evaluate lim<sub>h→0</sub> [f(2 + 3h) − f(2 − h)] / h.", "opts": ["10", "20", "5", "15"], "correct": 1, "tag": "2.6 Derivative", "sol": "Add and subtract f(2): the quotient is 3 · [f(2 + 3h) − f(2)]/(3h) + [f(2 − h) − f(2)]/(−h).\nEach bracket tends to f′(2) = 5.\nLimit = 3(5) + 5 = 20."}, {"kind": "blank", "p": "Let f(x) = x² + ax + b for x &lt; 1 and f(x) = 2√x for x ≥ 1. Find b so that f is differentiable everywhere (a is chosen suitably too).", "tag": "2.7 Differentiability", "marks": "", "flat": [{"t": "b = __B1__", "a": {"B1": "2"}}], "sol": "Continuity at 1: 1 + a + b = 2√1 = 2.\nEqual slopes at 1: left 2x + a → 2 + a; right 1/√x → 1. So a = −1.\nThen b = 2 − 1 − a = 2."}, {"kind": "mcq", "text": "Find all values of a for which y = e<sup>ax</sup> satisfies y ″ + y ′ − 6y = 0.", "opts": ["a = 6 or a = −1", "a = −2 or a = 3", "a = 2 only", "a = 2 or a = −3"], "correct": 3, "tag": "3.1 Exponential", "sol": "y′ = a e^(ax) and y″ = a² e^(ax).\nSubstitute: e^(ax)(a² + a − 6) = 0. Since e^(ax) ≠ 0, a² + a − 6 = 0.\n(a + 3)(a − 2) = 0, so a = 2 or a = −3."}, {"kind": "blank", "p": "Let f(x) = x² e<sup>3x</sup>. Find the sixth derivative at 0, f⁽⁶⁾(0).", "tag": "3.2 Higher derivatives", "marks": "", "flat": [{"t": "f⁽⁶⁾(0) = __B1__", "a": {"B1": "2430"}}], "sol": "Each derivative of p(x)e^(3x) is [p′(x) + 3p(x)]e^(3x), so f⁽ⁿ⁾(x) = e^(3x)[3ⁿx² + 2n·3ⁿ⁻¹x + n(n − 1)3ⁿ⁻²].\n(Leibniz rule: only the terms where x² is differentiated survive at x = 0.)\nAt x = 0: f⁽ⁿ⁾(0) = n(n − 1)3ⁿ⁻².\nn = 6: 30 · 3⁴ = 30 · 81 = 2430."}, {"kind": "mcq", "text": "At which points on the curve x² − xy + y² = 3 is the tangent line horizontal?", "opts": ["(2, 1) and (−2, −1)", "(√3, 0) and (−√3, 0)", "(1, 2) and (−1, −2)", "(1, 2) only"], "correct": 2, "tag": "3.5 Implicit", "sol": "Differentiate: 2x − y − x y′ + 2y y′ = 0, so y′ = (y − 2x)/(2y − x).\nHorizontal: y = 2x (with 2y − x ≠ 0). Substitute: x² − 2x² + 4x² = 3, so x = ±1.\nPoints (1, 2) and (−1, −2). (At (2, 1) and (−2, −1) the denominator is 0: vertical tangents.)"}, {"kind": "blank", "p": "Let f(x) = x³ + 2x + 1, which is one-to-one. Find (f⁻¹)′(4).", "tag": "3.6 Inverse functions", "marks": "", "flat": [{"t": "(f⁻¹)′(4) = __B1__", "a": {"B1": "1/5"}, "accept": ["0.2"]}], "sol": "First find f⁻¹(4): x³ + 2x + 1 = 4 gives x = 1.\n(f⁻¹)′(4) = 1 / f′(f⁻¹(4)) = 1/f′(1).\nf′(x) = 3x² + 2, so f′(1) = 5 and (f⁻¹)′(4) = 1/5."}, {"kind": "mcq", "text": "Find d/dx arctan[ (1 + x)/(1 − x) ] for x ≠ 1.", "opts": ["2/(1 − x)²", "2/(1 + x²)", "1/(1 + x²)", "−1/(1 + x²)"], "correct": 2, "tag": "3.6 Inverse trig", "sol": "Chain rule: [1/(1 + u²)] · u′ with u = (1 + x)/(1 − x), u′ = [(1 − x) + (1 + x)]/(1 − x)² = 2/(1 − x)².\n1 + u² = [(1 − x)² + (1 + x)²]/(1 − x)² = (2 + 2x²)/(1 − x)².\nProduct: [(1 − x)²/(2 + 2x²)] · 2/(1 − x)² = 1/(1 + x²)."}, {"kind": "mcq", "text": "Find y ′ if y = (sin x)ˣ for 0 &lt; x &lt; π.", "opts": ["x (sin x)^(x − 1) cos x", "(sin x)ˣ ln(sin x)", "(sin x)ˣ (ln sin x + cot x)", "(sin x)ˣ (ln sin x + x cot x)"], "correct": 3, "tag": "3.7 Log differentiation", "sol": "Base and exponent both vary, so take logs: ln y = x ln(sin x).\nDifferentiate: y′/y = ln(sin x) + x · cos x/sin x = ln(sin x) + x cot x.\ny′ = (sin x)ˣ (ln sin x + x cot x)."}, {"kind": "blank", "p": "Differentiate f(x) = ln( x + √(x² + 1) ) and simplify. (Type sqrt( ).)", "tag": "3.7 Log derivatives", "marks": "", "flat": [{"t": "f ′(x) = __B1__", "a": {"B1": "1/sqrt(x^2+1)"}, "expr": "calc"}], "sol": "f′(x) = [1 + x/√(x² + 1)] / (x + √(x² + 1)).\nThe top is (√(x² + 1) + x)/√(x² + 1).\nCancel x + √(x² + 1): f′(x) = 1/√(x² + 1)."}, {"kind": "blank", "p": "The curve y³ + xy = 10 passes through (1, 2). Use the tangent line at that point to estimate the y-value on the curve when x = 1.13.", "tag": "3.9 Linearization", "marks": "", "flat": [{"t": "y ≈ __B1__", "a": {"B1": "1.98"}, "accept": ["99/50"]}], "sol": "Implicit differentiation: 3y² y′ + y + x y′ = 0, so y′ = −y/(3y² + x).\nAt (1, 2): y′ = −2/13.\nL(x) = 2 − (2/13)(x − 1), so y(1.13) ≈ 2 − (2/13)(0.13) = 1.98."}, {"kind": "blank", "p": "Two sides of a triangle are 4 m and 5 m (figure); the angle θ between them increases at 0.06 rad/s. How fast is the third side c growing when θ = π/3? (Exact answer; type sqrt( ).)", "tag": "4.1 Related rates", "marks": "", "flat": [{"t": "dc/dt = __B1__ m/s", "a": {"B1": "0.6/sqrt(7)"}, "expr": "calc"}], "sol": "Law of cosines: c² = 16 + 25 − 40 cos θ. At θ = π/3: c² = 41 − 20 = 21.\nDifferentiate: 2c · dc/dt = 40 sin θ · dθ/dt.\ndc/dt = 20 sin θ · θ′ / c = 20(√3/2)(0.06)/√21 = 0.6√3/√21 = 0.6/√7 ≈ 0.227 m/s.", "fig": "<div style=\"width:100%;max-width:340px;margin:0 auto\"><svg class=\"figsvg\" viewBox=\"0 0 300 180\" role=\"img\" aria-label=\"A triangle with sides 4 m and 5 m meeting at angle theta; the third side, opposite theta, is labelled c\"><line class=\"ln\" x1=\"40\" y1=\"150\" x2=\"250\" y2=\"150\"/><line class=\"ln\" x1=\"40\" y1=\"150\" x2=\"124.0\" y2=\"4.5\"/><line class=\"arm\" x1=\"124.0\" y1=\"4.5\" x2=\"250\" y2=\"150\"/><path class=\"ln\" d=\"M 66 150 A 26 26 0 0 0 53.0 127.5\"/><text class=\"al\" x=\"74\" y=\"140\" text-anchor=\"start\">θ</text><text class=\"lb\" x=\"145.0\" y=\"168\" text-anchor=\"middle\">5 m</text><text class=\"lb\" x=\"72.0\" y=\"77.25\" text-anchor=\"end\">4 m</text><text class=\"al\" x=\"197.0\" y=\"73.25\" text-anchor=\"start\">c</text></svg></div>"}, {"kind": "mcq", "text": "A point moves along the curve y = √x so that its x-coordinate increases at 3 cm/s. When it is at (4, 2), how is its distance to the point (5, 0) changing?", "opts": ["Decreasing at 9/(2√5) cm/s", "Decreasing at 3/√5 cm/s", "Increasing at 3/(2√5) cm/s", "Decreasing at 3/(2√5) cm/s"], "correct": 3, "tag": "4.1 Related rates", "sol": "On the curve, D² = (x − 5)² + (√x)² = (x − 5)² + x.\nDifferentiate: 2D D′ = [2(x − 5) + 1] x′.\nAt x = 4: D = √(1 + 4) = √5, and 2√5 D′ = (−2 + 1)(3) = −3.\nD′ = −3/(2√5): the distance is decreasing at 3/(2√5) ≈ 0.67 cm/s."}, {"kind": "mcq", "text": "Find the absolute maximum value of f(x) = x² e⁻ˣ on [−1, 4].", "opts": ["16/e⁴", "e", "4/e²", "1/e"], "correct": 1, "tag": "4.2 Absolute extrema", "sol": "f′(x) = (2x − x²)e⁻ˣ = x(2 − x)e⁻ˣ: critical numbers 0 and 2.\nf(−1) = e ≈ 2.72, f(0) = 0, f(2) = 4/e² ≈ 0.54, f(4) = 16/e⁴ ≈ 0.29.\nThe absolute maximum is e, at the endpoint x = −1 (the local max at 2 is not the absolute max)."}, {"kind": "mcq", "text": "For which values of c does x³ − 12x + c = 0 have three distinct real roots?", "opts": ["c &gt; 16", "−12 &lt; c &lt; 12", "−2 &lt; c &lt; 2", "−16 &lt; c &lt; 16"], "correct": 3, "tag": "4.3 Shape of curves", "sol": "Let f(x) = x³ − 12x + c. f′(x) = 3x² − 12 = 0 at x = ±2.\nLocal max f(−2) = 16 + c; local min f(2) = −16 + c.\nThree crossings need the local max above the axis and the local min below: 16 + c &gt; 0 and c − 16 &lt; 0.\nSo −16 &lt; c &lt; 16."}, {"kind": "blank", "p": "For how many <b>integers</b> c does f(x) = x⁴ + cx³ + 6x² have <b>no</b> inflection points?", "tag": "4.4 Inflection points", "marks": "", "flat": [{"t": "number of integers = __B1__", "a": {"B1": "9"}}], "sol": "f″(x) = 12x² + 6cx + 12 = 6(2x² + cx + 2).\nAn inflection point needs f″ to change sign, which happens only if 2x² + cx + 2 has two distinct real roots: c² − 16 &gt; 0.\nIf c² &lt; 16, f″ &gt; 0 everywhere. If c = ±4, f″ = 12(x ± 1)² ≥ 0 touches 0 but never changes sign, so there is still no inflection point.\nNo inflection points exactly when −4 ≤ c ≤ 4: the integers −4, −3, …, 4, which is 9 values."}, {"kind": "blank", "p": "Find the shortest distance from the point P(0, 3) to the parabola y = x² (figure). (Type sqrt( ).)", "tag": "4.6 Optimization", "marks": "", "flat": [{"t": "shortest distance = __B1__", "a": {"B1": "sqrt(11)/2"}, "expr": "calc"}], "sol": "Minimise the square of the distance: D² = x² + (x² − 3)².\nd/dx: 2x + 4x(x² − 3) = 2x(2x² − 5) = 0, so x = 0 or x² = 5/2.\nAt x = 0: D² = 9. At x² = 5/2: D² = 5/2 + 1/4 = 11/4 (smaller).\nShortest distance = √11/2.", "fig": "<div style=\"width:100%;max-width:340px;margin:0 auto\"><svg class=\"figsvg\" viewBox=\"0 0 300 180\" role=\"img\" aria-label=\"The parabola y = x squared, the point P at (0, 3) on the y-axis, and a dashed segment from P to a point Q(x, x squared) on the parabola\"><line class=\"tk\" x1=\"18.0\" y1=\"160\" x2=\"282.0\" y2=\"160\"/><line class=\"tk\" x1=\"150\" y1=\"160\" x2=\"150\" y2=\"12.4\"/><polyline class=\"arm\" points=\"40.0,16.0 41.8,20.8 43.7,25.4 45.5,30.0 47.3,34.6 49.2,39.0 51.0,43.4 52.8,47.6 54.7,51.8 56.5,56.0 58.3,60.0 60.2,64.0 62.0,67.8 63.8,71.6 65.7,75.4 67.5,79.0 69.3,82.6 71.2,86.0 73.0,89.4 74.8,92.8 76.7,96.0 78.5,99.2 80.3,102.2 82.2,105.2 84.0,108.2 85.8,111.0 87.7,113.8 89.5,116.4 91.3,119.0 93.2,121.6 95.0,124.0 96.8,126.4 98.7,128.6 100.5,130.8 102.3,133.0 104.2,135.0 106.0,137.0 107.8,138.8 109.7,140.6 111.5,142.4 113.3,144.0 115.2,145.6 117.0,147.0 118.8,148.4 120.7,149.8 122.5,151.0 124.3,152.2 126.2,153.2 128.0,154.2 129.8,155.2 131.7,156.0 133.5,156.8 135.3,157.4 137.2,158.0 139.0,158.6 140.8,159.0 142.7,159.4 144.5,159.6 146.3,159.8 148.2,160.0 150.0,160.0 151.8,160.0 153.7,159.8 155.5,159.6 157.3,159.4 159.2,159.0 161.0,158.6 162.8,158.0 164.7,157.4 166.5,156.8 168.3,156.0 170.2,155.2 172.0,154.2 173.8,153.2 175.7,152.2 177.5,151.0 179.3,149.8 181.2,148.4 183.0,147.0 184.8,145.6 186.7,144.0 188.5,142.4 190.3,140.6 192.2,138.8 194.0,137.0 195.8,135.0 197.7,133.0 199.5,130.8 201.3,128.6 203.2,126.4 205.0,124.0 206.8,121.6 208.7,119.0 210.5,116.4 212.3,113.8 214.2,111.0 216.0,108.2 217.8,105.2 219.7,102.2 221.5,99.2 223.3,96.0 225.2,92.8 227.0,89.4 228.8,86.0 230.7,82.6 232.5,79.0 234.3,75.4 236.2,71.6 238.0,67.8 239.8,64.0 241.7,60.0 243.5,56.0 245.3,51.8 247.2,47.6 249.0,43.4 250.8,39.0 252.7,34.6 254.5,30.0 256.3,25.4 258.2,20.8 260.0,16.0\"/><line class=\"tk\" x1=\"147\" y1=\"124\" x2=\"153\" y2=\"124\"/><text class=\"lb\" x=\"144\" y=\"128\" text-anchor=\"end\">1</text><line class=\"tk\" x1=\"147\" y1=\"88\" x2=\"153\" y2=\"88\"/><text class=\"lb\" x=\"144\" y=\"92\" text-anchor=\"end\">2</text><line class=\"tk\" x1=\"147\" y1=\"52\" x2=\"153\" y2=\"52\"/><text class=\"lb\" x=\"144\" y=\"56\" text-anchor=\"end\">3</text><text class=\"lb\" x=\"40\" y=\"175\" text-anchor=\"middle\">−2</text><text class=\"lb\" x=\"95\" y=\"175\" text-anchor=\"middle\">−1</text><text class=\"lb\" x=\"205\" y=\"175\" text-anchor=\"middle\">1</text><text class=\"lb\" x=\"260\" y=\"175\" text-anchor=\"middle\">2</text><line class=\"hid\" x1=\"150\" y1=\"52\" x2=\"210.5\" y2=\"116.4\"/><circle class=\"pt\" cx=\"150\" cy=\"52\" r=\"3.5\"/><circle class=\"pt\" cx=\"210.5\" cy=\"116.4\" r=\"3.5\"/><text class=\"lb\" x=\"157\" y=\"46\" text-anchor=\"start\">P(0, 3)</text><text class=\"lb\" x=\"218.5\" y=\"120.4\" text-anchor=\"start\">Q(x, x²)</text><text class=\"lb\" x=\"282.0\" y=\"175\" text-anchor=\"end\">x</text><text class=\"al\" x=\"95.0\" y=\"66.4\" text-anchor=\"middle\">y = x²</text></svg></div>"}, {"kind": "blank", "p": "For x &gt; 0, f ″(x) = 6x + 4/x³, f(1) = 4 and f(2) = 13. Find f(4).", "tag": "4.8 Antiderivatives", "marks": "", "flat": [{"t": "f(4) = __B1__", "a": {"B1": "149/2"}, "accept": ["74.5"]}], "sol": "f′(x) = 3x² − 2/x² + C, then f(x) = x³ + 2/x + Cx + D.\nf(1) = 3 + C + D = 4 and f(2) = 9 + 2C + D = 13, so C + D = 1 and 2C + D = 4.\nC = 3, D = −2.\nf(4) = 64 + 1/2 + 12 − 2 = 149/2."}, {"kind": "mcq", "text": "Evaluate lim<sub>n→∞</sub> Σ<sub>i=1</sub><sup>n</sup> n / (n² + i²).", "opts": ["π/2", "ln 2", "π/4", "1/2"], "correct": 2, "tag": "5.2 Limit of a sum", "sol": "Factor out n²: n/(n² + i²) = (1/n) · 1/(1 + (i/n)²).\nThis is a Riemann sum with Δx = 1/n and xᵢ = i/n on [0, 1], so the limit is ∫₀¹ 1/(1 + x²) dx.\n= arctan 1 − arctan 0 = π/4."}, {"kind": "mcq", "text": "Let H(x) = ∫₀^(x²) (t − 4)/(1 + t²) dt. The integrand is graphed. Where does H have local extrema?", "opts": ["Local minimum at x = 2; local maximum at x = −2", "Local maxima at x = −2 and x = 2; local minimum at x = 0", "Local minimum at x = 4 only", "Local minima at x = −2 and x = 2; local maximum at x = 0"], "correct": 3, "tag": "5.4 FTC", "sol": "FTC with the chain rule: H′(x) = [(x² − 4)/(1 + x⁴)] · 2x.\nH′ = 0 at x = 0 and x = ±2.\nSigns: x &lt; −2: −; −2 &lt; x &lt; 0: +; 0 &lt; x &lt; 2: −; x &gt; 2: +.\nLocal minima at ±2, local maximum at 0. (t = 4 is where the integrand vanishes, which means x² = 4.)", "fig": "<div style=\"width:100%;max-width:340px;margin:0 auto\"><svg class=\"figsvg\" viewBox=\"0 0 300 175\" role=\"img\" aria-label=\"Graph of (t − 4)/(1 + t²) for t from 0 to 8: it starts at −4, rises, crosses zero at t = 4 and stays slightly above the axis after that\"><line class=\"tk\" x1=\"36\" y1=\"36\" x2=\"291.0\" y2=\"36\"/><line class=\"tk\" x1=\"36\" y1=\"159.2\" x2=\"36\" y2=\"10.8\"/><line class=\"tk\" x1=\"96\" y1=\"33\" x2=\"96\" y2=\"39\"/><text class=\"lb\" x=\"96\" y=\"29\" text-anchor=\"middle\">2</text><line class=\"tk\" x1=\"156\" y1=\"33\" x2=\"156\" y2=\"39\"/><text class=\"lb\" x=\"156\" y=\"29\" text-anchor=\"middle\">4</text><line class=\"tk\" x1=\"216\" y1=\"33\" x2=\"216\" y2=\"39\"/><text class=\"lb\" x=\"216\" y=\"29\" text-anchor=\"middle\">6</text><line class=\"tk\" x1=\"276\" y1=\"33\" x2=\"276\" y2=\"39\"/><text class=\"lb\" x=\"276\" y=\"29\" text-anchor=\"middle\">8</text><line class=\"tk\" x1=\"33\" y1=\"148\" x2=\"39\" y2=\"148\"/><text class=\"lb\" x=\"30\" y=\"152\" text-anchor=\"end\">−4</text><line class=\"tk\" x1=\"33\" y1=\"92\" x2=\"39\" y2=\"92\"/><text class=\"lb\" x=\"30\" y=\"96\" text-anchor=\"end\">−2</text><polyline class=\"arm\" points=\"36.0,148.0 37.2,146.7 38.4,145.1 39.6,143.1 40.8,140.8 42.0,138.3 43.2,135.5 44.4,132.6 45.6,129.5 46.8,126.2 48.0,122.9 49.2,119.5 50.4,116.1 51.6,112.7 52.8,109.3 54.0,106.0 55.2,102.7 56.4,99.6 57.6,96.5 58.8,93.5 60.0,90.6 61.2,87.9 62.4,85.2 63.6,82.7 64.8,80.3 66.0,78.0 67.2,75.8 68.4,73.7 69.6,71.8 70.8,69.9 72.0,68.1 73.2,66.5 74.4,64.9 75.6,63.4 76.8,61.9 78.0,60.6 79.2,59.3 80.4,58.1 81.6,57.0 82.8,55.9 84.0,54.9 85.2,53.9 86.4,53.0 87.6,52.1 88.8,51.3 90.0,50.5 91.2,49.8 92.4,49.1 93.6,48.4 94.8,47.8 96.0,47.2 97.2,46.6 98.4,46.1 99.6,45.6 100.8,45.1 102.0,44.6 103.2,44.2 104.4,43.8 105.6,43.4 106.8,43.0 108.0,42.6 109.2,42.3 110.4,42.0 111.6,41.6 112.8,41.3 114.0,41.1 115.2,40.8 116.4,40.5 117.6,40.3 118.8,40.0 120.0,39.8 121.2,39.6 122.4,39.4 123.6,39.2 124.8,39.0 126.0,38.8 127.2,38.6 128.4,38.5 129.6,38.3 130.8,38.1 132.0,38.0 133.2,37.9 134.4,37.7 135.6,37.6 136.8,37.5 138.0,37.3 139.2,37.2 140.4,37.1 141.6,37.0 142.8,36.9 144.0,36.8 145.2,36.7 146.4,36.6 147.6,36.5 148.8,36.4 150.0,36.4 151.2,36.3 152.4,36.2 153.6,36.1 154.8,36.1 156.0,36.0 157.2,35.9 158.4,35.9 159.6,35.8 160.8,35.8 162.0,35.7 163.2,35.6 164.4,35.6 165.6,35.5 166.8,35.5 168.0,35.4 169.2,35.4 170.4,35.4 171.6,35.3 172.8,35.3 174.0,35.2 175.2,35.2 176.4,35.2 177.6,35.1 178.8,35.1 180.0,35.1 181.2,35.0 182.4,35.0 183.6,35.0 184.8,35.0 186.0,34.9 187.2,34.9 188.4,34.9 189.6,34.8 190.8,34.8 192.0,34.8 193.2,34.8 194.4,34.8 195.6,34.7 196.8,34.7 198.0,34.7 199.2,34.7 200.4,34.7 201.6,34.6 202.8,34.6 204.0,34.6 205.2,34.6 206.4,34.6 207.6,34.6 208.8,34.6 210.0,34.5 211.2,34.5 212.4,34.5 213.6,34.5 214.8,34.5 216.0,34.5 217.2,34.5 218.4,34.5 219.6,34.5 220.8,34.4 222.0,34.4 223.2,34.4 224.4,34.4 225.6,34.4 226.8,34.4 228.0,34.4 229.2,34.4 230.4,34.4 231.6,34.4 232.8,34.4 234.0,34.4 235.2,34.4 236.4,34.4 237.6,34.4 238.8,34.3 240.0,34.3 241.2,34.3 242.4,34.3 243.6,34.3 244.8,34.3 246.0,34.3 247.2,34.3 248.4,34.3 249.6,34.3 250.8,34.3 252.0,34.3 253.2,34.3 254.4,34.3 255.6,34.3 256.8,34.3 258.0,34.3 259.2,34.3 260.4,34.3 261.6,34.3 262.8,34.3 264.0,34.3 265.2,34.3 266.4,34.3 267.6,34.3 268.8,34.3 270.0,34.3 271.2,34.3 272.4,34.3 273.6,34.3 274.8,34.3 276.0,34.3\"/><text class=\"lb\" x=\"291.0\" y=\"51\" text-anchor=\"end\">t</text><text class=\"al\" x=\"105.0\" y=\"128.4\" text-anchor=\"start\">y = (t − 4)/(1 + t²)</text></svg></div>"}, {"kind": "blank", "p": "Evaluate ∫₀^(√3) x³ √(1 + x²) dx.", "tag": "5.5 Substitution", "marks": "", "flat": [{"t": "value = __B1__", "a": {"B1": "58/15"}}], "sol": "Let u = 1 + x²: du = 2x dx and x² = u − 1. Limits: u = 1 to u = 4.\nThe integral becomes (1/2)∫₁⁴ (u − 1)√u du = (1/2)∫₁⁴ (u^(3/2) − u^(1/2)) du.\n= (1/2)[(2/5)u^(5/2) − (2/3)u^(3/2)]₁⁴ = (1/2)[(2/5)(31) − (2/3)(7)].\n= (1/2)(62/5 − 14/3) = (1/2)(116/15) = 58/15."}, {"kind": "blank", "p": "f is continuous and ∫₀⁴ f(x) dx = 10. Evaluate ∫₀² x f(x²) dx.", "tag": "5.5 Substitution", "marks": "", "flat": [{"t": "value = __B1__", "a": {"B1": "5"}}], "sol": "Let u = x², du = 2x dx, so x dx = du/2.\nx = 0 → u = 0; x = 2 → u = 4.\n∫₀² x f(x²) dx = (1/2)∫₀⁴ f(u) du = (1/2)(10) = 5."}]}];
/* ================= build slide lists ================= */
var SLIDES = {}; SECTIONS.forEach(function(sec){ SLIDES[sec.id]=sec.slides; });
var TAB_DEFS = SECTIONS.map(function(sec){ return {id:sec.id, label:sec.label, sub:sec.sub}; });

/* ================= state ================= */
function blankItem(slide){
  if(slide.kind==='mcq'||slide.kind==='ar'){
    return {status:'unanswered', attempts:0, choice:undefined};
  }
  return {status:'unanswered', curStep:0, stepStates: slide.flat.map(function(){ return {status:'unanswered', attempts:0, inputs:{}}; })};
}
function defaultState(){
  var s={tabs:{}};
  TAB_DEFS.forEach(function(td){
    s.tabs[td.id] = { idx:0, maxReached:0, items: SLIDES[td.id].map(function(sl){ return blankItem(sl); }) };
  });
  return s;
}
var appState = {mode:null, learning:null, quiz:null};
var state = null;      // alias for appState[appState.mode]
var MODE = null;
var activeTab=TAB_DEFS[0].id;

function setMode(m){
  appState.mode = m;
  if(!appState[m]) appState[m] = defaultState();
  state = appState[m];
  MODE = m;
}
/* ================= student accounts (saved on this device) ================= */
var SHEET_KEY='sopaan-calc1-test-series';
var ACC_KEY='sopaan-students-v1';
var storageOK=true;
var MEM={};
function lsGet(k){ var r=null; try{ r=localStorage.getItem(k); }catch(e){ storageOK=false; }
  if(r===null||r===undefined) r=MEM[k]||null; try{ return r?JSON.parse(r):null; }catch(e){ return null; } }
function lsSet(k,v){ var j=JSON.stringify(v); MEM[k]=j; try{ localStorage.setItem(k,j); return true; }catch(e){ storageOK=false; return false; } }
try{ localStorage.setItem('sopaan-probe','1'); localStorage.removeItem('sopaan-probe'); }catch(e){ storageOK=false; }
function hashPin(pin,salt){ var h=2166136261, str=salt+'|'+pin; for(var i=0;i<str.length;i++){ h^=str.charCodeAt(i); h=Math.imul(h,16777619)>>>0; } return h.toString(36); }
function accKey(name,roll){ return (name.trim().toLowerCase().replace(/\s+/g,' ')+'#'+roll.trim().toLowerCase()); }
function accounts(){ return lsGet(ACC_KEY)||{students:{}}; }
var student=null; // {key,name,roll}
var records=[];   // finished-tab history for this student on this sheet
function progKey(){ return SHEET_KEY+'::'+student.key; }

function loadState(){
  appState = {mode:null, learning:null, quiz:null}; records=[]; activeTab=TAB_DEFS[0].id;
  var saved=lsGet(progKey());
  if(!saved) return;
  try{
    ['learning','quiz'].forEach(function(m){
      if(saved[m] && saved[m].tabs){
        var fresh = defaultState();
        TAB_DEFS.forEach(function(td){
          if(saved[m].tabs[td.id] && saved[m].tabs[td.id].items && saved[m].tabs[td.id].items.length===SLIDES[td.id].length){
            fresh.tabs[td.id] = saved[m].tabs[td.id];
          }
        });
        appState[m] = fresh;
      }
    });
    if(saved.mode==='learning' || saved.mode==='quiz') appState.mode = saved.mode;
    if(saved.activeTab && TAB_DEFS.some(function(t){ return t.id===saved.activeTab; })) activeTab = saved.activeTab;
    if(Array.isArray(saved.records)) records = saved.records;
  }catch(e){}
}
function saveState(){
  if(!student) return;
  lsSet(progKey(), {mode:appState.mode, learning:appState.learning, quiz:appState.quiz, activeTab:activeTab, records:records, updated:Date.now()});
  var acc=accounts(); if(acc.students[student.key]){ acc.students[student.key].last=Date.now(); lsSet(ACC_KEY,acc); }
}
function addRecord(mode, tabId, correct, revealed, skipped, total){
  records.unshift({at:Date.now(), mode:mode, tab:tabId, correct:correct, revealed:revealed, skipped:skipped, total:total});
  if(records.length>60) records.length=60;
  saveState();
}
function fmtDate(ms){ try{ return new Date(ms).toLocaleString(undefined,{day:'numeric',month:'short',hour:'2-digit',minute:'2-digit'}); }catch(e){ return ''; } }

function renderWho(){
  var el=document.getElementById('whoBar');
  if(!student){ el.hidden=true; el.innerHTML=''; return; }
  el.hidden=false;
  el.innerHTML='Signed in as <b>'+esc(student.name)+'</b> · Roll '+esc(student.roll)+
    ' <button id="btnRecord">My record</button> <button id="btnSignOut">Sign out</button>';
  document.getElementById('btnRecord').addEventListener('click', renderRecord);
  document.getElementById('btnSignOut').addEventListener('click', signOut);
}
function signOut(){
  saveState(); student=null; state=null; MODE=null;
  var acc=accounts(); delete acc.current; lsSet(ACC_KEY,acc);
  document.getElementById('modePill').hidden=true;
  renderWho(); renderLogin();
}
function signIn(key){
  var acc=accounts(); var st=acc.students[key]; if(!st) return;
  student={key:key, name:st.name, roll:st.roll};
  acc.current=key; st.last=Date.now(); lsSet(ACC_KEY,acc);
  loadState(); renderWho();
  if(appState.mode==='learning' || appState.mode==='quiz'){
    setMode(appState.mode); document.getElementById('modePill').hidden=false; updateModePill();
    showChrome(true); buildTabbar(); renderSlide();
    showToast('Welcome back, '+st.name.split(' ')[0]+'. Picking up where you left off.');
  } else {
    renderModePicker();
  }
}
function renderLogin(msg){
  showChrome(false);
  var acc=accounts(); var keys=Object.keys(acc.students).sort(function(a,b){ return (acc.students[b].last||0)-(acc.students[a].last||0); });
  var h='<div class="login-card"><h2>Student sign-in</h2>'+
    '<p class="lead">Sign in to save your answers, see your record and continue where you left off next time.</p>';
  if(!storageOK) h+='<div class="login-err">This browser is blocking saved data (for example, a private window). You can still practise, but progress will not be kept after you close the page.</div>';
  if(msg) h+='<div class="login-err">'+esc(msg)+'</div>';
  if(keys.length){
    h+='<div class="known"><span class="known-label">Continue as</span>';
    keys.slice(0,6).forEach(function(k){ var st=acc.students[k];
      h+='<button class="known-btn" data-k="'+esc(k)+'"><span>'+esc(st.name)+' <small>· Roll '+esc(st.roll)+'</small></span><small>'+(st.last?'Last active '+fmtDate(st.last):'')+'</small></button>'; });
    h+='</div>';
  }
  h+='<form id="loginForm" novalidate>'+
    '<div class="fld"><label for="lgName">Full name</label><input id="lgName" autocomplete="name" required></div>'+
    '<div class="fld-row"><div class="fld"><label for="lgRoll">Roll no.</label><input id="lgRoll" required></div>'+
    '<div class="fld"><label for="lgPin">4-digit PIN</label><input id="lgPin" type="password" inputmode="numeric" maxlength="4" autocomplete="off" required></div></div>'+
    '<button class="btn btn-primary" type="submit" style="width:100%;">Sign in</button>'+
    '<p class="login-note">New here? Enter your name, roll no. and a PIN you will remember, and your profile is created. Progress is saved on this device, so use the same device and browser to continue.</p>'+
    '</form></div>';
  var wrap=document.getElementById('wrap'); wrap.innerHTML=h;
  wrap.querySelectorAll('.known-btn').forEach(function(b){
    b.addEventListener('click', function(){
      var st=accounts().students[b.dataset.k];
      document.getElementById('lgName').value=st.name; document.getElementById('lgRoll').value=st.roll;
      document.getElementById('lgPin').focus();
    });
  });
  document.getElementById('loginForm').addEventListener('submit', function(e){
    e.preventDefault();
    var name=document.getElementById('lgName').value.trim(), roll=document.getElementById('lgRoll').value.trim(), pin=document.getElementById('lgPin').value.trim();
    if(!name||!roll){ renderLoginErr('Enter your name and roll no.'); return; }
    if(!/^\d{4}$/.test(pin)){ renderLoginErr('Your PIN must be exactly 4 digits.'); return; }
    var k=accKey(name,roll); var acc=accounts();
    if(acc.students[k]){
      if(acc.students[k].pin!==hashPin(pin,k)){ renderLoginErr('That PIN does not match this name and roll no. Try again.'); return; }
    } else {
      acc.students[k]={name:name.replace(/\s+/g,' '), roll:roll, pin:hashPin(pin,k), created:Date.now()};
      lsSet(ACC_KEY,acc);
    }
    signIn(k);
  });
}
function renderLoginErr(m){
  var n=document.getElementById('lgName').value, r=document.getElementById('lgRoll').value;
  renderLogin(m); document.getElementById('lgName').value=n; document.getElementById('lgRoll').value=r; document.getElementById('lgPin').focus();
}
function tabSummary(m){
  var st=appState[m]; if(!st) return null;
  return TAB_DEFS.map(function(td){
    var items=st.tabs[td.id].items, n=items.length;
    var c=items.filter(function(i){return i.status==='correct';}).length;
    var done=items.filter(function(i){return i.status!=='unanswered';}).length;
    return {label:td.label, n:n, done:done, correct:c};
  });
}
function renderRecord(){
  showChrome(false);
  var tabLabel=function(id){ var t=TAB_DEFS.find(function(x){return x.id===id;}); return t?t.label:id; };
  var h='<div class="rec-card"><h2>'+esc(student.name)+'’s record</h2><p class="rec-empty" style="margin:0 0 12px;">Roll '+esc(student.roll)+' · Right Triangles and Trigonometry</p>';
  ['learning','quiz'].forEach(function(m){
    var sum=tabSummary(m);
    h+='<h3>'+(m==='learning'?'📘 Learning Sheet':'📝 Quiz Mode')+'</h3>';
    if(!sum){ h+='<p class="rec-empty">Not started yet.</p>'; return; }
    h+='<div class="rec-table-wrap"><table class="rec-table"><thead><tr><th>Section</th><th>Progress</th><th>Correct first time</th></tr></thead><tbody>';
    sum.forEach(function(r){ var pct=Math.round(r.done/r.n*100);
      h+='<tr><td>'+r.label+'</td><td><span class="rec-bar"><i style="width:'+pct+'%"></i></span>'+r.done+' / '+r.n+'</td><td>'+(m==='quiz'?'—':r.correct+' / '+r.n)+'</td></tr>'; });
    h+='</tbody></table></div>';
  });
  h+='</div><div class="rec-card"><h3>Finished sections</h3>';
  if(!records.length){ h+='<p class="rec-empty">No sections finished yet. Each time you finish a tab, your score is recorded here.</p>'; }
  else {
    h+='<div class="rec-table-wrap"><table class="rec-table"><thead><tr><th>When</th><th>Mode</th><th>Section</th><th>Score</th></tr></thead><tbody>';
    records.forEach(function(r){ h+='<tr><td>'+fmtDate(r.at)+'</td><td>'+(r.mode==='quiz'?'Quiz':'Learning')+'</td><td>'+tabLabel(r.tab)+'</td><td>'+r.correct+' / '+r.total+(r.mode==='learning'?' <span class="rec-empty">('+r.revealed+' revealed, '+r.skipped+' skipped)</span>':'')+'</td></tr>'; });
    h+='</tbody></table></div>';
  }
  h+='</div><button class="btn btn-primary" id="btnBack">'+(MODE?'Back to practice':'Choose a mode')+'</button>';
  document.getElementById('wrap').innerHTML=h;
  document.getElementById('btnBack').addEventListener('click', function(){
    if(MODE){ showChrome(true); buildTabbar(); renderSlide(); } else renderModePicker();
  });
  window.scrollTo({top:0});
}

/* ================= tab bar ================= */
function buildTabbar(){
  var el=document.getElementById('tabbar');
  el.innerHTML = '<button class="tab-btn'+(activeTab==='theory'?' active':'')+'" data-tab="theory">Theory<span class="tab-count">notes</span></button>' + TAB_DEFS.map(function(t){
    return '<button class="tab-btn'+(t.id===activeTab?' active':'')+'" data-tab="'+t.id+'">'+t.label+'<span class="tab-count">'+SLIDES[t.id].length+'</span></button>';
  }).join('') + '<button class="tab-btn'+(activeTab==='report'?' active':'')+'" data-tab="report">📊 Report<span class="tab-count">pie</span></button>';
  el.querySelectorAll('.tab-btn').forEach(function(btn){
    btn.addEventListener('click', function(){ activeTab=btn.dataset.tab; buildTabbar(); renderSlide(); window.scrollTo({top:0,behavior:'smooth'}); });
  });
}

/* ================= rendering ================= */
function canProceed(item){ return item.status==='correct'||item.status==='revealed'||item.status==='skipped'; }

function renderSlide(){
  if(!state.tabs[activeTab]){ activeTab=TAB_DEFS[0].id; }
  var ts = state.tabs[activeTab];
  var slides = SLIDES[activeTab];
  if(ts.idx>=slides.length||ts.idx<0) ts.idx=0;
  var idx = ts.idx;
  var slide = slides[idx];
  var item = ts.items[idx];

  var tdef=TAB_DEFS.find(function(t){return t.id===activeTab;});
  document.getElementById('spLabel').textContent = tdef.label+' · Question '+(idx+1)+' of '+slides.length;
  document.getElementById('secSub').textContent = tdef.label+' — '+tdef.sub;
  document.getElementById('spFill').style.width = Math.round(((idx)/(Math.max(slides.length-1,1)))*100)+'%';

  var h='<div class="qcard">';
  if(slide.kind==='mcq' || slide.kind==='ar'){
    h += renderChoiceBody(slide, item, idx);
  } else {
    h += renderBlankBody(slide, item, idx);
  }
  h += '<div class="feedback" id="feedbackBox"></div>';
  if(MODE==='learning' && (item.status==='correct'||item.status==='revealed')) h += solutionHTML(slide);
  h += '</div>';

  document.getElementById('wrap').innerHTML = h;
  wireSlideEvents(slide, item, idx);
  restoreFeedback(item);
  renderNavbar(item);
  updateFab();
  saveState();
}

function solutionHTML(slide){
  if(!slide.sol) return '';
  return '<div class="solution"><div class="sol-h">Solution</div>'+slide.sol.split('\n').map(function(l){ return '<div class="sol-line">'+fr(esc(l))+'</div>'; }).join('')+'</div>';
}
var LETTERS=['a','b','c','d','e','f'];
function chosenHTML(slide,item){
  var opts = slide.kind==='mcq' ? slide.opts : AR_OPTIONS;
  if(item.choice===undefined) return '';
  var ok=item.choice===slide.correct;
  var h='<div class="chosen '+(ok?'ok':'bad')+'"><b>Your answer:</b> ('+LETTERS[item.choice]+') '+fr(esc(opts[item.choice]))+(ok?' ✓':' ✗')+'</div>';
  if(!ok) h+='<div class="chosen ok"><b>Correct answer:</b> ('+LETTERS[slide.correct]+') '+fr(esc(opts[slide.correct]))+'</div>';
  return h;
}
function renderChoiceBody(slide, item, idx){
  var h='<div class="qhead"><div class="qnum">'+(idx+1)+'</div>';
  if(slide.kind==='mcq'){
    h += '<div class="qtext">'+fr(esc(slide.text))+(slide.tag?'<span class="qtag">'+esc(slide.tag)+'</span>':'')+'</div>';
  } else {
    h += '<div class="qtext"><span class="qtag" style="margin-left:0;margin-right:6px;">A / R</span>Assertion (A): '+fr(esc(slide.a))+'<br>Reason (R): '+fr(esc(slide.r))+(slide.tag?'<span class="qtag">'+esc(slide.tag)+'</span>':'')+'</div>';
  }
  h += '</div>';
  if(slide.fig) h += '<div class="fig">'+slide.fig+'</div>';
  var opts = slide.kind==='mcq' ? slide.opts : AR_OPTIONS;
  if(MODE==='quiz') h += '<div class="quiz-hint">Quiz mode — pick an option. The correct answer is revealed once you finish this tab.</div>';
  var locked = MODE==='learning' && (item.status==='correct' || item.status==='revealed');
  h += '<div class="options">';
  opts.forEach(function(opt,i){
    var cls='opt';
    if(locked){
      if(i===slide.correct) cls+=' is-correct';
      else if(item.choice===i) cls+=' is-wrong';
      cls+=' locked';
    }
    if(item.choice===i) cls+=' is-chosen';
    h += '<label class="'+cls+'"><input type="radio" name="choice" value="'+i+'" '+(item.choice===i?'checked':'')+' '+(locked?'disabled':'')+'> <span class="opt-l">('+LETTERS[i]+')</span> <span class="opt-t">'+fr(esc(opt))+'</span>'+(item.choice===i?'<span class="opt-tag">'+(locked?(i===slide.correct?'Your answer ✓':'Your answer ✗'):'Selected')+'</span>':'')+'</label>';
  });
  h += '</div>';
  if(locked) h += chosenHTML(slide,item);
  return h;
}

function renderBlankBody(slide, item, idx){
  var h='<div class="qhead"><div class="qnum">'+(idx+1)+'</div><div class="qtext">';
  if(slide.kind==='case'){ h += '<b>'+esc(slide.title)+'.</b> '+esc(slide.body); }
  else { var pp=fr(esc(slide.p)).split('\n'); h += pp[0]+pp.slice(1).map(function(x){return '<span class="datline">'+x+'</span>';}).join(''); }
  h += (slide.tag?'<span class="qtag">'+esc(slide.tag)+'</span>':'')+'</div>';
  if(slide.marks) h += '<div class="marks-pill">'+slide.marks+'</div>';
  h += '</div>';
  if(slide.fig) h += '<div class="fig">'+slide.fig+'</div>';

  var total = slide.flat.length;
  var hasExpr = slide.flat.some(function(s){ return s.expr===true; });
  var hasFrac = slide.flat.some(function(s){ return ['fv','fe','fl','fm','fi','flist'].indexOf(s.expr)>=0; });
  var blankCount=0; slide.flat.forEach(function(s){ blankCount+=Object.keys(s.a).length; });

  if(MODE==='quiz'){
    h += '<div class="step-badge">'+blankCount+' blank'+(blankCount===1?'':'s')+' in this question</div>';
    h += '<div class="quiz-hint">Quiz mode — fill in what you can. Correct answers are revealed once you finish this tab.</div>';
    if(hasFrac) h += '<div class="quiz-hint">Type fractions like <b>3/4</b> and mixed numbers like <b>2 3/4</b> (whole number, space, fraction).</div>';
    if(hasExpr) h += '<div class="quiz-hint">Type answers like <b>3x^2-2</b>, <b>e^(2x)</b>, <b>ln(x)</b>, <b>sqrt(x)</b> or <b>pi/4</b>. Fractions such as <b>6/5</b> are fine. Any equivalent form is accepted.</div>';
    h += '<div class="steps">';
    for(var qi=0; qi<total; qi++){
      var qstep = slide.flat[qi];
      var qss = item.stepStates[qi];
      if(qstep.partLabel) h += '<div class="subpart-label">'+esc(qstep.partLabel)+'</div>';
      if(qstep.orDivider) h += '<div class="or-divider">OR</div>';
      var qline = fr(qstep.t);
      Object.keys(qstep.a).forEach(function(bkey){
        var val = qss.inputs[bkey]||'';
        var inp='<input class="blank-input'+(['fv','fe','fl','fm','fi','dec'].indexOf(qstep.expr)>=0?' fr':(qstep.expr==='flist'||qstep.expr==='dlist'||qstep.expr==='glist')?' wide':qstep.expr===true?' expr':(qstep.expr==='words'||qstep.expr==='list'||qstep.expr==='expanded'||qstep.expr==='set'||qstep.expr==='primes'||qstep.expr==='trans'||qstep.expr==='rot'?' wide':''))+'" data-step="'+qi+'" data-bkey="'+bkey+'" value="'+esc(val)+'">';
        qline = qline.replace('__'+bkey+'__', inp);
      });
      if(qstep.fig) h += '<div class="fig">'+qstep.fig+'</div>';
      h += '<div class="step-line">'+qline+'</div>';
    }
    h += '</div>';
    return h;
  }

  if(hasFrac) h += '<div class="quiz-hint">Type fractions like <b>3/4</b> and mixed numbers like <b>2 3/4</b> (whole number, space, fraction).</div>';
  if(hasExpr) h += '<div class="quiz-hint">Type answers like <b>3x^2-2</b>, <b>e^(2x)</b>, <b>ln(x)</b>, <b>sqrt(x)</b> or <b>pi/4</b>. Fractions such as <b>6/5</b> are fine. Any equivalent form is accepted.</div>';
  var locked = item.status==='correct' || item.status==='revealed';
  var upto = locked ? total-1 : item.curStep;
  h += '<div class="step-badge">Step '+(Math.min(item.curStep,total-1)+1)+' of '+total+'</div>';
  h += '<div class="steps">';
  for(var i=0;i<=upto;i++){
    var step = slide.flat[i];
    var ss = item.stepStates[i];
    if(step.partLabel) h += '<div class="subpart-label">'+esc(step.partLabel)+'</div>';
    if(step.orDivider) h += '<div class="or-divider">OR</div>';
    var resolved = ss.status==='correct' || ss.status==='revealed';
    var line = fr(step.t);
    Object.keys(step.a).forEach(function(bkey){
      var fs = ss.inputs['fs_'+bkey];
      var cls = fs==='correct'?'is-correct':(fs==='wrong'?'is-wrong':'');
      var val = ss.inputs[bkey]||'';
      var dis = resolved ? 'disabled':'';
      var inp='<input class="blank-input '+cls+(['fv','fe','fl','fm','fi','dec'].indexOf(step.expr)>=0?' fr':(step.expr==='flist'||step.expr==='dlist'||step.expr==='glist')?' wide':step.expr===true?' expr':(step.expr==='words'||step.expr==='list'||step.expr==='expanded'||step.expr==='set'||step.expr==='primes'||step.expr==='trans'||step.expr==='rot'?' wide':''))+'" data-step="'+i+'" data-bkey="'+bkey+'" value="'+esc(val)+'" '+dis+'>';
      line = line.replace('__'+bkey+'__', inp);
    });
    if(step.fig) h += '<div class="fig">'+step.fig+'</div>';
    h += '<div class="step-line'+(resolved?' resolved':'')+'">'+line+'</div>';
    if(ss.status==='revealed'){
      var reveals=[];
      Object.keys(step.a).forEach(function(bkey){ reveals.push(bkey+' = '+esc(step.a[bkey])); });
      h += '<div class="reveal-note">correct: '+reveals.join(', ')+'</div>';
    }
  }
  h += '</div>';
  return h;
}

var __flash=null;
function restoreFeedback(item){
  var fb=document.getElementById('feedbackBox'); if(!fb) return;
  if(__flash){ fb.className='feedback show '+__flash.c; fb.innerHTML=__flash.h; __flash=null; return; }
  if(MODE==='quiz'){ fb.className='feedback'; fb.innerHTML=''; return; }
  if(item.status==='correct'){ fb.className='feedback show ok'; fb.innerHTML='<b>All done — correct!</b>'; }
  else if(item.status==='revealed'){ fb.className='feedback show reveal'; fb.innerHTML='<b>Answer revealed above.</b> Move on whenever you’re ready.'; }
  else if(item.status==='skipped'){ fb.className='feedback show retry'; fb.innerHTML='Skipped — you can answer it now and press <b>Check</b>, or come back later from the Question Palette.'; }
  else { fb.className='feedback'; fb.innerHTML=''; }
}

function slideIsAnswered(slide,item){
  if(slide.kind==='mcq'||slide.kind==='ar') return item.choice!==undefined;
  return item.stepStates.some(function(ss){ return Object.keys(ss.inputs).some(function(k){ return k.indexOf('fs_')!==0 && ss.inputs[k] && String(ss.inputs[k]).trim()!==''; }); });
}
function renderNavbar(item){
  var ts = state.tabs[activeTab];
  var slides = SLIDES[activeTab];
  var slide = slides[ts.idx];
  var isLast = ts.idx === slides.length-1;
  var h='';
  h += '<button class="btn" id="btnPrev" '+(ts.idx===0?'disabled':'')+'>&larr; Previous</button>';

  if(MODE==='quiz'){
    h += '<button class="btn" id="btnSkip">Skip</button>';
    h += '<span class="spacer"></span>';
    h += '<button class="btn btn-primary" id="btnNext">'+(isLast?'Finish':'Next →')+'</button>';
  } else {
    h += '<button class="btn" id="btnSkip" '+(item.status!=='unanswered'?'disabled':'')+'>Skip</button>';
    h += '<span class="spacer"></span>';
    h += '<button class="btn btn-primary" id="btnCheck" '+((item.status!=='unanswered'&&item.status!=='skipped')?'disabled':'')+'>Check</button>';
    h += '<button class="btn btn-primary" id="btnNext" '+(canProceed(item)?'':'disabled')+'>'+(isLast?'Finish':'Next →')+'</button>';
  }
  document.getElementById('navbarInner').innerHTML = h;

  document.getElementById('btnPrev').addEventListener('click', function(){ if(ts.idx>0){ ts.idx--; renderSlide(); } });

  if(MODE==='quiz'){
    document.getElementById('btnSkip').addEventListener('click', function(){
      item.status='skipped';
      advanceQuiz(ts, slides);
    });
    document.getElementById('btnNext').addEventListener('click', function(){
      item.status = slideIsAnswered(slide,item) ? 'answered' : 'unanswered';
      advanceQuiz(ts, slides);
    });
  } else {
    document.getElementById('btnSkip').addEventListener('click', function(){
      if(item.status==='unanswered'){ item.status='skipped'; renderSlide(); }
    });
    document.getElementById('btnNext').addEventListener('click', function(){
      if(!canProceed(item)) return;
      if(ts.idx < slides.length-1){ ts.idx++; ts.maxReached=Math.max(ts.maxReached, ts.idx); renderSlide(); }
      else { renderFinished(); }
    });
    document.getElementById('btnCheck').addEventListener('click', function(){ handleCheck(); });
  }
}
function advanceQuiz(ts, slides){
  if(ts.idx < slides.length-1){ ts.idx++; ts.maxReached=Math.max(ts.maxReached, ts.idx); renderSlide(); }
  else { renderFinished(); }
}

function wireSlideEvents(slide, item, idx){
  document.querySelectorAll('input[type="radio"][name="choice"]').forEach(function(r){
    r.addEventListener('change', function(){ item.choice=parseInt(r.value,10); saveState();
      document.querySelectorAll('.opt').forEach(function(l){ l.classList.remove('is-chosen'); var t=l.querySelector('.opt-tag'); if(t) t.remove(); });
      var lab=r.closest('.opt'); lab.classList.add('is-chosen'); var tg=document.createElement('span'); tg.className='opt-tag'; tg.textContent='Selected'; lab.appendChild(tg); });
  });
  document.querySelectorAll('.blank-input').forEach(function(inp){
    inp.addEventListener('input', function(){
      var si=parseInt(inp.dataset.step,10), bk=inp.dataset.bkey;
      item.stepStates[si].inputs[bk]=inp.value;
      saveState();
    });
  });
}

function handleCheck(){
  var ts = state.tabs[activeTab];
  var slide = SLIDES[activeTab][ts.idx];
  var item = ts.items[ts.idx];
  if(item.status==='skipped') item.status='unanswered';
  var fb = document.getElementById('feedbackBox');

  if(slide.kind==='mcq' || slide.kind==='ar'){
    if(item.choice===undefined){ fb.className='feedback show err'; fb.innerHTML='Please choose an option first.'; return; }
    var ok = item.choice===slide.correct;
    if(ok){
      item.status='correct'; playSuccess();
      fb.className='feedback show ok'; fb.innerHTML='<b>Correct!</b>';
    } else {
      item.attempts=(item.attempts||0)+1;
      if(item.attempts>=2){ item.status='revealed'; playReveal(); }
      else { playWrong(); fb.className='feedback show retry'; fb.innerHTML='<b>Not quite — try again</b> (attempt 1 of 2) <span class="attempts-dots"><span class="used"></span><span></span></span>'; __flash={c:'retry',h:'<b>Not quite — try again</b> (attempt 1 of 2) <span class="attempts-dots"><span class="used"></span><span></span></span>'}; }
    }
    renderSlide();
    return;
  }

  // blank / case
  var step = slide.flat[item.curStep];
  var ss = item.stepStates[item.curStep];
  var blanks = Object.keys(step.a);
  var missing = blanks.some(function(k){ return !ss.inputs[k] || String(ss.inputs[k]).trim()===''; });
  if(missing){ fb.className='feedback show err'; fb.innerHTML='Fill in every blank in this step before checking.'; return; }

  var allGood=true;
  blanks.forEach(function(k){
    var good=answerMatches(ss.inputs[k], step.a[k], step.accept, step.expr);
    ss.inputs['fs_'+k]=good?'correct':'wrong';
    if(!good) allGood=false;
  });

  if(allGood){
    ss.status='correct'; playSuccess();
    advanceStepOrFinish(item, slide);
  } else {
    ss.attempts=(ss.attempts||0)+1;
    if(ss.attempts>=2){
      ss.status='revealed'; playReveal();
      advanceStepOrFinish(item, slide);
    } else {
      playWrong();
      fb.className='feedback show retry';
      fb.innerHTML='<b>Not quite — try again</b> (attempt 1 of 2) <span class="attempts-dots"><span class="used"></span><span></span></span>'; __flash={c:'retry',h:'<b>Not quite — try again</b> (attempt 1 of 2) <span class="attempts-dots"><span class="used"></span><span></span></span>'};
      renderSlide();
      return;
    }
  }
  renderSlide();
}

function advanceStepOrFinish(item, slide){
  var total = slide.flat.length;
  var hasExpr = slide.flat.some(function(s){ return s.expr===true; });
  var hasFrac = slide.flat.some(function(s){ return ['fv','fe','fl','fm','fi','flist'].indexOf(s.expr)>=0; });
  if(item.curStep < total-1){
    item.curStep++;
  } else {
    var anyRevealed = item.stepStates.some(function(ss){ return ss.status==='revealed'; });
    item.status = anyRevealed ? 'revealed' : 'correct';
  }
}

/* ================= palette ================= */
var overlay=document.getElementById('overlay');
function statusOf(tabId,i){
  var ts=state.tabs[tabId];
  if(i>ts.maxReached) return 'locked';
  if(i===ts.idx) return 'current';
  return ts.items[i].status==='unanswered' ? 'locked' : ts.items[i].status;
}
function buildPalette(){
  var slides=SLIDES[activeTab];
  document.getElementById('paletteTitle').textContent = TAB_DEFS.find(function(t){return t.id===activeTab;}).label+' · Question palette';
  var body=document.getElementById('paletteBody');
  var html='';
  for(var i=0;i<slides.length;i++){
    html += '<div class="chip" data-status="'+statusOf(activeTab,i)+'" data-idx="'+i+'">'+(i+1)+'</div>';
  }
  body.innerHTML = html;
  body.querySelectorAll('.chip').forEach(function(chip){
    chip.addEventListener('click', function(){
      var i=parseInt(chip.dataset.idx,10);
      var ts=state.tabs[activeTab];
      if(i>ts.maxReached){ showToast('Finish the earlier questions to unlock this one.'); return; }
      ts.idx=i; closePalette(); renderSlide();
    });
  });
}
function openPalette(){ buildPalette(); overlay.classList.add('show'); }
function closePalette(){ overlay.classList.remove('show'); }
var toastTimer;
function showToast(msg){
  var t=document.getElementById('toast'); t.textContent=msg; t.classList.add('show');
  clearTimeout(toastTimer); toastTimer=setTimeout(function(){ t.classList.remove('show'); },2200);
}
document.getElementById('paletteFab').addEventListener('click', openPalette);
document.getElementById('paletteClose').addEventListener('click', closePalette);
overlay.addEventListener('click', function(e){ if(e.target===overlay) closePalette(); });

function updateFab(){
  var slides=SLIDES[activeTab];
  var done=state.tabs[activeTab].items.filter(function(it){ return it.status==='correct'||it.status==='revealed'||it.status==='skipped'; }).length;
  document.getElementById('fabBadge').textContent = done+'/'+slides.length;
}

/* ================= overall progress + finish ================= */
function updateChapterProgress(){
  var total=0, done=0;
  TAB_DEFS.forEach(function(td){
    state.tabs[td.id].items.forEach(function(it){
      total++;
      if(it.status==='correct'||it.status==='revealed'||it.status==='skipped') done++;
    });
  });
  var pct = total>0 ? Math.round((done/total)*100) : 0;
  document.getElementById('cpFill').style.width=pct+'%';
  document.getElementById('cpLabel').textContent=pct+'% complete';
}
function isSlideCorrect(tabId,i){
  var slide=SLIDES[tabId][i], item=state.tabs[tabId].items[i];
  if(slide.kind==='mcq'||slide.kind==='ar') return item.choice===slide.correct;
  return slide.flat.every(function(step,si){
    var ss=item.stepStates[si];
    return Object.keys(step.a).every(function(k){ return answerMatches(ss.inputs[k], step.a[k], step.accept, step.expr); });
  });
}
function isSlideAttempted(tabId,i){
  var slide=SLIDES[tabId][i], item=state.tabs[tabId].items[i];
  if(slide.kind==='mcq'||slide.kind==='ar') return item.choice!==undefined;
  return slide.flat.some(function(step,si){
    var ss=item.stepStates[si];
    return Object.keys(step.a).some(function(k){ return ss.inputs[k] && String(ss.inputs[k]).trim()!==''; });
  });
}
function slideLabel(slide){
  var t = slide.kind==='case' ? slide.title : (slide.kind==='ar' ? slide.a : (slide.p||slide.text||''));
  t = String(t);
  return t.length>90 ? t.slice(0,90)+'…' : t;
}
function slideAnswerText(slide, item, correctSide){
  if(slide.kind==='mcq'||slide.kind==='ar'){
    var opts = slide.kind==='mcq' ? slide.opts : AR_OPTIONS;
    if(correctSide) return '('+LETTERS[slide.correct]+') '+opts[slide.correct];
    return item.choice!==undefined ? '('+LETTERS[item.choice]+') '+opts[item.choice] : '— not attempted —';
  }
  return slide.flat.map(function(step,si){
    var ss=item.stepStates[si];
    return Object.keys(step.a).map(function(k){
      return correctSide ? step.a[k] : (ss.inputs[k] || '—');
    }).join(', ');
  }).join('  |  ');
}

function renderFinished(){
  if(MODE==='quiz'){ renderQuizResults(); return; }
  var ts=state.tabs[activeTab];
  var correct=ts.items.filter(function(i){return i.status==='correct';}).length;
  var revealed=ts.items.filter(function(i){return i.status==='revealed';}).length;
  var skipped=ts.items.filter(function(i){return i.status==='skipped';}).length;
  var h='<div class="qcard done-card"><div class="big">✨</div><h2>Tab complete</h2>';
  h+='<p style="color:var(--ink-soft);font-size:14px;">You worked through all '+ts.items.length+' questions in this tab.</p>';
  if(!ts.recorded){ ts.recorded=true; addRecord('learning', activeTab, correct, revealed, skipped, ts.items.length); }
  h+='<div class="score-pills">'+
     '<span class="score-pill" style="background:var(--success-soft);color:var(--success);">'+correct+' correct</span>'+
     '<span class="score-pill" style="background:var(--danger-soft);color:var(--danger);">'+revealed+' revealed</span>'+
     '<span class="score-pill" style="background:var(--gold-soft);color:var(--retry-text);">'+skipped+' skipped</span></div>'+
     '<button class="btn btn-primary" id="btnReview">Review from question 1</button></div>';
  document.getElementById('wrap').innerHTML=h;
  document.getElementById('navbarInner').innerHTML='';
  document.getElementById('btnReview').addEventListener('click', function(){ ts.idx=0; ts.recorded=false; renderSlide(); });
  updateChapterProgress(); saveState();
}

function renderQuizResults(){
  var ts=state.tabs[activeTab];
  var slides=SLIDES[activeTab];
  var correctCount=0, attemptedCount=0;
  var rowsHtml = slides.map(function(slide,i){
    var item=ts.items[i];
    var ok=isSlideCorrect(activeTab,i);
    var att=isSlideAttempted(activeTab,i);
    if(ok) correctCount++;
    if(att) attemptedCount++;
    var tagCls = ok?'ok':(att?'bad':'na');
    var tagText = ok?'Correct':(att?'Incorrect':'Not attempted');
    var row='<div class="review-row">';
    row+='<span class="review-tag '+tagCls+'">Q'+(i+1)+' · '+tagText+'</span>';
    row+='<div class="review-q">'+fr(esc(slideLabel(slide)))+'</div>';
    row+='<div class="review-ans"><b>Your answer:</b> '+fr(esc(slideAnswerText(slide,item,false)))+'</div>';
    if(!ok) row+='<div class="review-ans" style="color:var(--success);"><b>Correct answer:</b> '+fr(esc(slideAnswerText(slide,item,true)))+'</div>';
    if(slide.sol) row+='<details class="rev-sol"><summary>Show solution</summary>'+solutionHTML(slide)+'</details>';
    row+='</div>';
    return row;
  }).join('');

  addRecord('quiz', activeTab, correctCount, 0, 0, slides.length);
  var h='<div class="qcard done-card" style="text-align:left;">';
  h+='<div style="text-align:center;"><div class="big">🏁</div><h2>Quiz complete</h2>';
  h+='<p style="color:var(--ink-soft);font-size:14px;">'+correctCount+' / '+slides.length+' correct · '+attemptedCount+' attempted</p></div>';
  h+='<div style="margin-top:16px;">'+rowsHtml+'</div>';
  h+='<div style="text-align:center;margin-top:6px;"><button class="btn btn-primary" id="btnReview">Review from question 1</button></div>';
  h+='</div>';
  document.getElementById('wrap').innerHTML=h;
  document.getElementById('navbarInner').innerHTML='';
  document.getElementById('btnReview').addEventListener('click', function(){ ts.idx=0; renderSlide(); });
  playSuccess();
  updateChapterProgress(); saveState();
}

/* ================= mode picker ================= */
function updateModePill(){
  var btn=document.getElementById('modePill');
  if(!btn) return;
  btn.textContent = MODE==='quiz' ? '📝 Quiz Mode · switch' : '📘 Learning Sheet · switch';
}
function showChrome(show){
  document.querySelector('.tabbar').style.display = show?'':'none';
  document.querySelector('.slide-progress').style.display = show?'':'none';
  document.querySelector('.navbar').style.display = show?'':'none';
  document.getElementById('paletteFab').style.display = show?'':'none';
}
function renderModePicker(){
  showChrome(false);
  var wrap=document.getElementById('wrap');
  wrap.innerHTML =
    '<div class="mode-pick">'+
      '<div class="mode-card" data-pick="learning"><div class="mode-icon">📘</div><h3>Learning Sheet</h3>'+
      '<p>Work through each question step by step with instant feedback — two tries, then the correct value is revealed right there so you can keep moving.</p></div>'+
      '<div class="mode-card" data-pick="quiz"><div class="mode-icon">📝</div><h3>Quiz Mode</h3>'+
      '<p>Attempt every question with no hints along the way. Your score and the full answer key are shown together once you finish the tab — just like the real exam.</p></div>'+
    '</div>';
  wrap.querySelectorAll('[data-pick]').forEach(function(card){
    card.addEventListener('click', function(){
      setMode(card.dataset.pick); activeTab='theory';
      document.getElementById('modePill').hidden=false;
      updateModePill();
      showChrome(true);
      buildTabbar();
      renderSlide();
    });
  });
}
document.getElementById('modePill').addEventListener('click', function(){
  if(!appState.mode){ return; }
  setMode(appState.mode==='quiz' ? 'learning' : 'quiz');
  updateModePill();
  showChrome(true);
  buildTabbar();
  renderSlide();
});

/* ================= boot ================= */
var _origRenderSlide = renderSlide;
renderSlide = function(){ _origRenderSlide(); updateChapterProgress(); updateModePill(); };


/* ================= theory tab ================= */
function renderTheory(){
  var wrap=document.getElementById('wrap');
  wrap.innerHTML='<div class="theory">'+fr(THEORY)+'</div>';
  document.querySelector('.slide-progress').style.display='none';
  document.querySelector('.navbar').style.display='none';
  document.getElementById('paletteFab').style.display='none';
  document.getElementById('secSub').textContent='Theory — notes, key ideas and worked examples';
  wrap.querySelectorAll('[data-go]').forEach(function(b){ b.addEventListener('click',function(){ activeTab=b.dataset.go; buildTabbar(); renderSlide(); window.scrollTo({top:0,behavior:'smooth'}); }); });
  wrap.querySelectorAll('[data-jump]').forEach(function(b){ b.addEventListener('click',function(){ var t=document.getElementById(b.dataset.jump); if(t) t.scrollIntoView({behavior:'smooth',block:'start'}); }); });
}
var _rsTheory = renderSlide;
renderSlide = function(){
  if(activeTab==='theory'){ renderTheory(); buildTabbar(); updateChapterProgress(); updateModePill(); saveState(); return; }
  document.querySelector('.slide-progress').style.display='';
  document.querySelector('.navbar').style.display='';
  document.getElementById('paletteFab').style.display='';
  _rsTheory();
};


/* ================= MYP criterion report ================= */
var CRIT_COL={A:'var(--accent-text)',B:'var(--gold)',C:'#8A6FC4',D:'#2F9AA0'};
function critStats(){
  return REPORT.map(function(r){
    var tabId=r[0], slides=SLIDES[tabId], ts=state&&state.tabs[tabId];
    var c=0,w=0,n=0;
    slides.forEach(function(sl,i){
      if(!ts||!ts.items[i]){ n++; return; }
      var it=ts.items[i];
      if(MODE==='learning'){
        if(it.status==='correct') c++; else if(it.status==='revealed') w++; else n++;
      } else {
        if(isSlideCorrect(tabId,i)) c++; else if(isSlideAttempted(tabId,i)) w++; else n++;
      }
    });
    var tot=slides.length, pct=tot?Math.round(c/tot*100):0;
    var lvl=Math.round(c/Math.max(tot,1)*8);
    return {tab:tabId,letter:r[1],name:r[2],c:c,w:w,n:n,tot:tot,pct:pct,lvl:lvl};
  });
}
function arcPath(cx,cy,r,a0,a1){
  if(a1-a0>=Math.PI*2-1e-6){ return 'M'+(cx-r)+','+cy+' a'+r+','+r+' 0 1,0 '+(2*r)+',0 a'+r+','+r+' 0 1,0 '+(-2*r)+',0 Z'; }
  var x0=cx+r*Math.sin(a0), y0=cy-r*Math.cos(a0), x1=cx+r*Math.sin(a1), y1=cy-r*Math.cos(a1);
  return 'M'+cx+','+cy+' L'+x0.toFixed(2)+','+y0.toFixed(2)+' A'+r+','+r+' 0 '+((a1-a0)>Math.PI?1:0)+',1 '+x1.toFixed(2)+','+y1.toFixed(2)+' Z';
}
function pieSVG(parts,size,hole,center,sub){
  var tot=parts.reduce(function(s,p){return s+p.v;},0), cx=size/2, cy=size/2, r=size/2-4, a=0, h='';
  if(!tot){ h+='<circle cx="'+cx+'" cy="'+cy+'" r="'+r+'" style="fill:var(--paper-2);stroke:var(--rule)"/>'; }
  parts.forEach(function(p){ if(!p.v) return; var b=a+p.v/tot*Math.PI*2; h+='<path d="'+arcPath(cx,cy,r,a,b)+'" style="fill:'+p.col+';stroke:var(--card);stroke-width:2"><title>'+esc(p.label)+': '+p.v+'</title></path>'; a=b; });
  if(hole) h+='<circle cx="'+cx+'" cy="'+cy+'" r="'+(r*hole)+'" style="fill:var(--card)"/>';
  if(center) h+='<text x="'+cx+'" y="'+(cy-(sub?4:0))+'" text-anchor="middle" dominant-baseline="middle" style="fill:var(--ink);font:700 '+(size>150?22:15)+'px Fraunces,serif">'+center+'</text>';
  if(sub) h+='<text x="'+cx+'" y="'+(cy+16)+'" text-anchor="middle" style="fill:var(--ink-soft);font:600 11px \'Source Sans 3\',sans-serif">'+sub+'</text>';
  return '<svg viewBox="0 0 '+size+' '+size+'" width="'+size+'" height="'+size+'" role="img">'+h+'</svg>';
}
function band(l){ return l===0?'0':(l<=2?'1–2':(l<=4?'3–4':(l<=6?'5–6':'7–8'))); }
function renderReport(){
  var st=critStats(), totC=0, totQ=0;
  st.forEach(function(s){ totC+=s.c; totQ+=s.tot; });
  var h='<div class="theory">';
  h+='<section class="note"><h2>Chapter test report</h2><p class="lt">'+(MODE==='quiz'?'<b>Quiz mode</b> results: answers are marked when you finish each test tab.':'<b>Learning mode</b> results: a question counts as correct only if you got it without the answer being revealed. Switch to Quiz mode for an exam-style score.')+'</p>';
  h+='<div class="rep-top"><div class="rep-pie">'+pieSVG(st.map(function(s){return {v:s.c,col:CRIT_COL[s.letter],label:'Criterion '+s.letter};}),200,0.55,totC+'/'+totQ,'correct')+'</div>';
  h+='<div class="rep-legend"><div class="rep-cap">Marks earned, by criterion</div>'+st.map(function(s){ return '<div class="rep-li"><span class="sw" style="background:'+CRIT_COL[s.letter]+'"></span><b>'+s.letter+'</b>&nbsp;'+esc(s.name)+'<span class="rep-n">'+s.c+' / '+s.tot+'</span></div>'; }).join('')+'</div></div></section>';
  h+='<div class="rep-grid">'+st.map(function(s){
    return '<div class="rep-card"><div class="rep-h"><span class="crit" style="background:'+CRIT_COL[s.letter]+'">'+s.letter+'</span>'+esc(s.name)+'</div>'+
      '<div class="rep-row">'+pieSVG([{v:s.c,col:'var(--success)',label:'Correct'},{v:s.w,col:'var(--danger)',label:'Incorrect'},{v:s.n,col:'var(--locked)',label:'Not attempted'}],120,0.5,s.pct+'%')+
      '<div class="rep-stats"><div><span class="sw" style="background:var(--success)"></span>Correct <b>'+s.c+'</b></div><div><span class="sw" style="background:var(--danger)"></span>Incorrect <b>'+s.w+'</b></div><div><span class="sw" style="background:var(--locked)"></span>Not attempted <b>'+s.n+'</b></div>'+
      '<div class="rep-lvl">Indicative level <b>'+s.lvl+'</b> / 8 <span>(band '+band(s.lvl)+')</span></div></div></div>'+
      '<button class="hub-btn" data-go="'+s.tab+'">Open Test '+s.letter+' →</button></div>';
  }).join('')+'</div>';
  h+='<p class="rep-note">Indicative level = fraction of questions correct × 8, rounded. It is a practice guide only; your teacher awards the real MYP criterion levels.</p></div>';
  var wrap=document.getElementById('wrap'); wrap.innerHTML=h;
  document.querySelector('.slide-progress').style.display='none';
  document.querySelector('.navbar').style.display='none';
  document.getElementById('paletteFab').style.display='none';
  document.getElementById('secSub').textContent='Report — chapter test results by MYP criterion';
  wrap.querySelectorAll('[data-go]').forEach(function(b){ b.addEventListener('click',function(){ activeTab=b.dataset.go; buildTabbar(); renderSlide(); window.scrollTo({top:0,behavior:'smooth'}); }); });
}
var _rsReport = renderSlide;
renderSlide = function(){
  if(activeTab==='report'){ renderReport(); buildTabbar(); updateChapterProgress(); updateModePill(); saveState(); return; }
  _rsReport();
};


/* ================= skipped-question return ================= */
function firstSkippedIdx(ts){
  for(var i=0;i<ts.items.length;i++){
    var it=ts.items[i];
    if(MODE==='quiz'){ if(!isSlideAttempted(activeTab,i)) return i; }
    else if(it.status==='skipped'||it.status==='unanswered') return i;
  }
  return -1;
}
function skippedList(ts){
  var out=[]; for(var i=0;i<ts.items.length;i++){ var it=ts.items[i];
    if(MODE==='quiz' ? !isSlideAttempted(activeTab,i) : (it.status==='skipped'||it.status==='unanswered')) out.push(i); }
  return out;
}
function renderSkipGate(ts){
  var list=skippedList(ts);
  var h='<div class="qcard done-card skip-gate"><div class="big">⏭️</div><h2>You skipped '+list.length+' question'+(list.length>1?'s':'')+'</h2>'+
    '<p style="color:var(--ink-soft);font-size:14px;">Answer them now, or submit the tab as it is. Answers are marked only when you submit.</p>'+
    '<div class="skip-chips">'+list.map(function(i){ return '<button class="chip skip-go" data-i="'+i+'">Q'+(i+1)+'</button>'; }).join('')+'</div>'+
    '<div class="skip-btns"><button class="btn btn-primary" id="btnGoSkipped">Answer skipped questions</button><button class="btn" id="btnSubmitAnyway">Submit anyway</button></div></div>';
  document.getElementById('wrap').innerHTML=h;
  document.getElementById('navbarInner').innerHTML='';
  var go=function(i){ ts.idx=i; ts.maxReached=Math.max(ts.maxReached,i); renderSlide(); window.scrollTo({top:0,behavior:'smooth'}); };
  document.getElementById('btnGoSkipped').addEventListener('click',function(){ go(list[0]); });
  document.querySelectorAll('.skip-go').forEach(function(b){ b.addEventListener('click',function(){ go(parseInt(b.dataset.i,10)); }); });
  document.getElementById('btnSubmitAnyway').addEventListener('click',function(){ ts.submitOK=true; renderFinished(); ts.submitOK=false; });
  saveState();
}
var _rfSkip = renderFinished;
renderFinished = function(){
  var ts=state.tabs[activeTab];
  if(MODE==='quiz' && !ts.submitOK && skippedList(ts).length){ renderSkipGate(ts); return; }
  _rfSkip();
  if(MODE==='learning'){
    var list=skippedList(ts);
    if(list.length){
      var card=document.querySelector('.done-card');
      if(card){ var d=document.createElement('div'); d.className='skip-btns';
        d.innerHTML='<button class="btn btn-primary" id="btnGoSkipped">Attempt skipped questions ('+list.length+')</button>';
        card.appendChild(d);
        document.getElementById('btnGoSkipped').addEventListener('click',function(){ ts.idx=list[0]; ts.recorded=false; renderSlide(); window.scrollTo({top:0,behavior:'smooth'}); }); }
    }
  }
};


/* ================= approx answers (physics: within 1%) ================= */
var _amTools = answerMatches;
answerMatches = function(input,answer,accept,expr){
  if(expr==='approx'){
    var n1=parseNum(input); if(n1===null) return false;
    return [answer].concat(accept||[]).some(function(a){ var n2=parseNum(a); if(n2===null) return false; return Math.abs(n1-n2) <= Math.max(0.011*Math.abs(n2), 1e-9); });
  }
  return _amTools(input,answer,accept,expr);
};

/* ================= palette: every question already reached can be opened ================= */
statusOf = function(tabId,i){
  var ts=state.tabs[tabId];
  if(i>ts.maxReached) return 'locked';
  if(i===ts.idx) return 'current';
  var s=ts.items[i].status;
  if(s==='unanswered') return 'skipped';
  return s;
};

/* ================= on-screen keyboard ================= */
var KB={on:true, page:'num', target:null};
try{ var kbp=localStorage.getItem('sopaan-kb-pref'); if(kbp==='off') KB.on=false; }catch(e){}
function kbSave(){ try{ localStorage.setItem('sopaan-kb-pref', KB.on?'on':'off'); }catch(e){} }
var KEYS_NUM=[['7','8','9','(',')'],['4','5','6','−','/'],['1','2','3','.',','],['0',':','%','°','⌫'],['abc','←','→','Clear','Done']];
var KEYS_FRAC=[['7','8','9','/'],['4','5','6','−'],['1','2','3','space'],['0',',','⌫','Clear'],['abc','←','→','Done']];
var KEYS_ALG=[['7','8','9','x','y','n'],['4','5','6','+','−','a'],['1','2','3','×','÷','b'],['0','.','(',')','^','²'],['/','π','|','t','⌫','Clear'],['abc','←','→','Done']];
function kbLayoutFor(inp){ try{ var ts=state.tabs[activeTab], sl=SLIDES[activeTab][ts.idx], stp=sl.flat[parseInt(inp.dataset.step,10)]; var m=stp.expr, key=String(stp.a[inp.dataset.bkey]||'');
  if(m==='words'||m==='glist'||m==='angle') return 'abc'; if(m===true||m==='pow'||m==='primes') return 'alg';
  if(['fv','fe','fl','fm','fi','flist'].indexOf(m)>=0) return 'frac'; if(m==='dec'||m==='approx'||m==='dlist'||m==='set'||m==='coord'||m==='list'||m==='time') return 'num';
  if(/^[\-−]?\d+ \d+\/\d+$/.test(key)||/^[\-−]?\d+\/\d+$/.test(key)) return 'frac'; if(/[a-df-z]/i.test(key.replace(/pi/gi,''))) return /\d/.test(key)?'alg':'abc'; return 'num'; }catch(e){ return 'num'; } }
var KEYS_CALC=[['7','8','9','x','(',')'],['4','5','6','+','−','^'],['1','2','3','×','/','²'],['0','.','e','eˣ','√','ln'],['sin','cos','tan','t','⌫','Clear'],['sec','csc','cot','π','θ','∛'],['abc','←','→','Done']];
var KEYS_ABC=[['q','w','e','r','t','y','u','i','o','p'],['a','s','d','f','g','h','j','k','l','-'],['z','x','c','v','b','n','m',',',':','/'],['123','space','←','→','⌫','Done']];
function kbBuild(){
  var el=document.getElementById('vkb'); if(!el){ el=document.createElement('div'); el.id='vkb'; el.className='vkb'; document.body.appendChild(el);
    el.addEventListener('pointerdown',function(e){ var b=e.target.closest('button[data-k]'); e.preventDefault(); if(b) kbPress(b.dataset.k); });
    el.addEventListener('mousedown',function(e){ e.preventDefault(); }); }
  var rows={num:KEYS_NUM,frac:KEYS_FRAC,alg:KEYS_ALG,abc:KEYS_ABC,calc:KEYS_CALC}[KB.page]||KEYS_NUM;
  el.innerHTML='<div class="vkb-top"><span>⌨️ Keyboard</span><button data-k="device" class="vkb-link">Use device keyboard</button></div>'+
    rows.map(function(r){ return '<div class="vkb-row">'+r.map(function(k){
      var cls='vkb-k'+(/^(abc|123|Done|Clear|⌫|←|→|space)$/.test(k)?' fn':'')+(k==='Done'?' done':'');
      return '<button type="button" class="'+cls+'" data-k="'+k+'">'+(k==='space'?'space':k)+'</button>'; }).join('')+'</div>'; }).join('');
  return el;
}
function kbShow(inp){ KB.target=inp; KB.home=kbLayoutFor(inp); KB.page=KB.home; if(!KB.on) return; var cp=document.getElementById('calcPanel'); if(cp&&cp.classList.contains('show')) return; var el=kbBuild(); var nb=document.querySelector('.navbar'); el.style.bottom=(nb?nb.getBoundingClientRect().height:0)+'px'; el.classList.add('show'); document.body.classList.add('kb-open'); setTimeout(function(){ var r=inp.getBoundingClientRect(), top=el.getBoundingClientRect().top; if(r.bottom>top-12) window.scrollBy({top:r.bottom-top+60,behavior:'smooth'}); else if(r.top<60) window.scrollBy({top:r.top-80,behavior:'smooth'}); },30); }
function kbHide(){ var el=document.getElementById('vkb'); if(el) el.classList.remove('show'); document.body.classList.remove('kb-open'); }
function kbInsert(s){
  var t=KB.target; if(!t||t.disabled) return;
  var a=t.selectionStart==null?t.value.length:t.selectionStart, b=t.selectionEnd==null?a:t.selectionEnd;
  t.value=t.value.slice(0,a)+s+t.value.slice(b); var p=a+s.length; try{ t.setSelectionRange(p,p); }catch(e){}
  t.dispatchEvent(new Event('input',{bubbles:true}));
}
function kbPress(k){
  var t=KB.target; if(k==='device'){ KB.on=false; kbSave(); kbHide(); document.querySelectorAll('.blank-input').forEach(function(i){ i.removeAttribute('inputmode'); }); if(t){ t.blur(); setTimeout(function(){ t.focus(); },50); } showToast('Device keyboard on. Tap ⌨️ on any blank to bring the on-screen keyboard back.'); return; }
  if(k==='Done'){ kbHide(); if(t) t.blur(); return; }
  if(k==='abc'||k==='123'){ KB.page=(k==='abc')?'abc':(KB.home&&KB.home!=='abc'?KB.home:'num'); kbBuild(); return; }
  if(!t) return;
  if(k==='⌫'){ var a=t.selectionStart, b=t.selectionEnd; if(a===b&&a>0){ t.value=t.value.slice(0,a-1)+t.value.slice(b); try{t.setSelectionRange(a-1,a-1);}catch(e){} } else { t.value=t.value.slice(0,a)+t.value.slice(b); try{t.setSelectionRange(a,a);}catch(e){} } t.dispatchEvent(new Event('input',{bubbles:true})); return; }
  if(k==='Clear'){ t.value=''; t.dispatchEvent(new Event('input',{bubbles:true})); return; }
  if(k==='←'||k==='→'){ var p=(t.selectionStart||0)+(k==='←'?-1:1); p=Math.max(0,Math.min(t.value.length,p)); try{t.setSelectionRange(p,p);}catch(e){} return; }
  var map={'−':'-','space':' '}; kbInsert(map[k]!==undefined?map[k]:k);
}
function kbWire(){
  document.querySelectorAll('.blank-input').forEach(function(inp){
    if(inp.dataset.kb) return; inp.dataset.kb='1';
    if(KB.on) inp.setAttribute('inputmode','none');
    inp.addEventListener('focus',function(){ kbShow(inp); });
    var btn=document.createElement('button'); btn.type='button'; btn.className='kb-toggle'; btn.title='On-screen keyboard'; btn.textContent='⌨️'; btn.tabIndex=-1;
    btn.addEventListener('mousedown',function(e){ e.preventDefault(); });
    btn.addEventListener('click',function(){ KB.on=true; kbSave(); document.querySelectorAll('.blank-input').forEach(function(i){ i.setAttribute('inputmode','none'); }); inp.focus(); kbShow(inp); });
    if(!inp.disabled) inp.insertAdjacentElement('afterend',btn);
  });
}
document.addEventListener('focusout',function(e){ setTimeout(function(){ var a=document.activeElement; if(!a||!a.classList||!a.classList.contains('blank-input')){ if(!document.querySelector('#vkb:hover')) kbHide(); } },120); });

/* ================= calculator ================= */
var CALC={expr:'', ans:0};
function calcEval(src){
  var s=String(src).replace(/×/g,'*').replace(/÷/g,'/').replace(/−/g,'-').replace(/π/g,'(PI)').replace(/Ans/g,'('+CALC.ans+')').replace(/\^/g,'**').replace(/√\(/g,'sqrt(').replace(/²/g,'**2').replace(/E/g,'*10**');
  s=s.replace(/(^|[(*\/+\-,])-/g,'$1(-1)*');
  if(/[^0-9+\-*/().,a-z A-Z]/.test(s)) throw 0;
  var ok=s.replace(/sin|cos|tan|asin|acos|atan|sqrt|log|ln|PI|abs/g,''); if(/[a-zA-Z]/.test(ok)) throw 0;
  var f=new Function('sin','cos','tan','asin','acos','atan','sqrt','log','ln','PI','abs','return ('+s+');');
  var d=Math.PI/180;
  var v=f(function(x){return Math.sin(x*d);},function(x){return Math.cos(x*d);},function(x){return Math.tan(x*d);},
    function(x){return Math.asin(x)/d;},function(x){return Math.acos(x)/d;},function(x){return Math.atan(x)/d;},Math.sqrt,Math.log10,Math.log,Math.PI,Math.abs);
  if(typeof v!=='number'||!isFinite(v)) throw 0; return v;
}
function fmtNum(v){ if(Math.abs(v)>=1e10||(Math.abs(v)<1e-6&&v!==0)) return v.toExponential(6).replace(/\.?0+e/,'e'); return String(parseFloat(v.toPrecision(10))); }
var CKEYS=[['sin(','cos(','tan(','√(','^','²'],['asin(','acos(','atan(','(',')','π'],['7','8','9','÷','⌫','AC'],['4','5','6','×','E','Ans'],['1','2','3','−','(−)','Insert'],['0','.','=','+']];
function openCalc(){
  var p=document.getElementById('calcPanel');
  if(!p){ p=document.createElement('div'); p.id='calcPanel'; p.className='tool-panel calc';
    p.innerHTML='<div class="tp-head"><b>🧮 Calculator</b><span class="tp-note">degrees · tap a blank, then Insert</span><button class="tp-x" data-c="close">✕</button></div>'+
      '<div class="calc-disp"><div class="calc-expr" id="calcExpr"></div><div class="calc-res" id="calcRes">0</div></div>'+
      '<div class="calc-keys">'+CKEYS.map(function(r){ return r.map(function(k){ return '<button type="button" data-c="'+k+'" class="'+(k==='='?'eq':(/^(AC|⌫|Insert)$/.test(k)?'fn':''))+'">'+({'sin(':'sin','cos(':'cos','tan(':'tan','asin(':'sin⁻¹','acos(':'cos⁻¹','atan(':'tan⁻¹','√(':'√'}[k]||k)+'</button>'; }).join(''); }).join('')+'</div>';
    document.body.appendChild(p);
    p.addEventListener('mousedown',function(e){ if(e.target.closest('button')) e.preventDefault(); });
    p.addEventListener('click',function(e){ var b=e.target.closest('button[data-c]'); if(!b) return; calcKey(b.dataset.c); });
  }
  kbHide(); var nb=document.querySelector('.navbar'); p.style.bottom=((nb?nb.getBoundingClientRect().height:0)+8)+'px'; p.classList.add('show'); document.body.classList.add('calc-open'); calcShow();
}
function calcShow(res){ document.getElementById('calcExpr').textContent=CALC.expr||' '; if(res!==undefined) document.getElementById('calcRes').textContent=res; }
function calcKey(k){
  if(k==='close'){ document.getElementById('calcPanel').classList.remove('show'); document.body.classList.remove('calc-open'); return; }
  if(k==='AC'){ CALC.expr=''; calcShow('0'); return; }
  if(k==='⌫'){ CALC.expr=CALC.expr.replace(/(asin\(|acos\(|atan\(|sin\(|cos\(|tan\(|√\(|Ans|.)$/,''); calcShow(); return; }
  if(k==='='){ try{ var v=calcEval(CALC.expr); CALC.ans=v; calcShow(fmtNum(v)); }catch(e){ calcShow('Error'); } return; }
  if(k==='(−)'){ CALC.expr+='−'; calcShow(); return; }
  if(k==='Insert'){ var r=document.getElementById('calcRes').textContent; if(KB.target && !KB.target.disabled && r!=='Error'){ KB.target.value=r; KB.target.dispatchEvent(new Event('input',{bubbles:true})); showToast('Inserted '+r+' into the blank.'); } else showToast('Tap a blank first, then press Insert.'); return; }
  CALC.expr+=k; calcShow();
}

/* ================= Desmos ================= */
var DESMOS_KEY='dcb31709b452b1cf9dc26972add0fda6', desmosCalc=null, desmosLoading=false;
function openDesmos(exprs){
  var p=document.getElementById('desmosPanel');
  if(!p){ p=document.createElement('div'); p.id='desmosPanel'; p.className='tool-panel desmos';
    p.innerHTML='<div class="tp-head"><b>📈 Desmos graphing calculator</b><button class="tp-x" id="desmosReset">Reset graph</button><button class="tp-x" id="desmosClose">✕</button></div><div id="desmosBox"><div class="desmos-msg">Loading Desmos…</div></div>';
    document.body.appendChild(p);
    document.getElementById('desmosClose').addEventListener('click',function(){ p.classList.remove('show'); });
    document.getElementById('desmosReset').addEventListener('click',function(){ if(desmosCalc) desmosSet(p._exprs||[]); });
  }
  p._exprs=exprs||[]; p.classList.add('show');
  if(window.Desmos){ desmosInit(); desmosSet(p._exprs); return; }
  if(desmosLoading) return; desmosLoading=true;
  var sc=document.createElement('script'); sc.src='https://www.desmos.com/api/v1.9/calculator.js?apiKey='+DESMOS_KEY;
  sc.onload=function(){ desmosInit(); desmosSet(p._exprs); };
  sc.onerror=function(){ desmosLoading=false; document.getElementById('desmosBox').innerHTML='<div class="desmos-msg">Desmos needs an internet connection. <a href="https://www.desmos.com/calculator" target="_blank" rel="noopener">Open Desmos in a new tab</a>.</div>'; };
  document.head.appendChild(sc);
}
function desmosInit(){ if(desmosCalc) return; var box=document.getElementById('desmosBox'); box.innerHTML=''; desmosCalc=Desmos.GraphingCalculator(box,{expressionsCollapsed:false,settingsMenu:false,border:false,degreeMode:true}); }
function desmosSet(exprs){ if(!desmosCalc) return; desmosCalc.setBlank(); (exprs||[]).forEach(function(e,i){ if(typeof e==='string') desmosCalc.setExpression({id:'e'+i,latex:e}); else desmosCalc.setExpression(Object.assign({id:'e'+i},e)); }); }

/* ================= toolbar on each question ================= */
var _rsTools = renderSlide;
renderSlide = function(){
  _rsTools();
  kbHide();
  if(activeTab==='theory'||activeTab==='report') return;
  var ts=state.tabs[activeTab]; if(!ts) return;
  var slide=SLIDES[activeTab][ts.idx], card=document.querySelector('#wrap .qcard');
  if(card && slide && slide.tools && slide.tools.length && !card.querySelector('.tool-bar')){
    var bar=document.createElement('div'); bar.className='tool-bar';
    bar.innerHTML=(slide.tools.indexOf('calc')>=0?'<button type="button" class="tool-btn" data-t="calc">🧮 Calculator</button>':'')+
                  (slide.tools.indexOf('desmos')>=0?'<button type="button" class="tool-btn" data-t="desmos">📈 Desmos graph</button>':'');
    card.insertBefore(bar, card.firstChild);
    bar.addEventListener('click',function(e){ var b=e.target.closest('[data-t]'); if(!b) return; if(b.dataset.t==='calc') openCalc(); else openDesmos(slide.desmos||[]); });
  }
  kbWire();
};



/* ================= signed fractions in text: {−3/4}, {3/−4}, {−2 1/3}, {p/q} ================= */
fr = function(s){ return String(s).replace(/&lt;(\/?)(b|sup|sub|i)>/g,'<$1$2>')
  .replace(/\{([−-]?\d+) (\d+)\/(\d+)\}/g,'<span class="mx">$1<span class="fq"><span>$2</span><span>$3</span></span></span>')
  .replace(/\{([−-]?[A-Za-z0-9]+)\/([−-]?[A-Za-z0-9]+)\}/g,'<span class="fq"><span>$1</span><span>$2</span></span>'); };
/* ================= BMA badge → main page of this sheet (theory hub) ================= */
(function(){
  var c=document.querySelector('.brand .crest'); if(!c) return;
  var a=document.createElement('button'); a.type='button'; a.className='crest crest-home'; a.title='Back to the main page (theory notes)'; a.setAttribute('aria-label','Main page');
  a.innerHTML='<img src="data:image/png;base64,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" alt="Brain and Mind"><span class="crest-h">⌂</span>'; c.parentNode.replaceChild(a,c);
  a.addEventListener('click',function(){
    if(!student||!MODE){ window.scrollTo({top:0,behavior:'smooth'}); return; }
    if(typeof kbHide==='function') kbHide(); if(typeof SP!=='undefined'&&SP.on) spToggle(false);
    var cp=document.getElementById('calcPanel'); if(cp) cp.classList.remove('show'); document.body.classList.remove('calc-open');
    activeTab = (typeof THEORY!=='undefined') ? 'theory' : TAB_DEFS[0].id;
    buildTabbar(); renderSlide(); window.scrollTo({top:0,behavior:'smooth'});
  });
})();

/* ================= session clock: starts at sign-in and keeps running ================= */
var CLK={t0:null};
(function(){
  var row=document.querySelector('.brand .brand-row'); if(!row) return;
  var d=document.createElement('div'); d.className='bmasw off'; d.id='swBox'; d.title='Time since you signed in';
  d.innerHTML='<span class="bmasw-ic">⏱</span><span class="bmasw-t" id="swT">00:00</span>';
  row.appendChild(d); setInterval(swTick,1000);
})();
function swFmt(s){ s=Math.floor(s||0); var h=Math.floor(s/3600), m=Math.floor(s%3600/60), x=s%60; return (h?h+':'+String(m).padStart(2,'0'):String(m).padStart(2,'0'))+':'+String(x).padStart(2,'0'); }
function swTick(){
  var box=document.getElementById('swBox'); if(!box) return;
  if(student && !CLK.t0) CLK.t0=Date.now();
  if(!student) CLK.t0=null;
  box.classList.toggle('off',!CLK.t0);
  document.getElementById('swT').textContent = CLK.t0 ? swFmt((Date.now()-CLK.t0)/1000) : '00:00';
}
function swTab(){ try{ if(!state||!state.tabs||activeTab==='theory'||activeTab==='report') return null; return state.tabs[activeTab]||null; }catch(e){ return null; } }
var _rsSW = renderSlide;
renderSlide = function(){ _rsSW(); swTick(); };
var _rfSW = renderFinished;
renderFinished = function(){ _rfSW(); var done=document.querySelector('#wrap .done-card'); if(CLK.t0 && done && !done.querySelector('.bmasw-done')){ var p=document.createElement('p'); p.className='bmasw-done'; p.textContent='⏱ Time since sign-in: '+swFmt((Date.now()-CLK.t0)/1000); var h2=done.querySelector('h2'); if(h2) h2.insertAdjacentElement('afterend',p); else done.appendChild(p); } };

/* ================= scratchpad (Khan-style, 4 pens) ================= */
var SP={on:false, draw:true, color:'ink', size:3, erase:false, store:{}, key:null, cv:null, ctx:null, down:false, last:null};
var SP_COL={ink:null, blue:'#2563EB', red:'#DC2626', green:'#16A34A'};
function spInk(){ return getComputedStyle(document.documentElement).getPropertyValue('--ink').trim()||'#211E1A'; }
function spKey(){ var ts=swTab(); return ts ? (MODE+'|'+activeTab+'|'+ts.idx) : null; }
function spBuild(){
  if(SP.cv) return;
  var cv=document.createElement('canvas'); cv.id='spCanvas'; cv.className='sp-canvas'; document.body.appendChild(cv);
  var bar=document.createElement('div'); bar.id='spBar'; bar.className='sp-bar';
  bar.innerHTML='<span class="sp-lbl">✏️ Scratchpad</span>'+
    ['ink','blue','red','green'].map(function(c){ return '<button type="button" class="sp-pen" data-c="'+c+'" title="'+(c==='ink'?'black':c)+' pen"><i style="background:'+(c==='ink'?'var(--ink)':SP_COL[c])+'"></i></button>'; }).join('')+
    '<button type="button" class="sp-tool" data-t="erase" title="Eraser">🧽</button><button type="button" class="sp-tool" data-t="size" title="Pen size">●</button><button type="button" class="sp-tool" data-t="scroll" title="Pause drawing to scroll or answer">✋</button>'+
    '<button type="button" class="sp-tool" data-t="clear" title="Clear page">🗑</button><button type="button" class="sp-tool" data-t="close" title="Close scratchpad">✕</button>';
  document.body.appendChild(bar);
  bar.addEventListener('click',function(e){ var b=e.target.closest('button'); if(!b) return;
    if(b.dataset.c){ SP.color=b.dataset.c; SP.erase=false; SP.draw=true; }
    else if(b.dataset.t==='erase'){ SP.erase=true; SP.draw=true; }
    else if(b.dataset.t==='size'){ SP.size = SP.size===3?6:(SP.size===6?1.5:3); b.textContent = SP.size===6?'⬤':(SP.size===1.5?'·':'●'); }
    else if(b.dataset.t==='scroll'){ SP.draw=!SP.draw; }
    else if(b.dataset.t==='clear'){ spClear(); }
    else if(b.dataset.t==='close'){ spToggle(false); return; }
    spUI(); });
  SP.cv=cv; SP.ctx=cv.getContext('2d');
  cv.addEventListener('pointerdown',function(e){ if(!SP.draw) return; e.preventDefault(); cv.setPointerCapture(e.pointerId); SP.down=true; SP.last=spPt(e); spDot(SP.last); });
  cv.addEventListener('pointermove',function(e){ if(!SP.down) return; e.preventDefault(); var p=spPt(e); spLine(SP.last,p); SP.last=p; });
  var up=function(){ if(SP.down){ SP.down=false; spSave(); } };
  cv.addEventListener('pointerup',up); cv.addEventListener('pointercancel',up); cv.addEventListener('pointerleave',up);
  window.addEventListener('resize',function(){ if(SP.on) spFit(true); });
}
function spPt(e){ var r=SP.cv.getBoundingClientRect(); return {x:e.clientX-r.left, y:e.clientY-r.top}; }
function spStyle(){ var c=SP.ctx; c.lineCap='round'; c.lineJoin='round'; c.globalCompositeOperation=SP.erase?'destination-out':'source-over'; c.strokeStyle=c.fillStyle=(SP.color==='ink'?spInk():SP_COL[SP.color]); c.lineWidth=SP.erase?22:SP.size; }
function spDot(p){ spStyle(); var c=SP.ctx; c.beginPath(); c.arc(p.x,p.y,(SP.erase?11:SP.size/2),0,Math.PI*2); c.fill(); }
function spLine(a,b){ spStyle(); var c=SP.ctx; c.beginPath(); c.moveTo(a.x,a.y); c.lineTo(b.x,b.y); c.stroke(); }
function spSave(){ if(SP.key&&SP.cv){ try{ SP.store[SP.key]=SP.cv.toDataURL(); }catch(e){} } }
function spClear(){ if(!SP.ctx) return; SP.ctx.save(); SP.ctx.setTransform(1,0,0,1,0,0); SP.ctx.clearRect(0,0,SP.cv.width,SP.cv.height); SP.ctx.restore(); if(SP.key) delete SP.store[SP.key]; }
function spFit(keep){
  var wrap=document.getElementById('wrap'); if(!wrap||!SP.cv) return;
  var r=wrap.getBoundingClientRect(), top=r.top+window.scrollY, h=Math.max(wrap.scrollHeight, window.innerHeight-r.top)+40, w=document.documentElement.clientWidth;
  var old=keep&&SP.key?SP.store[SP.key]:null, dpr=window.devicePixelRatio||1;
  SP.cv.style.top=top+'px'; SP.cv.style.left='0px'; SP.cv.style.width=w+'px'; SP.cv.style.height=h+'px';
  SP.cv.width=Math.round(w*dpr); SP.cv.height=Math.round(h*dpr); SP.ctx.setTransform(dpr,0,0,dpr,0,0);
  if(old){ var im=new Image(); im.onload=function(){ SP.ctx.save(); SP.ctx.setTransform(1,0,0,1,0,0); SP.ctx.drawImage(im,0,0); SP.ctx.restore(); }; im.src=old; }
}
function spLoad(){ spSave(); SP.key=spKey(); spFit(false); var d=SP.key&&SP.store[SP.key]; if(d){ var im=new Image(); im.onload=function(){ SP.ctx.save(); SP.ctx.setTransform(1,0,0,1,0,0); SP.ctx.drawImage(im,0,0); SP.ctx.restore(); }; im.src=d; } }
function spUI(){
  var bar=document.getElementById('spBar'); if(!bar) return;
  bar.querySelectorAll('.sp-pen').forEach(function(b){ b.classList.toggle('on', !SP.erase && SP.draw && b.dataset.c===SP.color); });
  bar.querySelector('[data-t=erase]').classList.toggle('on', SP.erase && SP.draw);
  bar.querySelector('[data-t=scroll]').classList.toggle('on', !SP.draw);
  SP.cv.classList.toggle('passive', !SP.draw);
  var fb=document.getElementById('spFab'); if(fb) fb.classList.toggle('on',SP.on);
}
function spToggle(on){
  spBuild(); SP.on=(on===undefined)?!SP.on:on;
  document.body.classList.toggle('sp-open',SP.on); SP.cv.style.display=SP.on?'block':'none'; document.getElementById('spBar').style.display=SP.on?'flex':'none';
  if(SP.on){ SP.draw=true; SP.erase=false; spLoad(); if(typeof kbHide==='function') kbHide(); } else { spSave(); }
  spUI();
}
(function(){ var f=document.createElement('button'); f.type='button'; f.id='spFab'; f.className='sp-fab'; f.innerHTML='✏️ <span>Scratchpad</span>'; f.title='Open a scratchpad to write your working'; f.addEventListener('click',function(){ spToggle(); }); document.body.appendChild(f); })();
var _rsSP = renderSlide;
renderSlide = function(){ _rsSP(); var fab=document.getElementById('spFab'); var q=!!swTab(); if(fab) fab.style.display=q?'':'none'; if(!q && SP.on) spToggle(false); if(SP.on) setTimeout(spLoad,30); };


/* ================= v4: attempt classification ================= */
function v4Class(item){
  if(!item) return 'un';
  if(item.status==='skipped') return 'sk';
  if(item.status==='unanswered') return 'un';
  if(item.stepStates){ // step question
    if(item.status!=='correct' && item.status!=='revealed') return 'un';
    if(item.status==='revealed' || item.stepStates.some(function(s){return s.status==='revealed';})) return 'w';
    return item.stepStates.some(function(s){return (s.attempts||0)>0;}) ? 'c2' : 'c1';
  }
  if(item.status==='revealed') return 'w';
  if(item.status==='correct') return (item.attempts||0)>0 ? 'c2' : 'c1';
  if(item.status==='wrong'||item.status==='incorrect') return 'w';
  return 'un';
}
function v4Counts(items){ var c={n:items.length,c1:0,c2:0,w:0,sk:0,un:0}; items.forEach(function(it){ c[v4Class(it)]++; }); return c; }

/* ================= v4: My record with attempt columns ================= */
renderRecord = function(){
  showChrome(false);
  var tabLabel=function(id){ var t=TAB_DEFS.find(function(x){return x.id===id;}); return t?t.label:id; };
  var title=(document.querySelector('.chapter-title')||{}).textContent||'';
  var h='<div class="rec-card"><h2>'+esc(student.name)+'’s record</h2><p class="rec-empty" style="margin:0 0 12px;">Roll '+esc(student.roll)+(title?' · '+esc(title):'')+'</p>';
  var st=appState.learning;
  h+='<h3>📘 Learning Sheet — attempts</h3><p class="v4leg"><b>1st ✓</b> correct on the first attempt · <b>2nd ✓</b> correct on the second attempt · <b>Wrong</b> still wrong after two attempts (answer revealed) · <b>Skip</b> skipped<span class="v4left"> · <b>Left</b> not done yet</span></p>';
  if(!st){ h+='<p class="rec-empty">Not started yet.</p>'; }
  else {
    var T={n:0,c1:0,c2:0,w:0,sk:0,un:0};
    h+='<div class="rec-table-wrap"><table class="rec-table v4rec"><thead><tr><th>Sheet</th><th>Qs</th><th>1st ✓</th><th>2nd ✓</th><th>Wrong</th><th>Skip</th><th class="v4left">Left</th></tr></thead><tbody>';
    TAB_DEFS.forEach(function(td){ var tt=st.tabs[td.id]; if(!tt||!tt.items||!tt.items.length) return; var c=v4Counts(tt.items);
      ['n','c1','c2','w','sk','un'].forEach(function(k){ T[k]+=c[k]; });
      h+='<tr><td>'+td.label+'</td><td>'+c.n+'</td><td class="v4g">'+c.c1+'</td><td class="v4o">'+c.c2+'</td><td class="v4r">'+c.w+'</td><td>'+c.sk+'</td><td class="v4left">'+c.un+'</td></tr>'; });
    h+='<tr class="v4tot"><td>Total</td><td>'+T.n+'</td><td class="v4g">'+T.c1+'</td><td class="v4o">'+T.c2+'</td><td class="v4r">'+T.w+'</td><td>'+T.sk+'</td><td class="v4left">'+T.un+'</td></tr>';
    h+='</tbody></table></div>';
    var doneN=T.c1+T.c2+T.w; if(doneN){ h+='<p class="v4sum">Of '+doneN+' questions answered: <b>'+Math.round(T.c1/doneN*100)+'%</b> right first time, <b>'+Math.round(T.c2/doneN*100)+'%</b> right on the second try, <b>'+Math.round(T.w/doneN*100)+'%</b> still wrong after two tries.</p>'; }
  }
  var q=appState.quiz;
  h+='<h3>📝 Quiz Mode</h3>';
  if(!q){ h+='<p class="rec-empty">Not started yet.</p>'; }
  else {
    h+='<div class="rec-table-wrap"><table class="rec-table v4rec"><thead><tr><th>Sheet</th><th>Qs</th><th>Status</th><th>Correct</th><th>Wrong</th></tr></thead><tbody>';
    TAB_DEFS.forEach(function(td){ var tt=q.tabs[td.id]; if(!tt||!tt.items||!tt.items.length) return; var n=tt.items.length, cor=0, att=0;
      tt.items.forEach(function(it){ if(it.status!=='unanswered'||it.choice!==undefined) att++; });
      var rec=records.filter(function(r){ return r.mode==='quiz'&&r.tab===td.id; })[0];
      if(rec){ cor=rec.correct; att=Math.max(att,rec.total); }
      h+='<tr><td>'+td.label+'</td><td>'+n+'</td><td>'+(rec?'Finished':att+' / '+n)+'</td><td class="v4g">'+(rec?cor:'—')+'</td><td class="v4r">'+(rec?(rec.total-cor):'—')+'</td></tr>'; });
    h+='</tbody></table></div>';
  }
  h+='</div><div class="rec-card"><h3>Finished sheets (latest first)</h3>';
  if(!records.length){ h+='<p class="rec-empty">No sheets finished yet. Each time you finish a sheet, your score is recorded here.</p>'; }
  else {
    h+='<div class="rec-table-wrap"><table class="rec-table v4rec"><thead><tr><th>When</th><th>Mode</th><th>Sheet</th><th>Score</th><th>1st ✓</th><th>2nd ✓</th><th>Wrong</th></tr></thead><tbody>';
    records.forEach(function(r){ h+='<tr><td>'+fmtDate(r.at)+'</td><td>'+(r.mode==='quiz'?'Quiz':'Learning')+'</td><td>'+tabLabel(r.tab)+'</td><td>'+r.correct+' / '+r.total+'</td><td>'+(r.c1!=null?r.c1:'—')+'</td><td>'+(r.c2!=null?r.c2:'—')+'</td><td>'+(r.w!=null?r.w:(r.mode==='quiz'?r.total-r.correct:'—'))+'</td></tr>'; });
    h+='</tbody></table></div>';
  }
  h+='</div><button class="btn btn-primary" id="btnBack">'+(MODE?'Back to practice':'Choose a mode')+'</button>';
  document.getElementById('wrap').innerHTML=h;
  document.getElementById('btnBack').addEventListener('click', function(){ if(MODE){ showChrome(true); buildTabbar(); renderSlide(); } else renderModePicker(); });
  window.scrollTo({top:0});
};
var _v4add = addRecord;
addRecord = function(mode, tabId, correct, revealed, skipped, total){
  _v4add(mode, tabId, correct, revealed, skipped, total);
  try{ if(mode==='learning'&&records[0]){ var c=v4Counts(state.tabs[tabId].items); records[0].c1=c.c1; records[0].c2=c.c2; records[0].w=c.w; saveState(); } }catch(e){}
};

/* ================= v4: celebration ================= */
function v4Cracker(){
  var ctx=ensureAudio(); if(!ctx) return; try{ if(ctx.state==='suspended') ctx.resume(); }catch(e){}
  var now=ctx.currentTime;
  function pop(t, vol, dur, hp){
    var len=Math.floor(ctx.sampleRate*dur), buf=ctx.createBuffer(1,len,ctx.sampleRate), d=buf.getChannelData(0);
    for(var i=0;i<len;i++){ d[i]=(Math.random()*2-1)*Math.pow(1-i/len,3); }
    var src=ctx.createBufferSource(); src.buffer=buf;
    var f=ctx.createBiquadFilter(); f.type='highpass'; f.frequency.value=hp;
    var g=ctx.createGain(); g.gain.setValueAtTime(vol,t); g.gain.exponentialRampToValueAtTime(0.001,t+dur);
    src.connect(f); f.connect(g); g.connect(ctx.destination); src.start(t); src.stop(t+dur+0.02);
  }
  pop(now,0.9,0.35,300);                                   // big bang
  for(var k=0;k<14;k++){ pop(now+0.35+Math.random()*1.3, 0.25+Math.random()*0.35, 0.05+Math.random()*0.08, 1500+Math.random()*2500); } // crackles
  [523.25,659.25,783.99,1046.5].forEach(function(fq,i){ var o=ctx.createOscillator(), g=ctx.createGain(); o.type='triangle'; o.frequency.value=fq;
    var t=now+0.15+i*0.12; g.gain.setValueAtTime(0.0001,t); g.gain.exponentialRampToValueAtTime(0.18,t+0.03); g.gain.exponentialRampToValueAtTime(0.001,t+0.5);
    o.connect(g); g.connect(ctx.destination); o.start(t); o.stop(t+0.55); });
}
function v4Confetti(){
  var cv=document.createElement('canvas'); cv.className='v4conf'; document.body.appendChild(cv);
  var W=cv.width=window.innerWidth*(window.devicePixelRatio||1), H=cv.height=window.innerHeight*(window.devicePixelRatio||1), s=(window.devicePixelRatio||1);
  var ctx=cv.getContext('2d'), cols=['#e8b13a','#d9534f','#2e86de','#27ae60','#9b59b6','#f39c12','#1abc9c','#ff6b9a'], P=[];
  function burst(x,y,n){ for(var i=0;i<n;i++){ var a=Math.random()*Math.PI*2, v=(4+Math.random()*9)*s;
    P.push({x:x,y:y,vx:Math.cos(a)*v,vy:Math.sin(a)*v-6*s,w:(6+Math.random()*7)*s,h:(4+Math.random()*5)*s,r:Math.random()*6,vr:(Math.random()-.5)*.4,c:cols[i%cols.length],life:0,flyer:Math.random()<.25}); } }
  burst(W*0.2,H*0.35,90); burst(W*0.8,H*0.35,90); setTimeout(function(){ burst(W*0.5,H*0.25,120); },380); setTimeout(function(){ burst(W*0.35,H*0.3,70); burst(W*0.65,H*0.3,70); },800);
  var t0=performance.now();
  (function frame(t){
    ctx.clearRect(0,0,W,H);
    P.forEach(function(p){ p.vy+=0.22*s; p.vx*=0.985; p.vy*=0.985; p.x+=p.vx; p.y+=p.vy; p.r+=p.vr; p.life++;
      ctx.save(); ctx.translate(p.x,p.y); ctx.rotate(p.r); ctx.fillStyle=p.c;
      if(p.flyer){ ctx.fillRect(-p.w*1.4,-1.5*s,p.w*2.8,3*s); } else { ctx.fillRect(-p.w/2,-p.h/2,p.w,p.h*Math.abs(Math.cos(p.life/6))); }
      ctx.restore(); });
    if(t-t0<4200) requestAnimationFrame(frame); else cv.remove();
  })(t0);
}
function v4NextTab(){
  var i=TAB_DEFS.findIndex(function(t){return t.id===activeTab;});
  for(var j=i+1;j<TAB_DEFS.length;j++){ var id=TAB_DEFS[j].id; if(id!=='theory' && SLIDES[id] && SLIDES[id].length) return TAB_DEFS[j]; }
  return null;
}
function v4Celebrate(){
  var done=document.querySelector('#wrap .done-card'); if(!done || done.dataset.v4 || done.classList.contains('skip-gate')) return; done.dataset.v4='1';
  var ts=state.tabs[activeTab], c=v4Counts(ts.items), n=ts.items.length;
  var first=(student&&student.name)?String(student.name).split(' ')[0]:'';
  var pct=MODE==='quiz'?null:Math.round((c.c1+c.c2)/Math.max(n,1)*100);
  var msg = pct===null ? 'You finished this sheet!' : (pct>=90?'Outstanding work!':pct>=75?'Excellent effort!':pct>=50?'Well done — keep going!':'Great persistence — every try makes you stronger!');
  var banner=document.createElement('div'); banner.className='v4ban';
  banner.innerHTML='<div class="v4trophy">🏆</div><div class="v4h">Congratulations'+(first?', '+esc(first):'')+'!</div><div class="v4m">'+msg+'</div>'+
    (MODE==='quiz'?'':'<div class="v4pills"><span class="v4p g">✅ '+c.c1+' first attempt</span><span class="v4p o">🔁 '+c.c2+' second attempt</span><span class="v4p r">❌ '+c.w+' finally wrong</span>'+(c.sk?'<span class="v4p s">⏭ '+c.sk+' skipped</span>':'')+'</div>');
  done.insertBefore(banner, done.firstChild);
  var nx=v4NextTab(), wrapB=document.createElement('div'); wrapB.className='v4next';
  if(nx){ wrapB.innerHTML='<button class="btn btn-primary v4go" id="v4Next">Next sheet: '+nx.label+' →</button>'; }
  else if(SLIDES.report!==undefined || TAB_DEFS.some(function(t){return t.id==='report';})){ wrapB.innerHTML='<button class="btn btn-primary v4go" id="v4Next">📊 View my report →</button>'; }
  else { wrapB.innerHTML='<button class="btn btn-primary v4go" id="v4Next">⌂ Back to the home page</button>'; }
  banner.appendChild(wrapB);
  document.getElementById('v4Next').addEventListener('click',function(){
    var t=nx?nx.id:(TAB_DEFS.some(function(x){return x.id==='report';})?'report':(TAB_DEFS[0]&&TAB_DEFS[0].id));
    activeTab=t; showChrome(true); buildTabbar(); renderSlide(); window.scrollTo({top:0,behavior:'smooth'}); });
  setTimeout(function(){ var r=banner.getBoundingClientRect(); window.scrollBy({top:r.top-110,behavior:'smooth'}); },60);
  v4Confetti(); v4Cracker();
}
var _v4rf = renderFinished;
renderFinished = function(){ _v4rf.apply(this,arguments); try{ v4Celebrate(); }catch(e){ console.log('v4',e); } };


/* ================= v5: inequality plotters ================= */
var PLT={};
function pFrac(s){ s=String(s).trim().replace(/−/g,'-'); if(/^[-+]?∞$|^[-+]?inf$/i.test(s)) return s.charAt(0)==='-'?-Infinity:Infinity;
  var m=s.match(/^([-+]?\d*\.?\d+)\s*\/\s*(\d*\.?\d+)$/); if(m) return parseFloat(m[1])/parseFloat(m[2]); var v=parseFloat(s); return isNaN(v)?null:v; }
function fmtN(v){ if(v===Infinity) return '∞'; if(v===-Infinity) return '−∞'; var r=Math.round(v*1000)/1000; var s=String(r); for(var d=2;d<=12;d++){ var n=Math.round(v*d); if(Math.abs(n/d-v)<1e-9 && Math.abs(n)%d!==0){ s=n+'/'+d; break; } } return s.replace('-','−'); }
/* ---- intervals ---- */
function ivParse(s){ s=String(s||'').trim(); if(!s) return null; if(/^(∅|\{\s*\}|none|empty)$/i.test(s)) return [];
  if(/^(ℝ|R|all real( numbers)?)$/i.test(s)) return [{a:-Infinity,ai:false,b:Infinity,bi:false}];
  var parts=s.split(/\s*(?:∪|U|u|or)\s*/), out=[];
  for(var i=0;i<parts.length;i++){ var m=parts[i].match(/^([\[(])\s*([^,]+?)\s*,\s*([^\])]+?)\s*([\])])$/); if(!m) return null;
    var a=pFrac(m[2]), b=pFrac(m[3]); if(a===null||b===null) return null; out.push({a:a,ai:m[1]==='['&&isFinite(a),b:b,bi:m[4]===']'&&isFinite(b)}); }
  return ivNorm(out); }
function ivNorm(L){ L=L.filter(function(t){ return t.a<t.b||(t.a===t.b&&t.ai&&t.bi); }).sort(function(p,q){ return p.a-q.a||((q.ai?1:0)-(p.ai?1:0)); });
  var o=[]; L.forEach(function(t){ var l=o[o.length-1];
    if(l && (t.a<l.b || (Math.abs(t.a-l.b)<1e-9 && (l.bi||t.ai)))){ if(t.b>l.b||(Math.abs(t.b-l.b)<1e-9&&t.bi)){ l.b=t.b; l.bi=t.bi; } }
    else o.push({a:t.a,ai:t.ai,b:t.b,bi:t.bi}); }); return o; }
function ivEq(x,y){ var A=ivParse(x),B=ivParse(y); if(!A||!B||A.length!==B.length) return false;
  for(var i=0;i<A.length;i++){ var p=A[i],q=B[i]; if(Math.abs(p.a-q.a)>1e-6&&!(p.a===q.a)) return false; if(Math.abs(p.b-q.b)>1e-6&&!(p.b===q.b)) return false; if(p.ai!==q.ai||p.bi!==q.bi) return false; } return true; }
function ivFmt(L){ if(!L.length) return '∅'; return L.map(function(t){ return (t.ai?'[':'(')+fmtN(t.a)+', '+fmtN(t.b)+(t.bi?']':')'); }).join(' ∪ '); }
/* ---- half-planes ---- */
function linParse(side){ side=String(side).replace(/\s+/g,'').replace(/−/g,'-').replace(/\*/g,''); if(!side) side='0';
  if(!/^[-+]/.test(side)) side='+'+side; var re=/([-+])(\(?\d*\.?\d*(?:\/\d*\.?\d+)?\)?)([xy]?)/g, m, r={x:0,y:0,c:0}, used=0;
  while((m=re.exec(side))!==null){ if(m[0]==='') { re.lastIndex++; continue; } used+=m[0].length; var co=m[2].replace(/[()]/g,''); var v=co===''?1:pFrac(co); if(v===null) return null; if(m[1]==='-') v=-v; if(m[3]) r[m[3]]+=v; else { if(co==='') return null; r.c+=v; } }
  if(used!==side.length) return null; return r; }
function hpParse(s){ s=String(s).replace(/<=/g,'≤').replace(/>=/g,'≥'); var m=s.match(/^(.*?)(≤|≥|<|>)(.*)$/); if(!m) return null;
  var L=linParse(m[1]), R=linParse(m[3]); if(!L||!R) return null; var a=L.x-R.x, b=L.y-R.y, c=R.c-L.c, op=m[2];
  if(Math.abs(a)<1e-12&&Math.abs(b)<1e-12) return null; var n=Math.sqrt(a*a+b*b), sg=(Math.abs(a)>1e-12? (a>0?1:-1):(b>0?1:-1));
  a=a/n*sg; b=b/n*sg; c=c/n*sg; if(sg<0) op={'≤':'≥','≥':'≤','<':'>','>':'<'}[op]; return {a:a,b:b,c:c,op:op}; }
function hpList(s){ s=String(s||'').trim(); if(!s) return null; var parts=s.split(/\s*(?:;|,|\band\b)\s*/).filter(Boolean), o=[]; for(var i=0;i<parts.length;i++){ var h=hpParse(parts[i]); if(!h) return null; o.push(h);} return o; }
function hpEq(x,y){ var A=hpList(x),B=hpList(y); if(!A||!B||A.length!==B.length) return false; var used=B.map(function(){return false;});
  return A.every(function(p){ for(var j=0;j<B.length;j++){ var q=B[j]; if(!used[j]&&p.op===q.op&&Math.abs(p.a-q.a)<1e-6&&Math.abs(p.b-q.b)<1e-6&&Math.abs(p.c-q.c)<1e-6){ used[j]=true; return true; } } return false; }); }
function gcd(a,b){ a=Math.abs(a);b=Math.abs(b); while(b){ var t=a%b;a=b;b=t;} return a; }
function hpFmtInt(a,b,c,op){ var g=gcd(gcd(a,b),c)||1; a/=g;b/=g;c/=g; if(a<0||(a===0&&b<0)){ a=-a;b=-b;c=-c; op=({'≤':'≥','≥':'≤','<':'>','>':'<'}[op]||op); }
  function term(k,v,first){ if(!k) return ''; var s=(k<0?(first?'−':' − '):(first?'':' + ')); var m=Math.abs(k); return s+(m===1?'':m)+v; }
  var lhs=term(a,'x',true); lhs+=term(b,'y',lhs===''); return lhs+' '+op+' '+String(c).replace('-','−'); }
/* ---- answer checking ---- */
(function(){ var _am=answerMatches; answerMatches=function(input,answer,accept,expr){
  if(expr==='plot1'||expr==='plot2'){ if(input===undefined||input===null||String(input).trim()==='') return false; var f=expr==='plot1'?ivEq:hpEq;
    return [answer].concat(accept||[]).some(function(a){ return f(input,a); }); }
  return _am.apply(this,arguments); }; })();
/* ---- SVG helpers ---- */
function sv(tag,attrs){ return '<'+tag+' '+Object.keys(attrs).map(function(k){return k+'="'+attrs[k]+'"';}).join(' ')+'/>'; }
/* ---- number-line widget ---- */
function nlEncode(st){ var P=st.pts.slice().sort(function(p,q){return p.v-q.v;}), n=P.length, R=[];
  for(var i=0;i<=n;i++){ R.push({a:i===0?-Infinity:P[i-1].v, b:i===n?Infinity:P[i].v, on:!!st.sh[i]}); }
  var L=[]; R.forEach(function(r,i){ if(r.on) L.push({a:r.a,ai:i>0&&P[i-1].closed,b:r.b,bi:i<n&&P[i].closed}); });
  P.forEach(function(p,i){ if(p.closed && !st.sh[i] && !st.sh[i+1]) L.push({a:p.v,ai:true,b:p.v,bi:true}); });
  var out=[]; L.forEach(function(t){ out.push(t); }); return ivFmt(ivNorm(out)); }
function nlDraw(w){ var st=w._st, lo=st.lo, hi=st.hi, W=340, H=78, x0=22, x1=W-22, y=40, X=function(v){ return x0+(v-lo)/(hi-lo)*(x1-x0); };
  var P=st.pts.slice().sort(function(p,q){return p.v-q.v;}), n=P.length, h='';
  var col='var(--accent-text)';
  for(var i=0;i<=n;i++){ if(!st.sh[i]) continue; var a=i===0?x0-14:X(P[i-1].v), b=i===n?x1+14:X(P[i].v);
    h+=sv('line',{x1:a,y1:y,x2:b,y2:y,style:'stroke:'+col+';stroke-width:7;stroke-linecap:round;opacity:.85'});
    if(i===0) h+='<polygon points="'+(x0-18)+','+y+' '+(x0-6)+','+(y-8)+' '+(x0-6)+','+(y+8)+'" style="fill:'+col+'"/>';
    if(i===n) h+='<polygon points="'+(x1+18)+','+y+' '+(x1+6)+','+(y-8)+' '+(x1+6)+','+(y+8)+'" style="fill:'+col+'"/>'; }
  h=sv('line',{x1:x0-16,y1:y,x2:x1+16,y2:y,style:'stroke:var(--ink);stroke-width:1.6'})+h;
  var every=Math.max(1,Math.ceil((hi-lo)/14));
  for(var v=Math.ceil(lo/st.step)*st.step; v<=hi+1e-9; v+=st.step){ var big=Math.abs(v-Math.round(v))<1e-9; var xx=X(v);
    h+=sv('line',{x1:xx,y1:y-(big?8:4),x2:xx,y2:y+(big?8:4),style:'stroke:var(--ink);stroke-width:'+(big?1.4:1)});
    if(big && Math.round(v)%every===0) h+='<text x="'+xx+'" y="'+(y+24)+'" text-anchor="middle" style="font:13px sans-serif;fill:var(--ink)">'+String(Math.round(v)).replace('-','−')+'</text>'; }
  P.forEach(function(p){ h+=sv('circle',{cx:X(p.v),cy:y,r:7,style:'stroke:'+col+';stroke-width:2.5;fill:'+(p.closed?col:'var(--card)')}); });
  if(st.key){ var K=ivParse(st.key)||[]; K.forEach(function(t){ var a=isFinite(t.a)?X(t.a):x0-14, b=isFinite(t.b)?X(t.b):x1+14;
      h+=sv('line',{x1:a,y1:y-17,x2:b,y2:y-17,style:'stroke:var(--success);stroke-width:5;stroke-linecap:round'});
      if(isFinite(t.a)) h+=sv('circle',{cx:a,cy:y-17,r:5,style:'stroke:var(--success);stroke-width:2;fill:'+(t.ai?'var(--success)':'var(--card)')});
      if(isFinite(t.b)) h+=sv('circle',{cx:b,cy:y-17,r:5,style:'stroke:var(--success);stroke-width:2;fill:'+(t.bi?'var(--success)':'var(--card)')}); }); }
  w.querySelector('.plw-svg').innerHTML='<svg viewBox="0 0 '+W+' '+H+'" style="width:100%;max-width:520px;touch-action:manipulation">'+h+'</svg>';
  w._X=X; w._x0=x0; w._x1=x1; w._W=W; }
function nlTap(w,ev){ var st=w._st; if(st.ro) return; var svg=w.querySelector('svg'), r=svg.getBoundingClientRect(), px=(ev.clientX-r.left)*w._W/r.width;
  var v=st.lo+(px-w._x0)/(w._x1-w._x0)*(st.hi-st.lo), sv_=Math.round(v/st.step)*st.step;
  var near=Math.abs(sv_-v)<st.step*0.28 && sv_>=st.lo-1e-9 && sv_<=st.hi+1e-9;
  if(near){ var idx=-1; st.pts.forEach(function(p,i){ if(Math.abs(p.v-sv_)<1e-9) idx=i; });
    if(idx<0){ st.pts.push({v:Math.round(sv_*1e6)/1e6,closed:true}); st.sh={}; } else if(st.pts[idx].closed){ st.pts[idx].closed=false; } else { st.pts.splice(idx,1); st.sh={}; } }
  else { var P=st.pts.slice().sort(function(p,q){return p.v-q.v;}), i=0; while(i<P.length && P[i].v<v) i++; st.sh[i]=!st.sh[i]; }
  plwSave(w); }
/* ---- grid widget ---- */
function clipPoly(poly,a,b,c,ge){ var out=[], f=function(p){ var s=a*p[0]+b*p[1]-c; return ge? s>=-1e-9 : s<=1e-9; };
  for(var i=0;i<poly.length;i++){ var P=poly[i], Q=poly[(i+1)%poly.length], fp=f(P), fq=f(Q);
    if(fp) out.push(P); if(fp!==fq){ var sp=a*P[0]+b*P[1]-c, sq=a*Q[0]+b*Q[1]-c, t=sp/(sp-sq); out.push([P[0]+t*(Q[0]-P[0]),P[1]+t*(Q[1]-P[1])]); } } return out; }
function grLines(st){ return st.lines.map(function(L){ var a=L.p2[1]-L.p1[1], b=L.p1[0]-L.p2[0], c=a*L.p1[0]+b*L.p1[1]; return {a:a,b:b,c:c,L:L}; }); }
function grEncode(st){ var o=[]; var bad=false; grLines(st).forEach(function(q){ if(!q.L.side){ bad=true; return; } var s=q.a*q.L.side[0]+q.b*q.L.side[1]-q.c; if(Math.abs(s)<1e-9){ bad=true; return; }
    var op=s<0?(q.L.solid?'≤':'<'):(q.L.solid?'≥':'>'); o.push(hpFmtInt(q.a,q.b,q.c,op)); }); return (bad||!o.length)?'':o.join('; '); }
function grDraw(w){ var st=w._st, lo=st.lo, hi=st.hi, W=340, pad=18, S=(W-2*pad)/(hi-lo), X=function(x){return pad+(x-lo)*S;}, Y=function(y){return W-pad-(y-lo)*S;}, h='';
  var box=[[lo,lo],[hi,lo],[hi,hi],[lo,hi]], every=Math.max(1,Math.ceil((hi-lo)/12));
  for(var g=lo; g<=hi; g++){ var ax=(g===0); h+=sv('line',{x1:X(g),y1:Y(lo),x2:X(g),y2:Y(hi),style:'stroke:'+(ax?'var(--ink)':'var(--rule)')+';stroke-width:'+(ax?1.6:1)});
    h+=sv('line',{x1:X(lo),y1:Y(g),x2:X(hi),y2:Y(g),style:'stroke:'+(ax?'var(--ink)':'var(--rule)')+';stroke-width:'+(ax?1.6:1)});
    if(g!==0 && g%every===0 && lo<=0 && hi>=0){ h+='<text x="'+X(g)+'" y="'+(Y(0)+13)+'" text-anchor="middle" style="font:10px sans-serif;fill:var(--ink-soft)">'+String(g).replace('-','−')+'</text>';
      h+='<text x="'+(X(0)-4)+'" y="'+(Y(g)+3)+'" text-anchor="end" style="font:10px sans-serif;fill:var(--ink-soft)">'+String(g).replace('-','−')+'</text>'; } }
  if(lo<=0&&hi>=0){ h+='<text x="'+(X(hi)-2)+'" y="'+(Y(0)-5)+'" text-anchor="end" style="font:italic 13px serif;fill:var(--ink)">x</text><text x="'+(X(0)+6)+'" y="'+(Y(hi)+12)+'" style="font:italic 13px serif;fill:var(--ink)">y</text>'; }
  var Ls=grLines(st), inter=box.slice(), anySide=false, cols=['#2e86de','#e67e22','#8e44ad','#16a085','#c0392b'];
  Ls.forEach(function(q,i){ if(!q.L.side) return; anySide=true; var s=q.a*q.L.side[0]+q.b*q.L.side[1]-q.c, ge=s>0; var pl=clipPoly(box,q.a,q.b,q.c,ge); inter=clipPoly(inter,q.a,q.b,q.c,ge);
    if(pl.length>2) h+='<polygon points="'+pl.map(function(p){return X(p[0])+','+Y(p[1]);}).join(' ')+'" style="fill:'+cols[i%5]+';opacity:.13"/>'; });
  if(anySide && Ls.length>1 && inter.length>2) h+='<polygon points="'+inter.map(function(p){return X(p[0])+','+Y(p[1]);}).join(' ')+'" style="fill:var(--accent-text);opacity:.28"/>';
  if(st.key){ var K=hpList(st.key)||[], kin=box.slice(); K.forEach(function(k){ var ge=(k.op==='≥'||k.op==='>'); kin=clipPoly(kin,k.a,k.b,k.c,ge); });
    if(kin.length>2) h+='<polygon points="'+kin.map(function(p){return X(p[0])+','+Y(p[1]);}).join(' ')+'" style="fill:none;stroke:var(--success);stroke-width:3;stroke-dasharray:2 3"/>'; }
  Ls.forEach(function(q,i){ var seg=clipLine(q.a,q.b,q.c,lo,hi); if(!seg) return;
    h+=sv('line',{x1:X(seg[0][0]),y1:Y(seg[0][1]),x2:X(seg[1][0]),y2:Y(seg[1][1]),style:'stroke:'+cols[i%5]+';stroke-width:'+(i===st.sel?3.4:2.6)+(q.L.solid?'':';stroke-dasharray:8 6')});
    [q.L.p1,q.L.p2].forEach(function(p){ h+=sv('circle',{cx:X(p[0]),cy:Y(p[1]),r:4.5,style:'fill:'+cols[i%5]}); });
    if(q.L.side) h+='<text x="'+X(q.L.side[0])+'" y="'+(Y(q.L.side[1])+5)+'" text-anchor="middle" style="font:bold 15px sans-serif;fill:'+cols[i%5]+'">✓</text>'; });
  if(st.pend) h+=sv('circle',{cx:X(st.pend[0]),cy:Y(st.pend[1]),r:6,style:'fill:none;stroke:var(--danger);stroke-width:2.5'});
  w.querySelector('.plw-svg').innerHTML='<svg viewBox="0 0 '+W+' '+W+'" style="width:100%;max-width:460px;touch-action:manipulation">'+h+'</svg>';
  w._inv=function(px,py){ return [lo+(px-pad)/S, lo+(W-pad-py)/S]; }; w._W=W;
  var list=w.querySelector('.plw-list'); list.innerHTML=st.lines.map(function(L,i){ var q=Ls[i]; var eq=hpFmtInt(q.a,q.b,q.c,'=').replace(' = ',' = ');
    return '<div class="plw-row'+(i===st.sel?' sel':'')+'" data-i="'+i+'"><span class="plw-sw" style="background:'+cols[i%5]+'"></span><span class="plw-eq">'+eq+'</span>'+
      (st.ro?'':'<button type="button" data-a="style">'+(L.solid?'━ solid (≤, ≥)':'┅ dashed (<, >)')+'</button><button type="button" data-a="side">'+(L.side?'🎨 change side':'🎨 shade a side')+'</button><button type="button" data-a="del" aria-label="Delete line">✕</button>')+'</div>'; }).join('');
  var msg=w.querySelector('.plw-msg'); msg.textContent= st.ro?'':(st.pend?'Tap a second grid point on the line.':(st.mode==='side'?'Tap a point in the region you want to keep (not on the line).':(st.lines.length?'Tap two grid points to draw another boundary line, or adjust a line below.':'Tap two grid points to draw the boundary line.'))); }
function clipLine(a,b,c,lo,hi){ var P=[]; if(Math.abs(b)>1e-12){ [lo,hi].forEach(function(x){ var y=(c-a*x)/b; if(y>=lo-1e-9&&y<=hi+1e-9) P.push([x,y]); }); }
  if(Math.abs(a)>1e-12){ [lo,hi].forEach(function(y){ var x=(c-b*y)/a; if(x>=lo-1e-9&&x<=hi+1e-9) P.push([x,y]); }); }
  if(P.length<2) return null; var best=[P[0],P[1]], d=0; for(var i=0;i<P.length;i++) for(var j=i+1;j<P.length;j++){ var dd=Math.hypot(P[i][0]-P[j][0],P[i][1]-P[j][1]); if(dd>d){ d=dd; best=[P[i],P[j]]; } } return best; }
function grTap(w,ev){ var st=w._st; if(st.ro) return; var svg=w.querySelector('svg'), r=svg.getBoundingClientRect(); var p=w._inv((ev.clientX-r.left)*w._W/r.width,(ev.clientY-r.top)*w._W/r.width);
  if(st.mode==='side' && st.sel>=0 && st.lines[st.sel]){ var L=st.lines[st.sel]; var a=L.p2[1]-L.p1[1], b=L.p1[0]-L.p2[0], c=a*L.p1[0]+b*L.p1[1]; if(Math.abs(a*p[0]+b*p[1]-c)/Math.hypot(a,b)<0.15){ return; } L.side=[Math.round(p[0]*100)/100,Math.round(p[1]*100)/100]; st.mode='draw'; plwSave(w); return; }
  var g=[Math.round(p[0]),Math.round(p[1])]; if(g[0]<st.lo||g[0]>st.hi||g[1]<st.lo||g[1]>st.hi) return;
  if(!st.pend){ st.pend=g; grDraw(w); return; } if(g[0]===st.pend[0]&&g[1]===st.pend[1]){ st.pend=null; grDraw(w); return; }
  st.lines.push({p1:st.pend,p2:g,solid:true,side:null}); st.pend=null; st.sel=st.lines.length-1; st.mode='side'; plwSave(w); }
/* ---- wiring ---- */
function plwSave(w){ var st=w._st, enc; if(st.kind==='1d'){ enc=nlEncode(st); nlDraw(w); } else { enc=grEncode(st); grDraw(w); }
  var inp=w._inp; if(inp && !inp.disabled){ inp.value=enc; inp.dispatchEvent(new Event('input',{bubbles:true})); }
  try{ PLT[w._key]=JSON.stringify({pts:st.pts,sh:st.sh,lines:st.lines}); }catch(e){}
  var sm=w.querySelector('.plw-sum'); if(sm) sm.innerHTML= enc? 'Your graph shows: <b>'+esc(enc)+'</b>' : (st.kind==='2d'&&st.lines.length?'Shade a side for every line to finish.':''); }
function plwInit(){ document.querySelectorAll('.plotw').forEach(function(w){ if(w._st) return;
  var figd=w.closest('.fig'), line=figd&&figd.nextElementSibling, inp=line&&line.querySelector('.blank-input'); w._inp=inp||null;
  if(inp){ inp.setAttribute('tabindex','-1'); inp.setAttribute('inputmode','none'); inp.style.cssText='position:absolute;opacity:0;width:1px;height:1px;padding:0;border:0;pointer-events:none;'; }
  var kind=w.dataset.kind, st={kind:kind,lo:parseFloat(w.dataset.lo),hi:parseFloat(w.dataset.hi),step:parseFloat(w.dataset.step||'1'),pts:[],sh:{},lines:[],pend:null,sel:-1,mode:'draw',ro:!!(inp&&inp.disabled),key:null};
  w._st=st; w._key=MODE+'|'+activeTab+'|'+state.tabs[activeTab].idx+'|'+(inp?inp.dataset.step:'')+'|'+(w.dataset.id||'');
  var saved=PLT[w._key]; if(saved){ try{ var o=JSON.parse(saved); st.pts=o.pts||[]; st.sh=o.sh||{}; st.lines=o.lines||[]; }catch(e){} }
  else if(inp && inp.value){ if(kind==='1d'){ (ivParse(inp.value)||[]).forEach(function(t){ /* rebuild from value */ var i0=st.pts.length;
        if(isFinite(t.a)) st.pts.push({v:t.a,closed:t.ai}); if(isFinite(t.b)&&t.b!==t.a) st.pts.push({v:t.b,closed:t.bi}); });
      var P=st.pts.slice().sort(function(p,q){return p.v-q.v;}); st.pts=P; var L=ivParse(inp.value)||[]; for(var i=0;i<=P.length;i++){ var m=(i===0?(P.length?P[0].v-1:0):(i===P.length?P[i-1].v+1:(P[i-1].v+P[i].v)/2)); st.sh[i]=L.some(function(t){ return m>t.a&&m<t.b; }); } } }
  if(st.ro && inp && w.dataset.key){ var ok=(kind==='1d'?ivEq:hpEq)(inp.value,w.dataset.key); if(!ok) st.key=w.dataset.key; }
  if(MODE==='quiz') st.key=null;
  w.innerHTML='<div class="plw-svg"></div>'+(kind==='2d'?'<div class="plw-list"></div><div class="plw-msg"></div>':'<div class="plw-msg">'+(st.ro?'':'Tap a number to place an endpoint (tap again: ● closed → ○ open → remove). Tap a part of the line to shade it.')+'</div>')+
    (st.ro?'':'<div class="plw-tools"><button type="button" data-a="undo">↩ Undo</button><button type="button" data-a="clear">🗑 Clear</button></div>')+'<div class="plw-sum"></div>'+(st.key?'<div class="plw-key">Correct graph shown in <b style="color:var(--success)">green</b>: '+esc(w.dataset.key)+'</div>':'');
  w._hist=[];
  w.addEventListener('click',function(ev){ var b=ev.target.closest('button[data-a]'); if(!b) return; ev.preventDefault(); var a=b.dataset.a;
    if(a==='clear'){ st.pts=[]; st.sh={}; st.lines=[]; st.pend=null; st.sel=-1; st.mode='draw'; plwSave(w); return; }
    if(a==='undo'){ if(kind==='1d'){ st.pts.pop(); st.sh={}; } else { if(st.pend) st.pend=null; else st.lines.pop(); st.sel=st.lines.length-1; st.mode='draw'; } plwSave(w); return; }
    var row=b.closest('.plw-row'); if(!row) return; var i=parseInt(row.dataset.i,10); st.sel=i;
    if(a==='style'){ st.lines[i].solid=!st.lines[i].solid; plwSave(w); }
    if(a==='side'){ st.mode='side'; grDraw(w); }
    if(a==='del'){ st.lines.splice(i,1); st.sel=st.lines.length-1; st.mode='draw'; plwSave(w); } });
  w.querySelector('.plw-svg').addEventListener('click',function(ev){ if(kind==='1d') nlTap(w,ev); else grTap(w,ev); });
  if(kind==='1d') nlDraw(w); else grDraw(w); plwSave0(w); }); }
function plwSave0(w){ var st=w._st, enc=st.kind==='1d'?nlEncode(st):grEncode(st); var sm=w.querySelector('.plw-sum'); if(sm&&enc&&(st.pts.length||st.lines.length)) sm.innerHTML='Your graph shows: <b>'+esc(enc)+'</b>'; }
(function(){ var _rs=renderSlide; renderSlide=function(){ _rs.apply(this,arguments); try{ if(document.querySelector('#wrap .plotw')){ plwInit();
  var sl=SLIDES[activeTab][state.tabs[activeTab].idx]; if(sl&&sl.flat&&sl.flat.every(function(s){ return !s.expr||s.expr==='plot1'||s.expr==='plot2'; })) document.querySelectorAll('#wrap .quiz-hint').forEach(function(q){ if(/Type expressions/.test(q.textContent)) q.remove(); }); } }catch(e){ console.log('plot',e); } }; })();


/* ================= v6: helpers ================= */
function v6Correct(tab,i){ var it=state.tabs[tab].items[i]; if(MODE==='quiz'){ try{ return isSlideCorrect(tab,i); }catch(e){ return false; } } var c=v4Class(it); return c==='c1'||c==='c2'; }
function v6Stats(tab){ var ts=state.tabs[tab]; if(!ts||!ts.items) return null; var sl=SLIDES[tab]||[], o={n:ts.items.length,ans:0,ok:0,c1:0,c2:0,w:0,sk:0,wrong:[],byKind:{mcq:[0,0],step:[0,0],plot:[0,0]},stepFail:{first:0,mid:0,last:0}};
  ts.items.forEach(function(it,i){ var s=sl[i]||{}, kind=s.kind==='mcq'||s.kind==='ar'?'mcq':((s.flat||[]).some(function(f){return f.expr==='plot1'||f.expr==='plot2';})?'plot':'step');
    if(MODE==='quiz'){ var att=false; try{ att=isSlideAttempted(tab,i); }catch(e){} if(!att) return; o.ans++; var ok=v6Correct(tab,i); if(ok) o.ok++; else o.wrong.push(i); o.byKind[kind][0]++; if(ok) o.byKind[kind][1]++; return; }
    var c=v4Class(it); if(c==='un') return; if(c==='sk'){ o.sk++; return; } o.ans++; o.byKind[kind][0]++;
    if(c==='c1'){ o.c1++; o.ok++; o.byKind[kind][1]++; } else if(c==='c2'){ o.c2++; o.ok++; o.byKind[kind][1]++; } else { o.w++; o.wrong.push(i); }
    if(it.stepStates&&it.stepStates.length>1){ var L=it.stepStates.length; it.stepStates.forEach(function(ss,k){ if(ss.status==='revealed'||(ss.attempts||0)>0){ if(k===0) o.stepFail.first++; else if(k===L-1) o.stepFail.last++; else o.stepFail.mid++; } }); } });
  o.acc=o.ans?Math.round(o.ok/o.ans*100):null; o.first=o.ans?Math.round(o.c1/o.ans*100):null; return o; }
function v6Qtabs(){ return TAB_DEFS.filter(function(t){ return SLIDES[t.id]&&SLIDES[t.id].length; }); }

/* ================= v6: accuracy meter ================= */
(function(){ var sp=document.querySelector('.slide-progress'); if(!sp) return; var m=document.createElement('div'); m.id='accMeter'; m.className='accm'; sp.parentNode.insertBefore(m, sp.nextSibling); })();
function v6Gauge(p){ var r=26, cx=32, cy=32, a=Math.PI*(1-(p||0)/100), x=cx+r*Math.cos(a), y=cy-r*Math.sin(a), col=p===null?'var(--rule)':(p>=75?'var(--success)':p>=50?'var(--gold)':'var(--danger)');
  return '<svg viewBox="0 0 64 38" class="accg"><path d="M6 32 A26 26 0 0 1 58 32" style="fill:none;stroke:var(--rule);stroke-width:7;stroke-linecap:round"/>'+(p?'<path d="M6 32 A26 26 0 0 1 '+x.toFixed(1)+' '+y.toFixed(1)+'" style="fill:none;stroke:'+col+';stroke-width:7;stroke-linecap:round"/>':'')+
    '<line x1="32" y1="32" x2="'+(cx+20*Math.cos(a)).toFixed(1)+'" y2="'+(cy-20*Math.sin(a)).toFixed(1)+'" style="stroke:var(--ink);stroke-width:2.5;stroke-linecap:round"/><circle cx="32" cy="32" r="3.5" style="fill:var(--ink)"/></svg>'; }
function v6Meter(){ var m=document.getElementById('accMeter'); if(!m) return; var tab=activeTab, sl=SLIDES[tab];
  if(!MODE||!sl||!sl.length||!state.tabs[tab]){ m.style.display='none'; return; } m.style.display='';
  var o=v6Stats(tab); var all={ans:0,ok:0}; v6Qtabs().forEach(function(t){ var s=v6Stats(t.id); if(s){ all.ans+=s.ans; all.ok+=s.ok; } });
  var chap=all.ans?Math.round(all.ok/all.ans*100):null;
  if(MODE==='quiz'){ m.innerHTML=v6Gauge(null)+'<div class="acct"><b>🎯 Accuracy</b><span>Quiz mode: answered '+o.ans+' of '+o.n+' — your accuracy appears when you finish this sheet.</span></div>'; return; }
  var p=o.acc, lab=p===null?'—':p+'%', col=p===null?'':(p>=75?'g':p>=50?'o':'r');
  m.innerHTML=v6Gauge(p)+'<div class="acct"><b>🎯 Accuracy <span class="accp '+col+'">'+lab+'</span></b><span>'+(o.ans?o.ok+' of '+o.ans+' right · '+o.c1+' on the first try':'Answer a question to start the meter')+(chap!==null?' · Chapter '+chap+'%':'')+'</span></div>'; }
(function(){ var _rs=renderSlide; renderSlide=function(){ _rs.apply(this,arguments); try{ v6Meter(); }catch(e){} }; })();
(function(){ var _sc=showChrome; showChrome=function(show){ _sc(show); var m=document.getElementById('accMeter'); if(m&&!show) m.style.display='none'; }; })();

/* ================= v6: observations on the finished card ================= */
function v6NoteFor(tab){ var b=null, sec=null; try{ var tmp=document.createElement('div'); tmp.innerHTML=(typeof THEORY!=='undefined'?THEORY:''); b=tmp.querySelector('section [data-go="'+tab+'"]'); }catch(e){}
  if(b) sec=b.closest('section'); return sec&&sec.id?sec.id:null; }
function v6Observe(){ var done=document.querySelector('#wrap .done-card'); if(!done||done.dataset.v6||done.classList.contains('skip-gate')) return; done.dataset.v6='1';
  var tab=activeTab, o=v6Stats(tab); if(!o||!o.ans) return; var first=(student&&student.name)?String(student.name).split(' ')[0]:'You';
  var tdef=TAB_DEFS.find(function(t){return t.id===tab;})||{label:''}, acc=o.acc, lvl, lvlc;
  if(acc>=90){ lvl='Excellent understanding — this topic is mastered'; lvlc='g'; } else if(acc>=75){ lvl='Strong understanding — just a few points to polish'; lvlc='g'; } else if(acc>=50){ lvl='Developing understanding — the basics are in place'; lvlc='o'; } else { lvl='Building understanding — a little more practice will make it click'; lvlc='r'; }
  var pos=[], grow=[], rev=[];
  // positive diagnostic remarks
  if(MODE!=='quiz' && o.first>=70) pos.push('Your first-try accuracy of <b>'+o.first+'%</b> shows you understood the method before checking.');
  if(MODE!=='quiz' && o.c2>0) pos.push('You corrected <b>'+o.c2+'</b> answer'+(o.c2>1?'s':'')+' on the second try — spotting and fixing your own mistakes is a great habit.');
  var K={mcq:'multiple-choice reasoning',step:'step-by-step working',plot:'plotting graphs'}, best=null, worst=null;
  Object.keys(o.byKind).forEach(function(k){ var v=o.byKind[k]; if(v[0]<2) return; var r=v[1]/v[0]; if(!best||r>best.r) best={k:k,r:r}; if(!worst||r<worst.r) worst={k:k,r:r}; });
  if(best && best.r>=0.6) pos.push('A real strength: <b>'+K[best.k]+'</b> ('+Math.round(best.r*100)+'% correct).');
  if(o.sk===0 && o.ans===o.n) pos.push('You attempted every question in the sheet — excellent persistence.');
  if(acc>=90) pos.push('You are ready to move on to the next sheet with confidence.');
  if(!pos.length) pos.push('You finished the whole sheet, '+esc(first)+' — finishing is the first step to mastering it. Every question you worked through added to your understanding.');
  // growth areas
  if(worst && best && worst.k!==best.k && worst.r<0.6) grow.push('Practise more <b>'+K[worst.k]+'</b> ('+Math.round(worst.r*100)+'% correct so far).');
  var sf=o.stepFail, tot=sf.first+sf.mid+sf.last; if(MODE!=='quiz' && tot>=2){ var mx=Math.max(sf.first,sf.mid,sf.last);
    if(mx===sf.first) grow.push('Most slips happened in the <b>first step</b> — re-read the question and set up the method carefully before calculating.');
    else if(mx===sf.last) grow.push('Most slips happened in the <b>final step</b> — the method was right; check the last simplification or rounding.');
    else grow.push('Most slips happened in the <b>middle steps</b> — write each line of working fully and check signs and arithmetic.'); }
  if(o.wrong.length) grow.push('Have another look at '+(o.wrong.length>1?'these questions':'this question')+': '+o.wrong.slice(0,10).map(function(i){ return '<button type="button" class="v6q" data-q="'+i+'">Q'+(i+1)+'</button>'; }).join(' ')+(o.wrong.length>10?' …':''));
  if(o.sk) grow.push('Come back to the <b>'+o.sk+'</b> skipped question'+(o.sk>1?'s':'')+' when you are ready.');
  // review suggestions
  var nid=v6NoteFor(tab); if(acc<75 && nid) rev.push('<button type="button" class="v6r" data-n="'+nid+'">📖 Re-read the notes for '+esc(tdef.label)+'</button>');
  var tabs=v6Qtabs(), ci=tabs.findIndex(function(t){return t.id===tab;}), weakPrev=[];
  for(var j=0;j<ci;j++){ var t=tabs[j]; if(/^Assessment|Test|Report/i.test(t.label)) continue; var s=v6Stats(t.id); if(s&&s.ans&&s.acc<60) weakPrev.push({t:t,a:s.acc}); else if(acc<60 && j===ci-1 && (!s||!s.ans)) weakPrev.push({t:t,a:null}); }
  weakPrev.slice(-3).forEach(function(w){ rev.push('<button type="button" class="v6t" data-t="'+w.t.id+'">🔁 Review '+esc(w.t.label)+(w.a!==null?' (you scored '+w.a+'%)':' (not attempted yet)')+'</button>'); });
  var revTxt = rev.length? '<div class="v6sub">Suggested review</div><div class="v6btns">'+rev.join('')+'</div>' : '<div class="v6sub">Suggested review</div><p class="v6p">'+(acc>=75?'No earlier topics need review — you are ready for the next sheet.':'Re-try the questions above, then move on.')+'</p>';
  var box=document.createElement('div'); box.className='v6obs';
  box.innerHTML='<div class="v6h">📝 Teacher’s observations</div><div class="v6lvl '+lvlc+'">'+lvl+' · <b>'+acc+'%</b> accuracy</div>'+
    '<div class="v6sub">What went well</div><ul class="v6ul">'+pos.map(function(x){return '<li>'+x+'</li>';}).join('')+'</ul>'+
    (grow.length?'<div class="v6sub">Next steps</div><ul class="v6ul">'+grow.map(function(x){return '<li>'+x+'</li>';}).join('')+'</ul>':'')+revTxt;
  var ban=done.querySelector('.v4ban'); if(ban&&ban.nextSibling) done.insertBefore(box, ban.nextSibling); else done.appendChild(box);
  box.addEventListener('click',function(ev){ var b=ev.target.closest('button'); if(!b) return;
    if(b.dataset.q!==undefined){ var ts=state.tabs[tab]; ts.idx=parseInt(b.dataset.q,10); ts.recorded=false; showChrome(true); buildTabbar(); renderSlide(); window.scrollTo({top:0,behavior:'smooth'}); }
    else if(b.dataset.t){ activeTab=b.dataset.t; showChrome(true); buildTabbar(); renderSlide(); window.scrollTo({top:0,behavior:'smooth'}); }
    else if(b.dataset.n){ var th=TAB_DEFS.find(function(t){return t.id==='theory';}); if(th){ activeTab='theory'; showChrome(true); buildTabbar(); renderSlide(); setTimeout(function(){ var el=document.getElementById(b.dataset.n); if(el) el.scrollIntoView({behavior:'smooth',block:'start'}); },80); } } });
  try{ if(records[0]&&records[0].tab===tab){ records[0].obs=lvl.split(' — ')[0]; saveState(); } }catch(e){}
}
(function(){ var _rf=renderFinished; renderFinished=function(){ _rf.apply(this,arguments); try{ v6Observe(); }catch(e){ console.log('v6',e); } }; })();

/* ================= v6: whiteboard ================= */
var WB={on:false,pages:[[]],pg:0,tool:'pen',color:'#1f2937',size:4,bg:'grid',redo:[],cur:null,cv:null,ctx:null,w0:0};
var WB_COLS=['#1f2937','#2563eb','#dc2626','#16a34a','#ea580c','#9333ea','#db2777','#ffffff'];
function wbKey(){ try{ return 'sopaan-wb::'+document.title+'::'+(student?student.name+'#'+student.roll:'')+'::'+MODE+'|'+activeTab+'|'+((state.tabs[activeTab]||{}).idx||0); }catch(e){ return 'sopaan-wb'; } }
function wbLoad(){ WB.pages=[[]]; WB.pg=0; WB.redo=[]; WB.w0=0; try{ var s=localStorage.getItem(wbKey()); if(s){ var o=JSON.parse(s); if(o&&o.pages){ WB.pages=o.pages; WB.pg=Math.min(o.pg||0,WB.pages.length-1); WB.bg=o.bg||'grid'; WB.w0=o.w0||0; } } }catch(e){} }
function wbStore(){ try{ localStorage.setItem(wbKey(), JSON.stringify({pages:WB.pages,pg:WB.pg,bg:WB.bg,w0:WB.w0})); }catch(e){} }
function wbBuild(){ if(document.getElementById('wbOv')) return; var d=document.createElement('div'); d.id='wbOv'; d.className='wbov';
  var tools=[['pen','✏️','Pen'],['hl','🖍️','Highlighter'],['er','🧽','Eraser'],['line','／','Line'],['arrow','➚','Arrow'],['rect','▭','Rectangle'],['ell','◯','Circle'],['text','T','Text']];
  d.innerHTML='<div class="wbbar"><button type="button" data-a="close" class="wbx" title="Close">✕ Close</button><span class="wbsep"></span>'+tools.map(function(t){ return '<button type="button" class="wbt" data-tool="'+t[0]+'" title="'+t[2]+'">'+t[1]+'</button>'; }).join('')+
    '<span class="wbsep"></span>'+WB_COLS.map(function(c){ return '<button type="button" class="wbc" data-col="'+c+'" style="background:'+c+'" title="Colour"></button>'; }).join('')+
    '<span class="wbsep"></span><input type="range" min="1" max="24" value="4" class="wbsz" title="Size"><span class="wbsep"></span>'+
    '<button type="button" data-a="undo" title="Undo">↶</button><button type="button" data-a="redo" title="Redo">↷</button><button type="button" data-a="bg" title="Background">▦</button><button type="button" data-a="clear" title="Clear page">🗑</button>'+
    '<span class="wbsep"></span><button type="button" data-a="prev" title="Previous page">◀</button><span class="wbpg"></span><button type="button" data-a="next" title="Next / new page">▶</button>'+
    '<span class="wbsep"></span><button type="button" data-a="save" title="Save as picture">💾</button></div><div class="wbbody"><div class="wbq"><div class="wbqh"><b>📌 Question</b><button type="button" class="wbqt">Hide question</button></div><div class="wbqc"></div></div><canvas class="wbcv"></canvas></div>';
  document.body.appendChild(d); d.querySelector('.wbqt').addEventListener('click',function(){ var q=d.querySelector('.wbq'); q.classList.toggle('min'); this.textContent=q.classList.contains('min')?'Show question':'Hide question'; setTimeout(function(){ wbSize(); wbDraw(); },20); });
  WB.cv=d.querySelector('canvas.wbcv'); WB.ctx=WB.cv.getContext('2d');
  d.querySelector('.wbbar').addEventListener('click',function(ev){ var b=ev.target.closest('button'); if(!b) return;
    if(b.dataset.tool){ WB.tool=b.dataset.tool; wbUI(); return; } if(b.dataset.col){ WB.color=b.dataset.col; wbUI(); return; }
    var a=b.dataset.a, P=WB.pages[WB.pg];
    if(a==='undo'&&P.length){ WB.redo.push(P.pop()); } else if(a==='redo'&&WB.redo.length){ P.push(WB.redo.pop()); } else if(a==='clear'&&P.length){ WB.pages[WB.pg]=[]; WB.redo=[]; }
    else if(a==='bg'){ WB.bg={grid:'lines',lines:'plain',plain:'grid'}[WB.bg]; } else if(a==='prev'&&WB.pg>0){ WB.pg--; WB.redo=[]; } else if(a==='next'){ WB.pg++; if(WB.pg>=WB.pages.length) WB.pages.push([]); WB.redo=[]; }
    else if(a==='save'){ try{ var l=document.createElement('a'); l.download='whiteboard-page-'+(WB.pg+1)+'.png'; l.href=wbExport(); l.click(); }catch(e){} }
    else if(a==='close'){ wbToggle(false); return; }
    wbStore(); wbDraw(); wbUI(); });
  d.querySelector('.wbsz').addEventListener('input',function(){ WB.size=parseInt(this.value,10); });
  var cv=WB.cv; cv.addEventListener('pointerdown',wbDown); cv.addEventListener('pointermove',wbMove); cv.addEventListener('pointerup',wbUp); cv.addEventListener('pointercancel',wbUp);
  window.addEventListener('resize',function(){ if(WB.on){ wbSize(); wbDraw(); } }); }
function wbUI(){ var d=document.getElementById('wbOv'); if(!d) return; d.querySelectorAll('.wbt').forEach(function(b){ b.classList.toggle('on',b.dataset.tool===WB.tool); }); d.querySelectorAll('.wbc').forEach(function(b){ b.classList.toggle('on',b.dataset.col===WB.color); }); d.querySelector('.wbpg').textContent=(WB.pg+1)+' / '+WB.pages.length; }
function wbSize(){ var cv=WB.cv, r=cv.getBoundingClientRect(), dpr=window.devicePixelRatio||1; cv.width=Math.round(r.width*dpr); cv.height=Math.round(r.height*dpr); WB.ctx.setTransform(dpr,0,0,dpr,0,0); if(!WB.w0) WB.w0=r.width; WB.sc=r.width/WB.w0; }
function wbP(e){ var r=WB.cv.getBoundingClientRect(); return [(e.clientX-r.left)/WB.sc,(e.clientY-r.top)/WB.sc]; }
function wbDown(e){ e.preventDefault(); var p=wbP(e);
  if(WB.tool==='text'){ wbText(p); return; } WB.cv.setPointerCapture(e.pointerId);
  WB.cur={t:WB.tool,c:WB.color,s:WB.tool==='hl'?Math.max(12,WB.size*3):(WB.tool==='er'?Math.max(18,WB.size*4):WB.size),pts:[p],a:p,b:p}; }
function wbMove(e){ if(!WB.cur) return; var p=wbP(e); if(WB.cur.t==='pen'||WB.cur.t==='hl'||WB.cur.t==='er') WB.cur.pts.push(p); else WB.cur.b=p; wbDraw(); }
function wbUp(){ if(!WB.cur) return; WB.pages[WB.pg].push(WB.cur); WB.cur=null; WB.redo=[]; wbStore(); wbDraw(); }
function wbText(p){ var d=document.getElementById('wbOv'), r=WB.cv.getBoundingClientRect(); var inp=document.createElement('input'); inp.className='wbin'; inp.placeholder='Type, then Enter';
  inp.style.left=(r.left+p[0]*WB.sc)+'px'; inp.style.top=(r.top+p[1]*WB.sc-14)+'px'; inp.style.color=WB.color; d.appendChild(inp); inp.focus(); setTimeout(function(){ inp.focus(); },60);
  var fin=function(){ if(inp._d) return; inp._d=1; var v=inp.value.trim(); inp.remove(); if(v){ WB.pages[WB.pg].push({t:'text',c:WB.color,s:Math.max(24,WB.size*5),a:p,str:v}); WB.redo=[]; wbStore(); wbDraw(); } };
  inp.addEventListener('keydown',function(ev){ if(ev.key==='Enter') fin(); if(ev.key==='Escape'){ inp.value=''; fin(); } }); setTimeout(function(){ inp.addEventListener('blur',fin); },300); }
function wbShape(c,o){ var k=WB.sc; c.save(); c.lineCap='round'; c.lineJoin='round'; c.strokeStyle=c.fillStyle=o.c; c.lineWidth=o.s*k; c.globalAlpha=o.t==='hl'?0.35:1; c.globalCompositeOperation=o.t==='er'?'destination-out':'source-over';
  if(o.t==='pen'||o.t==='hl'||o.t==='er'){ c.beginPath(); o.pts.forEach(function(p,i){ if(i) c.lineTo(p[0]*k,p[1]*k); else c.moveTo(p[0]*k,p[1]*k); }); if(o.pts.length===1) c.lineTo(o.pts[0][0]*k+0.1,o.pts[0][1]*k); c.stroke(); }
  else if(o.t==='line'||o.t==='arrow'){ c.beginPath(); c.moveTo(o.a[0]*k,o.a[1]*k); c.lineTo(o.b[0]*k,o.b[1]*k); c.stroke(); if(o.t==='arrow'){ var an=Math.atan2(o.b[1]-o.a[1],o.b[0]-o.a[0]), h=(10+o.s*2)*k; c.beginPath(); c.moveTo(o.b[0]*k,o.b[1]*k); c.lineTo(o.b[0]*k-h*Math.cos(an-0.45),o.b[1]*k-h*Math.sin(an-0.45)); c.lineTo(o.b[0]*k-h*Math.cos(an+0.45),o.b[1]*k-h*Math.sin(an+0.45)); c.closePath(); c.fill(); } }
  else if(o.t==='rect'){ c.strokeRect(o.a[0]*k,o.a[1]*k,(o.b[0]-o.a[0])*k,(o.b[1]-o.a[1])*k); }
  else if(o.t==='ell'){ c.beginPath(); c.ellipse((o.a[0]+o.b[0])/2*k,(o.a[1]+o.b[1])/2*k,Math.abs(o.b[0]-o.a[0])/2*k,Math.abs(o.b[1]-o.a[1])/2*k,0,0,Math.PI*2); c.stroke(); }
  else if(o.t==='text'){ c.font=(o.s*k)+'px "Source Sans 3",sans-serif'; c.textBaseline='middle'; c.fillText(o.str,o.a[0]*k,o.a[1]*k); }
  c.restore(); }
function wbBg(c,W,H,bg){ c.fillStyle='#ffffff'; c.fillRect(0,0,W,H); if(bg==='plain') return; c.strokeStyle=bg==='grid'?'#e5e7eb':'#dbeafe'; c.lineWidth=1; var g=28*WB.sc; c.beginPath(); for(var y=g;y<H;y+=g){ c.moveTo(0,y); c.lineTo(W,y); } if(bg==='grid') for(var x=g;x<W;x+=g){ c.moveTo(x,0); c.lineTo(x,H); } c.stroke(); }
function wbDraw(){ var c=WB.ctx, r=WB.cv.getBoundingClientRect(), W=r.width, H=r.height; c.clearRect(0,0,W,H);
  var ink=document.createElement('canvas'), dpr=window.devicePixelRatio||1; ink.width=WB.cv.width; ink.height=WB.cv.height; var ic=ink.getContext('2d'); ic.setTransform(dpr,0,0,dpr,0,0);
  WB.pages[WB.pg].concat(WB.cur?[WB.cur]:[]).forEach(function(o){ wbShape(ic,o); });
  wbBg(c,W,H,WB.bg); c.save(); c.setTransform(1,0,0,1,0,0); c.drawImage(ink,0,0); c.restore(); }
function wbExport(){ return WB.cv.toDataURL('image/png'); }
function wbFillQ(){ var d=document.getElementById('wbOv'); if(!d) return; var box=d.querySelector('.wbq'), c=d.querySelector('.wbqc'), q=document.querySelector('#wrap .qcard');
  if(!q){ box.style.display='none'; return; } box.style.display='';
  var cl=q.cloneNode(true); cl.removeAttribute('id'); cl.querySelectorAll('[id]').forEach(function(e){ e.removeAttribute('id'); });
  cl.querySelectorAll('input,button,select,textarea').forEach(function(e){ e.setAttribute('tabindex','-1'); e.disabled=true; });
  cl.querySelectorAll('.feedback,.step-badge,.quiz-hint,.plw-tools,.plw-msg').forEach(function(e){ e.remove(); });
  cl.querySelectorAll('canvas').forEach(function(e){ e.remove(); });
  c.innerHTML=''; c.appendChild(cl); var tdef=(TAB_DEFS.find(function(t){return t.id===activeTab;})||{}).label||''; var h=d.querySelector('.wbqh b'); if(h) h.textContent='📌 '+tdef+' · Question '+(((state.tabs[activeTab]||{}).idx||0)+1); }
function wbToggle(on){ WB.on=(on===undefined)?!WB.on:on; wbBuild(); var d=document.getElementById('wbOv'); d.classList.toggle('show',WB.on); document.body.classList.toggle('wb-open',WB.on);
  if(WB.on){ wbLoad(); wbFillQ(); setTimeout(function(){ wbSize(); wbDraw(); wbUI(); },30); } }
(function(){ var f=document.createElement('button'); f.type='button'; f.id='wbFab'; f.className='wb-fab'; f.innerHTML='🧑‍🏫 <span>Whiteboard</span>'; f.title='Open the whiteboard'; f.addEventListener('click',function(){ wbToggle(true); }); document.body.appendChild(f); })();
(function(){ var _rs=renderSlide; renderSlide=function(){ _rs.apply(this,arguments); var f=document.getElementById('wbFab'); if(f) f.style.display=MODE?'':'none'; }; })();


/* ================= v7: scatter-graph plotter ================= */
var SCT={};
function scPts(s){ s=String(s||'').trim(); if(!s) return []; return s.split(/\s*;\s*/).filter(Boolean).map(function(p){ var a=p.replace(/[()]/g,'').split(/\s*,\s*/); return [parseFloat(a[0]),parseFloat(a[1])]; }).filter(function(p){ return isFinite(p[0])&&isFinite(p[1]); }); }
function scEqPts(inp,key,tolx,toly){ var A=scPts(inp),B=scPts(key); if(!A.length||A.length!==B.length) return false; var used=B.map(function(){return false;});
  return A.every(function(p){ for(var j=0;j<B.length;j++){ if(!used[j]&&Math.abs(p[0]-B[j][0])<=tolx+1e-9&&Math.abs(p[1]-B[j][1])<=toly+1e-9){ used[j]=true; return true; } } return false; }); }
function scLine(s){ var m=String(s||'').match(/^line:\(([^,]+),([^)]+)\)-\(([^,]+),([^)]+)\)/); if(!m) return null; var x1=+m[1],y1=+m[2],x2=+m[3],y2=+m[4]; if(Math.abs(x2-x1)<1e-9) return null; var k=(y2-y1)/(x2-x1); return {m:k,c:y1-k*x1}; }
(function(){ var _am=answerMatches; answerMatches=function(input,answer,accept,expr){
  if(expr==='spts'||expr==='slbf'){ if(input===undefined||input===null||String(input).trim()==='') return false;
    var meta=String((accept&&accept[0])||''); var mm=meta.match(/tol:([\d.]+),([\d.]+)/), tx=mm?+mm[1]:0.5, ty=mm?+mm[2]:0.5;
    if(expr==='spts') return scEqPts(input,answer,tx,ty);
    if(String(input).trim()===String(answer).trim()) return true;
    var L=scLine(input), k=String(answer).split(','), m=+k[0], c=+k[1], tol=+k[2], xa=+k[3], xb=+k[4]; if(!L) return false;
    return [xa,xb].every(function(x){ return Math.abs((L.m*x+L.c)-(m*x+c))<=tol; }); }
  return _am.apply(this,arguments); }; })();
function scDraw(w){ var st=w._st, W=360, H=300, L=52, R=14, T=14, B=44, X=function(x){ return L+(x-st.xlo)/(st.xhi-st.xlo)*(W-L-R); }, Y=function(y){ return H-B-(y-st.ylo)/(st.yhi-st.ylo)*(H-T-B); }, h='';
  function line(x1,y1,x2,y2,sty){ return '<line x1="'+x1.toFixed(1)+'" y1="'+y1.toFixed(1)+'" x2="'+x2.toFixed(1)+'" y2="'+y2.toFixed(1)+'" style="'+sty+'"/>'; }
  var fmt=function(v){ var a=Math.abs(v); return (a>=10000? (v/1000)+'k' : String(Math.round(v*100)/100)).replace('-','−'); };
  if(st.xminor) for(var x=st.xlo;x<=st.xhi+1e-9;x+=st.xminor) h+=line(X(x),Y(st.ylo),X(x),Y(st.yhi),'stroke:var(--rule);stroke-width:.6');
  if(st.yminor) for(var y=st.ylo;y<=st.yhi+1e-9;y+=st.yminor) h+=line(X(st.xlo),Y(y),X(st.xhi),Y(y),'stroke:var(--rule);stroke-width:.6');
  for(var x2=st.xlo;x2<=st.xhi+1e-9;x2+=st.xstep){ h+=line(X(x2),Y(st.ylo),X(x2),Y(st.yhi),'stroke:var(--rule);stroke-width:1.2'); h+='<text x="'+X(x2).toFixed(1)+'" y="'+(H-B+15)+'" text-anchor="middle" style="font:11px sans-serif;fill:var(--ink-soft)">'+fmt(x2)+'</text>'; }
  for(var y2=st.ylo;y2<=st.yhi+1e-9;y2+=st.ystep){ h+=line(X(st.xlo),Y(y2),X(st.xhi),Y(y2),'stroke:var(--rule);stroke-width:1.2'); h+='<text x="'+(L-5)+'" y="'+(Y(y2)+4).toFixed(1)+'" text-anchor="end" style="font:11px sans-serif;fill:var(--ink-soft)">'+fmt(y2)+'</text>'; }
  h+=line(X(st.xlo),Y(st.ylo),X(st.xhi),Y(st.ylo),'stroke:var(--ink);stroke-width:1.6')+line(X(st.xlo),Y(st.ylo),X(st.xlo),Y(st.yhi),'stroke:var(--ink);stroke-width:1.6');
  h+='<text x="'+((L+W-R)/2)+'" y="'+(H-6)+'" text-anchor="middle" style="font:600 12.5px sans-serif;fill:var(--ink)">'+esc(st.xlab)+'</text>';
  h+='<text transform="translate(13,'+((T+H-B)/2)+') rotate(-90)" text-anchor="middle" style="font:600 12.5px sans-serif;fill:var(--ink)">'+esc(st.ylab)+'</text>';
  if(st.line){ var a=st.line, xs=[st.xlo,st.xhi].map(function(x){ return [x,a[0]*x+a[1]]; }); h+='<g clip-path="url(#scclip'+w._n+')">'+line(X(xs[0][0]),Y(xs[0][1]),X(xs[1][0]),Y(xs[1][1]),'stroke:var(--accent-text);stroke-width:2')+'</g>'; }
  function cross(px,py,col,sz){ return line(px-sz,py-sz,px+sz,py+sz,'stroke:'+col+';stroke-width:2.4')+line(px-sz,py+sz,px+sz,py-sz,'stroke:'+col+';stroke-width:2.4'); }
  st.fixed.forEach(function(p){ h+=cross(X(p[0]),Y(p[1]),'var(--ink)',4.5); });
  if(st.key){ if(st.mode==='spts') scPts(st.key).forEach(function(p){ h+='<circle cx="'+X(p[0]).toFixed(1)+'" cy="'+Y(p[1]).toFixed(1)+'" r="8" style="fill:none;stroke:var(--success);stroke-width:2.5"/>'; });
    else { var k=st.key.split(',').map(Number); h+='<g clip-path="url(#scclip'+w._n+')">'+line(X(k[3]),Y(k[0]*k[3]+k[1]),X(k[4]),Y(k[0]*k[4]+k[1]),'stroke:var(--success);stroke-width:3;stroke-dasharray:6 5')+'</g>'; } }
  st.pts.forEach(function(p){ h+=cross(X(p[0]),Y(p[1]),'var(--danger)',6); });
  if(st.mode==='slbf'){ if(st.lp.length===2){ var P=st.lp, k2=(P[1][1]-P[0][1])/(P[1][0]-P[0][0]||1e-9), c2=P[0][1]-k2*P[0][0];
      var ya=k2*st.xlo+c2, yb=k2*st.xhi+c2; h+='<g clip-path="url(#scclip'+w._n+')">'+line(X(st.xlo),Y(ya),X(st.xhi),Y(yb),'stroke:var(--danger);stroke-width:2.6')+'</g>'; }
    st.lp.forEach(function(p){ h+='<circle cx="'+X(p[0]).toFixed(1)+'" cy="'+Y(p[1]).toFixed(1)+'" r="5" style="fill:var(--danger)"/>'; }); }
  w.querySelector('.scw-svg').innerHTML='<svg viewBox="0 0 '+W+' '+H+'" style="width:100%;max-width:520px;touch-action:manipulation;overflow:hidden"><clipPath id="scclip'+w._n+'"><rect x="'+L+'" y="'+T+'" width="'+(W-L-R)+'" height="'+(H-T-B)+'"/></clipPath>'+h+'</svg>';
  w._inv=function(px,py){ return [st.xlo+(px-L)/(W-L-R)*(st.xhi-st.xlo), st.ylo+(H-B-py)/(H-T-B)*(st.yhi-st.ylo)]; }; w._W=W; w._H=H; }
function scEnc(st){ if(st.mode==='spts') return st.pts.map(function(p){ return p[0]+','+p[1]; }).join('; ');
  if(st.lp.length<2) return ''; return 'line:('+st.lp[0][0]+','+st.lp[0][1]+')-('+st.lp[1][0]+','+st.lp[1][1]+')'; }
function scSave(w){ var st=w._st, enc=scEnc(st); scDraw(w); var inp=w._inp; if(inp&&!inp.disabled){ inp.value=enc; inp.dispatchEvent(new Event('input',{bubbles:true})); }
  try{ SCT[w._key]=JSON.stringify({pts:st.pts,lp:st.lp}); }catch(e){}
  var sm=w.querySelector('.scw-sum'); if(sm) sm.innerHTML= st.mode==='spts' ? (st.pts.length?'Points plotted: <b>'+st.pts.length+'</b>':'') : (st.lp.length===2?'Line drawn — tap ↩ Undo to move it.':(st.lp.length?'Tap a second point on your line.':'')); }
function scTap(w,ev){ var st=w._st; if(st.ro) return; var svg=w.querySelector('svg'), r=svg.getBoundingClientRect(), p=w._inv((ev.clientX-r.left)*w._W/r.width,(ev.clientY-r.top)*w._H/r.height);
  if(p[0]<st.xlo||p[0]>st.xhi||p[1]<st.ylo||p[1]>st.yhi) return;
  var q=[Math.round(p[0]/st.xsnap)*st.xsnap, Math.round(p[1]/st.ysnap)*st.ysnap]; q=[+q[0].toFixed(6),+q[1].toFixed(6)];
  if(st.mode==='spts'){ var i=st.pts.findIndex(function(a){ return Math.abs(a[0]-q[0])<1e-9&&Math.abs(a[1]-q[1])<1e-9; }); if(i>=0) st.pts.splice(i,1); else st.pts.push(q); }
  else { if(st.lp.length>=2) st.lp=[]; if(!(st.lp.length===1&&Math.abs(st.lp[0][0]-q[0])<1e-9)) st.lp.push(q); }
  scSave(w); }
var SCN=0;
function scInit(){ document.querySelectorAll('.scatw').forEach(function(w){ if(w._st) return; w._n=++SCN;
  var figd=w.closest('.fig'), line=figd&&figd.nextElementSibling, inp=(w.dataset.mode&&line)?line.querySelector('.blank-input'):null; w._inp=inp||null;
  if(inp){ inp.setAttribute('tabindex','-1'); inp.setAttribute('inputmode','none'); inp.style.cssText='position:absolute;opacity:0;width:1px;height:1px;padding:0;border:0;pointer-events:none;'; }
  var D=w.dataset, num=function(k,d){ var v=parseFloat(D[k]); return isFinite(v)?v:d; };
  var st={mode:D.mode||'',xlo:num('xlo',0),xhi:num('xhi',10),xstep:num('xstep',1),xminor:num('xminor',0),ylo:num('ylo',0),yhi:num('yhi',10),ystep:num('ystep',1),yminor:num('yminor',0),
    xsnap:num('xsnap',num('xminor',0)||num('xstep',1)),ysnap:num('ysnap',num('yminor',0)||num('ystep',1)),xlab:D.xlab||'',ylab:D.ylab||'',fixed:scPts(D.pts),line:D.line?D.line.split(',').map(Number):null,pts:[],lp:[],ro:!!(inp&&inp.disabled),key:null};
  w._st=st; w._key=MODE+'|'+activeTab+'|'+state.tabs[activeTab].idx+'|'+(inp?inp.dataset.step:'')+'|'+(D.id||'');
  var sv=SCT[w._key]; if(sv){ try{ var o=JSON.parse(sv); st.pts=o.pts||[]; st.lp=o.lp||[]; }catch(e){} }
  else if(inp&&inp.value){ if(st.mode==='spts') st.pts=scPts(inp.value); else { var m=inp.value.match(/^line:\(([^,]+),([^)]+)\)-\(([^,]+),([^)]+)\)/); if(m) st.lp=[[+m[1],+m[2]],[+m[3],+m[4]]]; } }
  if(st.ro && inp && D.key && MODE!=='quiz'){ if(!answerMatches(inp.value,D.key,D.meta?[D.meta]:[],st.mode)) st.key=D.key; }
  var tip=st.mode==='spts'?'Tap the grid to plot each point (tap a point again to remove it).':(st.mode==='slbf'?'Tap two points to draw your line of best fit (tap again to start over).':'');
  w.innerHTML='<div class="scw-svg"></div>'+(st.mode&&!st.ro?'<div class="plw-msg">'+tip+'</div><div class="plw-tools"><button type="button" data-a="undo">↩ Undo</button><button type="button" data-a="clear">🗑 Clear</button></div>':'')+'<div class="scw-sum"></div>'+(st.key?'<div class="plw-key">Correct answer shown in <b style="color:var(--success)">green</b>.</div>':'');
  w.addEventListener('click',function(ev){ var b=ev.target.closest('button[data-a]'); if(!b) return; ev.preventDefault(); if(b.dataset.a==='clear'){ st.pts=[]; st.lp=[]; } else { if(st.mode==='spts') st.pts.pop(); else st.lp.pop(); } scSave(w); });
  if(st.mode) w.querySelector('.scw-svg').addEventListener('click',function(ev){ scTap(w,ev); });
  scDraw(w); var sm=w.querySelector('.scw-sum'); if(sm&&st.mode==='spts'&&st.pts.length) sm.innerHTML='Points plotted: <b>'+st.pts.length+'</b>'; }); }
(function(){ var _rs=renderSlide; renderSlide=function(){ _rs.apply(this,arguments); try{ if(document.querySelector('#wrap .scatw')){ scInit();
  var sl=SLIDES[activeTab][state.tabs[activeTab].idx]; if(sl&&sl.flat&&sl.flat.every(function(s){ return !s.expr||s.expr==='spts'||s.expr==='slbf'||s.expr==='plot1'||s.expr==='plot2'; })) document.querySelectorAll('#wrap .quiz-hint').forEach(function(q){ if(/Type expressions/.test(q.textContent)) q.remove(); }); } }catch(e){ console.log('scat',e); } }; })();


/* ================= calculus answer mode ================= */
function calcCompile(src){
  var s=String(src).replace(/\s+/g,'').replace(/[×∗·]/g,'*').replace(/÷/g,'/').replace(/[−–—]/g,'-')
    .replace(/²/g,'^(2)').replace(/³/g,'^(3)').replace(/π/g,'#').replace(/θ/g,'q').replace(/eˣ/g,'e^x');
  if(s.indexOf('=')>=0) s=s.slice(s.lastIndexOf('=')+1);
  var FN=['sqrt','cbrt','abs','ln','log','exp','sin','cos','tan','sec','csc','cot','pi'];
  var i=0,toks=[];
  while(i<s.length){
    var ch=s[i];
    if(/[0-9.]/.test(ch)){ var j=i; while(j<s.length&&/[0-9.]/.test(s[j])) j++; toks.push({k:'n',v:parseFloat(s.slice(i,j))}); i=j; continue; }
    if(ch==='√'){ toks.push({k:'f',v:'sqrt'}); i++; continue; }
    if(ch==='∛'){ toks.push({k:'f',v:'cbrt'}); i++; continue; }
    if(/[a-zA-Z#]/.test(ch)){
      var hit=null; for(var q=0;q<FN.length;q++){ if(s.substr(i,FN[q].length).toLowerCase()===FN[q]){ hit=FN[q]; break; } }
      if(hit==='pi'){ toks.push({k:'v',v:'#'}); i+=2; continue; }
      if(hit){ toks.push({k:'f',v:hit}); i+=hit.length; continue; }
      toks.push({k:'v',v:ch}); i++; continue; }
    if('+-*/^()|'.indexOf(ch)>=0){ toks.push({k:ch}); i++; continue; }
    return null;
  }
  // absolute value bars -> abs( )
  var t2=[],open=false; for(var a=0;a<toks.length;a++){ var tk=toks[a]; if(tk.k==='|'){ if(!open){ t2.push({k:'f',v:'abs'}); t2.push({k:'('}); open=true; } else { t2.push({k:')'}); open=false; } } else t2.push(tk); }
  toks=t2;
  var out=[];
  for(var t=0;t<toks.length;t++){ var A=toks[t], B=out[out.length-1];
    if(B&&(B.k==='n'||B.k==='v'||B.k===')')&&(A.k==='n'||A.k==='v'||A.k==='('||A.k==='f')) out.push({k:'&'});
    out.push(A); }
  var p=0; function pk(){ return out[p]; }
  var F={sqrt:Math.sqrt,cbrt:Math.cbrt,ln:Math.log,log:function(x){return Math.log(x)/Math.LN10;},exp:Math.exp,sin:Math.sin,cos:Math.cos,tan:Math.tan,
    sec:function(x){return 1/Math.cos(x);},csc:function(x){return 1/Math.sin(x);},cot:function(x){return 1/Math.tan(x);},abs:Math.abs};
  function E(){ var n=T(); while(pk()&&(pk().k==='+'||pk().k==='-')){ var o=out[p++].k,r=T(); n=(function(l,r,o){return function(e){return o==='+'?l(e)+r(e):l(e)-r(e);};})(n,r,o);} return n; }
  function T(){ var n=I(); while(pk()&&(pk().k==='*'||pk().k==='/')){ var o=out[p++].k,r=I(); n=(function(l,r,o){return function(e){return o==='*'?l(e)*r(e):l(e)/r(e);};})(n,r,o);} return n; }
  function I(){ var n=U(); while(pk()&&pk().k==='&'){ p++; var r=P(); n=(function(l,r){return function(e){return l(e)*r(e);};})(n,r);} return n; }
  function U(){ if(pk()&&pk().k==='-'){ p++; var u=U(); return function(e){return -u(e);}; } if(pk()&&pk().k==='+'){ p++; return U(); } return P(); }
  function P(){ var b=Aa(); if(pk()&&pk().k==='^'){ p++; var x=U(); return function(e){return Math.pow(b(e),x(e));}; } return b; }
  function Aa(){ var t=out[p++]; if(!t) throw 0;
    if(t.k==='n') return function(){return t.v;};
    if(t.k==='v'){ if(t.v==='#') return function(){return Math.PI;}; if(t.v==='e') return function(){return Math.E;}; return function(e){return e[t.v];}; }
    if(t.k==='('){ var n=E(); if(!pk()||pk().k!==')') throw 0; p++; return n; }
    if(t.k==='f'){ var fn=F[t.v]; var ex=null;
      if(pk()&&pk().k==='^'){ p++; ex=Aa(); if(pk()&&pk().k==='&') p++; }            // sin^2(x)
      var arg; if(pk()&&pk().k==='('){ p++; arg=E(); if(!pk()||pk().k!==')') throw 0; p++; } else { arg=P(); while(pk()&&pk().k==='&'&&out[p+1]&&(out[p+1].k==='n'||(out[p+1].k==='v'&&out[p+1].v!=='e'))){ p++; var nx=P(); arg=(function(l,r){return function(e){return l(e)*r(e);};})(arg,nx); } }
      return ex? function(e){ return Math.pow(fn(arg(e)),ex(e)); } : function(e){ return fn(arg(e)); }; }
    throw 0; }
  try{ var f=E(); if(p!==out.length) return null; return f; }catch(e){ return null; }
}
function calcEqual(input,answer){
  var f=calcCompile(input), g=calcCompile(answer); if(!f||!g) return false;
  var hits=0;
  for(var trial=0;trial<14;trial++){
    var env={}; 'abcdfghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ'.split('').forEach(function(c){ env[c]=0.35+Math.random()*2.3; });
    var x=f(env), y=g(env); if(!isFinite(x)||!isFinite(y)) continue;
    if(Math.abs(x-y)>1e-6*Math.max(1,Math.abs(x),Math.abs(y))) return false; hits++;
  }
  return hits>=4;
}
(function(){
  var _am=answerMatches;
  answerMatches=function(input,answer,accept,expr){
    if(expr==='expanded'){ if(input===undefined||input===null||String(input).trim()==='') return false; if(/[()\[\]]/.test(String(input))) return false; return _am.call(this,input,answer,accept,true); }
    if(expr==='calc'){ if(input===undefined||input===null||String(input).trim()==='') return false;
      if(calcEqual(input,answer)) return true; return (accept||[]).some(function(a){ return calcEqual(input,a); }); }
    return _am.apply(this,arguments); };
  var _kl=kbLayoutFor;
  kbLayoutFor=function(inp){ try{ var ts=state.tabs[activeTab], sl=SLIDES[activeTab][ts.idx], stp=sl.flat[parseInt(inp.dataset.step,10)]; if(stp.expr==='calc') return 'calc'; }catch(e){} return _kl(inp); };
  var _kp=kbPress;
  kbPress=function(k){ var m={'eˣ':'e^(','√':'√(','ln':'ln(','sin':'sin(','cos':'cos(','tan':'tan(','sec':'sec(','csc':'csc(','cot':'cot(','∛':'∛('}; if(KB.page==='calc'&&m[k]){ kbInsert(m[k]); return; } return _kp(k); };
})();


/* ================= v5: interactive plotting ================= */
var GP={};
function gpNum(s){ s=String(s).trim().replace(/[−–]/g,'-'); var m=s.match(/^(-?\d+(?:\.\d+)?)\/(\d+(?:\.\d+)?)$/); if(m) return parseFloat(m[1])/parseFloat(m[2]); var m2=s.match(/^(-?)(\d+) (\d+)\/(\d+)$/); if(m2) return (m2[1]?-1:1)*(+m2[2]+m2[3]/m2[4]); var v=parseFloat(s); return isFinite(v)&&/^-?\d*\.?\d+$/.test(s)?v:NaN; }
function gpIneq(src){ // -> {f:function(x,y), op:'<'|'<='|'>'|'>=', a,b,c} with f = lhs-rhs
  var s=String(src).replace(/≤/g,'<=').replace(/≥/g,'>=').replace(/\s+/g,'').replace(/−/g,'-');
  var m=s.match(/^(.*?)(<=|>=|<|>)(.*)$/); if(!m) return null;
  var L=calcCompile(m[1]), R=calcCompile(m[3]); if(!L||!R) return null;
  var f=function(x,y){ return L({x:x,y:y})-R({x:x,y:y}); };
  var d=f(0,0), a=f(1,0)-d, b=f(0,1)-d; return {f:f,op:m[2],a:a,b:b,c:-d,src:src};
}
function gpOpTxt(op){ return {'<':'<','<=':'≤','>':'>','>=':'≥'}[op]; }
function gpSat(I,x,y){ var v=I.f(x,y); if(I.op==='<') return v<-1e-9; if(I.op==='<=') return v<=1e-9; if(I.op==='>') return v>1e-9; return v>=-1e-9; }
function gpParseG(v){ var m=String(v||'').match(/^G:(-?[\d.]+),(-?[\d.]+);(-?[\d.]+),(-?[\d.]+);([sd]);(-?[\d.]+),(-?[\d.]+)$/); if(!m) return null;
  return {p:[[+m[1],+m[2]],[+m[3],+m[4]]], solid:m[5]==='s', sh:[+m[6],+m[7]]}; }
function gpParseN(v){ var m=String(v||'').match(/^N:([^;]+);([^;]+);([LRBO])$/); if(!m) return null;
  var vs=m[1].split(',').map(gpNum), cs=m[2].split(','); if(vs.some(isNaN)) return null; return {v:vs, c:cs.map(function(c){return c==='c';}), mode:m[3]}; }
function gpOpt(accept,pre){ var r=null; (accept||[]).forEach(function(a){ if(String(a).indexOf(pre)===0) r=String(a).slice(pre.length); }); return r; }
function gpCheckG(input,answer,accept){
  var I=gpIneq(gpOpt(accept,'INEQ:')||''), S=gpParseG(input); if(!I||!S) return false;
  var p=S.p; if(Math.abs(p[0][0]-p[1][0])<1e-9&&Math.abs(p[0][1]-p[1][1])<1e-9) return false;
  var tol=1e-7*Math.max(1,Math.abs(I.a),Math.abs(I.b),Math.abs(I.c));
  if(Math.abs(I.f(p[0][0],p[0][1]))>tol||Math.abs(I.f(p[1][0],p[1][1]))>tol) return false;
  var strict=(I.op==='<'||I.op==='>'); if(S.solid===strict) return false;
  if(Math.abs(I.f(S.sh[0],S.sh[1]))<tol) return false;
  return gpSat(I,S.sh[0],S.sh[1]);
}
function gpCheckN(input,answer){
  var S=gpParseN(input), K=gpParseN(answer); if(!S||!K) return false;
  if(S.mode!==K.mode||S.v.length!==K.v.length) return false;
  var sv=S.v.slice(), sc=S.c.slice(); if(sv.length===2&&sv[0]>sv[1]){ sv.reverse(); sc.reverse(); }
  for(var i=0;i<sv.length;i++){ if(Math.abs(sv[i]-K.v[i])>1e-6||sc[i]!==K.c[i]) return false; }
  return true;
}
function gpHumanG(v){ var S=gpParseG(v); if(!S) return v||'—'; return 'boundary through ('+S.p[0]+') and ('+S.p[1]+'), '+(S.solid?'solid':'dashed')+', shaded on the side of ('+S.sh+')'; }
function gpHumanN(v){ var S=gpParseN(v); if(!S) return v||'—'; var d=function(i){ return (S.c[i]?'closed':'open')+' dot at '+S.v[i]; };
  if(S.mode==='L') return d(0)+', shaded to the left'; if(S.mode==='R') return d(0)+', shaded to the right';
  return d(0)+' and '+d(1)+', shaded '+(S.mode==='B'?'between them':'outside them'); }
(function(){
  var _am=answerMatches;
  answerMatches=function(input,answer,accept,expr){
    if(expr==='gplot') return gpCheckG(input,answer,accept);
    if(expr==='nplot') return gpCheckN(input,answer);
    return _am.apply(this,arguments); };
  var _sat=slideAnswerText;
  slideAnswerText=function(slide,item,correctSide){
    if(slide.kind!=='blank'||!slide.flat.some(function(s){return s.expr==='gplot'||s.expr==='nplot';})) return _sat.apply(this,arguments);
    return slide.flat.map(function(step,si){ var ss=item.stepStates[si];
      return Object.keys(step.a).map(function(k){
        if(step.expr==='gplot') return correctSide ? 'the graph of '+(gpOpt(step.accept,'INEQ:')||'').replace(/<=/g,'≤').replace(/>=/g,'≥') : gpHumanG(ss.inputs[k]);
        if(step.expr==='nplot') return correctSide ? gpHumanN(step.a[k])+((gpOpt(step.accept,'INEQ:'))?' ('+gpOpt(step.accept,'INEQ:').replace(/<=/g,'≤').replace(/>=/g,'≥')+')':'') : gpHumanN(ss.inputs[k]);
        return correctSide ? step.a[k] : (ss.inputs[k] || '—'); }).join(', '); }).join('  |  ');
  };
  var _rs=renderSlide;
  renderSlide=function(){ _rs.apply(this,arguments); try{ gpEnhance(); grInitAll(); }catch(e){ console.log('gp',e); } };
})();
function gpStep(inp){ try{ var ts=state.tabs[activeTab], sl=SLIDES[activeTab][ts.idx]; return sl.flat[parseInt(inp.dataset.step,10)]; }catch(e){ return null; } }
function gpEnhance(){
  document.querySelectorAll('.blank-input').forEach(function(inp){
    var st=gpStep(inp); if(!st||(st.expr!=='gplot'&&st.expr!=='nplot')||inp.dataset.gp) return; inp.dataset.gp='1';
    inp.classList.add('gp-hidden'); inp.setAttribute('tabindex','-1'); inp.setAttribute('aria-hidden','true');
    var box=document.createElement('div'); box.className='gp-box';
    var line=inp.closest('.step-line'); (line||inp.parentNode).appendChild(box);
    var ts=state.tabs[activeTab], item=ts.items[ts.idx], ss=item.stepStates?item.stepStates[parseInt(inp.dataset.step,10)]:null;
    var done=inp.disabled, revealed=ss&&ss.status==='revealed';
    if(st.expr==='gplot') gpBuildG(box,inp,st,done,revealed); else gpBuildN(box,inp,st,done,revealed);
    var rn=line&&line.nextElementSibling; if(rn&&rn.classList.contains('reveal-note')){ var iq=gpOpt(st.accept,'INEQ:'); rn.textContent='Correct graph'+(iq?' of '+iq.replace(/<=/g,'≤').replace(/>=/g,'≥'):'')+' shown in green.'; }
  });
}
function gpKey(inp){ return (MODE||'')+'|'+activeTab+'|'+state.tabs[activeTab].idx+'|'+inp.dataset.step; }
function gpSet(inp,v){ inp.value=v; inp.dispatchEvent(new Event('input',{bubbles:true})); }
/* ---------- coordinate-plane widget ---------- */
function gpRange(st,def){ var r=gpOpt(st.accept,'R:'); if(!r) return def; var a=r.split(',').map(Number); return a.length>=2&&a.every(isFinite)?a:def; }
function gpClipHalf(poly,a,b,c,keepPos){ // keep points with s*(a x + b y - c) >= 0
  var s=keepPos?1:-1, out=[]; for(var i=0;i<poly.length;i++){ var P=poly[i], Q=poly[(i+1)%poly.length];
    var fp=s*(a*P[0]+b*P[1]-c), fq=s*(a*Q[0]+b*Q[1]-c);
    if(fp>=0) out.push(P); if((fp>=0)!==(fq>=0)){ var t=fp/(fp-fq); out.push([P[0]+t*(Q[0]-P[0]),P[1]+t*(Q[1]-P[1])]); } } return out; }
function gpBuildG(box,inp,st,done,revealed){
  var R=gpRange(st,[-8,8,-8,8]), x0=R[0],x1=R[1],y0=R[2],y1=R[3], W=320, H=Math.round(320*(y1-y0)/(x1-x0)), pad=0;
  var X=function(x){ return (x-x0)/(x1-x0)*W; }, Y=function(y){ return H-(y-y0)/(y1-y0)*H; };
  var S=gpParseG(inp.value)||{p:[],solid:true,sh:null}; if(!gpParseG(inp.value)){ if(GP[gpKey(inp)]) S=JSON.parse(JSON.stringify(GP[gpKey(inp)])); }
  var I=gpIneq(gpOpt(st.accept,'INEQ:')||'');
  box.innerHTML='<div class="gp-help">'+(done?'Your graph':'① Tap two grid points on the boundary line · ② choose Solid or Dashed · ③ tap the side to shade')+'</div>'+
    '<svg class="gp-svg" viewBox="-14 -14 '+(W+28)+' '+(H+28)+'" style="max-width:100%;touch-action:manipulation"></svg>'+
    (done?'':'<div class="gp-tools"><button type="button" data-k="s" class="gp-b">━ Solid (≤, ≥)</button><button type="button" data-k="d" class="gp-b">┅ Dashed (&lt;, &gt;)</button><button type="button" data-k="u" class="gp-b">↶ Undo</button><button type="button" data-k="c" class="gp-b">Clear</button></div>')+
    '<div class="gp-stat"></div>';
  var svg=box.querySelector('svg'), stat=box.querySelector('.gp-stat');
  function lineSeg(a,b,c){ // endpoints of a x + b y = c inside box
    var pts=[], add=function(x,y){ if(x>=x0-1e-9&&x<=x1+1e-9&&y>=y0-1e-9&&y<=y1+1e-9&&!pts.some(function(p){return Math.abs(p[0]-x)<1e-9&&Math.abs(p[1]-y)<1e-9;})) pts.push([x,y]); };
    if(Math.abs(b)>1e-12){ add(x0,(c-a*x0)/b); add(x1,(c-a*x1)/b); } if(Math.abs(a)>1e-12){ add((c-b*y0)/a,y0); add((c-b*y1)/a,y1); } return pts.slice(0,2); }
  function region(a,b,c,keepPos,fill){ var poly=gpClipHalf([[x0,y0],[x1,y0],[x1,y1],[x0,y1]],a,b,c,keepPos); if(poly.length<3) return '';
    return '<polygon points="'+poly.map(function(p){return X(p[0]).toFixed(1)+','+Y(p[1]).toFixed(1);}).join(' ')+'" style="fill:'+fill+';opacity:.28"/>'; }
  function draw(){
    var h='', i;
    for(i=Math.ceil(x0);i<=x1;i++) h+='<line x1="'+X(i)+'" y1="0" x2="'+X(i)+'" y2="'+H+'" style="stroke:var(--rule);stroke-width:'+(i===0?0:1)+'"/>';
    for(i=Math.ceil(y0);i<=y1;i++) h+='<line x1="0" y1="'+Y(i)+'" x2="'+W+'" y2="'+Y(i)+'" style="stroke:var(--rule);stroke-width:'+(i===0?0:1)+'"/>';
    if(x0<0&&x1>0) h+='<line x1="'+X(0)+'" y1="0" x2="'+X(0)+'" y2="'+H+'" style="stroke:var(--ink);stroke-width:1.6"/>';
    if(y0<0&&y1>0) h+='<line x1="0" y1="'+Y(0)+'" x2="'+W+'" y2="'+Y(0)+'" style="stroke:var(--ink);stroke-width:1.6"/>';
    var step=(x1-x0)>12?2:1; for(i=Math.ceil(x0);i<=x1;i++) if(i!==0&&i%step===0) h+='<text x="'+X(i)+'" y="'+(Y(0)+13)+'" text-anchor="middle" style="font:10px sans-serif;fill:var(--ink-soft)">'+String(i).replace('-','−')+'</text>';
    for(i=Math.ceil(y0);i<=y1;i++) if(i!==0&&i%step===0) h+='<text x="'+(X(0)-5)+'" y="'+(Y(i)+3.5)+'" text-anchor="end" style="font:10px sans-serif;fill:var(--ink-soft)">'+String(i).replace('-','−')+'</text>';
    h+='<text x="'+(W+4)+'" y="'+(Y(0)-4)+'" style="font:italic 12px serif;fill:var(--ink)">x</text><text x="'+(X(0)+5)+'" y="-3" style="font:italic 12px serif;fill:var(--ink)">y</text>';
    if(S.p.length===2){ var P=S.p, a=P[1][1]-P[0][1], b=P[0][0]-P[1][0], c=a*P[0][0]+b*P[0][1];
      if(Math.abs(a)>1e-12||Math.abs(b)>1e-12){
        if(S.sh){ var keep=(a*S.sh[0]+b*S.sh[1]-c)>0; h+=region(a,b,c,keep,'var(--accent-text)'); }
        var sg2=lineSeg(a,b,c); if(sg2.length===2) h+='<line x1="'+X(sg2[0][0])+'" y1="'+Y(sg2[0][1])+'" x2="'+X(sg2[1][0])+'" y2="'+Y(sg2[1][1])+'" style="stroke:var(--accent-text);stroke-width:2.6;'+(S.solid?'':'stroke-dasharray:8 6')+'"/>'; } }
    if((done||revealed)&&revealed&&I){ // correct answer in green
      var keepPos=I.op==='>'||I.op==='>='; h+=region(I.a,I.b,I.c,keepPos,'var(--success)'); var sg=lineSeg(I.a,I.b,I.c);
      if(sg.length===2) h+='<line x1="'+X(sg[0][0])+'" y1="'+Y(sg[0][1])+'" x2="'+X(sg[1][0])+'" y2="'+Y(sg[1][1])+'" style="stroke:var(--success);stroke-width:3;'+((I.op==='<'||I.op==='>')?'stroke-dasharray:8 6':'')+'"/>'; }
    S.p.forEach(function(p){ h+='<circle cx="'+X(p[0])+'" cy="'+Y(p[1])+'" r="5.5" style="fill:var(--danger)"/>'; });
    if(S.sh) h+='<text x="'+X(S.sh[0])+'" y="'+(Y(S.sh[1])+5)+'" text-anchor="middle" style="font:700 15px sans-serif;fill:var(--accent-text)">✚</text>';
    h+='<rect x="0" y="0" width="'+W+'" height="'+H+'" style="fill:transparent;stroke:var(--ink-soft);stroke-width:1" class="gp-hit"/>';
    svg.innerHTML=h;
    var msg = S.p.length<2 ? 'Point '+(S.p.length+1)+' of 2: tap a grid point on the boundary line.' : (!S.sh ? 'Line: '+(S.solid?'solid':'dashed')+'. Now tap a point on the side to shade.' : 'Boundary through ('+S.p[0]+') and ('+S.p[1]+'), '+(S.solid?'solid':'dashed')+', shaded side marked ✚. Press Check.');
    if(!done) stat.textContent=msg; else stat.textContent=S.p.length===2&&S.sh?gpHumanG(inp.value):'';
  }
  function save(){ GP[gpKey(inp)]=JSON.parse(JSON.stringify(S)); if(S.p.length===2&&S.sh) gpSet(inp,'G:'+S.p[0]+';'+S.p[1]+';'+(S.solid?'s':'d')+';'+S.sh); else gpSet(inp,''); }
  if(!done){
    svg.addEventListener('click',function(e){ var r=svg.getBoundingClientRect(), vb=svg.viewBox.baseVal, sx=(e.clientX-r.left)/r.width*vb.width+vb.x, sy=(e.clientY-r.top)/r.height*vb.height+vb.y;
      var x=x0+sx/W*(x1-x0), y=y0+(H-sy)/H*(y1-y0); if(x<x0-0.3||x>x1+0.3||y<y0-0.3||y>y1+0.3) return;
      if(S.p.length<2){ var gx=Math.round(x), gy=Math.round(y); if(S.p.length===1&&S.p[0][0]===gx&&S.p[0][1]===gy) return; S.p.push([gx,gy]); S.sh=null; }
      else { S.sh=[Math.round(x*2)/2,Math.round(y*2)/2]; var a=S.p[1][1]-S.p[0][1], b=S.p[0][0]-S.p[1][0], c=a*S.p[0][0]+b*S.p[0][1]; if(Math.abs(a*S.sh[0]+b*S.sh[1]-c)<1e-9){ S.sh=[Math.round(x*4)/4,Math.round(y*4)/4]; if(Math.abs(a*S.sh[0]+b*S.sh[1]-c)<1e-9) S.sh=null; } }
      save(); draw(); });
    box.querySelectorAll('.gp-b').forEach(function(b){ b.addEventListener('click',function(){ var k=b.dataset.k;
      if(k==='s') S.solid=true; else if(k==='d') S.solid=false; else if(k==='c'){ S={p:[],solid:S.solid,sh:null}; } else if(k==='u'){ if(S.sh) S.sh=null; else S.p.pop(); }
      box.querySelectorAll('.gp-b[data-k=s],.gp-b[data-k=d]').forEach(function(x){ x.classList.toggle('on',(x.dataset.k==='s')===S.solid); });
      save(); draw(); }); });
    box.querySelectorAll('.gp-b[data-k=s],.gp-b[data-k=d]').forEach(function(x){ x.classList.toggle('on',(x.dataset.k==='s')===S.solid); });
  }
  draw();
}
/* ---------- number-line widget ---------- */
function gpBuildN(box,inp,st,done,revealed){
  var R=gpRange(st,[-8,8]), lo=R[0], hi=R[1], W=320, H=70, X=function(v){ return 14+(v-lo)/(hi-lo)*(W-28); };
  var S=gpParseN(inp.value)||{v:[],c:[],mode:''}; var draft={v:['',''],c:['c','c'],n:1,mode:''};
  if(gpParseN(inp.value)){ var T=gpParseN(inp.value); draft.n=T.v.length; draft.v=[String(T.v[0]),T.v[1]!==undefined?String(T.v[1]):'']; draft.c=[T.c[0]?'c':'o',T.c[1]?'c':'o']; draft.mode=T.mode; }
  else { if(GP[gpKey(inp)]) draft=JSON.parse(JSON.stringify(GP[gpKey(inp)])); }
  var K=gpParseN(st.a[Object.keys(st.a)[0]]);
  box.innerHTML='<div class="gp-help">'+(done?'Your number line':'Choose 1 or 2 endpoints, type each value, pick open ○ / closed ● dots and the shading')+'</div>'+
    '<svg class="gp-svg" viewBox="0 0 '+W+' '+H+'" style="max-width:100%"></svg>'+
    (done?'':'<div class="gp-tools gp-n">'+
      '<span class="gp-lab">Endpoints:</span><button type="button" class="gp-b" data-n="1">1</button><button type="button" class="gp-b" data-n="2">2</button><br>'+
      '<span class="gp-lab">A =</span><input class="gp-in" data-i="0" inputmode="decimal" placeholder="value"><button type="button" class="gp-b" data-ci="0" data-c="o">○ open</button><button type="button" class="gp-b" data-ci="0" data-c="c">● closed</button><br>'+
      '<span class="gp-row2"><span class="gp-lab">B =</span><input class="gp-in" data-i="1" inputmode="decimal" placeholder="value"><button type="button" class="gp-b" data-ci="1" data-c="o">○ open</button><button type="button" class="gp-b" data-ci="1" data-c="c">● closed</button><br></span>'+
      '<span class="gp-lab">Shade:</span><span class="gp-sh1"><button type="button" class="gp-b" data-m="L">← left</button><button type="button" class="gp-b" data-m="R">right →</button></span><span class="gp-sh2"><button type="button" class="gp-b" data-m="B">between</button><button type="button" class="gp-b" data-m="O">outside</button></span></div>')+
    '<div class="gp-stat"></div>';
  var svg=box.querySelector('svg'), stat=box.querySelector('.gp-stat');
  function seg(a,b,col,y){ return '<line x1="'+X(a)+'" y1="'+y+'" x2="'+X(b)+'" y2="'+y+'" style="stroke:'+col+';stroke-width:5;stroke-linecap:round;opacity:.85"/>'; }
  function arrowTo(v,dir,col,y){ var e=dir<0?lo:hi; return seg(v,e,col,y)+'<path d="M'+X(e)+' '+y+' l'+(dir<0?8:-8)+' -6 v12 z" style="fill:'+col+'"/>'; }
  function dot(v,closed,col,y){ return '<circle cx="'+X(v)+'" cy="'+y+'" r="6" style="fill:'+(closed?col:'var(--card)')+';stroke:'+col+';stroke-width:2.4"/>'; }
  function paint(T,col,y){ if(!T) return ''; var h='', v=T.v.slice(), c=T.c.slice(); if(v.length===2&&v[0]>v[1]){ v.reverse(); c.reverse(); }
    if(T.mode==='L') h+=arrowTo(v[0],-1,col,y); else if(T.mode==='R') h+=arrowTo(v[0],1,col,y); else if(T.mode==='B') h+=seg(v[0],v[1],col,y); else if(T.mode==='O') h+=arrowTo(v[0],-1,col,y)+arrowTo(v[1],1,col,y);
    v.forEach(function(x,i){ h+=dot(x,c[i],col,y); }); return h; }
  function cur(){ var vs=draft.v.slice(0,draft.n).map(gpNum); if(vs.some(isNaN)||!draft.mode) return null; if(draft.n===1&&'LR'.indexOf(draft.mode)<0) return null; if(draft.n===2&&'BO'.indexOf(draft.mode)<0) return null;
    return {v:vs,c:draft.c.slice(0,draft.n).map(function(x){return x==='c';}),mode:draft.mode}; }
  function draw(){
    var h='<line x1="6" y1="40" x2="'+(W-6)+'" y2="40" style="stroke:var(--ink);stroke-width:1.6"/><path d="M'+(W-6)+' 40 l-8 -5 v10z M6 40 l8 -5 v10z" style="fill:var(--ink)"/>';
    var step=(hi-lo)>16?2:1; for(var i=Math.ceil(lo);i<=hi;i++){ h+='<line x1="'+X(i)+'" y1="35" x2="'+X(i)+'" y2="45" style="stroke:var(--ink);stroke-width:1"/>'; if(i%step===0) h+='<text x="'+X(i)+'" y="60" text-anchor="middle" style="font:11px sans-serif;fill:var(--ink-soft)">'+String(i).replace('-','−')+'</text>'; }
    if(revealed&&K) h+=paint(K,'var(--success)',22);
    var T=done?gpParseN(inp.value):cur(); h+=paint(T,'var(--accent-text)',40); svg.innerHTML=h;
    if(!done){ box.querySelectorAll('.gp-b[data-n]').forEach(function(b){ b.classList.toggle('on',+b.dataset.n===draft.n); });
      box.querySelector('.gp-row2').style.display=draft.n===2?'':'none'; box.querySelector('.gp-sh1').style.display=draft.n===1?'':'none'; box.querySelector('.gp-sh2').style.display=draft.n===2?'':'none';
      box.querySelectorAll('.gp-b[data-ci]').forEach(function(b){ b.classList.toggle('on',draft.c[+b.dataset.ci]===b.dataset.c); });
      box.querySelectorAll('.gp-b[data-m]').forEach(function(b){ b.classList.toggle('on',draft.mode===b.dataset.m); });
      stat.textContent = T ? gpHumanN('N:'+T.v.join(',')+';'+T.c.map(function(x){return x?'c':'o';}).join(',')+';'+T.mode)+'. Press Check.' : 'Fill in the endpoint value(s) and choose the shading.'; }
    else stat.textContent = T?gpHumanN(inp.value):'';
  }
  function save(){ GP[gpKey(inp)]=JSON.parse(JSON.stringify(draft)); var T=cur(); gpSet(inp, T? 'N:'+draft.v.slice(0,draft.n).map(function(s){return String(s).trim().replace(/[−–]/g,'-');}).join(',')+';'+draft.c.slice(0,draft.n).join(',')+';'+draft.mode : ''); }
  if(!done){
    box.querySelectorAll('.gp-in').forEach(function(f){ f.value=draft.v[+f.dataset.i]||''; f.addEventListener('input',function(){ draft.v[+f.dataset.i]=f.value; save(); draw(); }); });
    box.querySelectorAll('.gp-b').forEach(function(b){ b.addEventListener('click',function(){
      if(b.dataset.n){ draft.n=+b.dataset.n; draft.mode=''; } if(b.dataset.ci) draft.c[+b.dataset.ci]=b.dataset.c; if(b.dataset.m) draft.mode=b.dataset.m; save(); draw(); }); });
  }
  draw();
}
/* ---------- inequality grapher (explore tool) ---------- */
function grInitAll(root){ (root||document).querySelectorAll('.ineq-grapher:not([data-ok])').forEach(grInit); }
function grInit(el){
  el.dataset.ok='1'; var init=el.dataset.init||'y >= 2x - 1; x + y < 6';
  el.innerHTML='<div class="gr-head">📈 Inequality grapher</div><div class="gr-row"><input class="gr-in" value="'+esc(init)+'" aria-label="inequalities"><button type="button" class="gp-b gr-go">Plot</button></div>'+
    '<div class="gr-hint">Type one or more inequalities in x and y, separated by ; (e.g. 2x + 3y ≤ 6; x ≥ 0; y ≥ 0). The region that satisfies all of them is shaded; solid lines for ≤ ≥, dashed for &lt; &gt;.</div>'+
    '<canvas class="gr-cv" width="640" height="640"></canvas><div class="gr-msg"></div>';
  var cv=el.querySelector('canvas'), inp=el.querySelector('.gr-in'), msg=el.querySelector('.gr-msg');
  function plot(){
    var ctx=cv.getContext('2d'), W=cv.width, H=cv.height, x0=-10,x1=10,y0=-10,y1=10, cs=getComputedStyle(document.documentElement);
    var ink=cs.getPropertyValue('--ink').trim()||'#222', rule=cs.getPropertyValue('--rule').trim()||'#ddd', acc=cs.getPropertyValue('--accent-text').trim()||'#1F3B6B', card=cs.getPropertyValue('--card').trim()||'#fff';
    var parts=inp.value.split(/[;,]/).map(function(s){return s.trim();}).filter(Boolean), Is=[];
    for(var i=0;i<parts.length;i++){ var I=gpIneq(parts[i]); if(!I){ msg.textContent='Could not read “'+parts[i]+'”. Use x, y, numbers, + − × /, ^ and one of < > ≤ ≥ (or <= >=).'; return; } Is.push(I); }
    msg.textContent=Is.length?'Shaded: points satisfying '+parts.map(function(p){return p.replace(/<=/g,'≤').replace(/>=/g,'≥');}).join(' and ')+'.':'';
    var X=function(x){return (x-x0)/(x1-x0)*W;}, Y=function(y){return H-(y-y0)/(y1-y0)*H;};
    ctx.fillStyle=card; ctx.fillRect(0,0,W,H);
    var cell=4; ctx.fillStyle=acc; ctx.globalAlpha=0.28;
    for(var px=0;px<W;px+=cell) for(var py=0;py<H;py+=cell){ var x=x0+(px+cell/2)/W*(x1-x0), y=y1-(py+cell/2)/H*(y1-y0); if(Is.length&&Is.every(function(I){return gpSat(I,x,y);})) ctx.fillRect(px,py,cell,cell); }
    ctx.globalAlpha=1; ctx.strokeStyle=rule; ctx.lineWidth=1;
    for(var g=x0;g<=x1;g++){ ctx.beginPath(); ctx.moveTo(X(g),0); ctx.lineTo(X(g),H); ctx.stroke(); ctx.beginPath(); ctx.moveTo(0,Y(g)); ctx.lineTo(W,Y(g)); ctx.stroke(); }
    ctx.strokeStyle=ink; ctx.lineWidth=2; ctx.beginPath(); ctx.moveTo(X(0),0); ctx.lineTo(X(0),H); ctx.moveTo(0,Y(0)); ctx.lineTo(W,Y(0)); ctx.stroke();
    ctx.fillStyle=ink; ctx.font='20px sans-serif'; ctx.textAlign='center'; for(g=x0+2;g<=x1-1;g+=2){ if(g) { ctx.fillText(String(g),X(g),Y(0)+22); ctx.fillText(String(g),X(0)-16,Y(g)+7); } }
    Is.forEach(function(I){ // boundary f = 0 by sampling sign changes
      var strict=(I.op==='<'||I.op==='>'), n=320; ctx.fillStyle=acc;
      for(var i=0;i<n;i++) for(var j=0;j<n;j++){ var xa=x0+i/n*(x1-x0), ya=y0+j/n*(y1-y0), d=(x1-x0)/n;
        var f00=I.f(xa,ya), f10=I.f(xa+d,ya), f01=I.f(xa,ya+d);
        if((f00>0)!==(f10>0)||(f00>0)!==(f01>0)||Math.abs(f00)<1e-12){ if(strict&&((i+j)%14>6)) continue; ctx.fillRect(X(xa)-1.6,Y(ya)-1.6,3.2,3.2); } } });
  }
  el.querySelector('.gr-go').addEventListener('click',plot); inp.addEventListener('keydown',function(e){ if(e.key==='Enter') plot(); });
  plot();
}




CRIT_COL.E='#C0392B';CRIT_COL.F='#16A34A';CRIT_COL.G='#D97706';CRIT_COL.H='#DB2777';
(function(){ var _am=answerMatches; answerMatches=function(i,k,a,m){ if(typeof i==='string'){ i=i.replace(/^\s*\$\s*/,'').replace(/[−–—]/g,'-').replace(/(^|[^0-9a-zA-Z])\.(?=\d)/g,'$10.'); if(String(k).indexOf('°')<0) i=i.replace(/°/g,''); if((m===true||m==='calc') && !/x/i.test(String(k))) i=i.replace(/(\d|\)|[a-wyzA-WYZ])\s*[xX]\s*(?=[a-zA-Z0-9(])/g,'$1*'); if(!/C/.test(String(k))) i=i.replace(/\+\s*C\s*$/,''); } return _am.call(this,i,k,a,m); }; })();
window.__chk=function(i,k,a,m){ return answerMatches(i,k,a,m); };
var TIMED={"s1": 3300, "s2": 3300, "s3": 3300, "s4": 3300, "s5": 3300, "s6": 3300, "s7": 3300, "s8": 3300};

/* ================= vivid: objective colours ================= */
var VPAL=['#7C3AED','#0EA5E9','#10B981','#F59E0B','#EF4444','#EC4899','#14B8A6','#6366F1','#84CC16','#F97316'];
var VPAL2=['#A78BFA','#38BDF8','#34D399','#FBBF24','#F87171','#F472B6','#2DD4BF','#818CF8','#A3E635','#FB923C'];
function vLO(label){ var m=String(label||'').match(/\d+\.\d+[a-z]?/); return m?m[0]:null; }
var VCODES=[]; TAB_DEFS.forEach(function(t){ var c=vLO(t.label); if(c&&VCODES.indexOf(c)<0) VCODES.push(c); });
function vIdx(tabId){ if(tabId==='theory') return 0; if(tabId==='report') return 7; var t=TAB_DEFS.find(function(x){return x.id===tabId;}); var c=t&&vLO(t.label); var i=c?VCODES.indexOf(c):TAB_DEFS.indexOf(t); return ((i<0?0:i)%VPAL.length+VPAL.length)%VPAL.length; }
function vApply(){ var i=vIdx(activeTab), r=document.documentElement.style; r.setProperty('--tc',VPAL[i]); r.setProperty('--tc2',VPAL2[i]); r.setProperty('--tcs',VPAL[i]+'1A');
  document.querySelectorAll('#tabbar .tab-btn').forEach(function(b){ var j=vIdx(b.dataset.tab); b.style.setProperty('--tcb',VPAL[j]); b.style.setProperty('--tcbs',VPAL[j]+'22'); }); }
function vNotes(root){ root.querySelectorAll('section.note[data-lo]').forEach(function(n){ var j=VCODES.indexOf(n.dataset.lo); if(j<0) return; n.style.setProperty('--nc',VPAL[j%VPAL.length]); });
  root.querySelectorAll('.lo-chip[data-lo]').forEach(function(n){ var j=VCODES.indexOf(n.dataset.lo); n.style.background=VPAL[(j<0?0:j)%VPAL.length]; }); }

/* ================= vivid: timed objective tests ================= */
var TMR={iv:null};
function tmFmt(s){ s=Math.max(0,Math.ceil(s)); return Math.floor(s/60)+':'+String(s%60).padStart(2,'0'); }
function tmLeft(ts){ return TIMED[activeTab]-(Date.now()-ts.tmStart)/1000; }
function tmStop(){ if(TMR.iv){ clearInterval(TMR.iv); TMR.iv=null; } }
function tmFinish(ts,auto){ tmStop(); ts.tmDone=true; ts.tmUsed=Math.min(TIMED[activeTab],Math.round((Date.now()-ts.tmStart)/1000)); ts.tmAuto=!!auto; ts.idx=SLIDES[activeTab].length-1; renderQuizResults(); if(auto) try{ showToast('⏰ Time is up! Your test has been submitted.'); }catch(e){} }
function tmTick(){ try{ if(MODE!=='quiz'||!TIMED[activeTab]) { tmStop(); return; } var ts=state.tabs[activeTab]; if(!ts.tmStart||ts.tmDone){ tmStop(); return; }
  var left=tmLeft(ts), bar=document.querySelector('#wrap .tm-bar'); if(left<=0){ tmFinish(ts,true); return; }
  if(bar){ bar.querySelector('.tm-t').textContent=tmFmt(left); bar.querySelector('.tm-fill').style.width=Math.max(0,left/TIMED[activeTab]*100)+'%'; bar.classList.toggle('low',left<=60); } }catch(e){} }
function tmReset(ts){ ts.items=SLIDES[activeTab].map(function(sl){ return blankItem(sl); }); ts.idx=0; ts.maxReached=0; delete ts.tmStart; delete ts.tmDone; delete ts.tmUsed; delete ts.tmAuto; ts.recorded=false; }
function tmStartCard(ts){ var n=SLIDES[activeTab].length, T=TIMED[activeTab], t=TAB_DEFS.find(function(x){return x.id===activeTab;});
  document.getElementById('spLabel').textContent=t.label+' · Timed test'; document.getElementById('secSub').textContent=t.label+' — '+t.sub; document.getElementById('spFill').style.width='0%';
  document.getElementById('wrap').innerHTML='<div class="qcard tm-start"><div class="big">⏱️</div><h2>Timed test</h2><div style="font-size:18px;font-weight:700">'+esc(t.label)+'</div>'+
   '<div class="tm-facts"><span>📝 '+n+' questions</span><span>⏳ Time limit '+tmFmt(T)+'</span><span>🎯 one try each</span></div>'+
   '<p class="tm-note">The clock starts when you press Start and keeps running even if you leave this tab. When the time is up, your answers are submitted automatically. Unanswered questions count as not attempted.</p>'+
   '<button class="btn btn-primary" id="tmGo" style="font-size:19px;padding:12px 26px">▶ Start the test</button></div>';
  document.getElementById('navbarInner').innerHTML='';
  document.getElementById('tmGo').addEventListener('click',function(){ ts.tmStart=Date.now(); saveState(); renderSlide(); }); }
function tmDoneCard(ts){ var t=TAB_DEFS.find(function(x){return x.id===activeTab;}), n=SLIDES[activeTab].length, c=0;
  for(var i=0;i<n;i++) if(isSlideCorrect(activeTab,i)) c++;
  document.getElementById('wrap').innerHTML='<div class="qcard tm-start"><div class="big">'+(c/n>=0.8?'🏆':c/n>=0.5?'👍':'💪')+'</div><h2>Test finished</h2><div style="font-size:18px;font-weight:700">'+esc(t.label)+'</div>'+
   '<div class="tm-facts"><span>✅ '+c+' / '+n+' correct</span><span>⏱ '+tmFmt(ts.tmUsed||0)+' used of '+tmFmt(TIMED[activeTab])+'</span></div>'+
   '<div style="display:flex;gap:10px;justify-content:center;flex-wrap:wrap"><button class="btn" id="tmRev">See answers</button><button class="btn btn-primary" id="tmAgain">↻ Retake the test</button></div></div>';
  document.getElementById('navbarInner').innerHTML='';
  document.getElementById('tmRev').addEventListener('click',function(){ TMR.review=true; renderQuizResults(); TMR.review=false; });
  document.getElementById('tmAgain').addEventListener('click',function(){ tmReset(ts); saveState(); renderSlide(); }); }
(function(){
  var _ar=addRecord; addRecord=function(){ if(TMR.review) return; return _ar.apply(this,arguments); };
  var _rq=renderQuizResults; renderQuizResults=function(){ var ts=state&&state.tabs[activeTab];
    if(MODE==='quiz'&&TIMED[activeTab]&&ts&&ts.tmStart&&!ts.tmDone){ tmStop(); ts.tmDone=true; ts.tmUsed=Math.min(TIMED[activeTab],Math.round((Date.now()-ts.tmStart)/1000)); }
    _rq.apply(this,arguments);
    try{ if(MODE==='quiz'&&TIMED[activeTab]&&ts&&ts.tmDone){ var d=document.querySelector('#wrap .done-card'); if(d){ var p=document.createElement('div'); p.style.textAlign='center';
      p.innerHTML='<span class="tm-used">'+(ts.tmAuto?'⏰ Time ran out · ':'⏱ ')+tmFmt(ts.tmUsed||0)+' used of '+tmFmt(TIMED[activeTab])+'</span>'; d.insertBefore(p,d.children[1]||null);
      var rb=document.getElementById('btnReview'); if(rb){ rb.textContent='↻ Retake the test'; var nb=rb.cloneNode(true); rb.parentNode.replaceChild(nb,rb); nb.addEventListener('click',function(){ tmReset(ts); saveState(); renderSlide(); }); } } } }catch(e){}
    saveState(); };
  var _rs=renderSlide; renderSlide=function(){
    var tt=(typeof TIMED!=='undefined')&&TIMED[activeTab]&&activeTab!=='theory'&&activeTab!=='report';
    if(tt&&MODE==='quiz'&&state&&state.tabs[activeTab]){ var ts=state.tabs[activeTab];
      if(ts.tmDone){ vApply(); buildTabbarSafe(); tmDoneCard(ts); return; }
      if(!ts.tmStart){ vApply(); tmStartCard(ts); return; }
      if(tmLeft(ts)<=0){ vApply(); tmFinish(ts,true); return; }
      var r=_rs.apply(this,arguments); var w=document.getElementById('wrap'); var bar=document.createElement('div'); bar.className='tm-bar';
      bar.innerHTML='<span class="tm-ic">⏱️</span><span class="tm-t">'+tmFmt(tmLeft(ts))+'</span><div class="tm-track"><div class="tm-fill" style="width:'+(tmLeft(ts)/TIMED[activeTab]*100)+'%"></div></div>';
      w.insertBefore(bar,w.firstChild); if(!TMR.iv) TMR.iv=setInterval(tmTick,1000); tmTick(); vApply(); return r; }
    var r2=_rs.apply(this,arguments);
    try{ if(tt&&MODE==='learning'){ var w2=document.getElementById('wrap'); if(w2&&!w2.querySelector('.tm-learn')){ var b=document.createElement('div'); b.className='tm-learn';
        b.innerHTML='<span>⏱️ <b>Timed test.</b> In Learning mode you can practise these questions untimed. Switch to <b>Quiz mode</b> to take the test against the clock ('+tmFmt(TIMED[activeTab])+').</span><button class="btn btn-primary" id="tmSw">Take the timed test</button>';
        w2.insertBefore(b,w2.firstChild); document.getElementById('tmSw').addEventListener('click',function(){ document.getElementById('modePill').click(); }); } }
      if(activeTab==='theory'){ var w3=document.getElementById('wrap'); vNotes(w3); vWidgets(w3); } }catch(e){ console.log('vivid',e); }
    vApply(); return r2; };
})();
function buildTabbarSafe(){ try{ buildTabbar(); }catch(e){} }

/* ================= vivid: theory widgets ================= */
function vPow(b,e){ var v=1; for(var i=0;i<e;i++) v*=b; return v; }
function vNum(v){ return (v<0?'−':'')+Math.abs(v).toLocaleString('en-US'); }
function vWidgets(root){
  root.querySelectorAll('.xw:not([data-on])').forEach(function(w){ w.dataset.on='1'; var k=w.dataset.w; try{ ({power:wPower,law:wLaw,ten:wTen,sci:wSci})[k](w); }catch(e){ console.log('widget',k,e); } });
  root.querySelectorAll('.vid:not([data-on])').forEach(function(v){ v.dataset.on='1'; var id=v.dataset.id; if(!id) return;
    v.innerHTML='<div style="text-align:center"><span class="vid-tag">▶ Concept video</span></div><button class="vid-btn" type="button" aria-label="Play video: '+esc(v.dataset.t||'')+'" style="background-image:url(https://i.ytimg.com/vi/'+id+'/hqdefault.jpg)"></button>'+
      '<div class="vid-cap"><span><b>'+esc(v.dataset.t||'')+'</b>'+(v.dataset.c?' · '+esc(v.dataset.c):'')+'</span><a href="https://www.youtube.com/watch?v='+id+'" target="_blank" rel="noopener">Watch on YouTube ↗</a></div>';
    v.querySelector('.vid-btn').addEventListener('click',function(){ var f=document.createElement('iframe'); f.src='https://www.youtube-nocookie.com/embed/'+id+'?autoplay=1&rel=0'; f.allow='autoplay; encrypted-media; picture-in-picture; fullscreen'; f.allowFullscreen=true; f.title=v.dataset.t||'Concept video'; this.replaceWith(f); }); });
  root.querySelectorAll('.flipc:not([data-on])').forEach(function(c){ c.dataset.on='1'; c.setAttribute('role','button'); c.tabIndex=0; var t=function(){ c.classList.toggle('on'); }; c.addEventListener('click',t); c.addEventListener('keydown',function(e){ if(e.key==='Enter'||e.key===' '){ e.preventDefault(); t(); } }); });
}
function wPower(w){ var b=parseInt(w.dataset.base||'2',10), e=parseInt(w.dataset.exp||'3',10), par=b<0;
  w.innerHTML='<div class="xw-h">🔍 Power explorer</div><div class="xw-row"><label>Base <input type="range" min="-6" max="10" value="'+b+'" data-k="b"><b data-v="b"></b></label><label>Exponent <input type="range" min="0" max="8" value="'+e+'" data-k="e"><b data-v="e"></b></label>'+
    '<label><input type="checkbox" data-k="p" '+(par?'checked':'')+'> brackets round a negative base</label></div><div class="xw-big" data-o="x"></div><div class="xw-out" data-o="y"></div>';
  function up(){ b=+w.querySelector('[data-k=b]').value; e=+w.querySelector('[data-k=e]').value; par=w.querySelector('[data-k=p]').checked; w.querySelector('[data-v=b]').textContent=b<0?'−'+(-b):b; w.querySelector('[data-v=e]').textContent=e;
    var sup='<sup>'+e+'</sup>', B=b<0?'−'+(-b):String(b), expr, rep, val;
    if(b<0&&!par){ expr='−'+(-b)+sup; rep=e===0?'−(1)':'−('+Array(e).fill(-b).join(' · ')+')'; val=-vPow(-b,e); }
    else { expr=(b<0?'('+B+')':B)+sup; rep=e===0?'1 (any non-zero number to the power 0 is 1)':Array(e).fill(b<0?'('+B+')':B).join(' · '); val=vPow(b,e); }
    if(b===0&&e===0){ w.querySelector('[data-o=x]').innerHTML='0<sup>0</sup>'; w.querySelector('[data-o=y]').innerHTML='0<sup>0</sup> is <b>undefined</b> — choose another base.'; return; }
    w.querySelector('[data-o=x]').innerHTML=expr+' = '+vNum(val);
    var note=(b<0&&par&&e>0)?(e%2?'An <b>odd</b> number of negative factors → the answer is <b>negative</b>.':'An <b>even</b> number of negative factors → the answer is <b>positive</b>.'):((b<0&&!par)?'Without brackets the exponent applies only to '+(-b)+', then the minus sign is applied: −'+(-b)+sup+' = −('+(-b)+sup+').':'');
    w.querySelector('[data-o=y]').innerHTML='<b>Repeated multiplication:</b> '+rep+'<br><b>Base</b> '+(b<0&&par?'('+B+')':(b<0?(-b):B))+' · <b>Exponent</b> '+e+(note?'<br>'+note:''); }
  w.querySelectorAll('input').forEach(function(i){ i.addEventListener('input',up); }); up(); }
function wLaw(w){ var law=w.dataset.law||'product', m=3, n=2, A='a';
  var title={product:'Product of powers: a<sup>m</sup> · a<sup>n</sup> = a<sup>m+n</sup>',power:'Power of a power: (a<sup>m</sup>)<sup>n</sup> = a<sup>mn</sup>',quotient:'Quotient of powers: a<sup>m</sup> ÷ a<sup>n</sup> = a<sup>m−n</sup>',prodpow:'Power of a product: (ab)<sup>m</sup> = a<sup>m</sup>b<sup>m</sup>'}[law];
  w.innerHTML='<div class="xw-h">🧩 '+title+'</div><div class="xw-row"><label>m <input type="range" min="1" max="'+(law==='power'?4:6)+'" value="3" data-k="m"><b data-v="m"></b></label>'+(law==='prodpow'?'':'<label>n <input type="range" min="1" max="'+(law==='power'?4:6)+'" value="2" data-k="n"><b data-v="n"></b></label>')+'</div><div class="xw-out" data-o="c"></div><div class="xw-big" data-o="r"></div>';
  function ch(t,c,x){ return '<span class="chip '+c+(x?' x':'')+'">'+t+'</span>'; }
  function up(){ m=+w.querySelector('[data-k=m]').value; var ni=w.querySelector('[data-k=n]'); n=ni?+ni.value:1; w.querySelector('[data-v=m]').textContent=m; if(ni) w.querySelector('[data-v=n]').textContent=n; var h='',r='';
    if(law==='product'){ h='<div><b>a<sup>'+m+'</sup></b> '+Array(m).fill(ch(A,'c1')).join('')+'</div><div><b>a<sup>'+n+'</sup></b> '+Array(n).fill(ch(A,'c2')).join('')+'</div><div>Altogether: '+Array(m).fill(ch(A,'c1')).join('')+Array(n).fill(ch(A,'c2')).join('')+' → '+(m+n)+' factors of a</div>'; r='a<sup>'+m+'</sup> · a<sup>'+n+'</sup> = a<sup>'+m+' + '+n+'</sup> = a<sup>'+(m+n)+'</sup>'; }
    if(law==='power'){ for(var i=0;i<n;i++) h+='<span class="grp">'+Array(m).fill(ch(A,['c1','c2','c3','c4'][i%4])).join('')+'</span>'; h='<div>'+n+' groups of a<sup>'+m+'</sup>:</div><div>'+h+'</div><div>'+n+' × '+m+' = '+(m*n)+' factors of a</div>'; r='(a<sup>'+m+'</sup>)<sup>'+n+'</sup> = a<sup>'+m+' · '+n+'</sup> = a<sup>'+(m*n)+'</sup>'; }
    if(law==='quotient'){ var k=Math.min(m,n); var top='',bot=''; for(var j=0;j<m;j++) top+=ch(A,'c1',j<k); for(var q=0;q<n;q++) bot+=ch(A,'c2',q<k);
      h='<div style="display:inline-block;text-align:center"><div>'+top+'</div><div style="border-top:3px solid var(--ink);margin:2px 0"></div><div>'+bot+'</div></div><div>'+k+' pair'+(k>1?'s':'')+' cancel (a ÷ a = 1).</div>';
      r=m>=n?'a<sup>'+m+'</sup> ÷ a<sup>'+n+'</sup> = a<sup>'+m+' − '+n+'</sup> = a<sup>'+(m-n)+'</sup>'+(m===n?' = 1':''):'a<sup>'+m+'</sup> ÷ a<sup>'+n+'</sup> = a<sup>'+(m-n)+'</sup> (a negative exponent — see Section 10.4)'; }
    if(law==='prodpow'){ var g=''; for(var p=0;p<m;p++) g+='<span class="grp">'+ch('a','c1')+ch('b','c2')+'</span>'; h='<div>(ab)<sup>'+m+'</sup> = '+m+' groups of ab:</div><div>'+g+'</div><div>Regroup: '+Array(m).fill(ch('a','c1')).join('')+' · '+Array(m).fill(ch('b','c2')).join('')+'</div>'; r='(ab)<sup>'+m+'</sup> = a<sup>'+m+'</sup>b<sup>'+m+'</sup>'; }
    w.querySelector('[data-o=c]').innerHTML=h; w.querySelector('[data-o=r]').innerHTML=r; }
  w.querySelectorAll('input').forEach(function(i){ i.addEventListener('input',up); }); up(); }
function vTenStr(n){ if(n>=0) return '1'+'0'.repeat(n); return '0.'+'0'.repeat(-n-1)+'1'; }
function vGroup(s){ var p=s.split('.'); p[0]=p[0].replace(/\B(?=(\d{3})+(?!\d))/g,','); return p.join('.'); }
function wTen(w){ var e=parseInt(w.dataset.exp||'3',10); var NAMES={'-6':'one millionth','-5':'one hundred-thousandth','-4':'one ten-thousandth','-3':'one thousandth','-2':'one hundredth','-1':'one tenth','0':'one','1':'ten','2':'one hundred','3':'one thousand','4':'ten thousand','5':'one hundred thousand','6':'one million','7':'ten million','8':'one hundred million','9':'one billion'};
  w.innerHTML='<div class="xw-h">🪜 Powers of ten ladder</div><div class="xw-row"><label>Exponent <input type="range" min="-6" max="9" value="'+e+'" data-k="e"><b data-v="e"></b></label></div><div class="xw-big" data-o="x"></div><div class="xw-out" data-o="y"></div><div class="tenrow" data-o="z"></div>';
  function up(){ e=+w.querySelector('[data-k=e]').value; w.querySelector('[data-v=e]').textContent=e<0?'−'+(-e):e;
    w.querySelector('[data-o=x]').innerHTML='10<sup>'+(e<0?'−'+(-e):e)+'</sup> = '+vGroup(vTenStr(e));
    w.querySelector('[data-o=y]').innerHTML='<b>'+(NAMES[String(e)]||'')+'</b> · '+(e>0?'1 followed by '+e+' zero'+(e>1?'s':''):(e===0?'any non-zero number to the power 0 is 1':'10<sup>−'+(-e)+'</sup> = 1 ÷ 10<sup>'+(-e)+'</sup>, so the decimal point moves '+(-e)+' place'+(e<-1?'s':'')+' left'));
    var z=''; for(var k=9;k>=-6;k--) z+='<span class="'+(k===e?'on':'')+'" title="10^'+k+'">'+(k<0?'−'+(-k):k)+'</span>'; w.querySelector('[data-o=z]').innerHTML='<span style="background:none">exp:</span>'+z; }
  w.querySelector('input').addEventListener('input',up); up(); }
function wSci(w){
  w.innerHTML='<div class="xw-h">↔️ Move the decimal point</div><div class="xw-row"><label>Number <input type="text" inputmode="decimal" value="'+(w.dataset.num||'45600')+'" data-k="n" style="width:150px;font-size:18px;padding:6px 8px;border-radius:10px;border:2px solid var(--rule)"></label>'+
    '<button class="xw-b" data-a="L" type="button">← point left</button><button class="xw-b" data-a="R" type="button">point right →</button><button class="xw-b" data-a="S" type="button">Show me</button></div><div class="xw-big" data-o="x"></div><div class="xw-out" data-o="y"></div>';
  var sd='', e0=0, p=0;
  function parse(){ var s=String(w.querySelector('[data-k=n]').value).replace(/[,\s]/g,''); if(!/^\d*\.?\d+$|^\d+\.$/.test(s)) return false; var ip=s.split('.')[0]||'', fp=s.split('.')[1]||''; var all=(ip+fp).replace(/^0+/,''); if(!all) return false;
    var lead=(ip+fp).length-all.length; var t=all.replace(/0+$/,''); var trail=all.length-t.length; sd=t; e0=trail-fp.length; /* value = int(sd) * 10^e0 */ p=sd.length+e0; return true; }
  function mant(){ var L=sd.length; if(p<=0) return '0.'+'0'.repeat(-p)+sd; if(p>=L) return sd+'0'.repeat(p-L); return sd.slice(0,p)+'.'+sd.slice(p); }
  function up(){ var k=sd.length+e0-p; var m=mant(); var mv=parseFloat(m); var ok=mv>=1&&mv<10;
    w.querySelector('[data-o=x]').innerHTML=vGroup(m)+(k?' × 10<sup>'+(k<0?'−'+(-k):k)+'</sup>':'');
    w.querySelector('[data-o=y]').innerHTML=(k===0?'This is the number in standard form. Move the point until the first factor is at least 1 and less than 10.':'You moved the point '+Math.abs(k)+' place'+(Math.abs(k)>1?'s':'')+' '+(k>0?'left, so the exponent is +'+k:'right, so the exponent is −'+(-k))+'. The value has not changed.')+
      '<br><span class="sci-ok '+(ok?'y':'n')+'">'+(ok?'✅ Scientific notation: 1 ≤ '+m+' < 10':'Not yet scientific notation: the first factor must be ≥ 1 and < 10')+'</span>'; }
  function reset(){ if(parse()) up(); else { w.querySelector('[data-o=x]').textContent='—'; w.querySelector('[data-o=y]').textContent='Type a positive number such as 45600 or 0.00072.'; } }
  w.querySelector('[data-k=n]').addEventListener('input',reset);
  w.querySelector('[data-a=L]').addEventListener('click',function(){ if(!sd) return; p--; up(); });
  w.querySelector('[data-a=R]').addEventListener('click',function(){ if(!sd) return; p++; up(); });
  w.querySelector('[data-a=S]').addEventListener('click',function(){ if(!sd) return; p=1; up(); });
  reset(); }
(function(){ var _bt=buildTabbar; buildTabbar=function(){ var r=_bt.apply(this,arguments); try{ vApply(); }catch(e){} return r; }; })();

renderLogin();
})();
</script>
</body>
</html>
