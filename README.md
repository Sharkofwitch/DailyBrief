<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/readme/hero-v2-dark.svg">
  <img src="assets/readme/hero-v2-light.svg" width="100%" alt="DailyBrief — the morning news briefing">
</picture>

<p align="center"><sub>NEXT.JS · TYPESCRIPT · PUPPETEER · VERCEL · MIT</sub></p>

A web app that collects the day's most important global news each morning
and presents it as a clean, scannable briefing — on the web page or,
optionally, by email.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/readme/divider-v2-dark.svg">
  <img src="assets/readme/divider-v2-light.svg" width="100%" alt="">
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/readme/header-features-v2-dark.svg">
  <img src="assets/readme/header-features-v2-light.svg" width="100%" alt="01 Features">
</picture>

- Headlines scraped from trusted sources such as the BBC
- News cards with title and link to the full article
- Category filtering by topic
- Infinite scrolling for browsing older articles
- Clean, responsive dark layout
- Optional email delivery of the daily briefing (SMTP)
- Deployed on [Vercel](https://vercel.com)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/readme/chips-v2-dark.svg">
  <img src="assets/readme/chips-v2-light.svg" width="100%" alt="Tech Stack: Next.js, TypeScript, React, Tailwind CSS, Puppeteer, Vercel">
</picture>

- [Next.js](https://nextjs.org/) with TypeScript (in [`dailybrief-web/`](dailybrief-web/))
- React and Tailwind CSS
- Puppeteer for scraping

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/readme/header-getting-started-v2-dark.svg">
  <img src="assets/readme/header-getting-started-v2-light.svg" width="100%" alt="02 Getting started">
</picture>

The web app lives in the `dailybrief-web/` subdirectory:

```bash
git clone https://github.com/Sharkofwitch/DailyBrief.git
cd DailyBrief/dailybrief-web
npm install
npm run dev
```

Then open [http://localhost:3000](http://localhost:3000).

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/readme/header-deployment-v2-dark.svg">
  <img src="assets/readme/header-deployment-v2-light.svg" width="100%" alt="03 Deployment">
</picture>

Deployed on Vercel: connect the GitHub repository, set the root directory
to `dailybrief-web`, and Vercel handles builds and deployments. A custom
domain (e.g. `dailybrief.szark.org`) can be configured in the Vercel
dashboard.

## Contributing

Issues and pull requests are welcome.

## License

MIT — see [LICENSE](LICENSE).

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/readme/footer-v2-dark.svg">
  <img src="assets/readme/footer-v2-light.svg" width="100%" alt="Jakob Szarkowicz · @Sharkofwitch">
</picture>
