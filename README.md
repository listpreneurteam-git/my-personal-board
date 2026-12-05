# My Personal Board

An interactive business-model whiteboard built with React and Vite. Designed for Cloudflare Pages.

## Included in v1

- Seven business models: freelancing, specialized agency, productized service, affiliate marketing, information products, micro-SaaS and SaaS.
- Side-by-side comparison across entry barrier, profit potential, scalability, speed to revenue, recurring revenue, capital efficiency and workload.
- Model anatomy: buyer, offer, revenue mechanism, costs, strengths and trade-offs.
- Traffic and distribution channel map.
- Monthly revenue and contribution calculator.
- Personal decision board with fit ratings and notes.

## Run locally

```bash
npm install
npm run dev
```

## Build

```bash
npm run build
```

The production output is `dist`.

## Deploy to Cloudflare Pages

1. Open Cloudflare Dashboard → Workers & Pages → Create → Pages → Connect to Git.
2. Select `listpreneurteam-git/my-personal-board`.
3. Framework preset: **Vite**.
4. Build command: `npm run build`.
5. Build output directory: `dist`.
6. Deploy. Future pushes to `main` trigger deployments.

## Research and interpretation notes

The ratings in the comparison are directional, relative planning judgments. They are not claimed as universal industry benchmarks. Time-to-first-revenue and price ranges are illustrative planning ranges, not promises. Gross margin, contribution margin and net profit are different measures. The calculator only subtracts the operating costs entered by the user and does not calculate tax or a full income statement.

## Current limitations

- Personal notes and ratings currently live in React state and reset on refresh.
- Calculator inputs are scenario assumptions, not market forecasts.
- The app is a decision aid, not financial, legal or tax advice.
