# QuantumScope v1.4.1 — release candidate
Independent QMS testnet observatory. No dependencies, keys, or wallet signatures. Open index.html locally or deploy this directory as a static site.

## Features
RPC-reported head/finality, latency, sampled throughput, recent blocks, session CSV, wallet balance, transaction receipt and optional finality watch. Expanded Turkish localization, persistent language preference, session latency statistics, sampled throughput mean, explorer links and receipt fee details. Raw RPC errors may remain English.

## Methodology
Core polls every 30 seconds after completion; exponential retry on failure. Detailed samples every two minutes. Session CSV retains the most recent 120 samples. Throughput is observed, not maximum capacity. Finality is RPC-reported, not independent cryptographic verification. Watch duration measures time since user started watching, not protocol finality latency.

## Deployment
Publish this folder to GitHub Pages or Netlify. Verify HTTPS-origin RPC access and all features before public announcement. No build command required.

## Status
Based on v1.0 deployed dashboard; v1.1 browser and live RPC acceptance tests pending. Session latency and throughput statistics use up to 120 retained samples; throughput mean is an unweighted mean of sampled rates. Independent community project, not an official QMS product.

## v1.4.1 interface
Responsive dashboard, section navigation, sampled block tiles and pointer-based chart inspection. Block tiles use existing two-minute detailed samples, not a separate real-time feed. No additional RPC requests. Browser and live RPC acceptance tests pending.

## v1.4.1
Redesigned responsive sidebar, orbital identity, compact metric grid and violet visual system. Browser and live RPC acceptance tests required before deployment.

## v1.4.1
Reorganized dashboard, accessible navigation state, metric icons, gradient history charts and prominent sampled block stream. RPC polling and methodology unchanged.

## v1.4.1 polish
Mobile navigation wraps, active section follows scrolling, chart labels use responsive canvas dimensions, additional Turkish translations and a local favicon. Final browser and deployed HTTPS acceptance tests remain required.
