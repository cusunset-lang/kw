[Урок_частицы_интерактив.html](https://github.com/user-attachments/files/26886532/_._index.html)

<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>は・が・を・に・で — Интерактивный урок</title>
<style>
@import url('https://fonts.googleapis.com/css2?family=Noto+Sans+JP:wght@300;400;700&family=Fraunces:ital,wght@0,600;0,900;1,600&family=DM+Sans:wght@300;400;500;600&display=swap');

:root {
  --bg:     #f7f3ee;
  --ink:    #1c1c2e;
  --card:   #ffffff;
  --red:    #c0392b;
  --blue:   #2471a3;
  --green:  #1e8449;
  --orange: #ca6f1e;
  --purple: #7d3c98;
  --gold:   #b7860b;
  --muted:  #7f8c8d;
  --border: #e0dbd4;
  --shadow: 0 4px 20px rgba(28,28,46,0.10);
}

* { box-sizing: border-box; margin: 0; padding: 0; }
html { scroll-behavior: smooth; }
body {
  font-family: 'DM Sans', sans-serif;
  background: var(--bg);
  color: var(--ink);
  min-height: 100vh;
  overflow: hidden;
}

/* ── Топбар ─────────────────────────────────── */
#bar {
  position: fixed; top: 0; left: 0; right: 0; z-index: 200;
  height: 52px;
  background: var(--ink);
  display: flex; align-items: center;
  padding: 0 20px; gap: 16px;
  border-bottom: 3px solid var(--gold);
}
#bar-title { color: #f0d080; font-size: 11px; letter-spacing: 3px; text-transform: uppercase; flex: 1; }
#bar-dots  { display: flex; gap: 5px; }
.bdot {
  width: 9px; height: 9px; border-radius: 50%;
  background: rgba(255,255,255,0.2); cursor: pointer;
  border: none; transition: all .3s;
}
.bdot.on { background: #f0d080; transform: scale(1.4); }
.bdot:hover { background: rgba(240,208,128,0.5); }
#bar-prog {
  width: 120px; height: 5px; background: rgba(255,255,255,0.1);
  border-radius: 3px; overflow: hidden;
}
#bar-fill { height: 100%; background: #f0d080; width: 11.1%; transition: width .4s; border-radius: 3px; }
#bar-page { color: rgba(255,255,255,0.4); font-size: 11px; min-width: 32px; text-align: right; }

/* ── Слайды ─────────────────────────────────── */
.slide {
  position: fixed; inset: 0; padding-top: 52px;
  display: flex; align-items: center; justify-content: center;
  opacity: 0; pointer-events: none;
  transition: opacity .4s ease;
  overflow-y: auto;
}
.slide.on { opacity: 1; pointer-events: all; }

