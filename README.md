[Cromur Category Scraper](https://apify.com/getdataforme/cromur-category-scraper?fpr=data)

The Cromur Category Scraper is a powerful tool designed to extract detailed product information from Cromur's website. It allows users to efficiently gather data on various products, including their titles, URLs, versions, prices, and categories. This actor is ideal for businesses and researchers looking to analyze market trends and product offerings.

## Features

- **Efficient Data Extraction**: Quickly scrape product details from Cromur's website using a simple search query.
- **Customizable Output**: Limit the number of items to scrape, ensuring you get only the data you need.
- **High-Quality Data**: Extracts comprehensive product information, including images and pricing in both Euro and Ethereum.
- **User-Friendly Interface**: Easy to configure and run without requiring extensive technical knowledge.
- **Reliable Performance**: Built on Apify's robust infrastructure, ensuring consistent and reliable data scraping.
- **Versatile Applications**: Suitable for various use cases, from market research to academic studies.

## Input Parameters

| Parameter | Type | Required | Description | Example |
| --- | --- | --- | --- | --- |
| searchQuery | string | Yes | Search query to use for scraping products. | "woocommerce" |
| maxItems | integer | No | Maximum number of items to scrape. | 100 |

## Example Usage

### Example Input

```
{
  "searchQuery": "woocommerce",
  "maxItems": 50
}
```

### Example Output

```
[
  {
    "title": "Popup Builder",
    "url": "https://cromur.com/popup-builder/",
    "version": "4.4.1",
    "price": "€4.99",
    "ethereumPrice": "4.3426",
    "categories": [
      "PopupBuilder",
      "wordpress plugins"
    ],
    "image": "https://cromur.com/wp-content/uploads/2024/05/Popup-Builder-600x360.jpg"
  }
]
```

## Use Cases

- **Market Research and Analysis**: Gather data on product offerings and trends.
- **Competitive Intelligence**: Monitor competitor products and pricing strategies.
- **Price Monitoring**: Track price changes over time for strategic pricing decisions.
- **Content Aggregation**: Compile product information for content creation.
- **Academic Research**: Analyze market data for research projects.
- **Business Automation**: Automate data collection for business intelligence.

## Installation and Usage

1. Search for "Cromur Category Scraper" in the Apify Store.
2. Click "Try for free" or "Run".
3. Configure input parameters.
4. Click "Start" to begin extraction.
5. Monitor progress in the log.
6. Export results in your preferred format (JSON, CSV, Excel).

## Output Format

The output is a JSON array where each object contains:

- **title**: The product's name.
- **url**: Direct link to the product page.
- **version**: Current version of the product.
- **price**: Price in Euros.
- **ethereumPrice**: Price in Ethereum.
- **categories**: Categories associated with the product.
- **image**: URL of the product image.

## Support

For custom/simplified outputs or bug reports, please contact:

- Email: [support@getdataforme.com](mailto:support@getdataforme.com)
- Subject line: "custom support"
- Contact form: [https://getdataforme.com/contact/](https://getdataforme.com/contact/)

We're here to help you get the most out of this Actor!