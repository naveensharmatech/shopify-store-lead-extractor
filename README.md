# Shopify Store Lead Extractor

A Python Apify Actor that searches for store candidates from user-provided niche terms, visits candidate websites, and extracts publicly visible contact and storefront signals into an Apify Dataset.

[Live Apify Actor](https://apify.com/opility/shopify-store-lead-extractor-emails-catalog-size-apps) · [Opility](https://opility.com/) · [Naveen Sharma](https://naveensharma.net/)

## Current behavior

- Builds DuckDuckGo HTML searches from each supplied search term and the phrase `myshopify.com store`.
- Visits candidate result websites and extracts email-like strings and links to supported social networks.
- Checks the candidate domain's `/products.json?limit=250` endpoint and records the number of products returned by that single request.
- Detects configured app fingerprints by searching the storefront HTML for known text or asset patterns.
- Deduplicates candidate domains and writes records to the Apify Dataset.

**Important limitations:** the current code does not independently verify that every search result is a Shopify store before recording it. A catalog count of zero can mean that the endpoint was unavailable, blocked, invalid, or returned no products; it is not proof of an empty catalog. Catalog counts are capped at the first 250 products returned by the single endpoint request. App detection is heuristic and can produce false positives or miss apps that do not expose the configured fingerprints. Extracted emails are not verified for ownership or deliverability.

## Run the Actor

Use the [Apify Store listing](https://apify.com/opility/shopify-store-lead-extractor-emails-catalog-size-apps) for hosted runs and current pricing/billing terms.

Example input:

```json
{
  "searchTerms": ["Beauty & Cosmetics", "Fitness & Sports"],
  "maxResults": 50,
  "detectTechStack": true
}
```

## Output

Each dataset item may contain a store name, candidate domain, website URL, input search term, catalog-size signal, detected app fingerprints, email-like strings, and social profile links. Treat these as research signals and review them before making business decisions or contacting a company.

## Technology

Python 3.11 · Apify SDK · HTTPX · BeautifulSoup · regular-expression fingerprint matching

## Repository structure

```text
.actor/       Actor metadata and input schema
src/main.py   Actor implementation
Dockerfile    Apify Python runtime image
requirements.txt
```

## Responsible use

Use only where permitted by applicable law, source-site terms, and platform policies. Publicly visible business contact information is not consent to unsolicited marketing. Apply appropriate review, suppression, and opt-out processes before outreach.

## Licence notice

A file named `LICENSE` is present, but its current text is incomplete and does not contain the full standard MIT grant and disclaimer. Do not assume that it provides a valid MIT licence. The licence text needs an owner-approved correction before this repository is represented as MIT-licensed.
