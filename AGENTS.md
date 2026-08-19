# Amazon_Price

A single-file Python script (`index.py`) that scrapes an Amazon Brazil product page with `requests` + `BeautifulSoup`, parses the product title and price, and emails a notification via Gmail SMTP when the price condition is met.

## Cursor Cloud specific instructions

- Runtime: Python 3 (`python3`). Dependencies are `requests` and `beautifulsoup4` (imported as `bs4`); `smtplib`/`email` are stdlib. There is no dependency manifest, lockfile, test suite, or linter config in this repo.
- Run the script with `python3 index.py`. It has no CLI args; on execution it immediately calls `check_price()`.
- Caveat (side effects): running `index.py` directly performs a live HTTP request to Amazon AND can send a real email through `send_email()`, which uses hardcoded Gmail credentials in the source. To exercise/verify the core scrape + parse logic without sending email, replicate the `check_price()` body (fetch → `find(id="productTitle")` → `find("span", class_="a-offscreen")` → strip `R$`, replace `,`→`.`, `float(...)`) in a throwaway script instead of invoking `index.py`.
- Caveat (fragility): if the price element is not found, `converted_price` becomes the string `"Preço não encontrado"` and the subsequent `converted_price < 100` comparison raises `TypeError` on Python 3. Amazon may also return an anti-bot page, in which case the selectors won't match.
