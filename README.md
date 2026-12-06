<!doctype html>
<html lang="ar" dir="rtl">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1,viewport-fit=cover">
<meta name="theme-color" content="#1d4ed8">
<meta name="description" content="منصة إدارة السنتر — طلاب، مجموعات، حصص، حضور بالكارت، بطاقات QR">
<title>سنتر الفارس — إدارة السنتر</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Cairo:wght@400;600;700;800&display=swap" rel="stylesheet">
<style>:root{
  --primary:#1d4ed8; --primary-2:#2563eb; --primary-soft:#e8efff; --primary-ink:#1e3a8a;
  --bg:#f1f5f9; --card:#ffffff; --text:#0f172a; --muted:#64748b; --line:#e2e8f0;
  --ok:#16a34a; --ok-soft:#e7f7ec; --warn:#d97706; --warn-soft:#fdf3e3; --bad:#dc2626; --bad-soft:#fdeaea;
  --radius:16px; --radius-sm:12px;
  --shadow:0 1px 2px rgba(15,23,42,.06),0 10px 24px -16px rgba(15,23,42,.25);
}
*{box-sizing:border-box;-webkit-tap-highlight-color:transparent}
html,body{margin:0;padding:0}
body{
  font-family:"Cairo","Tajawal","Noto Kufi Arabic","Segoe UI",Tahoma,Arial,sans-serif;
  background:#e7edf6;color:var(--text);font-size:15px;line-height:1.6;
  -webkit-text-size-adjust:100%;
}
button,input,select,textarea{font-family:inherit;font-size:inherit;color:inherit}
a{color:var(--primary);text-decoration:none}
.app{max-width:520px;margin:0 auto;min-height:100vh;background:var(--bg);padding-bottom:88px;position:relative;box-shadow:0 0 0 1px rgba(15,23,42,.04)}
@media(min-width:760px){.app{margin:0 auto;min-height:100vh;box-shadow:0 20px 60px -30px rgba(15,23,42,.35)}}

