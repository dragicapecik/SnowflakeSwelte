<script>
  import { tick } from 'svelte';

  // ── Constants ──────────────────────────────────────────────────────
  const EPOCH_MS    = Math.pow(2, 41) - 1;
  const BYTES       = 8;
  const EPOCH_YEARS = EPOCH_MS / 1000 / 60 / 60 / 24 / 365;

  // ── Tier definitions ───────────────────────────────────────────────
  const TIERS = [
    {
      key: 'low', name: 'Low frequency', rate: 1_000,
      label: 'Internal tools · admin · B2B back-office', color: '#4ade80',
      model: 'Flat monthly fee', modelClass: 'model-low',
      price: '$0 – $29 / mo', priceSub: 'Free up to 1M IDs/mo · then $9–29 flat',
      pros: ['Predictable MRR', 'No metering cost', 'Easy to sell'],
      rationale: 'At this volume infra cost is negligible. Flat pricing removes friction and converts better than usage invoices for solo devs and small teams.',
    },
    {
      key: 'med', name: 'Medium frequency', rate: 100_000,
      label: 'SaaS · multi-tenant · e-commerce', color: '#facc15',
      model: 'Pay-per-million IDs', modelClass: 'model-med',
      price: '$0.20 / M IDs', priceSub: '$0.10/M >500M · $0.05/M >2B per month',
      pros: ['Scales with growth', 'Volume discounts close deals', 'Fair billing'],
      rationale: 'Load varies month to month — usage billing aligns cost with value. Prepaid credit bundles reduce churn.',
    },
    {
      key: 'high', name: 'High frequency', rate: 1_000_000,
      label: 'Fintech · ad-tech · real-time event streams', color: '#f87171',
      model: 'Enterprise contract', modelClass: 'model-high',
      price: '$2K – $10K / mo', priceSub: 'Dedicated node · SLA · annual contract',
      pros: ['Reserved capacity', 'SLA guarantee', 'High ACV'],
      rationale: 'Enterprise procurement cannot accept variable billing. Fixed annual contracts with reserved capacity are the only model that clears legal and finance.',
    },
  ];

  // ── Exponent data ──────────────────────────────────────────────────
  const MILESTONES = {
    0:  { label: '1 ms',            desc: 'Single millisecond — finest timestamp granularity' },
    10: { label: '~1 second',       desc: '1,024 ms. Why devs write 1<<10 as "roughly a second"' },
    16: { label: '~1 minute',       desc: '65,536 ms ≈ 65.5 s. uint16 fits ~1 min of ms values' },
    22: { label: '~1 hour',         desc: '4,194,304 ms ≈ 69.9 min. Closest power of 2 to 1 hour' },
    26: { label: '~18 hours',       desc: '67,108,864 ms ≈ 18.6 h. Close to one full day' },
    31: { label: '~25 days',        desc: 'uint32 ms range ≈ 49 days total (2³²−1)' },
    35: { label: '~1 year',         desc: '34,359,738,368 ms ≈ 1.08 years. First power of 2 past 1 year' },
    41: { label: 'Snowflake epoch', desc: '2⁴¹−1 ≈ 69.7 years. The Snowflake timestamp window.' },
  };

  const EXPONENTS = Array.from({ length: 46 }, (_, e) => {
    const ms = Math.pow(2, e);
    let humanMs;
    if      (ms < 1000)         humanMs = ms.toFixed(0) + ' ms';
    else if (ms < 60000)        humanMs = (ms/1000).toFixed(2) + ' s';
    else if (ms < 3600000)      humanMs = (ms/60000).toFixed(2) + ' min';
    else if (ms < 86400000)     humanMs = (ms/3600000).toFixed(2) + ' h';
    else if (ms < 31536000000)  humanMs = (ms/86400000).toFixed(2) + ' days';
    else                        humanMs = (ms/31536000000).toFixed(2) + ' years';
    return { e, ms, humanMs, milestone: MILESTONES[e] || null };
  });

  // ── Stepper data ───────────────────────────────────────────────────
  const STEPS = [
    {
      short: '2⁴¹−1', title: 'Step 1 — starting value',
      eq: '2⁴¹ − 1', result: '2,199,023,255,551', unit: 'ms',
      explain: 'Snowflake uses <b>41 bits</b> for the timestamp field. The maximum value of 41 bits is 2⁴¹ − 1 (we subtract 1 because we count from zero). This is the total "budget" — the number of milliseconds the ID generator can distinguish.',
      why: 'Why 41 bits? The 64-bit Snowflake integer: <b>1 bit</b> sign · <b>41 bits</b> timestamp · <b>10 bits</b> machine ID · <b>12 bits</b> sequence. 41 is the optimum — enough for ~70 years while leaving room for 1,024 machines × 4,096 IDs/ms.',
      showBits: true,
      chain: [{ label: 'start value', val: '2,199,023,255,551', unit: 'ms', active: true }],
    },
    {
      short: '÷ 1,000', title: 'Step 2 — milliseconds → seconds',
      eq: '2,199,023,255,551 ÷ 1,000', result: '2,199,023,255.55', unit: 's',
      explain: 'One second contains <b>1,000 milliseconds</b>. Dividing converts to seconds. Result: approximately <b>2.2 billion seconds</b>.',
      why: 'Intuition check: 1 billion seconds ≈ 31.7 years. 2.2 billion ≈ 69.7 years — we can already see where this is going.',
      chain: [
        { label: 'ms', val: '2,199,023,255,551', unit: 'ms', active: false },
        { label: '÷ 1,000', val: '2,199,023,255.55', unit: 's', active: true },
      ],
    },
    {
      short: '÷ 60', title: 'Step 3 — seconds → minutes',
      eq: '2,199,023,255.55 ÷ 60', result: '36,650,387.59', unit: 'min',
      explain: 'One minute contains <b>60 seconds</b>. Result: approximately <b>36.6 million minutes</b>.',
      why: null,
      chain: [
        { label: 'ms', val: '2,199,023,255,551', unit: 'ms', active: false },
        { label: 's', val: '2,199,023,255.55', unit: 's', active: false },
        { label: '÷ 60 → min', val: '36,650,387.59', unit: 'min', active: true },
      ],
    },
    {
      short: '÷ 60', title: 'Step 4 — minutes → hours',
      eq: '36,650,387.59 ÷ 60', result: '610,839.79', unit: 'h',
      explain: 'One hour contains <b>60 minutes</b>. Result: approximately <b>610,000 hours</b>.',
      why: null,
      chain: [
        { label: 'ms', val: '2,199,023,255,551', unit: 'ms', active: false },
        { label: 's', val: '2,199,023,255.55', unit: 's', active: false },
        { label: 'min', val: '36,650,387.59', unit: 'min', active: false },
        { label: '÷ 60 → h', val: '610,839.79', unit: 'h', active: true },
      ],
    },
    {
      short: '÷ 24', title: 'Step 5 — hours → days',
      eq: '610,839.79 ÷ 24', result: '25,451.66', unit: 'dana',
      explain: 'One day contains <b>24 hours</b>. Result: <b>25,451 days</b> — a number we can start to picture.',
      why: '25,451 days ÷ 365 ≈ 69.7 — the next step is just a formality.',
      chain: [
        { label: 'ms', val: '2,199,023,255,551', unit: 'ms', active: false },
        { label: 's', val: '2,199,023,255.55', unit: 's', active: false },
        { label: 'min', val: '36,650,387.59', unit: 'min', active: false },
        { label: 'h', val: '610,839.79', unit: 'h', active: false },
        { label: '÷ 24 → days', val: '25,451.66', unit: 'd', active: true },
      ],
    },
    {
      short: '÷ 365', title: 'Step 6 — days → years',
      eq: '25,451.66 ÷ 365', result: '≈ 69.73', unit: 'yrs',
      explain: 'One year contains <b>365 days</b> (leap years ignored — error < 0.07%). Final answer: <b>≈ 69.73 years</b>.',
      why: 'The Snowflake epoch starts November 1, 2010. Adding up: 2010 + 69.73 ≈ <b>2079/2080</b> — far enough that no one writing code today needs to worry about overflow. Same principle as Unix 1970 → 2038.',
      chain: [
        { label: 'ms', val: '2,199,023,255,551', unit: 'ms', active: false },
        { label: 's', val: '2,199,023,255.55', unit: 's', active: false },
        { label: 'min', val: '36,650,387.59', unit: 'min', active: false },
        { label: 'h', val: '610,839.79', unit: 'h', active: false },
        { label: 'days', val: '25,451.66', unit: 'd', active: false },
        { label: '÷ 365 → years', val: '≈ 69.73', unit: 'yrs', active: true },
      ],
    },
    { short: 'Result', title: 'Putting it all together', final: true },
  ];

  // ── Reactive state ─────────────────────────────────────────────────
  let selectedTier = $state('low');
  let customRate = $state(1000);
  let activeTab = $state('volume');
  let stepIdx = $state(0);
  let hoveredExp = $state(null);
  let tooltipX = $state(0);
  let tooltipY = $state(0);

  // ── Derived ────────────────────────────────────────────────────────

  let bSec = $derived(customRate * BYTES);
  let bMin = $derived(bSec * 60);
  let bHour = $derived(bSec * 3600);
  let bDay = $derived(bSec * 86400);
  let bYear = $derived(bSec * 86400 * 365);
  let bYearFmt = $derived(fmtBytes(bYear));
  let totalIds = $derived(EPOCH_MS * (customRate / 1000));
  let totalData = $derived(totalIds * BYTES);
  let yearIds = $derived(customRate * 86400 * 365);
  let epochPct = $derived((1 / EPOCH_YEARS * 100).toFixed(2));
  let step = $derived(STEPS[stepIdx]);
  $effect(() => { if (activeTab === 'exponents') drawChart(); });

  // ── Helpers ────────────────────────────────────────────────────────
  function fmtBytes(b) {
    if (b < 1024)      return [b.toFixed(0), 'B'];
    if (b < 1024**2)   return [(b/1024).toFixed(2), 'KB'];
    if (b < 1024**3)   return [(b/1024**2).toFixed(2), 'MB'];
    if (b < 1024**4)   return [(b/1024**3).toFixed(2), 'GB'];
    return [(b/1024**4).toFixed(2), 'TB'];
  }
  function fmtBig(n) {
    if (n >= 1e12) return (n/1e12).toFixed(2) + ' trillion';
    if (n >= 1e9)  return (n/1e9).toFixed(2) + ' billion';
    if (n >= 1e6)  return (n/1e6).toFixed(2) + ' million';
    return n.toLocaleString('en-US');
  }
  function fmtShort(b) {
    if (b < 1024**3) return (b/1024**2).toFixed(1) + ' MB';
    if (b < 1024**4) return (b/1024**3).toFixed(1) + ' GB';
    return (b/1024**4).toFixed(1) + ' TB';
  }
  function selectTier(key) {
    selectedTier = key;
    customRate = TIERS.find(t => t.key === key).rate;
  }
  function onSlider(e) {
    customRate = +e.target.value;
    const match = TIERS.find(t => t.rate === customRate);
    selectedTier = match ? match.key : '';
  }

  // ── Chart ──────────────────────────────────────────────────────────
  async function drawChart() {
    await tick();
    const canvas = document.getElementById('expCanvas');
    if (!canvas) return;
    const dpr = window.devicePixelRatio || 1;
    const W   = canvas.parentElement.clientWidth;
    const H   = 360;
    canvas.width  = W * dpr;
    canvas.height = H * dpr;
    canvas.style.width  = W + 'px';
    canvas.style.height = H + 'px';
    const ctx = canvas.getContext('2d');
    ctx.scale(dpr, dpr);

    const PAD = { top: 20, right: 24, bottom: 44, left: 68 };
    const cW  = W - PAD.left - PAD.right;
    const cH  = H - PAD.top  - PAD.bottom;
    const N   = 45;
    const logMin = 0, logMax = Math.log10(Math.pow(2, N));

    const xPos = e  => PAD.left + (e / N) * cW;
    const yPos = ms => PAD.top + cH - ((Math.log10(Math.max(ms,1)) - logMin) / (logMax - logMin)) * cH;

    const isDark  = window.matchMedia('(prefers-color-scheme: dark)').matches;
    const gridCol = isDark ? 'rgba(255,255,255,0.05)' : 'rgba(0,0,0,0.05)';
    const axCol   = isDark ? 'rgba(255,255,255,0.2)'  : 'rgba(0,0,0,0.2)';
    const txtCol  = isDark ? '#64748b' : '#888780';

    ctx.font = '11px monospace';

    const gMs  = [1, 1000, 60000, 3600000, 86400000, 31536000000, EPOCH_MS];
    const gLbl = ['1 ms','1 s','1 min','1 h','1 dan','1 god.','2⁴¹−1'];
    gMs.forEach((ms, i) => {
      const y = yPos(ms);
      ctx.strokeStyle = gridCol; ctx.lineWidth = 0.5;
      ctx.beginPath(); ctx.moveTo(PAD.left, y); ctx.lineTo(PAD.left + cW, y); ctx.stroke();
      ctx.fillStyle = txtCol; ctx.textAlign = 'right'; ctx.textBaseline = 'middle';
      ctx.fillText(gLbl[i], PAD.left - 6, y);
    });

    for (let e = 0; e <= N; e += 5) {
      const x = xPos(e);
      ctx.strokeStyle = gridCol; ctx.lineWidth = 0.5;
      ctx.beginPath(); ctx.moveTo(x, PAD.top); ctx.lineTo(x, PAD.top + cH); ctx.stroke();
      ctx.fillStyle = txtCol; ctx.textAlign = 'center'; ctx.textBaseline = 'top';
      ctx.fillText('2^' + e, x, PAD.top + cH + 7);
    }

    ctx.strokeStyle = axCol; ctx.lineWidth = 0.5;
    ctx.beginPath();
    ctx.moveTo(PAD.left, PAD.top); ctx.lineTo(PAD.left, PAD.top + cH);
    ctx.moveTo(PAD.left, PAD.top + cH); ctx.lineTo(PAD.left + cW, PAD.top + cH);
    ctx.stroke();

    ctx.strokeStyle = isDark ? 'rgba(55,138,221,0.3)' : 'rgba(55,138,221,0.45)';
    ctx.lineWidth = 1.5;
    ctx.beginPath();
    EXPONENTS.forEach((pt, i) => {
      const x = xPos(pt.e), y = yPos(pt.ms);
      i === 0 ? ctx.moveTo(x, y) : ctx.lineTo(x, y);
    });
    ctx.stroke();

    ctx.strokeStyle = 'rgba(226,75,74,0.45)'; ctx.lineWidth = 1;
    ctx.setLineDash([4,3]);
    ctx.beginPath(); ctx.moveTo(xPos(41), PAD.top); ctx.lineTo(xPos(41), PAD.top + cH); ctx.stroke();
    ctx.setLineDash([]);

    EXPONENTS.forEach(pt => {
      const isEpoch = pt.e === 41, isMil = !!pt.milestone && !isEpoch;
      ctx.beginPath();
      ctx.arc(xPos(pt.e), yPos(pt.ms), isEpoch ? 7 : isMil ? 5.5 : 3.5, 0, Math.PI*2);
      ctx.fillStyle = isEpoch ? '#E24B4A' : isMil ? '#EF9F27' : '#378ADD';
      ctx.fill();
    });

    canvas._pts = EXPONENTS.map(pt => ({ x: xPos(pt.e), y: yPos(pt.ms), e: pt.e }));
  }

  function onCanvasMove(ev) {
    const canvas = document.getElementById('expCanvas');
    if (!canvas?._pts) return;
    const r = canvas.getBoundingClientRect();
    const mx = ev.clientX - r.left, my = ev.clientY - r.top;
    let closest = null, minD = 18;
    canvas._pts.forEach(pt => {
      const d = Math.hypot(pt.x - mx, pt.y - my);
      if (d < minD) { minD = d; closest = pt.e; }
    });
    hoveredExp = closest;
    if (closest !== null) { tooltipX = mx + 14; tooltipY = Math.max(0, my - 10); }
  }
  function onCanvasLeave() { hoveredExp = null; }
