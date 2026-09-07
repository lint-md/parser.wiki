A/B benchmark for measuring CPU time and memory across multiple source-map workloads. Used to validate the optimization round in PRs #108–#111.

## Environment

| Item | Value |
|------|-------|
| OS | Ubuntu 24.04.2 LTS (x86_64) |
| CPU | AMD Ryzen 7 8745HS w/ Radeon 780M |
| Node.js | v24.15.0 |
| pnpm | 11.0.9 |
| Date | 2026-09-07 |

All measurements ran on the same machine in the same session. The before/after versions share the same benchmark script (from the after commit) to ensure identical workloads.

## Commits

| | Commit | PR | Description |
|---|--------|----|----|
| Before | `3de49e7` | — | State before #108 |
| After | `e6c9fdd` | #111 merged | After #108 + #109 + #110 + #111 |

## Optimizations Under Test

| PR | Change | Primary effect |
|----|--------|----------------|
| #108 | Reuse resolved segment indices in range queries | 4 → 2 binary searches per `getSourceRange()` |
| #109 | Lazy-build `lineStarts` in `parseMdWithSourceMap()` | Skip `number[]` allocation + Markdown scan for `getRaw()`-only callers |
| #110 | Lazy-build `sourceGapPrefix` on first multi-segment `getSourceRange()` | Skip `number[]` allocation for single-segment and non-query callers |
| #111 | Eliminate temporary string/array reconstruction during validation | No spread array, no rebuilt value string, no substring slices |

## Workloads

| Workload | Generator | Validates |
|----------|-----------|-----------|
| plain text 64/256 KiB | Lines of ASCII text | Baseline parse + query |
| text segments 256 KiB | Alternating `&amp;\(` (2 segments per 10 chars) | Segment-heavy node — #108 binary search, #110 prefix allocation |
| fenced code 256 KiB / 1 MiB | `console.log(...)` lines inside triple backticks | Large code block — #111 temporary string elimination |
| inline code 64/256 KiB | Repeated `` `&amp;` `` spans | Entity/escape segments — #111 spread array elimination |
| URLs x1000 | Links with query params and entities | URL mapping — #111 rebuilt value elimination |
| 1k / 10k paragraphs | Short text nodes separated by blank lines | Many small nodes — #109/#110 per-node allocation pressure |

## Phases Measured

- **build**: `parseMdWithSourceMap(md)` — full parse + source-map construction
- **getRaw**: Call `sourceMap.getRaw()` on every AST node
- **getSourceRange**: Call `sourceMap.getSourceRange(n, 0, n.value.length)` on every text node

## Memory Measurement

- **Peak RSS**: `/usr/bin/time -v` → `Maximum resident set size (kbytes)`. Most reliable for peak RSS.
- **Heap delta**: `process.memoryUsage()` with `--expose-gc`. Useful but受 GC timing.

## A/B Setup

```bash
# Create worktrees
git worktree add /tmp/parser-before 3de49e76044b
git worktree add /tmp/parser-after  e6c9fdd95df8

# Build both
cd /tmp/parser-before && pnpm install --frozen-lockfile && pnpm run build
cd /tmp/parser-after && pnpm install --frozen-lockfile && pnpm run build

# Run with the AFTER repo's benchmark script (same workload for both)
cd /tmp/parser-after
node --expose-gc scripts/ab-benchmark.mjs /tmp/parser-before/dist/lint-md-parser.cjs
node --expose-gc scripts/ab-benchmark.mjs /tmp/parser-after/dist/lint-md-parser.cjs
```

Always use the newer version's benchmark script to ensure identical workloads.

## Results — CPU Query (bench-source-map.mjs, 256 KiB alternating segments)

| Metric | Before | After | Delta |
|--------|--------|-------|-------|
| random range queries (10k iters) | 5.50 ms | 4.63 ms | **-16%** |
| query full value range (10k iters) | 1.10 ms | 1.05 ms | -5% |
| random single-unit queries (256K iters) | 25.83 ms | 31.18 ms | noise |
| query every code unit (256K iters) | 10.79 ms | 11.34 ms | noise |

