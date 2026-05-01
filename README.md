# India PIN Codes — Complete Dataset

A complete, freely downloadable dataset of all Indian PIN codes and post offices, sourced from the Department of Posts, Government of India.

**165,000+ post office records · 30,000+ unique PIN codes · GPS coordinates included**

## Download

| File | Format | Size | Records |
|------|--------|------|---------|
| [pincode.csv](pincode.csv) | CSV | ~21 MB | 165,628 rows |

## Columns

| Column | Description | Example |
|--------|-------------|---------|
| `circlename` | Postal circle (region grouping) | `Maharashtra` |
| `regionname` | Postal region within the circle | `Mumbai` |
| `divisionname` | Postal division | `Mumbai City` |
| `officename` | Name of the post office | `Colaba` |
| `pincode` | 6-digit PIN code | `400005` |
| `officetype` | HO (Head Office), SO (Sub Office), BO (Branch Office) | `SO` |
| `delivery` | Whether this office handles delivery (`Delivery` / `Non-Delivery`) | `Delivery` |
| `district` | District name | `Mumbai` |
| `statename` | State or Union Territory | `Maharashtra` |
| `latitude` | GPS latitude of the post office | `18.9067` |
| `longitude` | GPS longitude of the post office | `72.8147` |

## Usage

```python
import pandas as pd

df = pd.read_csv("pincode.csv")

# Look up all post offices for a PIN code
df[df["pincode"] == "400001"]

# Find all post offices in a district
df[df["district"] == "Mumbai"]

# Filter to delivery post offices only
delivery = df[df["delivery"] == "Delivery"]

# Get unique PIN codes
unique_pincodes = df["pincode"].unique()  # ~30,000
```

```js
// Node.js
const { parse } = require("csv-parse/sync");
const fs = require("fs");

const records = parse(fs.readFileSync("pincode.csv"), { columns: true });
const postOffices = records.filter(r => r.pincode === "110001");
```

## Coverage

- All 28 States and 8 Union Territories
- ~30,000 unique 6-digit PIN codes
- 155,000+ post offices (HO + SO + BO)
- GPS coordinates (latitude/longitude) per post office

## Data Source

Data sourced from the **Department of Posts, Government of India** (India Post).  
Maintained and served with a searchable UI at **[indianpincode.com](https://indianpincode.com)** — includes GPS-based nearby search, post office detail pages, and an embeddable widget.

## License

The underlying postal data is published by the Government of India and is in the public domain. This compiled and cleaned dataset is released under [CC0 1.0 Universal](LICENSE) (public domain dedication) — use it freely in any project, commercial or otherwise, with no attribution required.

## Related

- [Live searchable directory](https://indianpincode.com) — search by pincode, area, or post office name
- [Browse by state](https://indianpincode.com/pincodes) — all 36 states and UTs
- [What each digit in a PIN code means](https://indianpincode.com/blog/what-each-digit-in-pin-code-means)
- [HO vs SO vs BO post offices explained](https://indianpincode.com/blog/ho-so-bo-post-office-difference)

## Issues & Updates

Found an error or want an updated export? [Open an issue](../../issues) or visit [indianpincode.com](https://indianpincode.com).
