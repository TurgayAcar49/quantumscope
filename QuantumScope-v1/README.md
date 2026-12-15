# QuantumScope v1.0 — release candidate
Independent QMS testnet observatory. No dependencies, keys, or wallet signatures. Open index.html locally or deploy this directory as a static site.

## Features
RPC-reported head/finality, latency, sampled throughput, recent blocks, session CSV, wallet balance, transaction receipt and optional finality watch. Turkish toggle translates primary static labels; dynamic messages remain English.

## Methodology
Core polls every 30 seconds after completion; exponential retry on failure. Detailed samples every two minutes. Session CSV retains the most recent 120 samples. Throughput is observed, not maximum capacity. Finality is RPC-reported, not independent cryptographic verification. Watch duration measures time since user started watching, not protocol finality latency.

## Deployment
Publish this folder to GitHub Pages or Netlify. Verify HTTPS-origin RPC access and all features before public announcement. No build command required.

## Status
Based on locally tested v0.3; v1.0 live testing pending. Independent community project, not an official QMS product.