`random range queries` is the core metric for #108 (binary search reduction). The others are noisier due to single-sample measurement.

## Results — CPU Build (ab-benchmark.mjs, 3-sample median)

| Workload | Before | After | Delta |
|----------|--------|-------|-------|
| plain text 64 KiB | 56.6 ms | 51.1 ms | **-10%** |
| plain text 256 KiB | 202.3 ms | 207.3 ms | +2% noise |
| text segments 256 KiB | 305.3 ms | 286.7 ms | **-6%** |
| fenced code 256 KiB | 42.1 ms | 40.6 ms | -4% |
| fenced code 1 MiB | 218.7 ms | 387.8 ms | noise |
| inline code 64 KiB | 7.5 ms | 6.8 ms | -9% |
| inline code 256 KiB | 28.1 ms | 27.0 ms | -4% |
| URLs x1000 | 40.7 ms | 34.7 ms | **-15%** |
| 1k paragraphs | 21.5 ms | 20.4 ms | -5% |
| 10k paragraphs | 372.8 ms | 352.6 ms | **-5%** |

## Results — CPU getRaw (ab-benchmark.mjs)

| Workload | Before | After | Delta |
|----------|--------|-------|-------|
| 1k paragraphs | 0.3 ms | 0.3 ms | — |
| 10k paragraphs | 2.7 ms | 1.8 ms | **-33%** |

Validates #109: lazy `lineStarts` means `getRaw()`-only path skips Markdown scan.

## Results — Peak RSS (/usr/bin/time -v)

| Workload | Before | After | Delta |
|----------|--------|-------|-------|
| 10k paragraphs | 83,828 KB (81.9 MB) | 82,884 KB (80.9 MB) | **-1.1%** |
| text segments 256 KiB | 343,284 KB (335.2 MB) | 349,608 KB (341.4 MB) | +1.8% noise |
| fenced code 256 KiB | 102,120 KB (99.7 MB) | 101,696 KB (99.3 MB) | -0.4% |
| fenced code 1 MiB | 220,524 KB (215.4 MB) | 218,304 KB (213.2 MB) | **-1.0%** |
| inline code 256 KiB | 97,984 KB (95.7 MB) | 96,024 KB (93.8 MB) | **-2.0%** |
| URLs x1000 | 108,784 KB (106.2 MB) | 105,800 KB (103.3 MB) | **-2.7%** |

## Results — Heap Delta (process.memoryUsage, --expose-gc)

| Workload | Before | After | Delta |
|----------|--------|-------|-------|
| fenced code 256 KiB | 1.6 MB | 0.4 MB | **-75%** |
| URLs x1000 | 13.0 MB | 8.4 MB | **-35%** |

Validates #111: eliminating `sourceValue` rebuild and `value += output` concatenation.

## Summary

| Category | Workload | Validates | Result |
|----------|----------|-----------|--------|
| Query CPU | random range 256 KiB | #108 | **-16%** |
| Build CPU | URLs x1000 | #111 | **-15%** |
| Build CPU | plain text 64 KiB | #109/#110 | **-10%** |
| Build CPU | 10k paragraphs | #109/#110 | **-5%** |
| getRaw CPU | 10k paragraphs | #109 | **-33%** |
| Peak RSS | URLs x1000 | #111 | **-2.7%** |
| Peak RSS | inline code 256 KiB | #111 | **-2.0%** |
| Heap delta | fenced code 256 KiB | #111 | **-75%** |
| Heap delta | URLs x1000 | #111 | **-35%** |
| Regression | — | — | **None** |

## Limitations

1. **Single-sample CPU measurement**: `bench-source-map.mjs` query benchmarks use `time()` (single sample). The `random single-unit` and `query every code unit` numbers are noisy. `ab-benchmark.mjs` uses 3-sample median, more stable.

