# Memecoin Tracker — Design

Date: 2026-12-18
Status: draft, awaiting owner approval (builder check done; launchpad question answered)

## 1. Intent and why

The owner wants one place to follow memecoins: which traders are doing best and
what they're buying, the latest news, what each coin is and what it's about,
and a read on whether a coin has a chance of going up.

The reason, as understood: to spot coins early and decide what to buy or avoid.

Right now this is **a personal tool to prove the idea works**. Only the owner
uses it, and it runs on their own computer. Paid monthly memberships may come
later, so the app should be built so it can be put online and given logins and
payments without a rewrite. Memberships are not part of this build.

### On "chance of going up"

No tool can predict memecoin prices reliably, and most memecoins end up near
zero. The owner was told this and accepted the honest version: a **signal
score** built from measurable data and rug-pull checks, with every part of the
score visible, labelled as signals and not a prediction.

## 2. Goals

1. **Coins**: a live list of trending and new Solana memecoins, with price,
   5m/1h/6h/24h change, volume, liquidity, market cap and age. Each coin has
   its own page covering what it's about, its links, a price chart, safety
   checks and its signal score.
2. **Signal score (0–100)**: built from momentum, liquidity, holder
   distribution and safety, with each component shown and explained.
3. **Traders**: a leaderboard of the most profitable wallets over 7 and 30 days
   (or the closest periods the data source offers), showing what each is
   buying now, and a way to "watch" a wallet and get alerted when it buys.
4. **News**: headlines from the main crypto news sites, plus a filtered view of
   items that mention coins on the watchlist.
5. **Watchlist and alerts**: available from every tab. Alerts can fire on a
   price move, a score change, a safety flag changing, or a watched wallet
   buying.
