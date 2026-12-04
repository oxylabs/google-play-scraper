# Google Play Scraper

[![Oxylabs promo code](https://github.com/oxylabs/google-play-scraper/blob/main/13-Scrape-Google-data-with-Web-API.png)](https://oxylabs.io/products/scraper-api/serp/google?utm_source=github&utm_medium=referral&utm_content=google-play-scraper&utm_campaign=banner&groupid=877)

<p align="left">
  <a href="https://oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=google-play-scraper&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/%F0%9F%9A%80_Get_Started-FF6B35?style=for-the-badge" alt="Get started"></a>
  <a href="https://developers.oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=google-play-scraper&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/%F0%9F%93%9A_Documentation-4A90E2?style=for-the-badge" alt="Documentation"></a>
  <a href="https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=google-play-scraper&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/%F0%9F%93%8A_Dashboard-2EA44F?style=for-the-badge" alt="Dashboard"></a>
  <a href="https://discord.gg/Pds3gBmKMH"><img src="https://img.shields.io/badge/%F0%9F%92%AC_Discord-5865F2?style=for-the-badge" alt="Discord"></a>
  <a href="https://www.youtube.com/@oxylabs"><img src="https://img.shields.io/badge/%E2%96%B6%EF%B8%8F_YouTube-FF0000?style=for-the-badge" alt="YouTube"></a>
</p>

This tutorial will show you how to gather public data from the Google Play store, including data points like title, price, version number, download rates, reviews, and more. In this repository, you can find a free Google Play scraper tool, designed for smaller-scale scraping tasks. If you want to increase your scraping scale, the second part of this guide will show you how to utilize a far more effective Oxylabs' [Scraper API](https://oxylabs.io/products/scraper-api?utm_source=github&utm_medium=referral&utm_content=google-play-scraper&groupid=877). To evaluate our products before purchasing, you may request a free trial by submitting an inquiry. Free trials are subject to approval and involve no upfront commitment.

- [Free Google Play Scraper](#free-google-play-scraper)
  * [Prerequisites](#prerequisites)
  * [Installation](#installation)
  * [Scraping Google Play](#scraping-google-play)
    + [1. Select a category:](#1-select-a-category)
    + [2. Use a search keyword:](#2-use-a-search-keyword)
  * [Notes](#notes)
- [Scrape Google Play data with Oxylabs Scraper API](#scrape-google-play-data-with-oxylabs-scraper-api)
  * [Python code example](#python-code-example)
  * [Output example](#output-example)
- [What does a Google Play scraper do?](#what-does-a-google-play-scraper-do)
- [Practical use cases](#practical-use-cases)
- [Why choose Oxylabs?](#why-choose-oxylabs)
- [FAQ](#faq)
- [Learn more](#learn-more)
- [Contacts](#contacts)

## What does a Google Play scraper do?

A Google Play scraper collects publicly available data from the Google Play Store so you don't copy
it by hand. Point it at a category or a search keyword and it returns structured app data: title,
developer, price, rating, number of reviews, version, install count and the app's URL.

Two ways to do it are covered here:

- **Free Google Play scraper:** the Python tool in this repository, which saves app data from a
  category or search term to a CSV file. Best for small, one-off jobs.
- **Oxylabs Scraper API:** a managed service that handles proxy rotation, retries and parsing, and
  returns Google Play data in real time at scale.

## Free Google Play Scraper

A free tool which you can use to get data for apps, books, or movies from Google Play using a specific search query.

### Prerequisites

To run this tool, you need to have Python `3.11` or later installed on your system.

### Installation

Open up a terminal window, navigate to this repository, and run this command:

```make install```

### Scraping Google Play

#### 1. Select a category:

To scrape data from Google Play, first choose one of these categories, that are available in Google Play:

- `apps`
- `movies`
- `books`

The default category in the tool is `apps`, so feel free to omit the `CATEGORY` parameter from the command if that's the category you need. 

If you prefer to choose a different category than `apps`, run this command in your terminal:

```bash
make scrape QUERY="<your_query>" CATEGORY="<your_chosen_category>
```

Otherwise, the command should look like this:

```bash
make scrape QUERY="<your_query>"
```

> [!NOTE]
> Make sure the category name is in **lowercase**. 


#### 2. Use a search keyword:

For this example, let's try scraping Google Play results for movies about fishing. The command should look like this:

```bash
make scrape QUERY="fishing" CATEGORY="movies"
```

> [!NOTE]
> Make sure to enclose your query and category in quotation marks. Otherwise, the tool might have trouble parsing it.

After running the command, you should see a similar output in your terminal:

<img width="845" alt="image" src="https://github.com/user-attachments/assets/622cda14-820c-42ec-810b-f099b5561dbf">

After the tool finishes running, you can find a file named `movies_play_items.csv` in your current working directory. This file contains Google Play items for the query and category you entered. The file name will always be in this format: `{category}_play_items.csv`. The generated CSV file contains these columns of data:

- `title` - The title of the movie.
- `price` - The price of the movie to rent.
- `rating` - The rating of the movie.
- `cover_url` - The URL to the image of the cover for the movie.
- `url` - The URL for the movie.

Here's an example of how the scraped and parsed data should look like:

<img width="982" alt="image" src="https://github.com/user-attachments/assets/066e25bf-c4e8-4144-95bf-942453dd484f">

### Notes

In case the code doesn't work or your project is of bigger scale, please refer to the second part of the tutorial. There, we showcase how to scrape public data with Oxylabs Scraper API.

## Scrape Google Play data with Oxylabs Scraper API

Once you have access to the API, you'll have to use your API credentials for authentication.

You can retrieve Google Play results by providing your target URLs and
forming a `payload` with job parameters. [Scraper API](https://oxylabs.io/products/scraper-api?utm_source=github&utm_medium=referral&utm_content=google-play-scraper&groupid=877) will return the **HTML** of
any public Google Play page you have provided.

### Python code example

The following examples demonstrate how you can get Google Play results
in HTML format. To begin, you need to send the request to the API using
the
[<u>Push-Pull</u>](https://developers.oxylabs.io/products/web-scraper-api/integration-methods/push-pull?utm_source=github&utm_medium=referral&utm_content=google-play-scraper&groupid=877)
method (or [other methods](https://developers.oxylabs.io/products/web-scraper-api/integration-methods?utm_source=github&utm_medium=referral&utm_content=google-play-scraper&groupid=877)):

```python
import requests
from pprint import pprint

# Structure payload.
payload = {
   'source': 'google',
   'url': 'https://play.google.com/store/games?hl=en_GB&gl=UK',
   'user_agent_type': 'desktop_edge',
   'render': 'html',
   'geo_location': 'United Kingdom',
   'locale': 'en-gb'
}

# Get response.
response = requests.request(
    'POST',
    'https://data.oxylabs.io/v1/queries',
    auth=('USERNAME', 'PASSWORD'), #Your credentials go here
    json=payload
)

# This will return a JSON response with job information and results URLs.
pprint(response.json())
```

Once the job is finished, you can then send another request to retrieve
the Google Play results. Here, you must use the **job ID** value that’s
provided in the response of the above code sample:

```python
import requests
from pprint import pprint

# Get response.
response = requests.request(
    'GET',
    'http://data.oxylabs.io/v1/queries/{job_id}/results',
    auth=('USERNAME', 'PASSWORD')
)

# This will return a JSON response with scraped results.
pprint(response.json())
```

Visit our
[<u>documentation</u>](https://developers.oxylabs.io/api-targets/search-engines/google/url?utm_source=github&utm_medium=referral&utm_content=google-play-scraper&groupid=877)
for more information.

### Output example

The response will be in JSON format, containing HTML content and details about the job itself:

```json
{
  "results": [
    {
      "content": "<!DOCTYPE html><html lang=\"en\" dir=\"ltr\"><head><meta http-equiv=\"origin-trial\" content=\"Az520Inasey3TAyqLyojQa8MnmCALSEU29yQFW8dePZ7xQTvSt73pHazLFTK5f7SyLUJSo2uKLesEtEa9aUYcgMAAACPeyJvcmlnaW4iOiJodHRw...",
      "created_at": "2023-08-28 14:14:59",
      "updated_at": "2023-08-28 14:15:35",
      "page": 1,
      "url": "https://play.google.com/store/games?hl=en_GB&gl=US",
      "job_id": "7101930169060862977",
      "status_code": 200
    }
  ]
}
```
To get parsed results, use the free [Custom Parser](https://developers.oxylabs.io/products/web-scraper-api/features/custom-parser?utm_source=github&utm_medium=referral&utm_content=google-play-scraper&groupid=877) feature. Check out this in-depth [Custom Parser tutorial](https://github.com/oxylabs/custom-parser-instructions) to learn how to use it.

You can also request Markdown output by using `"markdown: true"` flag to get an easy-to-read result format for various workloads and AI tools.

With Oxylabs’ Google Play Scraper API, the data extraction process is
as easy as it gets. Feel free to contact our 24/7 support team via live
chat or [<u>email</u>](mailto:support@oxylabs.io) if you need
assistance.

Read More Google Scraping Related Repositories: [Google Sheets for Basic Web Scraping](https://github.com/oxylabs/web-scraping-google-sheets), [How To Scrape Google Jobs](https://github.com/oxylabs/how-to-scrape-google-jobs), [Google News Scrpaer](https://github.com/oxylabs/google-news-scraper), [How to Scrape Google Scholar](https://github.com/oxylabs/how-to-scrape-google-scholar), [How to Scrape Google Flights with Python](https://github.com/oxylabs/how-to-scrape-google-flights), [How To Scrape Google Images](https://github.com/oxylabs/how-to-scrape-google-images), [Scrape Google Search Results](https://github.com/oxylabs/scrape-google-python), [Scrape Google Trends](https://github.com/oxylabs/how-to-scrape-google-trends)

## Practical use cases

| Use case | What you collect |
| --- | --- |
| App Store Optimization (ASO) | Titles, descriptions and keyword placement across competing apps |
| Competitor tracking | A rival's rating, review count, version history and release cadence |
| Rating and review monitoring | Score changes after a release, and which categories they move in |
| Market research | The top apps per category and country, and how the ranking shifts |
| Pricing and monetization research | Paid app prices and in-app purchase tiers in a given market |
| App data for AI training | Structured app metadata collected at scale for datasets |

## Why choose Oxylabs?

- **Any country:** get localized Google Play rankings, prices and availability with proxies in 195 countries.
- **Built-in proxy management:** a 177M+ rotating proxy pool across 195 countries, so you don't manage IPs yourself.
- **Access handled for you:** CAPTCHA handling, JavaScript rendering and AI-driven fingerprinting are included.
- **Structured output on demand:** results as clean JSON, HTML or Markdown, instead of parsing raw pages yourself.
- **Pay for results, not attempts:** you are charged for successfully delivered results — see [pricing](https://oxylabs.io/products/web-api/scrape/pricing?utm_source=github&utm_medium=referral&utm_content=google-play-scraper&groupid=877).
- **Support around the clock:** 24/7 support, trusted by 15,000+ clients globally.

## FAQ

### Is it legal to scrape Google Play?

Scraping publicly available data is generally allowed, but the answer depends on your jurisdiction,
the data you collect and how you use it. Respect Google's terms, avoid personal data and get legal
advice for your specific project.

### What data can I get from the Google Play Store?

Public app data: title, developer, price, rating, review count, install count, version, category
and the app URL. The free tool in this repository returns the core fields; the Scraper API returns
the page's full structured output.

### Should I use the free scraper or the Scraper API?

Use the free tool for a single category or search term and small volumes. Use the API when you need
many countries, large volumes or dependable access without maintaining proxies.

### Can I scrape Google Play for a specific country?

Yes. Set `geo_location` in the API payload, and app prices, availability and rankings come back as
a user in that country sees them.

### Why does my scraper get blocked or return empty pages?

Google Play rate-limits repeated requests from one IP and renders parts of the page with
JavaScript. The API rotates IPs, renders the page and retries for you.

## Learn more

- [Oxylabs Web API documentation](https://developers.oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=google-play-scraper&groupid=877) — parameters, endpoints and request samples.
- [Web API pricing](https://oxylabs.io/products/web-api/scrape/pricing?utm_source=github&utm_medium=referral&utm_content=google-play-scraper&groupid=877)
- [All Oxylabs integrations](https://oxylabs.io/resources/integrations?utm_source=github&utm_medium=referral&utm_content=google-play-scraper&groupid=877)

Other Google scraping repositories: [Google News Scraper](https://github.com/oxylabs/google-news-scraper), [Scrape Google Search Results](https://github.com/oxylabs/scrape-google-python), [How To Scrape Google Jobs](https://github.com/oxylabs/how-to-scrape-google-jobs), [How to Scrape Google Trends](https://github.com/oxylabs/how-to-scrape-google-trends), [How to Scrape Google Scholar](https://github.com/oxylabs/how-to-scrape-google-scholar), [How To Scrape Google Images](https://github.com/oxylabs/how-to-scrape-google-images), [How to Scrape Google Flights](https://github.com/oxylabs/how-to-scrape-google-flights)

## Contacts

If you have questions or need support, reach out at [support@oxylabs.io](mailto:support@oxylabs.io), through live chat on the [Oxylabs Dashboard](https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=google-play-scraper&groupid=877), or join our [Discord community](https://discord.gg/Pds3gBmKMH). You can also watch on [YouTube](https://www.youtube.com/@oxylabs) and follow Oxylabs on [GitHub](https://github.com/oxylabs). For enterprise inquiries, contact your dedicated account manager.