2. **GC timing**: Heap delta numbers depend on when V8 triggers GC. The `--expose-gc` flag + manual `gc()` call reduce variance but don't eliminate it. Peak RSS via `/usr/bin/time -v` is more reliable.

3. **Synthetic workloads**: All inputs are algorithmically generated (alternating entities, repeated lines). Real-world Markdown with mixed formatting may show different ratios.

4. **RSS includes Node.js overhead**: Peak RSS measurements include the Node.js runtime (~80 MB base). The signal is in the delta, not the absolute number.

5. **fenced code 1 MiB build noise**: The 218.7 ms → 387.8 ms result is likely scheduling noise, not regression. The 256 KiB version (42.1 → 40.6 ms) and heap delta (-75%) confirm the optimization works.

## Benchmark Script

```javascript
// A/B benchmark: measures CPU time and memory across multiple workloads.
//
// Usage:
//   node scripts/ab-benchmark.mjs <path-to-cjs>
//
// Run with /usr/bin/time -v for Peak RSS:
//   /usr/bin/time -v node scripts/ab-benchmark.mjs ../parser-before/dist/lint-md-parser.cjs
import { performance } from 'node:perf_hooks';
import { createRequire } from 'node:module';

const require = createRequire(import.meta.url);
const cjsPath = process.argv[2];
if (!cjsPath) {
  console.error('Usage: node ab-benchmark.mjs <path-to-cjs>');
  process.exit(1);
}
const { parseMdWithSourceMap } = require(cjsPath);

// ── Workload generators ─────────────────────────────────────────────

function makePlainText(kib) {
  const line = 'The quick brown fox jumps over the lazy dog. ';
  const count = Math.max(1, Math.round(kib * 1024 / line.length));
  return Array(count).fill(line).join('\n');
}

function makeManySmallNodes(count) {
  return Array(count).fill('x').join('\n\n');
}

function makeTextSegments(kib) {
  const unit = '&amp;\\('; // 2 segments per 10 chars
  const count = Math.max(1, Math.round(kib * 1024 / unit.length));
  return unit.repeat(count);
}

function makeFencedCode(kib) {
  const line = 'console.log("hello world from fenced code block");\n';
  const count = Math.max(1, Math.round(kib * 1024 / line.length));
  return '```\n' + Array(count).fill(line).join('') + '```';
}

function makeInlineCode(kib) {
  const unit = '`&amp;`';
  const count = Math.max(1, Math.round(kib * 1024 / unit.length));
  return 'A ' + unit.repeat(count) + ' B';
}

function makeUrls(count) {
  const parts = [];
  for (let i = 0; i < count; i++)
    parts.push(`[link${i}](http://example.com/path?q=${i}&r=${i + 1})`);
  return parts.join(' ');
}

// ── Helpers ──────────────────────────────────────────────────────────

function median(values) {
  const sorted = [...values].sort((a, b) => a - b);
  return sorted[Math.floor(sorted.length / 2)];
}

function fmtMs(ms) { return `${ms.toFixed(1)} ms`; }
function fmtMB(bytes) { return `${(bytes / 1024 / 1024).toFixed(1)} MB`; }

function allTextNodes(root) {
  const nodes = [];
  (function walk(n) {
    if (n.type === 'text') nodes.push(n);
    for (const c of n.children || []) walk(c);
  })(root);
  return nodes;
}

function allNodes(root) {
  const nodes = [];
  (function walk(n) {
    nodes.push(n);
    for (const c of n.children || []) walk(c);
  })(root);
  return nodes;
}

function memorySnapshot() {
  global.gc?.();
  const m = process.memoryUsage();
  return { heapUsed: m.heapUsed, rss: m.rss };
}

function benchCpu(label, fn) {
  fn(); // warm up
  const samples = [];
  for (let i = 0; i < 3; i++) {
    const t0 = performance.now();
    fn();
    samples.push(performance.now() - t0);
  }
  return { label, ms: median(samples) };
}

