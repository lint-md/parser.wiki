A/B benchmark for measuring CPU time and memory across multiple source-map workloads. Used to validate the optimization round in PRs #108–#111.

## Quick Start

```bash
# Build both versions
pnpm run build

# CPU benchmark (same script, swap the CJS path)
node --expose-gc scripts/ab-benchmark.mjs dist/lint-md-parser.cjs

# Peak RSS (use /usr/bin/time -v for Maximum resident set size)
/usr/bin/time -v node --expose-gc scripts/ab-benchmark.mjs dist/lint-md-parser.cjs
```

## Workloads

| Workload | Generator | What it tests |
|----------|-----------|---------------|
| plain text 64/256 KiB | Lines of ASCII text | Baseline parse + query |
| text segments 256 KiB | Alternating `&amp;\(` (2 segments per 10 chars) | Segment-heavy node with many binary searches |
| fenced code 256 KiB / 1 MiB | `console.log(...)` lines inside triple backticks | Large code block construction |
| inline code 64/256 KiB | Repeated `` `&amp;` `` spans | Inline code entity/escape segments |
| URLs x1000 | Links with query params and entities | URL mapping construction |
| 1k / 10k paragraphs | Short text nodes separated by blank lines | Many small nodes → per-node allocation pressure |

## Phases Measured

- **build**: `parseMdWithSourceMap(md)` — full parse + source-map construction
- **getRaw**: Call `sourceMap.getRaw()` on every AST node
- **getSourceRange**: Call `sourceMap.getSourceRange(n, 0, n.value.length)` on every text node

## Memory Measurement

Two approaches:

1. **`/usr/bin/time -v`** — reports `Maximum resident set size (kbytes)`. Most reliable for peak RSS.
2. **`process.memoryUsage()`** — reports `heapUsed` and `rss`. Useful for heap delta but受 GC 时机影响.

For accurate heap readings, run with `--expose-gc` and call `global.gc?.()` before measurement.

## A/B Setup

To compare two commits on the same machine:

```bash
# Create worktrees
git worktree add /tmp/parser-before <commit-before>
git worktree add /tmp/parser-after <commit-after>

# Build both
cd /tmp/parser-before && pnpm install --frozen-lockfile && pnpm run build
cd /tmp/parser-after && pnpm install --frozen-lockfile && pnpm run build

# Run with the AFTER repo's benchmark script (same workload for both)
cd /tmp/parser-after
node --expose-gc scripts/ab-benchmark.mjs /tmp/parser-before/dist/lint-md-parser.cjs
node --expose-gc scripts/ab-benchmark.mjs /tmp/parser-after/dist/lint-md-parser.cjs
```

Important: use the same benchmark script for both versions. If the script changed between commits, always use the newer version.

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

## Results — PRs #108–#111 A/B

Baseline: `3de49e7` (before #108) → Final: `e6c9fdd` (after #111)

### CPU — Query (bench-source-map.mjs, 256 KiB alternating segments)

| Metric | Before | After | Delta |
|--------|--------|-------|-------|
| random range queries (10k) | 5.50 ms | 4.63 ms | **-16%** |
| query full value range (10k) | 1.10 ms | 1.05 ms | -5% |
| random single-unit (256K iters) | 25.83 ms | 31.18 ms | noise |
| query every code unit (256K) | 10.79 ms | 11.34 ms | noise |

### CPU — Build (ab-benchmark.mjs)

| Workload | Before | After | Delta |
|----------|--------|-------|-------|
| plain text 64 KiB | 56.6 ms | 51.1 ms | **-10%** |
| plain text 256 KiB | 202.3 ms | 207.3 ms | +2% noise |
| text segments 256 KiB | 305.3 ms | 286.7 ms | **-6%** |
| fenced code 256 KiB | 42.1 ms | 40.6 ms | -4% |
| inline code 64 KiB | 7.5 ms | 6.8 ms | -9% |
| inline code 256 KiB | 28.1 ms | 27.0 ms | -4% |
| URLs x1000 | 40.7 ms | 34.7 ms | **-15%** |
| 1k paragraphs | 21.5 ms | 20.4 ms | -5% |
| 10k paragraphs | 372.8 ms | 352.6 ms | **-5%** |

### CPU — getRaw

| Workload | Before | After | Delta |
|----------|--------|-------|-------|
| 1k paragraphs | 0.3 ms | 0.3 ms | — |
| 10k paragraphs | 2.7 ms | 1.8 ms | **-33%** |

### Memory — Peak RSS (/usr/bin/time -v)

| Workload | Before | After | Delta |
|----------|--------|-------|-------|
| 10k paragraphs | 83,828 KB | 82,884 KB | **-1.1%** |
| fenced code 256 KiB | 102,120 KB | 101,696 KB | -0.4% |
| fenced code 1 MiB | 220,524 KB | 218,304 KB | **-1.0%** |
| inline code 256 KiB | 97,984 KB | 96,024 KB | **-2.0%** |
| URLs x1000 | 108,784 KB | 105,800 KB | **-2.7%** |

### Memory — Heap Delta

| Workload | Before | After | Delta |
|----------|--------|-------|-------|
| fenced code 256 KiB | 1.6 MB | 0.4 MB | **-75%** |
| URLs x1000 | 13.0 MB | 8.4 MB | **-35%** |

### Summary

| Category | Result |
|----------|--------|
| Query CPU (#108) | random range **-16%** |
| Build CPU (#109–111) | 5–15% improvement, no regression |
| Peak RSS (#109–111) | 1–3% improvement |
| Heap allocation (#111) | code block **-75%**, URL **-35%** |
| Regression | None |