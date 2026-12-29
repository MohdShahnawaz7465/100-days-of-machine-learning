# Day 18 — Pandas DataFrame Using Web Scraping

Extracting structured fields from multi-page HTML using `requests` and `BeautifulSoup` (`lxml` parser) and building a pandas DataFrame.

## What's Inside

| File | Description |
| --- | --- |
| [day18.ipynb](day18.ipynb) | 33 cells (27 code, 6 markdown) scraping paginated product listings into a DataFrame |

## Key Concepts & Walkthrough

- Shows setting a `User-Agent` header dict to handle basic HTTP `403` responses.
- Fetches HTML from `https://books.toscrape.com/` and parses it with `BeautifulSoup(webpage, 'lxml')`.
- Locates repeated card containers (`soup.find_all('article', class_='product_pod')`) instead of scraping disconnected tag lists, then extracts book names, star ratings (`p.star-rating`), prices (`p.price_color`), and availability.
- Loops across catalog pages (`catalogue/page-{}.html`) and combines pages into `final`.

## Notes / Gotchas

- Some markdown headings and variable names (`company`, `no_of_employee`) still reflect the original lecture target (`ambitionbox.com`), while the active code scrapes `books.toscrape.com` (a practice-friendly site).
- Requires internet access and the `lxml` parser package.

## Interview Quick-Hits

- **Why iterate over whole container elements (`article.product_pod`) instead of separate `find_all` lists?** If one item lacks a rating or price, separate lists shift out of alignment and silently corrupt rows; parsing per-container keeps every row synchronized (using `None` for missing fields).
- **When should you check `robots.txt` / Terms of Service?** Before scraping any production site; prefer official APIs where available and rate-limit requests.
