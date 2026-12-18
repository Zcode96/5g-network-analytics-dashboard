# 5G Network Analytics Dashboard

An interactive dashboard that simulates how a 4G or 5G network looks to an operator: signal quality, latency, cell health, MIMO streams and coverage. The data is simulated in the browser, so the project is about presenting network KPIs clearly, not about measuring a real network.

**Live demo:** https://v0-5g-network-analytics-dashboard.vercel.app

## Features

- **4G / 5G mode switch:** the whole dashboard changes its baseline values (for example about 30 dB SNR and 8 ms latency in 5G against 18 dB and 35 ms in 4G)
- **Signal monitor:** live SNR and latency charts
- **Health cards:** bandwidth and connected-device capacity for each mode
- **MIMO stats:** 4x4 streams in 5G, 2x2 in 4G
- **Coverage map:** tower status, with weaker signals and possible offline towers in 4G
- **Network log:** signal drops and latency spikes recorded with timestamps

Values move with smooth random walks, and drops and spikes are injected at random (more often in 4G mode).

## Tech stack

Next.js · TypeScript · React · Recharts · Tailwind CSS · shadcn/ui

## Run it locally

```bash
pnpm install
pnpm dev
```

Open http://localhost:3000.