</script>

<!-- ── Markup ──────────────────────────────────────────────────────── -->
<div class="app">

  <header>
    <span class="tag">Distributed Systems · ID Generator</span>
    <h1>Snowflake ID <span class="c-cyan">Throughput</span> &amp; Pricing</h1>
    <p class="sub">
      Based on <code>2<sup>41</sup> − 1 = 2,199,023,255,551 ms</code> timestamp epoch (~69 years).
      Each ID = <code>8 bytes</code>.
    </p>
  </header>

  <div class="epoch-pill">
    <span class="ep-f">2,199,023,255,551 ms ÷ 1000 ÷ 60 ÷ 60 ÷ 24 ÷ 365</span>
    <span class="ep-b">≈ 69.73 years · 2<sup>41</sup> − 1</span>
  </div>

  <!-- Tier selector — shared across all tabs -->
  <section class="section">
    <div class="slabel">01 · Load profile</div>
    <div class="tiers">
      {#each TIERS as t}
        <button class="tc" class:tc-on={selectedTier === t.key}
          style="--tc:{t.color}" onclick={() => selectTier(t.key)}>
          <span class="tc-dot"></span>
          <span class="tc-name">{t.name}</span>
          <span class="tc-rate">{t.rate.toLocaleString('en-US')} IDs/sec</span>
          <span class="tc-desc">{t.label}</span>
        </button>
      {/each}
    </div>
  </section>

  <div class="slider-row">
    <span class="sl-lbl">Custom rate</span>
    <input type="range" min="100" max="10000000" step="100"
      bind:value={customRate} oninput={onSlider} />
    <span class="sl-val">{customRate.toLocaleString('en-US')} IDs/s</span>
  </div>

  <!-- Tab bar -->
  <div class="tabs">
    {#each [['volume','Data volume'],['pricing','Pricing'],['exponents','Powers of 2']] as [k,lbl]}
      <button class:tab-on={activeTab===k} onclick={() => activeTab=k}>{lbl}</button>
    {/each}
  </div>

  <!-- ══════════════ TAB: VOLUME ══════════════ -->
  {#if activeTab === 'volume'}

    <section class="section">
      <div class="slabel">02 · Data volume per timeframe</div>
      <div class="vgrid">
        {#each [['Per second',bSec,customRate],['Per minute',bMin,customRate*60],
                ['Per hour',bHour,customRate*3600],['Per day',bDay,customRate*86400]] as [lbl,b,ids]}
          {@const [v,u] = fmtBytes(b)}
          <div class="vc">
            <div class="vc-lbl">{lbl}</div>
            <div class="vc-val">{v}<span class="vc-u">{u}</span></div>
            <div class="vc-ids">{fmtBig(ids)} IDs</div>
          </div>
        {/each}
        <div class="vc wide">
          <div class="vc-lbl">Per year</div>
          <div class="vc-val">{bYearFmt[0]}<span class="vc-u">{bYearFmt[1]}</span></div>
          <div class="vc-ids">{fmtBig(yearIds)} IDs · continuous at selected rate</div>
        </div>
      </div>
    </section>

    <section class="section">
      <div class="slabel">03 · Epoch exhaustion</div>
      <div class="ecard">
        <div class="erows">
          {#each [
            ['Total IDs available (2⁴¹ ms × rate)', fmtBig(totalIds)+' IDs', 'c-cyan'],
            ['Total data at epoch end', fmtBytes(totalData).join(' '), 'c-orange'],
            ['IDs generated after 1 year', fmtBig(yearIds)+' IDs', ''],
            ['Timestamp exhaustion', '~69.73 years (fixed by 2⁴¹)', 'c-green'],
          ] as [lbl,val,cls]}
            <div class="erow">
              <span>{lbl}</span><span class={cls}>{val}</span>
            </div>
          {/each}
        </div>
        <div class="prog-meta">
          <span>Year 0</span><span>Year 1 = {epochPct}% elapsed</span><span>Year 69.73</span>
        </div>
        <div class="prog-bar"><div class="prog-fill" style="width:{epochPct}%"></div></div>
        <div class="bdown">
          {#each [[10,bYear*10],[25,bYear*25],[50,bYear*50],[69,bYear*EPOCH_YEARS]] as [y,b]}
            <div class="bd">
              <div class="bd-v">{fmtShort(b)}</div>
              <div class="bd-l">{y}yr data</div>
            </div>
          {/each}
        </div>
      </div>
    </section>

    <p class="fnote">
      <b>Note:</b> 8 bytes/ID = raw 64-bit integer.
      Actual DB storage (indexes, WAL, MVCC) typically <b>3–5× higher</b>.
      Timestamp epoch governs ID uniqueness window — independent of storage capacity.
    </p>

  <!-- ══════════════ TAB: PRICING ══════════════ -->
  {:else if activeTab === 'pricing'}

    <section class="section">
      <div class="slabel">02 · Recommended pricing model</div>
      <div class="plist">
        {#each TIERS as t}
          <div class="pcard" class:pcard-on={selectedTier===t.key} style="--tc:{t.color}">
            <div class="pc-l">
              <div class="pc-head">
                <span class="pc-dot"></span>
                <span class="pc-name">{t.name}</span>
                <span class="pc-hz">{t.rate.toLocaleString('en-US')} IDs/s</span>
              </div>
              <span class="pc-model {t.modelClass}">{t.model}</span>
              <p class="pc-rat">{t.rationale}</p>
              <div class="pc-pros">
                {#each t.pros as p}
                  <span class="pc-pro {t.modelClass}-pro">{p}</span>
                {/each}
              </div>
            </div>
            <div class="pc-r">
              <div class="pc-price">{t.price}</div>
              <div class="pc-psub">{t.priceSub}</div>
            </div>
          </div>
        {/each}
      </div>
      <div class="insight">
        <b>Core principle:</b> billing complexity should match buyer sophistication.
        Solo devs need flat fees. SaaS teams expect usage billing. Enterprise procurement
        requires fixed contracts. For CEE market: slightly lower per-million rates with
        a meaningful free tier outperform pure pay-as-you-go.
      </div>
    </section>

  <!-- ══════════════ TAB: POWERS OF 2 ══════════════ -->
  {:else if activeTab === 'exponents'}

    <!-- A: Why powers of 2 -->
    <section class="section">
      <div class="slabel">02 · Why powers of 2?</div>
      <div class="mint-text">
        Computers store numbers in binary — each additional bit <em>doubles</em> the range.
        Powers of 2 are therefore the natural unit boundaries in computing.
        The chart uses a <b>logarithmic y-axis</b> because on a linear scale,
        2⁴¹ would be the only visible point — everything else would appear flat against the axis.
      </div>
      <div class="mf-row">
        <div class="mf">
          <div class="mf-lbl">General form</div>
          <div class="mf-val">2ⁿ ms</div>
          <div class="mf-sub">n bits → 2ⁿ distinct values</div>
        </div>
        <div class="mf">
          <div class="mf-lbl">Snowflake epoch</div>
          <div class="mf-val c-cyan">2⁴¹ − 1</div>
          <div class="mf-sub">= 2,199,023,255,551 ms</div>
        </div>
        <div class="mf">
          <div class="mf-lbl">Conversion to years</div>
          <div class="mf-val c-orange">÷ 3.156 × 10¹⁰</div>
          <div class="mf-sub">÷1000 ÷60 ÷60 ÷24 ÷365</div>
        </div>
      </div>
    </section>

    <!-- B: Step-by-step stepper -->
    <section class="section">
      <div class="slabel">03 · Step by step — from ms to years</div>

      <div class="snav">
        {#each STEPS as s, i}
          <button class="sn-dot" class:sn-on={i===stepIdx} class:sn-done={i<stepIdx}
            onclick={() => stepIdx=i} title={s.short}>{i+1}</button>
          {#if i < STEPS.length-1}
            <span class="sn-line" class:sn-ldone={i<stepIdx}></span>
          {/if}
        {/each}
      </div>
      <div class="sn-labels">
        {#each STEPS as s, i}
          <span class="snl" class:snl-on={i===stepIdx}>{s.short}</span>
        {/each}
      </div>

      <div class="spanel">

        {#if step.final}
          <div class="final-big">
            <div class="fb-num">≈ 69.73 <span class="fb-u">years</span></div>
            <div class="fb-sub">2⁴¹ − 1 milliseconds</div>
          </div>
          <div class="eq-box">
            <div class="eq-lbl">Compact formula</div>
            <div class="eq-chain">
              <span class="c-cyan">(2⁴¹ − 1)</span>
              <span class="dim"> ÷ 1,000 ÷ 60 ÷ 60 ÷ 24 ÷ 365 = </span>
              <span class="c-green">69.73 yrs</span>
            </div>
            <div class="eq-alt">
              ili: <span class="c-cyan">(2⁴¹ − 1)</span>
              <span class="dim"> ÷ </span><span class="c-orange">31,536,000,000</span>
              <span class="dim"> = </span><span class="c-green">69.73</span>
            </div>
          </div>
          <div class="sum3">
            <div class="s3c"><div class="s3v c-cyan">2.2 × 10¹²</div><div class="s3l">milliseconds</div></div>
            <div class="s3c"><div class="s3v c-orange">25,451</div><div class="s3l">days</div></div>
            <div class="s3c"><div class="s3v c-green">69.73</div><div class="s3l">years</div></div>
          </div>
          <div class="why-box">
            <b>Why exactly ~70 years?</b>
            The Snowflake epoch starts November 1, 2010. Adding 69.73 years: 2010 + 69.73 ≈ <b>2079/2080</b> —
            far enough that no one writing code today needs to worry about overflow in their working lifetime.
            Same engineering principle as Unix time (1970 → 2038 problem).
          </div>

        {:else}
          <div class="step-title">{step.title}</div>
          <div class="eq-box">
            <div class="eq-lbl">Calculation</div>
            <div class="eq-big">
              <span class="dim">{step.eq} = </span>
              <span class="c-green">{step.result}</span>
              <span class="dim"> {step.unit}</span>
            </div>
            <div class="eq-expl">{@html step.explain}</div>
          </div>

          <div class="chain">
            {#each step.chain as row}
              <div class="crow" class:crow-on={row.active}>
                <span class="crow-lbl">{row.label}</span>
                <span class="crow-val" class:crow-val-on={row.active}>{row.val}</span>
                <span class="crow-u">{row.unit}</span>
              </div>
            {/each}
          </div>

          {#if step.showBits}
            <div class="bits-wrap">
              <div class="bits-row">
                <div class="bit bit-sign">s</div>
                {#each {length:41} as _}<div class="bit bit-ts"></div>{/each}
                {#each {length:10} as _}<div class="bit bit-mac"></div>{/each}
                {#each {length:12} as _}<div class="bit bit-seq"></div>{/each}
              </div>
              <div class="bits-legend">
                <span class="bl bl-sign">1b sign</span>
                <span class="bl bl-ts">41b timestamp ← what we convert to years</span>
                <span class="bl bl-mac">10b machine</span>
                <span class="bl bl-seq">12b sequence</span>
              </div>
            </div>
          {/if}

          {#if step.why}
            <div class="why-box">{@html step.why}</div>
          {/if}
        {/if}

        <div class="snav-row">
          <button class="snav-btn" onclick={() => stepIdx--} disabled={stepIdx===0}>← back</button>
          <span class="snav-c">{stepIdx+1} / {STEPS.length}</span>
          <button class="snav-btn snav-fwd" onclick={() => stepIdx++} disabled={stepIdx===STEPS.length-1}>next →</button>
        </div>
      </div>
    </section>

    <!-- C: Log chart -->
    <section class="section">
      <div class="slabel">04 · Logarithmic scale — hover any point</div>
      <div class="chart-wrap" onmousemove={onCanvasMove} onmouseleave={onCanvasLeave}>
        <canvas id="expCanvas"></canvas>
        {#if hoveredExp !== null}
          {@const pt = EXPONENTS[hoveredExp]}
          <div class="ctt" style="left:{tooltipX}px;top:{tooltipY}px">
            <div class="ctt-exp">2<sup>{pt.e}</sup> = {pt.ms.toLocaleString('en-US')} ms</div>
            <div class="ctt-h">{pt.humanMs}</div>
            {#if pt.milestone}
              <div class="ctt-tag">{pt.milestone.label}</div>
              <div class="ctt-desc">{pt.milestone.desc}</div>
            {/if}
          </div>
        {/if}
      </div>
      <div class="chart-legend">
        <span class="cl"><span class="cl-dot" style="background:#378ADD"></span>Power of 2</span>
        <span class="cl"><span class="cl-dot" style="background:#EF9F27"></span>Milestone</span>
        <span class="cl"><span class="cl-dot" style="background:#E24B4A;width:14px;height:3px;border-radius:0"></span>Snowflake 2⁴¹</span>
      </div>
    </section>

    <!-- D: Reference table -->
    <section class="section">
      <div class="slabel">05 · Key milestones reference</div>
      <div class="reftbl">
        <div class="rt-h">
          <span>Potencija</span><span>Vrijednost (ms)</span>
          <span>Human time</span><span>Significance</span>
        </div>
        {#each EXPONENTS.filter(p => p.milestone) as pt}
          <div class="rt-r" class:rt-epoch={pt.e===41}>
            <span class="c-cyan">2<sup>{pt.e}</sup></span>
            <span class="dim">{pt.ms.toLocaleString('en-US')}</span>
            <span>{pt.humanMs}</span>
            <span class="rt-sig">{pt.milestone.desc}</span>
          </div>
        {/each}
      </div>
    </section>

    <div class="math-note">
      <div class="mn-section">
        <b>Who is this for?</b>
        <p>
          This tool is for anyone who works with or designs distributed systems that need globally unique IDs —
          specifically engineers choosing how many bits to allocate to a timestamp field, architects
          designing ID schemes for multi-tenant or high-throughput platforms, and developers who want
          to understand <em>why</em> Snowflake uses exactly 41 bits.
        </p>
        <ul>
          <li><b>Backend engineers</b> — choosing between uint32, uint48, or uint64 timestamp fields; understanding overflow risk for your specific launch year</li>
          <li><b>Distributed systems architects</b> — designing ID schemes for fintech, ad-tech, SaaS platforms; balancing time range vs. throughput vs. machine count in the bit layout</li>
          <li><b>Engineering managers &amp; technical leads</b> — estimating raw storage growth from ID generation alone; making the case for a custom epoch vs. Unix epoch (1970)</li>
          <li><b>Students &amp; self-taught developers</b> — understanding why powers of 2 are natural boundaries in computing and how logarithmic scale reveals structure that linear scale hides</li>
        </ul>
      </div>

      <div class="mn-section">
        <b>Does generation rate affect the 69-year window?</b>
        <p>
          No — and this is the most common misconception. Rate and the timestamp window are
          completely independent. The 69 years comes purely from the <em>number of bits</em> (41),
          not from how many IDs you generate per second.
        </p>
        <p>
          Think of it as a clock and a turnstile. The <b>clock</b> (timestamp bits) ticks forward
          once per millisecond regardless of load — it runs out in 69 years whether you generated
          1 ID or 1 million IDs per millisecond. The <b>turnstile</b> (12-bit sequence field)
          counts how many IDs pass per clock tick — up to 2¹² = 4,096 per millisecond per machine.
          Spinning the turnstile faster does not make the clock run faster.
        </p>
        <p>
          What rate <em>does</em> affect is <b>storage</b> — which is what the Data Volume tab
          calculates. 1M IDs/sec for 69 years generates vastly more data than 1K IDs/sec,
          but both generators hit the timestamp overflow at the same moment: around <b>2079–2080</b>.
        </p>
      </div>

      <div class="mn-section">
        <b>Why 2079 and not some other year?</b>
        <p>
          The timestamp counts milliseconds elapsed since a <b>custom epoch</b> — Twitter's original
          Snowflake used November 4, 2010 as its start date. Adding 69.7 years gives ~2079.
          This is intentional: using Unix epoch (January 1, 1970) would mean ~55 years of
          the 69-year budget were already spent by 2025, leaving only ~14 years before overflow.
          A custom epoch close to the system's launch date gives the full window.
          The analogy is Unix 32-bit time: seconds since 1970, overflows in 2038 — the Y2K38 problem.
          Snowflake solves the same problem with more bits and finer granularity.
        </p>
      </div>

      <div class="mn-section">
        <b>What does UTC have to do with any of this?</b>
        <p>
          More than most people realise. The 69-year window itself is not caused by UTC —
          that comes purely from bit count, as explained above. But UTC is what makes the
          timestamp field <em>trustworthy</em> across a distributed cluster, and getting it
          wrong breaks ID ordering in ways that are very hard to debug.
        </p>
        <p>
          Snowflake timestamps are milliseconds since epoch measured in <b>UTC</b> — not local
          time, not the server's configured timezone. This matters for three reasons:
        </p>
        <ul>
          <li><b>Ordering guarantee</b> — IDs are supposed to be roughly sortable by creation time. If node A runs on UTC+1 and node B runs on UTC, node A's timestamps will appear 3,600,000 ms (1 hour) ahead of node B's for the same wall-clock moment. IDs from node B will sort <em>before</em> IDs from node A even if they were generated later.</li>
          <li><b>DST clock shifts</b> — local time jumps backward 1 hour twice a year in most timezones. If your generator uses local time, the timestamp field goes backward for that hour, producing IDs that are <em>lower</em> than IDs generated an hour earlier. This breaks any index or sort order that relies on ID monotonicity.</li>
          <li><b>Leap seconds</b> — UTC itself occasionally inserts a leap second to stay aligned with Earth's rotation. Unix timestamps (and therefore Snowflake) handle this by smearing or ignoring the extra second rather than representing it literally. The practical effect is a ~1ms drift at most — acceptable for ID generation, but worth knowing if you are building time-series analysis on top of Snowflake IDs.</li>
        </ul>
        <p>
          The rule is simple: <b>every node in your cluster must use UTC as its system clock</b>,
          and clocks must be synchronised via NTP (Network Time Protocol) to within a few milliseconds
          of each other. Without NTP, two nodes can drift apart — one running slightly fast,
          one slightly slow — causing their ID ranges to overlap, which defeats the uniqueness guarantee
          that the machine ID bits are supposed to provide.
        </p>
        <p>
          This is also why cloud providers (AWS, GCP, Azure) run NTP servers inside their networks
          and why Kubernetes and Docker strongly recommend keeping host clock sync enabled.
          It is not just good practice — for Snowflake-style ID generation, it is a correctness requirement.
        </p>
      </div>
    </div>

  {/if}

</div>

<!-- ── Styles ──────────────────────────────────────────────────────── -->
<style>
  @import url('https://fonts.googleapis.com/css2?family=Inter:wght@400;500&family=Space+Mono:wght@400;700&display=swap');
  :global(html), :global(body) {
    margin: 0; padding: 0;
    background: #0d0f14;
    min-height: 100vh;
  }

  .app {
    max-width:1160px; margin:0 auto; padding:52px 48px 80px;
    font-family:'Inter',system-ui,sans-serif; color:#cbd5e1; background:#0d0f14;
    background-image:
      linear-gradient(rgba(0,229,255,0.025) 1px,transparent 1px),
      linear-gradient(90deg,rgba(0,229,255,0.025) 1px,transparent 1px);
    background-size:40px 40px;
  }

  header { margin-bottom:34px; }
  .tag {
    font-family:'Space Mono',monospace; font-size:10px; letter-spacing:0.12em;
    color:#60a5fa; text-transform:uppercase; border:1px solid rgba(0,229,255,0.3);
    display:inline-block; padding:4px 12px; margin-bottom:16px;
  }
  h1 { font-size:clamp(22px,3.5vw,36px); font-weight:500; letter-spacing:-0.01em; line-height:1.15; margin:0 0 10px; }
  .sub { font-family:'Space Mono',monospace; font-size:12px; color:#4a5568; line-height:1.7; margin:0; }
  .sub code { background:rgba(0,229,255,0.08); color:#60a5fa; padding:1px 6px; border-radius:3px; }

  .c-cyan   { color:#60a5fa; }
  .c-orange { color:#ff6b35; }
  .c-green  { color:#86efac; }
  .dim      { color:#4a5568; }

  .epoch-pill {
    display:flex; align-items:center; gap:16px; flex-wrap:wrap;
    background:#111520; border:1px solid #1e2a3a; padding:13px 18px; margin-bottom:28px;
  }
  .ep-f { font-family:'Space Mono',monospace; font-size:12px; color:#4a5568; flex:1; }
  .ep-b { font-family:'Space Mono',monospace; font-size:11px; color:#86efac;
          border:1px solid rgba(168,255,62,0.3); padding:3px 10px; white-space:nowrap; }

  .section { margin-bottom:28px; }
  .slabel {
    font-family:'Space Mono',monospace; font-size:10px; letter-spacing:0.18em;
    color:#4a5568; text-transform:uppercase; margin-bottom:12px;
  }

  .tiers { display:grid; grid-template-columns:repeat(3,1fr); gap:10px; }
  .tc {
    background:#111520; border:2px solid #1e2a3a; padding:16px 14px;
    cursor:pointer; text-align:left; display:flex; flex-direction:column; gap:3px;
    transition:border-color 0.2s,background 0.2s; font-family:'Inter',system-ui,sans-serif; color:#e2e8f0;
  }
  .tc.tc-on { border-color:var(--tc); background:color-mix(in srgb,var(--tc) 6%,#0f1219); }
  .tc-dot  { width:8px; height:8px; border-radius:50%; background:var(--tc); margin-bottom:6px; }
  .tc-name { font-weight:600; font-size:13px; }
  .tc-rate { font-family:'Space Mono',monospace; font-size:11px; color:var(--tc); }
  .tc-desc { font-size:11px; color:#4a5568; line-height:1.5; }

  .slider-row {
    display:flex; align-items:center; gap:14px; background:#111520;
    border:1px solid #1e2a3a; padding:14px 18px; margin-bottom:24px; flex-wrap:wrap;
  }
  .sl-lbl { font-family:'Space Mono',monospace; font-size:11px; color:#4a5568; white-space:nowrap; }
  .slider-row input[type=range] {
    flex:1; min-width:120px; height:3px; -webkit-appearance:none; appearance:none;
    background:#1e2a3a; outline:none; cursor:pointer;
  }
  .slider-row input[type=range]::-webkit-slider-thumb {
    -webkit-appearance:none; width:15px; height:15px; border-radius:50%; background:#60a5fa; cursor:pointer;
  }
  .sl-val { font-family:'Space Mono',monospace; font-size:12px; color:#60a5fa; min-width:120px; text-align:right; }

  .tabs { display:flex; border-bottom:1px solid #1e2a3a; margin-bottom:22px; }
  .tabs button {
    background:none; border:none; border-bottom:2px solid transparent; margin-bottom:-1px;
    padding:9px 18px; font-family:'Inter',system-ui,sans-serif; font-size:13px;
    color:#4a5568; cursor:pointer; transition:color 0.2s,border-color 0.2s;
  }
  .tabs button.tab-on { color:#60a5fa; border-bottom-color:#60a5fa; }

  .vgrid { display:grid; grid-template-columns:repeat(2,1fr); gap:10px; }
  .vc { background:#111520; border:1px solid #1e2a3a; padding:18px; }
  .vc.wide { grid-column:span 2; }
  .vc-lbl { font-family:'Space Mono',monospace; font-size:10px; letter-spacing:0.14em;
            color:#4a5568; text-transform:uppercase; margin-bottom:8px; }
  .vc-val { font-family:'Space Mono',monospace; font-size:clamp(20px,3.5vw,32px);
            font-weight:700; color:#e2e8f0; line-height:1; margin-bottom:5px; }
  .vc-u   { font-size:0.45em; color:#4a5568; margin-left:4px; }
  .vc-ids { font-family:'Space Mono',monospace; font-size:11px; color:#4a5568; }

  .ecard { background:#111520; border:1px solid #1e2a3a; padding:20px; }
  .erows { margin-bottom:18px; }
  .erow {
    display:flex; justify-content:space-between; align-items:baseline;
    gap:14px; padding:8px 0; border-bottom:1px solid #1e2a3a; font-size:13px;
  }
  .erow:last-child { border-bottom:none; }
  .erow span:first-child { color:#94a3b8; }
  .erow span:last-child { font-family:'Space Mono',monospace; font-size:12px; color:#e2e8f0; }
  .prog-meta {
    display:flex; justify-content:space-between;
    font-family:'Space Mono',monospace; font-size:10px; color:#4a5568; margin-bottom:7px;
  }
  .prog-bar { height:5px; background:#1e2a3a; overflow:hidden; margin-bottom:18px; }
  .prog-fill { height:100%; background:linear-gradient(90deg,#60a5fa,#ff6b35); transition:width 0.4s; }
  .bdown { display:grid; grid-template-columns:repeat(4,1fr); gap:8px; }
  .bd { background:rgba(0,229,255,0.04); border:1px solid #1e2a3a; padding:10px; text-align:center; }
  .bd-v { font-family:'Space Mono',monospace; font-size:12px; color:#60a5fa; margin-bottom:3px; }
  .bd-l { font-size:10px; color:#4a5568; text-transform:uppercase; letter-spacing:0.1em; }

  .fnote {
    font-family:'Space Mono',monospace; font-size:11px; color:#4a5568;
    border-top:1px solid #1e2a3a; padding-top:16px; line-height:1.8;
  }
  .fnote b { color:#ff6b35; }

  .plist { display:flex; flex-direction:column; gap:10px; margin-bottom:16px; }
  .pcard {
    background:#111520; border:2px solid #1e2a3a; padding:18px;
    display:grid; grid-template-columns:1fr auto; gap:18px; transition:border-color 0.2s;
  }
  .pcard.pcard-on { border-color:var(--tc); background:color-mix(in srgb,var(--tc) 4%,#0f1219); }
  .pc-head { display:flex; align-items:center; gap:10px; margin-bottom:10px; flex-wrap:wrap; }
  .pc-dot  { width:8px; height:8px; border-radius:50%; background:var(--tc); flex-shrink:0; }
  .pc-name { font-weight:600; font-size:14px; }
  .pc-hz   { font-family:'Space Mono',monospace; font-size:11px; color:#4a5568; }
  .pc-model {
    font-size:11px; font-weight:600; letter-spacing:0.08em; text-transform:uppercase;
    padding:3px 10px; border-radius:3px; display:inline-block; margin-bottom:9px;
  }
  .model-low  { background:rgba(74,222,128,0.12); color:#4ade80; }
  .model-med  { background:rgba(250,204,21,0.12); color:#facc15; }
  .model-high { background:rgba(248,113,113,0.12); color:#f87171; }
  .pc-rat  { font-size:12px; color:#94a3b8; line-height:1.6; margin:0 0 10px; }
  .pc-pros { display:flex; flex-wrap:wrap; gap:6px; }
  .pc-pro  { font-size:11px; padding:2px 8px; border-radius:3px; border:1px solid; }
  .model-low-pro  { background:rgba(74,222,128,0.08); color:#4ade80; border-color:rgba(74,222,128,0.3); }
  .model-med-pro  { background:rgba(250,204,21,0.08); color:#facc15; border-color:rgba(250,204,21,0.3); }
  .model-high-pro { background:rgba(248,113,113,0.08); color:#f87171; border-color:rgba(248,113,113,0.3); }
  .pc-r     { text-align:right; min-width:150px; flex-shrink:0; }
  .pc-price { font-family:'Space Mono',monospace; font-size:17px; font-weight:700;
              color:#e2e8f0; margin-bottom:5px; line-height:1.2; }
  .pc-psub  { font-family:'Space Mono',monospace; font-size:11px; color:#4a5568; line-height:1.6; }
  .insight  { background:rgba(0,229,255,0.04); border:1px solid rgba(0,229,255,0.15);
              padding:15px 18px; font-size:13px; color:#94a3b8; line-height:1.7; }
  .insight b { color:#e2e8f0; }

  .mint-text {
    background:#111520; border:1px solid #1e2a3a; border-left:3px solid #60a5fa;
    padding:15px 18px; font-size:13px; color:#94a3b8; line-height:1.75; margin-bottom:12px;
  }
  .mint-text b  { color:#e2e8f0; }
  .mint-text em { color:#facc15; font-style:normal; }
  .mf-row { display:grid; grid-template-columns:repeat(3,1fr); gap:10px; }
  .mf { background:#111520; border:1px solid #1e2a3a; padding:13px 15px; text-align:center; }
  .mf-lbl { font-family:'Space Mono',monospace; font-size:10px; letter-spacing:0.12em;
            color:#4a5568; text-transform:uppercase; margin-bottom:7px; }
  .mf-val { font-family:'Space Mono',monospace; font-size:18px; font-weight:700;
            color:#e2e8f0; margin-bottom:5px; }
  .mf-sub { font-family:'Space Mono',monospace; font-size:10px; color:#4a5568; line-height:1.5; }

  .snav {
    display:flex; align-items:center; overflow-x:auto; scrollbar-width:none;
    margin-bottom:6px; padding-bottom:2px;
  }
  .snav::-webkit-scrollbar { display:none; }
  .sn-dot {
    width:26px; height:26px; border-radius:50%; flex-shrink:0;
    background:#1e2a3a; border:1px solid #2d3748; color:#4a5568;
    font-size:11px; cursor:pointer; display:flex; align-items:center; justify-content:center;
    transition:all 0.2s; font-family:'Space Mono',monospace;
  }
  .sn-dot.sn-on   { background:#60a5fa; border-color:#60a5fa; color:#0a0c10; }
  .sn-dot.sn-done { background:#0f3040; border-color:#60a5fa; color:#60a5fa; }
  .sn-line { flex:1; height:1px; background:#1e2a3a; min-width:6px; max-width:36px; }
  .sn-line.sn-ldone { background:#60a5fa; opacity:0.35; }
  .sn-labels { display:flex; overflow-x:auto; scrollbar-width:none; margin-bottom:16px; }
  .sn-labels::-webkit-scrollbar { display:none; }
  .snl { font-family:'Space Mono',monospace; font-size:10px; color:#4a5568;
         flex:1; text-align:center; min-width:36px; white-space:nowrap; padding:0 2px; }
  .snl.snl-on { color:#60a5fa; }

  .spanel { animation:fadeIn 0.18s ease; }
  @keyframes fadeIn { from { opacity:0; transform:translateY(3px); } to { opacity:1; transform:none; } }
  .step-title { font-size:15px; font-weight:700; color:#e2e8f0; margin-bottom:14px; }

  .eq-box {
    background:#111520; border:1px solid #1e2a3a; border-left:3px solid #60a5fa;
    padding:16px 18px; margin-bottom:12px;
  }
  .eq-lbl { font-family:'Space Mono',monospace; font-size:10px; letter-spacing:0.14em;
            color:#4a5568; text-transform:uppercase; margin-bottom:10px; }
  .eq-big { font-family:'Space Mono',monospace; font-size:clamp(13px,2.2vw,17px);
            color:#94a3b8; line-height:1.6; margin-bottom:10px; }
  .eq-expl { font-size:12px; color:#64748b; line-height:1.7; border-top:1px solid #1e2a3a; padding-top:10px; }
  .eq-chain {
    font-family:'Space Mono',monospace; font-size:clamp(13px,2vw,16px);
    line-height:2; display:flex; flex-wrap:wrap; align-items:baseline; gap:4px; margin-bottom:8px;
  }
  .eq-alt { font-family:'Space Mono',monospace; font-size:12px; color:#4a5568; }

  .chain { background:#111520; border:1px solid #1e2a3a; margin-bottom:12px; }
  .crow {
    display:grid; grid-template-columns:140px 1fr 55px; gap:10px;
    padding:9px 14px; border-bottom:1px solid #1e2a3a;
    font-size:12px; font-family:'Space Mono',monospace; align-items:baseline;
  }
  .crow:last-child { border-bottom:none; }
  .crow.crow-on { background:rgba(0,229,255,0.05); }
  .crow-lbl { color:#4a5568; }
  .crow-val { color:#94a3b8; text-align:right; }
  .crow-val.crow-val-on { color:#86efac; font-weight:700; }
  .crow-u { color:#4a5568; font-size:10px; }

  .bits-wrap { margin-bottom:12px; }
  .bits-row { display:flex; flex-wrap:wrap; gap:2px; margin-bottom:7px; }
  .bit { width:13px; height:20px; border-radius:2px; display:flex; align-items:center; justify-content:center; font-size:7px; }
  .bit-sign { background:#1e2a3a; border:1px solid #2d3748; color:#4a5568; }
  .bit-ts   { background:rgba(0,229,255,0.14); border:1px solid rgba(0,229,255,0.28); }
  .bit-mac  { background:rgba(248,113,113,0.14); border:1px solid rgba(248,113,113,0.28); }
  .bit-seq  { background:rgba(250,204,21,0.14); border:1px solid rgba(250,204,21,0.28); }
  .bits-legend { display:flex; flex-wrap:wrap; gap:8px; }
  .bl { font-family:'Space Mono',monospace; font-size:10px; padding:2px 8px; border-radius:2px; }
  .bl-sign { background:#1e2a3a; color:#4a5568; }
  .bl-ts   { background:rgba(0,229,255,0.1); color:#60a5fa; }
  .bl-mac  { background:rgba(248,113,113,0.1); color:#f87171; }
  .bl-seq  { background:rgba(250,204,21,0.1); color:#facc15; }

  .why-box {
    background:rgba(168,255,62,0.04); border:1px solid rgba(168,255,62,0.14);
    padding:13px 15px; font-size:12px; color:#64748b; line-height:1.7; margin-bottom:12px;
  }
  .why-box b { color:#e2e8f0; }

  .final-big {
    text-align:center; padding:26px 16px;
    background:#111520; border:1px solid #1e2a3a; margin-bottom:14px;
  }
  .fb-num { font-size:clamp(34px,6.5vw,52px); font-weight:700; color:#86efac; line-height:1; margin-bottom:7px; }
  .fb-u   { font-size:0.45em; color:#4a5568; }
  .fb-sub { font-size:12px; color:#4a5568; font-family:'Space Mono',monospace; }
  .sum3 { display:grid; grid-template-columns:repeat(3,1fr); gap:10px; margin-bottom:12px; }
  .s3c  { background:#111520; border:1px solid #1e2a3a; padding:13px; text-align:center; }
  .s3v  { font-family:'Space Mono',monospace; font-size:17px; font-weight:700; margin-bottom:4px; }
  .s3l  { font-size:10px; color:#4a5568; text-transform:uppercase; letter-spacing:0.1em; }

  .snav-row {
    display:flex; justify-content:space-between; align-items:center;
    margin-top:18px; padding-top:14px; border-top:1px solid #1e2a3a;
  }
  .snav-btn {
    background:#111520; border:1px solid #1e2a3a; padding:7px 16px;
    font-family:'Space Mono',monospace; font-size:12px; color:#94a3b8;
    cursor:pointer; transition:background 0.15s;
  }
  .snav-btn:disabled { opacity:0.25; cursor:default; }
  .snav-btn:not(:disabled):hover { background:#1e2a3a; }
  .snav-btn.snav-fwd { background:rgba(0,229,255,0.09); border-color:rgba(0,229,255,0.3); color:#60a5fa; }
  .snav-btn.snav-fwd:not(:disabled):hover { background:rgba(0,229,255,0.16); }
  .snav-c { font-family:'Space Mono',monospace; font-size:11px; color:#4a5568; }

  .chart-wrap {
    position:relative; width:100%; background:#111520; border:1px solid #1e2a3a;
    padding:10px 6px 6px; margin-bottom:10px; cursor:crosshair;
  }
  .chart-wrap canvas { display:block; width:100%; }
  .ctt {
    position:absolute; pointer-events:none; background:#111520; border:1px solid #2d3748;
    padding:9px 13px; font-family:'Space Mono',monospace; min-width:190px; max-width:250px; z-index:5;
  }
  .ctt-exp  { font-size:13px; font-weight:700; color:#60a5fa; margin-bottom:3px; }
  .ctt-h    { font-size:11px; color:#94a3b8; margin-bottom:5px; }
  .ctt-tag  { font-size:10px; letter-spacing:0.1em; text-transform:uppercase;
              color:#facc15; background:rgba(250,204,21,0.1); padding:2px 7px;
              display:inline-block; margin-bottom:5px; }
  .ctt-desc { font-size:11px; color:#64748b; line-height:1.5; }
  .chart-legend { display:flex; gap:18px; flex-wrap:wrap;
                  font-family:'Space Mono',monospace; font-size:11px; color:#4a5568; margin-bottom:20px; }
  .cl     { display:flex; align-items:center; gap:5px; }
  .cl-dot { width:8px; height:8px; border-radius:50%; flex-shrink:0; }

  .reftbl { background:#111520; border:1px solid #1e2a3a; margin-bottom:16px; overflow:hidden; }
  .rt-h, .rt-r {
    display:grid; grid-template-columns:75px 150px 95px 1fr;
    padding:9px 14px; font-size:12px; border-bottom:1px solid #1e2a3a; align-items:baseline;
  }
  .rt-h { font-family:'Space Mono',monospace; font-size:10px; letter-spacing:0.12em;
          color:#4a5568; text-transform:uppercase; }
  .rt-r:last-child { border-bottom:none; }
  .rt-r.rt-epoch { background:rgba(226,75,74,0.05); border-left:2px solid #E24B4A; }
  .rt-sig { font-size:11px; color:#64748b; line-height:1.5; }

  .mn-section { margin-bottom: 20px; }
  .mn-section:last-child { margin-bottom: 0; }
  .mn-section b { display: block; color: #e2e8f0; font-weight: 500; margin-bottom: 8px; font-size: 13px; letter-spacing: 0.01em; }
  .mn-section p { margin: 0 0 10px; font-size: 13px; color: #94a3b8; line-height: 1.75; }
  .mn-section p:last-child { margin-bottom: 0; }
  .mn-section em { color: #60a5fa; font-style: normal; }
  .mn-section ul { margin: 0 0 0 0; padding: 0; list-style: none; display: flex; flex-direction: column; gap: 6px; }
  .mn-section li { font-size: 13px; color: #94a3b8; line-height: 1.6; padding-left: 16px; position: relative; }
  .mn-section li::before { content: '—'; position: absolute; left: 0; color: #334155; }
  .mn-section li b { display: inline; color: #cbd5e1; font-weight: 500; }
  .math-note {
    background:rgba(0,229,255,0.04); border:1px solid rgba(0,229,255,0.15);
    padding:13px 17px; font-size:13px; color:#94a3b8; line-height:1.7;
  }
  .math-note b { color:#e2e8f0; }

  @media (max-width:600px) {
    .tiers    { grid-template-columns:1fr; }
    .vgrid    { grid-template-columns:1fr; }
    .vc.wide  { grid-column:span 1; }
    .bdown    { grid-template-columns:repeat(2,1fr); }
    .pcard    { grid-template-columns:1fr; }
    .pc-r     { text-align:left; }
    .mf-row   { grid-template-columns:1fr; }
    .sum3     { grid-template-columns:1fr; }
    .crow     { grid-template-columns:90px 1fr 45px; }
    .rt-h span:nth-child(4),.rt-r span:nth-child(4) { display:none; }
    .rt-h,.rt-r { grid-template-columns:60px 1fr 70px; }
  }
</style>
