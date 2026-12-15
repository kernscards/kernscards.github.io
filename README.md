<!doctype html><html><head><meta charset=utf8><meta name=viewport content="width=device-width,initial-scale=1,viewport-fit=cover"><style>:root{color-scheme:light;box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}html{scroll-padding-top:env(safe-area-inset-top,0px)}body{margin:0;padding:0;font:14px -apple-system,BlinkMacSystemFont,sans-serif;background:#fff;color:#000}img{max-width:100%}[hidden]:not([hidden=until-found i]){display:none!important}</style></head><body>
<title>Kerns Cards</title>
<meta name="claude:search" content="Website for Kerns Cards, a small local Pokémon card seller in the Oak Grove area. Browse mystery packs (guaranteed hit, guaranteed full art, non-guaranteed) with a price calculator, see graded and ungraded singles, ask about trades, and send a reservation or contact message. Dark theme with orange accents. Similar to a card shop or trading card storefront.">
<meta name="claude:viewport-fit-sides" content="cover">
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Barlow+Condensed:wght@600;700;800&family=DM+Sans:wght@400;500;700&family=DM+Mono:wght@500&display=swap">
<style>
/* Layout concept: a card-table price sign up top, then one calm column of sections on near-black, with orange used only for prices, buttons and the one thing to click. */
:root {
  --bg: #0e0e10;
  --surface: #17171a;
  --surface-2: #1f1f23;
  --line: #2c2c32;
  --fg: #f4f1ee;
  --muted: #a8a29c;
  --accent: #ff7a1a;
  --accent-ink: #1a0d00;
  --good: #5fd08a;
  --font-display: "Barlow Condensed", "Arial Narrow", Impact, sans-serif;
  --font-body: "DM Sans", system-ui, -apple-system, "Segoe UI", sans-serif;
  --font-mono: "DM Mono", ui-monospace, "SF Mono", Menlo, monospace;
  color-scheme: dark;
}
* { box-sizing: border-box; }
html { scroll-behavior: smooth; }
body {
  background: var(--bg);
  color: var(--fg);
  font-family: var(--font-body);
  font-size: 16px;
  line-height: 1.6;
  padding-left: max(16px, env(safe-area-inset-left, 0px));
  padding-right: max(16px, env(safe-area-inset-right, 0px));
  padding-block: 0;
}
.wrap { max-width: 1040px; margin: 0 auto; }
a { color: var(--accent); }
h1, h2, h3 { font-family: var(--font-display); font-weight: 700; line-height: 1.02; margin: 0; text-wrap: balance; letter-spacing: 0.005em; }
h2 { font-size: clamp(2rem, 5vw, 2.9rem); text-transform: uppercase; }
h3 { font-size: 1.6rem; text-transform: uppercase; }
p { margin: 0; }
:focus-visible { outline: 3px solid var(--accent); outline-offset: 3px; border-radius: 4px; }

/* header */
header.top { display: flex; flex-wrap: wrap; gap: 12px 24px; align-items: center; justify-content: space-between; padding-block: 20px; }
.brand { font-family: var(--font-display); font-weight: 800; font-size: 1.8rem; text-transform: uppercase; letter-spacing: 0.02em; color: var(--fg); text-decoration: none; }
.brand span { color: var(--accent); }
nav { display: flex; flex-wrap: wrap; gap: 4px 20px; }
nav a { color: var(--muted); text-decoration: none; font-weight: 500; font-size: 0.95rem; padding: 4px 0; }
nav a:hover { color: var(--fg); }

/* hero */
.hero { display: grid; grid-template-columns: 1.15fr 1fr; gap: 40px; align-items: center; padding-block: 36px 64px; }
.eyebrow { font-family: var(--font-mono); font-size: 0.78rem; letter-spacing: 0.12em; text-transform: uppercase; color: var(--accent); }
.hero h1 { font-size: clamp(3rem, 9vw, 5.6rem); text-transform: uppercase; margin-top: 14px; }
.hero h1 em { font-style: normal; color: var(--accent); }
.lede { color: var(--muted); font-size: 1.12rem; max-width: 46ch; margin-top: 20px; }
.cta-row { display: flex; flex-wrap: wrap; gap: 12px; margin-top: 28px; }
.btn { display: inline-flex; align-items: center; justify-content: center; gap: 8px; font: 700 1rem var(--font-body); padding: 13px 22px; border-radius: 10px; border: 2px solid var(--accent); background: var(--accent); color: var(--accent-ink); text-decoration: none; cursor: pointer; }
.btn:hover { filter: brightness(1.08); }
.btn.ghost { background: transparent; color: var(--fg); border-color: var(--line); }
.btn.ghost:hover { border-color: var(--accent); }

/* price sign */
.sign { background: var(--surface); border: 1px solid var(--line); border-radius: 14px; padding: 22px 22px 18px; }
.sign-head { display: flex; justify-content: space-between; align-items: baseline; gap: 12px; border-bottom: 2px dashed var(--line); padding-bottom: 12px; margin-bottom: 6px; }
.sign-head strong { font-family: var(--font-display); font-size: 1.5rem; text-transform: uppercase; letter-spacing: 0.04em; }
.sign-head span { font-family: var(--font-mono); font-size: 0.74rem; color: var(--muted); text-transform: uppercase; letter-spacing: 0.1em; }
.sign dl { margin: 0; }
.sign .row { display: flex; justify-content: space-between; align-items: baseline; gap: 16px; padding: 11px 0; border-bottom: 1px solid var(--line); }
.sign .row:last-child { border-bottom: 0; }
.sign dt { font-weight: 500; }
.sign dd { margin: 0; font-family: var(--font-mono); color: var(--accent); white-space: nowrap; }
.sign small { display: block; color: var(--muted); font-size: 0.8rem; margin-top: 8px; }

/* sections */
section { padding-block: 56px; border-top: 1px solid var(--line); }
.sec-head { display: grid; gap: 10px; margin-bottom: 30px; max-width: 62ch; }
.sec-head p { color: var(--muted); }

/* packs */
.packs { display: grid; grid-template-columns: repeat(3, minmax(0, 1fr)); gap: 16px; }
.pack { background: var(--surface); border: 1px solid var(--line); border-radius: 14px; padding: 22px; display: flex; flex-direction: column; gap: 14px; min-width: 0; }
.pack.feature { border-color: var(--accent); }
.tag { align-self: flex-start; font-family: var(--font-mono); font-size: 0.72rem; letter-spacing: 0.1em; text-transform: uppercase; padding: 4px 10px; border-radius: 999px; border: 1px solid var(--line); color: var(--muted); }
.tag.hit { color: var(--good); border-color: color-mix(in srgb, var(--good) 45%, var(--line)); }
.pack p { color: var(--muted); font-size: 0.95rem; }
.ladder { list-style: none; margin: 0; padding: 0; display: grid; gap: 0; margin-top: auto; }
.ladder li { display: flex; justify-content: space-between; gap: 12px; padding: 9px 0; border-top: 1px solid var(--line); font-size: 0.95rem; }
.ladder li span:last-child { font-family: var(--font-mono); color: var(--fg); white-space: nowrap; }
.ladder li b { color: var(--accent); font-weight: 500; }
.limit { font-size: 0.82rem; color: var(--muted); }

/* calculator */
.calc { margin-top: 28px; background: var(--surface); border: 1px solid var(--line); border-radius: 14px; padding: 22px; display: grid; grid-template-columns: 1.3fr 1fr; gap: 28px; }
.calc h3 { margin-bottom: 14px; }
.calc-rows { display: grid; gap: 12px; }
.calc-row { display: grid; grid-template-columns: minmax(0, 1fr) 92px; gap: 12px; align-items: center; }
.calc-row label { font-weight: 500; }
.calc-row label small { display: block; color: var(--muted); font-weight: 400; font-size: 0.8rem; }
select, input, textarea { font: 500 1rem var(--font-body); color: var(--fg); background: var(--bg); border: 1px solid var(--line); border-radius: 8px; padding: 10px 12px; width: 100%; min-width: 0; }
select:hover, input:hover, textarea:hover { border-color: #46464e; }
textarea { min-height: 120px; resize: vertical; }
.summary { background: var(--bg); border: 1px dashed var(--line); border-radius: 10px; padding: 16px; display: flex; flex-direction: column; gap: 10px; }
.summary ul { list-style: none; margin: 0; padding: 0; display: grid; gap: 6px; font-size: 0.93rem; color: var(--muted); min-height: 3.2em; }
.summary .total { display: flex; justify-content: space-between; align-items: baseline; border-top: 1px solid var(--line); padding-top: 10px; }
.summary .total span { font-family: var(--font-mono); font-size: 1.7rem; color: var(--accent); }

/* singles */
.singles { display: grid; grid-template-columns: repeat(3, minmax(0, 1fr)); gap: 16px; }
.slot { border: 1px dashed var(--line); border-radius: 14px; padding: 18px; display: grid; gap: 12px; background: var(--surface); min-width: 0; }
.photo { aspect-ratio: 5 / 7; max-width: 100%; border-radius: 8px; background: repeating-linear-gradient(135deg, var(--surface-2) 0 10px, var(--bg) 10px 20px); border: 1px solid var(--line); display: grid; place-items: center; color: var(--muted); font-family: var(--font-mono); font-size: 0.75rem; letter-spacing: 0.1em; text-transform: uppercase; text-align: center; padding: 8px; }
.slot strong { font-family: var(--font-display); font-size: 1.25rem; text-transform: uppercase; }
.slot p { color: var(--muted); font-size: 0.9rem; }

/* trades + faq */
.two { display: grid; grid-template-columns: 1fr 1fr; gap: 40px; align-items: start; }
.steps { margin: 18px 0 0; padding: 0; list-style: none; display: grid; gap: 14px; counter-reset: s; }
.steps li { counter-increment: s; display: grid; grid-template-columns: 34px 1fr; gap: 12px; color: var(--muted); }
.steps li::before { content: counter(s); font-family: var(--font-mono); color: var(--accent); border: 1px solid var(--line); border-radius: 50%; width: 30px; height: 30px; display: grid; place-items: center; font-size: 0.85rem; }
.steps li b { color: var(--fg); font-weight: 500; }
details { border-bottom: 1px solid var(--line); padding: 14px 0; }
details:first-of-type { border-top: 1px solid var(--line); }
summary { cursor: pointer; font-weight: 700; list-style: none; display: flex; justify-content: space-between; gap: 12px; }
summary::-webkit-details-marker { display: none; }
summary::after { content: "+"; font-family: var(--font-mono); color: var(--accent); }
details[open] summary::after { content: "–"; }
details p { color: var(--muted); margin-top: 10px; font-size: 0.95rem; }

/* contact */
form.contact { display: grid; gap: 16px; background: var(--surface); border: 1px solid var(--line); border-radius: 14px; padding: 22px; }
.field { display: grid; gap: 6px; }
.field > label { font-size: 0.85rem; color: var(--muted); font-weight: 500; }
.split { display: grid; grid-template-columns: 1fr 1fr; gap: 16px; }
.actions { display: flex; flex-wrap: wrap; gap: 12px; align-items: center; }
.status { font-size: 0.9rem; color: var(--good); min-height: 1.4em; }
.mailline { display: flex; flex-wrap: wrap; gap: 10px; align-items: center; margin-top: 18px; }
.mailline code { font-family: var(--font-mono); background: var(--surface); border: 1px solid var(--line); padding: 8px 12px; border-radius: 8px; user-select: all; overflow-wrap: anywhere; }
.pill-btn { font: 500 0.85rem var(--font-body); color: var(--fg); background: transparent; border: 1px solid var(--line); padding: 8px 14px; border-radius: 999px; cursor: pointer; }
.pill-btn:hover { border-color: var(--accent); }
.note { color: var(--muted); font-size: 0.88rem; margin-top: 12px; }

footer { border-top: 1px solid var(--line); padding-block: 32px 44px; display: grid; gap: 10px; color: var(--muted); font-size: 0.85rem; }
footer strong { color: var(--fg); font-family: var(--font-display); font-size: 1.3rem; text-transform: uppercase; letter-spacing: 0.03em; }

@media (max-width: 860px) {
  .hero, .two, .calc { grid-template-columns: 1fr; }
  .packs, .singles { grid-template-columns: 1fr; }
  .hero { gap: 28px; padding-bottom: 48px; }
}
@media (max-width: 520px) {
  .split { grid-template-columns: 1fr; }
  .btn { width: 100%; }
  .actions .btn { width: 100%; }
}
@media (prefers-reduced-motion: reduce) { html { scroll-behavior: auto; } }
</style>

<div class="wrap">
  <header class="top">
    <a class="brand" href="#top">Kerns <span>Cards</span></a>
    <nav aria-label="Main">
      <a href="#packs">Packs</a>
      <a href="#singles">Singles</a>
      <a href="#trades">Trades</a>
      <a href="#faq">FAQ</a>
      <a href="#contact">Contact</a>
    </nav>
  </header>

  <main id="top">
    <div class="hero">
      <div>
        <p class="eyebrow">Oak Grove area · Local pickup</p>
        <h1>Pokémon packs, <em>honest odds.</em></h1>
        <p class="lede">Sealed packs, graded and ungraded singles, and trades. Every pack type is labeled so you know exactly what you're buying before you reserve it.</p>
        <div class="cta-row">
          <a class="btn" href="#packs">Shop packs</a>
          <a class="btn ghost" href="#contact">Message me</a>
        </div>
      </div>

      <aside class="sign" aria-label="Pack prices">
        <div class="sign-head"><strong>Pack prices</strong><span>per pack</span></div>
        <dl>
          <div class="row"><dt>Guaranteed Full Art</dt><dd>$12 → $10</dd></div>
          <div class="row"><dt>Guaranteed Hit</dt><dd>$10 → $8</dd></div>
          <div class="row"><dt>Non-Guaranteed</dt><dd>$7 → $4</dd></div>
        </dl>
        <small>Price drops as you buy more. Full breakdown below.</small>
      </aside>
    </div>

    <section id="packs">
      <div class="sec-head">
        <p class="eyebrow">Mystery packs</p>
        <h2>Pick your pack</h2>
        <p>Three pack types, each with a clear promise. Buy more in one go and the price per pack comes down.</p>
      </div>

      <div class="packs">
        <article class="pack feature">
          <span class="tag hit">Hit guaranteed</span>
          <h3>Guaranteed Full Art</h3>
          <p>Every pack has at least one Full Art card.</p>
          <ul class="ladder">
            <li><span>1–2 packs</span><span><b>$12</b> each</span></li>
            <li><span>3 packs</span><span><b>$10</b> each</span></li>
          </ul>
          <p class="limit">Limit 3 packs per person at a time.</p>
        </article>

        <article class="pack">
          <span class="tag hit">Hit guaranteed</span>
          <h3>Guaranteed</h3>
          <p>Every pack has at least one hit: V, VSTAR, VMAX, EX, TAG TEAM, or Full Art.</p>
          <ul class="ladder">
            <li><span>1–2 packs</span><span><b>$10</b> each</span></li>
            <li><span>3+ packs</span><span><b>$8</b> each</span></li>
          </ul>
          <p class="limit">Limit 10 packs per person at a time.</p>
        </article>

        <article class="pack">
          <span class="tag">No guarantee</span>
          <h3>Non-Guaranteed</h3>
          <p>A slim chance at one or more hits, but very few packs have one. Priced low for that reason.</p>
          <ul class="ladder">
            <li><span>1–2 packs</span><span><b>$7</b> each</span></li>
            <li><span>3–4 packs</span><span><b>$5</b> each</span></li>
            <li><span>5+ packs</span><span><b>$4</b> each</span></li>
          </ul>
          <p class="limit">Limit 10 packs per person at a time.</p>
        </article>
      </div>

      <div class="calc" id="calc">
        <div>
          <h3>Build your order</h3>
          <div class="calc-rows">
            <div class="calc-row">
              <label for="qty-fa">Guaranteed Full Art<small>up to 3</small></label>
              <select id="qty-fa" data-pack="fa"></select>
            </div>
            <div class="calc-row">
              <label for="qty-g">Guaranteed<small>up to 10</small></label>
              <select id="qty-g" data-pack="g"></select>
            </div>
            <div class="calc-row">
              <label for="qty-n">Non-Guaranteed<small>up to 10</small></label>
              <select id="qty-n" data-pack="n"></select>
            </div>
          </div>
        </div>
        <div class="summary" aria-live="polite">
          <ul id="lines"><li>Choose a quantity to see your total.</li></ul>
          <div class="total"><strong>Total</strong><span id="total">$0</span></div>
          <button type="button" class="btn" id="reserve">Reserve these packs</button>
        </div>
      </div>
    </section>

    <section id="singles">
      <div class="sec-head">
        <p class="eyebrow">Singles</p>
        <h2>Graded &amp; ungraded cards</h2>
        <p>The singles shelf is small right now and growing. Each card will list its grade or condition and have photos of the front and back.</p>
      </div>
      <div class="singles">
        <div class="slot">
          <div class="photo">Photos coming soon</div>
          <strong>Graded card</strong>
          <p>Grading company, grade, and cert number will be listed here.</p>
        </div>
        <div class="slot">
          <div class="photo">Photos coming soon</div>
          <strong>Graded card</strong>
          <p>Grading company, grade, and cert number will be listed here.</p>
        </div>
        <div class="slot">
          <div class="photo">Photos coming soon</div>
          <strong>Ungraded singles</strong>
          <p>Listed with their condition. Ask me if you're looking for something specific.</p>
        </div>
      </div>
    </section>

    <section id="trades">
      <div class="two">
        <div>
          <p class="eyebrow">Trades</p>
          <h2 style="margin-top:10px">Got cards to trade?</h2>
          <p style="color:var(--muted);margin-top:14px;max-width:46ch">I trade Pokémon cards, packs, and singles. Send me what you have and what you're after, and we'll see if it works for both of us.</p>
          <ol class="steps">
            <li><span><b>Tell me what you have.</b> Card names, condition, and photos if you can.</span></li>
            <li><span><b>Tell me what you want.</b> A specific card, or a type of pack.</span></li>
            <li><span><b>We agree on a fair trade</b> and set up a pickup in the Oak Grove area.</span></li>
          </ol>
          <div class="cta-row"><a class="btn" href="#contact" data-topic="Trade">Start a trade</a></div>
        </div>
        <div id="faq">
          <p class="eyebrow">FAQ</p>
          <h2 style="margin:10px 0 18px">Good to know</h2>
          <details><summary>What's a "hit"?</summary><p>For Guaranteed packs, a hit is a V, VSTAR, VMAX, EX, TAG TEAM, or Full Art card. Guaranteed Full Art packs always include a Full Art card.</p></details>
          <details><summary>Are Non-Guaranteed packs worth it?</summary><p>They're the cheapest option and a fun gamble. Most won't have a hit, so buy them for the fun of opening, not because you expect one.</p></details>
          <details><summary>Do you ship?</summary><p>Local pickup only for now, in the Oak Grove area. Shipping may come later.</p></details>
          <details><summary>How do I pay and pick up?</summary><p>Reserve with the form below. We'll agree on a meeting spot and payment when we set up your pickup.</p></details>
          <details><summary>Why are there limits?</summary><p>Stock is small, so each person can buy up to 3 Guaranteed Full Art packs and up to 10 of the other types at a time.</p></details>
        </div>
      </div>
    </section>

    <section id="contact">
      <div class="two">
        <div>
          <p class="eyebrow">Contact</p>
          <h2 style="margin-top:10px">Reserve or ask</h2>
          <p style="color:var(--muted);margin-top:14px;max-width:44ch">Fill this in and it builds your message. Open it in your email app, or copy it and send it however you like.</p>
          <div class="mailline">
            <code id="addr">lucaskerns007@gmail.com</code>
            <button type="button" class="pill-btn" id="copyaddr">Copy address</button>
          </div>
          <p class="note">Facebook and Instagram pages are coming soon.</p>
        </div>

        <form class="contact" id="form" novalidate>
          <div class="split">
            <div class="field">
              <label for="name">Your name</label>
              <input id="name" autocomplete="name" placeholder="First name is fine">
            </div>
            <div class="field">
              <label for="topic">What's this about?</label>
              <select id="topic">
                <option>Reserve packs</option>
                <option>Trade</option>
                <option>Buy a single card</option>
                <option>Question</option>
              </select>
            </div>
          </div>
          <div class="field">
            <label for="msg">Message</label>
            <textarea id="msg" placeholder="Tell me what you're looking for, or what you'd like to trade."></textarea>
          </div>
          <div class="actions">
            <a class="btn" id="mailto" href="#contact">Open in email</a>
            <button type="button" class="btn ghost" id="copymsg">Copy message</button>
            <span class="status" id="status" role="status"></span>
          </div>
        </form>
      </div>
    </section>
  </main>

  <footer>
    <strong>Kerns Cards</strong>
    <span>Oak Grove area · Local pickup · Pokémon cards, packs and trades</span>
    <span>Kerns Cards is an independent seller. Not affiliated with or endorsed by Nintendo, Creatures Inc., GAME FREAK, or The Pokémon Company.</span>
  </footer>
</div>

<script>
(function () {
  var EMAIL = "lucaskerns007@gmail.com";
  var packs = {
    fa: { name: "Guaranteed Full Art", max: 3,  tiers: [[1, 12], [3, 10]] },
    g:  { name: "Guaranteed",          max: 10, tiers: [[1, 10], [3, 8]] },
    n:  { name: "Non-Guaranteed",      max: 10, tiers: [[1, 7], [3, 5], [5, 4]] }
  };
  function unit(p, q) {
    var price = p.tiers[0][1];
    p.tiers.forEach(function (t) { if (q >= t[0]) price = t[1]; });
    return price;
  }
  var $ = function (id) { return document.getElementById(id); };

  // fill quantity selects
  Object.keys(packs).forEach(function (k) {
    var sel = $("qty-" + k);
    for (var i = 0; i <= packs[k].max; i++) {
      var o = document.createElement("option");
      o.value = i; o.textContent = i;
      sel.appendChild(o);
    }
    sel.addEventListener("change", render);
  });

  var orderText = "";
  function render() {
    var lines = [], total = 0, parts = [];
    Object.keys(packs).forEach(function (k) {
      var q = parseInt($("qty-" + k).value, 10) || 0;
      if (!q) return;
      var u = unit(packs[k], q), sub = u * q;
      total += sub;
      lines.push("<li>" + q + " × " + packs[k].name + " at $" + u + " = $" + sub + "</li>");
      parts.push(q + " × " + packs[k].name + " ($" + u + " each) = $" + sub);
    });
    $("lines").innerHTML = lines.length ? lines.join("") : "<li>Choose a quantity to see your total.</li>";
    $("total").textContent = "$" + total;
    orderText = parts.length ? "I'd like to reserve:\n" + parts.join("\n") + "\nTotal: $" + total : "";
  }
  render();

  function buildMessage() {
    var name = $("name").value.trim();
    var body = $("msg").value.trim();
    return (name ? "Hi, this is " + name + ".\n\n" : "Hi,\n\n") + body + (body ? "\n\n" : "") + "Topic: " + $("topic").value;
  }
  function updateMailto() {
    var subject = "Kerns Cards: " + $("topic").value;
    $("mailto").href = "mailto:" + EMAIL + "?subject=" + encodeURIComponent(subject) + "&body=" + encodeURIComponent(buildMessage());
  }
  ["name", "topic", "msg"].forEach(function (id) { $(id).addEventListener("input", updateMailto); $(id).addEventListener("change", updateMailto); });
  updateMailto();

  function say(t) {
    $("status").textContent = t;
    setTimeout(function () { if ($("status").textContent === t) $("status").textContent = ""; }, 3500);
  }
  function copy(text, ok, source) {
    function fallback() {
      var ta = document.createElement("textarea");
      ta.value = text; ta.setAttribute("readonly", ""); ta.style.position = "fixed"; ta.style.opacity = "0";
      document.body.appendChild(ta); ta.select();
      var done = false;
      try { done = document.execCommand("copy"); } catch (e) {}
      document.body.removeChild(ta);
      say(done ? ok : "Couldn't copy. Select the text and copy it by hand.");
    }
    try {
      navigator.clipboard.writeText(text).then(function () { say(ok); }, fallback);
    } catch (e) { fallback(); }
  }
  $("copymsg").addEventListener("click", function () { copy(buildMessage(), "Message copied."); });
  $("copyaddr").addEventListener("click", function () { copy(EMAIL, "Address copied."); });
  $("form").addEventListener("submit", function (e) { e.preventDefault(); });

  function setTopic(t) {
    $("topic").value = t; updateMailto();
  }
  $("reserve").addEventListener("click", function () {
    if (!orderText) { say(""); $("lines").innerHTML = "<li>Pick at least one pack first.</li>"; return; }
    setTopic("Reserve packs");
    $("msg").value = orderText + "\n\nWhen can I pick these up?";
    updateMailto();
    $("contact").scrollIntoView({ behavior: "smooth", block: "start" });
    $("msg").focus({ preventScroll: true });
  });
  document.querySelectorAll("[data-topic]").forEach(function (a) {
    a.addEventListener("click", function () { setTopic(a.getAttribute("data-topic")); });
  });
})();
</script>

</body></html>
