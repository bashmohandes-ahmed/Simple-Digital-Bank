# Simple Digital Bank

A browser-based digital bank demo — create an account, deposit, send money and review transactions across multiple currencies.

## Features

- **Account & balance** — create an account and track your balance in USD, EUR, EGP, CNY, RUB or ARS.
- **Deposits & transfers** — deposit funds and send money with a running transaction history.
- **Messages** — attach a message to your activity.
- **Demo only** — runs entirely in the browser; no real money moves and nothing is sent to a server.

## Run locally

Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```


## Validation

```bash
python3 tests/validate.py
```

Checks the page structure, accessibility hooks and colour palette of
`index.html` (no blue or white backgrounds) and fails on insecure links.

## Author

**Ahmed Farag** — Computer & Telecommunication Engineering student, Mansoura National University.
[GitHub](https://github.com/bashmohandes-ahmed) · [Portfolio](https://bashmohandes-ahmedgithubio.vercel.app) · [LinkedIn](https://www.linkedin.com/in/ahmed-f-208266329/)

## License

MIT — see [LICENSE](LICENSE).
