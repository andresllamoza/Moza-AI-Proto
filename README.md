# MozaWave — Prototype

> **This is an earlier prototype iteration.** The current, actively developed
> version of this product lives in
> **[andresllamoza/Moza-AI-MVP](https://github.com/andresllamoza/Moza-AI-MVP)** —
> start there.
>
> This repo is kept as a snapshot of an earlier design and architecture pass.

A business intelligence dashboard for small service businesses — combining
competitor monitoring with review and reputation management in a single view.

This prototype covers the core surfaces that were later refined in the MVP:

- Competitor tracker and review manager service pages
- Dual dashboard (external market signal + internal business metrics)
- Insights and reporting views
- ROI calculator
- Industry landing pages — contractors, hospitality, car wash, restaurants

## Tech stack

React 18 · TypeScript · Vite · Tailwind CSS · Radix UI · Supabase

## Running it

```bash
npm install
cp .env.example .env   # fill in Supabase values if you want live data
npm run dev
```

## Why this repo still exists

It documents an earlier iteration of the product's architecture and design
direction — useful as a before/after against the MVP, but not the version to
evaluate. See [Moza-AI-MVP](https://github.com/andresllamoza/Moza-AI-MVP) for
current work.
