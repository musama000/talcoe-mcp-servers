# LCSC Electronic Components MCP server

Ask: "Find in stock ESP32-S3 modules at LCSC and compare the price at 100 units."

One of the rows that comes back, with the price breaks and specs cut short here:

```json
{
  "partNumber": "C3013946",
  "mpn": "ESP32-S3-WROOM-1U-N16R8",
  "manufacturer": "ESPRESSIF",
  "category": "IoT/Communication Modules",
  "subcategory": "WiFi Modules",
  "stock": 12867,
  "inStock": true,
  "unitPriceUsd": 5.8857,
  "priceBreaks": [
    { "minQty": 1, "unitPriceUsd": 5.8857 },
    { "minQty": 100, "unitPriceUsd": 4.3396 },
    { "minQty": 1300, "unitPriceUsd": 4.097 }
  ],
  "package": "SMD,19.2x18mm",
  "datasheetUrl": "https://datasheet.lcsc.com/datasheet/pdf/24a44651a4767a6582addcdaa9cab2ca.pdf?productCode=C3013946",
  "url": "https://www.lcsc.com/product-detail/C3013946.html"
}
```

## URL

```
https://mcp.apify.com/?tools=talcoe/lcsc-electronics
```

Send your Apify API token as `Authorization: Bearer <token>`. Setup for Claude Code, Cursor and VS Code is in the [main README](../../README.md#connect).

## Tools

| Tool | Returns | Price |
|---|---|---|
| `talcoe--lcsc-electronics` | Electronic components from LCSC by keyword, manufacturer part number, LCSC part number, category or maker, with live stock, price breaks, specs and datasheet link. Exact match mode prices a bill of materials part by part, and a filter keeps only the parts in stock. | $0.005 per part |

Apify's MCP server adds four helper tools that read run status and results. Each run also carries a small start charge.

## Prompts to try

- "Find in stock ESP32-S3 modules at LCSC and compare the price at 100 units."
- "Check these part numbers at LCSC: STM32F103C8T6, C8734 and ESP32-S3-WROOM-1U-N16R8. Which are in stock, and what does each cost at 1,000 units?"
- "List 10k chip resistors from YAGEO that LCSC has in stock, with the price breaks."

## Source actor

- [LCSC Scraper: Electronic Component Prices, Stock & BOM Check](https://apify.com/talcoe/lcsc-electronics)
