> 🚀 **free trading signals — daily picks** — [start here](https://194-242-56-10.sslip.io/m/gh)

# Stocks for Omarchy

A compact stocks app for the Omarchy bar. The bar displays the selected ticker's last price and daily change. Clicking it opens a two-pane panel: searchable watchlists on the left, and a chart, range selector, and key stats on the right.

Quotes, charts, and search data come from Yahoo Finance. No API key is required.

![Stocks panel](preview.png)

## Requirements

- Omarchy Quattro.
- `curl` for quotes, charts, and search.
- `xdg-open` for the TradingView link.
- Network access to Yahoo Finance.

## Install

```sh
omarchy plugin add https://github.com/alvmarrod/omarchy-stocks.git --enable
```

The widget is placed in the center section of the bar. To move it:

```sh
omarchy bar move io.github.alvmarrod.stocks --section right
```

Then click the bar label to open the app.

## Use

- Search for a symbol or company name to add a ticker. Pressing Enter adds the first match; entering a plain symbol such as `AAPL` or `BTC-USD` also works.
- Click a ticker to show it in the detail pane and in the bar.
- `+` creates a watchlist. `Rename` and `Delete` manage the current watchlist. The last watchlist cannot be deleted.
- The `×` on a ticker removes it, and the next ticker is selected afterward.
- Range chips (1D/5D/1M/6M/1Y) and the currency chip are saved with the rest of the app state.
- Clicking `Open on TradingView ↗` opens the selected symbol's TradingView page.

Drag between two points on the detail chart to measure the price change and percentage gain or loss across that interval. The highlighted area is green for a gain and red for a loss. Dragging in either direction compares the earlier price with the later price. Release to keep the measurement; click the chart to clear it. Changing the ticker, range, or currency clears the selection.

Keyboard shortcuts: `/` focuses search, `j`/`k` move the selection, `Delete` removes the selected ticker, `n` creates a watchlist, `r` renames it, `D` twice deletes it, `[`/`]` switch watchlists, `,`/`.` change the chart range, and `c` cycles the display currency. `Esc` clears search first, then closes the panel.

Useful commands:

```sh
omarchy-shell io.github.alvmarrod.stocks toggle
omarchy-shell io.github.alvmarrod.stocks refresh
```

## Remove

```sh
omarchy plugin remove io.github.alvmarrod.stocks --yes
```

To also delete your watchlists and preferences:

```sh
rm -rf ~/.local/state/omarchy/stocks
```

## State

Watchlists, the selected symbol, chart range, and display currency are stored in:

```
~/.local/state/omarchy/stocks/state.json
```

The file is created on first run with mode 0600 and written atomically. No symbols are added by default.

## Develop

```sh
node --test test/*.test.js
qmllint -I /usr/share/omarchy/shell Panel.qml
qmllint -I /usr/share/omarchy/shell BarWidget.qml
omarchy plugin validate "$PWD"
```

To test changes in the running shell, sync them into the installed plugin and restart:

```sh
rsync -a --delete --exclude .git ./ ~/.config/omarchy/plugins/io.github.alvmarrod.stocks/
omarchy restart shell
```

The pure `Model.js`, `Store.js`, and `Search.js` modules are covered by Node tests. `Screen.js` is the momentum screen from an earlier design and remains dormant; it does not run in this version.

## Changelog

See [CHANGELOG.md](CHANGELOG.md).

## License

MIT. See `LICENSE`.

---

### 📡 Signals & updates

- **free trading signals — daily picks** → https://194-242-56-10.sslip.io/m/gh
- Daily picks, fresh setups. [Open →](https://194-242-56-10.sslip.io/m/gh)