6. **Score track record**: *(the designer's call, see §9)*. Scores are
   snapshotted over time and the page shows what happened to coins 24h and 7d
   after they scored high or low, so the owner can judge whether the score is
   any use.

## 3. Non-goals for this build

- Logins, multiple users, memberships, payments. (The structure should allow
  them later; see §6.)
- Buying, selling or connecting a wallet. The app reads data and never trades.
- Chains other than Solana. The data model keeps a `chain` field so others can
  be added later.
- Social-media sentiment from X/Twitter or Telegram (APIs are costly or
  closed).
- AI-written coin summaries. v1 shows each project's own description; a
  Claude-written "what is this coin" summary is a candidate for later.
- Tracking coins while they are still on a launchpad bonding curve (for
  example pump.fun before graduation). The owner chose to start from
  graduation; launch-time tracking may come later.
- A mobile app. A desktop browser is the target, though pages shouldn't break
  on a narrow window.
- Hosting or deploying anywhere.

## 4. Anti-goals (would make this a failure even if it technically works)

- Presenting the score as a prediction or a certainty, or hiding why a coin
  scored what it did.
- Showing paid-promotion ("boosted") tokens as if they were organically
  trending. Promoted tokens must be labelled as promoted.
- A coin with a critical safety failure scoring well because its price is
  pumping.
- API keys exposed to the browser, or committed to git.
- Hammering data providers until the owner's IP or key gets banned.
- A pile of half-working tabs. Fewer features working end-to-end is better
  than all of them shaky.

## 5. Constraints

- **Runs on the owner's computer.** Started with one command, opened in the
  browser at `localhost`. Must work on macOS and Windows with a current Node.js
  LTS.
- **Free data tiers.** Everything has to work on free plans, and on public
  endpoints with no key wherever possible. Rate limits are tight, so data is
  fetched by a background job on a schedule and cached in a local database.
  Pages read from the database, not from the providers directly.
- **API keys** live in `.env.local`, are read only on the server, and are
  listed (without values) in `.env.example`. If an optional key is missing,
  the feature that needs it shows a clear "add a key to enable this" message
  instead of failing.
- **Commercial use.** Free tiers of these providers generally don't allow
  reselling their data. That is fine for personal use, but if memberships
  happen, paid data plans will be needed. Nothing in this build depends on
  commercial terms.
- **Build environment.** The cloud workspace this is built in can't currently
  reach the data providers. Code is developed and tested against recorded
  sample responses; live checks happen once host access is granted.
- **Disclaimer.** Every page with a score carries a short "signals, not
  financial advice" line.

## 6. Approaches considered

| Approach | Trade-offs | Verdict |
|---|---|---|
| **Next.js (TypeScript) web app with a local SQLite database and a background data worker** | A bit more setup up front. Runs locally now; later the same app can be deployed and get logins and Stripe payments, swapping SQLite for Postgres, without a rewrite. | **Chosen** (owner left the how to the designer and agreed to this pick) |
| Python (FastAPI) backend with simple server-rendered pages | Fastest to get data flowing; good for scoring math. Going to a paid product later means rebuilding the front end with auth and payments. | Rejected: worse path to memberships |
| Telegram bot or spreadsheet | Very quick. Can't show coin pages, charts or leaderboards. | Rejected: can't deliver what was asked |

### Decided parts of the how

- Next.js (App Router) with TypeScript, one app for both pages and server
  code.
- SQLite as the local database, behind an ORM that also supports Postgres
  (Drizzle or Prisma, builder's choice).
- A background worker process that polls the data sources on a schedule and
  writes to the database. One command (for example `npm run dev`) starts both
  the web app and the worker.
- Solana only for v1.

## 7. What the owner will see

Top navigation: **Coins · Traders · News · Watchlist**, plus an alerts bell.

### 7.1 Coins tab

A sortable, filterable table. The default sort is signal score; filters are
age, minimum liquidity, minimum score and "hide critical safety failures" (on
by default).

```
 Coin        Age   Price     1h     24h    Vol 24h  Liq     MCap    Score  Flags
 $FOO        3h    0.00041  +42%  +310%   $1.2M    $180k   $410k    71    ⚠ top10 38%
 $BAR  [Ad]  2d    0.0120   -8%   +55%    $3.4M    $620k   $12M     58
 $BAZ        40m   0.00002  +5%    —      $90k     $22k    $40k     12    ⛔ mint authority
```

- Separate views: **Trending** (organic), **New** (pools created in the last
  24h) and **Promoted** (paid boosts, always labelled `[Ad]`).
- **Coins appear once they graduate** from a launchpad such as pump.fun to a
  normal trading pool. Coins still on a launchpad bonding curve are left out.
  *(Owner's decision: fewer coins, the ones that survived the first round,
  with real liquidity so the safety checks and the score work.)*
- Clicking a row opens the coin page.

### 7.2 Coin page

- Header: name, symbol, icon, contract address (copyable), age, links (website,
  X, Telegram).
- **What it's about**: the project's own description as published. If there
  is none, the page says "No description provided by the project", with no
  invented text.
- A price chart (candles, with 5m/1h/4h/1d timeframes).
- Market stats: price, changes, volume, liquidity, market cap, buys vs sells,
  number of holders where available.
- **Safety checks**, each green/amber/red with a one-line plain explanation:
  mint authority revoked, freeze authority revoked, liquidity locked or burned
  (%), top-10 holder share, and the overall risk level from the safety data
  source.
- **Signal score breakdown**: each component's points and the reason ("Volume
  in the last hour is 3.1× its 24h hourly average: +18").
- **Watched-wallet activity**: recent buys and sells of this coin by wallets on
  the watchlist or the leaderboard, where data allows.
- Buttons: add to watchlist, set alerts.

### 7.3 Traders tab

- A leaderboard of top wallets by realized profit for the periods the data
  source supports (target 7d and 30d), with win rate and trade count where
  available.
- A wallet page showing recent trades and current memecoin holdings.
- A **Watch** button on a wallet. When a watched wallet buys a token, an alert
  fires, and the token is flagged on the Coins tab ("2 watched wallets
  bought").
- The owner can also paste any wallet address to watch it.

### 7.4 News tab

- A combined feed of headlines from several major crypto news sites, newest
  first, each linking to the original article.
- A "Watchlist mentions" filter showing only items whose title or summary
  mentions a watched coin's name or ticker.

### 7.5 Watchlist and alerts

- Watched coins and watched wallets on one page.
- Alert rules: price up or down X% within a window, score crosses a threshold,
  a safety check turns red, a watched wallet buys.
- Alerts show in the in-app bell and as browser notifications while the app is
  open. Nothing works while the app isn't running; this is accepted for v1.

### 7.6 Score track record

- Shows how coins at each score band (for example 0–20, 20–40 and so on) moved
  over the 24h and 7d after they were scored, with median change and the share
  that went up.
- Explicitly labelled as "how this score has done so far", including when the
  sample is still too small to mean anything.

## 8. Signal score

The score runs from 0 to 100 and is the sum of four components:

| Component | Max | Built from |
|---|---|---|
| Safety | 35 | Mint and freeze authority revoked; LP locked or burned %; top-10 holder share; the safety provider's risk level |
| Momentum | 30 | Recent price change (5m/1h/6h); last-hour volume against the 24h hourly average; buy vs sell transaction ratio |
| Liquidity | 20 | Liquidity in USD; liquidity relative to market cap |
| Traction | 15 | Transaction count; buyer count growth; holder count where available; watched or leaderboard wallets buying |

Rules:

- **Critical safety failure caps the score at 20** (mint authority not revoked,
  freeze authority not revoked, or the safety provider rating it as dangerous).
  The cap and its reason show on the coin.
- **Missing data** for a component scores it as unknown, shown as "—" with a
  reason. Unknown safety data counts as a risk, not a pass: each unknown
  safety check scores 0, and the coin gets an amber "safety unknown" flag. On
  its own, missing safety data does not trigger the critical cap.
  *(Builder check, settled by the designer.)*
- Very new coins (under 1h old) get a visible "very new: data is thin" tag.
- Weights and thresholds live in one config file so they can be tuned without
  touching the scoring code.
- The scoring function is pure: it takes coin data and returns the score plus
  a list of reasons. This keeps it easy to test.
- The exact sub-formulas are the builder's call, within the table above. Each
  one must produce a human-readable reason line.

## 9. Data sources (Solana)

Endpoints were picked from the providers' public docs and must be **verified
during the build** (this workspace couldn't reach them while designing).

| Need | Primary source | Key? | Notes |
|---|---|---|---|
| Trending and new pools | GeckoTerminal public API (trending and new pools for Solana) | No | Organic trending list; about 30 requests/min |
| Prices, volume, liquidity, txns, socials | DexScreener public API (token and pair endpoints, up to 30 tokens per call) | No | Also the source of `pairCreatedAt`, icons and links |
| Project descriptions and links | DexScreener token profiles | No | Project-supplied text; may be missing |
| Promoted tokens | DexScreener token boosts | No | Always labelled as promoted |
| Price chart candles | GeckoTerminal OHLCV | No | Fetched on demand when a coin page opens, cached briefly |
| Safety checks, top holders | RugCheck token report | No (public) | Mint/freeze authority, LP lock, top holders, risk level |
| Top traders, wallet trades | Birdeye (trader leaderboard, wallet transaction history) | Yes (free tier) | The builder must confirm which endpoints the free tier includes. If the leaderboard isn't free, the Traders tab falls back to watching wallets the owner pastes in, with trades read from Helius (free key) or Birdeye wallet history. |
| News | RSS feeds from several major crypto news sites (for example CoinDesk, Cointelegraph, Decrypt) | No | The exact feed list is a config value |

Refresh cadence (the builder may tune these to respect rate limits):

- Trending and new lists: every 2 minutes.
- Market data for coins on screen or on the watchlist: every 1 minute.
- Safety reports: when a coin is first seen, then every 30 minutes.
- Watched wallets: every 1 minute.
- Leaderboard: every hour.
- News: every 5 minutes.
- Score snapshots for the track record: every hour, for every tracked coin.

Pruning: coins that drop off all lists and aren't watched stop being refreshed
after 24h. Their history is kept for the track record. Any coin that was
scored keeps getting one price check a day until it is 7 days past its last
score, so the 7d results can be measured. Missing prices can be filled in from
the candle history instead. *(Builder check, settled by the designer.)*

Leaderboard wallets: the top 20 leaderboard wallets have their trades
refreshed every 15 minutes. Wallets the owner watches are refreshed every
minute, as above. *(Designer's call, tunable.)*

## 10. Testing and verification

- Unit tests for the scoring function, the safety-check interpretation, the
  data parsers (against recorded sample responses for each provider) and the
  alert rules.
- Rate-limit handling, retries and backoff are tested with fake clients.
- A live smoke test once host access is granted: start the app, confirm each
  tab fills with real data and a coin page renders fully.

### How data access is handled during the build *(designer's call)*

1. Parsers are first built against sample responses written from the
   providers' public docs.
2. Once the work that needs no network is done, access to the provider sites
   is requested for the build workspace. The owner approves it on a card. The
   real responses are then recorded as test fixtures, and the parsers are
   fixed to match them.
3. The Birdeye key, and Helius if it's needed, are requested through a secure
   form. Keys are never pasted into chat. This settles whether the free tier
   includes the trader leaderboard: if it does, the leaderboard is built; if
   not, the paste-a-wallet fallback is.
4. If access is declined, the work ships against the documented samples, with
   a `npm run record-samples` script and a short plain-language guide so the
   owner can run the live check on their own computer.
5. Whatever happens, the build ends with a short "how to run it on your
   computer" guide written for a non-developer.

## 11. Left to the builder

- Choice of ORM, UI component library, chart library and job scheduler.
- The exact score sub-formulas and thresholds, within §8.
- Which meme filter rule to apply (for example: exclude a list of majors and
  stablecoins such as SOL, USDC, USDT and JUP, and keep only pools quoted in
  SOL or USDC). The filter must also drop launchpad bonding-curve pools (for
  example DexScreener pairs whose DEX is pump.fun's bonding curve), per §7.1.
- Database schema, page layout details and styling. Aim for a clean, dense,
  dark-themed trading-dashboard feel.
- Fallback order between data sources when one is down.

## 12. Calls the designer made (owner to check)

- Solana only for v1.
- Score track record added (§7.6), as the honest way to show whether the score
  is any use.
- No AI-written coin summaries in v1.
- Alerts only while the app is running (no phone or Telegram push in v1).
- Promoted tokens kept, but labelled and separated.

## 13. Owner decisions

- Personal tool for now; memberships possibly later.
- Next.js web app (designer's pick, accepted).
- Coins appear once they graduate from a launchpad, not at launch.
