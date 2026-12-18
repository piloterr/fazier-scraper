<p align="center">
  <a href="https://www.piloterr.com"><img src="images/banner.png" alt="Fazier Scraper API by Piloterr – scrape Fazier data as JSON" width="100%"></a>
</p>

# Fazier Scraper API

[![Discord](https://img.shields.io/badge/Discord-Join%20the%20community-5865F2?logo=discord&logoColor=white)](https://discord.gg/CFj3ph8aHU) [![Get API key](https://img.shields.io/badge/Piloterr-Get%20a%20free%20API%20key-111827)](https://app.piloterr.com) [![API docs](https://img.shields.io/badge/Docs-OpenAPI-0EA5E9)](https://app.piloterr.com/openapi) [![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

The **Piloterr Fazier Scraper API** lets you extract public data from Fazier as **clean, structured JSON** — no proxies, headless browsers or HTML parsing to maintain. Endpoints available in production:

- **Fazier Product API** — Get one Fazier launch, including its pitch, makers, and product URL.
- **Fazier Search API** — List Fazier product launches for a day, a week, or a keyword.

Use it for startup discovery, competitor watch, lead generation, investment sourcing or market research on new products and tools.

| Endpoint | Path | Credits | What you get |
|---|---|---|---|
| [Fazier Product API](#fazier-product-api) | `/v2/fazier/product` | 100 | Get one Fazier launch, including its pitch, makers, and product URL. |
| [Fazier Search API](#fazier-search-api) | `/v2/fazier/search` | 100 | List Fazier product launches for a day, a week, or a keyword. |

## Table of contents

- [How it works](#how-it-works)
- [Fazier Product API](#fazier-product-api)
- [Fazier Search API](#fazier-search-api)
- [Code examples in other languages](#code-examples-in-other-languages)
- [Practical use cases](#practical-use-cases)
- [Why Piloterr?](#why-piloterr)
- [FAQ](#faq)
- [Official SDKs](#official-sdks)
- [Related scrapers](#related-scrapers)
- [Support](#support)

## How it works

1. **Create a free Piloterr account** and copy your API key from the [dashboard](https://app.piloterr.com).
2. **Send a `GET` (or `POST`) request** to `https://api.piloterr.com/v2/...` with the header `x-api-key: YOUR_API_KEY`.
3. **Receive structured JSON** — Piloterr handles rendering, proxies, retries and parsing.

```bash
export PILOTERR_API_KEY="your-api-key"
pip install requests        # Python
# TypeScript: Node.js 18+ (native fetch), run with `npx tsx file.ts`
```

> Every endpoint accepts both `GET` (query string) and `POST` (JSON body with the same fields).

## Fazier Product API

Get one Fazier launch, including its pitch, makers, and product URL.

`GET | POST https://api.piloterr.com/v2/fazier/product` · **100 credits per request** · [Full reference](https://app.piloterr.com/openapi)

### Request parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `query` | string | ✅ | A Fazier launch slug or product URL. |

### Python example

```python
import json
import os
import requests

response = requests.get(
    "https://api.piloterr.com/v2/fazier/product",
    headers={"x-api-key": os.environ["PILOTERR_API_KEY"]},
    params={
        "query": "spumio-clean",
    },
    timeout=120,
)
response.raise_for_status()
data = response.json()

print(json.dumps(data, indent=2, ensure_ascii=False)[:2000])
```

### TypeScript example

```typescript
type FazierProduct = {
  id?: number;
  url?: string;
  name?: string;
  slug?: string;
  makers?: {
    id?: number;
    name?: string;
    headline?: string;
    username?: string;
  }[];
  topics?: {
    id?: number;
    name?: string;
    slug?: string;
  }[];
  tagline?: string;
  features?: string[];
  badge_url?: string;
  description?: string;
  launch_date?: string;
  product_url?: string;
  twitter_url?: string;
  youtube_url?: string;
  pricing_type?: string;
  category_type?: string;
  upvotes_count?: number;
  comments_count?: number;
};

const params = new URLSearchParams({
  "query": "spumio-clean",
});

const response = await fetch(`https://api.piloterr.com/v2/fazier/product?${params}`, {
  headers: { "x-api-key": process.env.PILOTERR_API_KEY! },
});
if (!response.ok) throw new Error(`Piloterr error ${response.status}: ${await response.text()}`);

const data = (await response.json()) as FazierProduct;

console.log(JSON.stringify(data, null, 2).slice(0, 2000));
```

<details>
<summary><b>POST variant</b></summary>

```http
POST https://api.piloterr.com/v2/fazier/product
x-api-key: YOUR_API_KEY
Content-Type: application/json

{"query": "spumio-clean"}
```
</details>

### Output example

Example response from the API reference, abridged — real values depend on the page you scrape.

```json
{
  "id": 17931,
  "url": "https://fazier.com/launches/spumio-clean",
  "name": "Spumio Clean",
  "slug": "spumio-clean",
  "makers": [
    {
      "id": 46102,
      "name": "Benedetto Giordano",
      "headline": "Indie Mac developer from Italy. I make Spumio apps: simple, safe and honest.",
      "username": "example"
    }
  ],
  "topics": [
    {
      "id": 8,
      "name": "Productivity",
      "slug": "productivity"
    }
  ],
  "tagline": "A Mac cleaner that deletes nothing without your OK",
  "features": [
    "Clean caches, logs and junk files, Xcode, Gradle and npm included",
    "Uninstall apps together with their leftover files"
  ],
  "badge_url": "https://fazier.com/api/v1/public/badges/embed_image.svg?launch_id=17931&badge_type=featured",
  "description": "Spumio Clean is a Mac cleaner that frees up disk space safely: it finds junk files and moves them to the Trash only when you decide. Noth…",
  "launch_date": "2026-12-12",
  "product_url": "https://spumio.com/en/",
  "twitter_url": "https://x.com/spumioapp",
  "youtube_url": "https://www.youtube.com/watch?v=oUuL-yALx50",
  "pricing_type": "Paid",
  "category_type": "Products",
  "upvotes_count": 32,
  "comments_count": 5
}
```

### Response fields

| Field | Type | Description |
|---|---|---|
| `id` | integer |  |
| `url` | string |  |
| `name` | string |  |
| `slug` | string |  |
| `makers[]` | object[] |  |
| `makers[].id` | integer |  |
| `makers[].name` | string |  |
| `makers[].headline` | string |  |
| `makers[].username` | string |  |
| `topics[]` | object[] |  |
| `topics[].id` | integer |  |
| `topics[].name` | string |  |
| `topics[].slug` | string |  |
| `tagline` | string |  |
| `features` | string[] |  |
| `badge_url` | string |  |
| `description` | string |  |
| `launch_date` | string |  |
| `product_url` | string |  |
| `twitter_url` | string |  |
| `youtube_url` | string |  |
| `pricing_type` | string |  |
| `category_type` | string |  |
| `upvotes_count` | integer |  |
| `comments_count` | integer |  |

## Fazier Search API

List Fazier product launches for a day, a week, or a keyword.

`GET | POST https://api.piloterr.com/v2/fazier/search` · **100 credits per request** · [Full reference](https://app.piloterr.com/openapi)

### Request parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `query` | string | ✅ | A keyword, a date, or a Fazier listing URL. daily, today, yesterday, and weekly select a launch board. |

### Python example

```python
import json
import os
import requests

response = requests.get(
    "https://api.piloterr.com/v2/fazier/search",
    headers={"x-api-key": os.environ["PILOTERR_API_KEY"]},
    params={
        "query": "daily",
    },
    timeout=120,
)
response.raise_for_status()
data = response.json()

print(json.dumps(data, indent=2, ensure_ascii=False)[:2000])
```

### TypeScript example

```typescript
type FazierSearch = {
  results?: {
    id?: number;
    url?: string;
    name?: string;
    slug?: string;
    tagline?: string;
    launch_date?: string;
    pricing_type?: string;
    thumbnail_url?: string;
    upvotes_count?: number;
  }[];
  pagination?: {
    next?: unknown;
    page?: number;
    per_page?: number;
    total_pages?: number;
    total_results?: number;
  };
};

const params = new URLSearchParams({
  "query": "daily",
});

const response = await fetch(`https://api.piloterr.com/v2/fazier/search?${params}`, {
  headers: { "x-api-key": process.env.PILOTERR_API_KEY! },
});
if (!response.ok) throw new Error(`Piloterr error ${response.status}: ${await response.text()}`);

const data = (await response.json()) as FazierSearch;

console.log(JSON.stringify(data, null, 2).slice(0, 2000));
```

<details>
<summary><b>POST variant</b></summary>

```http
POST https://api.piloterr.com/v2/fazier/search
x-api-key: YOUR_API_KEY
Content-Type: application/json

{"query": "daily"}
```
</details>

### Output example

Example response from the API reference, abridged — real values depend on the page you scrape.

```json
{
  "results": [
    {
      "id": 17931,
      "url": "https://fazier.com/launches/spumio-clean",
      "name": "Spumio Clean",
      "slug": "spumio-clean",
      "tagline": "A Mac cleaner that deletes nothing without your OK",
      "launch_date": "2026-12-12",
      "pricing_type": "Paid",
      "thumbnail_url": "https://r2.fazier.com/launches/thumbnail/zp6sv6nwsa3npnobpgiak58qh305.webp",
      "upvotes_count": 32
    }
  ],
  "pagination": {
    "next": null,
    "page": 1,
    "per_page": 112,
    "total_pages": 1,
    "total_results": 112
  }
}
```

### Response fields

| Field | Type | Description |
|---|---|---|
| `results[]` | object[] |  |
| `results[].id` | integer |  |
| `results[].url` | string |  |
| `results[].name` | string |  |
| `results[].slug` | string |  |
| `results[].tagline` | string |  |
| `results[].launch_date` | string |  |
| `results[].pricing_type` | string |  |
| `results[].thumbnail_url` | string |  |
| `results[].upvotes_count` | integer |  |
| `pagination` | object |  |
| `pagination.next` | null |  |
| `pagination.page` | integer |  |
| `pagination.per_page` | integer |  |
| `pagination.total_pages` | integer |  |
| `pagination.total_results` | integer |  |

## Code examples in other languages

Ready-to-run examples live in the [`examples/`](examples) folder. Each one reads your key from the `PILOTERR_API_KEY` environment variable.

| Language | Product | Search |
|---|---|---|
| cURL (Bash) | [`product`](examples/curl/product.sh) | [`search`](examples/curl/search.sh) |
| PHP | [`product`](examples/php/product.php) | [`search`](examples/php/search.php) |
| C# | [`product`](examples/csharp/Product.cs) | [`search`](examples/csharp/Search.cs) |
| Go | [`product`](examples/go/product.go) | [`search`](examples/go/search.go) |
| Java | [`product`](examples/java/ProductExample.java) | [`search`](examples/java/SearchExample.java) |
| Ruby | [`product`](examples/ruby/product.rb) | [`search`](examples/ruby/search.rb) |
| Node.js | [`product`](examples/nodejs/product.mjs) | [`search`](examples/nodejs/search.mjs) |

## Practical use cases

- **Startup discovery** — Spot new products and tools as soon as they launch.
- **Competitor watch** — Get alerted when products in your space launch or get featured.
- **Lead generation** — Build lists of new products with their websites and links.
- **Investment sourcing** — Screen early-stage products for deal flow.
- **Market research** — Map categories, pricing and trends among new launches.

## Why Piloterr?

- **No infrastructure** — no proxies, headless browsers or CAPTCHA solving to run yourself.
- **Structured JSON** — stable, documented fields instead of brittle HTML selectors.
- **Pay per request** — transparent credit cost per endpoint, failed requests are retried for you.
- **One API key, hundreds of sources** — Fazier plus many other e-commerce, search and company data endpoints in the [Piloterr library](https://www.piloterr.com/library).
- **Any language** — plain HTTPS + JSON, with examples for Python, TypeScript, cURL, PHP, C#, Go, Java, Ruby and Node.js.
- **Run it over a list** — [Piloterr Dataflow](https://github.com/piloterr/dataflow) calls this API for every row of a CSV or a list, once or on a schedule, and returns the results as a file, an alert or a webhook.

## FAQ

### Is it legal to scrape Fazier?

Collecting publicly available data is generally allowed in many jurisdictions, but rules depend on your country, the data you collect and how you use it. Avoid personal data unless you have a lawful basis, respect the website's terms where they apply, and get legal advice for your specific use case. This is not legal advice.

### Do I need proxies or a headless browser?

No. Piloterr handles rendering, proxy rotation and retries on its side. You only send an HTTPS request with your `x-api-key` header and receive JSON.

### How much does a request cost?

Credits per call: `/v2/fazier/product` **100**, `/v2/fazier/search` **100**. See the [Piloterr website](https://www.piloterr.com) for plans.

### What data does the Fazier API return?

Each endpoint returns structured JSON: **Fazier Product** — `id`, `url`, `name`, `slug`, `makers[]`, `makers[].id`; **Fazier Search** — `results[]`, `results[].id`, `results[].url`, `results[].name`, `results[].slug`, `results[].tagline`.

### Which languages are supported?

Any language that can make an HTTP request. This README shows Python and TypeScript; the [`examples/`](examples) folder contains cURL, PHP, C#, Go, Java, Ruby and Node.js.

## Official SDKs

Use Piloterr from your own language with a typed client:

| SDK | Package | Install |
| --- | --- | --- |
| Node.js | [`@piloterr/sdk`](https://www.npmjs.com/package/@piloterr/sdk) | `npm install @piloterr/sdk` |
| Python | [`piloterr`](https://pypi.org/project/piloterr/) | `pip install piloterr` |
| Go | [`piloterr-go`](https://pkg.go.dev/github.com/piloterr/piloterr-go) | `go get github.com/piloterr/piloterr-go` |
| .NET | [`Piloterr`](https://www.nuget.org/packages/Piloterr) | `dotnet add package Piloterr` |
| Ruby | [`piloterr`](https://rubygems.org/gems/piloterr) | `gem install piloterr` |
| PHP | [`piloterr/sdk`](https://packagist.org/packages/piloterr/sdk) | `composer require piloterr/sdk` |
| Java | [`piloterr-java`](https://github.com/piloterr/piloterr-java) | build from source, see its README |
| CLI | [`@piloterr/cli`](https://www.npmjs.com/package/@piloterr/cli) | `npm install -g @piloterr/cli` |
| MCP server | [`@piloterr/mcp`](https://www.npmjs.com/package/@piloterr/mcp) | `npx -y @piloterr/mcp` |

## Related scrapers

- [BetaList Scraper API](https://github.com/piloterr/betalist-scraper)
- [DevHunt Scraper API](https://github.com/piloterr/devhunt-scraper)
- [Indie Hackers Scraper API](https://github.com/piloterr/indiehackers-scraper)
- [Launching Next Scraper API](https://github.com/piloterr/launchingnext-scraper)
- [Microlaunch Scraper API](https://github.com/piloterr/microlaunch-scraper)
- [OpenHunts Scraper API](https://github.com/piloterr/openhunts-scraper)
- [All Piloterr scrapers on GitHub](https://github.com/piloterr)

## Support

- 💬 Join the [Piloterr Discord](https://discord.gg/CFj3ph8aHU) to ask questions and share what you build.
- 📚 Browse the [API reference (OpenAPI)](https://app.piloterr.com/openapi) and the [Piloterr library](https://www.piloterr.com/library).
- 🔑 [Get your API key](https://app.piloterr.com).

---

<p align="center">
  <a href="https://www.piloterr.com">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="images/logo-dark.svg">
      <img src="images/logo.svg" alt="Piloterr" height="32">
    </picture>
  </a>
  <br>
  <sub>Built by <a href="https://www.piloterr.com">Piloterr</a> — web scraping APIs for e-commerce, search, real estate and more, one API key.</sub>
</p>

<sub>Fazier is a trademark of its respective owner. This repository is not affiliated with or endorsed by Fazier. Examples are released under the MIT license.</sub>