/* ── Стрелки ────────────────────────────────── */
.arr {
  position: fixed; top: 50%; transform: translateY(-50%);
  z-index: 100; width: 38px; height: 38px; border-radius: 50%;
  background: rgba(28,28,46,0.08); border: 1px solid var(--border);
  color: var(--ink); font-size: 16px; cursor: pointer; transition: all .25s;
  display: flex; align-items: center; justify-content: center;
}
.arr:hover { background: var(--ink); color: #f0d080; border-color: var(--ink); }
#ap { left: 10px; }
#an { right: 10px; }

/* ── Переиспользуемые стили ──────────────────── */
.tag { font-size: 10px; letter-spacing: 3px; text-transform: uppercase; color: var(--muted); display: block; margin-bottom: 8px; }
.h1  { font-family: 'Fraunces', serif; font-size: clamp(26px,4vw,42px); line-height: 1.15; margin-bottom: 6px; }
.h2  { font-family: 'Fraunces', serif; font-size: clamp(20px,3vw,30px); margin-bottom: 6px; }
.sub { color: var(--muted); font-size: 13px; margin-bottom: 22px; }
.card {
  background: var(--card); border: 1px solid var(--border);
  border-radius: 14px; padding: 20px 22px; box-shadow: var(--shadow);
}
@keyframes up { from { opacity:0; transform: translateY(16px); } to { opacity:1; transform: none; } }
.a1 { animation: up .5s .05s both; }
.a2 { animation: up .5s .15s both; }
.a3 { animation: up .5s .28s both; }
.a4 { animation: up .5s .42s both; }

/* ════════════════════════════════════════════
   СЛАЙД 1 — Титульный
════════════════════════════════════════════ */
#s1 { background: var(--ink); }
.t-wrap { text-align: center; padding: 32px 24px; max-width: 680px; }
.t-kana {
  font-family: 'Noto Sans JP', sans-serif;
  font-size: clamp(52px,12vw,100px);
  letter-spacing: 14px; line-height: 1;
  background: linear-gradient(135deg, #f0d080 0%, #e8a050 60%, #f0d080 100%);
  -webkit-background-clip: text; -webkit-text-fill-color: transparent;
  background-clip: text;
}
.t-line { width: 56px; height: 2px; background: rgba(240,208,128,0.4); margin: 18px auto; }
.t-title { font-family: 'Fraunces', serif; font-size: clamp(20px,3.2vw,30px); color: #f0ece0; margin-bottom: 8px; }
.t-sub   { color: rgba(240,236,224,0.45); font-size: 13px; margin-bottom: 28px; }
.t-badges { display: flex; gap: 10px; justify-content: center; flex-wrap: wrap; }
.badge {
  background: rgba(240,208,128,0.12);
  border: 1px solid rgba(240,208,128,0.3);
  color: #f0d080; padding: 5px 16px;
  border-radius: 20px; font-size: 12px;
}

/* ════════════════════════════════════════════
   СЛАЙД 2 — Карта
════════════════════════════════════════════ */
#s2 { background: var(--bg); }
.map-wrap { width: min(840px,94vw); }
.map-grid { display: grid; grid-template-columns: repeat(3,1fr); gap: 12px; }
.mc {
  background: var(--card); border: 1px solid var(--border);
  border-radius: 12px; padding: 18px 16px;
  border-left: 4px solid #b7860b;
  box-shadow: var(--shadow); transition: transform .22s;
}
.mc:hover { transform: translateY(-3px); }
.mc.red  { border-left-color: var(--red); }
.mc.blue { border-left-color: var(--blue); }
.mc-n { font-size: 10px; letter-spacing: 2px; color: var(--muted); text-transform: uppercase; margin-bottom: 6px; }
.mc-t { font-size: 14px; font-weight: 600; margin-bottom: 4px; }
.mc-d { font-size: 12px; color: var(--muted); line-height: 1.5; }

/* ════════════════════════════════════════════
   СЛАЙД 3 — Разминка: кликабельные карточки
════════════════════════════════════════════ */
#s3 { background: var(--bg); }
.w-wrap { width: min(780px,94vw); }
.w-grid { display: grid; grid-template-columns: repeat(3,1fr); gap: 12px; margin-top: 4px; }
.wcard {
  background: var(--card); border: 1px solid var(--border);
  border-radius: 12px; padding: 20px; cursor: pointer;
  transition: all .28s; text-align: center;
  box-shadow: var(--shadow);
}
.wcard:hover { transform: translateY(-4px); box-shadow: 0 8px 28px rgba(28,28,46,0.14); }
.wcard.done  { background: #edfaf5; border-color: #7dcea0; cursor: default; }
.wcard.done:hover { transform: none; }
.wc-char { font-family: 'Noto Sans JP', sans-serif; font-size: 44px; line-height: 1.1; margin-bottom: 8px; }
.wc-hint { font-size: 12px; color: var(--muted); }
.wc-ans  { font-size: 13px; color: var(--green); font-weight: 500; display: none; margin-top: 6px; }
.wcard.done .wc-hint { display: none; }
.wcard.done .wc-ans  { display: block; }
.w-tip {
  margin-top: 16px; padding: 12px 16px;
  background: #fef9ec; border: 1px solid #f0d080;
  border-radius: 8px; font-size: 13px; color: var(--gold);
  display: none;
}
.w-tip.show { display: block; animation: up .3s both; }

/* ════════════════════════════════════════════
   СЛАЙД 4 — Объяснение: вкладки
════════════════════════════════════════════ */
#s4 { background: var(--bg); }
.ex-wrap { width: min(860px,95vw); }
.ptabs { display: flex; gap: 0; border-radius: 10px 10px 0 0; overflow: hidden; }
.ptab {
  flex: 1; padding: 12px 6px; text-align: center;
  background: rgba(28,28,46,0.06); color: var(--muted);
  font-size: 13px; font-weight: 500; cursor: pointer;
  border: none; border-bottom: 2px solid transparent;
  transition: all .22s; font-family: 'DM Sans',sans-serif;
}
.ptab:hover  { background: rgba(28,28,46,0.1); color: var(--ink); }
.ptab.on { background: var(--card); color: var(--ink); border-bottom-color: var(--gold); font-weight: 600; }
.ppanel {
  background: var(--card); border: 1px solid var(--border);
  border-top: none; border-radius: 0 0 12px 12px;
  padding: 22px 26px; display: none; min-height: 270px;
  box-shadow: var(--shadow);
}
.ppanel.on { display: block; animation: up .28s both; }
.pp-row { display: flex; align-items: baseline; gap: 12px; margin-bottom: 12px; }
.pp-c { font-family: 'Noto Sans JP', sans-serif; font-size: 54px; line-height: 1; }
.pp-name { font-size: 14px; color: var(--muted); }
.pp-fns { display: grid; grid-template-columns: 1fr 1fr; gap: 10px; margin-bottom: 16px; }
.pp-fn {
  background: #f8f5f0; border-radius: 8px; padding: 10px 12px;
  border-left: 3px solid var(--gold);
}
.pp-fl { font-size: 10px; letter-spacing: 1px; text-transform: uppercase; color: var(--muted); margin-bottom: 3px; }
.pp-ft { font-size: 13px; }
.pp-exs { display: flex; flex-direction: column; gap: 8px; }
.pp-ex {
  display: flex; align-items: center; gap: 10px;
  background: #f8f5f0; border-radius: 8px; padding: 9px 12px;
}
.pp-jp  { font-family: 'Noto Sans JP', sans-serif; font-size: 15px; min-width: 200px; }
.pp-jp .hl { color: var(--red); font-weight: 700; }
.pp-ru  { font-size: 12px; color: var(--muted); }

/* ════════════════════════════════════════════
   СЛАЙД 5 — に vs で (drag-and-drop)
════════════════════════════════════════════ */
#s5 { background: var(--bg); }
.dd-wrap { width: min(820px,94vw); }
.dd-intro { font-size: 13px; color: var(--muted); margin-bottom: 16px; }
.dd-cols { display: grid; grid-template-columns: 1fr 1fr; gap: 16px; margin-bottom: 16px; }
.dd-zone {
  background: var(--card); border: 2px dashed var(--border);
  border-radius: 12px; min-height: 180px; padding: 14px;
  transition: border-color .25s, background .25s;
}
.dd-zone.over { border-color: var(--gold); background: #fef9ec; }
.dz-head {
  font-family: 'Noto Sans JP', sans-serif; font-size: 26px;
  font-weight: 700; text-align: center; margin-bottom: 6px;
}
.dz-rule { font-size: 11px; color: var(--muted); text-align: center; margin-bottom: 10px; border-bottom: 1px solid var(--border); padding-bottom: 8px; }
.dz-cards { display: flex; flex-direction: column; gap: 6px; min-height: 80px; }
.dd-pool { display: flex; flex-wrap: wrap; gap: 8px; }
.dcard {
  font-family: 'Noto Sans JP', sans-serif; font-size: 13px;
  padding: 8px 14px; background: var(--card);
  border: 1px solid var(--border); border-radius: 8px;
  cursor: grab; user-select: none; transition: all .2s;
  box-shadow: 0 2px 6px rgba(28,28,46,.08);
}
.dcard:hover { transform: scale(1.04); box-shadow: 0 4px 12px rgba(28,28,46,.14); }
.dcard.dragging { opacity: .45; transform: scale(1.07); }
.dcard.correct { background: #edfaf5; border-color: #7dcea0; color: var(--green); }
.dcard.wrong   { background: #fdedec; border-color: #e9967a; color: var(--red); }
.dd-check {
  background: var(--ink); color: #f0d080; border: none;
  padding: 10px 26px; border-radius: 8px; font-size: 13px; font-weight: 600;
  cursor: pointer; transition: all .22s;
}
.dd-check:hover { background: #2c2c42; }
.dd-reset {
  background: transparent; color: var(--muted); border: 1px solid var(--border);
  padding: 10px 22px; border-radius: 8px; font-size: 13px;
  cursor: pointer; transition: all .22s; margin-left: 8px;
}
.dd-reset:hover { background: var(--border); color: var(--ink); }
.dd-fb { font-size: 13px; margin-top: 10px; min-height: 20px; }
.dd-fb.ok  { color: var(--green); }
.dd-fb.err { color: var(--red); }

/* ════════════════════════════════════════════
   СЛАЙД 6 — Квиз с таймером
════════════════════════════════════════════ */
#s6 { background: var(--bg); }
.qz-wrap { width: min(800px,95vw); }
.qz-meta { display: flex; align-items: center; gap: 12px; margin-bottom: 18px; }
.qz-sc   { font-size: 13px; color: var(--muted); }
.qz-sc b { color: var(--ink); font-weight: 600; }
.qt-track { flex: 1; height: 5px; background: var(--border); border-radius: 3px; overflow: hidden; }
.qt-fill  { height: 100%; background: var(--gold); border-radius: 3px; transition: width .4s; }
.qz-timer {
  font-size: 22px; font-weight: 700; min-width: 36px; text-align: right;
  transition: color .3s;
}
.qz-timer.warn { color: var(--red); }
.qz-box {
  background: var(--card); border: 1px solid var(--border);
  border-radius: 14px; padding: 26px 28px; text-align: center;
  margin-bottom: 16px; box-shadow: var(--shadow);
}
.qz-n   { font-size: 11px; letter-spacing: 2px; color: var(--muted); text-transform: uppercase; margin-bottom: 10px; }
.qz-s   { font-family: 'Noto Sans JP', sans-serif; font-size: clamp(17px,3vw,25px); line-height: 1.9; }
.qz-blank {
  display: inline-block; width: 60px; height: 3px;
  background: var(--ink); opacity: .25; vertical-align: middle; margin: 0 5px; border-radius: 2px;
}
.qz-tr  { font-size: 13px; color: var(--muted); font-style: italic; margin-top: 8px; }
.qz-opts { display: flex; gap: 10px; justify-content: center; flex-wrap: wrap; }
.qopt {
  font-family: 'Noto Sans JP', sans-serif; font-size: 22px; font-weight: 700;
  width: 64px; height: 64px; border-radius: 50%;
  background: var(--card); border: 2px solid var(--border);
  color: var(--ink); cursor: pointer; transition: all .22s;
  box-shadow: 0 2px 8px rgba(28,28,46,.08);
}
.qopt:hover  { border-color: var(--gold); color: var(--gold); transform: scale(1.12); }
.qopt.ok  { background: #edfaf5; border-color: #7dcea0; color: var(--green); }
.qopt.err { background: #fdedec; border-color: #e9967a; color: var(--red);   }
.qopt:disabled { cursor: not-allowed; }
.qz-fb { font-size: 13px; text-align: center; margin-top: 10px; min-height: 18px; }
.qz-fb.ok  { color: var(--green); }
.qz-fb.err { color: var(--red); }
.qz-nav { display: flex; justify-content: center; gap: 10px; margin-top: 12px; }
.qnxt { background: var(--ink); color: #f0d080; border: none; padding: 10px 26px; border-radius: 8px; font-size: 13px; font-weight: 600; cursor: pointer; display: none; }
.qnxt:hover { background: #2c2c42; }
.qreset { background: transparent; color: var(--muted); border: 1px solid var(--border); padding: 10px 22px; border-radius: 8px; font-size: 13px; cursor: pointer; }
.qreset:hover { background: var(--border); color: var(--ink); }

/* ════════════════════════════════════════════
   СЛАЙД 7 — Scramble (перетаскивание)
════════════════════════════════════════════ */
#s7 { background: var(--bg); }
.sc-wrap { width: min(800px,95vw); }
.sc-c   { font-size: 12px; color: var(--muted); margin-bottom: 8px; letter-spacing: 1px; }
.sc-tr  { font-size: 13px; color: var(--muted); font-style: italic; margin-bottom: 14px; }
.sc-lbl { font-size: 10px; letter-spacing: 2px; text-transform: uppercase; color: var(--muted); margin-bottom: 8px; }
.sc-board {
  background: var(--card); border: 2px dashed var(--border);
  border-radius: 10px; min-height: 62px; padding: 12px 14px;
  display: flex; flex-wrap: wrap; gap: 8px; align-items: center;
  margin-bottom: 12px; transition: border-color .25s;
}
.sc-board.over { border-color: var(--gold); background: #fef9ec; }
.sc-pool { display: flex; flex-wrap: wrap; gap: 8px; margin-bottom: 14px; min-height: 44px; }
.sc-hint { font-size: 13px; color: var(--border); font-style: italic; }
.tok {
  font-family: 'Noto Sans JP', sans-serif; font-size: 15px;
  padding: 7px 14px; border-radius: 8px; cursor: pointer;
  transition: all .2s; user-select: none; font-weight: 500;
  box-shadow: 0 2px 6px rgba(28,28,46,.08);
}
.tok.pool  { background: var(--card); color: var(--ink); border: 1px solid var(--border); }
.tok.pool:hover  { border-color: var(--gold); color: var(--gold); transform: scale(1.05); }
.tok.board { background: #fef9ec; color: var(--gold); border: 1px solid #e8c060; }
.tok.board:hover { background: #fdedec; border-color: #e9967a; color: var(--red); }
.tok.ptok  { font-size: 18px; font-weight: 700; }
.tok.pool.ptok  { color: var(--purple); border-color: rgba(125,60,152,.35); background: rgba(125,60,152,.05); }
.tok.board.ptok { color: var(--gold); }
.sc-acts { display: flex; gap: 10px; }
.sc-check { background: var(--ink); color: #f0d080; border: none; padding: 10px 24px; border-radius: 8px; font-size: 13px; font-weight: 600; cursor: pointer; }
.sc-check:hover { background: #2c2c42; }
.sc-clear { background: transparent; color: var(--muted); border: 1px solid var(--border); padding: 10px 20px; border-radius: 8px; font-size: 13px; cursor: pointer; }
.sc-clear:hover { background: var(--border); color: var(--ink); }
.sc-nxt   { background: rgba(183,134,11,.12); color: var(--gold); border: 1px solid rgba(183,134,11,.35); padding: 10px 20px; border-radius: 8px; font-size: 13px; cursor: pointer; display: none; }
.sc-nxt:hover { background: rgba(183,134,11,.22); }
.sc-res { font-size: 13px; margin-top: 10px; min-height: 20px; }
.sc-res.ok  { color: var(--green); }
.sc-res.err { color: var(--red); }

/* ════════════════════════════════════════════
   СЛАЙД 8 — Найди ошибку (True/False)
════════════════════════════════════════════ */
#s8 { background: var(--bg); }
.tf-wrap { width: min(780px,94vw); }
.tf-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 12px; margin-top: 8px; }
.tfc {
  background: var(--card); border: 1px solid var(--border);
  border-radius: 12px; padding: 16px 18px; cursor: pointer;
  transition: all .25s; box-shadow: var(--shadow);
}
.tfc:hover { transform: translateY(-2px); box-shadow: 0 6px 22px rgba(28,28,46,.12); }
.tfc.correct { background: #edfaf5; border-color: #7dcea0; cursor: default; }
.tfc.wrong   { background: #fdedec; border-color: #e9967a; cursor: default; }
.tfc-sent { font-family: 'Noto Sans JP', sans-serif; font-size: 15px; margin-bottom: 6px; line-height: 1.7; }
.tfc-sent .hl { font-weight: 700; padding: 0 2px; border-radius: 3px; background: rgba(183,134,11,.15); }
.tfc-part { font-size: 11px; color: var(--muted); }
.tfc-res  { font-size: 12px; font-style: italic; margin-top: 6px; display: none; }
.tfc.correct .tfc-res { display: block; color: var(--green); }
.tfc.wrong   .tfc-res { display: block; color: var(--red); }
.tf-score { margin-top: 14px; font-size: 14px; color: var(--muted); min-height: 20px; }
.tf-score b { color: var(--ink); }

/* ════════════════════════════════════════════
   СЛАЙД 9 — Итог
════════════════════════════════════════════ */
#s9 { background: var(--bg); }
.fin-wrap { width: min(800px,94vw); text-align: center; }
.fin-cards { display: flex; justify-content: center; gap: 10px; flex-wrap: wrap; margin: 20px 0 24px; }
.fcard {
  background: var(--card); border: 1px solid var(--border);
  border-radius: 12px; padding: 14px 16px;
  display: flex; align-items: center; gap: 10px;
  box-shadow: var(--shadow); transition: transform .22s;
}
.fcard:hover { transform: translateY(-3px); }
.fchar { font-family: 'Noto Sans JP', sans-serif; font-size: 28px; font-weight: 700; }
.frule { font-size: 12px; color: var(--muted); text-align: left; max-width: 130px; line-height: 1.5; }
.hw-box {
  background: var(--card); border: 1px solid var(--border);
  border-radius: 12px; padding: 20px 22px; text-align: left;
  border-top: 4px solid var(--gold); box-shadow: var(--shadow);
}
.hw-lbl { font-size: 10px; letter-spacing: 3px; text-transform: uppercase; color: var(--gold); margin-bottom: 12px; }
.hw-list { display: flex; flex-direction: column; gap: 7px; }
.hw-i { font-size: 13px; display: flex; gap: 10px; }
.hw-i::before { content: '→'; color: var(--gold); flex-shrink: 0; }

/* ── Финальный оверлей ──────────────────────── */
.overlay {
  position: fixed; inset: 0; background: rgba(28,28,46,.96);
  display: flex; align-items: center; justify-content: center;
  z-index: 300; opacity: 0; pointer-events: none; transition: opacity .4s;
}
.overlay.show { opacity: 1; pointer-events: all; }
.ov-box { text-align: center; }
.ov-emoji { font-size: 64px; margin-bottom: 12px; display: block; animation: bounce .7s infinite alternate; }
@keyframes bounce { from { transform: translateY(0); } to { transform: translateY(-10px); } }
.ov-score { font-family: 'Fraunces', serif; font-size: 80px; color: #f0d080; line-height: 1; }
.ov-sub   { color: rgba(240,236,224,0.55); font-size: 15px; margin: 10px 0 24px; }
.ov-btn   { background: #f0d080; color: var(--ink); border: none; padding: 12px 30px; border-radius: 8px; font-size: 14px; font-weight: 700; cursor: pointer; }
.ov-btn:hover { background: #f8e09a; }

/* ── Инструкция по drag ─────────────────────── */
.drag-hint { font-size: 11px; color: var(--muted); text-align: center; margin-top: 8px; }
</style>
</head>
<body>

<!-- Топбар -->
<div id="bar">
  <span id="bar-title">は・が・を・に・で · Урок</span>
  <div id="bar-dots"></div>
  <div id="bar-prog"><div id="bar-fill"></div></div>
  <span id="bar-page">1/9</span>
</div>
<button class="arr" id="ap">‹</button>
<button class="arr" id="an">›</button>

<!-- ═══ СЛАЙД 1 ═══ -->
<div class="slide on" id="s1">
  <div class="t-wrap">
    <div class="t-kana a1">は　が　を　に　で</div>
    <div class="t-line a2"></div>
    <div class="t-title a2">Частицы японского языка</div>
    <div class="t-sub a3">Интерактивный урок · A1–A2 · JLPT N5 · Genially</div>
    <div class="t-badges a4">
      <span class="badge">9 слайдов</span>
      <span class="badge">4 интерактивных задания</span>
      <span class="badge">≈ 45 мин</span>
      <span class="badge">Drag & Drop</span>
    </div>
  </div>
</div>

<!-- ═══ СЛАЙД 2 ═══ -->
<div class="slide" id="s2">
  <div class="map-wrap">
    <span class="tag a1">Структура урока</span>
    <div class="h1 a2">Что нас ждёт сегодня</div>
    <div class="map-grid a3">
      <div class="mc"><div class="mc-n">Этап 1 · 5 мин</div><div class="mc-t">Разминка</div><div class="mc-d">Кликни на частицу — узнай её значение</div></div>
      <div class="mc"><div class="mc-n">Этап 2 · 15 мин</div><div class="mc-t">Объяснение</div><div class="mc-d">Интерактивная таблица всех 5 частиц с примерами</div></div>
      <div class="mc red"><div class="mc-n">Этап 3 · 8 мин</div><div class="mc-t">に vs で · Drag & Drop</div><div class="mc-d">Перетащи предложения в правильную колонку</div></div>
      <div class="mc red"><div class="mc-n">Этап 4 · 10 мин</div><div class="mc-t">Квиз с таймером</div><div class="mc-d">Выбери частицу за 15 секунд — 8 вопросов</div></div>
      <div class="mc blue"><div class="mc-n">Этап 5 · 8 мин</div><div class="mc-t">Собери предложение</div><div class="mc-d">Клик по словам для составления фраз</div></div>
      <div class="mc blue"><div class="mc-n">Этап 6 · 5 мин</div><div class="mc-t">Найди ошибку</div><div class="mc-d">Где частица употреблена неверно?</div></div>
    </div>
  </div>
</div>

<!-- ═══ СЛАЙД 3 — Разминка ═══ -->
<div class="slide" id="s3">
  <div class="w-wrap">
    <span class="tag a1">Этап 1 · Разминка</span>
    <div class="h2 a2">Нажмите на каждую частицу!</div>
    <div class="w-grid a3" id="wgrid">
      <div class="wcard" onclick="wrev(this,'Маркер темы\n«Что касается X…»')"><div class="wc-char" style="color:var(--blue)">は</div><div class="wc-hint">Нажмите, чтобы узнать</div><div class="wc-ans"></div></div>
      <div class="wcard" onclick="wrev(this,'Подлежащее\nКто/что действует')"><div class="wc-char" style="color:var(--purple)">が</div><div class="wc-hint">Нажмите, чтобы узнать</div><div class="wc-ans"></div></div>
      <div class="wcard" onclick="wrev(this,'Прямое дополнение\nОбъект действия')"><div class="wc-char" style="color:var(--red)">を</div><div class="wc-hint">Нажмите, чтобы узнать</div><div class="wc-ans"></div></div>
      <div class="wcard" onclick="wrev(this,'Направление, нахождение,\nвремя, адресат')"><div class="wc-char" style="color:var(--gold)">に</div><div class="wc-hint">Нажмите, чтобы узнать</div><div class="wc-ans"></div></div>
      <div class="wcard" onclick="wrev(this,'Место действия,\nсредство, язык')"><div class="wc-char" style="color:var(--green)">で</div><div class="wc-hint">Нажмите, чтобы узнать</div><div class="wc-ans"></div></div>
      <div class="wcard" onclick="wrev(this,'Бонус! В японском\nоколо 188 частиц 😲')"><div class="wc-char" style="color:var(--muted)">？</div><div class="wc-hint">Сколько частиц в японском?</div><div class="wc-ans"></div></div>
    </div>
    <div class="w-tip" id="wtip">💡 Частицы всегда идут <strong>после</strong> слова, к которому относятся — это главное отличие от русских предлогов!</div>
  </div>
</div>

<!-- ═══ СЛАЙД 4 — Объяснение ═══ -->
<div class="slide" id="s4">
  <div class="ex-wrap">
    <span class="tag a1">Этап 2 · Объяснение</span>
    <div class="h2 a2" style="margin-bottom:14px">Выберите частицу для изучения</div>
    <div class="ptabs a3">
      <button class="ptab on" onclick="ptab('は',this)">は</button>
      <button class="ptab"    onclick="ptab('が',this)">が</button>
      <button class="ptab"    onclick="ptab('を',this)">を</button>
      <button class="ptab"    onclick="ptab('に',this)">に</button>
      <button class="ptab"    onclick="ptab('で',this)">で</button>
    </div>
    <div id="pp-は" class="ppanel on">
      <div class="pp-row"><span class="pp-c" style="color:var(--blue)">は</span><span class="pp-name">Маркер темы</span></div>
      <div class="pp-fns">
        <div class="pp-fn"><div class="pp-fl">Функция 1</div><div class="pp-ft">Обозначает тему: «Что касается X…»</div></div>
        <div class="pp-fn"><div class="pp-fl">Функция 2</div><div class="pp-ft">Противопоставление: A は…, B は…</div></div>
      </div>
      <div class="pp-exs">
        <div class="pp-ex"><span class="pp-jp">わたし<span class="hl">は</span>がくせいです。</span><span class="pp-ru">Я — студент.</span></div>
        <div class="pp-ex"><span class="pp-jp">すし<span class="hl">は</span>すきです。さしみ<span class="hl">は</span>きらいです。</span><span class="pp-ru">Суши люблю, сасими нет.</span></div>
      </div>
    </div>
    <div id="pp-が" class="ppanel">
      <div class="pp-row"><span class="pp-c" style="color:var(--purple)">が</span><span class="pp-name">Маркер подлежащего</span></div>
      <div class="pp-fns">
        <div class="pp-fn"><div class="pp-fl">Функция 1</div><div class="pp-ft">Кто/что действует (при вопросе «кто?»)</div></div>
        <div class="pp-fn"><div class="pp-fl">Функция 2</div><div class="pp-ft">Объект желания/умения: が好き、がわかる</div></div>
      </div>
      <div class="pp-exs">
        <div class="pp-ex"><span class="pp-jp">だれ<span class="hl">が</span>きましたか。</span><span class="pp-ru">Кто пришёл?</span></div>
        <div class="pp-ex"><span class="pp-jp">にほんご<span class="hl">が</span>わかります。</span><span class="pp-ru">Понимаю японский.</span></div>
      </div>
    </div>
    <div id="pp-を" class="ppanel">
      <div class="pp-row"><span class="pp-c" style="color:var(--red)">を</span><span class="pp-name">Прямое дополнение</span></div>
      <div class="pp-fns">
        <div class="pp-fn"><div class="pp-fl">Функция 1</div><div class="pp-ft">Объект действия (что? кого?)</div></div>
        <div class="pp-fn"><div class="pp-fl">Функция 2</div><div class="pp-ft">Пространство, по которому движутся</div></div>
      </div>
      <div class="pp-exs">
        <div class="pp-ex"><span class="pp-jp">ほん<span class="hl">を</span>よみます。</span><span class="pp-ru">Читаю книгу.</span></div>
        <div class="pp-ex"><span class="pp-jp">こうえん<span class="hl">を</span>さんぽします。</span><span class="pp-ru">Гуляю по парку.</span></div>
      </div>
    </div>
    <div id="pp-に" class="ppanel">
      <div class="pp-row"><span class="pp-c" style="color:var(--gold)">に</span><span class="pp-name">Направление / нахождение / время</span></div>
      <div class="pp-fns">
        <div class="pp-fn"><div class="pp-fl">Направление</div><div class="pp-ft">がっこう に いきます</div></div>
        <div class="pp-fn"><div class="pp-fl">Нахождение (あります/います)</div><div class="pp-ft">つくえ に ほんが あります</div></div>
        <div class="pp-fn"><div class="pp-fl">Время</div><div class="pp-ft">はちじ に おきます</div></div>
        <div class="pp-fn"><div class="pp-fl">Адресат</div><div class="pp-ft">ともだち に てがみをかく</div></div>
      </div>
      <div class="pp-exs">
        <div class="pp-ex"><span class="pp-jp">がっこう<span class="hl">に</span>いきます。</span><span class="pp-ru">Иду в школу.</span></div>
        <div class="pp-ex"><span class="pp-jp">はちじ<span class="hl">に</span>おきます。</span><span class="pp-ru">Встаю в 8 часов.</span></div>
      </div>
    </div>
    <div id="pp-で" class="ppanel">
      <div class="pp-row"><span class="pp-c" style="color:var(--green)">で</span><span class="pp-name">Место действия / средство</span></div>
      <div class="pp-fns">
        <div class="pp-fn"><div class="pp-fl">Место действия</div><div class="pp-ft">としょかん で べんきょう</div></div>
        <div class="pp-fn"><div class="pp-fl">Транспорт/средство</div><div class="pp-ft">バス で きます</div></div>
        <div class="pp-fn"><div class="pp-fl">Язык</div><div class="pp-ft">にほんご で はなす</div></div>
      </div>
      <div class="pp-exs">
        <div class="pp-ex"><span class="pp-jp">としょかん<span class="hl">で</span>べんきょうします。</span><span class="pp-ru">Учусь в библиотеке.</span></div>
        <div class="pp-ex"><span class="pp-jp">バス<span class="hl">で</span>きます。</span><span class="pp-ru">Приезжаю на автобусе.</span></div>
      </div>
    </div>
  </div>
</div>

<!-- ═══ СЛАЙД 5 — Drag & Drop: に vs で ═══ -->
<div class="slide" id="s5">
  <div class="dd-wrap">
    <span class="tag a1">Этап 3 · Drag & Drop</span>
    <div class="h2 a2">Перетащи предложение в правильную колонку</div>
    <div class="dd-intro a3">Каждое предложение содержит выделенную частицу. Перетащите в колонку に или で.</div>
    <div class="dd-cols a3">
      <div class="dd-zone" id="zone-ni" ondragover="ev.preventDefault();this.classList.add('over')" ondragleave="this.classList.remove('over')" ondrop="dropCard(ev,'に')">
        <div class="dz-head" style="color:var(--gold)">に</div>
        <div class="dz-rule">Место нахождения (あります/います)<br>Направление движения · Время · Адресат</div>
        <div class="dz-cards" id="zone-ni-cards"></div>
      </div>
      <div class="dd-zone" id="zone-de" ondragover="ev.preventDefault();this.classList.add('over')" ondragleave="this.classList.remove('over')" ondrop="dropCard(ev,'で')">
        <div class="dz-head" style="color:var(--green)">で</div>
        <div class="dz-rule">Место совершения действия<br>Средство / транспорт / язык</div>
        <div class="dz-cards" id="zone-de-cards"></div>
      </div>
    </div>
    <div class="dd-pool" id="ddpool"></div>
    <div class="drag-hint a4">💡 Перетащите карточку мышью или нажмите на неё для перемещения</div>
    <div style="margin-top:12px;display:flex;gap:8px;align-items:center">
      <button class="dd-check" onclick="checkDD()">Проверить ✓</button>
      <button class="dd-reset" onclick="resetDD()">Сбросить</button>
      <span class="dd-fb" id="ddfb"></span>
    </div>
  </div>
</div>

<!-- ═══ СЛАЙД 6 — Квиз с таймером ═══ -->
<div class="slide" id="s6">
  <div class="qz-wrap">
    <span class="tag a1">Этап 4 · Квиз</span>
    <div class="h2 a2">Выбери частицу — у тебя 15 секунд!</div>
    <div class="qz-meta a3">
      <span class="qz-sc">Счёт: <b id="qsc">0</b> / <b id="qscT">0</b></span>
      <div class="qt-track"><div class="qt-fill" id="qtf"></div></div>
      <div class="qz-timer" id="qtimer">15</div>
    </div>
    <div class="qz-box a3">
      <div class="qz-n"  id="qzn">Вопрос 1 из 8</div>
      <div class="qz-s"  id="qzs"></div>
      <div class="qz-tr" id="qztr"></div>
    </div>
    <div class="qz-opts" id="qzopts"></div>
    <div class="qz-fb"   id="qzfb"></div>
    <div class="qz-nav">
      <button class="qnxt"   id="qznxt"  onclick="nextQZ()">Следующий →</button>
      <button class="qreset"             onclick="resetQZ()">Начать заново</button>
    </div>
  </div>
</div>

<!-- ═══ СЛАЙД 7 — Scramble ═══ -->
<div class="slide" id="s7">
  <div class="sc-wrap">
    <span class="tag a1">Этап 5 · Собери предложение</span>
    <div class="h2 a2">Нажимай на слова в правильном порядке</div>
    <div class="sc-c"  id="scc">Предложение 1 из 5</div>
    <div class="sc-tr" id="sctr"></div>
    <div class="sc-lbl">Слова:</div>
    <div class="sc-pool"  id="scpool"></div>
    <div class="sc-lbl">Составленное предложение:</div>
    <div class="sc-board" id="scboard"><span class="sc-hint">Нажимайте на слова выше ↑</span></div>
    <div class="sc-acts">
      <button class="sc-check" onclick="checkSC()">Проверить ✓</button>
      <button class="sc-clear" onclick="clearSC()">Очистить</button>
      <button class="sc-nxt"   id="scnxt" onclick="nextSC()">Следующее →</button>
    </div>
    <div class="sc-res" id="scres"></div>
  </div>
</div>

<!-- ═══ СЛАЙД 8 — Найди ошибку ═══ -->
<div class="slide" id="s8">
  <div class="tf-wrap">
    <span class="tag a1">Этап 6 · Найди ошибку</span>
    <div class="h2 a2">Нажмите на предложение с неверной частицей</div>
    <div class="sub a3">4 предложения верные, 4 — с ошибкой. Выделенная частица — под вопросом.</div>
    <div class="tf-grid a3" id="tfgrid"></div>
    <div class="tf-score" id="tfscore"></div>
  </div>
</div>

<!-- ═══ СЛАЙД 9 — Итог ═══ -->
<div class="slide" id="s9">
  <div class="fin-wrap">
    <span class="tag a1">Итог урока</span>
    <div class="h1 a2">Отличная работа!</div>
    <div class="fin-cards a3">
      <div class="fcard"><span class="fchar" style="color:var(--blue)">は</span><span class="frule">Маркер темы, противопоставление</span></div>
      <div class="fcard"><span class="fchar" style="color:var(--purple)">が</span><span class="frule">Подлежащее, объект желания</span></div>
      <div class="fcard"><span class="fchar" style="color:var(--red)">を</span><span class="frule">Прямое дополнение</span></div>
      <div class="fcard"><span class="fchar" style="color:var(--gold)">に</span><span class="frule">Направление, нахождение, время</span></div>
      <div class="fcard"><span class="fchar" style="color:var(--green)">で</span><span class="frule">Место действия, средство</span></div>
    </div>
    <div class="hw-box a4">
      <div class="hw-lbl">Домашнее задание</div>
      <div class="hw-list">
        <div class="hw-i">Quizlet «Частицы N5»: Flashcards + Match + Test (12 карточек)</div>
        <div class="hw-i">LearningApps Cloze Test: вставь частицу в 15 предложений</div>
        <div class="hw-i">Написать 5 предложений о своём дне — использовать все 5 частиц</div>
        <div class="hw-i">Wordwall «Найди ошибку» — 10 предложений (True/False)</div>
      </div>
    </div>
  </div>
</div>

<!-- Оверлей квиза -->
<div class="overlay" id="qov">
  <div class="ov-box">
    <span class="ov-emoji" id="ovemoji">🎉</span>
    <div class="ov-score" id="ovscore"></div>
    <div class="ov-sub">правильных ответов в квизе!</div>
    <button class="ov-btn" onclick="closeOv()">Следующее задание →</button>
  </div>
</div>

<script>
// ════ Навигация ═══════════════════════════════
const TOTAL = 9; let cur = 1;
(function init(){
  const d = document.getElementById('bar-dots');
  for(let i=1;i<=TOTAL;i++){
    const b=document.createElement('button');
    b.className='bdot'+(i===1?' on':'');
    b.onclick=()=>go(i); d.appendChild(b);
  }
})();

function go(n){
  document.getElementById('s'+cur).classList.remove('on');
  document.querySelectorAll('.bdot')[cur-1].classList.remove('on');
  cur=n;
  document.getElementById('s'+cur).classList.add('on');
  document.querySelectorAll('.bdot')[cur-1].classList.add('on');
  document.getElementById('bar-page').textContent=cur+'/'+TOTAL;
  document.getElementById('bar-fill').style.width=(cur/TOTAL*100)+'%';
  if(cur===6 && !qzStarted) startQZ();
}
document.getElementById('ap').onclick=()=>{if(cur>1)go(cur-1);};
document.getElementById('an').onclick=()=>{if(cur<TOTAL)go(cur+1);};
document.addEventListener('keydown',e=>{
  if(e.key==='ArrowRight'||e.key==='ArrowDown'){if(cur<TOTAL)go(cur+1);}
  if(e.key==='ArrowLeft' ||e.key==='ArrowUp')  {if(cur>1)go(cur-1);}
});

// ════ Слайд 3: Разминка ═══════════════════════
let wCnt=0;
function wrev(el,txt){
  if(el.classList.contains('done'))return;
  el.classList.add('done');
  el.querySelector('.wc-ans').textContent=txt;
  wCnt++;
  if(wCnt>=4) document.getElementById('wtip').classList.add('show');
}

// ════ Слайд 4: Вкладки ════════════════════════
function ptab(char,btn){
  document.querySelectorAll('.ppanel').forEach(p=>p.classList.remove('on'));
  document.querySelectorAll('.ptab').forEach(b=>b.classList.remove('on'));
  document.getElementById('pp-'+char).classList.add('on');
  btn.classList.add('on');
}

// ════ Слайд 5: Drag & Drop ════════════════════
const ddData = [
  {text:'がっこう に いきます。',    correct:'に', tr:'Иду в школу.'},
  {text:'としょかん で べんきょうします。', correct:'で', tr:'Учусь в библиотеке.'},
  {text:'つくえ に ほんが あります。', correct:'に', tr:'На столе есть книга.'},
  {text:'バス で きます。',           correct:'で', tr:'Приезжаю на автобусе.'},
  {text:'はちじ に おきます。',       correct:'に', tr:'Встаю в 8 часов.'},
  {text:'にほんご で はなします。',   correct:'で', tr:'Говорю по-японски.'},
];
let ddState = {};

function initDD(){
  ddState = {};
  ['ni','de'].forEach(z=>document.getElementById('zone-'+z+'-cards').innerHTML='');
  document.getElementById('ddfb').textContent='';
  document.getElementById('ddfb').className='dd-fb';
  const pool=document.getElementById('ddpool');
  pool.innerHTML='';
  const sh=[...ddData].sort(()=>Math.random()-.5);
  sh.forEach((d,i)=>{
    const id='dd-'+i;
    ddState[id]={correct:d.correct, current:'pool'};
    const el=document.createElement('div');
    el.className='dcard'; el.id=id;
    el.innerHTML=`<span style="font-family:'Noto Sans JP',sans-serif">${d.text}</span><br><small style="color:var(--muted);font-size:11px">${d.tr}</small>`;
    el.draggable=true;
    el.addEventListener('dragstart',ev=>{ev.dataTransfer.setData('id',id);el.classList.add('dragging');});
    el.addEventListener('dragend',()=>el.classList.remove('dragging'));
    el.onclick=()=>toggleDD(id);
    pool.appendChild(el);
  });
}

let ddToggle='に';
function toggleDD(id){
  // мобильный фолбэк: клик переключает между зонами
  const cur=ddState[id].current;
  let next;
  if(cur==='pool') next=ddToggle;
  else if(cur==='に') next='で';
  else next='pool';
  moveDD(id, next);
}

function moveDD(id, zone){
  const el=document.getElementById(id);
  if(zone==='pool'){
    document.getElementById('ddpool').appendChild(el);
    ddState[id].current='pool';
  } else {
    const z=zone==='に'?'zone-ni-cards':'zone-de-cards';
    document.getElementById(z).appendChild(el);
    ddState[id].current=zone;
  }
}

function dropCard(ev, zone){
  ev.preventDefault();
  document.querySelectorAll('.dd-zone').forEach(z=>z.classList.remove('over'));
  const id=ev.dataTransfer.getData('id');
  if(!id)return;
  moveDD(id, zone);
}

function checkDD(){
  let ok=0, total=0;
  Object.entries(ddState).forEach(([id,st])=>{
    const el=document.getElementById(id);
    el.classList.remove('correct','wrong');
    if(st.current!=='pool'){
      total++;
      if(st.current===st.correct){ok++; el.classList.add('correct');}
      else el.classList.add('wrong');
    }
  });
  const fb=document.getElementById('ddfb');
  if(total===0){fb.textContent='Сначала перетащите карточки!';fb.className='dd-fb err';return;}
  fb.textContent=ok===total?`✓ Все верно! ${ok}/${total}`:`${ok} из ${total} верно — красные нужно исправить`;
  fb.className='dd-fb '+(ok===total?'ok':'err');
}

function resetDD(){ initDD(); }
initDD();

// ════ Слайд 6: Квиз с таймером ═══════════════
const QZS=[
  {b:'わたし',a:'がくせいです。',tr:'Я — студент.',ans:'は',opts:['は','が','を','に','で']},
  {b:'がっこう',a:'いきます。',tr:'Иду в школу.',ans:'に',opts:['は','が','を','に','で']},
  {b:'コーヒー',a:'のみます。',tr:'Пью кофе.',ans:'を',opts:['は','が','を','に','で']},
  {b:'としょかん',a:'べんきょうします。',tr:'Учусь в библиотеке.',ans:'で',opts:['は','に','を','で','が']},
  {b:'だれ',a:'きましたか。',tr:'Кто пришёл?',ans:'が',opts:['は','が','を','に','で']},
  {b:'バス',a:'きます。',tr:'Приезжаю на автобусе.',ans:'で',opts:['に','で','を','が','は']},
  {b:'はちじ',a:'おきます。',tr:'Встаю в 8 часов.',ans:'に',opts:['は','が','で','に','を']},
  {b:'にほんご',a:'はなします。',tr:'Говорю по-японски.',ans:'で',opts:['に','で','を','が','は']},
];
let qi=0,qs=0,qlock=false,qtInt=null,qTime=15,qzStarted=false;

function startQZ(){ if(!qzStarted){qzStarted=true; renderQZ();} }

function renderQZ(){
  const q=QZS[qi];
  document.getElementById('qzn').textContent=`Вопрос ${qi+1} из ${QZS.length}`;
  document.getElementById('qzs').innerHTML=q.b+'<span class="qz-blank"></span>'+q.a;
  document.getElementById('qztr').textContent=q.tr;
  document.getElementById('qzfb').className='qz-fb';
  document.getElementById('qzfb').textContent='';
  document.getElementById('qznxt').style.display='none';
  qlock=false; qTime=15;
  updQScore();
  clearInterval(qtInt);
  updTimer();
  qtInt=setInterval(()=>{
    qTime--;
    updTimer();
    if(qTime<=0){clearInterval(qtInt); timeOut();}
  },1000);

  const c=document.getElementById('qzopts'); c.innerHTML='';
  q.opts.forEach(o=>{
    const btn=document.createElement('button');
    btn.className='qopt';
    btn.textContent=o;
    btn.onclick=()=>ansQZ(o,btn,q);
    c.appendChild(btn);
  });
}

function updTimer(){
  const el=document.getElementById('qtimer');
  el.textContent=qTime;
  el.className='qz-timer'+(qTime<=5?' warn':'');
}

function timeOut(){
  if(qlock)return; qlock=true;
  document.querySelectorAll('.qopt').forEach(b=>b.disabled=true);
  const q=QZS[qi];
  document.querySelectorAll('.qopt').forEach(b=>{ if(b.textContent===q.ans) b.classList.add('ok'); });
  const fb=document.getElementById('qzfb');
  fb.className='qz-fb err';
  fb.textContent='⏱ Время вышло! Ответ: «'+q.ans+'»';
  updQScore();
  document.getElementById('qznxt').style.display='inline-block';
}

function ansQZ(opt,btn,q){
  if(qlock)return; qlock=true;
  clearInterval(qtInt);
  document.querySelectorAll('.qopt').forEach(b=>b.disabled=true);
  const fb=document.getElementById('qzfb');
  if(opt===q.ans){
    btn.classList.add('ok'); qs++;
    fb.className='qz-fb ok'; fb.textContent='✓ Верно!';
  } else {
    btn.classList.add('err');
    document.querySelectorAll('.qopt').forEach(b=>{if(b.textContent===q.ans)b.classList.add('ok');});
    fb.className='qz-fb err'; fb.textContent='✗ Неверно. Правильно: «'+q.ans+'»';
  }
  updQScore();
  document.getElementById('qznxt').style.display='inline-block';
}

function nextQZ(){
  qi++;
  if(qi>=QZS.length){
    clearInterval(qtInt);
    const emoji=['🎉','⭐','🏆','😊','👏'][Math.min(Math.floor(qs/2),4)];
    document.getElementById('ovemoji').textContent=emoji;
    document.getElementById('ovscore').textContent=qs+' / '+QZS.length;
    document.getElementById('qov').classList.add('show');
    return;
  }
  renderQZ();
}

function updQScore(){
  document.getElementById('qsc').textContent=qs;
  document.getElementById('qscT').textContent=Math.min(qi+(qlock?1:0),QZS.length);
  document.getElementById('qtf').style.width=(qi/QZS.length*100)+'%';
}

function resetQZ(){ clearInterval(qtInt); qi=0;qs=0;qlock=false;qzStarted=true; renderQZ(); }
function closeOv(){ document.getElementById('qov').classList.remove('show'); go(7); }

// ════ Слайд 7: Scramble ═══════════════════════
const SCS=[
  {ws:['まいにち','としょかん','で','べんきょうします','。'],ans:'まいにちとしょかんでべんきょうします。',tr:'Каждый день учусь в библиотеке.'},
  {ws:['あさ','コーヒー','を','のみます','。'],ans:'あさコーヒーをのみます。',tr:'Утром пью кофе.'},
  {ws:['がっこう','に','あした','いきます','。'],ans:'あしたがっこうにいきます。',tr:'Завтра иду в школу.'},
  {ws:['バス','で','まいにち','きます','。'],ans:'まいにちバスできます。',tr:'Каждый день приезжаю на автобусе.'},
  {ws:['つくえ','に','ほんが','あります','。'],ans:'つくえにほんがあります。',tr:'На столе есть книга.'},
];
const PTKS=['は','が','を','に','で'];
let sci=0,scBoard=[];

function renderSC(){
  const s=SCS[sci];
  document.getElementById('scc').textContent=`Предложение ${sci+1} из ${SCS.length}`;
  document.getElementById('sctr').textContent=s.tr;
  document.getElementById('scres').className='sc-res';
  document.getElementById('scres').textContent='';
  document.getElementById('scnxt').style.display='none';
  scBoard=[];
  drawPool(s); drawBoard();
}

function drawPool(s){
  const pool=document.getElementById('scpool');
  pool.innerHTML='';
  [...s.ws].sort(()=>Math.random()-.5).forEach(w=>{
    const ip=PTKS.includes(w);
    const sp=document.createElement('span');
    sp.className='tok pool'+(ip?' ptok':'');
    sp.textContent=w; sp.dataset.w=w;
    sp.onclick=()=>{scBoard.push(w); sp.remove(); drawBoard();};
    pool.appendChild(sp);
  });
}

function drawBoard(){
  const el=document.getElementById('scboard');
  el.innerHTML='';
  if(!scBoard.length){el.innerHTML='<span class="sc-hint">Нажимайте на слова выше ↑</span>';return;}
  scBoard.forEach((w,i)=>{
    const ip=PTKS.includes(w);
    const sp=document.createElement('span');
    sp.className='tok board'+(ip?' ptok':'');
    sp.textContent=w; sp.title='Нажмите, чтобы убрать';
    sp.onclick=()=>{
      scBoard.splice(i,1);
      const pool=document.getElementById('scpool');
      const ns=document.createElement('span');
      ns.className='tok pool'+(PTKS.includes(w)?' ptok':'');
      ns.textContent=w; ns.dataset.w=w;
      ns.onclick=()=>{scBoard.push(w); ns.remove(); drawBoard();};
      pool.appendChild(ns); drawBoard();
    };
    el.appendChild(sp);
  });
}

function checkSC(){
  const s=SCS[sci];
  const res=document.getElementById('scres');
  if(scBoard.join('')===s.ans){
    res.className='sc-res ok'; res.textContent='✓ Отлично! '+s.ans;
    document.getElementById('scnxt').style.display='inline-block';
  } else {
    res.className='sc-res err'; res.textContent='✗ Попробуйте ещё! Подсказка: '+s.tr;
  }
}

function clearSC(){ scBoard=[]; renderSC(); }

function nextSC(){
  sci++;
  if(sci>=SCS.length){
    sci=0;
    document.getElementById('scres').className='sc-res ok';
    document.getElementById('scres').textContent='🎉 Все предложения выполнены!';
    document.getElementById('scnxt').style.display='none';
    setTimeout(renderSC,1500);
    return;
  }
  renderSC();
}

renderSC();

// ════ Слайд 8: Найди ошибку ═══════════════════
const TFS=[
  {text:'わたし は がくせい です。',    part:'は', correct:true,  exp:'Верно! は — маркер темы.'},
  {text:'としょかん に べんきょうします。',part:'に', correct:false, exp:'Ошибка! Место действия → で: としょかん で'},
  {text:'コーヒー を のみます。',        part:'を', correct:true,  exp:'Верно! を — прямое дополнение.'},
  {text:'バス を きます。',              part:'を', correct:false, exp:'Ошибка! Транспорт → で: バス で'},
  {text:'はちじ に おきます。',          part:'に', correct:true,  exp:'Верно! に — точное время.'},
  {text:'がっこう で いきます。',        part:'で', correct:false, exp:'Ошибка! Направление → に: がっこう に'},
  {text:'にほんご が わかります。',      part:'が', correct:true,  exp:'Верно! が — объект понимания.'},
  {text:'ともだち は てがみをかきます。', part:'は', correct:false, exp:'Ошибка! Адресат → に: ともだち に'},
];
let tfScore=0, tfDone=0;

function initTF(){
  const grid=document.getElementById('tfgrid');
  grid.innerHTML='';
  tfScore=0; tfDone=0;
  document.getElementById('tfscore').textContent='';
  TFS.forEach((d,i)=>{
    const div=document.createElement('div');
    div.className='tfc';
    const hi=d.text.replace(d.part,`<span class="hl">${d.part}</span>`);
    div.innerHTML=`<div class="tfc-sent">${hi}</div><div class="tfc-part">Частица: ${d.part} — верно или нет?</div><div class="tfc-res">${d.exp}</div>`;
    div.onclick=()=>{
      if(div.classList.contains('correct')||div.classList.contains('wrong'))return;
      tfDone++;
      if(!d.correct){ div.classList.add('correct'); tfScore++; }
      else           { div.classList.add('wrong'); }
      if(tfDone>=TFS.length){
        document.getElementById('tfscore').innerHTML=`<b>Итог:</b> найдено ${tfScore} из 4 ошибок`;
      }
    };
    grid.appendChild(div);
  });
}

initTF();
</script>
</body>
</html>
