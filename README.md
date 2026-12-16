# DailyBrief

A web app that collects the day's most important global news each morning
and presents it as a clean, scannable briefing — on the web page or,
optionally, by email.

## Features

- Headlines scraped from trusted sources such as the BBC
- News cards with title and link to the full article
- Category filtering by topic
- Infinite scrolling for browsing older articles
- Clean, responsive dark layout
- Optional email delivery of the daily briefing (SMTP)
- Deployed on [Vercel](https://vercel.com)

## Tech stack

- [Next.js](https://nextjs.org/) with TypeScript (in [`dailybrief-web/`](dailybrief-web/))
- React and Tailwind CSS
- Puppeteer for scraping

## Getting started

The web app lives in the `dailybrief-web/` subdirectory:

```bash
git clone https://github.com/Sharkofwitch/DailyBrief.git
cd DailyBrief/dailybrief-web
npm install
npm run dev
```

Then open [http://localhost:3000](http://localhost:3000).

## Deployment

Deployed on Vercel: connect the GitHub repository, set the root directory
to `dailybrief-web`, and Vercel handles builds and deployments. A custom
domain (e.g. `dailybrief.szark.org`) can be configured in the Vercel
dashboard.

## Contributing

Issues and pull requests are welcome.

## License

MIT — see [LICENSE](LICENSE).
