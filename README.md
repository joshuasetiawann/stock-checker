<div align="center">

# 📈 Stock Price Checker

**A small Express API exercise for looking up one or two stock symbols.**

![Express 4](https://img.shields.io/badge/Express-4-555555?style=flat&logo=express&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-C99500?style=flat&logo=javascript&logoColor=white)
![HTML 5](https://img.shields.io/badge/HTML-5-E34F26?style=flat&logo=html5&logoColor=white)

</div>

---

This project fetches quote data from the freeCodeCamp stock-price proxy and exposes it through `/api/stock-prices`. It includes a browser page and an unfinished functional-test suite.

## Run locally

The manifest targets **Node.js 18.x**. Install npm dependencies, then start the server:

```bash
git clone https://github.com/joshuasetiawann/stock-checker.git
cd stock-checker
npm ci
npm start
```

Open **http://localhost:3000**. Set `PORT` to override the port. An internet connection is needed for the upstream quote service.

## API examples

```text
GET /api/stock-prices?stock=GOOG
GET /api/stock-prices?stock=GOOG&stock=MSFT
GET /api/stock-prices?stock=GOOG&like=true
```

The response is wrapped in `stockData`. A single-symbol request returns one object; a comparison returns an array.

## Implementation status

Quote lookup is implemented. The like workflow is incomplete: likes are counted internally but omitted from each returned quote, so the comparison's `rel_likes` calculation cannot produce the intended value. Like records are stored only in memory and disappear on restart. Missing-symbol validation also needs work.

`npm test` is defined, but the checked-in tests use Mocha's TDD globals and `chai.request` without the required runner/plugin setup. Do not treat this as a completed freeCodeCamp submission or a passing test suite.

## Project map

- [server.js](server.js): Express, Helmet, static hosting, and port configuration.
- [routes/api.js](routes/api.js): quote lookup and in-memory like records.
- [tests/2_functional-tests.js](tests/2_functional-tests.js): intended API behavior.
- `public/`: browser interface.

Built with Node.js, Express, node-fetch, Helmet, Mocha, and Chai.
