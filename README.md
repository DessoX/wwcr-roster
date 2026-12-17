[index.html.html](https://github.com/user-attachments/files/36494729/index.html.html)
<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>[WWCR] wwcrafters</title>
<style>
  :root{
    --bg:#0e0f12;
    --panel:#15171c;
    --slot:#1a1d23;
    --slot-res:#14161a;
    --border:#272b34;
    --text:#ffffff;
    --red:#e53935;
    --yellow:#f5c542;
    --blue:#3b82f6;
  }
  *{box-sizing:border-box;margin:0;padding:0}
  body{
    background:var(--bg);
    color:#ffffff;
    font-family:Inter,"Segoe UI",Roboto,Arial,sans-serif;
    padding:18px;
    -webkit-font-smoothing:antialiased;
  }
  .board{max-width:1640px;margin:0 auto}

  .top{
    display:flex;align-items:center;justify-content:center;position:relative;
    height:34px;margin-bottom:12px;
  }
  .clan-logo{
    position:absolute;left:0;top:0;width:46px;height:34px;
    border:1px solid var(--border);border-radius:4px;background:var(--panel);
    display:grid;place-items:center;font-size:8px;color:#ffffff;letter-spacing:.5px;
    user-select:none; overflow:hidden; cursor:pointer; padding:0;
    transition:border-color .15s, background .15s;
  }
  .clan-logo:hover{ border-color:#4b5563; background:#1c1f26; }
  .clan-logo img{ width:100%; height:100%; object-fit:contain; display:block; pointer-events:none; }
  .clan-logo .logo-empty{ font-size:8px; color:#ffffff; opacity:.7; pointer-events:none; }
  .clan-logo .logo-hint{
    position:absolute; inset:0; display:flex; align-items:center; justify-content:center;
    background:rgba(0,0,0,.65); font-size:8px; color:#fff; opacity:0; transition:opacity .15s;
    pointer-events:none; text-align:center; line-height:1;
  }
  .clan-logo:hover .logo-hint{ opacity:1; }

  .clan-title{
    font-size:14px;font-weight:700;letter-spacing:.4px;
    padding:2px 8px;border-radius:4px;
    color:#ffffff;
  }

  .edit-bar{
    position:absolute;right:0;top:0;
    display:flex;align-items:center;gap:8px;
  }
  .edit-bar button{
    background:var(--panel);
    color:#ffffff;
    border:1px solid var(--border);
    border-radius:4px;
    font-size:11px;
    padding:5px 9px;
    cursor:pointer;
    font-family:inherit;
    transition:border-color .15s,background .15s;
  }
  .edit-bar button:hover{
    border-color:#4b5563;
    background:#1c1f26;
  }
  .save-status{
    font-size:10px;
    color:#ffffff;
    user-select:none;
  }
  .save-status.active{color:#ffffff}

  .grid{
    display:grid;
    grid-template-columns:1fr 1fr;
    gap:10px 14px;
  }
  .column{
    display:flex;flex-direction:column;gap:10px;
  }

  .squad{
    background:var(--panel);
    border:1px solid var(--border);
    border-radius:6px;
    overflow:hidden;
  }
  .squad-head{
    height:28px;
    display:flex;align-items:center;justify-content:center;
    font-size:14px;font-weight:600;
    border-bottom:1px solid var(--border);
    background:linear-gradient(90deg, rgba(255,255,255,.02), rgba(255,255,255,.05), rgba(255,255,255,.02));
    position:relative;
    padding:0 10px;
    color:#ffffff;
  }
  .squad-head::before{
    content:"";position:absolute;left:0;top:0;bottom:0;width:3px;
    background:var(--sq,#6b7280);opacity:.85;
  }

  .slots{
    display:grid;
    grid-template-columns:repeat(6, minmax(0, 1fr));
    gap:3px;
    padding:3px;
  }
  .slot{
    background:var(--slot);
    border:1px solid rgba(255,255,255,.04);
    border-radius:4px;
    padding:5px 6px;
    height:166px;
    min-height:166px;
    max-height:166px;
    width:100%;
    min-width:0;
    overflow:hidden;
    display:flex;
    flex-direction:column;
    justify-content:space-between;
    position:relative;
    color:#ffffff;
  }
  .slot.reserve{background:var(--slot-res);color:#ffffff}

  .name{
    height:28px;
    flex:0 0 28px;
    width:100%;
    text-align:center;
    font-size:11.5px;font-weight:600;
    line-height:1.15;
    display:flex;flex-direction:column;align-items:center;justify-content:center;
    white-space:nowrap;
    overflow:hidden;
    text-overflow:ellipsis;
    padding:0 2px;
    color:#ffffff;
  }
  .name .tag-res{
    display:block;
    font-size:9px;
    line-height:10px;
    font-weight:500;
    color:#ffffff;
    letter-spacing:.2px;
  }

  .avatar{
    height:78px;
    flex:0 0 78px;
    width:100%;
    display:flex;align-items:center;justify-content:center;
    position:relative;
    overflow:hidden;
    border-radius:3px;
    background:rgba(0,0,0,.14);
    cursor:pointer;
  }
  .avatar svg{
    height:68px;
    width:auto;
    opacity:.88;
    pointer-events:none;
  }
  .avatar img{
    width:100%;
    height:100%;
    object-fit:contain;
    display:block;
    border-radius:3px;
    pointer-events:none;
  }
  .avatar .upload-hint{
    position:absolute;
    inset:0;
    display:flex;align-items:center;justify-content:center;
    background:rgba(0,0,0,.55);
    color:#ffffff;
    font-size:10px;
    font-weight:500;
    letter-spacing:.2px;
    opacity:0;
    transition:opacity .15s;
    pointer-events:none;
    z-index:2;
  }
  .avatar:hover .upload-hint{opacity:1}

  .avatar-clear{
    position:absolute;
    top:3px;right:3px;
    width:18px;height:18px;
    border-radius:4px;
    border:1px solid rgba(255,255,255,.2);
    background:rgba(10,11,14,.85);
    color:#ffffff;
    font-size:13px;
    line-height:1;
    display:none;
    align-items:center;justify-content:center;
    cursor:pointer;
    padding:0;
    z-index:3;
    font-family:inherit;
  }
  .avatar.has-img .avatar-clear{display:flex}
  .avatar-clear:hover{background:#7f1d1d;border-color:#b91c1c}
  .avatar .avatar-clear{display:none !important;}

  .stats{
    height:44px;
    flex:0 0 44px;
    display:flex;justify-content:space-between;align-items:flex-end;gap:4px;
    overflow:hidden;
  }
  .left-stats{display:flex;flex-direction:column;gap:4px;min-width:0}
  .row{
    display:flex;align-items:center;gap:4px;
    font-size:11.5px;font-weight:600;font-variant-numeric:tabular-nums;
    line-height:1;
    color:#ffffff;
  }
  .row svg{width:14px;height:14px;flex:none;pointer-events:none}
  .hp-row svg{color:var(--red)}
  .spd-row svg{color:var(--blue)}
  .unknown{color:#ffffff;font-weight:500}
  .num-hi{color:#ffffff}

  .right-icons{
    display:flex;flex-direction:column;align-items:flex-end;gap:6px;
    flex:none;pointer-events:none;
  }
  .right-icons svg{width:16px;height:16px;color:#ffffff}
  .right-icons .weapon{color:#ffffff}
  .right-icons .blocked{color:#ffffff;opacity:.75}
  .right-icons .kit{color:#ffffff;opacity:.75}
  .right-icons .hammer{color:var(--yellow)}
  .right-icons .rifle{color:var(--yellow)}
  .right-icons .empty{color:#ffffff}

  /* кликабельные правые значки слота */
  .right-icons .slot-icon{
    pointer-events:auto;
    cursor:pointer;
    display:flex;
    align-items:center;
    justify-content:center;
    transition:opacity .15s;
  }
  .right-icons .slot-icon:hover{opacity:.7}

  [contenteditable="true"]{
    outline:none;
    cursor:text;
    border-radius:3px;
    transition:background .12s,box-shadow .12s;
    user-select:text;
    color:inherit;
  }
  [contenteditable="true"]:hover{background:rgba(255,255,255,.05)}
  [contenteditable="true"]:focus{
    background:rgba(255,255,255,.09);
    box-shadow:0 0 0 1px rgba(255,255,255,.28);
    z-index:5;
    position:relative;
  }
  .val{display:inline-block;min-width:14px;color:#ffffff}

  .ctx-menu{
    position:fixed;
    z-index:1400;
    background:#1d2027;
    border:1px solid #363b47;
    border-radius:6px;
    box-shadow:0 12px 32px rgba(0,0,0,.55);
    padding:4px;
    min-width:190px;
    display:none;
    font-size:12px;
  }
  .ctx-menu.open{display:block}
  .ctx-item{
    display:flex;align-items:center;gap:8px;
    padding:8px 10px;
    border-radius:4px;
    color:#ffffff;
    cursor:pointer;
    user-select:none;
    white-space:nowrap;
  }
  .ctx-item:hover{background:#2c313c}
  .ctx-item.danger{color:#ffffff}
  .ctx-item.danger:hover{background:#3a1f1f}
  .ctx-sep{height:1px;background:#2e323c;margin:4px 2px}
  .ctx-item svg{width:14px;height:14px;flex:none;opacity:.85;color:#ffffff}

  .modal-overlay{
    position:fixed;
    inset:0;
    background:rgba(6,7,10,.82);
    backdrop-filter:blur(3px);
    z-index:1200;
    display:none;
    align-items:center;
    justify-content:center;
    padding:20px;
  }
  .modal-overlay.open{display:flex}

  .player-card{
    width:min(1120px, 100%);
    max-height:calc(100vh - 40px);
    overflow:auto;
    background:var(--bg);
    border:1px solid var(--border);
    border-radius:8px;
    padding:14px 16px 18px;
    box-shadow:0 24px 70px rgba(0,0,0,.75);
    color:#ffffff;
  }

  .pc-topbar{
    display:grid;
    grid-template-columns:1fr auto 1fr;
    align-items:center;
    padding-bottom:10px;
    margin-bottom:12px;
    border-bottom:1px solid var(--border);
    font-size:12px;
    color:#ffffff;
  }
  .pc-topbar .pc-clan{justify-self:start;color:#ffffff}
  .pc-topbar .pc-title{
    justify-self:center;
    font-weight:600;
    color:#ffffff;
    font-size:13px;
    letter-spacing:.3px;
  }
  .pc-close{
    justify-self:end;
    background:var(--panel);
    color:#ffffff;
    border:1px solid var(--border);
    border-radius:4px;
    width:28px;height:26px;
    cursor:pointer;
    font-size:14px;
    line-height:1;
    font-family:inherit;
  }
  .pc-close:hover{border-color:#4b5563;background:#1c1f26}

  .pc-grid{
    display:grid;
    grid-template-columns: 1fr 1.06fr 1.12fr 1.12fr;
    gap:10px;
    align-items:stretch;
  }
  .pc-col{
    display:flex;
    flex-direction:column;
    gap:6px;
    min-width:0;
  }

  .pc-pill{
    height:28px;
    border-radius:5px;
    background:var(--panel);
    border:1px solid var(--border);
    color:#ffffff;
    display:flex;
    align-items:center;
    justify-content:center;
    font-size:12.5px;
    font-weight:600;
    letter-spacing:.2px;
    padding:0 10px;
    position:relative;
    text-align:center;
    white-space:nowrap;
    overflow:hidden;
    text-overflow:ellipsis;
  }
  .pc-pill::before{
    content:"";
    position:absolute;
    left:0;top:0;bottom:0;
    width:3px;
    background:var(--sq,#6b7280);
    opacity:.85;
  }

  .pc-box{
    background:var(--slot);
    border:1px solid rgba(255,255,255,.04);
    border-radius:4px;
    padding:7px 9px;
    min-height:46px;
    display:flex;
    flex-direction:column;
    justify-content:center;
    gap:5px;
  }
  .pc-row{
    flex-direction:row;
    align-items:center;
    justify-content:space-between;
    gap:8px;
  }
  .pc-label{
    font-size:12px;
    color:#ffffff;
    line-height:1.2;
  }
  .pc-val{
    font-size:13px;
    font-weight:600;
    color:#ffffff;
    font-variant-numeric:tabular-nums;
    min-width:24px;
    text-align:right;
  }
  .pc-val.green{color:#ffffff}
  .pc-val.red{color:var(--red)}
  .pc-val.muted{color:#ffffff;font-weight:500}

  .pc-name{
    background:var(--slot);
    border:1px solid rgba(255,255,255,.04);
    border-radius:4px;
    height:38px;
    flex:0 0 38px;
    display:flex;
    align-items:center;
    justify-content:center;
    font-size:13px;
    font-weight:600;
    padding:0 8px;
    text-align:center;
    overflow:hidden;
    text-overflow:ellipsis;
    white-space:nowrap;
    color:#ffffff;
  }

  .pc-portrait{
    background:var(--slot-res);
    border:1px solid rgba(255,255,255,.04);
    border-radius:4px;
    flex:1 1 auto;
    min-height:300px;
    display:flex;
    align-items:center;
    justify-content:center;
    position:relative;
    overflow:hidden;
    cursor:pointer;
  }
  .pc-portrait img{
    width:100%;
    height:100%;
    object-fit:contain;
    display:block;
  }
  .pc-portrait svg{
    height:78%;
    max-height:340px;
    width:auto;
    opacity:.9;
  }
  .pc-portrait-empty{
    color:#ffffff;
    font-size:11px;
    user-select:none;
  }
  .pc-hover-hint{
    position:absolute;
    bottom:8px;
    left:50%;
    transform:translateX(-50%);
    background:rgba(10,11,14,.85);
    border:1px solid var(--border);
    color:#ffffff;
    font-size:10px;
    padding:3px 8px;
    border-radius:4px;
    opacity:0;
    transition:opacity .15s;
    pointer-events:none;
    white-space:nowrap;
  }
  .pc-portrait:hover .pc-hover-hint,
  .pc-media:hover .pc-hover-hint{opacity:1}

  .pc-photo-note{
    background:var(--slot);
    border:1px solid rgba(255,255,255,.06);
    border-radius:4px;
    min-height:30px;
    flex:0 0 auto;
    padding:5px 8px;
    font-size:11.5px;
    line-height:1.25;
    color:#ffffff;
    text-align:center;
    display:flex;
    align-items:center;
    justify-content:center;
  }
  .pc-photo-note:empty::before{
    content:attr(data-placeholder);
    color:#ffffff;
    opacity:.55;
    font-weight:400;
  }

  .pc-icon{
    width:34px;height:34px;
    display:grid;place-items:center;
    color:#ffffff;
    flex:none;
    border-radius:4px;
    position:relative;
    overflow:hidden;
    cursor:pointer;
    background:rgba(0,0,0,.14);
    border:1px solid transparent;
  }
  .pc-icon:hover{border-color:var(--border)}
  .pc-icon svg{width:28px;height:28px;display:block;pointer-events:none;color:#ffffff}
  .pc-icon img{width:100%;height:100%;object-fit:contain;display:block;pointer-events:none}

  .pc-icon .pc-img-clear{display:none !important}
  .pc-icon:hover .pc-hover-hint{opacity:1}
  .pc-icon .pc-hover-hint{
    bottom:auto;top:50%;left:50%;transform:translate(-50%,-50%);
    font-size:9px;padding:2px 5px;
  }

  .pc-ult-group{
    display:flex;
    gap:4px;
    align-items:center;
    flex:none;
  }
  .pc-ult-group .pc-icon{
    width:30px;
    height:30px;
  }
  .pc-ult-group .pc-icon svg{
    width:24px;
    height:24px;
  }

  .pc-slot{
    background:var(--slot);
    border:1px solid rgba(255,255,255,.04);
    border-radius:4px;
    flex:1 1 auto;
    min-height:196px;
    display:flex;
    flex-direction:column;
    padding:8px;
    gap:6px;
  }
  .pc-slot-head{
    display:flex;
    align-items:center;
    justify-content:space-between;
    gap:6px;
  }
  .pc-slot-title{
    font-size:11.5px;
    color:#ffffff;
    font-weight:500;
    line-height:1.2;
  }
  .pc-color-toggle{
    background:var(--panel);
    color:#ffffff;
    border:1px solid var(--border);
    border-radius:3px;
    font-size:9.5px;
    padding:2px 6px;
    cursor:pointer;
    font-family:inherit;
    line-height:1.2;
    white-space:nowrap;
  }
  .pc-color-toggle:hover{border-color:#4b5563;background:#1c1f26}
  .pc-color-toggle.red{border-color:rgba(229,57,53,.55)}
  .pc-color-toggle.yellow{border-color:rgba(245,197,66,.55)}

  .pc-media{
    flex:1 1 auto;
    min-height:0;
    background:var(--slot-res);
    border:1px dashed rgba(255,255,255,.10);
    border-radius:3px;
    display:flex;
    align-items:center;
    justify-content:center;
    position:relative;
    overflow:hidden;
    cursor:pointer;
    transition:border-color .15s,background .15s;
  }
  .pc-media:hover{
    border-color:rgba(255,255,255,.25);
    background:#16181d;
  }
  .pc-media.has-img{
    border-style:solid;
    border-color:rgba(255,255,255,.06);
  }
  .pc-media img{
    width:100%;
    height:100%;
    object-fit:contain;
    display:block;
    pointer-events:none;
  }
  .pc-media-empty{
    color:#ffffff;
    font-size:11px;
    user-select:none;
    text-align:center;
    padding:6px;
  }
  .pc-img-clear{
    position:absolute;
    top:4px;right:4px;
    width:18px;height:18px;
    border-radius:4px;
    border:1px solid rgba(255,255,255,.2);
    background:rgba(10,11,14,.85);
    color:#ffffff;
    font-size:12px;
    line-height:1;
    display:none;
    align-items:center;justify-content:center;
    cursor:pointer;
    padding:0;
    z-index:3;
    font-family:inherit;
  }
  .pc-media.has-img .pc-img-clear,
  .pc-portrait.has-img .pc-img-clear{display:flex}
  .pc-img-clear:hover{background:#7f1d1d;border-color:#b91c1c}

  .pc-caption{
    font-size:12px;
    font-weight:500;
    color:#ffffff;
    min-height:18px;
    text-align:center;
    padding:1px 4px;
    border-radius:3px;
  }
  .pc-caption.red{color:var(--red)}
  .pc-caption.yellow{color:var(--yellow)}
  .pc-caption:empty::before{
    content:attr(data-placeholder);
    color:#ffffff;
    font-weight:400;
  }

  .pc-rank{
    align-items:center;
    text-align:center;
    min-height:64px;
    justify-content:center;
  }
  .pc-rank .pc-val{
    text-align:center;
    font-size:13px;
    font-weight:600;
    color:var(--red);
  }

  @media (max-width:1150px){
    .grid{grid-template-columns:1fr}
    .pc-grid{grid-template-columns:1fr 1fr}
  }
  @media (max-width:680px){
    .pc-grid{grid-template-columns:1fr}
  }
</style>
</head>
<body>
<div class="board">

  <div class="top">
    <div class="clan-logo" id="clanLogo" title="ЛКМ — установить логотип, ПКМ — убрать">
      <span class="logo-empty">лого</span>
      <div class="logo-hint">+</div>
    </div>
    <div class="clan-title" contenteditable="true" spellcheck="false">[WWCR] wwcrafters</div>

    <div class="edit-bar">
      <span class="save-status" id="saveStatus">автосохранение вкл</span>
      <button id="downloadBtn" title="Скачать HTML с фото и правками">Скачать HTML</button>
      <button id="resetBtn" title="Вернуть исходный текст и фото">Сброс</button>
    </div>
  </div>

  <input type="file" id="avatarInput" accept="image/*" style="display:none">

  <div class="grid">

    <!-- ЛЕВАЯ КОЛОНКА -->
    <div class="column">

      <!-- ЖИР 1 -->
      <div class="squad" style="--sq:#a94442">
        <div class="squad-head" contenteditable="true" spellcheck="false">жир 1(Жопочки)</div>
        <div class="slots">
          <div class="slot">
            <div class="name" contenteditable="true" spellcheck="false">☆wWergliw☆</div>
            <div class="avatar" data-outfit="heavy"></div>
            <div class="stats">
              <div class="left-stats">
                <div class="row hp-row"><svg viewBox="0 0 24 24" fill="currentColor"><path d="M12 21s-7-4.5-9.5-8.5C.5 9 2.5 5 6.5 5c2 0 3.5 1 5.5 3 2-2 3.5-3 5.5-3 4 0 6 4 4 7.5C19 16.5 12 21 12 21z"/></svg><span class="val" contenteditable="true" spellcheck="false">560</span></div>
                <div class="row spd-row"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2"><path d="M4 16l6-6 4 4 6-8"/></svg><span class="val unknown" contenteditable="true" spellcheck="false">?</span></div>
              </div>
              <div class="right-icons">
                <svg class="blocked" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><circle cx="12" cy="12" r="8"/><path d="M6.5 17.5l11-11"/></svg>
                <svg class="kit" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><rect x="5" y="7" width="14" height="12" rx="2"/><path d="M9 7V5h6v2M9 12h6"/></svg>
              </div>
            </div>
          </div>
          <div class="slot">
            <div class="name" contenteditable="true" spellcheck="false">Мелиноя</div>
            <div class="avatar" data-outfit="tactical"></div>
            <div class="stats">
              <div class="left-stats">
                <div class="row hp-row"><svg viewBox="0 0 24 24" fill="currentColor"><path d="M12 21s-7-4.5-9.5-8.5C.5 9 2.5 5 6.5 5c2 0 3.5 1 5.5 3 2-2 3.5-3 5.5-3 4 0 6 4 4 7.5C19 16.5 12 21 12 21z"/></svg><span class="val" contenteditable="true" spellcheck="false">606</span></div>
                <div class="row spd-row"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2"><path d="M4 16l6-6 4 4 6-8"/></svg><span class="val unknown" contenteditable="true" spellcheck="false">?</span></div>
              </div>
              <div class="right-icons">
                <svg class="blocked" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><circle cx="12" cy="12" r="8"/><path d="M6.5 17.5l11-11"/></svg>
                <svg class="kit" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><rect x="5" y="7" width="14" height="12" rx="2"/><path d="M9 7V5h6v2M9 12h6"/></svg>
              </div>
            </div>
          </div>
          <div class="slot">
            <div class="name" contenteditable="true" spellcheck="false">Песь-глеб</div>
            <div class="avatar" data-outfit="tactical"></div>
            <div class="stats">
              <div class="left-stats">
                <div class="row hp-row"><svg viewBox="0 0 24 24" fill="currentColor"><path d="M12 21s-7-4.5-9.5-8.5C.5 9 2.5 5 6.5 5c2 0 3.5 1 5.5 3 2-2 3.5-3 5.5-3 4 0 6 4 4 7.5C19 16.5 12 21 12 21z"/></svg><span class="val" contenteditable="true" spellcheck="false">600</span></div>
                <div class="row spd-row"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2"><path d="M4 16l6-6 4 4 6-8"/></svg><span class="val unknown" contenteditable="true" spellcheck="false">?</span></div>
              </div>
              <div class="right-icons">
                <svg class="blocked" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><circle cx="12" cy="12" r="8"/><path d="M6.5 17.5l11-11"/></svg>
                <svg class="kit" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><rect x="5" y="7" width="14" height="12" rx="2"/><path d="M9 7V5h6v2M9 12h6"/></svg>
              </div>
            </div>
          </div>
          <div class="slot">
            <div class="name" contenteditable="true" spellcheck="false">Dessox</div>
            <div class="avatar" data-outfit="heavy"></div>
            <div class="stats">
              <div class="left-stats">
                <div class="row hp-row"><svg viewBox="0 0 24 24" fill="currentColor"><path d="M12 21s-7-4.5-9.5-8.5C.5 9 2.5 5 6.5 5c2 0 3.5 1 5.5 3 2-2 3.5-3 5.5-3 4 0 6 4 4 7.5C19 16.5 12 21 12 21z"/></svg><span class="val num-hi" contenteditable="true" spellcheck="false">439</span></div>
                <div class="row spd-row"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2"><path d="M4 16l6-6 4 4 6-8"/></svg><span class="val" contenteditable="true" spellcheck="false">37.9</span></div>
              </div>
              <div class="right-icons">
                <svg class="weapon" viewBox="0 0 24 24" fill="currentColor"><path d="M3 15l4-1 2-3h8l3 3v2h-5l-1 2H8l-1-2-4-1z"/></svg>
                <svg class="kit" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><rect x="5" y="7" width="14" height="12" rx="2"/><path d="M9 7V5h6v2M9 12h6"/></svg>
              </div>
            </div>
          </div>
          <div class="slot">
            <div class="name" contenteditable="true" spellcheck="false">Misha_Kostoprav</div>
            <div class="avatar" data-outfit="ghillie"></div>
            <div class="stats">
              <div class="left-stats">
                <div class="row hp-row"><svg viewBox="0 0 24 24" fill="currentColor"><path d="M12 21s-7-4.5-9.5-8.5C.5 9 2.5 5 6.5 5c2 0 3.5 1 5.5 3 2-2 3.5-3 5.5-3 4 0 6 4 4 7.5C19 16.5 12 21 12 21z"/></svg><span class="val" contenteditable="true" spellcheck="false">621</span></div>
                <div class="row spd-row"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2"><path d="M4 16l6-6 4 4 6-8"/></svg><span class="val unknown" contenteditable="true" spellcheck="false">?</span></div>
              </div>
              <div class="right-icons">
                <svg class="blocked" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><circle cx="12" cy="12" r="8"/><path d="M6.5 17.5l11-11"/></svg>
                <svg class="kit" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><rect x="5" y="7" width="14" height="12" rx="2"/><path d="M9 7V5h6v2M9 12h6"/></svg>
              </div>
            </div>
          </div>
          <div class="slot reserve">
            <div class="name" contenteditable="true" spellcheck="false"><span class="tag-res">Запас</span>Markiza__</div>
            <div class="avatar" data-outfit="ghillie"></div>
            <div class="stats">
              <div class="left-stats">
                <div class="row hp-row"><svg viewBox="0 0 24 24" fill="currentColor"><path d="M12 21s-7-4.5-9.5-8.5C.5 9 2.5 5 6.5 5c2 0 3.5 1 5.5 3 2-2 3.5-3 5.5-3 4 0 6 4 4 7.5C19 16.5 12 21 12 21z"/></svg><span class="val" contenteditable="true" spellcheck="false">454</span></div>
                <div class="row spd-row"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2"><path d="M4 16l6-6 4 4 6-8"/></svg><span class="val unknown" contenteditable="true" spellcheck="false">?</span></div>
              </div>
              <div class="right-icons">
                <svg class="weapon" viewBox="0 0 24 24" fill="currentColor"><path d="M3 15l4-1 2-3h8l3 3v2h-5l-1 2H8l-1-2-4-1z"/></svg>
                <svg class="kit" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><rect x="5" y="7" width="14" height="12" rx="2"/><path d="M9 7V5h6v2M9 12h6"/></svg>
              </div>
            </div>
          </div>
        </div>
      </div>

      <!-- ЖИР 2 -->
      <div class="squad" style="--sq:#3b6ea5">
        <div class="squad-head" contenteditable="true" spellcheck="false">жир 2(Попочки)</div>
        <div class="slots">
          <div class="slot">
            <div class="name" contenteditable="true" spellcheck="false">☆Technokamikaze__☆</div>
            <div class="avatar" data-outfit="heavy"></div>
            <div class="stats">
              <div class="left-stats">
                <div class="row hp-row"><svg viewBox="0 0 24 24" fill="currentColor"><path d="M12 21s-7-4.5-9.5-8.5C.5 9 2.5 5 6.5 5c2 0 3.5 1 5.5 3 2-2 3.5-3 5.5-3 4 0 6 4 4 7.5C19 16.5 12 21 12 21z"/></svg><span class="val unknown" contenteditable="true" spellcheck="false">?</span></div>
                <div class="row spd-row"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2"><path d="M4 16l6-6 4 4 6-8"/></svg><span class="val unknown" contenteditable="true" spellcheck="false">?</span></div>
              </div>
              <div class="right-icons">
                <svg class="blocked" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><circle cx="12" cy="12" r="8"/><path d="M6.5 17.5l11-11"/></svg>
                <svg class="kit" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><rect x="5" y="7" width="14" height="12" rx="2"/><path d="M9 7V5h6v2M9 12h6"/></svg>
              </div>
            </div>
          </div>
          <div class="slot">
            <div class="name" contenteditable="true" spellcheck="false">Delucykin</div>
            <div class="avatar" data-outfit="tactical"></div>
            <div class="stats">
              <div class="left-stats">
                <div class="row hp-row"><svg viewBox="0 0 24 24" fill="currentColor"><path d="M12 21s-7-4.5-9.5-8.5C.5 9 2.5 5 6.5 5c2 0 3.5 1 5.5 3 2-2 3.5-3 5.5-3 4 0 6 4 4 7.5C19 16.5 12 21 12 21z"/></svg><span class="val" contenteditable="true" spellcheck="false">509</span></div>
                <div class="row spd-row"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2"><path d="M4 16l6-6 4 4 6-8"/></svg><span class="val unknown" contenteditable="true" spellcheck="false">?</span></div>
              </div>
              <div class="right-icons">
                <svg class="blocked" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><circle cx="12" cy="12" r="8"/><path d="M6.5 17.5l11-11"/></svg>
                <svg class="kit" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><rect x="5" y="7" width="14" height="12" rx="2"/><path d="M9 7V5h6v2M9 12h6"/></svg>
              </div>
            </div>
          </div>
          <div class="slot">
            <div class="name" contenteditable="true" spellcheck="false">Thanus</div>
            <div class="avatar" data-outfit="tactical"></div>
            <div class="stats">
              <div class="left-stats">
                <div class="row hp-row"><svg viewBox="0 0 24 24" fill="currentColor"><path d="M12 21s-7-4.5-9.5-8.5C.5 9 2.5 5 6.5 5c2 0 3.5 1 5.5 3 2-2 3.5-3 5.5-3 4 0 6 4 4 7.5C19 16.5 12 21 12 21z"/></svg><span class="val" contenteditable="true" spellcheck="false">600</span></div>
                <div class="row spd-row"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2"><path d="M4 16l6-6 4 4 6-8"/></svg><span class="val unknown" contenteditable="true" spellcheck="false">?</span></div>
              </div>
              <div class="right-icons">
                <svg class="blocked" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><circle cx="12" cy="12" r="8"/><path d="M6.5 17.5l11-11"/></svg>
                <svg class="kit" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><rect x="5" y="7" width="14" height="12" rx="2"/><path d="M9 7V5h6v2M9 12h6"/></svg>
              </div>
            </div>
          </div>
          <div class="slot">
            <div class="name" contenteditable="true" spellcheck="false">GRAVE_MAN</div>
            <div class="avatar" data-outfit="tactical"></div>
            <div class="stats">
              <div class="left-stats">
                <div class="row hp-row"><svg viewBox="0 0 24 24" fill="currentColor"><path d="M12 21s-7-4.5-9.5-8.5C.5 9 2.5 5 6.5 5c2 0 3.5 1 5.5 3 2-2 3.5-3 5.5-3 4 0 6 4 4 7.5C19 16.5 12 21 12 21z"/></svg><span class="val" contenteditable="true" spellcheck="false">550</span></div>
                <div class="row spd-row"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2"><path d="M4 16l6-6 4 4 6-8"/></svg><span class="val unknown" contenteditable="true" spellcheck="false">?</span></div>
              </div>
              <div class="right-icons">
                <svg class="blocked" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><circle cx="12" cy="12" r="8"/><path d="M6.5 17.5l11-11"/></svg>
                <svg class="kit" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><rect x="5" y="7" width="14" height="12" rx="2"/><path d="M9 7V5h6v2M9 12h6"/></svg>
              </div>
            </div>
          </div>
          <div class="slot">
            <div class="name" contenteditable="true" spellcheck="false">Paradizze</div>
            <div class="avatar" data-outfit="tactical"></div>
            <div class="stats">
              <div class="left-stats">
                <div class="row hp-row"><svg viewBox="0 0 24 24" fill="currentColor"><path d="M12 21s-7-4.5-9.5-8.5C.5 9 2.5 5 6.5 5c2 0 3.5 1 5.5 3 2-2 3.5-3 5.5-3 4 0 6 4 4 7.5C19 16.5 12 21 12 21z"/></svg><span class="val" contenteditable="true" spellcheck="false">560</span></div>
                <div class="row spd-row"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2"><path d="M4 16l6-6 4 4 6-8"/></svg><span class="val unknown" contenteditable="true" spellcheck="false">?</span></div>
              </div>
              <div class="right-icons">
                <svg class="blocked" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><circle cx="12" cy="12" r="8"/><path d="M6.5 17.5l11-11"/></svg>
                <svg class="kit" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><rect x="5" y="7" width="14" height="12" rx="2"/><path d="M9 7V5h6v2M9 12h6"/></svg>
              </div>
            </div>
          </div>
          <div class="slot reserve">
            <div class="name" contenteditable="true" spellcheck="false"><span class="tag-res">Запас</span>&nbsp;</div>
            <div class="avatar"></div>
            <div class="stats">
              <div class="left-stats">
                <div class="row hp-row"><svg viewBox="0 0 24 24" fill="currentColor"><path d="M12 21s-7-4.5-9.5-8.5C.5 9 2.5 5 6.5 5c2 0 3.5 1 5.5 3 2-2 3.5-3 5.5-3 4 0 6 4 4 7.5C19 16.5 12 21 12 21z"/></svg><span class="val unknown" contenteditable="true" spellcheck="false">?</span></div>
                <div class="row spd-row"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2"><path d="M4 16l6-6 4 4 6-8"/></svg><span class="val unknown" contenteditable="true" spellcheck="false">?</span></div>
              </div>
              <div class="right-icons">
                <svg class="blocked" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><circle cx="12" cy="12" r="8"/><path d="M6.5 17.5l11-11"/></svg>
                <svg class="kit" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><rect x="5" y="7" width="14" height="12" rx="2"/><path d="M9 7V5h6v2M9 12h6"/></svg>
              </div>
            </div>
          </div>
        </div>
      </div>

      <!-- ЖИР 3 -->
      <div class="squad" style="--sq:#4f8a5b">
        <div class="squad-head" contenteditable="true" spellcheck="false">жир 3(роблокс)</div>
        <div class="slots">
          <div class="slot">
            <div class="name" contenteditable="true" spellcheck="false">☆Minatik☆</div>
            <div class="avatar" data-outfit="heavy"></div>
            <div class="stats">
              <div class="left-stats">
                <div class="row hp-row"><svg viewBox="0 0 24 24" fill="currentColor"><path d="M12 21s-7-4.5-9.5-8.5C.5 9 2.5 5 6.5 5c2 0 3.5 1 5.5 3 2-2 3.5-3 5.5-3 4 0 6 4 4 7.5C19 16.5 12 21 12 21z"/></svg><span class="val" contenteditable="true" spellcheck="false">582</span></div>
                <div class="row spd-row"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2"><path d="M4 16l6-6 4 4 6-8"/></svg><span class="val unknown" contenteditable="true" spellcheck="false">?</span></div>
              </div>
              <div class="right-icons">
                <svg class="blocked" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><circle cx="12" cy="12" r="8"/><path d="M6.5 17.5l11-11"/></svg>
                <svg class="kit" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><rect x="5" y="7" width="14" height="12" rx="2"/><path d="M9 7V5h6v2M9 12h6"/></svg>
              </div>
            </div>
          </div>
          <div class="slot">
            <div class="name" contenteditable="true" spellcheck="false">Yong_Konyhov</div>
            <div class="avatar" data-outfit="tactical"></div>
            <div class="stats">
              <div class="left-stats">
                <div class="row hp-row"><svg viewBox="0 0 24 24" fill="currentColor"><path d="M12 21s-7-4.5-9.5-8.5C.5 9 2.5 5 6.5 5c2 0 3.5 1 5.5 3 2-2 3.5-3 5.5-3 4 0 6 4 4 7.5C19 16.5 12 21 12 21z"/></svg><span class="val" contenteditable="true" spellcheck="false">584</span></div>
                <div class="row spd-row"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2"><path d="M4 16l6-6 4 4 6-8"/></svg><span class="val unknown" contenteditable="true" spellcheck="false">?</span></div>
              </div>
              <div class="right-icons">
                <svg class="blocked" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><circle cx="12" cy="12" r="8"/><path d="M6.5 17.5l11-11"/></svg>
                <svg class="kit" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><rect x="5" y="7" width="14" height="12" rx="2"/><path d="M9 7V5h6v2M9 12h6"/></svg>
              </div>
            </div>
          </div>
          <div class="slot">
            <div class="name" contenteditable="true" spellcheck="false">Jalyx</div>
            <div class="avatar" data-outfit="tactical"></div>
            <div class="stats">
              <div class="left-stats">
                <div class="row hp-row"><svg viewBox="0 0 24 24" fill="currentColor"><path d="M12 21s-7-4.5-9.5-8.5C.5 9 2.5 5 6.5 5c2 0 3.5 1 5.5 3 2-2 3.5-3 5.5-3 4 0 6 4 4 7.5C19 16.5 12 21 12 21z"/></svg><span class="val" contenteditable="true" spellcheck="false">630</span></div>
                <div class="row spd-row"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2"><path d="M4 16l6-6 4 4 6-8"/></svg><span class="val unknown" contenteditable="true" spellcheck="false">?</span></div>
              </div>
              <div class="right-icons">
                <svg class="blocked" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><circle cx="12" cy="12" r="8"/><path d="M6.5 17.5l11-11"/></svg>
                <svg class="kit" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><rect x="5" y="7" width="14" height="12" rx="2"/><path d="M9 7V5h6v2M9 12h6"/></svg>
              </div>
            </div>
          </div>
          <div class="slot">
            <div class="name" contenteditable="true" spellcheck="false">ТоршерКурлыкович</div>
            <div class="avatar" data-outfit="tactical"></div>
            <div class="stats">
              <div class="left-stats">
                <div class="row hp-row"><svg viewBox="0 0 24 24" fill="currentColor"><path d="M12 21s-7-4.5-9.5-8.5C.5 9 2.5 5 6.5 5c2 0 3.5 1 5.5 3 2-2 3.5-3 5.5-3 4 0 6 4 4 7.5C19 16.5 12 21 12 21z"/></svg><span class="val" contenteditable="true" spellcheck="false">617</span></div>
                <div class="row spd-row"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2"><path d="M4 16l6-6 4 4 6-8"/></svg><span class="val unknown" contenteditable="true" spellcheck="false">?</span></div>
              </div>
              <div class="right-icons">
                <svg class="blocked" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><circle cx="12" cy="12" r="8"/><path d="M6.5 17.5l11-11"/></svg>
                <svg class="kit" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><rect x="5" y="7" width="14" height="12" rx="2"/><path d="M9 7V5h6v2M9 12h6"/></svg>
              </div>
            </div>
          </div>
          <div class="slot">
            <div class="name" contenteditable="true" spellcheck="false">CaptainJluc</div>
            <div class="avatar" data-outfit="tactical"></div>
            <div class="stats">
              <div class="left-stats">
                <div class="row hp-row"><svg viewBox="0 0 24 24" fill="currentColor"><path d="M12 21s-7-4.5-9.5-8.5C.5 9 2.5 5 6.5 5c2 0 3.5 1 5.5 3 2-2 3.5-3 5.5-3 4 0 6 4 4 7.5C19 16.5 12 21 12 21z"/></svg><span class="val" contenteditable="true" spellcheck="false">582</span></div>
                <div class="row spd-row"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2"><path d="M4 16l6-6 4 4 6-8"/></svg><span class="val" contenteditable="true" spellcheck="false">50,2</span></div>
              </div>
              <div class="right-icons">
                <svg class="blocked" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><circle cx="12" cy="12" r="8"/><path d="M6.5 17.5l11-11"/></svg>
                <svg class="kit" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><rect x="5" y="7" width="14" height="12" rx="2"/><path d="M9 7V5h6v2M9 12h6"/></svg>
              </div>
            </div>
          </div>
          <div class="slot reserve">
            <div class="name" contenteditable="true" spellcheck="false"><span class="tag-res">Запас</span>&nbsp;</div>
            <div class="avatar"></div>
            <div class="stats">
              <div class="left-stats">
                <div class="row hp-row"><svg viewBox="0 0 24 24" fill="currentColor"><path d="M12 21s-7-4.5-9.5-8.5C.5 9 2.5 5 6.5 5c2 0 3.5 1 5.5 3 2-2 3.5-3 5.5-3 4 0 6 4 4 7.5C19 16.5 12 21 12 21z"/></svg><span class="val unknown" contenteditable="true" spellcheck="false">?</span></div>
                <div class="row spd-row"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2"><path d="M4 16l6-6 4 4 6-8"/></svg><span class="val unknown" contenteditable="true" spellcheck="false">?</span></div>
              </div>
              <div class="right-icons">
                <svg class="blocked" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><circle cx="12" cy="12" r="8"/><path d="M6.5 17.5l11-11"/></svg>
                <svg class="kit" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><rect x="5" y="7" width="14" height="12" rx="2"/><path d="M9 7V5h6v2M9 12h6"/></svg>
              </div>
            </div>
          </div>
        </div>
      </div>

    </div>

    <!-- ПРАВАЯ КОЛОНКА -->
    <div class="column">

      <!-- ЖИР 4 -->
      <div class="squad" style="--sq:#8b4f8a">
        <div class="squad-head" contenteditable="true" spellcheck="false">жир 4(Дигустаторы майонеза)</div>
        <div class="slots">
          <div class="slot">
            <div class="name" contenteditable="true" spellcheck="false">☆Креветка_ШаоЛинь☆</div>
            <div class="avatar" data-outfit="heavy"></div>
            <div class="stats">
              <div class="left-stats">
                <div class="row hp-row"><svg viewBox="0 0 24 24" fill="currentColor"><path d="M12 21s-7-4.5-9.5-8.5C.5 9 2.5 5 6.5 5c2 0 3.5 1 5.5 3 2-2 3.5-3 5.5-3 4 0 6 4 4 7.5C19 16.5 12 21 12 21z"/></svg><span class="val" contenteditable="true" spellcheck="false">516</span></div>
                <div class="row spd-row"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2"><path d="M4 16l6-6 4 4 6-8"/></svg><span class="val unknown" contenteditable="true" spellcheck="false">?</span></div>
              </div>
              <div class="right-icons">
                <svg class="blocked" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><circle cx="12" cy="12" r="8"/><path d="M6.5 17.5l11-11"/></svg>
                <svg class="kit" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><rect x="5" y="7" width="14" height="12" rx="2"/><path d="M9 7V5h6v2M9 12h6"/></svg>
              </div>
            </div>
          </div>
          <div class="slot">
            <div class="name" contenteditable="true" spellcheck="false">Виктор_корнипилд</div>
            <div class="avatar" data-outfit="ghillie"></div>
            <div class="stats">
              <div class="left-stats">
                <div class="row hp-row"><svg viewBox="0 0 24 24" fill="currentColor"><path d="M12 21s-7-4.5-9.5-8.5C.5 9 2.5 5 6.5 5c2 0 3.5 1 5.5 3 2-2 3.5-3 5.5-3 4 0 6 4 4 7.5C19 16.5 12 21 12 21z"/></svg><span class="val" contenteditable="true" spellcheck="false">402</span></div>
                <div class="row spd-row"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2"><path d="M4 16l6-6 4 4 6-8"/></svg><span class="val unknown" contenteditable="true" spellcheck="false">?</span></div>
              </div>
              <div class="right-icons">
                <svg class="blocked" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><circle cx="12" cy="12" r="8"/><path d="M6.5 17.5l11-11"/></svg>
                <svg class="kit" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><rect x="5" y="7" width="14" height="12" rx="2"/><path d="M9 7V5h6v2M9 12h6"/></svg>
              </div>
            </div>
          </div>
          <div class="slot">
            <div class="name" contenteditable="true" spellcheck="false">Makflaer</div>
            <div class="avatar" data-outfit="ghillie"></div>
            <div class="stats">
              <div class="left-stats">
                <div class="row hp-row"><svg viewBox="0 0 24 24" fill="currentColor"><path d="M12 21s-7-4.5-9.5-8.5C.5 9 2.5 5 6.5 5c2 0 3.5 1 5.5 3 2-2 3.5-3 5.5-3 4 0 6 4 4 7.5C19 16.5 12 21 12 21z"/></svg><span class="val unknown" contenteditable="true" spellcheck="false">?</span></div>
                <div class="row spd-row"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2"><path d="M4 16l6-6 4 4 6-8"/></svg><span class="val unknown" contenteditable="true" spellcheck="false">?</span></div>
              </div>
              <div class="right-icons">
                <svg class="blocked" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><circle cx="12" cy="12" r="8"/><path d="M6.5 17.5l11-11"/></svg>
                <svg class="kit" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><rect x="5" y="7" width="14" height="12" rx="2"/><path d="M9 7V5h6v2M9 12h6"/></svg>
              </div>
            </div>
          </div>
          <div class="slot">
            <div class="name" contenteditable="true" spellcheck="false">СуперВожик</div>
            <div class="avatar" data-outfit="tactical"></div>
            <div class="stats">
              <div class="left-stats">
                <div class="row hp-row"><svg viewBox="0 0 24 24" fill="currentColor"><path d="M12 21s-7-4.5-9.5-8.5C.5 9 2.5 5 6.5 5c2 0 3.5 1 5.5 3 2-2 3.5-3 5.5-3 4 0 6 4 4 7.5C19 16.5 12 21 12 21z"/></svg><span class="val" contenteditable="true" spellcheck="false">573</span></div>
                <div class="row spd-row"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2"><path d="M4 16l6-6 4 4 6-8"/></svg><span class="val unknown" contenteditable="true" spellcheck="false">?</span></div>
              </div>
              <div class="right-icons">
                <svg class="blocked" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><circle cx="12" cy="12" r="8"/><path d="M6.5 17.5l11-11"/></svg>
                <svg class="kit" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><rect x="5" y="7" width="14" height="12" rx="2"/><path d="M9 7V5h6v2M9 12h6"/></svg>
              </div>
            </div>
          </div>
          <div class="slot">
            <div class="name" contenteditable="true" spellcheck="false">Xasox</div>
            <div class="avatar" data-outfit="ghillie"></div>
            <div class="stats">
              <div class="left-stats">
                <div class="row hp-row"><svg viewBox="0 0 24 24" fill="currentColor"><path d="M12 21s-7-4.5-9.5-8.5C.5 9 2.5 5 6.5 5c2 0 3.5 1 5.5 3 2-2 3.5-3 5.5-3 4 0 6 4 4 7.5C19 16.5 12 21 12 21z"/></svg><span class="val" contenteditable="true" spellcheck="false">598</span></div>
                <div class="row spd-row"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2"><path d="M4 16l6-6 4 4 6-8"/></svg><span class="val unknown" contenteditable="true" spellcheck="false">?</span></div>
              </div>
              <div class="right-icons">
                <svg class="blocked" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><circle cx="12" cy="12" r="8"/><path d="M6.5 17.5l11-11"/></svg>
                <svg class="kit" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><rect x="5" y="7" width="14" height="12" rx="2"/><path d="M9 7V5h6v2M9 12h6"/></svg>
              </div>
            </div>
          </div>
          <div class="slot reserve">
            <div class="name" contenteditable="true" spellcheck="false"><span class="tag-res">Запас</span>&nbsp;</div>
            <div class="avatar"></div>
            <div class="stats">
              <div class="left-stats">
                <div class="row hp-row"><svg viewBox="0 0 24 24" fill="currentColor"><path d="M12 21s-7-4.5-9.5-8.5C.5 9 2.5 5 6.5 5c2 0 3.5 1 5.5 3 2-2 3.5-3 5.5-3 4 0 6 4 4 7.5C19 16.5 12 21 12 21z"/></svg><span class="val unknown" contenteditable="true" spellcheck="false">?</span></div>
                <div class="row spd-row"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2"><path d="M4 16l6-6 4 4 6-8"/></svg><span class="val unknown" contenteditable="true" spellcheck="false">?</span></div>
              </div>
              <div class="right-icons">
                <svg class="blocked" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><circle cx="12" cy="12" r="8"/><path d="M6.5 17.5l11-11"/></svg>
                <svg class="kit" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><rect x="5" y="7" width="14" height="12" rx="2"/><path d="M9 7V5h6v2M9 12h6"/></svg>
              </div>
            </div>
          </div>
        </div>
      </div>

      <!-- ЖИР 5 -->
      <div class="squad" style="--sq:#9a733d">
        <div class="squad-head" contenteditable="true" spellcheck="false">жир 5(Лягушки)</div>
        <div class="slots">
          <div class="slot">
            <div class="name" contenteditable="true" spellcheck="false">☆Tolnk☆</div>
            <div class="avatar" data-outfit="heavy"></div>
            <div class="stats">
              <div class="left-stats">
                <div class="row hp-row"><svg viewBox="0 0 24 24" fill="currentColor"><path d="M12 21s-7-4.5-9.5-8.5C.5 9 2.5 5 6.5 5c2 0 3.5 1 5.5 3 2-2 3.5-3 5.5-3 4 0 6 4 4 7.5C19 16.5 12 21 12 21z"/></svg><span class="val" contenteditable="true" spellcheck="false">472</span></div>
                <div class="row spd-row"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2"><path d="M4 16l6-6 4 4 6-8"/></svg><span class="val unknown" contenteditable="true" spellcheck="false">?</span></div>
              </div>
              <div class="right-icons">
                <svg class="blocked" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><circle cx="12" cy="12" r="8"/><path d="M6.5 17.5l11-11"/></svg>
                <svg class="kit" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><rect x="5" y="7" width="14" height="12" rx="2"/><path d="M9 7V5h6v2M9 12h6"/></svg>
              </div>
            </div>
          </div>
          <div class="slot">
            <div class="name" contenteditable="true" spellcheck="false">Snepi_</div>
            <div class="avatar" data-outfit="ghillie"></div>
            <div class="stats">
              <div class="left-stats">
                <div class="row hp-row"><svg viewBox="0 0 24 24" fill="currentColor"><path d="M12 21s-7-4.5-9.5-8.5C.5 9 2.5 5 6.5 5c2 0 3.5 1 5.5 3 2-2 3.5-3 5.5-3 4 0 6 4 4 7.5C19 16.5 12 21 12 21z"/></svg><span class="val" contenteditable="true" spellcheck="false">563</span></div>
                <div class="row spd-row"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2"><path d="M4 16l6-6 4 4 6-8"/></svg><span class="val unknown" contenteditable="true" spellcheck="false">?</span></div>
              </div>
              <div class="right-icons">
                <svg class="blocked" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><circle cx="12" cy="12" r="8"/><path d="M6.5 17.5l11-11"/></svg>
                <svg class="kit" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><rect x="5" y="7" width="14" height="12" rx="2"/><path d="M9 7V5h6v2M9 12h6"/></svg>
              </div>
            </div>
          </div>
          <div class="slot">
            <div class="name" contenteditable="true" spellcheck="false">Вкусная_Вафелька</div>
            <div class="avatar" data-outfit="tactical"></div>
            <div class="stats">
              <div class="left-stats">
                <div class="row hp-row"><svg viewBox="0 0 24 24" fill="currentColor"><path d="M12 21s-7-4.5-9.5-8.5C.5 9 2.5 5 6.5 5c2 0 3.5 1 5.5 3 2-2 3.5-3 5.5-3 4 0 6 4 4 7.5C19 16.5 12 21 12 21z"/></svg><span class="val" contenteditable="true" spellcheck="false">578</span></div>
                <div class="row spd-row"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2"><path d="M4 16l6-6 4 4 6-8"/></svg><span class="val unknown" contenteditable="true" spellcheck="false">?</span></div>
              </div>
              <div class="right-icons">
                <svg class="blocked" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><circle cx="12" cy="12" r="8"/><path d="M6.5 17.5l11-11"/></svg>
                <svg class="kit" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><rect x="5" y="7" width="14" height="12" rx="2"/><path d="M9 7V5h6v2M9 12h6"/></svg>
              </div>
            </div>
          </div>
          <div class="slot">
            <div class="name" contenteditable="true" spellcheck="false">Bitcoin_Belyash</div>
            <div class="avatar" data-outfit="tactical"></div>
            <div class="stats">
              <div class="left-stats">
                <div class="row hp-row"><svg viewBox="0 0 24 24" fill="currentColor"><path d="M12 21s-7-4.5-9.5-8.5C.5 9 2.5 5 6.5 5c2 0 3.5 1 5.5 3 2-2 3.5-3 5.5-3 4 0 6 4 4 7.5C19 16.5 12 21 12 21z"/></svg><span class="val" contenteditable="true" spellcheck="false">613</span></div>
                <div class="row spd-row"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2"><path d="M4 16l6-6 4 4 6-8"/></svg><span class="val unknown" contenteditable="true" spellcheck="false">?</span></div>
              </div>
              <div class="right-icons">
                <svg class="blocked" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><circle cx="12" cy="12" r="8"/><path d="M6.5 17.5l11-11"/></svg>
                <svg class="kit" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><rect x="5" y="7" width="14" height="12" rx="2"/><path d="M9 7V5h6v2M9 12h6"/></svg>
              </div>
            </div>
          </div>
          <div class="slot">
            <div class="name" contenteditable="true" spellcheck="false">anime_enotik</div>
            <div class="avatar" data-outfit="recon"></div>
            <div class="stats">
              <div class="left-stats">
                <div class="row hp-row"><svg viewBox="0 0 24 24" fill="currentColor"><path d="M12 21s-7-4.5-9.5-8.5C.5 9 2.5 5 6.5 5c2 0 3.5 1 5.5 3 2-2 3.5-3 5.5-3 4 0 6 4 4 7.5C19 16.5 12 21 12 21z"/></svg><span class="val" contenteditable="true" spellcheck="false">569</span></div>
                <div class="row spd-row"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2"><path d="M4 16l6-6 4 4 6-8"/></svg><span class="val" contenteditable="true" spellcheck="false">11</span></div>
              </div>
              <div class="right-icons">
                <svg class="blocked" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><circle cx="12" cy="12" r="8"/><path d="M6.5 17.5l11-11"/></svg>
                <svg class="kit" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><rect x="5" y="7" width="14" height="12" rx="2"/><path d="M9 7V5h6v2M9 12h6"/></svg>
              </div>
            </div>
          </div>
          <div class="slot reserve">
            <div class="name" contenteditable="true" spellcheck="false"><span class="tag-res">Запас</span>Anime_Doge</div>
            <div class="avatar" data-outfit="tactical"></div>
            <div class="stats">
              <div class="left-stats">
                <div class="row hp-row"><svg viewBox="0 0 24 24" fill="currentColor"><path d="M12 21s-7-4.5-9.5-8.5C.5 9 2.5 5 6.5 5c2 0 3.5 1 5.5 3 2-2 3.5-3 5.5-3 4 0 6 4 4 7.5C19 16.5 12 21 12 21z"/></svg><span class="val" contenteditable="true" spellcheck="false">614</span></div>
                <div class="row spd-row"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2"><path d="M4 16l6-6 4 4 6-8"/></svg><span class="val" contenteditable="true" spellcheck="false">49.7</span></div>
              </div>
              <div class="right-icons">
                <svg class="weapon" viewBox="0 0 24 24" fill="currentColor"><path d="M3 15l4-1 2-3h8l3 3v2h-5l-1 2H8l-1-2-4-1z"/></svg>
                <svg class="kit" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M5 16h14M7 16l1-6 4-3 4 3 1 6M9 10h6"/></svg>
              </div>
            </div>
          </div>
        </div>
      </div>

      <!-- РАЛИКИ -->
      <div class="squad" style="--sq:#7c7c7c">
        <div class="squad-head" contenteditable="true" spellcheck="false">Ралики(Мандаринчики)</div>
        <div class="slots">
          <div class="slot">
            <div class="name" contenteditable="true" spellcheck="false">☆zduhkgfg☆</div>
            <div class="avatar" data-outfit="ghillie"></div>
            <div class="stats">
              <div class="left-stats">
                <div class="row hp-row"><svg viewBox="0 0 24 24" fill="currentColor"><path d="M12 21s-7-4.5-9.5-8.5C.5 9 2.5 5 6.5 5c2 0 3.5 1 5.5 3 2-2 3.5-3 5.5-3 4 0 6 4 4 7.5C19 16.5 12 21 12 21z"/></svg><span class="val unknown" contenteditable="true" spellcheck="false">?</span></div>
                <div class="row spd-row"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2"><path d="M4 16l6-6 4 4 6-8"/></svg><span class="val unknown" contenteditable="true" spellcheck="false">?</span></div>
              </div>
              <div class="right-icons">
                <svg class="blocked" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><circle cx="12" cy="12" r="8"/><path d="M6.5 17.5l11-11"/></svg>
                <svg class="kit" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M5 16h14M7 16l1-6 4-3 4 3 1 6M9 10h6"/></svg>
              </div>
            </div>
          </div>
          <div class="slot">
            <div class="name" contenteditable="true" spellcheck="false">Frozichenko</div>
            <div class="avatar" data-outfit="ghillie"></div>
            <div class="stats">
              <div class="left-stats">
                <div class="row hp-row"><svg viewBox="0 0 24 24" fill="currentColor"><path d="M12 21s-7-4.5-9.5-8.5C.5 9 2.5 5 6.5 5c2 0 3.5 1 5.5 3 2-2 3.5-3 5.5-3 4 0 6 4 4 7.5C19 16.5 12 21 12 21z"/></svg><span class="val" contenteditable="true" spellcheck="false">414</span></div>
                <div class="row spd-row"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2"><path d="M4 16l6-6 4 4 6-8"/></svg><span class="val unknown" contenteditable="true" spellcheck="false">?</span></div>
              </div>
              <div class="right-icons">
                <svg class="blocked" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><circle cx="12" cy="12" r="8"/><path d="M6.5 17.5l11-11"/></svg>
                <svg class="kit" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M5 16h14M7 16l1-6 4-3 4 3 1 6M9 10h6"/></svg>
              </div>
            </div>
          </div>
          <div class="slot">
            <div class="name" contenteditable="true" spellcheck="false">ВоваМандаринчик</div>
            <div class="avatar" data-outfit="tactical"></div>
            <div class="stats">
              <div class="left-stats">
                <div class="row hp-row"><svg viewBox="0 0 24 24" fill="currentColor"><path d="M12 21s-7-4.5-9.5-8.5C.5 9 2.5 5 6.5 5c2 0 3.5 1 5.5 3 2-2 3.5-3 5.5-3 4 0 6 4 4 7.5C19 16.5 12 21 12 21z"/></svg><span class="val" contenteditable="true" spellcheck="false">480</span></div>
                <div class="row spd-row"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2"><path d="M4 16l6-6 4 4 6-8"/></svg><span class="val unknown" contenteditable="true" spellcheck="false">?</span></div>
              </div>
              <div class="right-icons">
                <svg class="blocked" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><circle cx="12" cy="12" r="8"/><path d="M6.5 17.5l11-11"/></svg>
                <svg class="kit" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M5 16h14M7 16l1-6 4-3 4 3 1 6M9 10h6"/></svg>
              </div>
            </div>
          </div>
          <div class="slot">
            <div class="name" contenteditable="true" spellcheck="false">LMNSK</div>
            <div class="avatar" data-outfit="ghillie"></div>
            <div class="stats">
              <div class="left-stats">
                <div class="row hp-row"><svg viewBox="0 0 24 24" fill="currentColor"><path d="M12 21s-7-4.5-9.5-8.5C.5 9 2.5 5 6.5 5c2 0 3.5 1 5.5 3 2-2 3.5-3 5.5-3 4 0 6 4 4 7.5C19 16.5 12 21 12 21z"/></svg><span class="val" contenteditable="true" spellcheck="false">551</span></div>
                <div class="row spd-row"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2"><path d="M4 16l6-6 4 4 6-8"/></svg><span class="val unknown" contenteditable="true" spellcheck="false">?</span></div>
              </div>
              <div class="right-icons">
                <svg class="weapon" viewBox="0 0 24 24" fill="currentColor"><path d="M4 5h4l10 10-3 3L5 8V5z"/></svg>
                <svg class="kit" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M5 16h14M7 16l1-6 4-3 4 3 1 6M9 10h6"/></svg>
              </div>
            </div>
          </div>
          <div class="slot">
            <div class="name" contenteditable="true" spellcheck="false">Mefisto_D</div>
            <div class="avatar" data-outfit="ghillie"></div>
            <div class="stats">
              <div class="left-stats">
                <div class="row hp-row"><svg viewBox="0 0 24 24" fill="currentColor"><path d="M12 21s-7-4.5-9.5-8.5C.5 9 2.5 5 6.5 5c2 0 3.5 1 5.5 3 2-2 3.5-3 5.5-3 4 0 6 4 4 7.5C19 16.5 12 21 12 21z"/></svg><span class="val" contenteditable="true" spellcheck="false">470</span></div>
                <div class="row spd-row"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2"><path d="M4 16l6-6 4 4 6-8"/></svg><span class="val" contenteditable="true" spellcheck="false">57,3</span></div>
              </div>
              <div class="right-icons">
                <svg class="blocked" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><circle cx="12" cy="12" r="8"/><path d="M6.5 17.5l11-11"/></svg>
                <svg class="kit" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M5 16h14M7 16l1-6 4-3 4 3 1 6M9 10h6"/></svg>
              </div>
            </div>
          </div>
          <div class="slot reserve" style="opacity:.25"></div>
        </div>
      </div>

    </div>
  </div>
</div>

<!-- Контекстное меню аватаров -->
<div class="ctx-menu" id="ctxMenu">
  <div class="ctx-item" data-action="photo">
    <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><rect x="3" y="5" width="18" height="14" rx="2"/><circle cx="9" cy="10" r="2"/><path d="M21 16l-5-5-4 4-2-2-5 5"/></svg>
    <span id="ctxPhotoLabel">Добавить фото</span>
  </div>
  <div class="ctx-item" data-action="stats">
    <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M4 20V10M10 20V4M16 20v-7M22 20H2"/></svg>
    <span>Показать статистику</span>
  </div>
  <div class="ctx-sep" id="ctxSep" style="display:none"></div>
  <div class="ctx-item danger" data-action="clear" id="ctxClear" style="display:none">
    <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M4 7h16M10 11v6M14 11v6M6 7l1 13h10l1-13M9 7V4h6v3"/></svg>
    <span>Убрать фото</span>
  </div>
</div>

<!-- Контекстное меню ультимативного снаряжения -->
<div class="ctx-menu" id="ultCtxMenu">
  <div class="ctx-item" data-ult-type="empty">
    <span>Пустой знак (белый)</span>
  </div>
  <div class="ctx-item" data-ult-type="rifle">
    <span>Винтовка (жёлтая)</span>
  </div>
  <div class="ctx-item" data-ult-type="hammer">
    <span>Кувалда (жёлтая)</span>
  </div>
</div>

<!-- Контекстное меню роли в отряде -->
<div class="ctx-menu" id="roleCtxMenu">
  <div class="ctx-item" data-role-type="empty">
    <span>Пустой знак (белый)</span>
  </div>
  <div class="ctx-item" data-role-type="tent">
    <span>Палатка (жёлтая)</span>
  </div>
  <div class="ctx-item" data-role-type="map">
    <span>Карта (жёлтая)</span>
  </div>
  <div class="ctx-item" data-role-type="armor">
    <span>Бронежилет (жёлтый)</span>
  </div>
</div>

<!-- Контекстное меню правых значков слота -->
<div class="ctx-menu" id="slotIconCtxMenu">
  <div class="ctx-item" data-slot-icon-type="empty">
    <span>Пустой знак (белый)</span>
  </div>
  <div class="ctx-item" data-slot-icon-type="hammer">
    <span>Кувалда (жёлтая)</span>
  </div>
  <div class="ctx-item" data-slot-icon-type="rifle">
    <span>Винтовка (жёлтая)</span>
  </div>
  <div class="ctx-item" data-slot-icon-type="weapon">
    <span>Оружие (белое)</span>
  </div>
  <div class="ctx-item" data-slot-icon-type="kit">
    <span>Набор (ящик) (белый)</span>
  </div>
  <div class="ctx-item" data-slot-icon-type="kit2">
    <span>Набор (палатка) (белый)</span>
  </div>
</div>

<!-- Модальное окно: Карточка игрока -->
<div class="modal-overlay" id="playerModal">
  <div class="player-card" id="playerCard">
    <div class="pc-topbar">
      <div class="pc-clan" id="pcClan">[WWCR] wwcrafters</div>
      <div class="pc-title">Карточка игрока</div>
      <button class="pc-close" id="pcClose" title="Закрыть">✕</button>
    </div>

    <div class="pc-grid">
      <!-- Колонка 1 -->
      <div class="pc-col">
        <div class="pc-pill" id="pcSquad" contenteditable="true" spellcheck="false">Жир</div>
        <div class="pc-name" id="pcName" contenteditable="true" spellcheck="false">Anime_Enotik</div>
        <div class="pc-portrait" id="pcPortrait">
          <div id="pcPortraitContent" style="width:100%;height:100%;display:flex;align-items:center;justify-content:center;"></div>
          <div class="pc-hover-hint">нажмите, чтобы изменить фото</div>
        </div>
        <div class="pc-photo-note" id="pcPhotoNote" contenteditable="true" spellcheck="false" data-placeholder="текст внизу фото..."></div>
      </div>

      <!-- Колонка 2 -->
      <div class="pc-col">
        <div class="pc-pill">Общая информация</div>

        <div class="pc-box pc-row">
          <div class="pc-label">Броня</div>
          <div class="pc-icon" id="pcArmorIcon" title="ЛКМ — фото, ПКМ — убрать фото"></div>
        </div>

        <div class="pc-box pc-row">
          <div class="pc-label">Приведёнка</div>
          <div class="pc-val green" id="pcHp" contenteditable="true" spellcheck="false">560</div>
        </div>

        <div class="pc-box pc-row">
          <div class="pc-label">Скорость</div>
          <div class="pc-val" id="pcSpeed" contenteditable="true" spellcheck="false">—</div>
        </div>

        <div class="pc-box pc-row">
          <div class="pc-label">Ультимативное<br>снаряжение</div>
          <div class="pc-ult-group" id="pcUltGroup">
            <div class="pc-icon" data-ult-index="0" title="Нажмите, чтобы выбрать значок"></div>
            <div class="pc-icon" data-ult-index="1" title="Нажмите, чтобы выбрать значок"></div>
            <div class="pc-icon" data-ult-index="2" title="Нажмите, чтобы выбрать значок"></div>
          </div>
        </div>

        <div class="pc-box pc-row">
          <div class="pc-label">Роль в отряде</div>
          <div class="pc-ult-group" id="pcRoleGroup">
            <div class="pc-icon" data-role-index="0" title="Нажмите, чтобы выбрать значок"></div>
            <div class="pc-icon" data-role-index="1" title="Нажмите, чтобы выбрать значок"></div>
          </div>
        </div>

        <div class="pc-box pc-rank">
          <div class="pc-label">Ранг в клане</div>
          <div class="pc-val red" id="pcRank" contenteditable="true" spellcheck="false">Полковник</div>
        </div>
      </div>

      <!-- Колонка 3 -->
      <div class="pc-col">
        <div class="pc-pill">Оружие</div>

        <div class="pc-slot">
          <div class="pc-slot-head">
            <div class="pc-slot-title">Основное оружие</div>
            <button class="pc-color-toggle red" id="pcWeaponColorBtn" type="button" title="Сменить цвет (красный / жёлтый)">красный</button>
          </div>
          <div class="pc-media" id="pcWeaponMedia" data-field="weapon">
            <div class="pc-media-empty">+ добавить фото</div>
            <button class="pc-img-clear" type="button" title="Убрать фото">×</button>
            <div class="pc-hover-hint">заменить фото</div>
          </div>
          <div class="pc-caption red" id="pcWeaponText" contenteditable="true" spellcheck="false" data-placeholder="название оружия"></div>
        </div>

        <div class="pc-slot">
          <div class="pc-slot-head">
            <div class="pc-slot-title">Снайперская винтовка</div>
            <button class="pc-color-toggle red" id="pcSniperColorBtn" type="button" title="Сменить цвет (красный / жёлтый)">красный</button>
          </div>
          <div class="pc-media" id="pcSniperMedia" data-field="sniper">
            <div class="pc-media-empty">+ добавить фото</div>
            <button class="pc-img-clear" type="button" title="Убрать фото">×</button>
            <div class="pc-hover-hint">заменить фото</div>
          </div>
          <div class="pc-caption red" id="pcSniperText" contenteditable="true" spellcheck="false" data-placeholder="название винтовки"></div>
        </div>
      </div>

      <!-- Колонка 4 -->
      <div class="pc-col">
        <div class="pc-pill">Сборки</div>

        <div class="pc-slot">
          <div class="pc-media" id="pcBuild1Media" data-field="build1">
            <div class="pc-media-empty">+ добавить фото</div>
            <button class="pc-img-clear" type="button" title="Убрать фото">×</button>
            <div class="pc-hover-hint">заменить фото</div>
          </div>
          <div class="pc-caption" id="pcBuild1Text" contenteditable="true" spellcheck="false" data-placeholder="сборка 1"></div>
        </div>

        <div class="pc-slot">
          <div class="pc-media" id="pcBuild2Media" data-field="build2">
            <div class="pc-media-empty">+ добавить фото</div>
            <button class="pc-img-clear" type="button" title="Убрать фото">×</button>
            <div class="pc-hover-hint">заменить фото</div>
          </div>
          <div class="pc-caption" id="pcBuild2Text" contenteditable="true" spellcheck="false" data-placeholder="сборка 2"></div>
        </div>
      </div>
    </div>
  </div>
</div>

<script>
(function(){
  const outfits = {
    heavy: `<svg viewBox="0 0 64 72" fill="none">
      <path d="M22 14c0-6 4-10 10-10s10 4 10 10v6H22v-6z" fill="#4b5563"/>
      <path d="M16 26c2-4 8-6 16-6s14 2 16 6l4 18-6 2-2-10v26H20V36l-2 10-6-2 4-18z" fill="#374151"/>
      <rect x="14" y="24" width="10" height="16" rx="3" fill="#4b5563"/>
      <rect x="40" y="24" width="10" height="16" rx="3" fill="#4b5563"/>
      <rect x="22" y="28" width="20" height="18" rx="3" fill="#4b5563"/>
      <path d="M20 50h9v14h-9zM35 50h9v14h-9z" fill="#374151"/>
    </svg>`,
    tactical: `<svg viewBox="0 0 64 72" fill="none">
      <path d="M22 16c0-6 4-10 10-10s10 4 10 10v8H22v-8z" fill="#4b5563"/>
      <path d="M18 28c3-4 8-5 14-5s11 1 14 5l3 18-5 2-2-9v24H22V39l-2 9-5-2 3-18z" fill="#374151"/>
      <rect x="17" y="26" width="9" height="14" rx="2" fill="#4b5563"/>
      <rect x="38" y="26" width="9" height="14" rx="2" fill="#4b5563"/>
      <rect x="24" y="30" width="16" height="16" rx="2" fill="#4b5563"/>
      <path d="M22 50h8v15h-8zM34 50h8v15h-8z" fill="#374151"/>
    </svg>`,
    ghillie: `<svg viewBox="0 0 64 72" fill="none">
      <path d="M18 20c4-8 10-12 14-12s10 4 14 12l6 18-6 2-4-8 2 24H20l2-24-4 8-6-2 6-18z" fill="#4b5563"/>
      <path d="M16 18l8 4-6 6 10 2-4 8 10-2 4 8 8-6 4 8 6-10 4 6-6 12-42-2-6-18 10-14z" fill="#6b7280" opacity=".7"/>
      <path d="M24 28h16v18H24z" fill="#374151" opacity=".5"/>
      <path d="M22 50h8v14h-8zM34 50h8v14h-8z" fill="#374151"/>
    </svg>`,
    recon: `<svg viewBox="0 0 64 72" fill="none">
      <path d="M22 14c0-6 4-10 10-10s10 4 10 10v7H22v-7z" fill="#4b5563"/>
      <path d="M18 26c3-4 8-5 14-5s11 1 14 5l4 18-6 2-2-9v24H22V37l-2 9-6-2 4-18z" fill="#4b5563"/>
      <path d="M23 30h18v16H23z" fill="#7f1d1d" opacity=".6"/>
      <rect x="16" y="24" width="9" height="15" rx="2" fill="#374151"/>
      <rect x="39" y="24" width="9" height="15" rx="2" fill="#374151"/>
      <path d="M22 50h8v14h-8zM34 50h8v14h-8z" fill="#374151"/>
    </svg>`
  };

  const ultIconsSvg = {
    empty: `<svg viewBox="0 0 24 24" fill="none" stroke="#ffffff" stroke-width="1.8"><circle cx="12" cy="12" r="8"/><path d="M6.5 17.5l11-11"/></svg>`,
    rifle: `<svg viewBox="0 0 24 24" fill="none" stroke="#f5c542" stroke-width="1.7"><path d="M2 15h4l2-2h8l2 2h4v2h-3l-1 2h-5l-1-2H8l-1-2H2v-2z"/><path d="M10 13V9h4v4"/><path d="M15 9l1-2"/></svg>`,
    hammer: `<svg viewBox="0 0 24 24" fill="none" stroke="#f5c542" stroke-width="1.8"><path d="M4 20l7-7"/><rect x="10" y="3" width="7" height="4" rx="1" transform="rotate(45 13.5 5)"/><path d="M14 7l-2 2"/></svg>`
  };

  const roleIconsSvg = {
    empty: `<svg viewBox="0 0 24 24" fill="none" stroke="#ffffff" stroke-width="1.8"><circle cx="12" cy="12" r="8"/><path d="M6.5 17.5l11-11"/></svg>`,
    tent: `<svg viewBox="0 0 24 24" fill="none" stroke="#f5c542" stroke-width="1.8" stroke-linejoin="round" stroke-linecap="round"><path d="M12 3L2 20h20L12 3z"/><path d="M12 10l4.5 10h-9L12 10z"/></svg>`,
    map: `<svg viewBox="0 0 24 24" fill="none" stroke="#f5c542" stroke-width="1.8" stroke-linejoin="round" stroke-linecap="round"><path d="M9 4L3 6v14l6-2 6 2 6-2V4l-6 2-6-2z"/><path d="M9 4v14M15 6v14"/></svg>`,
    armor: `<svg viewBox="0 0 24 24" fill="none" stroke="#f5c542" stroke-width="1.8" stroke-linejoin="round" stroke-linecap="round"><path d="M9 3l3 2 3-2 3 2v6l-1 10H7L6 11V5l3-2z"/><path d="M9 9h6M9 13h6"/></svg>`
  };

  const slotIconsSvg = {
    empty:    `<svg class="empty" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8"><circle cx="12" cy="12" r="8"/><path d="M6.5 17.5l11-11"/></svg>`,
    blocked:  `<svg class="blocked" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><circle cx="12" cy="12" r="8"/><path d="M6.5 17.5l11-11"/></svg>`,
    hammer:   `<svg class="hammer" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8"><path d="M4 20l7-7"/><rect x="10" y="3" width="7" height="4" rx="1" transform="rotate(45 13.5 5)"/><path d="M14 7l-2 2"/></svg>`,
    rifle:    `<svg class="rifle" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.7"><path d="M2 15h4l2-2h8l2 2h4v2h-3l-1 2h-5l-1-2H8l-1-2H2v-2z"/><path d="M10 13V9h4v4"/><path d="M15 9l1-2"/></svg>`,
    weapon:   `<svg class="weapon" viewBox="0 0 24 24" fill="currentColor"><path d="M3 15l4-1 2-3h8l3 3v2h-5l-1 2H8l-1-2-4-1z"/></svg>`,
    kit:      `<svg class="kit" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><rect x="5" y="7" width="14" height="12" rx="2"/><path d="M9 7V5h6v2M9 12h6"/></svg>`,
    kit2:     `<svg class="kit" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M5 16h14M7 16l1-6 4-3 4 3 1 6M9 10h6"/></svg>`,
    none:     ``
  };

  const clanLogo = document.getElementById('clanLogo');
  const slots = [...document.querySelectorAll('.slot')];
  const avatars = [...document.querySelectorAll('.avatar')];

  slots.forEach((slot, idx) => { slot.dataset.slotId = 's' + idx; });

  avatars.forEach((av, i) => {
    av.dataset.avatarId = 'a' + i;
    if (av.dataset.outfit) {
      av.dataset.originalOutfit = av.dataset.outfit;
      av.innerHTML = outfits[av.dataset.outfit] || '';
    }
  });

  function setClanLogo(dataUrl) {
    if (dataUrl) {
      clanLogo.innerHTML = `<img src="${dataUrl}" alt=""><div class="logo-hint">лого</div>`;
      clanLogo.classList.add('has-img');
    } else {
      clanLogo.innerHTML = `<span class="logo-empty">лого</span><div class="logo-hint">+</div>`;
      clanLogo.classList.remove('has-img');
    }
  }

  function ensureHint(av, text) {
    let hint = av.querySelector('.upload-hint');
    if (!hint) {
      hint = document.createElement('div');
      hint.className = 'upload-hint';
      av.appendChild(hint);
    }
    hint.textContent = text;
  }
  avatars.forEach(av => ensureHint(av, 'действия'));

  function setAvatarImage(av, dataUrl) {
    av.removeAttribute('data-outfit');
    av.classList.add('has-img');
    av.innerHTML = `
      <img src="${dataUrl}" alt="">
      <button class="avatar-clear" type="button" title="Убрать фото">×</button>
      <div class="upload-hint">действия</div>
    `;
  }

  function clearAvatarImage(av) {
    const orig = av.dataset.originalOutfit;
    av.classList.remove('has-img');
    if (orig) {
      av.dataset.outfit = orig;
      av.innerHTML = (outfits[orig] || '') + `<div class="upload-hint">действия</div>`;
    } else {
      av.innerHTML = `<div class="upload-hint">действия</div>`;
    }
  }

  function getSlotByAvatar(av) { return av.closest('.slot'); }

  function compressImage(file, maxSize, cb) {
    if (!file || !file.type.startsWith('image/')) return;
    const reader = new FileReader();
    reader.onload = e => {
      const img = new Image();
      img.onload = () => {
        let w = img.width, h = img.height;
        if (w > maxSize || h > maxSize) {
          if (w > h) { h = Math.round(h * maxSize / w); w = maxSize; }
          else { w = Math.round(w * maxSize / h); h = maxSize; }
        }
        const canvas = document.createElement('canvas');
        canvas.width = w; canvas.height = h;
        const ctx = canvas.getContext('2d');
        ctx.drawImage(img, 0, 0, w, h);
        let dataUrl = canvas.toDataURL('image/webp', 0.84);
        if (!dataUrl.startsWith('data:image/webp')) {
          dataUrl = canvas.toDataURL('image/jpeg', 0.84);
        }
        cb(dataUrl);
      };
      img.src = e.target.result;
    };
    reader.readAsDataURL(file);
  }

  const fileInput = document.getElementById('avatarInput');
  let fileTargetCb = null;

  function pickImage(cb) {
    fileTargetCb = cb;
    fileInput.value = '';
    fileInput.click();
  }

  fileInput.addEventListener('change', () => {
    const file = fileInput.files && fileInput.files[0];
    if (file && fileTargetCb) fileTargetCb(file);
  });

  clanLogo.addEventListener('click', () => {
    pickImage(file => {
      compressImage(file, 240, dataUrl => {
        setClanLogo(dataUrl);
        saveAll();
      });
    });
  });

  clanLogo.addEventListener('contextmenu', e => {
    e.preventDefault();
    if (!clanLogo.querySelector('img')) return;
    setClanLogo('');
    saveAll();
  });

  clanLogo.addEventListener('dragover', e => { e.preventDefault(); clanLogo.style.borderColor = '#8fa3bf'; });
  clanLogo.addEventListener('dragleave', () => { clanLogo.style.borderColor = ''; });
  clanLogo.addEventListener('drop', e => {
    e.preventDefault();
    clanLogo.style.borderColor = '';
    const file = e.dataTransfer.files && e.dataTransfer.files[0];
    if (!file) return;
    compressImage(file, 240, dataUrl => { setClanLogo(dataUrl); saveAll(); });
  });

  function setPhotoFromFile(file, slot) {
    const av = slot.querySelector('.avatar');
    compressImage(file, 480, dataUrl => {
      setAvatarImage(av, dataUrl);
      saveAll();
    });
  }

  avatars.forEach(av => {
    av.addEventListener('dragover', e => { e.preventDefault(); av.style.boxShadow = '0 0 0 1px #8fa3bf'; });
    av.addEventListener('dragleave', () => { av.style.boxShadow = ''; });
    av.addEventListener('drop', e => {
      e.preventDefault();
      av.style.boxShadow = '';
      const file = e.dataTransfer.files && e.dataTransfer.files[0];
      const slot = getSlotByAvatar(av);
      if (file && slot) setPhotoFromFile(file, slot);
    });
  });

  const ctxMenu = document.getElementById('ctxMenu');
  const ctxPhotoLabel = document.getElementById('ctxPhotoLabel');
  const ctxSep = document.getElementById('ctxSep');
  const ctxClear = document.getElementById('ctxClear');
  let ctxTargetSlot = null;

  function openCtxMenu(av, x, y) {
    const slot = getSlotByAvatar(av);
    if (!slot) return;
    ctxTargetSlot = slot;
    const hasImg = av.classList.contains('has-img');
    ctxPhotoLabel.textContent = hasImg ? 'Заменить фото' : 'Добавить фото';
    ctxSep.style.display = hasImg ? 'block' : 'none';
    ctxClear.style.display = hasImg ? 'flex' : 'none';

    ctxMenu.classList.add('open');
    const mw = 200, mh = hasImg ? 128 : 92;
    let left = Math.min(x, window.innerWidth - mw - 8);
    let top = Math.min(y, window.innerHeight - mh - 8);
    ctxMenu.style.left = Math.max(8, left) + 'px';
    ctxMenu.style.top = Math.max(8, top) + 'px';
  }

  function closeCtxMenu() {
    ctxMenu.classList.remove('open');
    ctxTargetSlot = null;
  }

  avatars.forEach(av => {
    av.addEventListener('click', e => {
      if (e.target.closest('.avatar-clear')) {
        e.stopPropagation();
        const slot = getSlotByAvatar(av);
        if (slot) {
          clearAvatarImage(av);
          saveAll();
        }
        return;
      }
      e.stopPropagation();
      const rect = av.getBoundingClientRect();
      openCtxMenu(av, rect.left + rect.width / 2, rect.bottom + 4);
    });
  });

  // Глобальное закрытие меню
  document.addEventListener('click', e => {
    if (!e.target.closest('#ctxMenu')) closeCtxMenu();
    if (!e.target.closest('#ultCtxMenu') && !e.target.closest('.pc-ult-group')) {
      closeUltCtxMenu();
    }
    if (!e.target.closest('#roleCtxMenu') && !e.target.closest('#pcRoleGroup')) {
      closeRoleCtxMenu();
    }
    if (!e.target.closest('#slotIconCtxMenu') && !e.target.closest('.slot-icon')) {
      closeSlotIconMenu();
    }
  });
  window.addEventListener('resize', () => { closeCtxMenu(); closeUltCtxMenu(); closeRoleCtxMenu(); closeSlotIconMenu(); });
  window.addEventListener('scroll', () => { closeCtxMenu(); closeUltCtxMenu(); closeRoleCtxMenu(); closeSlotIconMenu(); }, true);

  ctxMenu.addEventListener('click', e => {
    const item = e.target.closest('.ctx-item');
    if (!item || !ctxTargetSlot) return;
    const action = item.dataset.action;
    const slot = ctxTargetSlot;
    closeCtxMenu();

    if (action === 'photo') {
      pickImage(file => setPhotoFromFile(file, slot));
    } else if (action === 'stats') {
      openPlayerCard(slot);
    } else if (action === 'clear') {
      const av = slot.querySelector('.avatar');
      clearAvatarImage(av);
      saveAll();
    }
  });

  const modal = document.getElementById('playerModal');
  const playerCard = document.getElementById('playerCard');
  let currentCardSlot = null;

  const pcSquad = document.getElementById('pcSquad');
  const pcName = document.getElementById('pcName');
  const pcPortrait = document.getElementById('pcPortrait');
  const pcPortraitContent = document.getElementById('pcPortraitContent');
  const pcPhotoNote = document.getElementById('pcPhotoNote');
  const pcHp = document.getElementById('pcHp');
  const pcSpeed = document.getElementById('pcSpeed');
  const pcRank = document.getElementById('pcRank');
  const pcClan = document.getElementById('pcClan');

  const pcArmorIcon = document.getElementById('pcArmorIcon');
  const pcUltGroup = document.getElementById('pcUltGroup');
  const pcUltIcons = [...pcUltGroup.querySelectorAll('.pc-icon')];
  const pcRoleGroup = document.getElementById('pcRoleGroup');
  const pcRoleIcons = [...pcRoleGroup.querySelectorAll('.pc-icon')];

  const pcWeaponMedia = document.getElementById('pcWeaponMedia');
  const pcWeaponText = document.getElementById('pcWeaponText');
  const pcWeaponColorBtn = document.getElementById('pcWeaponColorBtn');
  const pcSniperMedia = document.getElementById('pcSniperMedia');
  const pcSniperText = document.getElementById('pcSniperText');
  const pcSniperColorBtn = document.getElementById('pcSniperColorBtn');
  const pcBuild1Media = document.getElementById('pcBuild1Media');
  const pcBuild1Text = document.getElementById('pcBuild1Text');
  const pcBuild2Media = document.getElementById('pcBuild2Media');
  const pcBuild2Text = document.getElementById('pcBuild2Text');

  // ---- Меню ульты ----
  const ultCtxMenu = document.getElementById('ultCtxMenu');
  let ultCtxIndex = null;

  function openUltCtxMenu(index, x, y) {
    if (!currentCardSlot) return;
    ultCtxIndex = index;
    ultCtxMenu.classList.add('open');
    const mw = 200, mh = 130;
    let left = Math.min(x, window.innerWidth - mw - 8);
    let top = Math.min(y, window.innerHeight - mh - 8);
    ultCtxMenu.style.left = Math.max(8, left) + 'px';
    ultCtxMenu.style.top = Math.max(8, top) + 'px';
  }

  function closeUltCtxMenu() {
    ultCtxMenu.classList.remove('open');
    ultCtxIndex = null;
  }

  ultCtxMenu.addEventListener('click', e => {
    const item = e.target.closest('.ctx-item');
    if (!item || ultCtxIndex === null || !currentCardSlot) return;
    const idx = ultCtxIndex;
    const slot = currentCardSlot;
    closeUltCtxMenu();

    const type = item.dataset.ultType;
    if (!type) return;

    const data = getSlotCardData(slot);
    const types = Array.isArray(data.ultIconTypes) ? data.ultIconTypes.slice() : ['empty', 'empty', 'empty'];
    types[idx] = type;
    data.ultIconTypes = types;
    data.ultImgs = ['', '', ''];
    setSlotCardData(slot, data);
    renderUltIcon(pcUltIcons[idx], type);
    saveAll();
  });

  // ---- Меню роли (2 значка) ----
  const roleCtxMenu = document.getElementById('roleCtxMenu');
  let roleCtxIndex = null;

  function openRoleCtxMenu(index, x, y) {
    if (!currentCardSlot) return;
    roleCtxIndex = index;
    roleCtxMenu.classList.add('open');
    const mw = 210, mh = 150;
    let left = Math.min(x, window.innerWidth - mw - 8);
    let top = Math.min(y, window.innerHeight - mh - 8);
    roleCtxMenu.style.left = Math.max(8, left) + 'px';
    roleCtxMenu.style.top = Math.max(8, top) + 'px';
  }

  function closeRoleCtxMenu() {
    roleCtxMenu.classList.remove('open');
    roleCtxIndex = null;
  }

  roleCtxMenu.addEventListener('click', e => {
    const item = e.target.closest('.ctx-item');
    if (!item || roleCtxIndex === null || !currentCardSlot) return;
    const type = item.dataset.roleType;
    const idx = roleCtxIndex;
    const slot = currentCardSlot;
    closeRoleCtxMenu();
    if (!type) return;

    const data = getSlotCardData(slot);
    const types = getRoleTypes(data).slice();
    types[idx] = type;
    data.roleIconTypes = types;
    delete data.roleIconType;
    setSlotCardData(slot, data);
    renderRoleIcon(pcRoleIcons[idx], type);
    saveAll();
  });

  function getRoleTypes(cardData) {
    if (Array.isArray(cardData.roleIconTypes)) return cardData.roleIconTypes;
    if (cardData.roleIconType) return [cardData.roleIconType, 'empty'];
    return ['empty', 'empty'];
  }

  pcRoleIcons.forEach((iconEl, index) => {
    iconEl.addEventListener('click', e => {
      e.preventDefault();
      e.stopPropagation();
      if (!currentCardSlot) return;
      closeCtxMenu();
      closeUltCtxMenu();
      closeSlotIconMenu();
      openRoleCtxMenu(index, e.clientX, e.clientY);
    });
    iconEl.addEventListener('contextmenu', e => {
      e.preventDefault();
      e.stopPropagation();
      if (!currentCardSlot) return;
      closeCtxMenu();
      closeUltCtxMenu();
      closeSlotIconMenu();
      openRoleCtxMenu(index, e.clientX, e.clientY);
    });
  });

  // ---- Меню правых значков слота ----
  const slotIconCtxMenu = document.getElementById('slotIconCtxMenu');
  let slotIconTarget = null;

  function openSlotIconMenu(slot, index, x, y) {
    slotIconTarget = {slot, index};
    slotIconCtxMenu.classList.add('open');
    const mw = 220, mh = 260;
    const left = Math.min(x, window.innerWidth - mw - 8);
    const top = Math.min(y, window.innerHeight - mh - 8);
    slotIconCtxMenu.style.left = Math.max(8, left) + 'px';
    slotIconCtxMenu.style.top = Math.max(8, top) + 'px';
  }

  function closeSlotIconMenu() {
    slotIconCtxMenu.classList.remove('open');
    slotIconTarget = null;
  }

  slotIconCtxMenu.addEventListener('click', e => {
    const item = e.target.closest('.ctx-item');
    if (!item || !slotIconTarget) return;
    const type = item.dataset.slotIconType;
    const {slot, index} = slotIconTarget;
    closeSlotIconMenu();
    if (!type) return;

    const cardData = getSlotCardData(slot);
    if (!Array.isArray(cardData.rightIconTypes)) {
      cardData.rightIconTypes = ['blocked', 'kit'];
    }
    cardData.rightIconTypes[index] = type;
    setSlotCardData(slot, cardData);

    const icons = slot.querySelectorAll('.right-icons .slot-icon');
    if (icons[index]) renderSlotIcon(icons[index], type);
    saveAll();
  });

  function renderSlotIcon(el, type) {
    el.innerHTML = slotIconsSvg[type] || slotIconsSvg.none || '';
  }

  function initSlotIcons() {
    document.querySelectorAll('.slot').forEach(slot => {
      const ri = slot.querySelector('.right-icons');
      if (!ri) return;

      // Оборачиваем SVG в .slot-icon.
      // ВАЖНО: сначала replaceChild (wrapper встаёт на место child, child отсоединён),
      // потом appendChild (child вкладывается в wrapper).
      const children = [...ri.children];
      children.forEach((child, i) => {
        if (child.classList.contains('slot-icon')) return;
        const wrapper = document.createElement('div');
        wrapper.className = 'slot-icon';
        wrapper.dataset.slotIcon = String(i);
        ri.replaceChild(wrapper, child);
        wrapper.appendChild(child);
      });

      if (ri.dataset.bound !== '1') {
        ri.dataset.bound = '1';
        ri.addEventListener('click', e => {
          const icon = e.target.closest('.slot-icon');
          if (!icon) return;
          e.stopPropagation();
          closeCtxMenu();
          closeUltCtxMenu();
          closeRoleCtxMenu();
          const idx = parseInt(icon.dataset.slotIcon, 10) || 0;
          openSlotIconMenu(slot, idx, e.clientX, e.clientY);
        });
      }

      const cardData = getSlotCardData(slot);
      if (Array.isArray(cardData.rightIconTypes)) {
        const icons = ri.querySelectorAll('.slot-icon');
        cardData.rightIconTypes.forEach((type, i) => {
          if (icons[i]) renderSlotIcon(icons[i], type);
        });
      }
    });
  }

  function getSlotCardData(slot) {
    try { return JSON.parse(slot.dataset.card || '{}'); }
    catch (e) { return {}; }
  }
  function setSlotCardData(slot, data) {
    slot.dataset.card = JSON.stringify(data);
  }

  function getSquadShortName(slot) {
    const head = slot.closest('.squad')?.querySelector('.squad-head');
    if (!head) return 'Отряд';
    const t = head.textContent.trim();
    return t.replace(/\(.*\)/, '').trim() || t;
  }

  function getSlotName(slot) {
    const nameEl = slot.querySelector('.name');
    if (!nameEl) return '';
    const clone = nameEl.cloneNode(true);
    clone.querySelectorAll('.tag-res').forEach(x => x.remove());
    return clone.textContent.trim();
  }

  function getSquadAccent(slot) {
    const squad = slot.closest('.squad');
    if (!squad) return '#6b7280';
    return getComputedStyle(squad).getPropertyValue('--sq').trim() || '#6b7280';
  }

  function renderPortrait(slot) {
    const cardData = getSlotCardData(slot);
    pcPortraitContent.innerHTML = '';
    pcPortrait.classList.remove('has-img');
    pcPortrait.querySelectorAll('.pc-img-clear').forEach(x => x.remove());

    if (cardData.portraitImg) {
      pcPortrait.classList.add('has-img');
      const big = document.createElement('img');
      big.src = cardData.portraitImg;
      big.alt = '';
      pcPortraitContent.appendChild(big);

      const clr = document.createElement('button');
      clr.className = 'pc-img-clear';
      clr.type = 'button';
      clr.title = 'Убрать фото';
      clr.textContent = '×';
      clr.addEventListener('click', e => {
        e.stopPropagation();
        const data = getSlotCardData(slot);
        data.portraitImg = '';
        setSlotCardData(slot, data);
        renderPortrait(slot);
        saveAll();
      });
      pcPortrait.appendChild(clr);
    } else {
      const av = slot.querySelector('.avatar');
      const orig = av?.dataset.originalOutfit;
      if (orig && outfits[orig]) {
        pcPortraitContent.innerHTML = outfits[orig];
      } else {
        pcPortraitContent.innerHTML = `<div class="pc-portrait-empty">нет фото</div>`;
      }
    }
  }

  function renderMiniIcon(el, defaultSvg, imgSrc) {
    el.classList.toggle('has-img', !!imgSrc);
    if (imgSrc) {
      el.innerHTML = `
        <img src="${imgSrc}" alt="">
        <div class="pc-hover-hint">заменить (ПКМ — убрать)</div>
      `;
    } else {
      el.innerHTML = (defaultSvg || '') + `<div class="pc-hover-hint">+ фото</div>`;
    }
  }

  function renderUltIcon(el, type) {
    el.classList.remove('has-img');
    const svg = ultIconsSvg[type] || ultIconsSvg.empty;
    el.innerHTML = svg + `<div class="pc-hover-hint">выбрать значок</div>`;
  }

  function renderRoleIcon(el, type) {
    el.classList.remove('has-img');
    const svg = roleIconsSvg[type] || roleIconsSvg.empty;
    el.innerHTML = svg + `<div class="pc-hover-hint">выбрать значок</div>`;
  }

  function renderMedia(mediaEl, imgSrc) {
    mediaEl.classList.toggle('has-img', !!imgSrc);
    const clearBtn = mediaEl.querySelector('.pc-img-clear');
    const hint = mediaEl.querySelector('.pc-hover-hint');
    mediaEl.querySelectorAll('img, .pc-media-empty').forEach(x => x.remove());

    if (imgSrc) {
      const img = document.createElement('img');
      img.src = imgSrc;
      img.alt = '';
      mediaEl.insertBefore(img, clearBtn);
      if (hint) hint.textContent = 'заменить фото';
    } else {
      const empty = document.createElement('div');
      empty.className = 'pc-media-empty';
      empty.textContent = '+ добавить фото';
      mediaEl.insertBefore(empty, clearBtn);
      if (hint) hint.textContent = 'добавить фото';
    }
  }

  function syncTextValue(el, value) {
    const v = (value === '?' || value === undefined || value === null || value === '') ? '—' : value;
    el.textContent = v;
    el.classList.toggle('muted', v === '—');
  }

  function applyCaptionColor(textEl, btnEl, color) {
    const c = color === 'yellow' ? 'yellow' : 'red';
    textEl.classList.remove('red', 'yellow');
    textEl.classList.add(c);
    if (btnEl) {
      btnEl.classList.remove('red', 'yellow');
      btnEl.classList.add(c);
      btnEl.textContent = c === 'yellow' ? 'жёлтый' : 'красный';
    }
  }

  function openPlayerCard(slot) {
    currentCardSlot = slot;
    const cardData = getSlotCardData(slot);

    playerCard.style.setProperty('--sq', getSquadAccent(slot));

    const clanTitleEl = document.querySelector('.clan-title');
    pcClan.textContent = clanTitleEl ? clanTitleEl.textContent.trim() : '[WWCR] wwcrafters';

    pcSquad.textContent = getSquadShortName(slot);
    pcName.textContent = getSlotName(slot);

    const hpVal = slot.querySelector('.hp-row .val')?.textContent.trim() || '';
    const spdVal = slot.querySelector('.spd-row .val')?.textContent.trim() || '';
    syncTextValue(pcHp, hpVal);
    pcHp.classList.add('green');
    syncTextValue(pcSpeed, spdVal);

    pcRank.textContent = cardData.rank || 'Полковник';
    pcPhotoNote.textContent = cardData.portraitNote || '';

    const armorSvg = outfits[slot.querySelector('.avatar')?.dataset.originalOutfit || 'heavy'] || outfits.heavy;
    renderMiniIcon(pcArmorIcon, armorSvg, cardData.armorImg);

    const ultTypes = Array.isArray(cardData.ultIconTypes) ? cardData.ultIconTypes : ['empty', 'empty', 'empty'];
    pcUltIcons.forEach((icon, i) => {
      renderUltIcon(icon, ultTypes[i] || 'empty');
    });

    const roleTypes = getRoleTypes(cardData);
    pcRoleIcons.forEach((icon, i) => {
      renderRoleIcon(icon, roleTypes[i] || 'empty');
    });

    renderPortrait(slot);

    renderMedia(pcWeaponMedia, cardData.weaponImg);
    pcWeaponText.textContent = cardData.weaponText || '';
    applyCaptionColor(pcWeaponText, pcWeaponColorBtn, cardData.weaponColor || 'red');

    renderMedia(pcSniperMedia, cardData.sniperImg);
    pcSniperText.textContent = cardData.sniperText || '';
    applyCaptionColor(pcSniperText, pcSniperColorBtn, cardData.sniperColor || 'red');

    renderMedia(pcBuild1Media, cardData.build1Img);
    pcBuild1Text.textContent = cardData.build1Text || '';
    renderMedia(pcBuild2Media, cardData.build2Img);
    pcBuild2Text.textContent = cardData.build2Text || '';

    modal.classList.add('open');
  }

  function closePlayerCard() {
    modal.classList.remove('open');
    currentCardSlot = null;
    closeCtxMenu();
    closeUltCtxMenu();
    closeRoleCtxMenu();
  }

  document.getElementById('pcClose').addEventListener('click', closePlayerCard);

  pcPortrait.addEventListener('click', e => {
    if (e.target.closest('.pc-img-clear')) return;
    if (!currentCardSlot) return;
    const slot = currentCardSlot;
    pickImage(file => {
      compressImage(file, 520, dataUrl => {
        const data = getSlotCardData(slot);
        data.portraitImg = dataUrl;
        setSlotCardData(slot, data);
        renderPortrait(slot);
        saveAll();
      });
    });
  });

  pcPortrait.addEventListener('dragover', e => { e.preventDefault(); pcPortrait.style.borderColor = '#8fa3bf'; });
  pcPortrait.addEventListener('dragleave', () => { pcPortrait.style.borderColor = ''; });
  pcPortrait.addEventListener('drop', e => {
    e.preventDefault();
    pcPortrait.style.borderColor = '';
    if (!currentCardSlot) return;
    const file = e.dataTransfer.files && e.dataTransfer.files[0];
    if (!file) return;
    const slot = currentCardSlot;
    compressImage(file, 520, dataUrl => {
      const data = getSlotCardData(slot);
      data.portraitImg = dataUrl;
      setSlotCardData(slot, data);
      renderPortrait(slot);
      saveAll();
    });
  });

  function bindMiniIconUpload(iconEl, field) {
    const defaultFor = () => {
      if (field === 'armorImg') {
        return outfits[currentCardSlot?.querySelector('.avatar')?.dataset.originalOutfit || 'heavy'] || outfits.heavy;
      }
      return '';
    };

    iconEl.addEventListener('click', () => {
      if (!currentCardSlot) return;
      pickImage(file => {
        compressImage(file, 360, dataUrl => {
          const data = getSlotCardData(currentCardSlot);
          data[field] = dataUrl;
          setSlotCardData(currentCardSlot, data);
          renderMiniIcon(iconEl, defaultFor(), dataUrl);
          saveAll();
        });
      });
    });

    iconEl.addEventListener('contextmenu', e => {
      e.preventDefault();
      if (!currentCardSlot) return;
      const data = getSlotCardData(currentCardSlot);
      if (!data[field]) return;
      data[field] = '';
      setSlotCardData(currentCardSlot, data);
      renderMiniIcon(iconEl, defaultFor(), '');
      saveAll();
    });
  }
  bindMiniIconUpload(pcArmorIcon, 'armorImg');

  pcUltIcons.forEach((iconEl, index) => {
    iconEl.addEventListener('click', e => {
      e.preventDefault();
      e.stopPropagation();
      if (!currentCardSlot) return;
      closeCtxMenu();
      closeRoleCtxMenu();
      closeSlotIconMenu();
      openUltCtxMenu(index, e.clientX, e.clientY);
    });

    iconEl.addEventListener('contextmenu', e => {
      e.preventDefault();
      e.stopPropagation();
      if (!currentCardSlot) return;
      closeCtxMenu();
      closeRoleCtxMenu();
      closeSlotIconMenu();
      openUltCtxMenu(index, e.clientX, e.clientY);
    });
  });

  function bindMediaUpload(mediaEl, field) {
    mediaEl.addEventListener('click', e => {
      if (e.target.closest('.pc-img-clear')) {
        e.stopPropagation();
        if (!currentCardSlot) return;
        const data = getSlotCardData(currentCardSlot);
        data[field + 'Img'] = '';
        setSlotCardData(currentCardSlot, data);
        renderMedia(mediaEl, '');
        saveAll();
        return;
      }
      if (!currentCardSlot) return;
      pickImage(file => {
        compressImage(file, 520, dataUrl => {
          const data = getSlotCardData(currentCardSlot);
          data[field + 'Img'] = dataUrl;
          setSlotCardData(currentCardSlot, data);
          renderMedia(mediaEl, dataUrl);
          saveAll();
        });
      });
    });

    mediaEl.addEventListener('dragover', e => { e.preventDefault(); mediaEl.style.borderColor = '#8fa3bf'; });
    mediaEl.addEventListener('dragleave', () => { mediaEl.style.borderColor = ''; });
    mediaEl.addEventListener('drop', e => {
      e.preventDefault();
      mediaEl.style.borderColor = '';
      if (!currentCardSlot) return;
      const file = e.dataTransfer.files && e.dataTransfer.files[0];
      if (!file) return;
      compressImage(file, 520, dataUrl => {
        const data = getSlotCardData(currentCardSlot);
        data[field + 'Img'] = dataUrl;
        setSlotCardData(currentCardSlot, data);
        renderMedia(mediaEl, dataUrl);
        saveAll();
      });
    });
  }
  bindMediaUpload(pcWeaponMedia, 'weapon');
  bindMediaUpload(pcSniperMedia, 'sniper');
  bindMediaUpload(pcBuild1Media, 'build1');
  bindMediaUpload(pcBuild2Media, 'build2');

  pcWeaponColorBtn.addEventListener('click', () => {
    if (!currentCardSlot) return;
    const data = getSlotCardData(currentCardSlot);
    const next = (data.weaponColor === 'yellow') ? 'red' : 'yellow';
    data.weaponColor = next;
    setSlotCardData(currentCardSlot, data);
    applyCaptionColor(pcWeaponText, pcWeaponColorBtn, next);
    saveAll();
  });

  pcSniperColorBtn.addEventListener('click', () => {
    if (!currentCardSlot) return;
    const data = getSlotCardData(currentCardSlot);
    const next = (data.sniperColor === 'yellow') ? 'red' : 'yellow';
    data.sniperColor = next;
    setSlotCardData(currentCardSlot, data);
    applyCaptionColor(pcSniperText, pcSniperColorBtn, next);
    saveAll();
  });

  pcSquad.addEventListener('input', () => {
    if (!currentCardSlot) return;
    const squad = currentCardSlot.closest('.squad');
    const head = squad?.querySelector('.squad-head');
    if (head) {
      const val = pcSquad.textContent.trim();
      head.textContent = val || 'Отряд';
    }
    saveAll();
  });

  pcName.addEventListener('input', () => {
    if (!currentCardSlot) return;
    const nameEl = currentCardSlot.querySelector('.name');
    if (!nameEl) return;
    const isReserve = !!nameEl.querySelector('.tag-res');
    const val = pcName.textContent.trim();
    if (isReserve) {
      nameEl.innerHTML = `<span class="tag-res">Запас</span>${val}`;
    } else {
      nameEl.textContent = val;
    }
    saveAll();
  });

  pcHp.addEventListener('input', () => {
    if (!currentCardSlot) return;
    const valEl = currentCardSlot.querySelector('.hp-row .val');
    if (!valEl) return;
    let v = pcHp.textContent.trim();
    if (v === '—' || v === '') v = '?';
    valEl.textContent = v;
    valEl.classList.toggle('unknown', v === '?');
    saveAll();
  });

  pcSpeed.addEventListener('input', () => {
    if (!currentCardSlot) return;
    const valEl = currentCardSlot.querySelector('.spd-row .val');
    if (!valEl) return;
    let v = pcSpeed.textContent.trim();
    if (v === '—' || v === '') v = '?';
    valEl.textContent = v;
    valEl.classList.toggle('unknown', v === '?');
    saveAll();
  });

  function saveCardField(field, value) {
    if (!currentCardSlot) return;
    const data = getSlotCardData(currentCardSlot);
    data[field] = value;
    setSlotCardData(currentCardSlot, data);
    saveAll();
  }

  pcRank.addEventListener('input', () => saveCardField('rank', pcRank.textContent.trim()));
  pcPhotoNote.addEventListener('input', () => saveCardField('portraitNote', pcPhotoNote.textContent.trim()));
  pcWeaponText.addEventListener('input', () => saveCardField('weaponText', pcWeaponText.textContent.trim()));
  pcSniperText.addEventListener('input', () => saveCardField('sniperText', pcSniperText.textContent.trim()));
  pcBuild1Text.addEventListener('input', () => saveCardField('build1Text', pcBuild1Text.textContent.trim()));
  pcBuild2Text.addEventListener('input', () => saveCardField('build2Text', pcBuild2Text.textContent.trim()));

  [pcSquad, pcName, pcPhotoNote, pcHp, pcSpeed, pcRank, pcWeaponText, pcSniperText, pcBuild1Text, pcBuild2Text].forEach(el => {
    el.addEventListener('keydown', e => {
      if (e.key === 'Enter') {
        e.preventDefault();
        el.blur();
      }
    });
  });

  const editableEls = [...document.querySelectorAll('.board [contenteditable="true"]')];
  editableEls.forEach((el, idx) => {
    el.dataset.editId = 'e' + idx;
    el.addEventListener('keydown', e => {
      if (e.key === 'Enter') {
        e.preventDefault();
        el.blur();
      }
    });
    el.addEventListener('input', saveAll);
  });

  const STORAGE_KEY = 'wwcr_roster_v10';
  const saveStatus = document.getElementById('saveStatus');

  function collectState() {
    const state = { texts: {}, avatars: {}, cards: {}, logo: '' };
    editableEls.forEach(el => {
      state.texts[el.dataset.editId] = el.innerHTML;
    });
    avatars.forEach(av => {
      const img = av.querySelector('img');
      state.avatars[av.dataset.avatarId] = img ? img.src : '';
    });
    slots.forEach(slot => {
      state.cards[slot.dataset.slotId] = slot.dataset.card || '';
    });
    const logoImg = clanLogo.querySelector('img');
    state.logo = logoImg ? logoImg.src : '';
    return state;
  }

  function saveAll() {
    const state = collectState();
    try {
      localStorage.setItem(STORAGE_KEY, JSON.stringify(state));
      showSaved();
    } catch (err) {
      saveStatus.textContent = 'не сохранено (память)';
      saveStatus.classList.remove('active');
    }
  }

  function showSaved() {
    saveStatus.textContent = 'сохранено';
    saveStatus.classList.add('active');
    clearTimeout(showSaved.timer);
    showSaved.timer = setTimeout(() => {
      saveStatus.textContent = 'автосохранение вкл';
      saveStatus.classList.remove('active');
    }, 1200);
  }

  function applyState(state) {
    if (!state) return;

    if (state.texts) {
      editableEls.forEach(el => {
        const v = state.texts[el.dataset.editId];
        if (typeof v === 'string') el.innerHTML = v;
      });
    }
    if (state.avatars) {
      avatars.forEach(av => {
        const src = state.avatars[av.dataset.avatarId];
        if (src) setAvatarImage(av, src);
      });
    }
    if (state.cards) {
      slots.forEach(slot => {
        const card = state.cards[slot.dataset.slotId];
        if (card) slot.dataset.card = card;
      });
    }
    if (state.logo) setClanLogo(state.logo);
  }

  function loadAll() {
    let state = null;

    try {
      state = JSON.parse(localStorage.getItem(STORAGE_KEY) || 'null');
    } catch (e) { state = null; }

    if (!state) {
      const embedded = document.getElementById('preloaded-state');
      if (embedded) {
        try { state = JSON.parse(embedded.textContent); } catch (e) { state = null; }
        if (state) {
          try { localStorage.setItem(STORAGE_KEY, JSON.stringify(state)); } catch (e) {}
        }
      }
    }

    if (state) applyState(state);
  }

  document.getElementById('downloadBtn').addEventListener('click', () => {
    const state = collectState();
    const clone = document.documentElement.cloneNode(true);

    clone.querySelectorAll('.ctx-menu.open').forEach(m => m.classList.remove('open'));
    const pm = clone.querySelector('#playerModal');
    if (pm) pm.classList.remove('open');

    const old = clone.querySelector('#preloaded-state');
    if (old) old.remove();

    const s = document.createElement('script');
    s.id = 'preloaded-state';
    s.type = 'application/json';
    s.textContent = JSON.stringify(state).replace(/</g, '\\u003c');

    const body = clone.querySelector('body');
    body.insertBefore(s, body.firstChild);

    const html = '<!DOCTYPE html>\n' + clone.outerHTML;
    const blob = new Blob([html], { type: 'text/html' });
    const url = URL.createObjectURL(blob);
    const a = document.createElement('a');
    a.href = url;
    a.download = 'wwcrafters.html';
    document.body.appendChild(a);
    a.click();
    a.remove();
    setTimeout(() => URL.revokeObjectURL(url), 1000);
  });

  document.getElementById('resetBtn').addEventListener('click', () => {
    if (!confirm('Сбросить все правки и фото?')) return;
    try { localStorage.removeItem(STORAGE_KEY); } catch (e) {}
    location.reload();
  });

  loadAll();
  initSlotIcons();
})();
</script>
</body>
</html>
