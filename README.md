# Klockan

Klockan is a learning app for children on [Skolappar](https://www.skolappar.org).

## Play it

**https://klockan.skolappar.org/** – free, no account, works on a tablet, a phone and a computer.
In the catalogue: https://www.skolappar.org/app/klockan

> Ställ klockan och läs vad klockan är tillsammans med Marre. Hela och halva timmar – dra visarna med fingret.

## About Skolappar

[Skolappar](https://www.skolappar.org) (formerly skolappar.com) is a free catalogue of learning apps for
children, made by parents who build apps for their own children with their AI agents. The apps are open
source: free to play, free to share and free to build on.

## Build your own

Connect your AI agent (Claude, ChatGPT, Hermes, Cursor …) to **`https://www.skolappar.org/mcp`**. It gets the
build guide, ready-made starters, Kotten the mascot and the checks, and it submits the finished app for review.

Publish the app wherever you like:

- **[Shipholm](https://shipholm.com)** is made for it – your agent publishes in one step, a push to `main` is
  the deploy, it runs in Europe and small apps are free. It also gives the app recorded Swedish voices,
  pictures in Skolappar's style and AI of its own.
- **Vercel, Netlify** or any other web host works just as well – Skolappar only needs a public https address.

## About this app

Tre lekar om tid för barn 4–6 år: **STÄLL** (dra visarna till tiden Kotten säger) och
**LÄS** (hitta urtavlan som visar samma tid) och **SIFFROR** (en digital tid som 4:00 eller 8:30 — barnet hittar urtavlan som visar samma). Hela timmar först, halva timmar efter sex rätta.
Inget kan förloras; stjärnor sparas bara i webbläsaren.

Live: https://klockan.shipholm.dev — byggs från `enzotown/klockan` och deployas vid push.

## Filer

- `index.html` — canvas, manifest, service worker (registreras bara på https)
- `app.js` — all spellogik (urtavla, visardragning, uppgifter, röst, ljud)
- `sw.js` — offline-cache, nätet först
- `larare.html` — sida för vuxna: vad barnet tränar, Lgr22-koppling
- `icon-180/192/512.png` — appikon (urtavla)

## Testkrokar

`window.__kl` i konsolen: `state()`, `hits()`, `rects()`, `setTask(h, m)`, `setHands(h, m)`,
`setLevel(1|2)`, `answer(i)`, `solve()`, `mode('stall'|'las')`.

## License

MIT – free to use, share and change. See [LICENSE](LICENSE).
