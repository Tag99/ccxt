# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What This Is

CCXT is a cryptocurrency exchange trading library available in **JavaScript, Python, and PHP** that provides a unified API across ~65 exchange markets. It exposes both raw per-exchange APIs (public + private) and an optional normalized cross-exchange interface (order books, tickers, trades, balances, orders).

## The Master/Slave Architecture (read this first)

This is the single most important thing to understand about this codebase.

**`ccxt.js` is the master source. Everything else is generated from it.** Do **not** hand-edit the generated files — your changes will be overwritten on the next build.

| File | Role |
|------|------|
| `ccxt.js` | **MASTER** — ES6 JavaScript, the only file you edit for exchange logic |
| `ccxt/__init__.py` | Generated Python version (slave) |
| `ccxt.php` | Generated PHP version (slave) |
| `ccxt.es5.js` | Generated ES5 build via Babel (this is the npm `main` entry point) |
| `README.rst` | Generated from `README.md` via pandoc (for PyPI) |

The Python and PHP versions are produced by **`transpile.js`**, a custom regexp-based transpiler — *not* a real parser. It does line-by-line regexp substitution from JS syntax to Python/PHP. This constrains how you must write JS (see "Writing Transpilable Code" below).

### Structure of `ccxt.js`

The file is divided by ruler comments into three zones. The transpiler only touches the middle zone.

```
//=============   ← first BOLD ruler
   ... derived exchange classes ...   ← TRANSPILABLE zone (JS → Python/PHP)
//=============   ← second BOLD ruler
```

- Code **above** the first bold ruler (`//====...`): base `Market` class, error classes, utility/crypto helpers. **Language-specific** — must be maintained by hand in all three languages.
- Code **between** the two bold rulers: the derived exchange definitions. **This is what gets transpiled.**
- Code **below** the second bold ruler: the `markets` registry, `defineAllMarkets`, and module exports. Language-specific.
- Thin rulers (`//----...`) separate individual exchange classes.

`transpile.js` literally finds the transpilable zone with `ccxtjs.match(/\/\/====(?:[\s\S]+?)\/\/====/)` and replaces everything between the matching `#====` / `//====` markers in the Python/PHP files. Keep those markers intact.

### How an exchange is defined

Each exchange is a plain object passed to `extend(...)` (or directly), e.g.:

```js
var _1broker = {
    'id': '_1broker',
    'name': '1Broker',
    'countries': 'US',
    'rateLimit': 2000,
    'version': 'v2',
    'urls': { 'api': ..., 'www': ..., 'doc': ... },
    'api': {
        'private': { 'get': [ 'market/bars', 'order/cancel', ... ] },
        'public':  { 'get': [ ... ] },
    },
    async fetchProducts () { ... },
    async fetchBalance () { ... },
    async fetchOrderBook (product) { ... },
    async fetchTicker (product) { ... },
    createOrder (...) { ... },
    cancelOrder (id) { ... },
    request (path, type, method, params) { ... },  // signs + sends
}
```

Inheritance uses `extend(parent, { ... })` (e.g. `var btcturk = extend(btctrader, {...})`). The base `Market` class (`init()`) **auto-generates API methods** from the `api` map: an entry like `api.private.get['order/cancel']` becomes callable methods `privateGetOrderCancel()` (camelCase) and `private_get_order_cancel()` (snake_case), each issuing `this.request(url, type, method, params)`.

After editing, **register new exchanges** in the `markets = { ... }` object below the second bold ruler.

## Writing Transpilable Code

Because `transpile.js` is regexp-based, JS in the transpilable zone must follow strict rules or it will silently produce broken Python/PHP:

- Use only base-class methods and the listed helpers; if you need a new primitive, implement it by hand in the base class **in all three languages**.
- Declare every local with `let`. Terminate every statement with `;` (PHP/C-style).
- Quote all associative keys as single-quoted strings: `obj['key']`, never `obj.key`.
- Unfold maps/comprehensions into plain `for` loops. The transpiler recognizes the C-style `for (let i = 0; i < x.length; i++)` form specifically.
- Use Python-style indentation — it is preserved verbatim across all languages.
- Avoid syntax sugar, deep nesting, and complex conditionals. Prefer simple one-liners.
- `async/await` is stripped for Python/PHP (the transpiler removes `await`).
- Method names are remapped explicitly in `transpile.js` (e.g. `fetchOrderBook` → `fetch_order_book`). If you add a new public method name, add its mapping there too.

When in doubt, mirror the style of an existing nearby exchange class.

## Common Commands

```bash
# Full build: regenerates ALL slave files (markets table, RST, Python, PHP, version, ES5)
./build.sh

# Individual build steps (npm scripts):
npm run transpile        # ccxt.js → ccxt/__init__.py + ccxt.php   (node transpile.js)
npm run build            # ccxt.js → ccxt.es5.js                   (babel)
npm run export-markets   # regenerate the markets table in README.md
npm run mdrst            # README.md → README.rst (requires pandoc)
npm run vss              # single-source the version number everywhere

# Tests (each runs through all markets: tickers, order books, balances)
npm test                 # builds, then runs node test.js against ccxt.es5.js with coverage
npm run fasttest         # node test.js --es6  → tests ccxt.js directly, no build/coverage

# Run a test for a single exchange / symbol (works in all three languages):
node test.js kraken
node test.js gdax BTC/USD
python test.py bitfinex ETH/BTC
php -f test.php hitbtc
```

`npm run fasttest` (which runs `node test --es6`) is the fastest inner loop — it tests `ccxt.js` directly without transpiling or babel. Before considering a change complete, run a full `./build.sh` so the Python/PHP/ES5 slaves stay in sync, and verify the transpiled output looks sane.

`test.js` loads API keys from `keys.json` and points `gdax` at its sandbox. Without keys, only public API portions exercise meaningfully.

## Version Management

The version is **single-sourced from `package.json`** by `vss.js`, which writes it into `ccxt.js` (`var version`), `ccxt/__init__.py` (`__version__`), and PHP. `setup.py` also reads `package.json` for the PyPI version. `vss.js` *increments the patch number* when run. Do not hand-edit version strings in individual files.

## Conventions

- The base `Market` class lives in plain ES5-ish prototype style (`this.method = function () {...}`) above the first ruler, intentionally, so it transpiles/runs identically across environments.
- Error hierarchy: `CCXTError` → `DDoSProtectionError`, `TimeoutError`, `AuthenticationError`, `NotAvailableError` (→ `MarketNotAvailableError`, `TickerNotAvailableError`, etc.). HTTP 429 / Cloudflare/Incapsula bodies raise `DDoSProtectionError`.
- Normalized "products" expose `id`, `symbol` (e.g. `BTC/USD`), `base`, `quote`, and raw `info`. Symbols are the cross-exchange key; ids are the exchange-native key.
- `rateLimit` (ms) and `nonce()` (default `this.seconds`) are per-exchange; private requests typically sign with `hmac`.

## Don't

- Don't edit `ccxt/__init__.py`, `ccxt.php`, `ccxt.es5.js`, or `README.rst` directly — they are generated.
- Don't add exchange logic outside the two bold rulers in `ccxt.js`.
- Don't run `publish.sh` (publishes to npm/PyPI) unless explicitly asked.
