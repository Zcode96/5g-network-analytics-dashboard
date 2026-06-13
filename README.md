# 5g-network-analytics-dashboard
**What it does** - A data analysis and visualization project focused on measuring and interpreting 5G network performance metrics — including signal strength, throughput, latency, and coverage quality across different environments.
**4G/5G Mode Toggle** - Switching modes adapts the entire UI:

- Signal Monitor: Different base SNR/latency values and axis ranges (5G: 30dB/8ms, 4G: 18dB/35ms)
- Health Cards: Bandwidth adjusts (2.4Gbps vs 150Mbps), device capacity changes
- MIMO Stats: 4x4 streams for 5G, 2x2 for 4G with different efficiency levels
- Coverage Map: 5G shows stronger signals with fewer warnings; 4G shows degraded signals and may have offline towers



**Realistic Fluctuations** - All metrics fluctuate with smooth random walks. Signal drops and latency spikes occur randomly (more frequently in 4G mode) and are logged with timestamps


## Getting Started

First, run the development server:

```bash
npm run dev
# or
yarn dev
# or
pnpm dev
```

Open [http://localhost:3000](http://localhost:3000) with your browser to see the result.

