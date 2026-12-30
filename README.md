<p>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/gautamrajbr/gautamrajbr/main/assets/hero-dark.svg" />
  <img src="https://raw.githubusercontent.com/gautamrajbr/gautamrajbr/main/assets/hero-light.svg" width="100%" alt="Gautam Raj, lead full-stack developer. I catch what breaks quietly. A ledger shows a row of payments made and a row of webhooks received: one went missing, and was found and recovered." />
</picture>
</p>

I'm Gautam Raj B R, a lead full-stack developer. I build websites, mobile apps and the backends behind them, mostly with TypeScript, Node.js and PostgreSQL.

I like the problems nobody sees until they cost money: the webhook that never arrived, the order that was paid for but never placed, the AI bill that keeps growing.

**I'm open to new work.** Tell me what you're building or what keeps breaking: [gautamrajbr@gmail.com](mailto:gautamrajbr@gmail.com)

## Hookwarden

**It finds the orders and payments that quietly went wrong.** You write down what must always be true, such as "every paid order has a supplier order within 15 minutes". Hookwarden keeps checking it across your database, payment provider and partners, and shows the proof when something breaks.

<p>
<a href="https://github.com/gautamrajbr/Hookwarden">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/gautamrajbr/gautamrajbr/main/assets/hookwarden-dark.png" />
    <img src="https://raw.githubusercontent.com/gautamrajbr/gautamrajbr/main/assets/hookwarden-light.png" width="100%" alt="Hookwarden screen for one order: five steps, one of which failed and was fixed after approval" />
  </picture>
</a>
</p>

- Recovers webhooks the payment provider never sent
- Fixes nothing by itself: a second person has to approve every fix
- More than 300 automated tests, including 12 that break things on purpose against a real Postgres
- One TypeScript service and one Postgres database, with no Redis or Kafka

[See the code](https://github.com/gautamrajbr/Hookwarden) or run the whole demo on your laptop with `npm install && npm run demo`. It is pre-1.0: so far it has been tested against a mock Razorpay, not live payments.

## maxtok

**It makes Claude Code cheaper to run.** Claude Code sends a big block of text again on every turn. maxtok removes the parts you don't use, shortens long command output, and can undo every setting it changes.

<p>
<a href="https://github.com/gautamrajbr/maxtok">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/gautamrajbr/gautamrajbr/main/assets/maxtok-dark.svg" />
    <img src="https://raw.githubusercontent.com/gautamrajbr/gautamrajbr/main/assets/maxtok-light.svg" width="100%" alt="Tokens Claude Code sends before any work: 43.3k without maxtok, 13.9k with maxtok tune" />
  </picture>
</a>
</p>

In my benchmark of 8 small bug-fix tasks on Opus, the cost went from $2.74 to $0.89, and all 8 tasks passed both times. It has no dependencies, no account and no tracking.

[See the code and the full benchmark](https://github.com/gautamrajbr/maxtok)

## What I can help you with

| You need | I can build |
| :-- | :-- |
| A website or web app | The front end, backend, database and hosting, handled together |
| A mobile app | Android and iOS apps with React Native and Expo |
| Payments that add up | Webhook handling, retries, missing-payment checks and alerts |
| A backend you can trust | APIs, job queues and PostgreSQL design, tested against real failures |
| AI tools that cost less | Claude Code plugins, hooks and measured cost reduction |
| A clean way to ship | Docker, Terraform, GitHub Actions, and monitoring with Prometheus and Grafana |

## Tools I use

<p>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/gautamrajbr/gautamrajbr/main/assets/tools-dark.svg" />
  <img src="https://raw.githubusercontent.com/gautamrajbr/gautamrajbr/main/assets/tools-light.svg" width="100%" alt="Apps: React Native, Expo, Tailwind CSS. Backend: TypeScript, Node.js, Fastify, Express. Data: PostgreSQL, Supabase, Firebase. Shipping: Docker, Terraform, GitHub Actions. Watching: Prometheus, Grafana, OpenTelemetry." />
</picture>
</p>

## Work with me

Email me at [gautamrajbr@gmail.com](mailto:gautamrajbr@gmail.com) with a few lines about the project.
