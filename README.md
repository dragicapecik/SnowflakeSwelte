# Snowflake ID Generator — Throughput & Pricing Calculator

An educational and practical tool for understanding distributed ID generation based on the Snowflake architecture. Built with **Svelte 5** and **SvelteKit**.

---

## What it does

- Calculates **data volume** generated per second / minute / hour / day / year based on ID generation rate
- Shows **epoch exhaustion analysis** — how much of the 2⁴¹ timestamp window is consumed over time
- Recommends **pricing models** (flat fee / usage-based / enterprise contract) based on frequency tier
- Visualizes **powers of 2 on a logarithmic scale** with interactive hover tooltips
- Explains the math behind `2⁴¹ − 1 = 2,199,023,255,551 ms ≈ 69.73 years`

---

## Prerequisites

You need **Node.js** installed. If you don't have it:

1. Go to [https://nodejs.org](https://nodejs.org)
2. Download the **LTS version** (the left button — "Recommended for most users")
3. Run the installer — click Next through all steps, leave all defaults checked
4. **Restart your computer** after installation

Verify it worked — open a terminal (PowerShell on Windows, Terminal on Mac/Linux) and run:

```
node --version
npm --version
```

Both should print a version number (e.g. `v22.x.x` and `10.x.x`). If they do, you're ready.

---

## Running the project

**Windows (PowerShell):**

```powershell
# Allow npm scripts to run (one-time setup)
Set-ExecutionPolicy -Scope CurrentUser -ExecutionPolicy RemoteSigned

# Navigate to the project folder
cd C:\path\to\snowflake-calculator

# Install dependencies
npm install

# Start the development server
npm run dev
```

**Mac / Linux:**

```bash
cd /path/to/snowflake-calculator
npm install
npm run dev
```

Then open your browser and go to:

```
http://localhost:5173
```

---

## Project structure

```
snowflake-calculator/
├── src/
│   ├── lib/
│   │   └── SnowflakeCalculator.svelte   ← main component
│   └── routes/
│       └── +page.svelte                 ← entry point
├── package.json
└── README.md
```

The `+page.svelte` file should contain:

```svelte
<script>
  import SnowflakeCalculator from '$lib/SnowflakeCalculator.svelte';
</script>

<SnowflakeCalculator />
```

---

## Building for production

```bash
npm run build
```

Output goes to the `build/` folder. Deploy it to any static host (Vercel, Netlify, GitHub Pages) or a Node.js server.

For static hosting, make sure your `svelte.config.js` uses the static adapter:

```bash
npm install -D @sveltejs/adapter-static
```

```js
// svelte.config.js
import adapter from '@sveltejs/adapter-static';

export default {
  kit: { adapter: adapter() }
};
```

---

## Key concepts explained in the app

| Concept | Short answer |
|---|---|
| Why 69 years? | 2⁴¹ bits of milliseconds = 2,199,023,255,551 ms ÷ (1000×60×60×24×365) |
| Does rate affect the 69 years? | No — rate and timestamp window are independent |
| Why a custom epoch? | Using Unix epoch (1970) would waste ~55 years of the budget by 2025 |
| Why 41 bits specifically? | 64-bit int: 1b sign + 41b timestamp + 10b machine ID + 12b sequence |
| What does rate affect? | Only storage volume — not the timestamp overflow date |

---

## Interesting discussion points

**This is more than a calculator.** A few things worth knowing if you're presenting or extending this:

- The **Y2K38 analogy** is strong — Unix 32-bit timestamps overflow in 2038 for the exact same reason (fixed bit width), just with seconds instead of milliseconds. Snowflake solves it with more bits and a later epoch start.

- **Custom epoch is a design decision**, not a technical requirement. Discord uses January 1, 2015. Twitter used November 4, 2010. The choice affects how much of the 69-year window you "pre-spend" before launch.

- **The 12-bit sequence field** (4,096 IDs/ms/machine) is the actual throughput ceiling — not the timestamp. If you need more than 4,096 IDs per millisecond, you add more machines (10-bit machine field = up to 1,024 machines), giving a theoretical maximum of **4,096 × 1,024 = ~4.2 million IDs/ms** across a full cluster.

- **Logarithmic scale** is the only sensible way to visualize powers of 2. On a linear scale, 2⁴¹ would be the only visible point — everything from 2⁰ to 2³⁵ would be flat against the axis.

- **UTC is a correctness requirement, not a convention** — Snowflake timestamps are UTC milliseconds since epoch. If any node in the cluster uses local time or has an unsynchronised clock, two nodes can generate the same timestamp value, causing ID collisions or broken sort order. DST clock-back shifts are particularly dangerous: local time jumps backward 1 hour, making new IDs sort *before* IDs generated an hour earlier. NTP sync across all nodes is mandatory, not optional.

- **Leap seconds are a known edge case** — UTC occasionally inserts a leap second to stay aligned with Earth's rotation. Unix/Snowflake timestamps handle this by smearing or ignoring the extra second. The practical drift is ~1ms — negligible for ID generation, but relevant if you are doing time-series analysis directly on raw Snowflake ID timestamps.

- **Storage estimates are conservative** — the app calculates raw 8-byte ID storage. Real database overhead (B-tree indexes, WAL, MVCC, replication) is typically 3–5× higher. At 1M IDs/sec over 10 years, the index alone can exceed the raw data size.
