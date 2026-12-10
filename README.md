# cashbid-widget
Cash bid embed widgets.

| Page | Files | What it is |
|---|---|---|
| [`example.html`](example.html) | `sg-cashbid-widget.js/.css` | Production cash bid table |
| [`index.html`](index.html) | `sg-cashbid-widget-dev.js/.css` | Dev cash bid table and tiles (sorting, grouping, settings, rounding, tile view) |
| [`cashbidquoteboard.html`](cashbidquoteboard.html) | `sg-quoteboard.js/.css` + dev widget, ticker, futures, weather | Drag-and-drop quote screen of cash bid, futures, weather, announcement and video/web embed panels, with cash, futures and news tickers |
| — | `sg-quoteboard-embed.js` | Puts the whole quoteboard on any website with one tag (see below) |
| [`ticker.html`](ticker.html) | `sg-ticker.js/.css` | Standalone scrolling price ticker — demo, embed code and options |
| [`futures.html`](futures.html) | `sg-futures.js/.css` | Futures quotes table and ticker (Barchart OnDemand API key) — demo, embed code and options |
| [`announce.html`](announce.html) | `sg-announce.js/.css` | Announcements / ads widget (rotating slides, images, hosted JSON) — demo, format and options |
| [`embed.html`](embed.html) | `sg-embed.js/.css` | Video & web embed: IP cameras (MJPEG/snapshots), MP4, HLS, web pages, sandboxed custom HTML |
| [`news.html`](news.html) | `sg-news.js` (+ `sg-ticker.css`) | Scrolling news headlines from Barchart OnDemand `getNews.json` (same API key as futures) |
| [`weather.html`](weather.html) | `sg-weather.js/.css` | Standalone National Weather Service widget (U.S., no API key) — demo, embed code and options |

## Cash bid tiles

The dev widget (`sg-cashbid-widget-dev.js`) can show bids as tiles instead of a table: one card per bid with the cash price, change, delivery, basis and futures price.

```html
<div id="sg-cashbid-widget"
     data-json="https://stonegrain.agricharts.com/inc/cashbids/cashbids-json.php"
     data-view="tiles"
     data-tiles='[{"loc":"Main Elevator","com":"Corn","nearby":1},
                  {"loc":"Main Elevator","com":"Soybeans","start":"11/01/2026","end":"11/30/2026"}]'
     data-tile-size="m"
     data-tile-notes="true"></div>
```

- `"nearby": 1` is the nearest delivery (2 = second nearest…). It rolls forward on its own when a delivery period drops off the feed.
- `"start"` / `"end"` pin one exact delivery period, written as the feed writes it.
- With no `data-tiles`, the widget shows the nearest delivery of every commodity at every location.
- Viewers can switch Table/Tiles, add tiles (tick several and "Add selected"), change the size and turn notes on or off in the ⚙ menu.
- Each bid's **notes** (the feed's `notes` field) show as a Notes column in the table, which can be turned off under ⚙ → Columns, and at the bottom of each tile, which `data-tile-notes="false"` or ⚙ → Tiles → "Show notes on tiles" turns off.
- **Edit tiles** (next to ⚙) turns on dragging tiles to rearrange them and an × on each tile to remove it. On the quoteboard this follows the board's Lock button instead: unlocked = editable. Their choices are saved in their browser and override the site defaults until they press "Reset to site default".
- "Copy embed settings" in the ⚙ → Tiles menu copies the attributes for the current picks, so a site owner can set the tiles up by clicking and paste the result into the embed.
- On the quoteboard, choose **Show As → Tiles** when adding a Cash Bids panel, or switch any cash bid panel in its ⚙ menu.

## Ticker embed

```html
<link rel="stylesheet" href="https://cgermain45.github.io/cashbid-widget/sg-ticker.css">
<div data-sg-ticker
     data-json="https://stonegrain.agricharts.com/inc/cashbids/cashbids-json.php"></div>
<script src="https://cgermain45.github.io/cashbid-widget/sg-ticker.js"></script>
```