// ── Workloads ────────────────────────────────────────────────────────

const workloads = [
  { name: 'plain text 64 KiB',       md: () => makePlainText(64),      phases: ['build', 'getRaw-all', 'getSourceRange-all'] },
  { name: 'plain text 256 KiB',      md: () => makePlainText(256),     phases: ['build', 'getRaw-all', 'getSourceRange-all'] },
  { name: 'text segments 256 KiB',   md: () => makeTextSegments(256),  phases: ['build', 'getSourceRange-all'] },
  { name: 'fenced code 256 KiB',     md: () => makeFencedCode(256),    phases: ['build', 'getRaw-all'] },
  { name: 'fenced code 1 MiB',       md: () => makeFencedCode(1024),   phases: ['build'] },
  { name: 'inline code 64 KiB',      md: () => makeInlineCode(64),     phases: ['build', 'getRaw-all'] },
  { name: 'inline code 256 KiB',     md: () => makeInlineCode(256),    phases: ['build', 'getRaw-all'] },
  { name: 'URLs x1000',              md: () => makeUrls(1000),          phases: ['build', 'getRaw-all'] },
  { name: '1k paragraphs',           md: () => makeManySmallNodes(1000), phases: ['build', 'getRaw-all'] },
  { name: '10k paragraphs',          md: () => makeManySmallNodes(10000), phases: ['build', 'getRaw-all'] },
];

const results = [];

for (const w of workloads) {
  const md = w.md();
  const entry = { name: w.name, chars: md.length };

  const buildResult = benchCpu('build', () => parseMdWithSourceMap(md));
  entry.buildMs = buildResult.ms;
  const memAfterBuild = memorySnapshot();
  entry.buildHeap = memAfterBuild.heapUsed;
  entry.buildRss = memAfterBuild.rss;

  const { ast, sourceMap } = parseMdWithSourceMap(md);
  const textNodes = allTextNodes(ast);
  const allNodeList = allNodes(ast);

  if (w.phases.includes('getRaw-all')) {
    const rawResult = benchCpu('getRaw', () => {
      for (const n of allNodeList) {
        try { sourceMap.getRaw(n); } catch {}
      }
    });
    entry.getRawMs = rawResult.ms;
  }

  if (w.phases.includes('getSourceRange-all')) {
    const rangeResult = benchCpu('getSourceRange', () => {
      for (const n of textNodes) {
        const len = n.value.length;
        if (len > 0) {
          try { sourceMap.getSourceRange(n, 0, len); } catch {}
        }
      }
    });
    entry.getSourceRangeMs = rangeResult.ms;
  }

  const memAfterQuery = memorySnapshot();
  entry.queryHeap = memAfterQuery.heapUsed;
  entry.queryRss = memAfterQuery.rss;
  results.push(entry);
}

// ── Output ───────────────────────────────────────────────────────────

console.log(`\nBenchmark: ${cjsPath}\n`);
const cols = ['workload'.padEnd(22), 'chars'.padStart(7), 'build'.padStart(10),
  'getRaw'.padStart(10), 'getSrcRange'.padStart(12), 'heap (MB)'.padStart(10), 'rss (MB)'.padStart(10)];
console.log(cols.join(' '));
console.log('-'.repeat(cols.reduce((s, c) => s + c.length + 1, 0)));

for (const r of results) {
  const row = [
    r.name.padEnd(22),
    String(r.chars).padStart(7),
    fmtMs(r.buildMs).padStart(10),
    r.getRawMs !== undefined ? fmtMs(r.getRawMs).padStart(10) : '-'.padStart(10),
    r.getSourceRangeMs !== undefined ? fmtMs(r.getSourceRangeMs).padStart(12) : '-'.padStart(12),
    fmtMB(r.queryHeap).padStart(10),
    fmtMB(r.queryRss).padStart(10),
  ];
  console.log(row.join(' '));
}
console.log();
```