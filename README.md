# Trivago Scraper API

[![Oxylabs promo code](https://raw.githubusercontent.com/oxylabs/product-integrations/refs/heads/master/Affiliate-Universal-1090x275.png)](https://oxylabs.io/pages/gitoxy?utm_source=github&utm_medium=referral&utm_content=trivago-scraper&utm_campaign=banner&groupid=877)

<p align="left">
  <a href="https://oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=trivago-scraper&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/%F0%9F%9A%80_Get_Started-FF6B35?style=for-the-badge" alt="Get started"></a>
  <a href="https://developers.oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=trivago-scraper&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/%F0%9F%93%9A_Documentation-4A90E2?style=for-the-badge" alt="Documentation"></a>
  <a href="https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=trivago-scraper&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/%F0%9F%93%8A_Dashboard-2EA44F?style=for-the-badge" alt="Dashboard"></a>
  <a href="https://discord.gg/Pds3gBmKMH"><img src="https://img.shields.io/badge/%F0%9F%92%AC_Discord-5865F2?style=for-the-badge" alt="Discord"></a>
  <a href="https://www.youtube.com/@oxylabs"><img src="https://img.shields.io/badge/%E2%96%B6%EF%B8%8F_YouTube-FF0000?style=for-the-badge" alt="YouTube"></a>
</p>

This repository shows how to collect public Trivago data with Oxylabs’ [Web API](https://oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=trivago-scraper&groupid=877): the request below points the API’s Universal source at a Trivago URL, and the API handles proxy selection, rendering and retries before returning the page. There is no dedicated Trivago endpoint — Universal is the supported route, and the code examples below are ready to run.

- [What is the Trivago Scraper?](#what-is-the-trivago-scraper)
- [How it works](#how-it-works)
- [Practical use cases](#practical-use-cases)
- [Why choose Oxylabs?](#why-choose-oxylabs)
- [FAQ](#faq)
- [Learn more](#learn-more)
- [Contacts](#contacts)

## What is the Trivago Scraper?

Trivago is a hotel metasearch engine rather than a booking site: a result page shows the same
property priced by several booking sites at once, and the row you care about is usually the
comparison, not the headline rate.

That shapes what you have to send. A Trivago URL carries check-in and check-out dates, party size,
currency and point of sale, and prices move with all of them, so a scrape without those parameters
is not reproducible. Rates are typically shown for the whole stay rather than per night, and the
comparison table is rendered client-side, which is why the request below asks for a rendered page
rather than raw HTML.

> **About this guide:** Web Scraper API is currently available to existing customers only — the documentation now lists it as *Web Scraper API (Classic)*. It is kept for customers who already use Web Scraper API. If you are new to Oxylabs, use [Web API](https://oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=trivago-scraper&groupid=877) and the [Web API documentation](https://developers.oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=trivago-scraper&groupid=877) instead.

## How it works

You can get Trivago results by providing your own URLs to our service. We can return the HTML for any Trivago page you like.

### Python code example

The example below illustrates how you can get HTML of Trivago page.

```python
import requests
from pprint import pprint

# Structure payload.
payload = {
    'source': 'universal',
    'url': 'https://www.trivago.com/en-us/odr/hotels-chicago-illinois?search=200-14411&_gl=1*1u91udd*_up*mq..&gclid=trivago'
}

# Get response.
response = requests.request(
    'POST',
    'https://realtime.oxylabs.io/v1/queries',
    auth=('user', 'pass1'),
    json=payload,
)

# Instead of response with job status and results url, this will return the
# JSON response with the result.
pprint(response.json())
```
Find code examples for other programming languages [**here**](https://github.com/oxylabs/trivago-scraper/tree/main/code%20examples)

### Output Example
```json
{
  "results": [
    {
      "content": "<!DOCTYPE html><html lang=\"en-US\" dir=\"ltr\"><head><meta charSet=\"utf-8\"/><meta name=\"viewport\" conte ... </html>",
      "created_at": "2023-12-18 11:07:45",
      "updated_at": "2023-12-18 11:07:47",
      "page": 1,
      "url": "https://www.trivago.com/en-us/odr/hotels-chicago-illinois?search=200-14411&_gl=1*1u91udd*_up*mq..&gclid=trivago",
      "job_id": "7142470490890738689",
      "status_code": 200
    }
  ]
}
```
With our Trivago Scraper, you can seamlessly extract public data from any Trivago web page. Gather essential hotel details like location, ratings, amenities, or guest reviews, to understand the hospitality industry and stay ahead in your business. If you need any assistance, our support team is just a live chat or an email away at support@oxylabs.io.

## Practical use cases

| Use case | What you collect |
| --- | --- |
| Rate parity checks | What each booking site quotes for the same property and dates — the comparison Trivago exists to show |
| Competitive rate monitoring | A property's price against the same set of competitors across a booking window |
| Market and seasonality research | The same destination sampled across dates, so rates can be read against season, events and lead time |
| Availability tracking | Which properties appear for a destination and date range, and which drop out as they sell out |
| Point-of-sale differences | The same stay priced from different localised domains and currencies |
| Partner coverage | Which booking sites are quoted for a property, and how that set changes over time |

## Why choose Oxylabs?

- **Access handled for you:** JavaScript rendering, proxy rotation and traffic challenges are the service's problem, not your code's.
- **Built for scale:** the same infrastructure behind millions of daily requests, with a 195+ country proxy pool underneath.
- **Output you can use:** Markdown, HTML, structured JSON or a screenshot, chosen per request.
- **Pay for results, not attempts:** you are charged for successfully delivered results — see [pricing](https://oxylabs.io/products/web-api/scrape/pricing?utm_source=github&utm_medium=referral&utm_content=trivago-scraper&groupid=877).
- **Support around the clock:** 24/7 support, trusted by 15,000+ clients globally.

To evaluate our products before purchasing, you may request a free trial by submitting an inquiry. Free trials are subject to approval and involve no upfront commitment.

## FAQ

### Which Trivago domains can I collect?

Trivago runs a localised domain per market, and each one returns its own currency, language and set of booking partners. Pass the URL of the market you actually want, and geo-target the request to match it.

### Do I need to send dates?

Yes, for anything price-related. Without check-in and check-out dates in the URL, Trivago shows a default or placeholder view, and the figures you get back will not correspond to a bookable stay.

### Does it render JavaScript?

Yes. The comparison table is built client-side, so ask for a rendered result. The Python example below uses the Universal source, which handles rendering for you.

### Is the price per night or for the whole stay?

Trivago generally shows the total for the stay you asked for, and sometimes a per-night figure beside it. Which one is displayed depends on the market and the layout, so parse the label rather than assuming.

### Is scraping Trivago legal?

Collecting publicly available information is generally permitted, but the answer depends on your jurisdiction, the data involved and how you use it. Review the site's terms and take your own legal advice — this repository is not legal guidance.

## Learn more

- [Web API](https://oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=trivago-scraper&groupid=877) — the product this example calls, and its Universal source
- [Web API documentation](https://developers.oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=trivago-scraper&groupid=877) — parameters, sources and response formats
- [All scraping targets](https://oxylabs.io/products/web-api/scrape?utm_source=github&utm_medium=referral&utm_content=trivago-scraper&groupid=877) — targets with a dedicated endpoint
- [Oxylabs Dashboard](https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=trivago-scraper&groupid=877) — usage, credentials and live chat

## Contacts

If you have questions or need support, reach out at [support@oxylabs.io](mailto:support@oxylabs.io), through live chat on the [Oxylabs Dashboard](https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=trivago-scraper&groupid=877), or join our [Discord community](https://discord.gg/Pds3gBmKMH). You can also watch on [YouTube](https://www.youtube.com/@oxylabs) and follow Oxylabs on [GitHub](https://github.com/oxylabs). For enterprise inquiries, contact your dedicated account manager.