See `ticker.html` for all options.

## Weather embed

```html
<div data-sg-weather data-lat="41.5868" data-lon="-93.6250"></div>
<script src="https://cgermain45.github.io/cashbid-widget/sg-weather.js"></script>
```

See `weather.html` for all options. Data from [api.weather.gov](https://www.weather.gov/documentation/services-web-api) (public domain, free for commercial use).

## Futures embed

```html
<div data-sg-futures data-symbols="ZCZ26,ZSX26,ZWZ26"></div>
<div data-sg-futures-ticker data-symbols="ZCZ26,ZSX26,ZWZ26"></div>
<script src="https://cgermain45.github.io/cashbid-widget/sg-futures.js"></script>
```

With `data-editable="true"`, viewers can add and remove symbols and drag rows by their ⠿ grip to reorder them (on the quoteboard, while the board is unlocked). Viewers enter a Barchart OnDemand API key inside the widget; it's kept in their browser (session, or "remember on this device") and isn't part of the embed code. A site owner can build a key in with `data-apikey`, but it's then visible in the page source. See `futures.html` for all options.

## News ticker embed

```html
<div data-sg-news-ticker data-sources="BRUG"></div>
<script src="https://cgermain45.github.io/cashbid-widget/sg-news.js"></script>
```

Scrolls the newest headlines from Barchart OnDemand `getNews.json` (source BRUG for now). It shares the futures widgets' API key: viewers enter it once, in either widget, and it's kept in their browser. On the quoteboard, turn it on with **News Ticker** in the toolbar. See `news.html` for all options.

## Quoteboard on your own website

Set the board up on `cashbidquoteboard.html`, click **Embed** in the toolbar, and paste the code it gives you into your site:

```html
<div data-sg-quoteboard
     data-height="720"
     data-json="https://yourco.agricharts.com/inc/cashbids/cashbids-json.php"
     data-board='{…written by the Embed button…}'></div>
<script src="https://cgermain45.github.io/cashbid-widget/sg-quoteboard-embed.js"></script>
```

- The script builds an iframe for the board, so your site's styles and the board's can't affect each other.
- `data-board` carries the board as you set it up: layout, panels, tile picks, columns, theme, colors and title. Visitors get it the first time and again whenever you change the code; in between, their own changes are kept. Copy new code after you change the board.
- The Embed dialog can lock the board for visitors and pick a height: `600`/`720`/`900` px, `100vh` (full window), or `auto` (grows with the board; use with Fit to screen off).
- API keys are never put in the code. Visitors enter their own Barchart OnDemand key, or you can add `data-futures-apikey="…"`, which anyone can read in your page source.
- Settings can also be written by hand: `data-title`, `data-theme` (dark/light), `data-style` (floor/modern/harvest), `data-locked`, `data-fit`, `data-refresh`, `data-ticker`, `data-futures-ticker`, `data-news-ticker`. See the top of `sg-quoteboard-embed.js`.

## Hosting the files yourself (no .css allowed)

Some site builders accept `.js` and `.html` uploads but not `.css`. `sg-styles.js` carries every stylesheet inside a script, so the files work from any host:

1. Upload all the `.js` and `.html` files, including `sg-styles.js`, into one folder.
2. Use that folder's address in place of `https://cgermain45.github.io/cashbid-widget/`. For example, the quoteboard embed becomes `<script src="https://your-host/your-folder/sg-quoteboard-embed.js"></script>`. The board page loads from the same folder, and the Embed button writes the right address when you open the board from there.
3. For standalone widgets, add `<script src="https://your-host/your-folder/sg-styles.js"></script>` before the widget scripts. Each widget then takes its styles from it instead of fetching a `.css` file. Only the styles a widget needs are applied.

After changing any `sg-*.css` file, rebuild with `python3 tools/build-styles.py` and upload the new `sg-styles.js`.
