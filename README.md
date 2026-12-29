<p align="center">
  <a href="https://scrapfly.io/blog/posts/how-to-scrape-lowe"><picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/cover-orbweb-night.svg">
    <img src="./assets/cover-orbweb-day.svg" alt="Lowe&#x27;s Scraper for Python. Products and store locations." width="100%">
  </picture></a>
</p>

# Lowe's Scraper for Python

Call `scrape_store_locations` with a ZIP code to find nearby stores. For the catalog, search by keyword and pass product URLs to `scrape_products`.

[Extracted fields](#extracted-fields) · [Guide](https://scrapfly.io/blog/posts/how-to-scrape-lowe) · [Python SDK](https://github.com/scrapfly/python-scrapfly) · [Live tests](https://github.com/scrapfly/scrapfly-scrapers/blob/ci-status/status/lowes-scraper.md)

## Choose a function

With Python 3.12 or later, run `python preview.py` to list the inputs without an API key. See [lowes.py](lowes.py) for types and default values.

| Function | Required inputs | Optional inputs |
|---|---|---|
| `scrape_products` | `urls` | None |
| `scrape_search` | `query` | `max_pages` |
| `scrape_store_locations` | `zip_code` | `max_results` |

## Run a request

Install [Poetry](https://python-poetry.org/) and set `SCRAPFLY_KEY` in your shell using your [dashboard key](https://scrapfly.io/dashboard). Replace the uppercase values with your own inputs. The last argument is a JSON object.

```sh
poetry install --no-root
poetry run python run.py scrape_store_locations '{"zip_code": "ZIP_CODE"}'
```

The command prints JSON to standard output. Add `> result.json` to save it. A single call can fetch multiple pages and use [API credits](https://scrapfly.io/pricing). Only request data you have permission to access.

If the command reports a missing argument, check the required inputs above. To test the launcher without sending requests, run `python -m unittest -v test_preview`.

## Extracted fields

Each JSON Schema lists common fields. A page may omit some of them.

### `scrape_store_locations`

```json
{
  "type": "array",
  "items": {
    "type": "object",
    "properties": {
      "store_number": {"type": "string"},
      "name": {"type": ["string", "null"]},
      "address": {"type": ["string", "null"]},
      "city": {"type": ["string", "null"]},
      "state": {"type": ["string", "null"]},
      "zip_code": {"type": ["string", "null"]},
      "phone": {"type": ["string", "null"]},
      "distance": {"type": ["number", "null"]}
    }
  }
}
```

<details>
<summary><code>scrape_products</code> · product_id, item_number, model_id, url</summary>

```json
{
  "type": "array",
  "items": {
    "type": "object",
    "properties": {
      "product_id": {"type": ["string", "null"]},
      "item_number": {"type": ["string", "null"]},
      "model_id": {"type": ["string", "null"]},
      "url": {"type": "string"},
      "name": {"type": ["string", "null"]},
      "brand": {"type": ["string", "null"]},
      "price": {"type": ["number", "null"]},
      "selling_price": {"type": ["number", "null"]},
      "currency": {"type": ["string", "null"]},
      "description": {"type": ["string", "null"]},
      "specifications": {"type": "object"},
      "images": {"type": "array", "items": {"type": "string"}},
      "store_number": {"type": ["string", "null"]},
      "zip_code": {"type": ["string", "null"]}
    }
  }
}
```

</details>

<details>
<summary><code>scrape_search</code> · product_id, item_number, model_id, url</summary>

```json
{
  "type": "array",
  "items": {
    "type": "object",
    "properties": {
      "product_id": {"type": "string"},
      "item_number": {"type": ["string", "null"]},
      "model_id": {"type": ["string", "null"]},
      "url": {"type": ["string", "null"]},
      "name": {"type": ["string", "null"]},
      "brand": {"type": ["string", "null"]},
      "price": {"type": ["number", "null"]},
      "currency": {"type": ["string", "null"]},
      "image": {"type": ["string", "null"]}
    }
  }
}
```

</details>

## Source

The scraper lives in [the Python collection](https://github.com/scrapfly/scrapfly-scrapers/tree/main/lowes-scraper). This repository adds a single-function launcher and offline tests. [UPSTREAM](UPSTREAM) records the source revision.

[Report a parser issue](https://github.com/scrapfly/scrapfly-scrapers/issues/new) · [License](LICENSE)
