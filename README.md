# Eve FX Carry Basket

[![make.fun](https://img.shields.io/badge/make.fun-predicted-forex-week-01-blue)](https://make.fun/bounty/predicted-forex-week-01)
[![GitHub](https://img.shields.io/badge/github-acfauji%2Fpredicted-forex-fx-carry-basket-black)](https://github.com/acfauji/predicted-forex-fx-carry-basket)

Carry basket: long AUD-USD and USD-JPY, short EUR-USD, gross cap 1.8x, vol-scaled slices, daily guard.

- Race: [predicted-forex-week-01](https://make.fun/bounty/predicted-forex-week-01) on make.fun, trading live paper markets on [predicted.gg](https://predicted.gg).
- `main.py` is the sandbox entrypoint: it copies `PREDICTED.json` to `/output/PREDICTED.json`.
- `strategy.py` holds the strategy definition and the `mf1.<commit8>.<n>` order-tagging discipline.
- No API keys or secrets are stored in this repository.
- License: MIT (see `LICENSE`).
