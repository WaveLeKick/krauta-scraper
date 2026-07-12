[Krauta Scraper](https://apify.com/studio-amba/krauta-scraper?fpr=data)

# K-Rauta Scraper

Extract product data, prices, stock status, and reviews from k-rauta.fi -- Finland's major hardware and building materials retailer. Covers paint, tools, building supplies, plumbing, electrical, garden equipment, and everything Finnish renovators need.

## What is K-Rauta Scraper?

K-Rauta is Finland's leading DIY and hardware retail chain, part of the Kesko Group -- one of the largest retail conglomerates in Northern Europe. K-Rauta stores serve both consumers and professional builders with a comprehensive range of building materials, tools, paints, plumbing, and electrical supplies. The brand has deep roots in Finnish construction culture, stocking everything from Tikkurila paints to structural timber and insulation.

This scraper extracts structured product data from their Finnish website. Here is how people use it:

- **Finnish building material pricing** -- K-Rauta is the benchmark retailer for construction costs in Finland. Track prices on insulation, timber, concrete, and roofing to understand Finnish building economics
- **Nordic cross-border comparison** -- Compare K-Rauta's Finnish prices (in EUR) against Swedish retailers (Byggmax in SEK, Jula in SEK) and German hardware stores (Hagebau, Bauhaus in EUR). Since Finland uses EUR, direct price comparison with French and German retailers is straightforward
- **Paint market intelligence** -- Finland has a strong domestic paint industry led by Tikkurila. Track retail pricing on paints, stains, and coatings at K-Rauta versus competitors
- **Professional builder sourcing** -- Extract bulk pricing data on construction staples: plywood, gypsum board, insulation, screws, and piping to optimize procurement across suppliers
- **Seasonal demand tracking** -- Monitor Finnish DIY seasonality: spring building materials boom, summer garden equipment, autumn heating season, and winter interior renovation

## What data does K-Rauta Scraper extract?

Each product includes these fields when available:

- 🏷️ **Product name** -- Full title in Finnish
- 🏢 **Brand** -- Manufacturer name
- 💰 **Price** -- Current price in EUR
- 🔖 **Original price** -- Pre-discount price for sale items
- 🆔 **Product ID** -- K-Rauta product identifier from URL
- 📦 **In stock** -- Availability (detects Finnish keywords: "varastossa", "saatavilla")
- ⭐ **Rating** -- Customer rating
- 💬 **Review count** -- Number of reviews
- 🖼️ **Image URL** -- Main product image
- 📝 **Description** -- Product description from meta tags
- 📂 **Category** -- Product category from breadcrumbs
- 🔗 **EAN** -- European Article Number (barcode)

## How to scrape K-Rauta

### Search by keyword

```
{
    "searchQuery": "maali",
    "maxResults": 100
}
```

Good Finnish search terms: `"maali"` (paint), `"porakone"` (drill), `"ruuvi"` (screw), `"eriste"` (insulation), `"laminaatti"` (laminate), `"hana"` (faucet), `"työvalo"` (work light), `"laatta"` (tile), `"tapetti"` (wallpaper).

### Scrape a category

```
{
    "categoryUrl": "https://www.k-rauta.fi/tuotteet/tyokalut",
    "maxResults": 500
}
```

### Input reference

| Field | Type | Description |
| --- | --- | --- |
| `categoryUrl` | String | K-rauta.fi category page URL |
| `searchQuery` | String | Finnish keyword (default: `"maali"`) |
| `maxResults` | Integer | Product limit (default: 100, max: 10,000) |
| `proxyConfiguration` | Object | Proxy settings (Apify proxy recommended) |

**Tip:** K-Rauta uses Finnish product URLs with the `/tuote/` (product) path pattern. The scraper first visits listing pages to collect product links, then visits each detail page for full data extraction. Use Finnish search terms for best results.

## Output

```
[
    {
        "name": "Tikkurila Harmony sisämaali 2,7L valkoinen",
        "brand": "Tikkurila",
        "price": 34.90,
        "currency": "EUR",
        "originalPrice": 42.90,
        "productId": "6408070012345",
        "inStock": true,
        "rating": 4.5,
        "reviewCount": 89,
        "imageUrl": "https://www.k-rauta.fi/media/products/tikkurila-harmony-2-7l.jpg",
        "description": "Hajuton ja paastoton sisämaali seinille ja katoille. Taysin himea. Soveltuu olohuoneisiin, makuuhuoneisiin ja lastenhuoneisiin.",
        "category": "Maalit ja tarvikkeet",
        "ean": "6408070012345",
        "url": "https://www.k-rauta.fi/tuote/tikkurila-harmony-sisamaali-2-7l-valkoinen/6408070012345",
        "scrapedAt": "2026-04-03T13:00:00.000Z"
    },
    {
        "name": "Makita poravasara HR2470 780W SDS-Plus",
        "brand": "Makita",
        "price": 189.00,
        "currency": "EUR",
        "inStock": true,
        "rating": 4.7,
        "reviewCount": 56,
        "imageUrl": "https://www.k-rauta.fi/media/products/makita-hr2470.jpg",
        "description": "Tehokas poravasara ammattilaiskayttoon. 780W moottori, 2,4 J iskuenergia. SDS-Plus istukka. Nopea poranterän vaihto.",
        "category": "Sähkötyökalut",
        "url": "https://www.k-rauta.fi/tuote/makita-poravasara-hr2470-780w/4567890",
        "scrapedAt": "2026-04-03T13:00:14.000Z"
    },
    {
        "name": "Paroc eXtra vuorivilla 100mm 565x1170",
        "brand": "Paroc",
        "price": 24.90,
        "currency": "EUR",
        "inStock": true,
        "imageUrl": "https://www.k-rauta.fi/media/products/paroc-extra-100mm.jpg",
        "description": "Yleiseriste seiniin, lattiaan ja ylapohjaaan. Lambda 0,036 W/mK. Paketti 8,59 m2. A1-paloluokitus.",
        "category": "Eristeet",
        "ean": "6418091452345",
        "url": "https://www.k-rauta.fi/tuote/paroc-extra-vuorivilla-100mm/6418091452345",
        "scrapedAt": "2026-04-03T13:00:28.000Z"
    }
]
```

Export in **JSON**, **CSV**, **Excel**, **XML**, or **RSS**.

## How much does it cost?

K-Rauta Scraper uses CheerioCrawler (HTTP-only, no browser).

| Scenario | Products | Estimated cost |
| --- | --- | --- |
| Quick search | 50 | ~$0.03 |
| Category scan | 200 | ~$0.10 |
| Multi-category export | 1,000 | ~$0.50 |
| Large catalog crawl | 5,000 | ~$2.50 |

The Apify free tier covers regular monitoring runs. Each product detail page is visited individually, so costs scale linearly with volume.

## Can I integrate?

Connect K-Rauta data to your workflow:

- **Webhooks** -- Trigger actions on scrape completion
- **Google Sheets** -- Auto-export Finnish product data to spreadsheets
- **Slack / Microsoft Teams** -- Price alerts and stock change notifications
- **Zapier / Make** -- Connect to 5,000+ apps
- **Amazon S3 / Google Cloud** -- Cloud storage for data pipelines
- **PostgreSQL / MySQL** -- Direct database ingestion
- **API** -- Full programmatic access

## Can I use it as an API?

### Python

```
from apify_client import ApifyClient

client = ApifyClient("YOUR_API_TOKEN")

run = client.actor("studio-amba/krauta-scraper").call(run_input={
    "searchQuery": "porakone",
    "maxResults": 100,
})

for item in client.dataset(run["defaultDatasetId"]).iterate_items():
    print(f"{item['name']} - EUR {item['price']}")
```

### JavaScript

```
import { ApifyClient } from "apify-client";

const client = new ApifyClient({ token: "YOUR_API_TOKEN" });

const run = await client.actor("studio-amba/krauta-scraper").call({
    searchQuery: "porakone",
    maxResults: 100,
});

const { items } = await client.dataset(run.defaultDatasetId).listItems();
items.forEach(item => console.log(`${item.name} - EUR ${item.price}`));
```

## FAQ

**Why is K-Rauta valuable for European price comparison?**
K-Rauta prices are in EUR, making direct comparison with French (Leroy Merlin, Brico Depot) and German (OBI, Hornbach) retailers straightforward -- no currency conversion needed. Since Finland is a smaller market, products can be priced differently than in larger EUR-zone countries.

**What makes K-Rauta different from Byggmax or Jula?**
K-Rauta is a full-service Finnish hardware store comparable to OBI or Leroy Merlin. Byggmax is a Swedish budget building materials chain (limited service, lower prices). Jula focuses on tools and outdoor gear. K-Rauta's catalog is broader and includes professional building materials, bathroom fixtures, and kitchen fittings that the others do not carry.

**Does the scraper understand Finnish stock status?**
Yes. It detects Finnish availability keywords: "varastossa" (in stock), "saatavilla" (available), and "myymälässä" (in store). These are mapped to a boolean `inStock` field.

**Can I track Tikkurila paint prices?**
Absolutely. Tikkurila is Finland's leading paint brand and K-Rauta is their primary retail channel. Search for `"tikkurila"` or specific product lines like `"harmony"` or `"joker"` to track the Finnish paint market.

**Are there EAN barcodes for cross-retailer matching?**
Yes, when available on the product page. EANs are extracted from schema.org microdata (`gtin13` or `ean` properties). Use these to match identical products across K-Rauta, Clas Ohlson (Finland market), and other European retailers.

**How does pagination work?**
The scraper follows `rel="next"` links and Finnish-language "Seuraava" (next) buttons. It collects all product links from listing pages before visiting individual detail pages.

## Limitations

- All data is in Finnish from k-rauta.fi
- Each product detail page is visited individually, so larger scrapes take proportionally more time
- Stock detection is based on keyword matching in Finnish -- some products may not have clear availability indicators
- Product description is extracted from meta tags and may be shorter than the full page description
- Pagination relies on standard next-page link patterns; some category structures may not paginate as expected
- The scraper does not capture store-specific stock levels or local pricing

## Other DIY & hardware scrapers

Build Nordic and European hardware market intelligence by combining these scrapers:

- [Gamma Scraper](https://apify.com/studio-amba/gamma-scraper) -- Netherlands
- [Leroy Merlin Scraper](https://apify.com/studio-amba/leroymerlin-scraper) -- France
- [Brico Scraper](https://apify.com/studio-amba/brico-scraper) -- Belgium
- [Praxis Scraper](https://apify.com/studio-amba/praxis-scraper) -- Netherlands
- [OBI Scraper](https://apify.com/studio-amba/obi-scraper) -- Germany
- [Hornbach Scraper](https://apify.com/studio-amba/hornbach-scraper) -- Germany/Europe
- [Bauhaus Scraper](https://apify.com/studio-amba/bauhaus-scraper) -- Germany/Europe
- [Castorama Scraper](https://apify.com/studio-amba/castorama-scraper) -- France/Poland
- [Hubo Scraper](https://apify.com/studio-amba/hubo-scraper) -- Belgium/Netherlands
- [Toom Scraper](https://apify.com/studio-amba/toom-scraper) -- Germany
- [Hagebau Scraper](https://apify.com/studio-amba/hagebau-scraper) -- Germany
- [Globus Baumarkt Scraper](https://apify.com/studio-amba/globus-baumarkt-scraper) -- Germany
- [Bricorama Scraper](https://apify.com/studio-amba/bricorama-scraper) -- France
- [Brico Depot Scraper](https://apify.com/studio-amba/bricodepot-scraper) -- France
- [Byggmax Scraper](https://apify.com/studio-amba/byggmax-scraper) -- Sweden
- [Bricomarche Scraper](https://apify.com/studio-amba/bricomarche-scraper) -- France
- [Clas Ohlson Scraper](https://apify.com/studio-amba/clasohlson-scraper) -- Scandinavia
- [Jula Scraper](https://apify.com/studio-amba/jula-scraper) -- Sweden

## Your feedback

We maintain this scraper actively. If you find issues, want new fields, or have suggestions for improving Finnish DIY data extraction, reach out through the actor's Apify Store page or the community forum.