/* ---------- app bar ---------- */
.appbar{position:sticky;top:0;z-index:40;background:linear-gradient(180deg,#1d4ed8,#1e40af);color:#fff;padding:12px 14px;display:flex;align-items:center;gap:10px;box-shadow:0 6px 18px -12px rgba(30,64,175,.9)}
.appbar h1{font-size:17px;font-weight:700;margin:0;flex:1;min-width:0;white-space:nowrap;overflow:hidden;text-overflow:ellipsis}
.appbar .sub{font-size:11.5px;opacity:.85;font-weight:400;display:block;line-height:1.2}
.iconbtn{width:38px;height:38px;border-radius:12px;border:0;background:rgba(255,255,255,.14);color:#fff;display:grid;place-items:center;font-size:18px;cursor:pointer;flex:0 0 auto}
.iconbtn:active{background:rgba(255,255,255,.28)}
.appbar .brand{width:36px;height:36px;border-radius:11px;background:rgba(255,255,255,.18);display:grid;place-items:center;font-weight:800;font-size:15px;flex:0 0 auto}

/* ---------- page ---------- */
.page{padding:14px 14px 10px}
.page-title{font-size:19px;font-weight:800;margin:0 0 2px}
.page-sub{color:var(--muted);font-size:12.5px;margin:0 0 14px}
.section{margin:0 0 14px}
.section-title{font-size:14px;font-weight:700;margin:0 0 8px;display:flex;align-items:center;justify-content:space-between;gap:8px}
.section-title small{font-weight:500;color:var(--muted);font-size:12px}

/* ---------- cards ---------- */
.card{background:var(--card);border-radius:var(--radius);box-shadow:var(--shadow);padding:14px;margin-bottom:12px;border:1px solid rgba(15,23,42,.04)}
.card.tight{padding:10px 12px}
.card-head{display:flex;align-items:center;gap:10px;margin-bottom:10px}
.card-head h3{font-size:15px;font-weight:700;margin:0;flex:1}
.card-head .meta{font-size:12px;color:var(--muted)}
.hint{background:#fffbeb;border:1px solid #fde68a;color:#92400e;border-radius:12px;padding:10px 12px;font-size:12.5px;line-height:1.7}
.hint.blue{background:var(--primary-soft);border-color:#c7d7fe;color:var(--primary-ink)}
.hint.red{background:var(--bad-soft);border-color:#fbc9c9;color:#991b1b}

/* ---------- stats ---------- */
.stats{display:grid;grid-template-columns:repeat(2,1fr);gap:10px;margin-bottom:14px}
.stat{background:#fff;border-radius:var(--radius);padding:12px;box-shadow:var(--shadow);border:1px solid rgba(15,23,42,.04);position:relative;overflow:hidden}
.stat .n{font-size:24px;font-weight:800;line-height:1.1}
.stat .l{font-size:12px;color:var(--muted)}
.stat.ok .n{color:var(--ok)} .stat.bad .n{color:var(--bad)} .stat.blue .n{color:var(--primary)}
.stat .ic{position:absolute;inset-inline-end:10px;top:10px;font-size:16px;opacity:.5}

/* ---------- buttons ---------- */
.btn{display:inline-flex;align-items:center;justify-content:center;gap:6px;border:0;border-radius:12px;padding:11px 16px;font-weight:700;font-size:14px;background:var(--primary);color:#fff;cursor:pointer;line-height:1.2}
.btn:active{transform:translateY(1px)}
.btn.block{display:flex;width:100%}
.btn.ghost{background:#eef2f9;color:#1e293b}
.btn.soft{background:var(--primary-soft);color:var(--primary)}
.btn.ok{background:var(--ok)} .btn.bad{background:var(--bad)} .btn.warn{background:var(--warn)}
.btn.sm{padding:8px 12px;font-size:13px;border-radius:10px}
.btn.xs{padding:6px 10px;font-size:12px;border-radius:9px}
.btn.line{background:#fff;border:1px solid var(--line);color:#334155}
.btn[disabled]{opacity:.5;pointer-events:none}
.btnrow{display:flex;gap:8px;flex-wrap:wrap}
.btnrow .btn{flex:1;min-width:120px}

/* ---------- forms ---------- */
.field{margin-bottom:12px}
.field label{display:block;font-size:12.5px;font-weight:600;color:#475569;margin-bottom:6px}
.input,select.input,textarea.input{width:100%;border:1px solid var(--line);background:#fff;border-radius:12px;padding:12px;font-size:15px;outline:none;transition:border-color .15s, box-shadow .15s}
.input:focus{border-color:var(--primary-2);box-shadow:0 0 0 3px rgba(37,99,235,.12)}
select.input{appearance:none;background-image:url("data:image/svg+xml;utf8,<svg xmlns='http://www.w3.org/2000/svg' width='14' height='14' viewBox='0 0 24 24' fill='none' stroke='%2364748b' stroke-width='3'><path d='M6 9l6 6 6-6'/></svg>");background-repeat:no-repeat;background-position:left 12px center;padding-inline-start:34px}
textarea.input{min-height:70px;resize:vertical}
.grid2{display:grid;grid-template-columns:1fr 1fr;gap:10px}
.form-actions{display:flex;gap:8px;margin-top:6px}
.form-actions .btn{flex:1}

/* ---------- list rows ---------- */
.list{background:#fff;border-radius:var(--radius);box-shadow:var(--shadow);overflow:hidden;border:1px solid rgba(15,23,42,.04)}
.row{display:flex;align-items:center;gap:10px;padding:12px;border-bottom:1px solid var(--line);cursor:pointer;background:#fff}
.row:last-child{border-bottom:0}
.row:active{background:#f8fafc}
.row .av{width:40px;height:40px;border-radius:12px;background:var(--primary-soft);color:var(--primary);display:grid;place-items:center;font-weight:800;font-size:14px;flex:0 0 auto}
.row .grow{flex:1;min-width:0}
.row .t{font-weight:700;font-size:14.5px;white-space:nowrap;overflow:hidden;text-overflow:ellipsis}
.row .s{font-size:12px;color:var(--muted);white-space:nowrap;overflow:hidden;text-overflow:ellipsis}
.row .end{flex:0 0 auto;font-size:12px;color:var(--muted);text-align:left}
.code-pill{display:inline-block;background:#eef2f9;color:#334155;border-radius:8px;padding:2px 7px;font-size:11.5px;font-weight:700;font-variant-numeric:tabular-nums}
.chip{display:inline-flex;align-items:center;gap:4px;border-radius:999px;padding:5px 11px;font-size:12.5px;font-weight:600;background:#eef2f9;color:#475569;border:1px solid transparent;cursor:pointer;white-space:nowrap}
.chip.on{background:var(--primary);color:#fff}
.chips{display:flex;gap:8px;overflow-x:auto;padding:2px 0 6px;scrollbar-width:none}
.chips::-webkit-scrollbar{display:none}
.badge{display:inline-flex;align-items:center;gap:4px;border-radius:999px;padding:3px 9px;font-size:11.5px;font-weight:700}
.badge.ok{background:var(--ok-soft);color:#15803d}
.badge.bad{background:var(--bad-soft);color:#b91c1c}
.badge.warn{background:var(--warn-soft);color:#b45309}
.badge.gray{background:#eef2f9;color:#475569}
.badge.blue{background:var(--primary-soft);color:var(--primary)}

/* ---------- search ---------- */
.search{position:relative;margin-bottom:12px}
.search .input{padding-inline-start:40px;background:#fff}
.search svg{position:absolute;inset-inline-start:12px;top:50%;transform:translateY(-50%);opacity:.5}

/* ---------- bottom nav ---------- */
.bottomnav{position:fixed;bottom:0;left:0;right:0;max-width:520px;margin:0 auto;background:#fff;border-top:1px solid var(--line);display:grid;grid-template-columns:repeat(5,1fr);padding:6px 4px calc(6px + env(safe-area-inset-bottom));z-index:45}
.bottomnav a{display:flex;flex-direction:column;align-items:center;gap:2px;font-size:10.5px;color:var(--muted);font-weight:600;padding:4px 0;border-radius:10px}
.bottomnav a .ic{font-size:18px;line-height:1}
.bottomnav a.on{color:var(--primary)}
.bottomnav a.on .ic{transform:translateY(-1px)}

/* ---------- drawer ---------- */
.drawer-bg{position:fixed;inset:0;background:rgba(15,23,42,.45);z-index:60;opacity:0;pointer-events:none;transition:opacity .18s}
.drawer-bg.open{opacity:1;pointer-events:auto}
.drawer{position:fixed;top:0;bottom:0;inset-inline-start:0;width:280px;background:#fff;z-index:61;transform:translateX(105%);transition:transform .22s ease;overflow-y:auto;padding-bottom:20px}
[dir=rtl] .drawer{transform:translateX(105%)}
.drawer.open{transform:translateX(0)!important}
.drawer .dhead{background:linear-gradient(160deg,#1d4ed8,#1e40af);color:#fff;padding:18px 16px}
.drawer .dhead .cn{font-weight:800;font-size:16px}
.drawer .dhead .un{font-size:12px;opacity:.9}
.drawer .dgroup{padding:10px 10px 2px;font-size:11px;color:var(--muted);font-weight:700}
.drawer a.dlink{display:flex;align-items:center;gap:10px;padding:11px 16px;color:#1e293b;font-size:14px;font-weight:600;border-radius:10px;margin:0 6px}
.drawer a.dlink .ic{width:22px;text-align:center;opacity:.8}
.drawer a.dlink.on{background:var(--primary-soft);color:var(--primary)}
.drawer a.dlink:active{background:#eef2f9}

/* ---------- attendance rows ---------- */
.att-row{display:flex;align-items:center;gap:10px;padding:10px 12px;border-bottom:1px solid var(--line);background:#fff}
.att-row:last-child{border-bottom:0}
.att-row .nm{flex:1;min-width:0}
.att-row .nm .t{font-weight:700;font-size:14px;white-space:nowrap;overflow:hidden;text-overflow:ellipsis}
.att-row .nm .s{font-size:11.5px;color:var(--muted)}
.tgl{display:flex;gap:6px}
.tgl button{border:1px solid var(--line);background:#fff;border-radius:10px;padding:7px 10px;font-size:12px;font-weight:700;color:#64748b;cursor:pointer;min-width:52px}
.tgl button.on.present{background:var(--ok);border-color:var(--ok);color:#fff}
.tgl button.on.absent{background:var(--bad);border-color:var(--bad);color:#fff}
.tgl button.on.late{background:var(--warn);border-color:var(--warn);color:#fff}

/* ---------- scan ---------- */
.scanner{position:relative;border-radius:var(--radius);overflow:hidden;background:#0b1220;aspect-ratio:3/4;max-height:56vh;display:grid;place-items:center}
.scanner video{width:100%;height:100%;object-fit:cover;display:block}
.scanner .frame{position:absolute;inset:16%;border:3px solid rgba(255,255,255,.9);border-radius:18px;box-shadow:0 0 0 2000px rgba(2,6,23,.35);pointer-events:none}
.scanner .idle{color:#cbd5e1;font-size:13px;text-align:center;padding:20px}
.scan-log{max-height:210px;overflow:auto}
.scan-item{display:flex;align-items:center;gap:8px;padding:9px 12px;border-bottom:1px solid var(--line);font-size:13.5px}
.scan-item .t{flex:1;font-weight:700;white-space:nowrap;overflow:hidden;text-overflow:ellipsis}

/* ---------- keypad / login ---------- */
.auth{min-height:100vh;display:flex;flex-direction:column;justify-content:center;padding:24px 18px;background:linear-gradient(170deg,#1d4ed8 0%,#1e40af 42%,#f1f5f9 42.1%,#f1f5f9 100%)}
.auth .logo{width:66px;height:66px;border-radius:20px;background:rgba(255,255,255,.18);border:1px solid rgba(255,255,255,.35);display:grid;place-items:center;color:#fff;font-weight:800;font-size:26px;margin-bottom:14px}
.auth h2{color:#fff;margin:0 0 2px;font-size:22px}
.auth p.h{color:rgba(255,255,255,.85);margin:0 0 26px;font-size:13px}
.auth .card{background:#fff}
.pin-dots{display:flex;gap:10px;justify-content:center;margin:6px 0 18px;direction:ltr}
.pin-dots i{width:14px;height:14px;border-radius:50%;background:#dbe3ee;display:block}
.pin-dots i.f{background:var(--primary)}
.keypad{display:grid;grid-template-columns:repeat(3,1fr);gap:10px;direction:ltr}
.keypad button{border:0;background:#f1f5f9;border-radius:14px;padding:15px 0;font-size:20px;font-weight:700;cursor:pointer;color:#0f172a}
.keypad button:active{background:#e2e8f0}
.keypad button.fn{background:#e8efff;color:var(--primary);font-size:16px}
.user-pick{display:flex;align-items:center;gap:10px;padding:12px;border:1px solid var(--line);border-radius:14px;margin-bottom:10px;cursor:pointer;background:#fff}
.user-pick .av{width:42px;height:42px;border-radius:12px;background:var(--primary-soft);color:var(--primary);display:grid;place-items:center;font-weight:800}
.user-pick .t{font-weight:700}
.user-pick .s{font-size:12px;color:var(--muted)}

/* ---------- cards print ---------- */
.card-preview{display:grid;grid-template-columns:1fr 1fr;gap:8px}
.student-card{border:1px dashed #94a3b8;border-radius:10px;padding:8px;background:#fff;display:flex;gap:8px;align-items:center}
.student-card .qr{width:64px;height:64px;flex:0 0 auto}
.student-card .qr svg{width:100%;height:100%;display:block}
.student-card .info{min-width:0;flex:1}
.student-card .cname{font-size:9px;color:var(--primary);font-weight:800;white-space:nowrap;overflow:hidden;text-overflow:ellipsis}
.student-card .sname{font-size:11.5px;font-weight:800;line-height:1.25;margin:1px 0}
.student-card .scode{font-size:11px;font-weight:800;letter-spacing:.5px;direction:ltr;text-align:right}
.student-card .sgrp{font-size:8.5px;color:var(--muted);white-space:nowrap;overflow:hidden;text-overflow:ellipsis}
#print-area{display:none}
@media print{
  body{background:#fff}
  body>*{display:none!important}
  #print-area{display:block!important}
  .p-sheet{display:grid;grid-template-columns:1fr 1fr;gap:0}
  .p-card{border:1px dashed #9aa8bd;height:52mm;padding:4mm;display:flex;gap:4mm;align-items:center;break-inside:avoid;page-break-inside:avoid}
  .p-card .qr{width:26mm;height:26mm;flex:0 0 auto}
  .p-card .qr svg{width:100%;height:100%;display:block}
  .p-card .info{flex:1;min-width:0}
  .p-card .cname{font-size:8pt;color:#1d4ed8;font-weight:800}
  .p-card .sname{font-size:12pt;font-weight:800;margin:1mm 0;line-height:1.2}
  .p-card .scode{font-size:12pt;font-weight:800;letter-spacing:1px;direction:ltr;text-align:right}
  .p-card .sgrp{font-size:7.5pt;color:#475569}
  @page{size:A4;margin:8mm}
}

/* ---------- misc ---------- */
.toast{position:fixed;bottom:96px;left:50%;transform:translateX(-50%) translateY(20px);background:#0f172a;color:#fff;padding:11px 18px;border-radius:12px;font-size:13.5px;font-weight:600;opacity:0;pointer-events:none;transition:.22s;z-index:90;max-width:88%;text-align:center}
.toast.show{opacity:1;transform:translateX(-50%) translateY(0)}
.toast.ok{background:#15803d}
.toast.bad{background:#b91c1c}
.empty{text-align:center;color:var(--muted);padding:26px 14px;font-size:13px}
.empty .big{font-size:30px;display:block;margin-bottom:6px;opacity:.5}
.kv{display:flex;justify-content:space-between;gap:10px;padding:9px 0;border-bottom:1px dashed var(--line);font-size:13.5px}
.kv:last-child{border-bottom:0}
.kv .k{color:var(--muted)}
.kv .v{font-weight:700;text-align:left}
.avatar-lg{width:56px;height:56px;border-radius:16px;background:var(--primary-soft);color:var(--primary);display:grid;place-items:center;font-weight:800;font-size:20px;flex:0 0 auto}
.profile-head{display:flex;gap:12px;align-items:center}
.profile-head .t{font-size:17px;font-weight:800}
.profile-head .s{font-size:12.5px;color:var(--muted)}
.quick{display:grid;grid-template-columns:repeat(4,1fr);gap:8px}
.quick button{border:0;background:#fff;border-radius:14px;padding:10px 4px;box-shadow:var(--shadow);display:flex;flex-direction:column;align-items:center;gap:4px;font-size:11px;font-weight:700;color:#334155;cursor:pointer}
.quick button .ic{font-size:18px}
.mono{direction:ltr;font-variant-numeric:tabular-nums}
.hidden{display:none!important}
.divider{height:1px;background:var(--line);margin:12px 0}
.footer-note{text-align:center;color:#94a3b8;font-size:11.5px;padding:14px 0 6px}

/* ---------- svg icons ---------- */
svg.i{width:18px;height:18px;display:inline-block;vertical-align:-4px;flex:0 0 auto}
.btn svg.i{width:17px;height:17px;vertical-align:-3px}
.btn.xs svg.i,.btn.sm svg.i{width:15px;height:15px}
.bottomnav a .ic,.quick button .ic,.stat .ic,.drawer a.dlink .ic{display:inline-flex;align-items:center;justify-content:center}
.bottomnav a .ic svg{width:23px;height:23px}
.quick button .ic svg{width:22px;height:22px}
.stat .ic svg{width:18px;height:18px}
.drawer a.dlink .ic svg{width:19px;height:19px}
.appbar .iconbtn svg{width:20px;height:20px;vertical-align:0}
.chip svg.i{width:14px;height:14px;vertical-align:-2px}
.badge svg.i{width:13px;height:13px;vertical-align:-2px}
.scan-item svg.i{width:17px;height:17px}
.btn{white-space:nowrap}
</style>
</head>
<body>
<div id="app"></div>
<div id="toast" class="toast"></div>
<div id="print-area"></div>
<script src="https://cdn.jsdelivr.net/npm/jsqr@1.4.0/dist/jsQR.js" defer></script>
<script>//---------------------------------------------------------------------
//
// QR Code Generator for JavaScript
//
// Copyright (c) 2009 Kazuhiko Arase
//
// URL: http://www.d-project.com/
//
// Licensed under the MIT license:
//  http://www.opensource.org/licenses/mit-license.php
//
// The word 'QR Code' is registered trademark of
// DENSO WAVE INCORPORATED
//  http://www.denso-wave.com/qrcode/faqpatent-e.html
//
//---------------------------------------------------------------------

var qrcode = function() {

  //---------------------------------------------------------------------
  // qrcode
  //---------------------------------------------------------------------

  /**
   * qrcode
   * @param typeNumber 1 to 40
   * @param errorCorrectionLevel 'L','M','Q','H'
   */
  var qrcode = function(typeNumber, errorCorrectionLevel) {

    var PAD0 = 0xEC;
    var PAD1 = 0x11;

    var _typeNumber = typeNumber;
    var _errorCorrectionLevel = QRErrorCorrectionLevel[errorCorrectionLevel];
    var _modules = null;
    var _moduleCount = 0;
    var _dataCache = null;
    var _dataList = [];

    var _this = {};

    var makeImpl = function(test, maskPattern) {

      _moduleCount = _typeNumber * 4 + 17;
      _modules = function(moduleCount) {
        var modules = new Array(moduleCount);
        for (var row = 0; row < moduleCount; row += 1) {
          modules[row] = new Array(moduleCount);
          for (var col = 0; col < moduleCount; col += 1) {
            modules[row][col] = null;
          }
        }
        return modules;
      }(_moduleCount);

      setupPositionProbePattern(0, 0);
      setupPositionProbePattern(_moduleCount - 7, 0);
      setupPositionProbePattern(0, _moduleCount - 7);
      setupPositionAdjustPattern();
      setupTimingPattern();
      setupTypeInfo(test, maskPattern);

      if (_typeNumber >= 7) {
        setupTypeNumber(test);
      }

      if (_dataCache == null) {
        _dataCache = createData(_typeNumber, _errorCorrectionLevel, _dataList);
      }

      mapData(_dataCache, maskPattern);
    };

    var setupPositionProbePattern = function(row, col) {

      for (var r = -1; r <= 7; r += 1) {

        if (row + r <= -1 || _moduleCount <= row + r) continue;

        for (var c = -1; c <= 7; c += 1) {

          if (col + c <= -1 || _moduleCount <= col + c) continue;

          if ( (0 <= r && r <= 6 && (c == 0 || c == 6) )
              || (0 <= c && c <= 6 && (r == 0 || r == 6) )
              || (2 <= r && r <= 4 && 2 <= c && c <= 4) ) {
            _modules[row + r][col + c] = true;
          } else {
            _modules[row + r][col + c] = false;
          }
        }
      }
    };

    var getBestMaskPattern = function() {

      var minLostPoint = 0;
      var pattern = 0;

      for (var i = 0; i < 8; i += 1) {

        makeImpl(true, i);

        var lostPoint = QRUtil.getLostPoint(_this);

        if (i == 0 || minLostPoint > lostPoint) {
          minLostPoint = lostPoint;
          pattern = i;
        }
      }

      return pattern;
    };

    var setupTimingPattern = function() {

      for (var r = 8; r < _moduleCount - 8; r += 1) {
        if (_modules[r][6] != null) {
          continue;
        }
        _modules[r][6] = (r % 2 == 0);
      }

      for (var c = 8; c < _moduleCount - 8; c += 1) {
        if (_modules[6][c] != null) {
          continue;
        }
        _modules[6][c] = (c % 2 == 0);
      }
    };

    var setupPositionAdjustPattern = function() {

      var pos = QRUtil.getPatternPosition(_typeNumber);

      for (var i = 0; i < pos.length; i += 1) {

        for (var j = 0; j < pos.length; j += 1) {

          var row = pos[i];
          var col = pos[j];

          if (_modules[row][col] != null) {
            continue;
          }

          for (var r = -2; r <= 2; r += 1) {

            for (var c = -2; c <= 2; c += 1) {

              if (r == -2 || r == 2 || c == -2 || c == 2
                  || (r == 0 && c == 0) ) {
                _modules[row + r][col + c] = true;
              } else {
                _modules[row + r][col + c] = false;
              }
            }
          }
        }
      }
    };

    var setupTypeNumber = function(test) {

      var bits = QRUtil.getBCHTypeNumber(_typeNumber);

      for (var i = 0; i < 18; i += 1) {
        var mod = (!test && ( (bits >> i) & 1) == 1);
        _modules[Math.floor(i / 3)][i % 3 + _moduleCount - 8 - 3] = mod;
      }

      for (var i = 0; i < 18; i += 1) {
        var mod = (!test && ( (bits >> i) & 1) == 1);
        _modules[i % 3 + _moduleCount - 8 - 3][Math.floor(i / 3)] = mod;
      }
    };

    var setupTypeInfo = function(test, maskPattern) {

      var data = (_errorCorrectionLevel << 3) | maskPattern;
      var bits = QRUtil.getBCHTypeInfo(data);

      // vertical
      for (var i = 0; i < 15; i += 1) {

        var mod = (!test && ( (bits >> i) & 1) == 1);

        if (i < 6) {
          _modules[i][8] = mod;
        } else if (i < 8) {
          _modules[i + 1][8] = mod;
        } else {
          _modules[_moduleCount - 15 + i][8] = mod;
        }
      }

      // horizontal
      for (var i = 0; i < 15; i += 1) {

        var mod = (!test && ( (bits >> i) & 1) == 1);

        if (i < 8) {
          _modules[8][_moduleCount - i - 1] = mod;
        } else if (i < 9) {
          _modules[8][15 - i - 1 + 1] = mod;
        } else {
          _modules[8][15 - i - 1] = mod;
        }
      }

      // fixed module
      _modules[_moduleCount - 8][8] = (!test);
    };

    var mapData = function(data, maskPattern) {

      var inc = -1;
      var row = _moduleCount - 1;
      var bitIndex = 7;
      var byteIndex = 0;
      var maskFunc = QRUtil.getMaskFunction(maskPattern);

      for (var col = _moduleCount - 1; col > 0; col -= 2) {

        if (col == 6) col -= 1;

        while (true) {

          for (var c = 0; c < 2; c += 1) {

            if (_modules[row][col - c] == null) {

              var dark = false;

              if (byteIndex < data.length) {
                dark = ( ( (data[byteIndex] >>> bitIndex) & 1) == 1);
              }

              var mask = maskFunc(row, col - c);

              if (mask) {
                dark = !dark;
              }

              _modules[row][col - c] = dark;
              bitIndex -= 1;

              if (bitIndex == -1) {
                byteIndex += 1;
                bitIndex = 7;
              }
            }
          }

          row += inc;

          if (row < 0 || _moduleCount <= row) {
            row -= inc;
            inc = -inc;
            break;
          }
        }
      }
    };

    var createBytes = function(buffer, rsBlocks) {

      var offset = 0;

      var maxDcCount = 0;
      var maxEcCount = 0;

      var dcdata = new Array(rsBlocks.length);
      var ecdata = new Array(rsBlocks.length);

      for (var r = 0; r < rsBlocks.length; r += 1) {

        var dcCount = rsBlocks[r].dataCount;
        var ecCount = rsBlocks[r].totalCount - dcCount;

        maxDcCount = Math.max(maxDcCount, dcCount);
        maxEcCount = Math.max(maxEcCount, ecCount);

        dcdata[r] = new Array(dcCount);

        for (var i = 0; i < dcdata[r].length; i += 1) {
          dcdata[r][i] = 0xff & buffer.getBuffer()[i + offset];
        }
        offset += dcCount;

        var rsPoly = QRUtil.getErrorCorrectPolynomial(ecCount);
        var rawPoly = qrPolynomial(dcdata[r], rsPoly.getLength() - 1);

        var modPoly = rawPoly.mod(rsPoly);
        ecdata[r] = new Array(rsPoly.getLength() - 1);
        for (var i = 0; i < ecdata[r].length; i += 1) {
          var modIndex = i + modPoly.getLength() - ecdata[r].length;
          ecdata[r][i] = (modIndex >= 0)? modPoly.getAt(modIndex) : 0;
        }
      }

      var totalCodeCount = 0;
      for (var i = 0; i < rsBlocks.length; i += 1) {
        totalCodeCount += rsBlocks[i].totalCount;
      }

      var data = new Array(totalCodeCount);
      var index = 0;

      for (var i = 0; i < maxDcCount; i += 1) {
        for (var r = 0; r < rsBlocks.length; r += 1) {
          if (i < dcdata[r].length) {
            data[index] = dcdata[r][i];
            index += 1;
          }
        }
      }

      for (var i = 0; i < maxEcCount; i += 1) {
        for (var r = 0; r < rsBlocks.length; r += 1) {
          if (i < ecdata[r].length) {
            data[index] = ecdata[r][i];
            index += 1;
          }
        }
      }

      return data;
    };

    var createData = function(typeNumber, errorCorrectionLevel, dataList) {

      var rsBlocks = QRRSBlock.getRSBlocks(typeNumber, errorCorrectionLevel);

      var buffer = qrBitBuffer();

      for (var i = 0; i < dataList.length; i += 1) {
        var data = dataList[i];
        buffer.put(data.getMode(), 4);
        buffer.put(data.getLength(), QRUtil.getLengthInBits(data.getMode(), typeNumber) );
        data.write(buffer);
      }

      // calc num max data.
      var totalDataCount = 0;
      for (var i = 0; i < rsBlocks.length; i += 1) {
        totalDataCount += rsBlocks[i].dataCount;
      }

      if (buffer.getLengthInBits() > totalDataCount * 8) {
        throw 'code length overflow. ('
          + buffer.getLengthInBits()
          + '>'
          + totalDataCount * 8
          + ')';
      }

      // end code
      if (buffer.getLengthInBits() + 4 <= totalDataCount * 8) {
        buffer.put(0, 4);
      }

      // padding
      while (buffer.getLengthInBits() % 8 != 0) {
        buffer.putBit(false);
      }

      // padding
      while (true) {

        if (buffer.getLengthInBits() >= totalDataCount * 8) {
          break;
        }
        buffer.put(PAD0, 8);

        if (buffer.getLengthInBits() >= totalDataCount * 8) {
          break;
        }
        buffer.put(PAD1, 8);
      }

      return createBytes(buffer, rsBlocks);
    };

    _this.addData = function(data, mode) {

      mode = mode || 'Byte';

      var newData = null;

      switch(mode) {
      case 'Numeric' :
        newData = qrNumber(data);
        break;
      case 'Alphanumeric' :
        newData = qrAlphaNum(data);
        break;
      case 'Byte' :
        newData = qr8BitByte(data);
        break;
      case 'Kanji' :
        newData = qrKanji(data);
        break;
      default :
        throw 'mode:' + mode;
      }

      _dataList.push(newData);
      _dataCache = null;
    };

    _this.isDark = function(row, col) {
      if (row < 0 || _moduleCount <= row || col < 0 || _moduleCount <= col) {
        throw row + ',' + col;
      }
      return _modules[row][col];
    };

    _this.getModuleCount = function() {
      return _moduleCount;
    };

    _this.make = function() {
      if (_typeNumber < 1) {
        var typeNumber = 1;

        for (; typeNumber < 40; typeNumber++) {
          var rsBlocks = QRRSBlock.getRSBlocks(typeNumber, _errorCorrectionLevel);
          var buffer = qrBitBuffer();

          for (var i = 0; i < _dataList.length; i++) {
            var data = _dataList[i];
            buffer.put(data.getMode(), 4);
            buffer.put(data.getLength(), QRUtil.getLengthInBits(data.getMode(), typeNumber) );
            data.write(buffer);
          }

          var totalDataCount = 0;
          for (var i = 0; i < rsBlocks.length; i++) {
            totalDataCount += rsBlocks[i].dataCount;
          }

          if (buffer.getLengthInBits() <= totalDataCount * 8) {
            break;
          }
        }

        _typeNumber = typeNumber;
      }

      makeImpl(false, getBestMaskPattern() );
    };

    _this.createTableTag = function(cellSize, margin) {

      cellSize = cellSize || 2;
      margin = (typeof margin == 'undefined')? cellSize * 4 : margin;

      var qrHtml = '';

      qrHtml += '<table style="';
      qrHtml += ' border-width: 0px; border-style: none;';
      qrHtml += ' border-collapse: collapse;';
      qrHtml += ' padding: 0px; margin: ' + margin + 'px;';
      qrHtml += '">';
      qrHtml += '<tbody>';

      for (var r = 0; r < _this.getModuleCount(); r += 1) {

        qrHtml += '<tr>';

        for (var c = 0; c < _this.getModuleCount(); c += 1) {
          qrHtml += '<td style="';
          qrHtml += ' border-width: 0px; border-style: none;';
          qrHtml += ' border-collapse: collapse;';
          qrHtml += ' padding: 0px; margin: 0px;';
          qrHtml += ' width: ' + cellSize + 'px;';
          qrHtml += ' height: ' + cellSize + 'px;';
          qrHtml += ' background-color: ';
          qrHtml += _this.isDark(r, c)? '#000000' : '#ffffff';
          qrHtml += ';';
          qrHtml += '"/>';
        }

        qrHtml += '</tr>';
      }

      qrHtml += '</tbody>';
      qrHtml += '</table>';

      return qrHtml;
    };

    _this.createSvgTag = function(cellSize, margin, alt, title) {

      var opts = {};
      if (typeof arguments[0] == 'object') {
        // Called by options.
        opts = arguments[0];
        // overwrite cellSize and margin.
        cellSize = opts.cellSize;
        margin = opts.margin;
        alt = opts.alt;
        title = opts.title;
      }

      cellSize = cellSize || 2;
      margin = (typeof margin == 'undefined')? cellSize * 4 : margin;

      // Compose alt property surrogate
      alt = (typeof alt === 'string') ? {text: alt} : alt || {};
      alt.text = alt.text || null;
      alt.id = (alt.text) ? alt.id || 'qrcode-description' : null;

      // Compose title property surrogate
      title = (typeof title === 'string') ? {text: title} : title || {};
      title.text = title.text || null;
      title.id = (title.text) ? title.id || 'qrcode-title' : null;

      var size = _this.getModuleCount() * cellSize + margin * 2;
      var c, mc, r, mr, qrSvg='', rect;

      rect = 'l' + cellSize + ',0 0,' + cellSize +
        ' -' + cellSize + ',0 0,-' + cellSize + 'z ';

      qrSvg += '<svg version="1.1" xmlns="http://www.w3.org/2000/svg"';
      qrSvg += !opts.scalable ? ' width="' + size + 'px" height="' + size + 'px"' : '';
      qrSvg += ' viewBox="0 0 ' + size + ' ' + size + '" ';
      qrSvg += ' preserveAspectRatio="xMinYMin meet"';
      qrSvg += (title.text || alt.text) ? ' role="img" aria-labelledby="' +
          escapeXml([title.id, alt.id].join(' ').trim() ) + '"' : '';
      qrSvg += '>';
      qrSvg += (title.text) ? '<title id="' + escapeXml(title.id) + '">' +
          escapeXml(title.text) + '</title>' : '';
      qrSvg += (alt.text) ? '<description id="' + escapeXml(alt.id) + '">' +
          escapeXml(alt.text) + '</description>' : '';
      qrSvg += '<rect width="100%" height="100%" fill="white" cx="0" cy="0"/>';
      qrSvg += '<path d="';

      for (r = 0; r < _this.getModuleCount(); r += 1) {
        mr = r * cellSize + margin;
        for (c = 0; c < _this.getModuleCount(); c += 1) {
          if (_this.isDark(r, c) ) {
            mc = c*cellSize+margin;
            qrSvg += 'M' + mc + ',' + mr + rect;
          }
        }
      }

      qrSvg += '" stroke="transparent" fill="black"/>';
      qrSvg += '</svg>';

      return qrSvg;
    };

    _this.createDataURL = function(cellSize, margin) {

      cellSize = cellSize || 2;
      margin = (typeof margin == 'undefined')? cellSize * 4 : margin;

      var size = _this.getModuleCount() * cellSize + margin * 2;
      var min = margin;
      var max = size - margin;

      return createDataURL(size, size, function(x, y) {
        if (min <= x && x < max && min <= y && y < max) {
          var c = Math.floor( (x - min) / cellSize);
          var r = Math.floor( (y - min) / cellSize);
          return _this.isDark(r, c)? 0 : 1;
        } else {
          return 1;
        }
      } );
    };

    _this.createImgTag = function(cellSize, margin, alt) {

      cellSize = cellSize || 2;
      margin = (typeof margin == 'undefined')? cellSize * 4 : margin;

      var size = _this.getModuleCount() * cellSize + margin * 2;

      var img = '';
      img += '<img';
      img += '\u0020src="';
      img += _this.createDataURL(cellSize, margin);
      img += '"';
      img += '\u0020width="';
      img += size;
      img += '"';
      img += '\u0020height="';
      img += size;
      img += '"';
      if (alt) {
        img += '\u0020alt="';
        img += escapeXml(alt);
        img += '"';
      }
      img += '/>';

      return img;
    };

    var escapeXml = function(s) {
      var escaped = '';
      for (var i = 0; i < s.length; i += 1) {
        var c = s.charAt(i);
        switch(c) {
        case '<': escaped += '&lt;'; break;
        case '>': escaped += '&gt;'; break;
        case '&': escaped += '&amp;'; break;
        case '"': escaped += '&quot;'; break;
        default : escaped += c; break;
        }
      }
      return escaped;
    };

    var _createHalfASCII = function(margin) {
      var cellSize = 1;
      margin = (typeof margin == 'undefined')? cellSize * 2 : margin;

      var size = _this.getModuleCount() * cellSize + margin * 2;
      var min = margin;
      var max = size - margin;

      var y, x, r1, r2, p;

      var blocks = {
        '██': '█',
        '█ ': '▀',
        ' █': '▄',
        '  ': ' '
      };

      var blocksLastLineNoMargin = {
        '██': '▀',
        '█ ': '▀',
        ' █': ' ',
        '  ': ' '
      };

      var ascii = '';
      for (y = 0; y < size; y += 2) {
        r1 = Math.floor((y - min) / cellSize);
        r2 = Math.floor((y + 1 - min) / cellSize);
        for (x = 0; x < size; x += 1) {
          p = '█';

          if (min <= x && x < max && min <= y && y < max && _this.isDark(r1, Math.floor((x - min) / cellSize))) {
            p = ' ';
          }

          if (min <= x && x < max && min <= y+1 && y+1 < max && _this.isDark(r2, Math.floor((x - min) / cellSize))) {
            p += ' ';
          }
          else {
            p += '█';
          }

          // Output 2 characters per pixel, to create full square. 1 character per pixels gives only half width of square.
          ascii += (margin < 1 && y+1 >= max) ? blocksLastLineNoMargin[p] : blocks[p];
        }

        ascii += '\n';
      }

      if (size % 2 && margin > 0) {
        return ascii.substring(0, ascii.length - size - 1) + Array(size+1).join('▀');
      }

      return ascii.substring(0, ascii.length-1);
    };

    _this.createASCII = function(cellSize, margin) {
      cellSize = cellSize || 1;

      if (cellSize < 2) {
        return _createHalfASCII(margin);
      }

      cellSize -= 1;
      margin = (typeof margin == 'undefined')? cellSize * 2 : margin;

      var size = _this.getModuleCount() * cellSize + margin * 2;
      var min = margin;
      var max = size - margin;

      var y, x, r, p;

      var white = Array(cellSize+1).join('██');
      var black = Array(cellSize+1).join('  ');

      var ascii = '';
      var line = '';
      for (y = 0; y < size; y += 1) {
        r = Math.floor( (y - min) / cellSize);
        line = '';
        for (x = 0; x < size; x += 1) {
          p = 1;

          if (min <= x && x < max && min <= y && y < max && _this.isDark(r, Math.floor((x - min) / cellSize))) {
            p = 0;
          }

          // Output 2 characters per pixel, to create full square. 1 character per pixels gives only half width of square.
          line += p ? white : black;
        }

        for (r = 0; r < cellSize; r += 1) {
          ascii += line + '\n';
        }
      }

      return ascii.substring(0, ascii.length-1);
    };

    _this.renderTo2dContext = function(context, cellSize) {
      cellSize = cellSize || 2;
      var length = _this.getModuleCount();
      for (var row = 0; row < length; row++) {
        for (var col = 0; col < length; col++) {
          context.fillStyle = _this.isDark(row, col) ? 'black' : 'white';
          context.fillRect(row * cellSize, col * cellSize, cellSize, cellSize);
        }
      }
    }

    return _this;
  };

  //---------------------------------------------------------------------
  // qrcode.stringToBytes
  //---------------------------------------------------------------------

  qrcode.stringToBytesFuncs = {
    'default' : function(s) {
      var bytes = [];
      for (var i = 0; i < s.length; i += 1) {
        var c = s.charCodeAt(i);
        bytes.push(c & 0xff);
      }
      return bytes;
    }
  };

  qrcode.stringToBytes = qrcode.stringToBytesFuncs['default'];

  //---------------------------------------------------------------------
  // qrcode.createStringToBytes
  //---------------------------------------------------------------------

  /**
   * @param unicodeData base64 string of byte array.
   * [16bit Unicode],[16bit Bytes], ...
   * @param numChars
   */
  qrcode.createStringToBytes = function(unicodeData, numChars) {

    // create conversion map.

    var unicodeMap = function() {

      var bin = base64DecodeInputStream(unicodeData);
      var read = function() {
        var b = bin.read();
        if (b == -1) throw 'eof';
        return b;
      };

      var count = 0;
      var unicodeMap = {};
      while (true) {
        var b0 = bin.read();
        if (b0 == -1) break;
        var b1 = read();
        var b2 = read();
        var b3 = read();
        var k = String.fromCharCode( (b0 << 8) | b1);
        var v = (b2 << 8) | b3;
        unicodeMap[k] = v;
        count += 1;
      }
      if (count != numChars) {
        throw count + ' != ' + numChars;
      }

      return unicodeMap;
    }();

    var unknownChar = '?'.charCodeAt(0);

    return function(s) {
      var bytes = [];
      for (var i = 0; i < s.length; i += 1) {
        var c = s.charCodeAt(i);
        if (c < 128) {
          bytes.push(c);
        } else {
          var b = unicodeMap[s.charAt(i)];
          if (typeof b == 'number') {
            if ( (b & 0xff) == b) {
              // 1byte
              bytes.push(b);
            } else {
              // 2bytes
              bytes.push(b >>> 8);
              bytes.push(b & 0xff);
            }
          } else {
            bytes.push(unknownChar);
          }
        }
      }
      return bytes;
    };
  };

  //---------------------------------------------------------------------
  // QRMode
  //---------------------------------------------------------------------

  var QRMode = {
    MODE_NUMBER :    1 << 0,
    MODE_ALPHA_NUM : 1 << 1,
    MODE_8BIT_BYTE : 1 << 2,
    MODE_KANJI :     1 << 3
  };

  //---------------------------------------------------------------------
  // QRErrorCorrectionLevel
  //---------------------------------------------------------------------

  var QRErrorCorrectionLevel = {
    L : 1,
    M : 0,
    Q : 3,
    H : 2
  };

  //---------------------------------------------------------------------
  // QRMaskPattern
  //---------------------------------------------------------------------

  var QRMaskPattern = {
    PATTERN000 : 0,
    PATTERN001 : 1,
    PATTERN010 : 2,
    PATTERN011 : 3,
    PATTERN100 : 4,
    PATTERN101 : 5,
    PATTERN110 : 6,
    PATTERN111 : 7
  };

  //---------------------------------------------------------------------
  // QRUtil
  //---------------------------------------------------------------------

  var QRUtil = function() {

    var PATTERN_POSITION_TABLE = [
      [],
      [6, 18],
      [6, 22],
      [6, 26],
      [6, 30],
      [6, 34],
      [6, 22, 38],
      [6, 24, 42],
      [6, 26, 46],
      [6, 28, 50],
      [6, 30, 54],
      [6, 32, 58],
      [6, 34, 62],
      [6, 26, 46, 66],
      [6, 26, 48, 70],
      [6, 26, 50, 74],
      [6, 30, 54, 78],
      [6, 30, 56, 82],
      [6, 30, 58, 86],
      [6, 34, 62, 90],
      [6, 28, 50, 72, 94],
      [6, 26, 50, 74, 98],
      [6, 30, 54, 78, 102],
      [6, 28, 54, 80, 106],
      [6, 32, 58, 84, 110],
      [6, 30, 58, 86, 114],
      [6, 34, 62, 90, 118],
      [6, 26, 50, 74, 98, 122],
      [6, 30, 54, 78, 102, 126],
      [6, 26, 52, 78, 104, 130],
      [6, 30, 56, 82, 108, 134],
      [6, 34, 60, 86, 112, 138],
      [6, 30, 58, 86, 114, 142],
      [6, 34, 62, 90, 118, 146],
      [6, 30, 54, 78, 102, 126, 150],
      [6, 24, 50, 76, 102, 128, 154],
      [6, 28, 54, 80, 106, 132, 158],
      [6, 32, 58, 84, 110, 136, 162],
      [6, 26, 54, 82, 110, 138, 166],
      [6, 30, 58, 86, 114, 142, 170]
    ];
    var G15 = (1 << 10) | (1 << 8) | (1 << 5) | (1 << 4) | (1 << 2) | (1 << 1) | (1 << 0);
    var G18 = (1 << 12) | (1 << 11) | (1 << 10) | (1 << 9) | (1 << 8) | (1 << 5) | (1 << 2) | (1 << 0);
    var G15_MASK = (1 << 14) | (1 << 12) | (1 << 10) | (1 << 4) | (1 << 1);

    var _this = {};

    var getBCHDigit = function(data) {
      var digit = 0;
      while (data != 0) {
        digit += 1;
        data >>>= 1;
      }
      return digit;
    };

    _this.getBCHTypeInfo = function(data) {
      var d = data << 10;
      while (getBCHDigit(d) - getBCHDigit(G15) >= 0) {
        d ^= (G15 << (getBCHDigit(d) - getBCHDigit(G15) ) );
      }
      return ( (data << 10) | d) ^ G15_MASK;
    };

    _this.getBCHTypeNumber = function(data) {
      var d = data << 12;
      while (getBCHDigit(d) - getBCHDigit(G18) >= 0) {
        d ^= (G18 << (getBCHDigit(d) - getBCHDigit(G18) ) );
      }
      return (data << 12) | d;
    };

    _this.getPatternPosition = function(typeNumber) {
      return PATTERN_POSITION_TABLE[typeNumber - 1];
    };

    _this.getMaskFunction = function(maskPattern) {

      switch (maskPattern) {

      case QRMaskPattern.PATTERN000 :
        return function(i, j) { return (i + j) % 2 == 0; };
      case QRMaskPattern.PATTERN001 :
        return function(i, j) { return i % 2 == 0; };
      case QRMaskPattern.PATTERN010 :
        return function(i, j) { return j % 3 == 0; };
      case QRMaskPattern.PATTERN011 :
        return function(i, j) { return (i + j) % 3 == 0; };
      case QRMaskPattern.PATTERN100 :
        return function(i, j) { return (Math.floor(i / 2) + Math.floor(j / 3) ) % 2 == 0; };
      case QRMaskPattern.PATTERN101 :
        return function(i, j) { return (i * j) % 2 + (i * j) % 3 == 0; };
      case QRMaskPattern.PATTERN110 :
        return function(i, j) { return ( (i * j) % 2 + (i * j) % 3) % 2 == 0; };
      case QRMaskPattern.PATTERN111 :
        return function(i, j) { return ( (i * j) % 3 + (i + j) % 2) % 2 == 0; };

      default :
        throw 'bad maskPattern:' + maskPattern;
      }
    };

    _this.getErrorCorrectPolynomial = function(errorCorrectLength) {
      var a = qrPolynomial([1], 0);
      for (var i = 0; i < errorCorrectLength; i += 1) {
        a = a.multiply(qrPolynomial([1, QRMath.gexp(i)], 0) );
      }
      return a;
    };

    _this.getLengthInBits = function(mode, type) {

      if (1 <= type && type < 10) {

        // 1 - 9

        switch(mode) {
        case QRMode.MODE_NUMBER    : return 10;
        case QRMode.MODE_ALPHA_NUM : return 9;
        case QRMode.MODE_8BIT_BYTE : return 8;
        case QRMode.MODE_KANJI     : return 8;
        default :
          throw 'mode:' + mode;
        }

      } else if (type < 27) {

        // 10 - 26

        switch(mode) {
        case QRMode.MODE_NUMBER    : return 12;
        case QRMode.MODE_ALPHA_NUM : return 11;
        case QRMode.MODE_8BIT_BYTE : return 16;
        case QRMode.MODE_KANJI     : return 10;
        default :
          throw 'mode:' + mode;
        }

      } else if (type < 41) {

        // 27 - 40

        switch(mode) {
        case QRMode.MODE_NUMBER    : return 14;
        case QRMode.MODE_ALPHA_NUM : return 13;
        case QRMode.MODE_8BIT_BYTE : return 16;
        case QRMode.MODE_KANJI     : return 12;
        default :
          throw 'mode:' + mode;
        }

      } else {
        throw 'type:' + type;
      }
    };

    _this.getLostPoint = function(qrcode) {

      var moduleCount = qrcode.getModuleCount();

      var lostPoint = 0;

      // LEVEL1

      for (var row = 0; row < moduleCount; row += 1) {
        for (var col = 0; col < moduleCount; col += 1) {

          var sameCount = 0;
          var dark = qrcode.isDark(row, col);

          for (var r = -1; r <= 1; r += 1) {

            if (row + r < 0 || moduleCount <= row + r) {
              continue;
            }

            for (var c = -1; c <= 1; c += 1) {

              if (col + c < 0 || moduleCount <= col + c) {
                continue;
              }

              if (r == 0 && c == 0) {
                continue;
              }

              if (dark == qrcode.isDark(row + r, col + c) ) {
                sameCount += 1;
              }
            }
          }

          if (sameCount > 5) {
            lostPoint += (3 + sameCount - 5);
          }
        }
      };

      // LEVEL2

      for (var row = 0; row < moduleCount - 1; row += 1) {
        for (var col = 0; col < moduleCount - 1; col += 1) {
          var count = 0;
          if (qrcode.isDark(row, col) ) count += 1;
          if (qrcode.isDark(row + 1, col) ) count += 1;
          if (qrcode.isDark(row, col + 1) ) count += 1;
          if (qrcode.isDark(row + 1, col + 1) ) count += 1;
          if (count == 0 || count == 4) {
            lostPoint += 3;
          }
        }
      }

      // LEVEL3

      for (var row = 0; row < moduleCount; row += 1) {
        for (var col = 0; col < moduleCount - 6; col += 1) {
          if (qrcode.isDark(row, col)
              && !qrcode.isDark(row, col + 1)
              &&  qrcode.isDark(row, col + 2)
              &&  qrcode.isDark(row, col + 3)
              &&  qrcode.isDark(row, col + 4)
              && !qrcode.isDark(row, col + 5)
              &&  qrcode.isDark(row, col + 6) ) {
            lostPoint += 40;
          }
        }
      }

      for (var col = 0; col < moduleCount; col += 1) {
        for (var row = 0; row < moduleCount - 6; row += 1) {
          if (qrcode.isDark(row, col)
              && !qrcode.isDark(row + 1, col)
              &&  qrcode.isDark(row + 2, col)
              &&  qrcode.isDark(row + 3, col)
              &&  qrcode.isDark(row + 4, col)
              && !qrcode.isDark(row + 5, col)
              &&  qrcode.isDark(row + 6, col) ) {
            lostPoint += 40;
          }
        }
      }

      // LEVEL4

      var darkCount = 0;

      for (var col = 0; col < moduleCount; col += 1) {
        for (var row = 0; row < moduleCount; row += 1) {
          if (qrcode.isDark(row, col) ) {
            darkCount += 1;
          }
        }
      }

      var ratio = Math.abs(100 * darkCount / moduleCount / moduleCount - 50) / 5;
      lostPoint += ratio * 10;

      return lostPoint;
    };

    return _this;
  }();

  //---------------------------------------------------------------------
  // QRMath
  //---------------------------------------------------------------------

  var QRMath = function() {

    var EXP_TABLE = new Array(256);
    var LOG_TABLE = new Array(256);

    // initialize tables
    for (var i = 0; i < 8; i += 1) {
      EXP_TABLE[i] = 1 << i;
    }
    for (var i = 8; i < 256; i += 1) {
      EXP_TABLE[i] = EXP_TABLE[i - 4]
        ^ EXP_TABLE[i - 5]
        ^ EXP_TABLE[i - 6]
        ^ EXP_TABLE[i - 8];
    }
    for (var i = 0; i < 255; i += 1) {
      LOG_TABLE[EXP_TABLE[i] ] = i;
    }

    var _this = {};

    _this.glog = function(n) {

      if (n < 1) {
        throw 'glog(' + n + ')';
      }

      return LOG_TABLE[n];
    };

    _this.gexp = function(n) {

      while (n < 0) {
        n += 255;
      }

      while (n >= 256) {
        n -= 255;
      }

      return EXP_TABLE[n];
    };

    return _this;
  }();

  //---------------------------------------------------------------------
  // qrPolynomial
  //---------------------------------------------------------------------

  function qrPolynomial(num, shift) {

    if (typeof num.length == 'undefined') {
      throw num.length + '/' + shift;
    }

    var _num = function() {
      var offset = 0;
      while (offset < num.length && num[offset] == 0) {
        offset += 1;
      }
      var _num = new Array(num.length - offset + shift);
      for (var i = 0; i < num.length - offset; i += 1) {
        _num[i] = num[i + offset];
      }
      return _num;
    }();

    var _this = {};

    _this.getAt = function(index) {
      return _num[index];
    };

    _this.getLength = function() {
      return _num.length;
    };

    _this.multiply = function(e) {

      var num = new Array(_this.getLength() + e.getLength() - 1);

      for (var i = 0; i < _this.getLength(); i += 1) {
        for (var j = 0; j < e.getLength(); j += 1) {
          num[i + j] ^= QRMath.gexp(QRMath.glog(_this.getAt(i) ) + QRMath.glog(e.getAt(j) ) );
        }
      }

      return qrPolynomial(num, 0);
    };

    _this.mod = function(e) {

      if (_this.getLength() - e.getLength() < 0) {
        return _this;
      }

      var ratio = QRMath.glog(_this.getAt(0) ) - QRMath.glog(e.getAt(0) );

      var num = new Array(_this.getLength() );
      for (var i = 0; i < _this.getLength(); i += 1) {
        num[i] = _this.getAt(i);
      }

      for (var i = 0; i < e.getLength(); i += 1) {
        num[i] ^= QRMath.gexp(QRMath.glog(e.getAt(i) ) + ratio);
      }

      // recursive call
      return qrPolynomial(num, 0).mod(e);
    };

    return _this;
  };

  //---------------------------------------------------------------------
  // QRRSBlock
  //---------------------------------------------------------------------

  var QRRSBlock = function() {

    var RS_BLOCK_TABLE = [

      // L
      // M
      // Q
      // H

      // 1
      [1, 26, 19],
      [1, 26, 16],
      [1, 26, 13],
      [1, 26, 9],

      // 2
      [1, 44, 34],
      [1, 44, 28],
      [1, 44, 22],
      [1, 44, 16],

      // 3
      [1, 70, 55],
      [1, 70, 44],
      [2, 35, 17],
      [2, 35, 13],

      // 4
      [1, 100, 80],
      [2, 50, 32],
      [2, 50, 24],
      [4, 25, 9],

      // 5
      [1, 134, 108],
      [2, 67, 43],
      [2, 33, 15, 2, 34, 16],
      [2, 33, 11, 2, 34, 12],

      // 6
      [2, 86, 68],
      [4, 43, 27],
      [4, 43, 19],
      [4, 43, 15],

      // 7
      [2, 98, 78],
      [4, 49, 31],
      [2, 32, 14, 4, 33, 15],
      [4, 39, 13, 1, 40, 14],

      // 8
      [2, 121, 97],
      [2, 60, 38, 2, 61, 39],
      [4, 40, 18, 2, 41, 19],
      [4, 40, 14, 2, 41, 15],

      // 9
      [2, 146, 116],
      [3, 58, 36, 2, 59, 37],
      [4, 36, 16, 4, 37, 17],
      [4, 36, 12, 4, 37, 13],

      // 10
      [2, 86, 68, 2, 87, 69],
      [4, 69, 43, 1, 70, 44],
      [6, 43, 19, 2, 44, 20],
      [6, 43, 15, 2, 44, 16],

      // 11
      [4, 101, 81],
      [1, 80, 50, 4, 81, 51],
      [4, 50, 22, 4, 51, 23],
      [3, 36, 12, 8, 37, 13],

      // 12
      [2, 116, 92, 2, 117, 93],
      [6, 58, 36, 2, 59, 37],
      [4, 46, 20, 6, 47, 21],
      [7, 42, 14, 4, 43, 15],

      // 13
      [4, 133, 107],
      [8, 59, 37, 1, 60, 38],
      [8, 44, 20, 4, 45, 21],
      [12, 33, 11, 4, 34, 12],

      // 14
      [3, 145, 115, 1, 146, 116],
      [4, 64, 40, 5, 65, 41],
      [11, 36, 16, 5, 37, 17],
      [11, 36, 12, 5, 37, 13],

      // 15
      [5, 109, 87, 1, 110, 88],
      [5, 65, 41, 5, 66, 42],
      [5, 54, 24, 7, 55, 25],
      [11, 36, 12, 7, 37, 13],

      // 16
      [5, 122, 98, 1, 123, 99],
      [7, 73, 45, 3, 74, 46],
      [15, 43, 19, 2, 44, 20],
      [3, 45, 15, 13, 46, 16],

      // 17
      [1, 135, 107, 5, 136, 108],
      [10, 74, 46, 1, 75, 47],
      [1, 50, 22, 15, 51, 23],
      [2, 42, 14, 17, 43, 15],

      // 18
      [5, 150, 120, 1, 151, 121],
      [9, 69, 43, 4, 70, 44],
      [17, 50, 22, 1, 51, 23],
      [2, 42, 14, 19, 43, 15],

      // 19
      [3, 141, 113, 4, 142, 114],
      [3, 70, 44, 11, 71, 45],
      [17, 47, 21, 4, 48, 22],
      [9, 39, 13, 16, 40, 14],

      // 20
      [3, 135, 107, 5, 136, 108],
      [3, 67, 41, 13, 68, 42],
      [15, 54, 24, 5, 55, 25],
      [15, 43, 15, 10, 44, 16],

      // 21
      [4, 144, 116, 4, 145, 117],
      [17, 68, 42],
      [17, 50, 22, 6, 51, 23],
      [19, 46, 16, 6, 47, 17],

      // 22
      [2, 139, 111, 7, 140, 112],
      [17, 74, 46],
      [7, 54, 24, 16, 55, 25],
      [34, 37, 13],

      // 23
      [4, 151, 121, 5, 152, 122],
      [4, 75, 47, 14, 76, 48],
      [11, 54, 24, 14, 55, 25],
      [16, 45, 15, 14, 46, 16],

      // 24
      [6, 147, 117, 4, 148, 118],
      [6, 73, 45, 14, 74, 46],
      [11, 54, 24, 16, 55, 25],
      [30, 46, 16, 2, 47, 17],

      // 25
      [8, 132, 106, 4, 133, 107],
      [8, 75, 47, 13, 76, 48],
      [7, 54, 24, 22, 55, 25],
      [22, 45, 15, 13, 46, 16],

      // 26
      [10, 142, 114, 2, 143, 115],
      [19, 74, 46, 4, 75, 47],
      [28, 50, 22, 6, 51, 23],
      [33, 46, 16, 4, 47, 17],

      // 27
      [8, 152, 122, 4, 153, 123],
      [22, 73, 45, 3, 74, 46],
      [8, 53, 23, 26, 54, 24],
      [12, 45, 15, 28, 46, 16],

      // 28
      [3, 147, 117, 10, 148, 118],
      [3, 73, 45, 23, 74, 46],
      [4, 54, 24, 31, 55, 25],
      [11, 45, 15, 31, 46, 16],

      // 29
      [7, 146, 116, 7, 147, 117],
      [21, 73, 45, 7, 74, 46],
      [1, 53, 23, 37, 54, 24],
      [19, 45, 15, 26, 46, 16],

      // 30
      [5, 145, 115, 10, 146, 116],
      [19, 75, 47, 10, 76, 48],
      [15, 54, 24, 25, 55, 25],
      [23, 45, 15, 25, 46, 16],

      // 31
      [13, 145, 115, 3, 146, 116],
      [2, 74, 46, 29, 75, 47],
      [42, 54, 24, 1, 55, 25],
      [23, 45, 15, 28, 46, 16],

      // 32
      [17, 145, 115],
      [10, 74, 46, 23, 75, 47],
      [10, 54, 24, 35, 55, 25],
      [19, 45, 15, 35, 46, 16],

      // 33
      [17, 145, 115, 1, 146, 116],
      [14, 74, 46, 21, 75, 47],
      [29, 54, 24, 19, 55, 25],
      [11, 45, 15, 46, 46, 16],

      // 34
      [13, 145, 115, 6, 146, 116],
      [14, 74, 46, 23, 75, 47],
      [44, 54, 24, 7, 55, 25],
      [59, 46, 16, 1, 47, 17],

      // 35
      [12, 151, 121, 7, 152, 122],
      [12, 75, 47, 26, 76, 48],
      [39, 54, 24, 14, 55, 25],
      [22, 45, 15, 41, 46, 16],

      // 36
      [6, 151, 121, 14, 152, 122],
      [6, 75, 47, 34, 76, 48],
      [46, 54, 24, 10, 55, 25],
      [2, 45, 15, 64, 46, 16],

      // 37
      [17, 152, 122, 4, 153, 123],
      [29, 74, 46, 14, 75, 47],
      [49, 54, 24, 10, 55, 25],
      [24, 45, 15, 46, 46, 16],

      // 38
      [4, 152, 122, 18, 153, 123],
      [13, 74, 46, 32, 75, 47],
      [48, 54, 24, 14, 55, 25],
      [42, 45, 15, 32, 46, 16],

      // 39
      [20, 147, 117, 4, 148, 118],
      [40, 75, 47, 7, 76, 48],
      [43, 54, 24, 22, 55, 25],
      [10, 45, 15, 67, 46, 16],

      // 40
      [19, 148, 118, 6, 149, 119],
      [18, 75, 47, 31, 76, 48],
      [34, 54, 24, 34, 55, 25],
      [20, 45, 15, 61, 46, 16]
    ];

    var qrRSBlock = function(totalCount, dataCount) {
      var _this = {};
      _this.totalCount = totalCount;
      _this.dataCount = dataCount;
      return _this;
    };

    var _this = {};

    var getRsBlockTable = function(typeNumber, errorCorrectionLevel) {

      switch(errorCorrectionLevel) {
      case QRErrorCorrectionLevel.L :
        return RS_BLOCK_TABLE[(typeNumber - 1) * 4 + 0];
      case QRErrorCorrectionLevel.M :
        return RS_BLOCK_TABLE[(typeNumber - 1) * 4 + 1];
      case QRErrorCorrectionLevel.Q :
        return RS_BLOCK_TABLE[(typeNumber - 1) * 4 + 2];
      case QRErrorCorrectionLevel.H :
        return RS_BLOCK_TABLE[(typeNumber - 1) * 4 + 3];
      default :
        return undefined;
      }
    };

    _this.getRSBlocks = function(typeNumber, errorCorrectionLevel) {

      var rsBlock = getRsBlockTable(typeNumber, errorCorrectionLevel);

      if (typeof rsBlock == 'undefined') {
        throw 'bad rs block @ typeNumber:' + typeNumber +
            '/errorCorrectionLevel:' + errorCorrectionLevel;
      }

      var length = rsBlock.length / 3;

      var list = [];

      for (var i = 0; i < length; i += 1) {

        var count = rsBlock[i * 3 + 0];
        var totalCount = rsBlock[i * 3 + 1];
        var dataCount = rsBlock[i * 3 + 2];

        for (var j = 0; j < count; j += 1) {
          list.push(qrRSBlock(totalCount, dataCount) );
        }
      }

      return list;
    };

    return _this;
  }();

  //---------------------------------------------------------------------
  // qrBitBuffer
  //---------------------------------------------------------------------

  var qrBitBuffer = function() {

    var _buffer = [];
    var _length = 0;

    var _this = {};

    _this.getBuffer = function() {
      return _buffer;
    };

    _this.getAt = function(index) {
      var bufIndex = Math.floor(index / 8);
      return ( (_buffer[bufIndex] >>> (7 - index % 8) ) & 1) == 1;
    };

    _this.put = function(num, length) {
      for (var i = 0; i < length; i += 1) {
        _this.putBit( ( (num >>> (length - i - 1) ) & 1) == 1);
      }
    };

    _this.getLengthInBits = function() {
      return _length;
    };

    _this.putBit = function(bit) {

      var bufIndex = Math.floor(_length / 8);
      if (_buffer.length <= bufIndex) {
        _buffer.push(0);
      }

      if (bit) {
        _buffer[bufIndex] |= (0x80 >>> (_length % 8) );
      }

      _length += 1;
    };

    return _this;
  };

  //---------------------------------------------------------------------
  // qrNumber
  //---------------------------------------------------------------------

  var qrNumber = function(data) {

    var _mode = QRMode.MODE_NUMBER;
    var _data = data;

    var _this = {};

    _this.getMode = function() {
      return _mode;
    };

    _this.getLength = function(buffer) {
      return _data.length;
    };

    _this.write = function(buffer) {

      var data = _data;

      var i = 0;

      while (i + 2 < data.length) {
        buffer.put(strToNum(data.substring(i, i + 3) ), 10);
        i += 3;
      }

      if (i < data.length) {
        if (data.length - i == 1) {
          buffer.put(strToNum(data.substring(i, i + 1) ), 4);
        } else if (data.length - i == 2) {
          buffer.put(strToNum(data.substring(i, i + 2) ), 7);
        }
      }
    };

    var strToNum = function(s) {
      var num = 0;
      for (var i = 0; i < s.length; i += 1) {
        num = num * 10 + chatToNum(s.charAt(i) );
      }
      return num;
    };

    var chatToNum = function(c) {
      if ('0' <= c && c <= '9') {
        return c.charCodeAt(0) - '0'.charCodeAt(0);
      }
      throw 'illegal char :' + c;
    };

    return _this;
  };

  //---------------------------------------------------------------------
  // qrAlphaNum
  //---------------------------------------------------------------------

  var qrAlphaNum = function(data) {

    var _mode = QRMode.MODE_ALPHA_NUM;
    var _data = data;

    var _this = {};

    _this.getMode = function() {
      return _mode;
    };

    _this.getLength = function(buffer) {
      return _data.length;
    };

    _this.write = function(buffer) {

      var s = _data;

      var i = 0;

      while (i + 1 < s.length) {
        buffer.put(
          getCode(s.charAt(i) ) * 45 +
          getCode(s.charAt(i + 1) ), 11);
        i += 2;
      }

      if (i < s.length) {
        buffer.put(getCode(s.charAt(i) ), 6);
      }
    };

    var getCode = function(c) {

      if ('0' <= c && c <= '9') {
        return c.charCodeAt(0) - '0'.charCodeAt(0);
      } else if ('A' <= c && c <= 'Z') {
        return c.charCodeAt(0) - 'A'.charCodeAt(0) + 10;
      } else {
        switch (c) {
        case ' ' : return 36;
        case '$' : return 37;
        case '%' : return 38;
        case '*' : return 39;
        case '+' : return 40;
        case '-' : return 41;
        case '.' : return 42;
        case '/' : return 43;
        case ':' : return 44;
        default :
          throw 'illegal char :' + c;
        }
      }
    };

    return _this;
  };

  //---------------------------------------------------------------------
  // qr8BitByte
  //---------------------------------------------------------------------

  var qr8BitByte = function(data) {

    var _mode = QRMode.MODE_8BIT_BYTE;
    var _data = data;
    var _bytes = qrcode.stringToBytes(data);

    var _this = {};

    _this.getMode = function() {
      return _mode;
    };

    _this.getLength = function(buffer) {
      return _bytes.length;
    };

    _this.write = function(buffer) {
      for (var i = 0; i < _bytes.length; i += 1) {
        buffer.put(_bytes[i], 8);
      }
    };

    return _this;
  };

  //---------------------------------------------------------------------
  // qrKanji
  //---------------------------------------------------------------------

  var qrKanji = function(data) {

    var _mode = QRMode.MODE_KANJI;
    var _data = data;

    var stringToBytes = qrcode.stringToBytesFuncs['SJIS'];
    if (!stringToBytes) {
      throw 'sjis not supported.';
    }
    !function(c, code) {
      // self test for sjis support.
      var test = stringToBytes(c);
      if (test.length != 2 || ( (test[0] << 8) | test[1]) != code) {
        throw 'sjis not supported.';
      }
    }('\u53cb', 0x9746);

    var _bytes = stringToBytes(data);

    var _this = {};

    _this.getMode = function() {
      return _mode;
    };

    _this.getLength = function(buffer) {
      return ~~(_bytes.length / 2);
    };

    _this.write = function(buffer) {

      var data = _bytes;

      var i = 0;

      while (i + 1 < data.length) {

        var c = ( (0xff & data[i]) << 8) | (0xff & data[i + 1]);

        if (0x8140 <= c && c <= 0x9FFC) {
          c -= 0x8140;
        } else if (0xE040 <= c && c <= 0xEBBF) {
          c -= 0xC140;
        } else {
          throw 'illegal char at ' + (i + 1) + '/' + c;
        }

        c = ( (c >>> 8) & 0xff) * 0xC0 + (c & 0xff);

        buffer.put(c, 13);

        i += 2;
      }

      if (i < data.length) {
        throw 'illegal char at ' + (i + 1);
      }
    };

    return _this;
  };

  //=====================================================================
  // GIF Support etc.
  //

  //---------------------------------------------------------------------
  // byteArrayOutputStream
  //---------------------------------------------------------------------

  var byteArrayOutputStream = function() {

    var _bytes = [];

    var _this = {};

    _this.writeByte = function(b) {
      _bytes.push(b & 0xff);
    };

    _this.writeShort = function(i) {
      _this.writeByte(i);
      _this.writeByte(i >>> 8);
    };

    _this.writeBytes = function(b, off, len) {
      off = off || 0;
      len = len || b.length;
      for (var i = 0; i < len; i += 1) {
        _this.writeByte(b[i + off]);
      }
    };

    _this.writeString = function(s) {
      for (var i = 0; i < s.length; i += 1) {
        _this.writeByte(s.charCodeAt(i) );
      }
    };

    _this.toByteArray = function() {
      return _bytes;
    };

    _this.toString = function() {
      var s = '';
      s += '[';
      for (var i = 0; i < _bytes.length; i += 1) {
        if (i > 0) {
          s += ',';
        }
        s += _bytes[i];
      }
      s += ']';
      return s;
    };

    return _this;
  };

  //---------------------------------------------------------------------
  // base64EncodeOutputStream
  //---------------------------------------------------------------------

  var base64EncodeOutputStream = function() {

    var _buffer = 0;
    var _buflen = 0;
    var _length = 0;
    var _base64 = '';

    var _this = {};

    var writeEncoded = function(b) {
      _base64 += String.fromCharCode(encode(b & 0x3f) );
    };

    var encode = function(n) {
      if (n < 0) {
        // error.
      } else if (n < 26) {
        return 0x41 + n;
      } else if (n < 52) {
        return 0x61 + (n - 26);
      } else if (n < 62) {
        return 0x30 + (n - 52);
      } else if (n == 62) {
        return 0x2b;
      } else if (n == 63) {
        return 0x2f;
      }
      throw 'n:' + n;
    };

    _this.writeByte = function(n) {

      _buffer = (_buffer << 8) | (n & 0xff);
      _buflen += 8;
      _length += 1;

      while (_buflen >= 6) {
        writeEncoded(_buffer >>> (_buflen - 6) );
        _buflen -= 6;
      }
    };

    _this.flush = function() {

      if (_buflen > 0) {
        writeEncoded(_buffer << (6 - _buflen) );
        _buffer = 0;
        _buflen = 0;
      }

      if (_length % 3 != 0) {
        // padding
        var padlen = 3 - _length % 3;
        for (var i = 0; i < padlen; i += 1) {
          _base64 += '=';
        }
      }
    };

    _this.toString = function() {
      return _base64;
    };

    return _this;
  };

  //---------------------------------------------------------------------
  // base64DecodeInputStream
  //---------------------------------------------------------------------

  var base64DecodeInputStream = function(str) {

    var _str = str;
    var _pos = 0;
    var _buffer = 0;
    var _buflen = 0;

    var _this = {};

    _this.read = function() {

      while (_buflen < 8) {

        if (_pos >= _str.length) {
          if (_buflen == 0) {
            return -1;
          }
          throw 'unexpected end of file./' + _buflen;
        }

        var c = _str.charAt(_pos);
        _pos += 1;

        if (c == '=') {
          _buflen = 0;
          return -1;
        } else if (c.match(/^\s$/) ) {
          // ignore if whitespace.
          continue;
        }

        _buffer = (_buffer << 6) | decode(c.charCodeAt(0) );
        _buflen += 6;
      }

      var n = (_buffer >>> (_buflen - 8) ) & 0xff;
      _buflen -= 8;
      return n;
    };

    var decode = function(c) {
      if (0x41 <= c && c <= 0x5a) {
        return c - 0x41;
      } else if (0x61 <= c && c <= 0x7a) {
        return c - 0x61 + 26;
      } else if (0x30 <= c && c <= 0x39) {
        return c - 0x30 + 52;
      } else if (c == 0x2b) {
        return 62;
      } else if (c == 0x2f) {
        return 63;
      } else {
        throw 'c:' + c;
      }
    };

    return _this;
  };

  //---------------------------------------------------------------------
  // gifImage (B/W)
  //---------------------------------------------------------------------

  var gifImage = function(width, height) {

    var _width = width;
    var _height = height;
    var _data = new Array(width * height);

    var _this = {};

    _this.setPixel = function(x, y, pixel) {
      _data[y * _width + x] = pixel;
    };

    _this.write = function(out) {

      //---------------------------------
      // GIF Signature

      out.writeString('GIF87a');

      //---------------------------------
      // Screen Descriptor

      out.writeShort(_width);
      out.writeShort(_height);

      out.writeByte(0x80); // 2bit
      out.writeByte(0);
      out.writeByte(0);

      //---------------------------------
      // Global Color Map

      // black
      out.writeByte(0x00);
      out.writeByte(0x00);
      out.writeByte(0x00);

      // white
      out.writeByte(0xff);
      out.writeByte(0xff);
      out.writeByte(0xff);

      //---------------------------------
      // Image Descriptor

      out.writeString(',');
      out.writeShort(0);
      out.writeShort(0);
      out.writeShort(_width);
      out.writeShort(_height);
      out.writeByte(0);

      //---------------------------------
      // Local Color Map

      //---------------------------------
      // Raster Data

      var lzwMinCodeSize = 2;
      var raster = getLZWRaster(lzwMinCodeSize);

      out.writeByte(lzwMinCodeSize);

      var offset = 0;

      while (raster.length - offset > 255) {
        out.writeByte(255);
        out.writeBytes(raster, offset, 255);
        offset += 255;
      }

      out.writeByte(raster.length - offset);
      out.writeBytes(raster, offset, raster.length - offset);
      out.writeByte(0x00);

      //---------------------------------
      // GIF Terminator
      out.writeString(';');
    };

    var bitOutputStream = function(out) {

      var _out = out;
      var _bitLength = 0;
      var _bitBuffer = 0;

      var _this = {};

      _this.write = function(data, length) {

        if ( (data >>> length) != 0) {
          throw 'length over';
        }

        while (_bitLength + length >= 8) {
          _out.writeByte(0xff & ( (data << _bitLength) | _bitBuffer) );
          length -= (8 - _bitLength);
          data >>>= (8 - _bitLength);
          _bitBuffer = 0;
          _bitLength = 0;
        }

        _bitBuffer = (data << _bitLength) | _bitBuffer;
        _bitLength = _bitLength + length;
      };

      _this.flush = function() {
        if (_bitLength > 0) {
          _out.writeByte(_bitBuffer);
        }
      };

      return _this;
    };

    var getLZWRaster = function(lzwMinCodeSize) {

      var clearCode = 1 << lzwMinCodeSize;
      var endCode = (1 << lzwMinCodeSize) + 1;
      var bitLength = lzwMinCodeSize + 1;

      // Setup LZWTable
      var table = lzwTable();

      for (var i = 0; i < clearCode; i += 1) {
        table.add(String.fromCharCode(i) );
      }
      table.add(String.fromCharCode(clearCode) );
      table.add(String.fromCharCode(endCode) );

      var byteOut = byteArrayOutputStream();
      var bitOut = bitOutputStream(byteOut);

      // clear code
      bitOut.write(clearCode, bitLength);

      var dataIndex = 0;

      var s = String.fromCharCode(_data[dataIndex]);
      dataIndex += 1;

      while (dataIndex < _data.length) {

        var c = String.fromCharCode(_data[dataIndex]);
        dataIndex += 1;

        if (table.contains(s + c) ) {

          s = s + c;

        } else {

          bitOut.write(table.indexOf(s), bitLength);

          if (table.size() < 0xfff) {

            if (table.size() == (1 << bitLength) ) {
              bitLength += 1;
            }

            table.add(s + c);
          }

          s = c;
        }
      }

      bitOut.write(table.indexOf(s), bitLength);

      // end code
      bitOut.write(endCode, bitLength);

      bitOut.flush();

      return byteOut.toByteArray();
    };

    var lzwTable = function() {

      var _map = {};
      var _size = 0;

      var _this = {};

      _this.add = function(key) {
        if (_this.contains(key) ) {
          throw 'dup key:' + key;
        }
        _map[key] = _size;
        _size += 1;
      };

      _this.size = function() {
        return _size;
      };

      _this.indexOf = function(key) {
        return _map[key];
      };

      _this.contains = function(key) {
        return typeof _map[key] != 'undefined';
      };

      return _this;
    };

    return _this;
  };

  var createDataURL = function(width, height, getPixel) {
    var gif = gifImage(width, height);
    for (var y = 0; y < height; y += 1) {
      for (var x = 0; x < width; x += 1) {
        gif.setPixel(x, y, getPixel(x, y) );
      }
    }

    var b = byteArrayOutputStream();
    gif.write(b);

    var base64 = base64EncodeOutputStream();
    var bytes = b.toByteArray();
    for (var i = 0; i < bytes.length; i += 1) {
      base64.writeByte(bytes[i]);
    }
    base64.flush();

    return 'data:image/gif;base64,' + base64;
  };

  //---------------------------------------------------------------------
  // returns qrcode function.

  return qrcode;
}();

// multibyte support
!function() {

  qrcode.stringToBytesFuncs['UTF-8'] = function(s) {
    // http://stackoverflow.com/questions/18729405/how-to-convert-utf8-string-to-byte-array
    function toUTF8Array(str) {
      var utf8 = [];
      for (var i=0; i < str.length; i++) {
        var charcode = str.charCodeAt(i);
        if (charcode < 0x80) utf8.push(charcode);
        else if (charcode < 0x800) {
          utf8.push(0xc0 | (charcode >> 6),
              0x80 | (charcode & 0x3f));
        }
        else if (charcode < 0xd800 || charcode >= 0xe000) {
          utf8.push(0xe0 | (charcode >> 12),
              0x80 | ((charcode>>6) & 0x3f),
              0x80 | (charcode & 0x3f));
        }
        // surrogate pair
        else {
          i++;
          // UTF-16 encodes 0x10000-0x10FFFF by
          // subtracting 0x10000 and splitting the
          // 20 bits of 0x0-0xFFFFF into two halves
          charcode = 0x10000 + (((charcode & 0x3ff)<<10)
            | (str.charCodeAt(i) & 0x3ff));
          utf8.push(0xf0 | (charcode >>18),
              0x80 | ((charcode>>12) & 0x3f),
              0x80 | ((charcode>>6) & 0x3f),
              0x80 | (charcode & 0x3f));
        }
      }
      return utf8;
    }
    return toUTF8Array(s);
  };

}();

(function (factory) {
  if (typeof define === 'function' && define.amd) {
      define([], factory);
  } else if (typeof exports === 'object') {
      module.exports = factory();
  }
}(function () {
    return qrcode;
}));
</script>
<script>/* ---------- inline SVG icon set ---------- */
const ICON_PATHS = {
  home: '<path d="M3 10.5 12 3l9 7.5"/><path d="M5.5 9.5V21h13V9.5"/><path d="M9.5 21v-6h5v6"/>',
  users: '<circle cx="9" cy="8" r="3.2"/><path d="M2.5 20c0-3.6 2.9-5.6 6.5-5.6s6.5 2 6.5 5.6"/><path d="M17 4.5a3 3 0 0 1 0 6"/><path d="M18.5 14.6c1.9.6 3 2.3 3 4.4"/>',
  calendar: '<rect x="3" y="5" width="18" height="16" rx="2.5"/><path d="M8 3v4M16 3v4M3 10h18"/>',
  camera: '<path d="M4 8h3l1.5-2h7L17 8h3a1.5 1.5 0 0 1 1.5 1.5v9A1.5 1.5 0 0 1 20 20H4a1.5 1.5 0 0 1-1.5-1.5v-9A1.5 1.5 0 0 1 4 8z"/><circle cx="12" cy="13.5" r="3.4"/>',
  menu: '<path d="M3.5 6.5h17M3.5 12h17M3.5 17.5h17"/>',
  folder: '<path d="M3 7.5A2 2 0 0 1 5 5.5h4l2 2.5h6a2 2 0 0 1 2 2V18a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2z"/>',
  card: '<rect x="2.5" y="5" width="19" height="14" rx="2.5"/><circle cx="8.5" cy="11" r="2"/><path d="M5 16.2c.6-1.5 2-2.3 3.5-2.3s2.9.8 3.5 2.3"/><path d="M14.5 10h4M14.5 13.5h4"/>',
  plus: '<path d="M12 5v14M5 12h14"/>',
  clipboard: '<rect x="5" y="4" width="14" height="17" rx="2"/><path d="M9 4V2.8h6V4"/><path d="M9 10h6M9 14h6M9 18h3"/>',
  edit: '<path d="M4 20h4l10-10-4-4L4 16z"/><path d="M13.5 5.5 17.5 9.5"/>',
  trash: '<path d="M4 7h16"/><path d="M9 7V4.5h6V7"/><path d="M6 7l1 13h10l1-13"/><path d="M10 11v5M14 11v5"/>',
  chat: '<path d="M21 12a8.5 8.5 0 0 1-12.2 7.6L4 21l1.4-4.2A8.5 8.5 0 1 1 21 12z"/>',
  printer: '<path d="M7 9V3.5h10V9"/><rect x="3.5" y="9" width="17" height="7" rx="2"/><path d="M7 16h10v5H7z"/>',
  download: '<path d="M12 3v12"/><path d="M7.5 10.5 12 15l4.5-4.5"/><path d="M4 20h16"/>',
  upload: '<path d="M12 15V3"/><path d="M7.5 7.5 12 3l4.5 4.5"/><path d="M4 20h16"/>',
  key: '<circle cx="8" cy="8" r="4.5"/><path d="M11.2 11.2 20 20"/><path d="M17 17l-2 2 2 2 2-2z"/>',
  gear: '<circle cx="12" cy="12" r="3"/><path d="M12 2.5v3M12 18.5v3M4.2 7.2l2.6 1.5M17.2 15.3l2.6 1.5M4.2 16.8l2.6-1.5M17.2 8.7l2.6-1.5"/>',
  lock: '<rect x="4.5" y="10" width="15" height="10.5" rx="2.5"/><path d="M8 10V7.5a4 4 0 0 1 8 0V10"/>',
  unlock: '<rect x="4.5" y="10" width="15" height="10.5" rx="2.5"/><path d="M8 10V7.5a4 4 0 0 1 7.5-1.8"/>',
  check: '<path d="M4.5 12.5 9.5 17.5 20 7"/>',
  alert: '<path d="M12 3.5 21 20H3z"/><path d="M12 9.5v5"/><circle cx="12" cy="17.2" r=".9" fill="currentColor" stroke="none"/>',
  search: '<circle cx="11" cy="11" r="7"/><path d="M20 20l-3.5-3.5"/>',
  logout: '<path d="M14 4.5H6.5A2 2 0 0 0 4.5 6.5v11a2 2 0 0 0 2 2H14"/><path d="M17 8.5 20.5 12 17 15.5"/><path d="M10 12h10.5"/>',
  book: '<path d="M4 5.5A2 2 0 0 1 6 3.5h5v17H6a2 2 0 0 0-2 2z"/><path d="M20 5.5a2 2 0 0 0-2-2h-5v17h5a2 2 0 0 1 2 2z"/>',
  save: '<path d="M4 5.5A1.5 1.5 0 0 1 5.5 4h10L20 8.5v10A1.5 1.5 0 0 1 18.5 20h-13A1.5 1.5 0 0 1 4 18.5z"/><path d="M8 4v5h7V4"/><rect x="8" y="13" width="8" height="7"/>',
  backspace: '<path d="M9 5h11a1.5 1.5 0 0 1 1.5 1.5v11A1.5 1.5 0 0 1 20 19H9L3 12z"/><path d="M12.5 9.5l5 5M17.5 9.5l-5 5"/>',
  clock: '<circle cx="12" cy="12" r="8.5"/><path d="M12 7.5V12l3 2"/>',
  chevron: '<path d="M15 5 8 12l7 7"/>',
  more: '<circle cx="5" cy="12" r="1.6" fill="currentColor" stroke="none"/><circle cx="12" cy="12" r="1.6" fill="currentColor" stroke="none"/><circle cx="19" cy="12" r="1.6" fill="currentColor" stroke="none"/>',
  user: '<circle cx="12" cy="8" r="3.6"/><path d="M4.5 20.5c0-4 3.4-6.2 7.5-6.2s7.5 2.2 7.5 6.2"/>',
  chart: '<path d="M4 20V4"/><path d="M4 20h16"/><rect x="7" y="12" width="3" height="5"/><rect x="12.5" y="8" width="3" height="9"/><rect x="18" y="14" width="3" height="3"/>'
};
function ic(name) {
  return `<svg class="i" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.9" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">${ICON_PATHS[name] || ''}</svg>`;
}

/* ================= CenterPro Elfaris — core ================= */
'use strict';

/* ---------- utils ---------- */
const $ = (s, r = document) => r.querySelector(s);
const $$ = (s, r = document) => Array.from(r.querySelectorAll(s));
const esc = (v) => String(v == null ? '' : v).replace(/[&<>"']/g, (c) => ({ '&': '&amp;', '<': '&lt;', '>': '&gt;', '"': '&quot;', "'": '&#39;' }[c]));
const uid = () => (window.crypto && crypto.randomUUID ? crypto.randomUUID() : 'id' + Math.random().toString(36).slice(2) + Date.now().toString(36));
const num = (v, d = 0) => { const n = Number(v); return isFinite(n) ? n : d; };
const money = (v) => num(v).toLocaleString('en-US') + ' ج.م';

function localISO(d = new Date()) { const t = new Date(d.getTime() - d.getTimezoneOffset() * 60000); return t.toISOString().slice(0, 10); }
function nowHM(d = new Date()) { return String(d.getHours()).padStart(2, '0') + ':' + String(d.getMinutes()).padStart(2, '0'); }
function arDate(iso) {
  try {
    const d = new Date(iso + 'T00:00:00');
    return new Intl.DateTimeFormat('ar-EG-u-nu-latn', { weekday: 'long', day: 'numeric', month: 'long' }).format(d);
  } catch (e) { return iso; }
}
function shortDate(iso) {
  if (!iso) return '';
  const [y, m, d] = iso.split('-');
  return `${d}/${m}/${y}`;
}
function addDays(iso, n) { const d = new Date(iso + 'T00:00:00'); d.setDate(d.getDate() + n); return localISO(d); }
function h12(hm) {
  if (!hm) return '';
  const [h, m] = hm.split(':').map(Number);
  const ap = h < 12 ? 'ص' : 'م';
  const hh = h % 12 === 0 ? 12 : h % 12;
  return `${hh}:${String(m).padStart(2, '0')} ${ap}`;
}
const AR_DAYS = ['الأحد', 'الاثنين', 'الثلاثاء', 'الأربعاء', 'الخميس', 'الجمعة', 'السبت'];
function dayName(iso) { return AR_DAYS[new Date(iso + 'T00:00:00').getDay()]; }
function initials(name) { const p = String(name || '').trim().split(/\s+/); return (p[0] || '؟').slice(0, 1) + (p[1] ? p[1].slice(0, 1) : ''); }
function hashPin(s) { let h = 5381; for (const c of String(s)) h = ((h << 5) + h + c.charCodeAt(0)) | 0; return 'p' + (h >>> 0).toString(36); }
function toast(msg, kind) {
  const t = $('#toast'); if (!t) return;
  t.textContent = msg; t.className = 'toast show' + (kind ? ' ' + kind : '');
  clearTimeout(t._tm); t._tm = setTimeout(() => { t.className = 'toast'; }, 2400);
}
function vibrate(ms) { try { navigator.vibrate && navigator.vibrate(ms || 60); } catch (e) {} }

/* ---------- database (local, Firebase-ready) ---------- */
const DB_KEY = 'cp_elfaris_db_v1';
const SESSION_KEY = 'cp_elfaris_session_v1';

function blankDB() {
  return {
    version: 1,
    settings: { centerName: 'سنتر الفارس', tagline: 'للدروس الخصوصية', phone: '', address: '', academicYear: '2026/2027', brandInitial: 'ف' },
    users: [], groups: [], students: [], sessions: [], attendance: []
  };
}

const db = {
  data: blankDB(),
  load() {
    try {
      const raw = localStorage.getItem(DB_KEY);
      if (raw) { const d = JSON.parse(raw); this.data = Object.assign(blankDB(), d); }
    } catch (e) { console.warn('load failed', e); }
    return this.data;
  },
  save() {
    try { localStorage.setItem(DB_KEY, JSON.stringify(this.data)); }
    catch (e) { toast('تعذر الحفظ على الجهاز: المساحة ممتلئة', 'bad'); }
    return this.data;
  },
  all(name) { return this.data[name] || (this.data[name] = []); },
  get(name, id) { return this.all(name).find((x) => x.id === id); },
  insert(name, obj) {
    obj.id = obj.id || uid();
    obj.createdAt = new Date().toISOString();
    obj.updatedAt = obj.createdAt;
    this.all(name).push(obj); this.save(); return obj;
  },
  update(name, id, patch) {
    const it = this.get(name, id); if (!it) return null;
    Object.assign(it, patch, { updatedAt: new Date().toISOString() }); this.save(); return it;
  },
  remove(name, id) { this.data[name] = this.all(name).filter((x) => x.id !== id); this.save(); }
};

/* ---------- domain helpers ---------- */
const settings = () => db.data.settings;
const groups = () => db.all('groups');
const students = () => db.all('students');
const sessions = () => db.all('sessions');
const attendance = () => db.all('attendance');

const activeGroups = () => groups().filter((g) => g.active !== false);
const groupOf = (id) => db.get('groups', id);
const groupStudents = (gid) => students().filter((s) => s.groupId === gid && s.status !== 'paused').sort((a, b) => a.name.localeCompare(b.name, 'ar'));
const studentByCode = (code) => students().find((s) => String(s.code).toLowerCase() === String(code).trim().toLowerCase());

function nextStudentCode(groupId) {
  const g = groupOf(groupId); if (!g) return '';
  const pre = (g.code || 'A').toUpperCase();
  let max = 0;
  students().forEach((s) => {
    const m = String(s.code || '').match(/^[A-Za-z0-9]+?(\d+)$/);
    if (s.groupId === groupId && m) max = Math.max(max, Number(m[1]));
    if (String(s.code || '').toUpperCase().startsWith(pre) && m) max = Math.max(max, Number(m[1]));
  });
  return pre + (max + 1);
}

function sessionAttendance(sid) { return attendance().filter((a) => a.sessionId === sid); }
function attMap(sid) { const m = {}; sessionAttendance(sid).forEach((a) => { m[a.studentId] = a; }); return m; }
function sessionStats(sid) {
  const roster = groupStudents((db.get('sessions', sid) || {}).groupId);
  const m = attMap(sid);
  let p = 0, ab = 0, late = 0, un = 0;
  roster.forEach((s) => { const a = m[s.id]; if (!a) un++; else if (a.status === 'present') p++; else if (a.status === 'absent') ab++; else if (a.status === 'late') late++; });
  return { total: roster.length, present: p, absent: ab, late, unmarked: un };
}
function setAttendance(sid, studentId, status, method) {
  const existing = attendance().find((a) => a.sessionId === sid && a.studentId === studentId);
  const by = currentUser() ? currentUser().name : '';
  if (existing) { db.update('attendance', existing.id, { status, method: method || existing.method, at: new Date().toISOString(), by }); return existing; }
  return db.insert('attendance', { sessionId: sid, studentId, status, method: method || 'manual', at: new Date().toISOString(), by });
}
function todaySessions(date) { return sessions().filter((s) => s.date === (date || localISO())).sort((a, b) => (a.startTime || '').localeCompare(b.startTime || '')); }
function runningSession() {
  const now = nowHM();
  return todaySessions().find((s) => s.startTime && s.endTime && s.startTime <= now && now <= s.endTime);
}
function studentStats(studentId) {
  const recs = attendance().filter((a) => a.studentId === studentId);
  const p = recs.filter((r) => r.status === 'present').length;
  const ab = recs.filter((r) => r.status === 'absent').length;
  const late = recs.filter((r) => r.status === 'late').length;
  return { present: p, absent: ab, late, total: p + ab + late, rate: (p + ab + late) ? Math.round((p / (p + ab + late)) * 100) : 0 };
}

/* ---------- auth ---------- */
let CURRENT = null;
const PERMS = [
  { key: 'students', label: 'الطلاب' },
  { key: 'groups', label: 'المجموعات' },
  { key: 'sessions', label: 'الحصص والحضور' },
  { key: 'scan', label: 'مسح الكروت' },
  { key: 'cards', label: 'البطاقات والطباعة' },
  { key: 'users', label: 'المستخدمين والصلاحيات' },
  { key: 'settings', label: 'الإعدادات' },
  { key: 'data', label: 'النسخ الاحتياطي' }
];
function currentUser() { return CURRENT; }
function can(perm) {
  const u = currentUser(); if (!u) return false;
  if (u.role === 'owner') return true;
  return (u.perms || []).includes(perm);
}
function restoreSession() {
  try {
    const id = localStorage.getItem(SESSION_KEY);
    if (id) CURRENT = db.get('users', id) || null;
  } catch (e) {}
  return CURRENT;
}
function loginUser(id) { CURRENT = db.get('users', id); localStorage.setItem(SESSION_KEY, id); }
function logout() { CURRENT = null; localStorage.removeItem(SESSION_KEY); render(); }

/* ---------- demo seed ---------- */
function seedDemo() {
  const D = db.data;
  D.settings = { centerName: 'سنتر الفارس', tagline: 'للدروس الخصوصية — أ. عمرو فارس', phone: '01145484042', address: 'قويسنا — المنوفية', academicYear: '2026/2027', brandInitial: 'ف' };
  D.groups = []; D.students = []; D.sessions = []; D.attendance = [];

  const gs = [
    { code: '1A', name: 'الأول الإعدادي', grade: 'الصف الأول الإعدادي', subject: 'رياضيات', fee: 350, days: ['السبت', 'الاثنين', 'الأربعاء'], startTime: '14:00', endTime: '15:30', capacity: 60, room: 'قاعة 1' },
    { code: '2A', name: 'الثاني الإعدادي', grade: 'الصف الثاني الإعدادي', subject: 'رياضيات', fee: 400, days: ['السبت', 'الاثنين', 'الأربعاء'], startTime: '15:45', endTime: '17:15', capacity: 60, room: 'قاعة 1' },
    { code: '3A', name: 'الثالث الإعدادي', grade: 'الصف الثالث الإعدادي', subject: 'رياضيات', fee: 450, days: ['الأحد', 'الثلاثاء'], startTime: '16:00', endTime: '17:30', capacity: 70, room: 'قاعة 2' },
    { code: '1S', name: 'الأول الثانوي', grade: 'الصف الأول الثانوي', subject: 'رياضيات', fee: 500, days: ['الأحد', 'الثلاثاء'], startTime: '17:45', endTime: '19:15', capacity: 55, room: 'قاعة 2' }
  ];
  const firsts = ['أحمد','محمود','مريم','يوسف','سلمى','عمر','نور الهدى','محمد','هاجر','زياد','جنى','كريم','ملك','عبد الرحمن','فاطمة','أنس','رقية','حمزة','ليلى','سيف الدين','دعاء','معاذ','حبيبة','أسماء','مصطفى','سارة','علياء','خالد','ريم','طه'];
  const families = ['سيد','عبد الله','حسن','فتحي','شعبان','سامي','رشاد','كامل','عطية','السيد','عبد الفتاح','حسام الدين','زغلول','علي','بدوي','عبد العزيز','صابر','فؤاد','إسماعيل','محروس','سليم','نجيب','فايز','علاء الدين','الششتاوي','المنوفي'];
  const nameAt = (i, gi) => firsts[(i + gi * 5) % firsts.length] + ' ' + families[(i * 3 + gi * 7) % families.length];
  const parentAt = (i, gi) => firsts[(i * 7 + gi + 11) % firsts.length] + ' ' + families[(i * 5 + gi * 2 + 3) % families.length];
  const schools = ['مدرسة قويسنا الإعدادية', 'مدرسة الشهيد الإعدادية', 'مدرسة النصر الثانوية', 'مدرسة الفاروق'];
  let ni = 0;
  gs.forEach((g, gi) => {
    const grp = db.insert('groups', Object.assign({ active: true, notes: '', schedule: g.days.join(' و ') + ' — ' + h12(g.startTime) }, g));
    const count = 11 + (gi % 3) * 2;
    for (let i = 0; i < count; i++) {
      const nm = [nameAt(i, gi), parentAt(i, gi)];
      db.insert('students', {
        code: g.code + (i + 1), name: nm[0], groupId: grp.id,
        phone: '010' + String(10000000 + Math.floor(Math.random() * 89999999)).slice(0, 8),
        parentName: nm[1], parentPhone: '011' + String(10000000 + Math.floor(Math.random() * 89999999)).slice(0, 8),
        school: schools[i % schools.length], discount: i === 3 ? 50 : 0, firstMonthPaid: true,
        status: 'active', notes: ''
      });
    }
  });

  // sessions: 3 previous dates + today
  const today = localISO();
  const d0 = new Date(today + 'T00:00:00').getDay();
  groups().forEach((g) => {
    for (let k = 4; k >= 0; k--) {
      const d = addDays(today, -k * 2);
      db.insert('sessions', { groupId: g.id, date: d, startTime: g.startTime, endTime: g.endTime, topic: '', status: k === 0 ? 'open' : 'closed', notes: '' });
    }
  });
  // attendance for closed sessions
  sessions().filter((s) => s.status === 'closed').forEach((s, si) => {
    groupStudents(s.groupId).forEach((st, idx) => {
      const r = (idx * 7 + si * 3) % 10;
      const status = r === 0 ? 'absent' : r === 1 ? 'late' : 'present';
      db.insert('attendance', { sessionId: s.id, studentId: st.id, status, method: idx % 3 === 0 ? 'qr' : 'manual', at: new Date().toISOString(), by: 'أ. عمرو' });
    });
  });
  // a few scanned students in today's open sessions
  todaySessions().forEach((s) => {
    groupStudents(s.groupId).slice(0, 4).forEach((st) => {
      db.insert('attendance', { sessionId: s.id, studentId: st.id, status: 'present', method: 'qr', at: new Date().toISOString(), by: 'أ. عمرو' });
    });
  });
  db.save();
}

/* ---------- router ---------- */
const NAV = [
  { key: 'dashboard', href: '#/dashboard', label: 'الرئيسية', ic: 'home', perm: null },
  { key: 'students', href: '#/students', label: 'الطلاب', ic: 'users', perm: 'students' },
  { key: 'sessions', href: '#/sessions', label: 'الحصص', ic: 'calendar', perm: 'sessions' },
  { key: 'scan', href: '#/scan', label: 'مسح', ic: 'camera', perm: 'scan' },
  { key: 'groups', href: '#/groups', label: 'المجموعات', ic: 'folder', perm: 'groups' },
  { key: 'cards', href: '#/cards', label: 'البطاقات', ic: 'card', perm: 'cards' },
  { key: 'users', href: '#/users', label: 'المستخدمين والصلاحيات', ic: 'key', perm: 'users' },
  { key: 'settings', href: '#/settings', label: 'الإعدادات', ic: 'gear', perm: 'settings' },
  { key: 'data', href: '#/data', label: 'النسخ الاحتياطي', ic: 'save', perm: 'data' }
];

function parseRoute() {
  const raw = (location.hash || '#/dashboard').replace(/^#\/?/, '');
  const h = raw.split('?')[0];
  const parts = h.split('/').filter(Boolean);
  return { path: parts[0] || 'dashboard', id: parts[1] || null, sub: parts[2] || null };
}

function screenFor(r) {
  const p = r.path;
  if (p === 'dashboard') return screens.dashboard;
  if (p === 'students') {
    if (!r.id) return screens.students;
    if (r.id === 'new') return screens.studentForm;
    if (r.sub === 'edit') return screens.studentForm;
    return screens.studentProfile;
  }
  if (p === 'groups') {
    if (!r.id) return screens.groups;
    if (r.id === 'new') return screens.groupForm;
    if (r.sub === 'edit') return screens.groupForm;
    return screens.groupDetail;
  }
  if (p === 'sessions') {
    if (!r.id) return screens.sessions;
    if (r.id === 'new') return screens.sessionForm;
    return screens.sessionDetail;
  }
  if (p === 'scan') return screens.scan;
  if (p === 'cards') return screens.cards;
  if (p === 'users') return screens.users;
  if (p === 'settings') return screens.settings;
  if (p === 'data') return screens.data;
  return screens.dashboard;
}

let CURRENT_SCREEN = null;

function render() {
  const root = $('#app');
  if (!root) return;
  if (!currentUser()) { root.innerHTML = authScreen(); mountAuth(); return; }
  const r = parseRoute();
  let sc = screenFor(r);
  if (sc.perm && !can(sc.perm)) {
    root.innerHTML = shell('غير مسموح', `<div class="page"><div class="card"><div class="empty"><span class="big">${ic('lock')}</span>الصفحة دي مش متاحة لحسابك.<br>كلّم أ. عمرو لو محتاج صلاحية.</div></div></div>`, r);
    mountShell(r); return;
  }
  const body = sc.html(r);
  root.innerHTML = shell(sc.title(r), body, r);
  CURRENT_SCREEN = sc;
  mountShell(r);
  if (sc.mount) sc.mount(r);
  window.scrollTo(0, 0);
}

function shell(title, body, r) {
  const u = currentUser();
  const s = settings();
  const navOn = (k) => (r.path === k ? 'on' : '');
  const bottomItems = [
    { key: 'dashboard', href: '#/dashboard', label: 'الرئيسية', ic: 'home' },
    { key: 'students', href: '#/students', label: 'الطلاب', ic: 'users' },
    { key: 'sessions', href: '#/sessions', label: 'الحصص', ic: 'calendar' },
    { key: 'scan', href: '#/scan', label: 'مسح', ic: 'camera' },
    { key: 'more', href: '#', label: 'المزيد', ic: 'menu', act: 'drawer' }
  ];
  return `
  <div class="appbar">
    <button class="iconbtn" data-act="drawer" aria-label="القائمة">${ic('menu')}</button>
    <div class="brand">${esc(s.brandInitial || 'ف')}</div>
    <h1>${esc(s.centerName)}<span class="sub">${esc(title)}${s.academicYear ? ' · ' + esc(s.academicYear) : ''}</span></h1>
    <button class="iconbtn" data-act="profile" aria-label="حسابي">${esc(initials(u.name))}</button>
  </div>
  <div class="page">${body}</div>
  <nav class="bottomnav">
    ${bottomItems.map((b) => `<a href="${b.href}" class="${navOn(b.key)}" ${b.act ? 'data-act="' + b.act + '"' : ''}><span class="ic">${ic(b.ic)}</span>${b.label}</a>`).join('')}
  </nav>
  <div class="drawer-bg" data-act="closeDrawer"></div>
  <aside class="drawer" id="drawer">
    <div class="dhead">
      <div class="cn">${esc(s.centerName)}</div>
      <div class="un">${esc(u.name)} — ${u.role === 'owner' ? 'المدير' : 'مساعد'}</div>
    </div>
    <div class="dgroup">الإدارة</div>
    ${NAV.filter((n) => !n.perm || can(n.perm)).map((n) => `<a class="dlink ${navOn(n.key)}" href="${n.href}" data-act="closeDrawer"><span class="ic">${ic(n.ic)}</span>${n.label}</a>`).join('')}
    <div class="dgroup">الحساب</div>
    <a class="dlink" href="#/dashboard" data-act="logout"><span class="ic">${ic('logout')}</span>تسجيل الخروج</a>
    <div class="footer-note">نسخة ${esc(s.centerName)} — ${esc(s.academicYear || '')}</div>
  </aside>`;
}

function mountShell() {
  // nothing global needed; drawer handled by actions
}

/* ---------- global actions ---------- */
const actions = {};
document.addEventListener('click', (e) => {
  const el = e.target.closest('[data-act]');
  if (!el) return;
  const act = el.getAttribute('data-act');
  if (!actions[act]) return;
  if (el.tagName === 'A' && el.getAttribute('href') === '#') e.preventDefault();
  actions[act](el, e);
});
actions.drawer = () => { const d = $('#drawer'); if (d) d.classList.add('open'); const b = $('.drawer-bg'); if (b) b.classList.add('open'); };
actions.closeDrawer = () => { const d = $('#drawer'); if (d) d.classList.remove('open'); const b = $('.drawer-bg'); if (b) b.classList.remove('open'); };
actions.logout = () => { actions.closeDrawer(); setTimeout(logout, 120); };
actions.profile = () => {
  const u = currentUser();
  alert(`الحساب الحالي: ${u.name}\nالدور: ${u.role === 'owner' ? 'المدير (كل الصلاحيات)' : 'مساعد'}\nالسنتر: ${settings().centerName}`);
};

/* ---------- auth screen ---------- */
let authState = { userId: null, pin: '' };

function authScreen() {
  const s = settings();
  const users = db.all('users').filter((u) => u.active !== false);
  if (!users.length) {
    return `<div class="auth">
      <div class="logo">${esc(s.brandInitial || 'ف')}</div>
      <h2>${esc(s.centerName || 'سنتر')}</h2>
      <p class="h">أول تشغيل — اعمل حساب المدير عشان تبدأ</p>
      <div class="card">
        <div class="field"><label>اسم السنتر</label><input class="input" id="su-center" value="${esc(s.centerName || 'سنتر الفارس')}"></div>
        <div class="field"><label>اسم حضرتك</label><input class="input" id="su-name" placeholder="مثال: أ. عمرو فارس"></div>
        <div class="field"><label>رقم سري (4 أرقام على الأقل)</label><input class="input mono" id="su-pin" type="tel" inputmode="numeric" placeholder="••••"></div>
        <div class="field"><label>تأكيد الرقم السري</label><input class="input mono" id="su-pin2" type="tel" inputmode="numeric" placeholder="••••"></div>
        <button class="btn block" id="su-go">إنشاء الحساب والبدء</button>
      </div>
    </div>`;
  }
  if (!authState.userId) {
    return `<div class="auth">
      <div class="logo">${esc(s.brandInitial || 'ف')}</div>
      <h2>${esc(s.centerName)}</h2>
      <p class="h">${esc(s.tagline || 'إدارة السنتر')}</p>
      <div class="card">
        <div class="section-title">اختار حسابك</div>
        ${users.map((u) => `<div class="user-pick" data-act="pickUser" data-id="${u.id}">
            <div class="av">${esc(initials(u.name))}</div>
            <div style="flex:1"><div class="t">${esc(u.name)}</div><div class="s">${u.role === 'owner' ? 'مدير السنتر' : 'مساعد'}</div></div>
            <span style="opacity:.4">‹</span>
          </div>`).join('')}
      </div>
      <div class="footer-note">${esc(s.address || '')}</div>
    </div>`;
  }
  const u = db.get('users', authState.userId);
  return `<div class="auth">
    <div class="logo">${esc(initials(u.name))}</div>
    <h2>${esc(u.name)}</h2>
    <p class="h">ادخل الرقم السري</p>
    <div class="card">
      <div class="pin-dots">${[0, 1, 2, 3, 4, 5].map((i) => `<i class="${i < authState.pin.length ? 'f' : ''}"></i>`).join('')}</div>
      <div class="keypad">
        ${[1, 2, 3, 4, 5, 6, 7, 8, 9].map((n) => `<button data-act="pin" data-v="${n}">${n}</button>`).join('')}
        <button class="fn" data-act="pinBack">${ic('backspace')}</button>
        <button data-act="pin" data-v="0">0</button>
        <button class="fn" data-act="pinOk">دخول</button>
      </div>
      <button class="btn ghost block" style="margin-top:12px" data-act="pinCancel">حساب تاني</button>
    </div>
  </div>`;
}

function mountAuth() {
  const su = $('#su-go');
  if (su) {
    su.onclick = () => {
      const center = ($('#su-center').value || '').trim() || 'سنتر الفارس';
      const name = ($('#su-name').value || '').trim();
      const pin = ($('#su-pin').value || '').trim();
      const pin2 = ($('#su-pin2').value || '').trim();
      if (!name) return toast('اكتب اسمك', 'bad');
      if (pin.length < 4) return toast('الرقم السري 4 أرقام على الأقل', 'bad');
      if (pin !== pin2) return toast('الرقمين مش متطابقين', 'bad');
      db.data.settings.centerName = center;
      db.insert('users', { name, role: 'owner', perms: PERMS.map((p) => p.key), pinHash: hashPin(pin), active: true });
      db.save();
      loginUser(db.all('users')[0].id);
      render();
    };
  }
}

actions.pickUser = (el) => { authState = { userId: el.dataset.id, pin: '' }; render(); };
actions.pin = (el) => { authState.pin += el.dataset.v; render(); };
actions.pinBack = () => { authState.pin = authState.pin.slice(0, -1); render(); };
actions.pinCancel = () => { authState = { userId: null, pin: '' }; render(); };
actions.pinOk = () => {
  const u = db.get('users', authState.userId);
  if (!u) return;
  if (hashPin(authState.pin) !== u.pinHash) { toast('الرقم السري غلط', 'bad'); authState.pin = ''; render(); return; }
  loginUser(u.id);
  location.hash = '#/dashboard';
  render();
};

/* ---------- boot ---------- */
function boot() {
  db.load();
  restoreSession();
  if (!db.all('users').length) {
    // first run: demo data + demo owner so the link opens into a working app
    if (!db.data.groups.length) {
      seedDemo();
      db.insert('users', { name: 'أ. عمرو فارس', role: 'owner', perms: PERMS.map((p) => p.key), pinHash: hashPin('1234'), active: true, demo: true });
      db.save();
      loginUser(db.all('users')[0].id);
      setTimeout(() => toast('دي بيانات تجريبية — امسحها من الإعدادات ← البيانات'), 900);
    }
  }
  render();
}
window.addEventListener('hashchange', () => render());
window.addEventListener('DOMContentLoaded', boot);

/* ================= screens: dashboard + students ================= */
'use strict';
const screens = {};

/* ---------- dashboard ---------- */
screens.dashboard = {
  title: () => 'لوحة التحكم',
  html() {
    const s = settings();
    const today = localISO();
    const ts = todaySessions();
    const allSt = students().filter((x) => x.status !== 'paused');
    let present = 0, absent = 0, unmarked = 0;
    ts.forEach((x) => { const st = sessionStats(x.id); present += st.present + st.late; absent += st.absent; unmarked += st.unmarked; });
    const running = runningSession();
    const follow = studentsNeedingFollowup().slice(0, 4);
    return `
    <div class="page-title">أهلاً ${esc(currentUser().name || '')}</div>
    <div class="page-sub">${arDate(today)} — نظرة سريعة على السنتر</div>

    ${running ? `<div class="card" style="background:linear-gradient(135deg,#1d4ed8,#2563eb);color:#fff">
        <div style="display:flex;align-items:center;gap:10px">
          <div style="flex:1">
            <div style="font-size:12px;opacity:.85">حصة شغالة دلوقتي</div>
            <div style="font-weight:800;font-size:16px">${esc(groupOf(running.groupId) ? groupOf(running.groupId).name : '')}</div>
            <div style="font-size:12px;opacity:.85">${h12(running.startTime)} — ${h12(running.endTime)}</div>
          </div>
          <a class="btn" style="background:#fff;color:#1d4ed8" href="#/sessions/${running.id}">افتح الحصة</a>
        </div>
      </div>` : ''}

    <div class="stats">
      <div class="stat blue"><span class="ic">${ic('users')}</span><div class="n">${allSt.length}</div><div class="l">طالب مسجّل</div></div>
      <div class="stat blue"><span class="ic">${ic('folder')}</span><div class="n">${activeGroups().length}</div><div class="l">مجموعة شغالة</div></div>
      <div class="stat ok"><span class="ic">${ic('check')}</span><div class="n">${present}</div><div class="l">حضور النهارده</div></div>
      <div class="stat bad"><span class="ic">${ic('alert')}</span><div class="n">${absent + unmarked}</div><div class="l">غياب / لسه متسجلش</div></div>
    </div>

    <div class="quick" style="margin-bottom:14px">
      <button data-act="go" data-href="#/students/new"><span class="ic">${ic('plus')}</span>طالب جديد</button>
      <button data-act="go" data-href="#/sessions/new"><span class="ic">${ic('calendar')}</span>حصة جديدة</button>
      <button data-act="go" data-href="#/scan"><span class="ic">${ic('camera')}</span>مسح كارت</button>
      <button data-act="go" data-href="#/cards"><span class="ic">${ic('card')}</span>البطاقات</button>
    </div>

    <div class="section">
      <div class="section-title">حصص النهارده <small>${ts.length} حصة</small></div>
      ${ts.length ? ts.map((x) => {
        const g = groupOf(x.groupId) || { name: '—' };
        const st = sessionStats(x.id);
        const pct = st.total ? Math.round(((st.present + st.late) / st.total) * 100) : 0;
        return `<a class="card tight" href="#/sessions/${x.id}" style="display:block;color:inherit">
          <div style="display:flex;align-items:center;gap:10px">
            <div class="av" style="width:40px;height:40px;border-radius:12px;background:var(--primary-soft);color:var(--primary);display:grid;place-items:center;font-weight:800">${esc(g.code || '؟')}</div>
            <div style="flex:1;min-width:0">
              <div style="font-weight:700;font-size:14.5px">${esc(g.name)}</div>
              <div style="font-size:12px;color:var(--muted)">${h12(x.startTime)} — ${h12(x.endTime)} · ${st.total} طالب</div>
            </div>
            <span class="badge ${x.status === 'closed' ? 'gray' : 'ok'}">${x.status === 'closed' ? 'مقفولة' : 'مفتوحة'}</span>
          </div>
          <div style="height:6px;background:#eef2f9;border-radius:99px;margin-top:10px;overflow:hidden">
            <div style="height:100%;width:${pct}%;background:var(--ok);border-radius:99px"></div>
          </div>
          <div style="display:flex;justify-content:space-between;font-size:11.5px;color:var(--muted);margin-top:6px">
            <span>حضر ${st.present + st.late}</span><span>غاب ${st.absent}</span><span>لسه ${st.unmarked}</span>
          </div>
        </a>`;
      }).join('') : `<div class="card"><div class="empty"><span class="big">${ic('calendar')}</span>مفيش حصص مسجلة النهارده<br><a href="#/sessions/new">اعمل حصة جديدة</a></div></div>`}
    </div>

    ${follow.length ? `<div class="section">
      <div class="section-title">تحتاج متابعة <small><a href="#/students">كل الطلاب</a></small></div>
      <div class="list">${follow.map((s) => `<a class="row" href="#/students/${s.id}">
        <div class="av">${esc(initials(s.name))}</div>
        <div class="grow"><div class="t">${esc(s.name)}</div><div class="s">${esc(s.reason)}</div></div>
        <span class="badge bad">متابعة</span>
      </a>`).join('')}</div>
    </div>` : ''}

    <div class="footer-note">${esc(s.centerName)} — ${esc(s.academicYear || '')}<br>النسخة التجريبية — المرحلة الأولى</div>`;
  },
  mount() {}
};

function studentsNeedingFollowup() {
  const out = [];
  students().forEach((s) => {
    const recs = attendance().filter((a) => a.studentId === s.id).sort((a, b) => (b.at || '').localeCompare(a.at || ''));
    if (recs.length >= 2 && recs[0].status === 'absent' && recs[1].status === 'absent') {
      out.push({ id: s.id, name: s.name, reason: 'غايب حصتين ورا بعض' });
    }
  });
  return out;
}

/* ---------- students list ---------- */
let studentFilter = { q: '', groupId: '' };

screens.students = {
  title: () => 'الطلاب',
  perm: 'students',
  html() {
    const gs = activeGroups();
    const total = students().length;
    return `
    <div class="page-title">الطلاب</div>
    <div class="page-sub">تسجيل الطلاب والبحث عنهم وإدارة مجموعاتهم — ${total} طالب</div>
    <div class="search">
      <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.4"><circle cx="11" cy="11" r="7"/><path d="M20 20l-3.5-3.5"/></svg>
      <input class="input" id="st-q" placeholder="ابحث بالاسم أو الكود أو رقم الموبايل" value="${esc(studentFilter.q)}">
    </div>
    <div class="chips" id="st-chips">
      <button class="chip ${studentFilter.groupId === '' ? 'on' : ''}" data-act="stFilter" data-id="">كل المجموعات</button>
      ${gs.map((g) => `<button class="chip ${studentFilter.groupId === g.id ? 'on' : ''}" data-act="stFilter" data-id="${g.id}">${esc(g.name)} (${groupStudents(g.id).length})</button>`).join('')}
    </div>
    <div class="btnrow" style="margin-bottom:12px">
      <a class="btn" href="#/students/new">${ic('plus')} تسجيل طالب جديد</a>
      <button class="btn line" data-act="pasteStudents">${ic('clipboard')} لصق من Excel</button>
    </div>
    <div id="st-list">${studentListHTML()}</div>`;
  },
  mount() {
    const q = $('#st-q');
    if (q) q.addEventListener('input', () => { studentFilter.q = q.value; const box = $('#st-list'); if (box) box.innerHTML = studentListHTML(); });
  }
};

function studentListHTML() {
  const q = studentFilter.q.trim().toLowerCase();
  let list = students().filter((s) => s.status !== 'paused');
  if (studentFilter.groupId) list = list.filter((s) => s.groupId === studentFilter.groupId);
  if (q) list = list.filter((s) => (s.name || '').toLowerCase().includes(q) || String(s.code || '').toLowerCase().includes(q) || String(s.phone || '').includes(q) || String(s.parentPhone || '').includes(q));
  list.sort((a, b) => a.name.localeCompare(b.name, 'ar'));
  if (!list.length) return `<div class="card"><div class="empty"><span class="big">${ic('search')}</span>مفيش طالب مطابق<br><a href="#/students/new">سجّل طالب جديد</a></div></div>`;
  return `<div class="list">${list.slice(0, 300).map((s) => {
    const g = groupOf(s.groupId);
    return `<a class="row" href="#/students/${s.id}">
      <div class="av">${esc(initials(s.name))}</div>
      <div class="grow">
        <div class="t">${esc(s.name)}</div>
        <div class="s">${esc(g ? g.name : 'بدون مجموعة')} · <span class="code-pill mono">${esc(s.code)}</span></div>
      </div>
      <div class="end">${esc(s.parentPhone || s.phone || '')}</div>
    </a>`;
  }).join('')}</div>
  <div class="footer-note">${list.length} طالب</div>`;
}

actions.stFilter = (el) => { studentFilter.groupId = el.dataset.id; render(); };
actions.go = (el) => { location.hash = el.dataset.href; };

/* ---------- student form (new / edit) ---------- */
screens.studentForm = {
  title: (r) => (r.id === 'new' ? 'تسجيل طالب جديد' : 'تعديل بيانات الطالب'),
  perm: 'students',
  html(r) {
    const edit = r.id !== 'new';
    const st = edit ? db.get('students', r.id) : null;
    if (edit && !st) return `<div class="card"><div class="empty">الطالب مش موجود</div></div>`;
    const gs = activeGroups();
    const gid = st ? st.groupId : (studentFilter.groupId || (gs[0] ? gs[0].id : ''));
    return `
    <div class="page-title">${edit ? 'تعديل بيانات الطالب' : 'تسجيل طالب جديد'}</div>
    <div class="page-sub">${edit ? 'عدّل البيانات واحفظ' : 'الكود بيتولد تلقائي — أول رقم فاضي في المجموعة'}</div>
    <form class="card" id="st-form">
      <div class="field"><label>المجموعة *</label>
        <select class="input" id="f-group">
          ${gs.map((g) => `<option value="${g.id}" ${g.id === gid ? 'selected' : ''}>${esc(g.name)} — ${esc(g.grade || '')}</option>`).join('')}
        </select>
      </div>
      <div class="field"><label>كود الطالب (تلقائي)</label><input class="input mono" id="f-code" value="${esc(st ? st.code : nextStudentCode(gid))}" readonly style="background:#f8fafc"></div>
      <div class="field"><label>اسم الطالب بالكامل *</label><input class="input" id="f-name" value="${esc(st ? st.name : '')}" placeholder="مثال: أحمد محمود سيد"></div>
      <div class="grid2">
        <div class="field"><label>موبايل الطالب</label><input class="input mono" id="f-phone" inputmode="tel" value="${esc(st ? st.phone || '' : '')}"></div>
        <div class="field"><label>المدرسة</label><input class="input" id="f-school" value="${esc(st ? st.school || '' : '')}"></div>
      </div>
      <div class="field"><label>اسم ولي الأمر</label><input class="input" id="f-parent" value="${esc(st ? st.parentName || '' : '')}"></div>
      <div class="field"><label>هاتف ولي الأمر (واتساب)</label><input class="input mono" id="f-parentphone" inputmode="tel" value="${esc(st ? st.parentPhone || '' : '')}"></div>
      <div class="grid2">
        <div class="field"><label>خصم شهري ثابت (ج.م)</label><input class="input mono" id="f-discount" inputmode="numeric" value="${esc(st ? st.discount || 0 : 0)}"></div>
        <div class="field"><label>سبب الخصم / الإعفاء</label><input class="input" id="f-discount-reason" value="${esc(st ? st.discountReason || '' : '')}" placeholder="أخوات / إعفاء"></div>
      </div>
      <div class="grid2">
        <div class="field"><label>باقي الشهر الحالي (ج.م)</label><input class="input mono" id="f-partial" inputmode="numeric" value="${esc(st ? st.partialMonth || 0 : 0)}"></div>
        <div class="field"><label>شهور مدفوعة مقدماً</label><input class="input mono" id="f-prepaid" inputmode="numeric" value="${esc(st ? st.prepaidMonths || 0 : 0)}"></div>
      </div>
      <div class="field"><label>الحالة</label><select class="input" id="f-status">
        <option value="active" ${!st || st.status !== 'paused' ? 'selected' : ''}>منتظم</option>
        <option value="paused" ${st && st.status === 'paused' ? 'selected' : ''}>موقوف مؤقتاً</option>
        <option value="left" ${st && st.status === 'left' ? 'selected' : ''}>غادر السنتر</option>
      </select></div>
      <div class="field"><label>ملاحظات</label><textarea class="input" id="f-notes" placeholder="أي ملاحظات عن الطالب">${esc(st ? st.notes || '' : '')}</textarea></div>
      <div class="hint blue" style="margin-bottom:12px">مستحق أول شهر وبيانات الفلوس هتتضاف في المرحلة التانية (الفلوس والإيصالات).</div>
      <div class="form-actions">
        <button class="btn" type="submit">${edit ? 'حفظ التعديلات' : 'تسجيل الطالب'}</button>
        <a class="btn ghost" href="${edit ? '#/students/' + st.id : '#/students'}">إلغاء</a>
      </div>
    </form>`;
  },
  mount(r) {
    const edit = r.id !== 'new';
    const gsel = $('#f-group');
    if (gsel && !edit) gsel.addEventListener('change', () => { const c = $('#f-code'); if (c) c.value = nextStudentCode(gsel.value); });
    const form = $('#st-form');
    form.addEventListener('submit', (e) => {
      e.preventDefault();
      const name = $('#f-name').value.trim();
      if (!name) return toast('اكتب اسم الطالب', 'bad');
      const payload = {
        groupId: $('#f-group').value, code: $('#f-code').value.trim(), name,
        phone: $('#f-phone').value.trim(), school: $('#f-school').value.trim(),
        parentName: $('#f-parent').value.trim(), parentPhone: $('#f-parentphone').value.trim(),
        discount: num($('#f-discount').value, 0), discountReason: $('#f-discount-reason').value.trim(),
        partialMonth: num($('#f-partial').value, 0), prepaidMonths: num($('#f-prepaid').value, 0),
        status: $('#f-status').value, notes: $('#f-notes').value.trim()
      };
      if (!edit) {
        const norm = (t) => String(t || '').replace(/[\u0623\u0625\u0622]/g, 'ا').replace(/\u0629/g, 'ه').replace(/\u0649/g, 'ي').replace(/\s+/g, ' ').trim();
        const dup = students().find((s) => norm(s.name) === norm(name) && s.groupId === payload.groupId);
        if (dup) { toast('فيه طالب بنفس الاسم في المجموعة (كود ' + dup.code + ') — راجع الأسماء المتشابهة', 'bad'); return; }
        const st = db.insert('students', payload);
        toast('تم تسجيل ' + st.name + ' — كود ' + st.code, 'ok');
        location.hash = '#/students/' + st.id;
      } else {
        db.update('students', r.id, payload);
        toast('تم حفظ التعديلات', 'ok');
        location.hash = '#/students/' + r.id;
      }
    });
  }
};

/* ---------- student profile ---------- */
screens.studentProfile = {
  title: () => 'ملف الطالب',
  perm: 'students',
  html(r) {
    const s = db.get('students', r.id);
    if (!s) return `<div class="card"><div class="empty">الطالب مش موجود</div></div>`;
    const g = groupOf(s.groupId);
    const st = studentStats(s.id);
    const recs = attendance().filter((a) => a.studentId === s.id).map((a) => ({ a, se: db.get('sessions', a.sessionId) }))
      .filter((x) => x.se).sort((x, y) => (y.se.date || '').localeCompare(x.se.date || '')).slice(0, 6);
    const wa = (s.parentPhone || '').replace(/[^0-9]/g, '').replace(/^0/, '20');
    return `
    <div class="card">
      <div class="profile-head">
        <div class="avatar-lg">${esc(initials(s.name))}</div>
        <div style="flex:1;min-width:0">
          <div class="t">${esc(s.name)}</div>
          <div class="s">${esc(g ? g.name : 'بدون مجموعة')} · <span class="code-pill mono">${esc(s.code)}</span></div>
        </div>
        <span class="badge ${s.status === 'paused' ? 'warn' : 'ok'}">${s.status === 'paused' ? 'موقوف' : 'منتظم'}</span>
      </div>
      <div class="divider"></div>
      <div class="btnrow">
        <a class="btn soft" href="#/students/${s.id}/edit">${ic('edit')} تعديل</a>
        ${wa ? `<a class="btn ok" href="https://wa.me/${wa}" target="_blank">${ic('chat')} واتساب ولي الأمر</a>` : `<span class="btn line" style="opacity:.6">مفيش رقم</span>`}
      </div>
      <div class="btnrow" style="margin-top:8px">
        <a class="btn line" href="#/cards?student=${s.id}">${ic('card')} بطاقة الطالب</a>
        <button class="btn line" data-act="delStudent" data-id="${s.id}">${ic('trash')} حذف</button>
      </div>
    </div>

    <div class="stats">
      <div class="stat ok"><div class="n">${st.present}</div><div class="l">مرات الحضور</div></div>
      <div class="stat bad"><div class="n">${st.absent}</div><div class="l">مرات الغياب</div></div>
    </div>
    <div class="card tight" style="margin-bottom:12px">
      <div style="display:flex;justify-content:space-between;font-size:13px;margin-bottom:6px"><span>نسبة الحضور</span><b>${st.rate}%</b></div>
      <div style="height:8px;background:#eef2f9;border-radius:99px;overflow:hidden"><div style="height:100%;width:${st.rate}%;background:${st.rate >= 75 ? 'var(--ok)' : st.rate >= 50 ? 'var(--warn)' : 'var(--bad)'}"></div></div>
    </div>

    <div class="section">
      <div class="section-title">بيانات الطالب</div>
      <div class="card">
        <div class="kv"><span class="k">موبايل الطالب</span><span class="v mono">${esc(s.phone || '—')}</span></div>
        <div class="kv"><span class="k">ولي الأمر</span><span class="v">${esc(s.parentName || '—')}</span></div>
        <div class="kv"><span class="k">هاتف ولي الأمر</span><span class="v mono">${esc(s.parentPhone || '—')}</span></div>
        <div class="kv"><span class="k">المدرسة</span><span class="v">${esc(s.school || '—')}</span></div>
        <div class="kv"><span class="k">خصم شهري</span><span class="v">${s.discount ? money(s.discount) : '—'}${s.discountReason ? ' — ' + esc(s.discountReason) : ''}</span></div>
        <div class="kv"><span class="k">باقي الشهر الحالي</span><span class="v">${s.partialMonth ? money(s.partialMonth) : '—'}</span></div>
        <div class="kv"><span class="k">شهور مدفوعة مقدماً</span><span class="v">${s.prepaidMonths ? s.prepaidMonths : '—'}</span></div>
        <div class="kv"><span class="k">الاشتراك الشهري</span><span class="v">${g ? money(Math.max(0, num(g.fee) - num(s.discount))) : '—'}</span></div>
        ${s.notes ? `<div class="kv"><span class="k">ملاحظات</span><span class="v">${esc(s.notes)}</span></div>` : ''}
      </div>
    </div>

    <div class="section">
      <div class="section-title">آخر الحصص</div>
      ${recs.length ? `<div class="list">${recs.map(({ a, se }) => {
        const gg = groupOf(se.groupId);
        return `<div class="row">
          <div class="grow"><div class="t">${esc(shortDate(se.date))} · ${esc(gg ? gg.name : '')}</div><div class="s">${h12(se.startTime)}</div></div>
          <span class="badge ${a.status === 'present' ? 'ok' : a.status === 'late' ? 'warn' : 'bad'}">${a.status === 'present' ? 'حضر' : a.status === 'late' ? 'متأخر' : 'غاب'}</span>
        </div>`;
      }).join('')}</div>` : `<div class="card"><div class="empty">مفيش سجل حضور لسه</div></div>`}
    </div>`;
  },
  mount() {}
};

actions.delStudent = (el) => {
  const s = db.get('students', el.dataset.id); if (!s) return;
  if (!confirm(`حذف الطالب ${s.name}؟ سيتم حذف سجل حضوره كمان.`)) return;
  attendance().filter((a) => a.studentId === s.id).forEach((a) => db.remove('attendance', a.id));
  db.remove('students', s.id);
  toast('تم حذف الطالب', 'ok');
  location.hash = '#/students';
};

/* ================= screens: groups ================= */
'use strict';

screens.groups = {
  title: () => 'المجموعات',
  perm: 'groups',
  html() {
    const gs = groups();
    return `
    <div class="page-title">المجموعات</div>
    <div class="page-sub">إضافة وتعديل ومتابعة المجموعات الدراسية — ${gs.length} مجموعة</div>
    <a class="btn block" href="#/groups/new" style="margin-bottom:12px">${ic('plus')} إضافة مجموعة جديدة</a>
    ${gs.length ? gs.map((g) => {
      const n = groupStudents(g.id).length;
      const pct = g.capacity ? Math.min(100, Math.round((n / g.capacity) * 100)) : 0;
      return `<a class="card" href="#/groups/${g.id}" style="display:block;color:inherit">
        <div style="display:flex;align-items:center;gap:10px">
          <div style="width:44px;height:44px;border-radius:13px;background:var(--primary-soft);color:var(--primary);display:grid;place-items:center;font-weight:800">${esc(g.code)}</div>
          <div style="flex:1;min-width:0">
            <div style="font-weight:800;font-size:15px">${esc(g.name)}</div>
            <div style="font-size:12px;color:var(--muted)">${esc(g.grade || '')} · ${esc(g.days ? g.days.join(' و ') : '')}</div>
          </div>
          <span class="badge ${g.active === false ? 'gray' : 'blue'}">${g.active === false ? 'متوقفة' : money(g.fee)}</span>
        </div>
        <div style="display:flex;gap:12px;margin-top:10px;font-size:12px;color:var(--muted)">
          <span>${ic('users')} ${n}${g.capacity ? ' / ' + g.capacity : ''} طالب</span>
          <span>${ic('clock')} ${h12(g.startTime)} — ${h12(g.endTime)}</span>
        </div>
        ${g.capacity ? `<div style="height:6px;background:#eef2f9;border-radius:99px;margin-top:8px;overflow:hidden"><div style="height:100%;width:${pct}%;background:${pct > 90 ? 'var(--bad)' : 'var(--primary)'}"></div></div>` : ''}
      </a>`;
    }).join('') : `<div class="card"><div class="empty"><span class="big">${ic('folder')}</span>مفيش مجموعات لسه</div></div>`}`;
  },
  mount() {}
};

screens.groupForm = {
  title: (r) => (r.id === 'new' ? 'إضافة مجموعة' : 'تعديل المجموعة'),
  perm: 'groups',
  html(r) {
    const edit = r.id !== 'new';
    const g = edit ? db.get('groups', r.id) : null;
    if (edit && !g) return `<div class="card"><div class="empty">المجموعة مش موجودة</div></div>`;
    const days = g ? (g.days || []) : ['السبت', 'الاثنين'];
    return `
    <div class="page-title">${edit ? 'تعديل المجموعة' : 'إضافة مجموعة جديدة'}</div>
    <div class="page-sub">اسم المجموعة وكودها ومواعيدها واشتراكها الشهري</div>
    <form class="card" id="g-form">
      <div class="field"><label>اسم المجموعة *</label><input class="input" id="g-name" value="${esc(g ? g.name : '')}" placeholder="مثال: الثالث الإعدادي — A"></div>
      <div class="grid2">
        <div class="field"><label>الكود (بيبدأ بيه كود الطالب)</label><input class="input mono" id="g-code" value="${esc(g ? g.code : '')}" placeholder="3A"></div>
        <div class="field"><label>الصف الدراسي</label><input class="input" id="g-grade" value="${esc(g ? g.grade || '' : '')}" placeholder="الثالث الإعدادي"></div>
      </div>
      <div class="field"><label>المادة</label><input class="input" id="g-subject" value="${esc(g ? g.subject || 'رياضيات' : 'رياضيات')}"></div>
      <div class="grid2">
        <div class="field"><label>الاشتراك الشهري (ج.م)</label><input class="input mono" id="g-fee" inputmode="numeric" value="${esc(g ? g.fee : 400)}"></div>
        <div class="field"><label>السعة (عدد الطلاب)</label><input class="input mono" id="g-cap" inputmode="numeric" value="${esc(g ? g.capacity || 60 : 60)}"></div>
      </div>
      <div class="field"><label>أيام المجموعة</label>
        <div style="display:flex;flex-wrap:wrap;gap:6px">
          ${AR_DAYS.map((d) => `<label class="chip" style="cursor:pointer">
            <input type="checkbox" value="${d}" ${days.includes(d) ? 'checked' : ''} style="margin-inline-end:4px" class="g-day">${d}
          </label>`).join('')}
        </div>
      </div>
      <div class="grid2">
        <div class="field"><label>وقت البداية</label><input class="input" type="time" id="g-start" value="${esc(g ? g.startTime || '' : '16:00')}"></div>
        <div class="field"><label>وقت النهاية</label><input class="input" type="time" id="g-end" value="${esc(g ? g.endTime || '' : '17:30')}"></div>
      </div>
      <div class="grid2">
        <div class="field"><label>القاعة</label><input class="input" id="g-room" value="${esc(g ? g.room || '' : '')}" placeholder="قاعة 1"></div>
        <div class="field"><label>الحالة</label><select class="input" id="g-active">
          <option value="1" ${!g || g.active !== false ? 'selected' : ''}>شغالة</option>
          <option value="0" ${g && g.active === false ? 'selected' : ''}>متوقفة</option>
        </select></div>
      </div>
      <div class="form-actions">
        <button class="btn" type="submit">${edit ? 'حفظ التعديلات' : 'إضافة المجموعة'}</button>
        <a class="btn ghost" href="${edit ? '#/groups/' + g.id : '#/groups'}">إلغاء</a>
      </div>
    </form>`;
  },
  mount(r) {
    const edit = r.id !== 'new';
    const form = $('#g-form');
    form.addEventListener('submit', (e) => {
      e.preventDefault();
      const name = $('#g-name').value.trim();
      const code = ($('#g-code').value.trim() || 'G').toUpperCase();
      if (!name) return toast('اكتب اسم المجموعة', 'bad');
      const dupCode = groups().find((g) => (g.code || '').toUpperCase() === code && g.id !== r.id);
      if (dupCode) return toast('الكود مستخدم في مجموعة تانية', 'bad');
      const days = $$('.g-day').filter((c) => c.checked).map((c) => c.value);
      const payload = {
        name, code, grade: $('#g-grade').value.trim(), subject: $('#g-subject').value.trim(),
        fee: num($('#g-fee').value, 0), capacity: num($('#g-cap').value, 0),
        days, startTime: $('#g-start').value, endTime: $('#g-end').value,
        room: $('#g-room').value.trim(), active: $('#g-active').value === '1',
        schedule: days.join(' و ')
      };
      if (!edit) { const g = db.insert('groups', payload); toast('تمت إضافة المجموعة', 'ok'); location.hash = '#/groups/' + g.id; }
      else { db.update('groups', r.id, payload); toast('تم حفظ التعديلات', 'ok'); location.hash = '#/groups/' + r.id; }
    });
  }
};

screens.groupDetail = {
  title: () => 'المجموعة',
  perm: 'groups',
  html(r) {
    const g = db.get('groups', r.id);
    if (!g) return `<div class="card"><div class="empty">المجموعة مش موجودة</div></div>`;
    const list = groupStudents(g.id);
    const ss = sessions().filter((s) => s.groupId === g.id).sort((a, b) => (b.date || '').localeCompare(a.date || '')).slice(0, 6);
    return `
    <div class="card">
      <div class="profile-head">
        <div class="avatar-lg">${esc(g.code)}</div>
        <div style="flex:1;min-width:0">
          <div class="t">${esc(g.name)}</div>
          <div class="s">${esc(g.grade || '')} · ${esc(g.subject || '')}</div>
        </div>
      </div>
      <div class="divider"></div>
      <div class="kv"><span class="k">المواعيد</span><span class="v">${esc(g.days ? g.days.join(' و ') : '—')}</span></div>
      <div class="kv"><span class="k">الوقت</span><span class="v">${h12(g.startTime)} — ${h12(g.endTime)}</span></div>
      <div class="kv"><span class="k">الاشتراك الشهري</span><span class="v">${money(g.fee)}</span></div>
      <div class="kv"><span class="k">عدد الطلاب</span><span class="v">${list.length}${g.capacity ? ' / ' + g.capacity : ''}</span></div>
      <div class="kv"><span class="k">القاعة</span><span class="v">${esc(g.room || '—')}</span></div>
      <div class="btnrow" style="margin-top:12px">
        <a class="btn soft" href="#/groups/${g.id}/edit">${ic('edit')} تعديل</a>
        <a class="btn line" href="#/sessions/new?group=${g.id}">${ic('calendar')} حصة جديدة</a>
        <a class="btn line" href="#/cards?group=${g.id}">${ic('card')} بطاقات</a>
        <button class="btn line" data-act="delGroup" data-id="${g.id}">${ic('trash')}</button>
      </div>
    </div>

    <div class="section">
      <div class="section-title">طلاب المجموعة <small>${list.length} طالب</small></div>
      ${list.length ? `<div class="list">${list.map((s) => `<a class="row" href="#/students/${s.id}">
        <div class="av">${esc(initials(s.name))}</div>
        <div class="grow"><div class="t">${esc(s.name)}</div><div class="s"><span class="code-pill mono">${esc(s.code)}</span> · ${esc(s.parentPhone || '')}</div></div>
      </a>`).join('')}</div>` : `<div class="card"><div class="empty">مفيش طلاب في المجموعة دي<br><a href="#/students/new">سجّل طالب</a></div></div>`}
    </div>

    <div class="section">
      <div class="section-title">آخر الحصص</div>
      ${ss.length ? `<div class="list">${ss.map((s) => {
        const st = sessionStats(s.id);
        return `<a class="row" href="#/sessions/${s.id}">
          <div class="grow"><div class="t">${esc(shortDate(s.date))} — ${dayName(s.date)}</div><div class="s">حضر ${st.present + st.late} · غاب ${st.absent} · لسه ${st.unmarked}</div></div>
          <span class="badge ${s.status === 'closed' ? 'gray' : 'ok'}">${s.status === 'closed' ? 'مقفولة' : 'مفتوحة'}</span>
        </a>`;
      }).join('')}</div>` : `<div class="card"><div class="empty">مفيش حصص لسه</div></div>`}
    </div>`;
  },
  mount() {}
};

actions.delGroup = (el) => {
  const g = db.get('groups', el.dataset.id); if (!g) return;
  const n = groupStudents(g.id).length;
  if (!confirm(`حذف مجموعة "${g.name}"؟ ${n ? 'الطلاب هيفضلوا في النظام بدون مجموعة.' : ''}`)) return;
  db.remove('groups', g.id);
  toast('تم حذف المجموعة', 'ok');
  location.hash = '#/groups';
};

/* ---------- paste from Excel ---------- */
actions.pasteStudents = () => {
  const gs = activeGroups();
  if (!gs.length) return toast('اعمل مجموعة الأول', 'bad');
  const box = document.createElement('div');
  box.innerHTML = `
    <div style="padding:6px 0">
      <div class="hint blue" style="margin-bottom:10px">من Excel: علّم الأعمدة (الاسم، الموبايل، ولي الأمر، هاتف ولي الأمر) وانسخ، والصق هنا. كل طالب في سطر.</div>
      <div class="field"><label>المجموعة</label><select class="input" id="p-group">${gs.map((g) => `<option value="${g.id}">${esc(g.name)}</option>`).join('')}</select></div>
      <div class="field"><label>الصق البيانات</label><textarea class="input mono" id="p-text" rows="7" placeholder="أحمد محمود	01012345678	محمود سيد	01198765432"></textarea></div>
      <div class="btnrow"><button class="btn" id="p-go">استيراد</button><button class="btn ghost" id="p-cancel">إلغاء</button></div>
    </div>`;
  openModal(box);
  $('#p-cancel').onclick = closeModal;
  $('#p-go').onclick = () => {
    const gid = $('#p-group').value;
    const lines = $('#p-text').value.split('\n').map((l) => l.trim()).filter(Boolean);
    let n = 0;
    lines.forEach((line) => {
      const cells = line.split(/\t|,|;/).map((c) => c.trim());
      const name = cells[0];
      if (!name || /^اسم/.test(name)) return;
      db.insert('students', {
        groupId: gid, code: nextStudentCode(gid), name,
        phone: cells[1] || '', parentName: cells[2] || '', parentPhone: cells[3] || '',
        school: '', discount: 0, status: 'active', notes: ''
      });
      n++;
    });
    closeModal();
    toast(n ? `تم استيراد ${n} طالب` : 'مفيش بيانات صالحة', n ? 'ok' : 'bad');
    render();
  };
};

/* ================= screens: sessions + attendance ================= */
'use strict';

let sessionFilter = { date: null };

screens.sessions = {
  title: () => 'الحصص',
  perm: 'sessions',
  html() {
    const date = sessionFilter.date || localISO();
    const list = sessions().filter((s) => s.date === date).sort((a, b) => (a.startTime || '').localeCompare(b.startTime || ''));
    const upcoming = sessions().filter((s) => s.date > localISO()).sort((a, b) => (a.date + a.startTime).localeCompare(b.date + b.startTime)).slice(0, 5);
    return `
    <div class="page-title">الحصص والحضور</div>
    <div class="page-sub">إنشاء الحصص ومتابعة الحضور والغياب</div>
    <a class="btn block" href="#/sessions/new" style="margin-bottom:12px">${ic('plus')} حصة جديدة</a>

    <div class="card tight" style="display:flex;align-items:center;gap:8px">
      <button class="iconbtn" style="background:#eef2f9;color:#334155" data-act="dayShift" data-v="-1">‹</button>
      <div style="flex:1;text-align:center">
        <div style="font-weight:800;font-size:14px">${arDate(date)}</div>
        <div style="font-size:11.5px;color:var(--muted)">${shortDate(date)}</div>
      </div>
      <button class="iconbtn" style="background:#eef2f9;color:#334155" data-act="dayShift" data-v="1">›</button>
      <button class="btn xs line" data-act="dayToday">النهارده</button>
    </div>

    <div class="section">
      <div class="section-title">حصص اليوم <small>${list.length}</small></div>
      ${list.length ? list.map((s) => {
        const g = groupOf(s.groupId) || { name: '—' };
        const st = sessionStats(s.id);
        return `<a class="card" href="#/sessions/${s.id}" style="display:block;color:inherit">
          <div style="display:flex;align-items:center;gap:10px">
            <div style="width:42px;height:42px;border-radius:12px;background:var(--primary-soft);color:var(--primary);display:grid;place-items:center;font-weight:800">${esc(g.code || '؟')}</div>
            <div style="flex:1;min-width:0">
              <div style="font-weight:800;font-size:14.5px">${esc(g.name)}</div>
              <div style="font-size:12px;color:var(--muted)">${h12(s.startTime)} — ${h12(s.endTime)}${s.topic ? ' · ' + esc(s.topic) : ''}</div>
            </div>
            <span class="badge ${s.status === 'closed' ? 'gray' : 'ok'}">${s.status === 'closed' ? 'مقفولة' : 'مفتوحة'}</span>
          </div>
          <div style="display:flex;gap:8px;margin-top:10px;font-size:12px">
            <span class="badge ok">حضر ${st.present + st.late}</span>
            <span class="badge bad">غاب ${st.absent}</span>
            <span class="badge gray">لسه ${st.unmarked}</span>
          </div>
        </a>`;
      }).join('') : `<div class="card"><div class="empty"><span class="big">${ic('calendar')}</span>مفيش حصص في اليوم ده</div></div>`}
    </div>

    ${upcoming.length ? `<div class="section">
      <div class="section-title">حصص جاية</div>
      <div class="list">${upcoming.map((s) => {
        const g = groupOf(s.groupId) || { name: '—' };
        return `<a class="row" href="#/sessions/${s.id}"><div class="grow"><div class="t">${esc(g.name)}</div><div class="s">${shortDate(s.date)} — ${dayName(s.date)} · ${h12(s.startTime)}</div></div><span class="badge blue">قادمة</span></a>`;
      }).join('')}</div>
    </div>` : ''}`;
  },
  mount() {}
};

actions.dayShift = (el) => { sessionFilter.date = addDays(sessionFilter.date || localISO(), Number(el.dataset.v)); render(); };
actions.dayToday = () => { sessionFilter.date = localISO(); render(); };

screens.sessionForm = {
  title: () => 'حصة جديدة',
  perm: 'sessions',
  html() {
    const gs = activeGroups();
    const q = routeQuery();
    const gid = q.group || (gs[0] ? gs[0].id : '');
    const g = groupOf(gid);
    return `
    <div class="page-title">حصة جديدة</div>
    <div class="page-sub">اختار المجموعة والتاريخ والوقت</div>
    <form class="card" id="s-form">
      <div class="field"><label>المجموعة *</label><select class="input" id="s-group">
        ${gs.map((x) => `<option value="${x.id}" ${x.id === gid ? 'selected' : ''}>${esc(x.name)}</option>`).join('')}
      </select></div>
      <div class="field"><label>تاريخ الحصة</label><input class="input" type="date" id="s-date" value="${localISO()}"></div>
      <div class="grid2">
        <div class="field"><label>وقت البداية</label><input class="input" type="time" id="s-start" value="${esc(g ? g.startTime || '' : '')}"></div>
        <div class="field"><label>وقت النهاية</label><input class="input" type="time" id="s-end" value="${esc(g ? g.endTime || '' : '')}"></div>
      </div>
      <div class="field"><label>موضوع الحصة (اختياري)</label><input class="input" id="s-topic" placeholder="مثال: حل تمارين على المتطابقات"></div>
      <div class="field"><label>رابط الحصة الأونلاين (اختياري)</label><input class="input mono" id="s-link" placeholder="https://zoom.us/j/..." style="direction:ltr;text-align:left"></div>
      <div class="field"><label>ملاحظات</label><textarea class="input" id="s-notes"></textarea></div>
      <div class="hint blue" style="margin-bottom:12px">لو عايز تسجّل متأخرين في نفس الحصة، علم على الخيار ده.</div>
      <label class="chip" style="cursor:pointer;display:inline-flex;margin-bottom:12px"><input type="checkbox" id="s-late" style="margin-inline-end:6px"> تسجيل المتأخرين</label>
      <div class="form-actions">
        <button class="btn" type="submit">إنشاء الحصة</button>
        <a class="btn ghost" href="#/sessions">إلغاء</a>
      </div>
    </form>`;
  },
  mount() {
    const gsel = $('#s-group');
    gsel.addEventListener('change', () => {
      const g = groupOf(gsel.value);
      if (g) { $('#s-start').value = g.startTime || ''; $('#s-end').value = g.endTime || ''; }
    });
    $('#s-form').addEventListener('submit', (e) => {
      e.preventDefault();
      const gid = $('#s-group').value;
      if (!gid) return toast('اختار المجموعة', 'bad');
      const date = $('#s-date').value || localISO();
      const dup = sessions().find((s) => s.groupId === gid && s.date === date && s.startTime === $('#s-start').value);
      if (dup && !confirm('فيه حصة بنفس المجموعة والوقت في اليوم ده. تعمل واحدة تانية؟')) return;
      const s = db.insert('sessions', {
        groupId: gid, date, startTime: $('#s-start').value, endTime: $('#s-end').value,
        topic: $('#s-topic').value.trim(), notes: $('#s-notes').value.trim(), status: 'open', allowLate: $('#s-late').checked,
        onlineLink: $('#s-link').value.trim()
      });
      toast('تم إنشاء الحصة', 'ok');
      location.hash = '#/sessions/' + s.id;
    });
  }
};

screens.sessionDetail = {
  title: () => 'الحصة',
  perm: 'sessions',
  html(r) {
    const s = r.id === 'today' ? (runningSession() || todaySessions()[0]) : db.get('sessions', r.id);
    if (!s) return `<div class="card"><div class="empty">الحصة مش موجودة</div></div>`;
    const g = groupOf(s.groupId) || { name: '—' };
    const st = sessionStats(s.id);
    const m = attMap(s.id);
    const roster = groupStudents(s.groupId);
    return `
    <div class="card">
      <div style="display:flex;align-items:center;gap:10px">
        <div class="avatar-lg">${esc(g.code || '؟')}</div>
        <div style="flex:1;min-width:0">
          <div class="t" style="font-weight:800;font-size:16px">${esc(g.name)}</div>
          <div class="s" style="font-size:12.5px;color:var(--muted)">${arDate(s.date)} · ${h12(s.startTime)} — ${h12(s.endTime)}</div>
        </div>
        <span class="badge ${s.status === 'closed' ? 'gray' : 'ok'}">${s.status === 'closed' ? 'مقفولة' : 'مفتوحة'}</span>
      </div>
      ${s.topic ? `<div style="margin-top:8px;font-size:13px;color:#334155">${ic('book')} ${esc(s.topic)}</div>` : ''}
      ${s.onlineLink ? `<a href="${esc(s.onlineLink)}" target="_blank" style="display:inline-block;margin-top:8px;font-size:12.5px;font-weight:700">${ic('camera')} رابط الحصة الأونلاين</a>` : ''}
      <div class="btnrow" style="margin-top:12px">
        <a class="btn" href="#/scan?session=${s.id}">${ic('camera')} مسح بالكاميرا</a>
        <button class="btn line" data-act="markAll" data-id="${s.id}" data-v="present">تحضير الكل</button>
      </div>
      <div class="btnrow" style="margin-top:8px">
        ${s.status === 'open'
          ? `<button class="btn warn" data-act="closeSession" data-id="${s.id}">${ic('lock')} قفل الحصة</button>`
          : `<button class="btn line" data-act="reopenSession" data-id="${s.id}">${ic('unlock')} إعادة فتح</button>`}
        <button class="btn line" data-act="delSession" data-id="${s.id}">${ic('trash')} حذف</button>
      </div>
    </div>

    <div class="stats" style="grid-template-columns:repeat(4,1fr)">
      <div class="stat ok" style="padding:10px"><div class="n" style="font-size:20px">${st.present}</div><div class="l" style="font-size:11px">حاضر</div></div>
      <div class="stat warn" style="padding:10px"><div class="n" style="font-size:20px">${st.late}</div><div class="l" style="font-size:11px">متأخر</div></div>
      <div class="stat bad" style="padding:10px"><div class="n" style="font-size:20px">${st.absent}</div><div class="l" style="font-size:11px">غايب</div></div>
      <div class="stat" style="padding:10px"><div class="n" style="font-size:20px">${st.unmarked}</div><div class="l" style="font-size:11px">لسه</div></div>
    </div>

    <div class="search">
      <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.4"><circle cx="11" cy="11" r="7"/><path d="M20 20l-3.5-3.5"/></svg>
      <input class="input" id="a-q" placeholder="ابحث عن طالب في الحصة">
    </div>

    <div class="list" id="att-list">
      ${roster.map((s2) => {
        const rec = m[s2.id];
        const status = rec ? rec.status : '';
        return `<div class="att-row" data-name="${esc(s2.name)}" data-code="${esc(s2.code)}">
          <div class="nm">
            <div class="t">${esc(s2.name)}</div>
            <div class="s"><span class="code-pill mono">${esc(s2.code)}</span>${rec && rec.method === 'qr' ? ` · ${ic('camera')} كارت` : ''}</div>
          </div>
          <div class="tgl" data-sid="${s2.id}">
            <button class="${status === 'present' ? 'on present' : ''}" data-act="setAtt" data-session="${s.id}" data-student="${s2.id}" data-v="present">حاضر</button>
            <button class="${status === 'late' ? 'on late' : ''}" data-act="setAtt" data-session="${s.id}" data-student="${s2.id}" data-v="late">متأخر</button>
            <button class="${status === 'absent' ? 'on absent' : ''}" data-act="setAtt" data-session="${s.id}" data-student="${s2.id}" data-v="absent">غايب</button>
          </div>
        </div>`;
      }).join('') || `<div class="empty">مفيش طلاب في المجموعة دي</div>`}
    </div>
    <div class="footer-note">${roster.length} طالب في المجموعة</div>`;
  },
  mount(r) {
    const q = $('#a-q');
    if (q) q.addEventListener('input', () => {
      const v = q.value.trim().toLowerCase();
      $$('#att-list .att-row').forEach((row) => {
        const ok = !v || row.dataset.name.toLowerCase().includes(v) || row.dataset.code.toLowerCase().includes(v);
        row.style.display = ok ? '' : 'none';
      });
    });
  }
};

actions.setAtt = (el) => {
  const sid = el.dataset.session, stid = el.dataset.student, v = el.dataset.v;
  setAttendance(sid, stid, v, 'manual');
  const wrap = el.closest('.tgl');
  $$('button', wrap).forEach((b) => { b.className = b.dataset.v === v ? 'on ' + v : ''; });
  refreshSessionCounters(sid);
  vibrate(20);
};

function refreshSessionCounters(sid) {
  const st = sessionStats(sid);
  const cards = $$('.stats .stat .n');
  if (cards.length === 4) {
    cards[0].textContent = st.present; cards[1].textContent = st.late;
    cards[2].textContent = st.absent; cards[3].textContent = st.unmarked;
  }
}

actions.markAll = (el) => {
  const sid = el.dataset.id;
  const s = db.get('sessions', sid); if (!s) return;
  const m = attMap(sid);
  groupStudents(s.groupId).forEach((st) => { if (!m[st.id]) setAttendance(sid, st.id, 'present', 'manual'); });
  toast('تم تحضير كل الطلاب', 'ok');
  render();
};

actions.closeSession = (el) => {
  const sid = el.dataset.id;
  const s = db.get('sessions', sid); if (!s) return;
  const m = attMap(sid);
  let n = 0;
  groupStudents(s.groupId).forEach((st) => { if (!m[st.id]) { setAttendance(sid, st.id, 'absent', 'auto'); n++; } });
  db.update('sessions', sid, { status: 'closed', closedAt: new Date().toISOString() });
  toast(n ? `تم قفل الحصة — ${n} طالب اتسجلوا غايبين` : 'تم قفل الحصة', 'ok');
  render();
};
actions.reopenSession = (el) => { db.update('sessions', el.dataset.id, { status: 'open' }); toast('الحصة اتفتحت تاني'); render(); };
actions.delSession = (el) => {
  const sid = el.dataset.id;
  if (!confirm('حذف الحصة وكل سجلات الحضور بتاعتها؟')) return;
  attendance().filter((a) => a.sessionId === sid).forEach((a) => db.remove('attendance', a.id));
  db.remove('sessions', sid);
  toast('تم حذف الحصة', 'ok');
  location.hash = '#/sessions';
};

/* ================= screens: QR scan / kiosk ================= */
'use strict';

let scanState = { stream: null, raf: null, lastCode: '', lastAt: 0, running: false, sessionId: null, log: [] };

screens.scan = {
  title: () => 'وضع المسح',
  perm: 'scan',
  html() {
    const q = routeQuery();
    const ts = todaySessions();
    let sid = q.session || scanState.sessionId || (runningSession() ? runningSession().id : (ts[0] ? ts[0].id : ''));
    scanState.sessionId = sid || null;
    const s = sid ? db.get('sessions', sid) : null;
    const g = s ? groupOf(s.groupId) : null;
    const st = s ? sessionStats(sid) : null;
    return `
    <div class="page-title">وضع المسح</div>
    <div class="page-sub">امسح كارت الطالب بالباركود أو اكتب الكود ودوس Enter</div>

    ${!s ? `<div class="hint red" style="margin-bottom:12px">مفيش حصص مفتوحة دلوقتي. افتح حصة الأول.<br><a href="#/sessions/new">إنشاء حصة جديدة</a></div>` : `
    <div class="card tight" style="margin-bottom:12px">
      <div style="display:flex;align-items:center;gap:8px">
        <div style="flex:1;min-width:0">
          <div style="font-weight:800;font-size:14px">${esc(g ? g.name : '')}</div>
          <div style="font-size:12px;color:var(--muted)">${s ? h12(s.startTime) + ' — ' + h12(s.endTime) : ''} · حضر ${st.present + st.late} من ${st.total}</div>
        </div>
        <select class="input" style="width:auto;padding:8px 10px;font-size:12px" data-act="scanSession">
          ${todaySessions().map((x) => { const gg = groupOf(x.groupId); return `<option value="${x.id}" ${x.id === sid ? 'selected' : ''}>${esc(gg ? gg.name : '')}</option>`; }).join('')}
        </select>
      </div>
    </div>`}

    <div class="scanner" id="scanner">
      <video id="scan-video" playsinline muted></video>
      <div class="frame"></div>
      <div class="idle" id="scan-idle">الكاميرا مقفولة<br><small>دوس "تشغيل الكاميرا"</small></div>
    </div>

    <div class="btnrow" style="margin:12px 0">
      <button class="btn" data-act="camStart" ${!s ? 'disabled' : ''}>${ic('camera')} تشغيل الكاميرا</button>
      <button class="btn line" data-act="camStop">إيقاف</button>
    </div>

    <div class="card">
      <div class="section-title" style="margin-bottom:6px">تسجيل بالكود</div>
      <div style="display:flex;gap:8px">
        <input class="input mono" id="scan-code" placeholder="اكتب كود الطالب (مثال: 3A12)" style="flex:1">
        <button class="btn" style="flex:0 0 auto" data-act="codeSubmit" ${!s ? 'disabled' : ''}>تسجيل</button>
      </div>
      <div class="hint blue" style="margin-top:10px">المسح بيسجّل الحضور على طول. لو الكارت اتقرأ مرتين بسرعة، المسح التاني بيتجاهل.</div>
    </div>

    <div class="card">
      <div class="section-title" style="margin-bottom:6px">أو اختار الطالب من القائمة</div>
      <input class="input" id="scan-pick" placeholder="اكتب اسم الطالب أو كوده" ${!s ? 'disabled' : ''}>
      <div id="scan-pick-list" style="margin-top:8px"></div>
    </div>

    <div class="card" style="padding:0;overflow:hidden">
      <div style="padding:12px 14px 6px" class="section-title">آخر المسحات <small id="scan-count">${scanState.log.length}</small></div>
      <div class="scan-log" id="scan-log">${scanLogHTML()}</div>
    </div>`;
  },
  mount() {
    const inp = $('#scan-code');
    if (inp) {
      inp.addEventListener('keydown', (e) => {
        if (e.key === 'Enter') { e.preventDefault(); actions.codeSubmit(); }
      });
      setTimeout(() => { try { inp.focus({ preventScroll: true }); } catch (e) { inp.focus(); } }, 250);
    }
    const pick = $('#scan-pick');
    if (pick) {
      const renderPick = () => {
        const v = pick.value.trim().toLowerCase();
        const sid = scanState.sessionId;
        const ss = sid ? db.get('sessions', sid) : null;
        const box = $('#scan-pick-list');
        if (!box || !ss) return;
        if (!v) { box.innerHTML = ''; return; }
        const list = groupStudents(ss.groupId).filter((x) => x.name.toLowerCase().includes(v) || String(x.code).toLowerCase().includes(v)).slice(0, 8);
        box.innerHTML = list.length ? list.map((x) => {
          const rec = attendance().find((a) => a.sessionId === sid && a.studentId === x.id);
          return `<div class="scan-item" data-act="pickStudent" data-id="${x.id}" style="cursor:pointer">
            <div class="t">${esc(x.name)}</div>
            <span class="code-pill mono">${esc(x.code)}</span>
            ${rec ? `<span class="badge ok">${rec.status === 'present' ? 'حاضر' : rec.status === 'late' ? 'متأخر' : 'غايب'}</span>` : `<span class="badge gray">لسه</span>`}
          </div>`;
        }).join('') : `<div class="empty" style="padding:12px">مفيش طالب بالاسم ده في المجموعة</div>`;
      };
      pick.addEventListener('input', renderPick);
    }
    // auto start camera if a session exists
    if (scanState.sessionId && !scanState.running) setTimeout(() => actions.camStart(), 400);
  }
};

function scanLogHTML() {
  if (!scanState.log.length) return `<div class="empty" style="padding:18px">مفيش مسحات لسه في الجلسة دي</div>`;
  return scanState.log.slice(0, 20).map((x) => `<div class="scan-item">
    <span style="font-size:16px">${x.dup ? ic('alert') : ic('check')}</span>
    <div class="t">${esc(x.name)}</div>
    <span class="code-pill mono">${esc(x.code)}</span>
    <span style="font-size:11px;color:var(--muted)">${esc(x.time)}</span>
  </div>`).join('');
}

actions.scanSession = (el) => {
  scanState.sessionId = el.value;
  stopScanner();
  scanState.log = [];
  render();
};

actions.camStart = async () => {
  if (!scanState.sessionId) return toast('اختار حصة الأول', 'bad');
  const video = $('#scan-video');
  if (!video) return;
  try {
    const stream = await navigator.mediaDevices.getUserMedia({ video: { facingMode: { ideal: 'environment' }, width: { ideal: 1280 } }, audio: false });
    scanState.stream = stream;
    video.srcObject = stream;
    await video.play();
    const idle = $('#scan-idle'); if (idle) idle.style.display = 'none';
    scanState.running = true;
    loopScan();
  } catch (err) {
    toast('مش قادر أفتح الكاميرا: ' + (err && err.message ? err.message : 'رفض الإذن'), 'bad');
    const idle = $('#scan-idle');
    if (idle) idle.innerHTML = 'الكاميرا مش شغالة<br><small>اسمح بالكاميرا من إعدادات المتصفح أو استخدم الكود</small>';
  }
};

actions.camStop = () => { stopScanner(); toast('الكاميرا اتقفلت'); };

function stopScanner() {
  scanState.running = false;
  if (scanState.raf) { cancelAnimationFrame(scanState.raf); scanState.raf = null; }
  if (scanState.stream) { scanState.stream.getTracks().forEach((t) => t.stop()); scanState.stream = null; }
  const idle = $('#scan-idle'); if (idle) idle.style.display = '';
}
window.addEventListener('hashchange', () => { if (scanState.running) stopScanner(); });

let scanCanvas = null, scanCtx = null, lastScanTs = 0;

function loopScan() {
  if (!scanState.running) return;
  scanState.raf = requestAnimationFrame(loopScan);
  const now = performance.now();
  if (now - lastScanTs < 120) return;
  lastScanTs = now;
  const video = $('#scan-video');
  if (!video || video.readyState < 2) return;
  if (typeof jsQR !== 'function') return;
  if (!scanCanvas) { scanCanvas = document.createElement('canvas'); scanCtx = scanCanvas.getContext('2d', { willReadFrequently: true }); }
  const w = 480;
  const h = Math.round((video.videoHeight || 640) * (w / (video.videoWidth || 480)));
  scanCanvas.width = w; scanCanvas.height = h;
  scanCtx.drawImage(video, 0, 0, w, h);
  let img;
  try { img = scanCtx.getImageData(0, 0, w, h); } catch (e) { return; }
  const res = jsQR(img.data, w, h, { inversionAttempts: 'dontInvert' });
  if (res && res.data) handleScannedCode(res.data);
}

function handleScannedCode(raw) {
  const code = String(raw || '').trim().toUpperCase();
  if (!code) return;
  const now = Date.now();
  if (code === scanState.lastCode && now - scanState.lastAt < 2500) return;
  scanState.lastCode = code; scanState.lastAt = now;
  registerByCode(code, 'qr');
}

actions.codeSubmit = () => {
  const inp = $('#scan-code');
  if (!inp) return;
  const code = inp.value.trim();
  if (!code) return;
  inp.value = '';
  registerByCode(code.toUpperCase(), 'manual');
  try { inp.focus({ preventScroll: true }); } catch (e) { inp.focus(); }
};

function registerByCode(code, method) {
  const sid = scanState.sessionId;
  const s = sid ? db.get('sessions', sid) : null;
  if (!s) return toast('اختار حصة الأول', 'bad');
  const st = studentByCode(code);
  if (!st) { beep('bad'); toast('الكود مش معروف: ' + code, 'bad'); return; }
  if (st.groupId !== s.groupId) {
    const g = groupOf(st.groupId);
    beep('bad'); toast(`${st.name} مش في المجموعة دي (هو في ${g ? g.name : 'مجموعة تانية'})`, 'bad'); return;
  }
  const existing = attendance().find((a) => a.sessionId === sid && a.studentId === st.id);
  const dup = existing && existing.status !== 'absent';
  setAttendance(sid, st.id, 'present', method);
  scanState.log.unshift({ name: st.name, code: st.code, dup: !!dup, time: nowHM() });
  const logEl = $('#scan-log');
  if (logEl) logEl.innerHTML = scanLogHTML();
  const cnt = $('#scan-count'); if (cnt) cnt.textContent = scanState.log.length;
  refreshScanHeader(sid);
  if (dup) { beep('warn'); toast(`${st.name} — اتسجل قبل كده`, 'bad'); vibrate([40, 60, 40]); }
  else { beep('ok'); toast(st.name, 'ok'); vibrate(50); }
}

actions.pickStudent = (el) => {
  const st = db.get('students', el.dataset.id);
  if (!st) return;
  const sid = scanState.sessionId;
  if (!sid) return toast('اختار حصة الأول', 'bad');
  const existing = attendance().find((a) => a.sessionId === sid && a.studentId === st.id);
  const dup = existing && existing.status !== 'absent';
  setAttendance(sid, st.id, 'present', 'manual');
  scanState.log.unshift({ name: st.name, code: st.code, dup: !!dup, time: nowHM() });
  const logEl = $('#scan-log'); if (logEl) logEl.innerHTML = scanLogHTML();
  const cnt = $('#scan-count'); if (cnt) cnt.textContent = scanState.log.length;
  refreshScanHeader(sid);
  const pick = $('#scan-pick');
  if (pick) { pick.value = ''; }
  const box = $('#scan-pick-list'); if (box) box.innerHTML = '';
  beep(dup ? 'warn' : 'ok');
  toast(dup ? st.name + ' — اتسجل قبل كده' : 'تم تسجيل ' + st.name, dup ? 'bad' : 'ok');
};

function refreshScanHeader(sid) {
  const st = sessionStats(sid);
  const el = $('.card.tight [style*="font-size:12px"]');
  if (el && el.textContent.includes('حضر')) {
    const s = db.get('sessions', sid);
    el.textContent = `${h12(s.startTime)} — ${h12(s.endTime)} · حضر ${st.present + st.late} من ${st.total}`;
  }
}

function beep(kind) {
  try {
    const AC = window.AudioContext || window.webkitAudioContext;
    if (!AC) return;
    if (!beep.ctx) beep.ctx = new AC();
    const ctx = beep.ctx;
    const o = ctx.createOscillator(); const g = ctx.createGain();
    o.connect(g); g.connect(ctx.destination);
    o.type = 'sine';
    o.frequency.value = kind === 'ok' ? 880 : kind === 'warn' ? 620 : 300;
    g.gain.value = 0.08;
    o.start();
    o.stop(ctx.currentTime + (kind === 'bad' ? 0.28 : 0.12));
  } catch (e) {}
}

/* ================= screens: cards + printing ================= */
'use strict';

let cardSel = new Set();
let cardGroup = '';

screens.cards = {
  title: () => 'بطاقات الطلاب',
  perm: 'cards',
  html() {
    const q = routeQuery();
    if (q.group) cardGroup = q.group;
    if (q.student) cardSel = new Set([q.student]);
    const gs = activeGroups();
    let list = students().filter((s) => s.status !== 'paused');
    if (cardGroup) list = list.filter((s) => s.groupId === cardGroup);
    list.sort((a, b) => String(a.code).localeCompare(String(b.code), 'en', { numeric: true }));
    const sel = students().filter((s) => cardSel.has(s.id));
    return `
    <div class="page-title">بطاقات الطلاب ونظام الباركود</div>
    <div class="page-sub">اطبع بطاقات QR للطلاب — الكارت هو اللي بيتقرأ بالكاميرا في الحضور</div>

    <div class="card">
      <div class="field"><label>المجموعة</label>
        <select class="input" data-act="cardGroup">
          <option value="">كل المجموعات</option>
          ${gs.map((g) => `<option value="${g.id}" ${cardGroup === g.id ? 'selected' : ''}>${esc(g.name)}</option>`).join('')}
        </select>
      </div>
      <div class="search" style="margin:0">
        <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.4"><circle cx="11" cy="11" r="7"/><path d="M20 20l-3.5-3.5"/></svg>
        <input class="input" id="c-q" placeholder="دور باسم الطالب أو الكود">
      </div>
    </div>

    <div class="card tight" style="display:flex;align-items:center;gap:8px">
      <div style="flex:1;font-size:13px;font-weight:700">محدد: <span id="c-count">${sel.length}</span> طالب</div>
      <button class="btn xs line" data-act="cardAll">حدد الظاهر</button>
      <button class="btn xs line" data-act="cardClear">مسح التحديد</button>
    </div>

    <div class="list" id="c-list" style="margin-bottom:12px">
      ${list.map((s) => `<label class="row" style="cursor:pointer">
        <input type="checkbox" class="c-pick" value="${s.id}" ${cardSel.has(s.id) ? 'checked' : ''} style="width:20px;height:20px;accent-color:#1d4ed8">
        <div class="grow"><div class="t">${esc(s.name)}</div><div class="s"><span class="code-pill mono">${esc(s.code)}</span> · ${esc((groupOf(s.groupId) || {}).name || '')}</div></div>
      </label>`).join('') || `<div class="empty">مفيش طلاب</div>`}
    </div>

    <div class="btnrow" style="margin-bottom:14px">
      <button class="btn" data-act="printCards">${ic('printer')} اطبع البطاقات المحددة</button>
    </div>

    ${sel.length ? `<div class="section">
      <div class="section-title">معاينة البطاقات</div>
      <div class="card-preview">${sel.slice(0, 12).map((s) => cardHTML(s, false)).join('')}</div>
      ${sel.length > 12 ? `<div class="footer-note">معاينة أول 12 بطاقة — المطبوع فيه كل المحدد</div>` : ''}
    </div>` : `<div class="hint blue">علّم على الطلاب اللي عايز بطاقاتهم. مناسب للطلاب الجدد أو الكروت الضايعة.</div>`}`;
  },
  mount() {
    const rq = routeQuery();
    if (rq.print) setTimeout(() => { if (rq.print === 'all') actions.printAll(); else actions.printCards(); }, 400);
    $$('.c-pick').forEach((cb) => cb.addEventListener('change', () => {
      if (cb.checked) cardSel.add(cb.value); else cardSel.delete(cb.value);
      const c = $('#c-count'); if (c) c.textContent = cardSel.size;
    }));
    const q = $('#c-q');
    if (q) q.addEventListener('input', () => {
      const v = q.value.trim().toLowerCase();
      $$('#c-list .row').forEach((row) => {
        const txt = row.textContent.toLowerCase();
        row.style.display = !v || txt.includes(v) ? '' : 'none';
      });
    });
  }
};

function qrSVG(code, size) {
  try {
    const qr = qrcode(0, 'M');
    qr.addData(String(code));
    qr.make();
    return qr.createSvgTag({ cellSize: 3, margin: 0, scalable: true });
  } catch (e) { return ''; }
}

function cardHTML(s, forPrint) {
  const g = groupOf(s.groupId);
  const cls = forPrint ? 'p-card' : 'student-card';
  return `<div class="${cls}">
    <div class="qr">${qrSVG(s.code)}</div>
    <div class="info">
      <div class="cname">${esc(settings().centerName)}</div>
      <div class="sname">${esc(s.name)}</div>
      <div class="scode">${esc(s.code)}</div>
      <div class="sgrp">${esc(g ? g.name : '')}</div>
    </div>
  </div>`;
}

actions.cardGroup = (el) => { cardGroup = el.value; render(); };
actions.cardClear = () => { cardSel = new Set(); render(); };
actions.cardAll = () => {
  $$('.c-pick').forEach((cb) => { const row = cb.closest('.row'); if (row && row.style.display !== 'none') cardSel.add(cb.value); });
  render();
};
actions.printAll = () => {
  const gs = activeGroups();
  let list = students().filter((s) => s.status !== 'paused');
  if (cardGroup) list = list.filter((s) => s.groupId === cardGroup);
  if (!list.length) return toast('مفيش طلاب', 'bad');
  cardSel = new Set(list.map((s) => s.id));
  actions.printCards();
};
actions.printCards = () => {
  const sel = students().filter((s) => cardSel.has(s.id));
  if (!sel.length) return toast('اختار طلاب الأول', 'bad');
  const perPage = 10;
  let html = '';
  for (let i = 0; i < sel.length; i += perPage) {
    html += `<div class="p-sheet">${sel.slice(i, i + perPage).map((s) => cardHTML(s, true)).join('')}</div>`;
  }
  const area = $('#print-area');
  area.innerHTML = html;
  setTimeout(() => window.print(), 120);
};

/* ================= screens: settings / users / data + helpers ================= */
'use strict';

function routeQuery() {
  const h = location.hash || '';
  const i = h.indexOf('?');
  const out = {};
  if (i < 0) return out;
  h.slice(i + 1).split('&').forEach((kv) => { const [k, v] = kv.split('='); if (k) out[decodeURIComponent(k)] = decodeURIComponent(v || ''); });
  return out;
}

function openModal(node) {
  let bg = $('#modal-bg');
  if (!bg) {
    bg = document.createElement('div');
    bg.id = 'modal-bg';
    bg.style.cssText = 'position:fixed;inset:0;background:rgba(15,23,42,.5);z-index:100;display:flex;align-items:flex-end;justify-content:center';
    bg.innerHTML = '<div id="modal-box" style="background:#fff;width:100%;max-width:520px;border-radius:20px 20px 0 0;padding:16px;max-height:90vh;overflow:auto"></div>';
    document.body.appendChild(bg);
  }
  bg.style.display = 'flex';
  $('#modal-box').innerHTML = '';
  $('#modal-box').appendChild(node);
}
function closeModal() { const bg = $('#modal-bg'); if (bg) bg.style.display = 'none'; }

/* ---------- settings ---------- */
screens.settings = {
  title: () => 'الإعدادات',
  perm: 'settings',
  html() {
    const s = settings();
    return `
    <div class="page-title">إعدادات السنتر</div>
    <div class="page-sub">هوية السنتر اللي بتظهر على البطاقات والشاشات</div>
    <form class="card" id="set-form">
      <div class="field"><label>اسم السنتر</label><input class="input" id="s-name" value="${esc(s.centerName)}"></div>
      <div class="field"><label>وصف قصير</label><input class="input" id="s-tag" value="${esc(s.tagline || '')}" placeholder="للدروس الخصوصية — أ. عمرو فارس"></div>
      <div class="grid2">
        <div class="field"><label>الحرف على الشعار</label><input class="input" id="s-ini" maxlength="2" value="${esc(s.brandInitial || 'ف')}"></div>
        <div class="field"><label>السنة الدراسية</label><input class="input" id="s-year" value="${esc(s.academicYear || '')}" placeholder="2026/2027"></div>
      </div>
      <div class="field"><label>تليفون السنتر</label><input class="input mono" id="s-phone" inputmode="tel" value="${esc(s.phone || '')}"></div>
      <div class="field"><label>العنوان</label><input class="input" id="s-addr" value="${esc(s.address || '')}"></div>
      <button class="btn block" type="submit">حفظ الإعدادات</button>
    </form>

    <div class="card">
      <div class="section-title">المراحل القادمة</div>
      <div class="kv"><span class="k">2 — الفلوس</span><span class="v">تحصيل شهري · إيصالات · متأخرات · خصم الأخوات</span></div>
      <div class="kv"><span class="k">3 — الامتحانات</span><span class="v">درجات · تقارير · لوحة شرف</span></div>
      <div class="kv"><span class="k">4 — البوابة والرسايل</span><span class="v">بوابة ولي الأمر · واتساب</span></div>
      <div class="kv"><span class="k">5 — التشغيل</span><span class="v">مخزون · مصروفات · مرتبات · صلاحيات كاملة</span></div>
    </div>

    <div class="card">
      <div class="section-title">الحساب</div>
      <div class="kv"><span class="k">المستخدم الحالي</span><span class="v">${esc(currentUser().name)}</span></div>
      <div class="kv"><span class="k">الدور</span><span class="v">${currentUser().role === 'owner' ? 'المدير' : 'مساعد'}</span></div>
      <button class="btn line block" style="margin-top:10px" data-act="changePin">${ic('key')} تغيير الرقم السري</button>
      <button class="btn ghost block" style="margin-top:8px" data-act="logout">تسجيل الخروج</button>
    </div>

    <div class="footer-note">${esc(s.centerName)} — نسخة المرحلة الأولى (طلاب · مجموعات · حصص · حضور · بطاقات)</div>`;
  },
  mount() {
    $('#set-form').addEventListener('submit', (e) => {
      e.preventDefault();
      db.data.settings.centerName = $('#s-name').value.trim() || 'السنتر';
      db.data.settings.tagline = $('#s-tag').value.trim();
      db.data.settings.brandInitial = $('#s-ini').value.trim() || 'ف';
      db.data.settings.academicYear = $('#s-year').value.trim();
      db.data.settings.phone = $('#s-phone').value.trim();
      db.data.settings.address = $('#s-addr').value.trim();
      db.save(); toast('تم حفظ الإعدادات', 'ok'); render();
    });
  }
};

/* ---------- users & permissions ---------- */
screens.users = {
  title: () => 'المستخدمين والصلاحيات',
  perm: 'users',
  html() {
    const us = db.all('users');
    return `
    <div class="page-title">المستخدمين والصلاحيات</div>
    <div class="page-sub">كل مساعد بيدخل بحسابه وبشوف اللي انت تسمح بيه بس</div>
    <div class="list" style="margin-bottom:12px">
      ${us.map((u) => `<div class="row">
        <div class="av">${esc(initials(u.name))}</div>
        <div class="grow">
          <div class="t">${esc(u.name)}</div>
          <div class="s">${u.role === 'owner' ? 'مدير — كل الصلاحيات' : (u.perms || []).map((p) => (PERMS.find((x) => x.key === p) || {}).label).filter(Boolean).join(' · ') || 'بدون صلاحيات'}</div>
        </div>
        ${u.role === 'owner' ? `<span class="badge blue">مدير</span>` : `<button class="btn xs line" data-act="delUser" data-id="${u.id}">حذف</button>`}
      </div>`).join('')}
    </div>
    <button class="btn block" data-act="addUser">${ic('plus')} إضافة مساعد</button>
    <div class="hint blue" style="margin-top:12px">الصلاحيات هنا بتتحكم في الشاشات اللي المساعد بيشوفها على الجهاز ده. الحماية الكاملة على السيرفر (Firebase rules) بتتضاف في المرحلة الخامسة.</div>`;
  },
  mount() {}
};

actions.addUser = () => {
  const box = document.createElement('div');
  box.innerHTML = `
    <div class="section-title">إضافة مساعد</div>
    <div class="field"><label>الاسم</label><input class="input" id="u-name" placeholder="مثال: أ. سارة"></div>
    <div class="field"><label>رقم سري</label><input class="input mono" id="u-pin" inputmode="numeric" placeholder="4 أرقام"></div>
    <div class="field"><label>الصلاحيات</label>
      <div style="display:flex;flex-wrap:wrap;gap:6px">
        ${PERMS.map((p) => `<label class="chip" style="cursor:pointer"><input type="checkbox" class="u-perm" value="${p.key}" style="margin-inline-end:5px" ${['students', 'sessions', 'scan'].includes(p.key) ? 'checked' : ''}>${p.label}</label>`).join('')}
      </div>
    </div>
    <div class="btnrow" style="margin-top:12px"><button class="btn" id="u-save">حفظ</button><button class="btn ghost" id="u-cancel">إلغاء</button></div>`;
  openModal(box);
  $('#u-cancel').onclick = closeModal;
  $('#u-save').onclick = () => {
    const name = $('#u-name').value.trim();
    const pin = $('#u-pin').value.trim();
    if (!name) return toast('اكتب الاسم', 'bad');
    if (pin.length < 4) return toast('الرقم السري 4 أرقام على الأقل', 'bad');
    const perms = $$('.u-perm').filter((c) => c.checked).map((c) => c.value);
    db.insert('users', { name, role: 'assistant', perms, pinHash: hashPin(pin), active: true });
    closeModal(); toast('تمت إضافة المساعد', 'ok'); render();
  };
};

actions.delUser = (el) => {  const u = db.get('users', el.dataset.id);
  if (!u || u.role === 'owner') return;
  if (!confirm('حذف حساب ' + u.name + '؟')) return;
  db.remove('users', u.id); toast('تم الحذف', 'ok'); render();
};

/* ---------- data / backup ---------- */
screens.data = {
  title: () => 'النسخ الاحتياطي',
  perm: 'data',
  html() {
    const d = db.data;
    return `
    <div class="page-title">النسخ الاحتياطي والبيانات</div>
    <div class="page-sub">البيانات محفوظة على الجهاز ده. نزّل نسخة كل فترة للأمان</div>
    <div class="card">
      <div class="kv"><span class="k">الطلاب</span><span class="v">${d.students.length}</span></div>
      <div class="kv"><span class="k">المجموعات</span><span class="v">${d.groups.length}</span></div>
      <div class="kv"><span class="k">الحصص</span><span class="v">${d.sessions.length}</span></div>
      <div class="kv"><span class="k">سجلات الحضور</span><span class="v">${d.attendance.length}</span></div>
    </div>
    <div class="card">
      <div class="section-title">نسخة احتياطية</div>
      <div class="btnrow">
        <button class="btn" data-act="exportJSON">${ic('download')} تنزيل نسخة (JSON)</button>
        <button class="btn line" data-act="importJSON">${ic('upload')} استرجاع نسخة</button>
      </div>
      <input type="file" id="import-file" accept=".json,application/json" class="hidden">
    </div>
    <div class="card">
      <div class="section-title">بيانات تجريبية</div>
      <div class="hint" style="margin-bottom:10px">عشان تجرب المنصة أو تعرضها، تقدر تحمّل بيانات تجريبية (4 مجموعات و24 طالب وحصص). ده بيمسح البيانات الحالية.</div>
      <div class="btnrow">
        <button class="btn warn" data-act="loadDemo">تحميل بيانات تجريبية</button>
        <button class="btn bad" data-act="wipe">مسح كل البيانات</button>
      </div>
    </div>
    <div class="hint blue">لوحة Firebase للمزامنة بين الموبايل والكمبيوتر بتتربط في الخطوة الجاية — دلوقتي البيانات على الجهاز ومعاها نسخة احتياطية.</div>`;
  },
  mount() {
    const f = $('#import-file');
    if (f) f.addEventListener('change', () => {
      const file = f.files[0]; if (!file) return;
      const rd = new FileReader();
      rd.onload = () => {
        try {
          const obj = JSON.parse(rd.result);
          if (!obj || !Array.isArray(obj.students)) throw new Error('bad');
          if (!confirm('استرجاع النسخة هيستبدل البيانات الحالية. تكمل؟')) return;
          db.data = Object.assign(blankDB(), obj);
          db.save(); toast('تم استرجاع النسخة', 'ok'); render();
        } catch (e) { toast('الملف مش صالح', 'bad'); }
      };
      rd.readAsText(file);
    });
  }
};

منصة إدارة السنتر — التطبيق في index.html
