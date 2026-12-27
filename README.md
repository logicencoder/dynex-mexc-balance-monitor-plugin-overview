# Dynex MEXC Balance Monitor

![Dynex MEXC Balance Monitor: balance, message board, four charts, transaction sizes, top addresses and the live feed](assets/dynex-mexc-balance-monitor-live-dashboard-in-out-charts.png)

Live: [logicencoder.com/dynex-mexc-balance-monitor](https://logicencoder.com/dynex-mexc-balance-monitor/)

How much DNX sits on the MEXC exchange, and is it coming in or going out? Nobody published these numbers, so this monitor was made to show them to everyone.

It is a WordPress plugin. On one page there is the balance of the MEXC wallet, every deposit and withdrawal as it comes, and charts of how the balance and the flow changed over time.

## Tech stack

| Layer | Technologies |
|---|---|
| Plugin | PHP, WordPress |
| Data | Python, Dynex |
| Interface | JavaScript, CSS, Chart.js |
| Live data | WebSocket |

## Balance and totals

The big number at the top is the current balance in DNX, green when more came in than went out and red when it is the other way round. Under it are the total inflow, total outflow, the number of transactions in and out, and the time of the last update in your own time zone.

The line below says which block is being read, how many are done and whether the data are fresh. So you know right away if you can rely on what you see.

## Message board

Next to the balance there is room for a message from the owner of the page, for example about maintenance or a gap in the data. It can be blue, yellow, red, white or any other colour.

## Charts

There are four charts: **Net flow over time**, **IN vs OUT volume**, **Transaction count** and **Dynex Mexc Balance over time**. Each can be switched between hours, days and weeks, and shows the last 24 hours, 3 days, 7 days or 30 days. Under each chart is the period and the sum for it.

A panel can be folded or dragged to another place, and your browser remembers how you left it.

## Transaction sizes

Are these many small deposits or a few very big ones? **Transaction size distribution** divides the transactions by size, from up to 100 DNX to over 100,000 DNX. **Transaction size stats** next to it add the total volume, the most common size and the share of the biggest ones.

## Top addresses

**Top addresses by volume** shows who moved the most DNX to the exchange and from it, with the number of transactions. Known addresses have a name instead of a long row of letters.

## Biggest transactions

**Biggest transactions (whale alerts)** lists the largest single transfers with the time, direction, amount and block. The block and the transaction open in the Dynex explorer.

## Live feed

Deposits and withdrawals come into the feed by themselves, the newest on top. Each has the time, direction, amount, block, both addresses and the transaction, and the very large ones are marked as whales. The feed can be searched by a hash or address and narrowed to deposits or withdrawals, and **Export CSV** saves what you have on the screen.

Very small transfers can be hidden from the feed. The totals and charts still count them.

Below everything is a short summary in plain text with the balance, the totals and the latest transactions.

## Address names

Any address can get a name in the settings. It then appears in the feed, among the top addresses and in the biggest transactions, and the page is much easier to read.

## Settings and appearance

The plugin is put on a page with a shortcode, and everything else is in its settings: how many rows the lists have, what counts as a whale, which period each chart starts with and whether it offers weeks. The size of the text, the size and place of the balance, the thickness of the bars and the colours of the lists can be changed too.

The owner also decides who can see the page, and has an overview of whether the data keep coming.

## Scope

The monitor covers the MEXC exchange only. The figures are for information and are not financial advice.

---

Private code: [dynex-mexc-balance-monitor-plugin](https://github.com/logicencoder/dynex-mexc-balance-monitor-plugin)

See [REPOS.md](REPOS.md) for related repositories.

**[Logic Encoder](https://logicencoder.com)** · [GitHub](https://github.com/logicencoder) · [Contact](https://logicencoder.com/contact/)
