# Nitro V 16S Upgrade Price Watch

Daily US prices (USD) for upgrades and GPUs for an Acer Nitro V 16S (ANV16S-71), in four categories, plus high-memory MacBooks for comparison:

| Category | What's tracked |
|---|---|
| `ram` | Single 64GB DDR5 SO-DIMM modules, non-ECC, 5600 MT/s or faster |
| `nvidia_gpu` | Desktop RTX 5090, 4090, 3090 Ti and 3090, new and used/refurbished |
| `amd_gpu` | Desktop RX 9070 XT, 9070, 7900 XTX and 7900 XT (plus any newer Radeon above the 9070 XT), new and used/refurbished |
| `egpu` | Thunderbolt/USB4 eGPU enclosures and complete external GPUs |
| `macbook` | MacBook Pro and MacBook Air configurations with 48GB, 64GB, 96GB or 128GB of memory, new and used/refurbished |

Stores: Amazon, eBay, Newegg, Best Buy, Walmart, B&H Photo and Micro Center.

SSDs (4TB NVMe) were tracked until 2026-11-29. Their rows stay in `prices.csv` as history but are no longer checked or shown below.

**DEAL flags (🔥):**
- In any category, a price at least 10% below the previous logged price for the same item, store and condition.
- In any category, a price strictly below every earlier price for that item and condition, once there are at least 7 days of history.

## How it works

- A daily routine adds prices to [`prices.csv`](prices.csv) (`date,category,item,spec,store,condition,price_usd,basis,source_date,url`) and writes notes to [`claude.md`](claude.md).
- [`scripts/build_readme.py`](scripts/build_readme.py) rebuilds the dashboard below. GPUs are grouped by model.
- The [Update README dashboard](.github/workflows/update-readme.yml) Action runs the script whenever `prices.csv` or the script changes on `main`. To run it yourself:

```bash
python3 scripts/build_readme.py
```

Only the text between the `PRICES:START` and `PRICES:END` markers is regenerated. Everything above them can be edited by hand.

### GPU price tracker

[`scripts/track_gpus.py`](scripts/track_gpus.py) checks the RTX 5090, 4090, 3090 Ti and 3090 and the RX 9070 XT, 9070, 7900 XTX and 7900 XT on [videocardprices.com](https://videocardprices.com/). It also picks up any newer Radeon card numbered 9080 or higher. It logs in-stock Amazon, Newegg and eBay (used) prices of any age, with the date the source gives. The [Track GPU prices](.github/workflows/track-gpus.yml) Action runs it every day and rebuilds the dashboard.

```bash
python3 scripts/track_gpus.py            # dry run: show what would be logged
python3 scripts/track_gpus.py --write    # append new rows to prices.csv
```

videocardprices.com doesn't cover the RTX 4090, 3090 Ti, 3090 or RX 7900 XT, so the tracker reads those from [gpudeals.net](https://gpudeals.net/) instead. That site shows one Amazon and one eBay price per model, in whole dollars, with no board name or condition; the tracker logs the Amazon price as new and the eBay price as used under the bare model name. Log any other price by hand with [`scripts/add_price.py`](scripts/add_price.py). It applies the same rules:

```bash
python3 scripts/add_price.py nvidia_gpu "RTX 4090 (MSI Gaming X Trio)" "24GB GDDR6X" eBay used 1899.00 "https://www.ebay.com/itm/..."
```

### RAM price tracker

[`scripts/track_ram.py`](scripts/track_ram.py) checks single 64GB DDR5 SO-DIMM modules (1x64GB, 5600 MT/s) on their Amazon product pages: the Crucial CT64G56C46S5 and the G.Skill F5-5600S4645A64GX1-RS. It logs the in-stock price and marks the store as a third-party seller when Amazon isn't the seller. Add a module's Amazon ASIN and part number to `MODULES` in the script to track it.

```bash
python3 scripts/track_ram.py            # dry run: show what would be logged
python3 scripts/track_ram.py --write    # append new rows to prices.csv
```

Run the tests with `python3 -m unittest discover tests`.

## Dashboard

<!-- PRICES:START -->
**Last check:** 2027-01-02 &nbsp;·&nbsp; **Prices logged:** 2832 &nbsp;·&nbsp; **Items tracked with prices:** 119 across 5 categories

> 🔥 **DEAL:** RX 9070 XT (ASUS PRIME) $999.00 at eBay (all-time low); MacBook Pro 16 M1 Max 64GB $1,544.40 at Amazon (third-party seller) (≥10% drop); MacBook Pro 14 M3 Max 64GB $2,329.99 at eBay (all-time low); MacBook Pro 16 M5 Max 128GB $6,999.00 at Amazon (third-party seller) (≥10% drop)

| Category | Latest-check rows | Cheapest new on latest check |
|---|--:|---|
| RAM | 4 | Crucial CT64G56C46S5 — $729.00 (eBay) |
| NVIDIA GPUs | 3 | RTX 5090 (GIGABYTE Gaming OC) — $7,099.99 (Newegg) |
| AMD GPUs | 8 | RX 9070 (ASRock Challenger OC) — $999.90 (Amazon) |
| eGPUs | 0 | — |
| MacBooks | 40 | MacBook Pro 16 M4 Max 48GB — $3,099.95 (Amazon (third-party seller)) |

### RAM

> **Cheapest new 64GB DDR5 SO-DIMM on 2027-01-02:** Crucial CT64G56C46S5 (1x64GB DDR5-5600 CL46) at **$729.00** (eBay) — [source](https://www.ebay.com/itm/377783318601)

#### Cheapest new 64GB DDR5 SO-DIMM price over time

```mermaid
xychart-beta
    title "Lowest new 64GB DDR5 SO-DIMM price per day (USD)"
    x-axis ["11-15", "11-16", "11-17", "11-18", "11-19", "11-20", "11-21", "11-22", "11-23", "11-24", "11-25", "11-26", "11-27", "11-28", "11-29", "11-30", "12-01", "12-02", "12-03", "12-04", "12-05", "12-06", "12-07", "12-08", "12-09", "12-10", "12-11", "12-12", "12-13", "12-14", "12-15", "12-16", "12-17", "12-18", "12-19", "12-20", "12-21", "12-22", "12-23", "12-24", "12-25", "12-26", "12-27", "12-28", "12-29", "12-30", "12-31", "01-01", "01-02"]
    y-axis "USD" 590 --> 1480
    line [1199.89, 1199.89, 1199.89, 1000.00, 1149.99, 1149.99, 1149.99, 1149.99, 1149.99, 1149.99, 1149.99, 1149.99, 1149.99, 1149.99, 1149.99, 1149.99, 1149.99, 1149.99, 1149.99, 1149.99, 1149.99, 1149.99, 1149.99, 1149.99, 1149.99, 1149.99, 1149.99, 1149.99, 1149.99, 1149.99, 1149.99, 1149.99, 1149.99, 1149.99, 698.99, 799.00, 799.00, 799.00, 799.00, 1149.99, 1149.99, 1149.99, 1149.99, 1149.99, 1374.99, 1374.99, 1374.99, 729.00, 729.00]
```

#### Latest price by item (new, cheapest store)

```mermaid
xychart-beta
    title "Most recent logged price (USD)"
    x-axis ["Crucial CT64G56C46S5", "G.Skill F5-5600S4645A64GX1-RS"]
    y-axis "USD" 510 --> 2380
    bar [729.00, 2159.99]
```

#### Latest prices

| Item | Spec | Store | Condition | Price | Change | As of | Basis | Link |
|---|---|---|---|--:|--:|---|---|---|
| Crucial CT64G56C46S5 | 1x64GB DDR5-5600 CL46 | eBay | new | **$729.00** | — | 2027-01-02 | direct | [link](https://www.ebay.com/itm/377783318601) |
| Crucial CT64G56C46S5 | 1x64GB DDR5-5600 CL46 | eBay | used | **$1,199.00** | — | 2027-01-02 | direct | [link](https://www.ebay.com/itm/257925962919) |
| Crucial CT64G56C46S5 | 1x64GB DDR5-5600 CL46 | Amazon (third-party seller) | new | **$1,505.88** | — | 2027-01-02 | direct | [link](https://www.amazon.com/dp/B0DSQWZ5G2) |
| G.Skill F5-5600S4645A64GX1-RS | 1x64GB DDR5-5600 CL46 | Amazon (third-party seller) | new | **$2,159.99** | — | 2027-01-02 | direct | [link](https://www.amazon.com/dp/B0G7RLK95V) |

<details>
<summary><b>RAM: price history</b></summary>

##### Crucial CT64G56C46S5 — Amazon (third-party seller) (new)
Low $1,199.37 · High $1,599.77 · 48 entries

| Date | Price | Basis |
|---|--:|---|
| 2027-01-02 | [$1,505.88](https://www.amazon.com/dp/B0DSQWZ5G2) | direct |
| 2027-01-01 | [$1,505.88](https://www.amazon.com/dp/B0DSQWZ5G2) | direct |
| 2026-12-31 | [$1,505.88](https://www.amazon.com/dp/B0DSQWZ5G2) | direct |
| 2026-12-30 | [$1,505.88](https://www.amazon.com/dp/B0DSQWZ5G2) | direct |
| 2026-12-29 | [$1,505.88](https://www.amazon.com/dp/B0DSQWZ5G2) | direct |
| 2026-12-28 | [$1,505.88](https://www.amazon.com/dp/B0DSQWZ5G2) | direct |
| 2026-12-27 | [$1,505.88](https://www.amazon.com/dp/B0DSQWZ5G2) | direct |
| 2026-12-26 | [$1,505.88](https://www.amazon.com/dp/B0DSQWZ5G2) | direct |
| 2026-12-25 | [$1,505.88](https://www.amazon.com/dp/B0DSQWZ5G2) | direct |
| 2026-12-24 | [$1,505.88](https://www.amazon.com/dp/B0DSQWZ5G2) | direct |
| 2026-12-23 | [$1,499.99](https://www.amazon.com/dp/B0DSQWZ5G2) | direct |
| 2026-12-22 | [$1,599.77](https://www.amazon.com/dp/B0DSQWZ5G2) | direct |
| 2026-12-21 | [$1,599.77](https://www.amazon.com/dp/B0DSQWZ5G2) | direct |
| 2026-12-20 | [$1,499.77](https://www.amazon.com/dp/B0DSQWZ5G2) | direct |
| 2026-12-19 | [$1,399.16](https://www.amazon.com/dp/B0DSQWZ5G2) | direct |
| 2026-12-18 | [$1,399.16](https://www.amazon.com/dp/B0DSQWZ5G2) | direct |
| 2026-12-17 | [$1,399.17](https://www.amazon.com/dp/B0DSQWZ5G2) | direct |
| 2026-12-16 | [$1,399.17](https://www.amazon.com/dp/B0DSQWZ5G2) | direct |
| 2026-12-15 | [$1,399.17](https://www.amazon.com/dp/B0DSQWZ5G2) | direct |
| 2026-12-14 | [$1,399.17](https://www.amazon.com/dp/B0DSQWZ5G2) | direct |
| 2026-12-13 | [$1,399.17](https://www.amazon.com/dp/B0DSQWZ5G2) | direct |
| 2026-12-12 | [$1,399.17](https://www.amazon.com/dp/B0DSQWZ5G2) | direct |
| 2026-12-11 | [$1,399.27](https://www.amazon.com/dp/B0DSQWZ5G2) | direct |
| 2026-12-10 | [$1,399.27](https://www.amazon.com/dp/B0DSQWZ5G2) | direct |
| 2026-12-09 | [$1,399.37](https://www.amazon.com/dp/B0DSQWZ5G2) | direct |
| 2026-12-08 | [$1,199.89](https://www.amazon.com/dp/B0DSQWZ5G2) | direct |
| 2026-12-07 | [$1,199.89](https://www.amazon.com/dp/B0DSQWZ5G2) | direct |
| 2026-12-05 | [$1,239.66](https://www.amazon.com/dp/B0DSQWZ5G2) | direct |
| 2026-12-04 | [$1,199.37](https://www.amazon.com/dp/B0DSQWZ5G2) | direct |
| 2026-12-03 | [$1,199.37](https://www.amazon.com/dp/B0DSQWZ5G2) | direct |

##### Crucial CT64G56C46S5 — eBay (new)
Low $698.99 · High $1,374.99 · 46 entries

| Date | Price | Basis |
|---|--:|---|
| 2027-01-02 | [$729.00](https://www.ebay.com/itm/377783318601) | direct |
| 2027-01-01 | [$729.00](https://www.ebay.com/itm/377783318601) | direct |
| 2026-12-31 | [$1,374.99](https://www.ebay.com/itm/327101326046) | direct |
| 2026-12-30 | [$1,374.99](https://www.ebay.com/itm/327101326046) | direct |
| 2026-12-29 | [$1,374.99](https://www.ebay.com/itm/327101326046) | direct |
| 2026-12-28 | [$1,149.99](https://www.ebay.com/itm/327101326046) | direct |
| 2026-12-27 | [$1,149.99](https://www.ebay.com/itm/327101326046) | direct |
| 2026-12-26 | [$1,149.99](https://www.ebay.com/itm/327101326046) | direct |
| 2026-12-25 | [$1,149.99](https://www.ebay.com/itm/327101326046) | direct |
| 2026-12-24 | [$1,149.99](https://www.ebay.com/itm/327101326046) | direct |
| 2026-12-23 | [$799.00](https://www.ebay.com/itm/366892121367) | direct |
| 2026-12-22 | [$799.00](https://www.ebay.com/itm/366892121367) | direct |
| 2026-12-21 | [$799.00](https://www.ebay.com/itm/366892121367) | direct |
| 2026-12-20 | [$799.00](https://www.ebay.com/itm/366892121367) | direct |
| 2026-12-19 | [$698.99](https://www.ebay.com/itm/407441841672) | direct |
| 2026-12-18 | [$1,149.99](https://www.ebay.com/itm/327101326046) | direct |
| 2026-12-17 | [$1,149.99](https://www.ebay.com/itm/327101326046) | direct |
| 2026-12-16 | [$1,149.99](https://www.ebay.com/itm/327101326046) | direct |
| 2026-12-15 | [$1,149.99](https://www.ebay.com/itm/327101326046) | direct |
| 2026-12-14 | [$1,149.99](https://www.ebay.com/itm/327101326046) | direct |
| 2026-12-13 | [$1,149.99](https://www.ebay.com/itm/327101326046) | direct |
| 2026-12-12 | [$1,149.99](https://www.ebay.com/itm/327101326046) | direct |
| 2026-12-11 | [$1,149.99](https://www.ebay.com/itm/327101326046) | direct |
| 2026-12-10 | [$1,149.99](https://www.ebay.com/itm/327101326046) | direct |
| 2026-12-09 | [$1,149.99](https://www.ebay.com/itm/327101326046) | direct |
| 2026-12-08 | [$1,149.99](https://www.ebay.com/itm/327101326046) | direct |
| 2026-12-07 | [$1,149.99](https://www.ebay.com/itm/327101326046) | direct |
| 2026-12-06 | [$1,149.99](https://www.ebay.com/itm/327101326046) | direct |
| 2026-12-05 | [$1,149.99](https://www.ebay.com/itm/327101326046) | direct |
| 2026-12-04 | [$1,149.99](https://www.ebay.com/itm/327101326046) | direct |

##### Crucial CT64G56C46S5 — eBay (used)
Low $799.99 · High $1,649.99 · 27 entries

| Date | Price | Basis |
|---|--:|---|
| 2027-01-02 | [$1,199.00](https://www.ebay.com/itm/257925962919) | direct |
| 2027-01-01 | [$1,199.00](https://www.ebay.com/itm/257925962919) | direct |
| 2026-12-31 | [$1,300.00](https://www.ebay.com/itm/257925962919) | direct |
| 2026-12-21 | [$949.99](https://www.ebay.com/itm/801064841433) | direct |
| 2026-12-18 | [$1,149.99](https://www.ebay.com/itm/227312572866) | direct |
| 2026-12-17 | [$1,149.99](https://www.ebay.com/itm/227312572866) | direct |
| 2026-12-15 | [$1,149.99](https://www.ebay.com/itm/227312572866) | direct |
| 2026-12-14 | [$1,149.99](https://www.ebay.com/itm/227312572866) | direct |
| 2026-12-13 | [$1,149.99](https://www.ebay.com/itm/227312572866) | direct |
| 2026-12-12 | [$1,149.99](https://www.ebay.com/itm/227312572866) | direct |
| 2026-12-10 | [$1,149.99](https://www.ebay.com/itm/227312572866) | direct |
| 2026-12-07 | [$1,149.99](https://www.ebay.com/itm/227312572866) | direct |
| 2026-12-06 | [$1,149.99](https://www.ebay.com/itm/227312572866) | direct |
| 2026-12-05 | [$1,149.99](https://www.ebay.com/itm/227312572866) | direct |
| 2026-12-04 | [$1,149.99](https://www.ebay.com/itm/227312572866) | direct |
| 2026-12-02 | [$799.99](https://www.ebay.com/itm/128098569767) | direct |
| 2026-12-01 | [$950.00](https://www.ebay.com/itm/128216515517) | direct |
| 2026-11-30 | [$949.99](https://www.ebay.com/itm/128216515517) | direct |
| 2026-11-29 | [$949.99](https://www.ebay.com/itm/128216515517) | direct |
| 2026-11-28 | [$949.99](https://www.ebay.com/itm/128216515517) | direct |
| 2026-11-27 | [$949.99](https://www.ebay.com/itm/128216515517) | direct |
| 2026-11-26 | [$1,649.99](https://www.ebay.com/itm/128216515517) | direct |
| 2026-11-25 | [$999.99](https://www.ebay.com/itm/336908140792) | direct |
| 2026-11-24 | [$999.99](https://www.ebay.com/itm/336908140792) | direct |
| 2026-11-23 | [$1,099.99](https://www.ebay.com/itm/336908140792) | direct |
| 2026-11-22 | [$1,099.99](https://www.ebay.com/itm/336908140792) | direct |
| 2026-11-21 | [$1,099.99](https://www.ebay.com/itm/336908140792) | direct |

##### G.Skill F5-5600S4645A64GX1-RS — Amazon (third-party seller) (new)
Low $1,999.99 · High $2,159.99 · 49 entries

| Date | Price | Basis |
|---|--:|---|
| 2027-01-02 | [$2,159.99](https://www.amazon.com/dp/B0G7RLK95V) | direct |
| 2027-01-01 | [$2,159.99](https://www.amazon.com/dp/B0G7RLK95V) | direct |
| 2026-12-31 | [$2,159.99](https://www.amazon.com/dp/B0G7RLK95V) | direct |
| 2026-12-30 | [$2,159.99](https://www.amazon.com/dp/B0G7RLK95V) | direct |
| 2026-12-29 | [$2,159.99](https://www.amazon.com/dp/B0G7RLK95V) | direct |
| 2026-12-28 | [$2,159.99](https://www.amazon.com/dp/B0G7RLK95V) | direct |
| 2026-12-27 | [$2,159.99](https://www.amazon.com/dp/B0G7RLK95V) | direct |
| 2026-12-26 | [$2,159.99](https://www.amazon.com/dp/B0G7RLK95V) | direct |
| 2026-12-25 | [$2,159.99](https://www.amazon.com/dp/B0G7RLK95V) | direct |
| 2026-12-24 | [$2,159.99](https://www.amazon.com/dp/B0G7RLK95V) | direct |
| 2026-12-23 | [$2,159.99](https://www.amazon.com/dp/B0G7RLK95V) | direct |
| 2026-12-22 | [$2,159.99](https://www.amazon.com/dp/B0G7RLK95V) | direct |
| 2026-12-21 | [$2,159.99](https://www.amazon.com/dp/B0G7RLK95V) | direct |
| 2026-12-20 | [$2,159.99](https://www.amazon.com/dp/B0G7RLK95V) | direct |
| 2026-12-19 | [$2,159.99](https://www.amazon.com/dp/B0G7RLK95V) | direct |
| 2026-12-18 | [$2,159.99](https://www.amazon.com/dp/B0G7RLK95V) | direct |
| 2026-12-17 | [$2,159.99](https://www.amazon.com/dp/B0G7RLK95V) | direct |
| 2026-12-16 | [$2,159.99](https://www.amazon.com/dp/B0G7RLK95V) | direct |
| 2026-12-15 | [$1,999.99](https://www.amazon.com/dp/B0G7RLK95V) | direct |
| 2026-12-14 | [$1,999.99](https://www.amazon.com/dp/B0G7RLK95V) | direct |
| 2026-12-13 | [$1,999.99](https://www.amazon.com/dp/B0G7RLK95V) | direct |
| 2026-12-12 | [$1,999.99](https://www.amazon.com/dp/B0G7RLK95V) | direct |
| 2026-12-11 | [$1,999.99](https://www.amazon.com/dp/B0G7RLK95V) | direct |
| 2026-12-10 | [$1,999.99](https://www.amazon.com/dp/B0G7RLK95V) | direct |
| 2026-12-09 | [$1,999.99](https://www.amazon.com/dp/B0G7RLK95V) | direct |
| 2026-12-08 | [$1,999.99](https://www.amazon.com/dp/B0G7RLK95V) | direct |
| 2026-12-07 | [$1,999.99](https://www.amazon.com/dp/B0G7RLK95V) | direct |
| 2026-12-06 | [$1,999.99](https://www.amazon.com/dp/B0G7RLK95V) | direct |
| 2026-12-05 | [$1,999.99](https://www.amazon.com/dp/B0G7RLK95V) | direct |
| 2026-12-04 | [$1,999.99](https://www.amazon.com/dp/B0G7RLK95V) | direct |

</details>

### NVIDIA GPUs

> **Cheapest new NVIDIA GPU on 2027-01-02:** RTX 5090 (GIGABYTE Gaming OC) (32GB GDDR7) at **$7,099.99** (Newegg) — [source](https://www.newegg.com/gigabyte-gv-n5090gaming-oc-32gd-geforce-rtx-5090-32gb-graphics-card-triple-fans/p/N82E16814932761?item=N82E16814932761)

#### Cheapest by model

| Model | Cheapest new | Cheapest used / refurbished |
|---|---|---|
| RTX 5090 | [$6,349.99](https://www.newegg.com/asus-rog-astral-rog-astral-rtx5090-p32g-edition20-geforce-rtx-5090-32gb-video-card-triple-fans/p/N82E16814126846?item=N82E16814126846) Newegg, 2026-11-22 | [$4,500.00](https://www.ebay.com/itm/880190129932) eBay, 2026-12-14 |
| RTX 4090 | [$3,500.00](https://www.amazon.com/dp/B09YCLG5PB) Amazon, 2026-12-19 | [$2,083.00](https://www.ebay.com/itm/800020842949) eBay, 2026-12-12 |
| RTX 3090 Ti | [$2,060.00](https://www.amazon.com/dp/B09X4JVZB5) Amazon, 2026-12-19 | [$2,060.00](https://www.ebay.com/itm/116459159303) eBay, 2026-12-12 |
| RTX 3090 | [$1,915.00](https://www.amazon.com/dp/B08HR6ZBYJ) Amazon, 2026-12-19 | [$1,600.00](https://www.ebay.com/itm/377725083983) eBay, 2026-12-12 |

<sub>Uses the most recent logged price for each item, store and condition.</sub>

#### Latest new price by model (cheapest store)

```mermaid
xychart-beta
    title "Most recent logged new price (USD)"
    x-axis ["RTX 5090", "RTX 4090", "RTX 3090 Ti", "RTX 3090"]
    y-axis "USD" 1240 --> 7020
    bar [6349.99, 3500.00, 2060.00, 1915.00]
```

<details>
<summary><b>New price over time, by model</b></summary>

#### RTX 5090: cheapest new price over time

```mermaid
xychart-beta
    title "Lowest new RTX 5090 price per day (USD)"
    x-axis ["11-14", "11-15", "11-16", "11-17", "11-18", "11-19", "11-20", "11-21", "11-22", "11-23", "11-24", "11-25", "11-26", "11-27", "11-28", "11-29", "11-30", "12-01", "12-02", "12-03", "12-04", "12-05", "12-06", "12-07", "12-08", "12-09", "12-10", "12-11", "12-12", "12-13", "12-14", "12-15", "12-16", "12-17", "12-18", "12-19", "12-20", "12-21", "12-22", "12-23", "12-24", "12-25", "12-26", "12-27", "12-28", "12-29", "12-30", "12-31", "01-01", "01-02"]
    y-axis "USD" 6060 --> 7640
    line [7450.00, 6249.99, 6599.99, 6599.99, 6249.99, 6549.99, 6399.99, 6399.99, 6349.99, 6449.99, 6449.99, 6549.99, 6599.99, 6799.99, 6499.99, 6499.99, 6499.99, 6499.99, 6499.99, 6499.99, 7299.99, 6999.99, 6999.99, 6999.99, 6999.99, 6999.99, 6999.99, 7099.99, 7099.99, 7099.99, 7099.99, 7099.99, 7099.99, 6999.99, 6999.99, 6999.99, 6999.99, 6999.99, 6999.99, 6999.99, 6999.99, 6999.99, 6999.99, 6999.99, 6999.99, 6999.99, 6999.99, 6999.99, 7099.99, 7099.99]
```

#### RTX 4090: cheapest new price over time

```mermaid
xychart-beta
    title "Lowest new RTX 4090 price per day (USD)"
    x-axis ["11-15", "11-16", "11-17", "11-18", "11-19", "11-20", "11-21", "11-22", "11-23", "11-24", "11-25", "11-26", "11-27", "11-28", "11-29", "11-30", "12-01", "12-02", "12-03", "12-04", "12-05", "12-06", "12-07", "12-08", "12-09", "12-10", "12-11", "12-12", "12-13", "12-14", "12-15", "12-16", "12-17", "12-18", "12-19"]
    y-axis "USD" 3200 --> 5800
    line [5500.00, 5500.00, 4449.00, 4449.00, 4449.00, 4449.00, 4449.00, 4449.00, 4449.00, 4449.00, 4449.00, 4449.00, 4449.00, 5300.00, 4449.00, 4449.00, 4449.00, 5469.00, 5469.00, 4600.00, 5469.00, 5459.00, 5459.00, 5459.00, 5424.00, 5200.00, 4449.00, 4890.00, 3600.00, 3600.00, 3600.00, 3500.00, 3500.00, 3500.00, 3500.00]
```

#### RTX 3090 Ti: cheapest new price over time

```mermaid
xychart-beta
    title "Lowest new RTX 3090 Ti price per day (USD)"
    x-axis ["11-15", "11-16", "11-17", "11-18", "11-19", "11-20", "11-21", "11-22", "11-23", "11-24", "11-25", "11-26", "11-27", "11-28", "11-29", "11-30", "12-01", "12-02", "12-03", "12-04", "12-05", "12-06", "12-07", "12-08", "12-09", "12-10", "12-11", "12-12", "12-13", "12-14", "12-15", "12-16", "12-17", "12-18", "12-19"]
    y-axis "USD" 1970 --> 2460
    line [2150.00, 2150.00, 2150.00, 2150.00, 2150.00, 2150.00, 2150.00, 2150.00, 2150.00, 2150.00, 2150.00, 2150.00, 2150.00, 2150.00, 2150.00, 2150.00, 2400.00, 2200.00, 2160.00, 2155.00, 2200.00, 2200.00, 2400.00, 2400.00, 2300.00, 2400.00, 2400.00, 2400.00, 2033.00, 2033.00, 2033.00, 2060.00, 2060.00, 2060.00, 2060.00]
```

#### RTX 3090: cheapest new price over time

```mermaid
xychart-beta
    title "Lowest new RTX 3090 price per day (USD)"
    x-axis ["11-15", "11-16", "11-17", "11-18", "11-19", "11-20", "11-21", "11-22", "11-23", "11-24", "11-25", "11-26", "11-27", "11-28", "11-29", "11-30", "12-01", "12-02", "12-03", "12-04", "12-05", "12-06", "12-07", "12-08", "12-09", "12-10", "12-11", "12-12", "12-13", "12-14", "12-15", "12-16", "12-17", "12-18", "12-19"]
    y-axis "USD" 1620 --> 2560
    line [2450.00, 2450.00, 2300.00, 2300.00, 2225.00, 2300.00, 2225.00, 2225.00, 1950.00, 1729.00, 2200.00, 2200.00, 2150.00, 2150.00, 2280.00, 2250.00, 2150.00, 2150.00, 2230.00, 2230.00, 2130.00, 2130.00, 2230.00, 2200.00, 2100.00, 2100.00, 2100.00, 2080.00, 1920.00, 1920.00, 1920.00, 1920.00, 1915.00, 1915.00, 1915.00]
```

</details>

#### Latest prices

| Model | Item | Spec | Store | Condition | Price | Change | As of | Basis | Link |
|---|---|---|---|---|--:|--:|---|---|---|
| RTX 5090 | RTX 5090 (ASUS ROG White Astral) | 32GB GDDR7 | eBay | used | **$4,500.00** | — | 2026-12-14 | reported (videocardprices.com) | [link](https://www.ebay.com/itm/880190129932) |
| RTX 5090 | RTX 5090 (ASUS ROG Astral) | 32GB GDDR7 | eBay | used | **$4,799.00** | — | 2026-12-18 | reported (videocardprices.com) | [link](https://www.ebay.com/itm/820453904523) |
| RTX 5090 | RTX 5090 (Gigabyte Gaming OC) | 32GB GDDR7 | eBay | used | **$4,999.99** | — | 2027-01-02 | reported (videocardprices.com) | [link](https://www.ebay.com/itm/960287895825) |
| RTX 5090 | RTX 5090 (Gigabyte GAMING OC) | 32GB GDDR7 | eBay | used | **$5,749.00** | new | 2026-11-19 | reported (videocardprices.com) | [link](https://www.ebay.com/itm/860153194427) |
| RTX 5090 | RTX 5090 (ASUS ROG Astral OC) | 32GB GDDR7 | eBay | used | **$5,999.00** | new | 2026-11-15 | reported (videocardprices.com) | [link](https://www.ebay.com/itm/880090793238) |
| RTX 5090 | RTX 5090 (Gigabyte AORUS Master) | 32GB GDDR7 | eBay | used | **$5,999.00** | new | 2026-11-20 | reported (videocardprices.com) | [link](https://www.ebay.com/itm/880045706132) |
| RTX 5090 | RTX 5090 (MSI VENTUS OC) | 32GB GDDR7 | eBay | used | **$5,999.00** | new | 2026-11-21 | reported (videocardprices.com) | [link](https://www.ebay.com/itm/407351329773) |
| RTX 5090 | RTX 5090 (MSI) | 32GB GDDR7 | eBay | used | **$6,000.00** | — | 2026-12-09 | reported (videocardprices.com) | [link](https://www.ebay.com/itm/860138968144) |
| RTX 5090 | RTX 5090 | 32GB GDDR7 | eBay | used | **$6,100.00** | new | 2026-12-04 | reported (videocardprices.com) | [link](https://www.ebay.com/itm/960188940686) |
| RTX 5090 | RTX 5090 (ASUS ProArt OC) | 32GB GDDR7 | Newegg | new | **$6,349.99** | new | 2026-11-22 | reported (videocardprices.com) | [link](https://www.newegg.com/asus-rog-astral-rog-astral-rtx5090-p32g-edition20-geforce-rtx-5090-32gb-video-card-triple-fans/p/N82E16814126846?item=N82E16814126846) |
| RTX 5090 | RTX 5090 (ASUS ROG Astral OC) | 32GB GDDR7 | Newegg | new | **$6,449.99** | 🔺 $50.00 | 2026-11-23 | reported (videocardprices.com) | [link](https://www.newegg.com/asus-rog-astral-rog-astral-rtx5090-o32g-gaming-geforce-rtx-5090-32gb-graphics-card-triple-fans/p/N82E16814126751?item=N82E16814126751) |
| RTX 5090 | RTX 5090 (GIGABYTE AORUS) | 32GB GDDR7 | Newegg | new | **$6,799.99** | 🔺 $250.00 | 2026-11-27 | reported (videocardprices.com) | [link](https://www.newegg.com/gigabyte-gv-n5090aorusm-ice-32gd-geforce-rtx-5090-32gb-graphics-card-triple-fans/p/N82E16814932765?item=N82E16814932765) |
| RTX 5090 | RTX 5090 (GIGABYTE Gaming) | 32GB GDDR7 | Newegg | new | **$6,999.99** | — | 2026-12-21 | reported (videocardprices.com) | [link](https://www.newegg.com/gigabyte-gv-n5090gaming-oc-32gd-geforce-rtx-5090-32gb-graphics-card-triple-fans/p/N82E16814932761?item=N82E16814932761) |
| RTX 5090 | RTX 5090 (MSI Gaming) | 32GB GDDR7 | Newegg | new | **$6,999.99** | new | 2026-12-05 | reported (videocardprices.com) | [link](https://www.newegg.com/msi-rtx-5090-32g-gaming-trio-oc-geforce-rtx-5090-32gb-graphics-card/p/N82E16814137919?item=N82E16814137919) |
| RTX 5090 | RTX 5090 (MSI Ventus) | 32GB GDDR7 | Newegg | new | **$6,999.99** | — | 2026-12-10 | reported (videocardprices.com) | [link](https://www.newegg.com/msi-rtx-5090-32g-ventus-3x-oc-geforce-rtx-5090-32gb-graphics-card/p/N82E16814137920?item=N82E16814137920) |
| RTX 5090 | RTX 5090 (GIGABYTE Gaming OC) | 32GB GDDR7 | Newegg | new | **$7,099.99** | — | 2027-01-02 | reported (videocardprices.com) | [link](https://www.newegg.com/gigabyte-gv-n5090gaming-oc-32gd-geforce-rtx-5090-32gb-graphics-card-triple-fans/p/N82E16814932761?item=N82E16814932761) |
| RTX 5090 | RTX 5090 (Gigabyte AORUS Xtreme WATERFORCE) | 32GB GDDR7 | Amazon | new | **$7,269.99** | new | 2027-01-02 | reported (videocardprices.com) | [link](https://www.amazon.com/dp/B0DVCB114L) |
| RTX 5090 | RTX 5090 (ASUS TUF Gaming OC) | 32GB GDDR7 | Amazon | new | **$7,275.00** | — | 2026-12-02 | reported (videocardprices.com) | [link](https://www.amazon.com/dp/B0DS2X13PH) |
| RTX 5090 | RTX 5090 (ASUS ROG Astral BTF OC) | 32GB GDDR7 | Amazon | new | **$7,299.99** | — | 2026-12-08 | reported (videocardprices.com) | [link](https://www.amazon.com/dp/B0FJVQYGQW) |
| RTX 5090 | RTX 5090 (ASUS ROG Astral OC) | 32GB GDDR7 | Amazon | new | **$7,484.89** | — | 2026-12-21 | reported (videocardprices.com) | [link](https://www.amazon.com/dp/B0DS2WQZ2M) |
| RTX 5090 | RTX 5090 (ASUS TUF Gaming) | 32GB GDDR7 | Amazon | new | **$7,799.99** | — | 2027-01-01 | reported (videocardprices.com) | [link](https://www.amazon.com/dp/B0DS2Z8854) |
| RTX 4090 | RTX 4090 | 24GB GDDR6X | eBay | used | **$2,083.00** | 🔺 $783.00 | 2026-12-12 | reported (gpudeals.net) | [link](https://www.ebay.com/itm/800020842949) |
| RTX 4090 | RTX 4090 | 24GB GDDR6X | Amazon | new | **$3,500.00** | — | 2026-12-19 | reported (gpudeals.net) | [link](https://www.amazon.com/dp/B09YCLG5PB) |
| RTX 3090 Ti | RTX 3090 Ti | 24GB GDDR6X | Amazon | new | **$2,060.00** | — | 2026-12-19 | reported (gpudeals.net) | [link](https://www.amazon.com/dp/B09X4JVZB5) |
| RTX 3090 Ti | RTX 3090 Ti | 24GB GDDR6X | eBay | used | **$2,060.00** | 🔺 $10.00 | 2026-12-12 | reported (gpudeals.net) | [link](https://www.ebay.com/itm/116459159303) |
| RTX 3090 | RTX 3090 | 24GB GDDR6X | eBay | used | **$1,600.00** | 🔻 $99.00 | 2026-12-12 | reported (gpudeals.net) | [link](https://www.ebay.com/itm/377725083983) |
| RTX 3090 | RTX 3090 (NVIDIA Founders Edition) | 24GB GDDR6X | Amazon (third-party seller) | used | **$1,799.22** | new | 2026-11-14 | reported (camelcamelcamel) | [link](https://camelcamelcamel.com/product/B08HR6ZBYJ) |
| RTX 3090 | RTX 3090 | 24GB GDDR6X | Amazon | new | **$1,915.00** | — | 2026-12-19 | reported (gpudeals.net) | [link](https://www.amazon.com/dp/B08HR6ZBYJ) |

<details>
<summary><b>NVIDIA GPUs: price history</b></summary>

##### RTX 3090 — Amazon (new)
Low $1,729.00 · High $2,450.00 · 35 entries

| Date | Price | Basis |
|---|--:|---|
| 2026-12-19 | [$1,915.00](https://www.amazon.com/dp/B08HR6ZBYJ) | reported (gpudeals.net) |
| 2026-12-18 | [$1,915.00](https://www.amazon.com/dp/B08HR6ZBYJ) | reported (gpudeals.net) |
| 2026-12-17 | [$1,915.00](https://www.amazon.com/dp/B08HR6ZBYJ) | reported (gpudeals.net) |
| 2026-12-16 | [$1,920.00](https://www.amazon.com/dp/B08HR6ZBYJ) | reported (gpudeals.net) |
| 2026-12-15 | [$1,920.00](https://www.amazon.com/dp/B08HR6ZBYJ) | reported (gpudeals.net) |
| 2026-12-14 | [$1,920.00](https://www.amazon.com/dp/B08HR6ZBYJ) | reported (gpudeals.net) |
| 2026-12-13 | [$1,920.00](https://www.amazon.com/dp/B08HR6ZBYJ) | reported (gpudeals.net) |
| 2026-12-12 | [$2,080.00](https://www.amazon.com/dp/B094PSPVPC) | reported (gpudeals.net) |
| 2026-12-11 | [$2,100.00](https://www.amazon.com/dp/B09GWB753L) | reported (gpudeals.net) |
| 2026-12-10 | [$2,100.00](https://www.amazon.com/dp/B094PSPVPC) | reported (gpudeals.net) |
| 2026-12-09 | [$2,100.00](https://www.amazon.com/dp/B0916ZWZ9S) | reported (gpudeals.net) |
| 2026-12-08 | [$2,200.00](https://www.amazon.com/dp/B09GWB753L) | reported (gpudeals.net) |
| 2026-12-07 | [$2,230.00](https://www.amazon.com/dp/B09GWB753L) | reported (gpudeals.net) |
| 2026-12-06 | [$2,130.00](https://www.amazon.com/dp/B094PSPVPC) | reported (gpudeals.net) |
| 2026-12-05 | [$2,130.00](https://www.amazon.com/dp/B094PSPVPC) | reported (gpudeals.net) |
| 2026-12-04 | [$2,230.00](https://www.amazon.com/dp/B09GWB753L) | reported (gpudeals.net) |
| 2026-12-03 | [$2,230.00](https://www.amazon.com/dp/B09GWB753L) | reported (gpudeals.net) |
| 2026-12-02 | [$2,150.00](https://www.amazon.com/dp/B094PSPVPC) | reported (gpudeals.net) |
| 2026-12-01 | [$2,150.00](https://www.amazon.com/dp/B094PSPVPC) | reported (gpudeals.net) |
| 2026-11-30 | [$2,250.00](https://www.amazon.com/dp/B09GWB753L) | reported (gpudeals.net) |
| 2026-11-29 | [$2,280.00](https://www.amazon.com/dp/B09GWB753L) | reported (gpudeals.net) |
| 2026-11-28 | [$2,150.00](https://www.amazon.com/dp/B094PSPVPC) | reported (gpudeals.net) |
| 2026-11-27 | [$2,150.00](https://www.amazon.com/dp/B094PSPVPC) | reported (gpudeals.net) |
| 2026-11-26 | [$2,200.00](https://www.amazon.com/dp/B09GWB753L) | reported (gpudeals.net) |
| 2026-11-25 | [$2,200.00](https://www.amazon.com/dp/B09GWB753L) | reported (gpudeals.net) |
| 2026-11-24 | [$1,729.00](https://www.amazon.com/dp/B09GWB753L) | reported (gpudeals.net) |
| 2026-11-23 | [$1,950.00](https://www.amazon.com/dp/B0CDDGMP1N) | reported (gpudeals.net) |
| 2026-11-22 | [$2,225.00](https://www.amazon.com/dp/B09GWB753L) | reported (gpudeals.net) |
| 2026-11-21 | [$2,225.00](https://www.amazon.com/dp/B09GWB753L) | reported (gpudeals.net) |
| 2026-11-20 | [$2,300.00](https://www.amazon.com/dp/B09GWB753L) | reported (gpudeals.net) |

##### RTX 3090 — eBay (used)
Low $1,284.00 · High $1,748.00 · 28 entries

| Date | Price | Basis |
|---|--:|---|
| 2026-12-12 | [$1,600.00](https://www.ebay.com/itm/377725083983) | reported (gpudeals.net) |
| 2026-12-11 | [$1,699.00](https://www.ebay.com/itm/227652558041) | reported (gpudeals.net) |
| 2026-12-10 | [$1,699.00](https://www.ebay.com/itm/227652558041) | reported (gpudeals.net) |
| 2026-12-09 | [$1,699.00](https://www.ebay.com/itm/227652558041) | reported (gpudeals.net) |
| 2026-12-08 | [$1,600.00](https://www.ebay.com/itm/307255676513) | reported (gpudeals.net) |
| 2026-12-07 | [$1,600.00](https://www.ebay.com/itm/900143881898) | reported (gpudeals.net) |
| 2026-12-06 | [$1,600.00](https://www.ebay.com/itm/900143881898) | reported (gpudeals.net) |
| 2026-12-05 | [$1,600.00](https://www.ebay.com/itm/900143881898) | reported (gpudeals.net) |
| 2026-12-04 | [$1,465.00](https://www.ebay.com/itm/327491706102) | reported (gpudeals.net) |
| 2026-12-03 | [$1,675.00](https://www.ebay.com/itm/128229480730) | reported (gpudeals.net) |
| 2026-12-02 | [$1,748.00](https://www.ebay.com/itm/820086037765) | reported (gpudeals.net) |
| 2026-12-01 | [$1,675.00](https://www.ebay.com/itm/128225508676) | reported (gpudeals.net) |
| 2026-11-30 | [$1,619.00](https://www.ebay.com/itm/117547050854) | reported (gpudeals.net) |
| 2026-11-29 | [$1,427.00](https://www.ebay.com/itm/287705087728) | reported (gpudeals.net) |
| 2026-11-28 | [$1,619.00](https://www.ebay.com/itm/117547050854) | reported (gpudeals.net) |
| 2026-11-27 | [$1,284.00](https://www.ebay.com/itm/900125255948) | reported (gpudeals.net) |
| 2026-11-26 | [$1,675.00](https://www.ebay.com/itm/128214375733) | reported (gpudeals.net) |
| 2026-11-25 | [$1,675.00](https://www.ebay.com/itm/128214375733) | reported (gpudeals.net) |
| 2026-11-24 | [$1,609.00](https://www.ebay.com/itm/147694833544) | reported (gpudeals.net) |
| 2026-11-23 | [$1,640.00](https://www.ebay.com/itm/940115388861) | reported (gpudeals.net) |
| 2026-11-22 | [$1,748.00](https://www.ebay.com/itm/820086037765) | reported (gpudeals.net) |
| 2026-11-21 | [$1,748.00](https://www.ebay.com/itm/820086037765) | reported (gpudeals.net) |
| 2026-11-20 | [$1,748.00](https://www.ebay.com/itm/820086037765) | reported (gpudeals.net) |
| 2026-11-19 | [$1,748.00](https://www.ebay.com/itm/820086037765) | reported (gpudeals.net) |
| 2026-11-18 | [$1,490.00](https://www.ebay.com/itm/287671509732) | reported (gpudeals.net) |
| 2026-11-17 | [$1,490.00](https://www.ebay.com/itm/287671509732) | reported (gpudeals.net) |
| 2026-11-16 | [$1,500.00](https://www.ebay.com/itm/287671509732) | reported (gpudeals.net) |
| 2026-11-15 | [$1,500.00](https://www.ebay.com/itm/287671509732) | reported (gpudeals.net) |

##### RTX 3090 (NVIDIA Founders Edition) — Amazon (third-party seller) (used)
Low $1,799.22 · High $1,799.22 · 1 entry

| Date | Price | Basis |
|---|--:|---|
| 2026-11-14 | [$1,799.22](https://camelcamelcamel.com/product/B08HR6ZBYJ) | reported (camelcamelcamel) |

##### RTX 3090 Ti — Amazon (new)
Low $2,033.00 · High $2,400.00 · 35 entries

| Date | Price | Basis |
|---|--:|---|
| 2026-12-19 | [$2,060.00](https://www.amazon.com/dp/B09X4JVZB5) | reported (gpudeals.net) |
| 2026-12-18 | [$2,060.00](https://www.amazon.com/dp/B09X4JVZB5) | reported (gpudeals.net) |
| 2026-12-17 | [$2,060.00](https://www.amazon.com/dp/B09X4JVZB5) | reported (gpudeals.net) |
| 2026-12-16 | [$2,060.00](https://www.amazon.com/dp/B09X4JVZB5) | reported (gpudeals.net) |
| 2026-12-15 | [$2,033.00](https://www.amazon.com/dp/B09XJCNYT8) | reported (gpudeals.net) |
| 2026-12-14 | [$2,033.00](https://www.amazon.com/dp/B09XJCNYT8) | reported (gpudeals.net) |
| 2026-12-13 | [$2,033.00](https://www.amazon.com/dp/B09XJCNYT8) | reported (gpudeals.net) |
| 2026-12-12 | [$2,400.00](https://www.amazon.com/dp/B0BKH8HDWK) | reported (gpudeals.net) |
| 2026-12-11 | [$2,400.00](https://www.amazon.com/dp/B0BKH8HDWK) | reported (gpudeals.net) |
| 2026-12-10 | [$2,400.00](https://www.amazon.com/dp/B0BKH8HDWK) | reported (gpudeals.net) |
| 2026-12-09 | [$2,300.00](https://www.amazon.com/dp/B0BDXTS8FC) | reported (gpudeals.net) |
| 2026-12-08 | [$2,400.00](https://www.amazon.com/dp/B0BKH8HDWK) | reported (gpudeals.net) |
| 2026-12-07 | [$2,400.00](https://www.amazon.com/dp/B0BKH8HDWK) | reported (gpudeals.net) |
| 2026-12-06 | [$2,200.00](https://www.amazon.com/dp/B0BKH8HDWK) | reported (gpudeals.net) |
| 2026-12-05 | [$2,200.00](https://www.amazon.com/dp/B0BKH8HDWK) | reported (gpudeals.net) |
| 2026-12-04 | [$2,155.00](https://www.amazon.com/dp/B0BKH8HDWK) | reported (gpudeals.net) |
| 2026-12-03 | [$2,160.00](https://www.amazon.com/dp/B0BKH8HDWK) | reported (gpudeals.net) |
| 2026-12-02 | [$2,200.00](https://www.amazon.com/dp/B0BKH8HDWK) | reported (gpudeals.net) |
| 2026-12-01 | [$2,400.00](https://www.amazon.com/dp/B0BDSQT85J) | reported (gpudeals.net) |
| 2026-11-30 | [$2,150.00](https://www.amazon.com/dp/B0BKH8HDWK) | reported (gpudeals.net) |
| 2026-11-29 | [$2,150.00](https://www.amazon.com/dp/B0BKH8HDWK) | reported (gpudeals.net) |
| 2026-11-28 | [$2,150.00](https://www.amazon.com/dp/B0BKH8HDWK) | reported (gpudeals.net) |
| 2026-11-27 | [$2,150.00](https://www.amazon.com/dp/B0BKH8HDWK) | reported (gpudeals.net) |
| 2026-11-26 | [$2,150.00](https://www.amazon.com/dp/B0BKH8HDWK) | reported (gpudeals.net) |
| 2026-11-25 | [$2,150.00](https://www.amazon.com/dp/B0BKH8HDWK) | reported (gpudeals.net) |
| 2026-11-24 | [$2,150.00](https://www.amazon.com/dp/B0BKH8HDWK) | reported (gpudeals.net) |
| 2026-11-23 | [$2,150.00](https://www.amazon.com/dp/B0BKH8HDWK) | reported (gpudeals.net) |
| 2026-11-22 | [$2,150.00](https://www.amazon.com/dp/B0BKH8HDWK) | reported (gpudeals.net) |
| 2026-11-21 | [$2,150.00](https://www.amazon.com/dp/B0BKH8HDWK) | reported (gpudeals.net) |
| 2026-11-20 | [$2,150.00](https://www.amazon.com/dp/B0BKH8HDWK) | reported (gpudeals.net) |

##### RTX 3090 Ti — eBay (used)
Low $1,800.00 · High $2,080.00 · 28 entries

| Date | Price | Basis |
|---|--:|---|
| 2026-12-12 | [$2,060.00](https://www.ebay.com/itm/116459159303) | reported (gpudeals.net) |
| 2026-12-11 | [$2,050.00](https://www.ebay.com/itm/960246931311) | reported (gpudeals.net) |
| 2026-12-10 | [$2,050.00](https://www.ebay.com/itm/960246931311) | reported (gpudeals.net) |
| 2026-12-09 | [$2,060.00](https://www.ebay.com/itm/116459159303) | reported (gpudeals.net) |
| 2026-12-08 | [$2,060.00](https://www.ebay.com/itm/116459159303) | reported (gpudeals.net) |
| 2026-12-07 | [$2,060.00](https://www.ebay.com/itm/116459159303) | reported (gpudeals.net) |
| 2026-12-06 | [$2,060.00](https://www.ebay.com/itm/116459159303) | reported (gpudeals.net) |
| 2026-12-05 | [$2,060.00](https://www.ebay.com/itm/116459159303) | reported (gpudeals.net) |
| 2026-12-04 | [$2,060.00](https://www.ebay.com/itm/116459159303) | reported (gpudeals.net) |
| 2026-12-03 | [$2,060.00](https://www.ebay.com/itm/116459159303) | reported (gpudeals.net) |
| 2026-12-02 | [$2,080.00](https://www.ebay.com/itm/116459159303) | reported (gpudeals.net) |
| 2026-12-01 | [$2,080.00](https://www.ebay.com/itm/116459159303) | reported (gpudeals.net) |
| 2026-11-30 | [$2,080.00](https://www.ebay.com/itm/116459159303) | reported (gpudeals.net) |
| 2026-11-29 | [$2,060.00](https://www.ebay.com/itm/116774632334) | reported (gpudeals.net) |
| 2026-11-28 | [$1,950.00](https://www.ebay.com/itm/880137935699) | reported (gpudeals.net) |
| 2026-11-27 | [$1,950.00](https://www.ebay.com/itm/880137935699) | reported (gpudeals.net) |
| 2026-11-26 | [$1,950.00](https://www.ebay.com/itm/880137935699) | reported (gpudeals.net) |
| 2026-11-25 | [$1,950.00](https://www.ebay.com/itm/880137935699) | reported (gpudeals.net) |
| 2026-11-24 | [$1,999.00](https://www.ebay.com/itm/287722082549) | reported (gpudeals.net) |
| 2026-11-23 | [$1,999.00](https://www.ebay.com/itm/287722082549) | reported (gpudeals.net) |
| 2026-11-22 | [$1,999.00](https://www.ebay.com/itm/287722082549) | reported (gpudeals.net) |
| 2026-11-21 | [$1,999.00](https://www.ebay.com/itm/287690227246) | reported (gpudeals.net) |
| 2026-11-20 | [$1,800.00](https://www.ebay.com/itm/820194234753) | reported (gpudeals.net) |
| 2026-11-19 | [$1,800.00](https://www.ebay.com/itm/820194234753) | reported (gpudeals.net) |
| 2026-11-18 | [$1,800.00](https://www.ebay.com/itm/820194234753) | reported (gpudeals.net) |
| 2026-11-17 | [$1,800.00](https://www.ebay.com/itm/820194234753) | reported (gpudeals.net) |
| 2026-11-16 | [$1,800.00](https://www.ebay.com/itm/820194234753) | reported (gpudeals.net) |
| 2026-11-15 | [$1,895.00](https://www.ebay.com/itm/366810925420) | reported (gpudeals.net) |

##### RTX 4090 — Amazon (new)
Low $3,500.00 · High $5,500.00 · 35 entries

| Date | Price | Basis |
|---|--:|---|
| 2026-12-19 | [$3,500.00](https://www.amazon.com/dp/B09YCLG5PB) | reported (gpudeals.net) |
| 2026-12-18 | [$3,500.00](https://www.amazon.com/dp/B09YCLG5PB) | reported (gpudeals.net) |
| 2026-12-17 | [$3,500.00](https://www.amazon.com/dp/B09YCLG5PB) | reported (gpudeals.net) |
| 2026-12-16 | [$3,500.00](https://www.amazon.com/dp/B09YCLG5PB) | reported (gpudeals.net) |
| 2026-12-15 | [$3,600.00](https://www.amazon.com/dp/B09YCLG5PB) | reported (gpudeals.net) |
| 2026-12-14 | [$3,600.00](https://www.amazon.com/dp/B09YCLG5PB) | reported (gpudeals.net) |
| 2026-12-13 | [$3,600.00](https://www.amazon.com/dp/B09YCLG5PB) | reported (gpudeals.net) |
| 2026-12-12 | [$4,890.00](https://www.amazon.com/dp/B0BGT61797) | reported (gpudeals.net) |
| 2026-12-11 | [$4,449.00](https://www.amazon.com/dp/B0CPB3P36K) | reported (gpudeals.net) |
| 2026-12-10 | [$5,200.00](https://www.amazon.com/dp/B0BJFRT43X) | reported (gpudeals.net) |
| 2026-12-09 | [$5,424.00](https://www.amazon.com/dp/B0BJFRT43X) | reported (gpudeals.net) |
| 2026-12-08 | [$5,459.00](https://www.amazon.com/dp/B0BJFRT43X) | reported (gpudeals.net) |
| 2026-12-07 | [$5,459.00](https://www.amazon.com/dp/B0BJFRT43X) | reported (gpudeals.net) |
| 2026-12-06 | [$5,459.00](https://www.amazon.com/dp/B0BJFRT43X) | reported (gpudeals.net) |
| 2026-12-05 | [$5,469.00](https://www.amazon.com/dp/B0BJFRT43X) | reported (gpudeals.net) |
| 2026-12-04 | [$4,600.00](https://www.amazon.com/dp/B0BJFRT43X) | reported (gpudeals.net) |
| 2026-12-03 | [$5,469.00](https://www.amazon.com/dp/B0BJFRT43X) | reported (gpudeals.net) |
| 2026-12-02 | [$5,469.00](https://www.amazon.com/dp/B0BJFRT43X) | reported (gpudeals.net) |
| 2026-12-01 | [$4,449.00](https://www.amazon.com/dp/B0CPB3P36K) | reported (gpudeals.net) |
| 2026-11-30 | [$4,449.00](https://www.amazon.com/dp/B0CPB3P36K) | reported (gpudeals.net) |
| 2026-11-29 | [$4,449.00](https://www.amazon.com/dp/B0CPB3P36K) | reported (gpudeals.net) |
| 2026-11-28 | [$5,300.00](https://www.amazon.com/dp/B0BJFRT43X) | reported (gpudeals.net) |
| 2026-11-27 | [$4,449.00](https://www.amazon.com/dp/B0CPB3P36K) | reported (gpudeals.net) |
| 2026-11-26 | [$4,449.00](https://www.amazon.com/dp/B0CPB3P36K) | reported (gpudeals.net) |
| 2026-11-25 | [$4,449.00](https://www.amazon.com/dp/B0CPB3P36K) | reported (gpudeals.net) |
| 2026-11-24 | [$4,449.00](https://www.amazon.com/dp/B0CPB3P36K) | reported (gpudeals.net) |
| 2026-11-23 | [$4,449.00](https://www.amazon.com/dp/B0CPB3P36K) | reported (gpudeals.net) |
| 2026-11-22 | [$4,449.00](https://www.amazon.com/dp/B0CPB3P36K) | reported (gpudeals.net) |
| 2026-11-21 | [$4,449.00](https://www.amazon.com/dp/B0CPB3P36K) | reported (gpudeals.net) |
| 2026-11-20 | [$4,449.00](https://www.amazon.com/dp/B0CPB3P36K) | reported (gpudeals.net) |

##### RTX 4090 — eBay (used)
Low $1,300.00 · High $2,083.00 · 28 entries

| Date | Price | Basis |
|---|--:|---|
| 2026-12-12 | [$2,083.00](https://www.ebay.com/itm/800020842949) | reported (gpudeals.net) |
| 2026-12-11 | [$1,300.00](https://www.ebay.com/itm/366745135471) | reported (gpudeals.net) |
| 2026-12-10 | [$1,300.00](https://www.ebay.com/itm/366745135471) | reported (gpudeals.net) |
| 2026-12-09 | [$1,300.00](https://www.ebay.com/itm/366745135471) | reported (gpudeals.net) |
| 2026-12-08 | [$1,300.00](https://www.ebay.com/itm/366745135471) | reported (gpudeals.net) |
| 2026-12-07 | [$1,300.00](https://www.ebay.com/itm/366745135471) | reported (gpudeals.net) |
| 2026-12-06 | [$1,300.00](https://www.ebay.com/itm/366745135471) | reported (gpudeals.net) |
| 2026-12-05 | [$1,300.00](https://www.ebay.com/itm/366745135471) | reported (gpudeals.net) |
| 2026-12-04 | [$1,300.00](https://www.ebay.com/itm/366745135471) | reported (gpudeals.net) |
| 2026-12-03 | [$1,300.00](https://www.ebay.com/itm/366745135471) | reported (gpudeals.net) |
| 2026-12-02 | [$1,300.00](https://www.ebay.com/itm/366745135471) | reported (gpudeals.net) |
| 2026-12-01 | [$1,300.00](https://www.ebay.com/itm/366745135471) | reported (gpudeals.net) |
| 2026-11-30 | [$1,300.00](https://www.ebay.com/itm/366745135471) | reported (gpudeals.net) |
| 2026-11-29 | [$1,300.00](https://www.ebay.com/itm/366745135471) | reported (gpudeals.net) |
| 2026-11-28 | [$1,300.00](https://www.ebay.com/itm/366745135471) | reported (gpudeals.net) |
| 2026-11-27 | [$1,300.00](https://www.ebay.com/itm/366745135471) | reported (gpudeals.net) |
| 2026-11-26 | [$1,300.00](https://www.ebay.com/itm/366745135471) | reported (gpudeals.net) |
| 2026-11-25 | [$1,300.00](https://www.ebay.com/itm/366745135471) | reported (gpudeals.net) |
| 2026-11-24 | [$1,300.00](https://www.ebay.com/itm/366745135471) | reported (gpudeals.net) |
| 2026-11-23 | [$1,300.00](https://www.ebay.com/itm/366745135471) | reported (gpudeals.net) |
| 2026-11-22 | [$1,300.00](https://www.ebay.com/itm/366745135471) | reported (gpudeals.net) |
| 2026-11-21 | [$1,300.00](https://www.ebay.com/itm/366745135471) | reported (gpudeals.net) |
| 2026-11-20 | [$1,300.00](https://www.ebay.com/itm/366745135471) | reported (gpudeals.net) |
| 2026-11-19 | [$1,300.00](https://www.ebay.com/itm/366745135471) | reported (gpudeals.net) |
| 2026-11-18 | [$1,300.00](https://www.ebay.com/itm/366745135471) | reported (gpudeals.net) |
| 2026-11-17 | [$1,300.00](https://www.ebay.com/itm/366745135471) | reported (gpudeals.net) |
| 2026-11-16 | [$1,300.00](https://www.ebay.com/itm/366745135471) | reported (gpudeals.net) |
| 2026-11-15 | [$1,300.00](https://www.ebay.com/itm/366745135471) | reported (gpudeals.net) |

##### RTX 5090 — eBay (used)
Low $6,100.00 · High $6,100.00 · 1 entry

| Date | Price | Basis |
|---|--:|---|
| 2026-12-04 | [$6,100.00](https://www.ebay.com/itm/960188940686) | reported (videocardprices.com) |

##### RTX 5090 (ASUS ProArt OC) — Newegg (new)
Low $6,349.99 · High $6,349.99 · 1 entry

| Date | Price | Basis |
|---|--:|---|
| 2026-11-22 | [$6,349.99](https://www.newegg.com/asus-rog-astral-rog-astral-rtx5090-p32g-edition20-geforce-rtx-5090-32gb-video-card-triple-fans/p/N82E16814126846?item=N82E16814126846) | reported (videocardprices.com) |

##### RTX 5090 (ASUS ROG Astral BTF OC) — Amazon (new)
Low $7,199.00 · High $7,299.99 · 6 entries

| Date | Price | Basis |
|---|--:|---|
| 2026-12-08 | [$7,299.99](https://www.amazon.com/dp/B0FJVQYGQW) | reported (videocardprices.com) |
| 2026-12-07 | [$7,299.99](https://www.amazon.com/dp/B0FJVQYGQW) | reported (videocardprices.com) |
| 2026-12-06 | [$7,299.99](https://www.amazon.com/dp/B0FJVQYGQW) | reported (videocardprices.com) |
| 2026-12-05 | [$7,299.99](https://www.amazon.com/dp/B0FJVQYGQW) | reported (videocardprices.com) |
| 2026-12-04 | [$7,299.99](https://www.amazon.com/dp/B0FJVQYGQW) | reported (videocardprices.com) |
| 2026-12-03 | [$7,199.00](https://www.amazon.com/dp/B0FJVQYGQW) | reported (videocardprices.com) |

##### RTX 5090 (ASUS ROG Astral OC) — Amazon (new)
Low $7,195.00 · High $7,485.00 · 13 entries

| Date | Price | Basis |
|---|--:|---|
| 2026-12-21 | [$7,484.89](https://www.amazon.com/dp/B0DS2WQZ2M) | reported (videocardprices.com) |
| 2026-12-20 | [$7,484.89](https://www.amazon.com/dp/B0DS2WQZ2M) | reported (videocardprices.com) |
| 2026-12-19 | [$7,484.89](https://www.amazon.com/dp/B0DS2WQZ2M) | reported (videocardprices.com) |
| 2026-12-18 | [$7,485.00](https://www.amazon.com/dp/B0DS2WQZ2M) | reported (videocardprices.com) |
| 2026-12-17 | [$7,485.00](https://www.amazon.com/dp/B0DS2WQZ2M) | reported (videocardprices.com) |
| 2026-12-16 | [$7,485.00](https://www.amazon.com/dp/B0DS2WQZ2M) | reported (videocardprices.com) |
| 2026-12-15 | [$7,485.00](https://www.amazon.com/dp/B0DS2WQZ2M) | reported (videocardprices.com) |
| 2026-12-14 | [$7,485.00](https://www.amazon.com/dp/B0DS2WQZ2M) | reported (videocardprices.com) |
| 2026-12-13 | [$7,485.00](https://www.amazon.com/dp/B0DS2WQZ2M) | reported (videocardprices.com) |
| 2026-12-12 | [$7,485.00](https://www.amazon.com/dp/B0DS2WQZ2M) | reported (videocardprices.com) |
| 2026-12-11 | [$7,485.00](https://www.amazon.com/dp/B0DS2WQZ2M) | reported (videocardprices.com) |
| 2026-12-10 | [$7,485.00](https://www.amazon.com/dp/B0DS2WQZ2M) | reported (videocardprices.com) |
| 2026-12-09 | [$7,195.00](https://www.amazon.com/dp/B0DS2WQZ2M) | reported (videocardprices.com) |

##### RTX 5090 (ASUS ROG Astral OC) — Newegg (new)
Low $6,249.99 · High $6,449.99 · 5 entries

| Date | Price | Basis |
|---|--:|---|
| 2026-11-23 | [$6,449.99](https://www.newegg.com/asus-rog-astral-rog-astral-rtx5090-o32g-gaming-geforce-rtx-5090-32gb-graphics-card-triple-fans/p/N82E16814126751?item=N82E16814126751) | reported (videocardprices.com) |
| 2026-11-21 | [$6,399.99](https://www.newegg.com/asus-rog-astral-rog-astral-rtx5090-o32g-gaming-geforce-rtx-5090-32gb-graphics-card-triple-fans/p/N82E16814126751?item=N82E16814126751) | reported (videocardprices.com) |
| 2026-11-20 | [$6,399.99](https://www.newegg.com/asus-rog-astral-rog-astral-rtx5090-o32g-gaming-geforce-rtx-5090-32gb-graphics-card-triple-fans/p/N82E16814126751?item=N82E16814126751) | reported (videocardprices.com) |
| 2026-11-18 | [$6,249.99](https://www.newegg.com/asus-rog-astral-rog-astral-rtx5090-o32g-gaming-geforce-rtx-5090-32gb-graphics-card-triple-fans/p/N82E16814126751?item=N82E16814126751) | reported (videocardprices.com) |
| 2026-11-15 | [$6,249.99](https://www.newegg.com/asus-rog-astral-rog-astral-rtx5090-o32g-gaming-geforce-rtx-5090-32gb-graphics-card-triple-fans/p/N82E16814126751?item=N82E16814126751) | reported (videocardprices.com) |

##### RTX 5090 (ASUS ROG Astral OC) — eBay (used)
Low $5,999.00 · High $5,999.00 · 1 entry

| Date | Price | Basis |
|---|--:|---|
| 2026-11-15 | [$5,999.00](https://www.ebay.com/itm/880090793238) | reported (videocardprices.com) |

##### RTX 5090 (ASUS ROG Astral) — eBay (used)
Low $4,799.00 · High $4,990.00 · 5 entries

| Date | Price | Basis |
|---|--:|---|
| 2026-12-18 | [$4,799.00](https://www.ebay.com/itm/820453904523) | reported (videocardprices.com) |
| 2026-12-17 | [$4,799.00](https://www.ebay.com/itm/820453904523) | reported (videocardprices.com) |
| 2026-12-16 | [$4,799.00](https://www.ebay.com/itm/820453904523) | reported (videocardprices.com) |
| 2026-12-15 | [$4,799.00](https://www.ebay.com/itm/820453904523) | reported (videocardprices.com) |
| 2026-12-10 | [$4,990.00](https://www.ebay.com/itm/307324858633) | reported (videocardprices.com) |

##### RTX 5090 (ASUS ROG White Astral) — eBay (used)
Low $4,500.00 · High $4,500.00 · 2 entries

| Date | Price | Basis |
|---|--:|---|
| 2026-12-14 | [$4,500.00](https://www.ebay.com/itm/880190129932) | reported (videocardprices.com) |
| 2026-12-13 | [$4,500.00](https://www.ebay.com/itm/880190129932) | reported (videocardprices.com) |

##### RTX 5090 (ASUS TUF Gaming OC) — Amazon (new)
Low $7,275.00 · High $7,450.00 · 20 entries

| Date | Price | Basis |
|---|--:|---|
| 2026-12-02 | [$7,275.00](https://www.amazon.com/dp/B0DS2X13PH) | reported (videocardprices.com) |
| 2026-12-01 | [$7,275.00](https://www.amazon.com/dp/B0DS2X13PH) | reported (videocardprices.com) |
| 2026-11-30 | [$7,275.00](https://www.amazon.com/dp/B0DS2X13PH) | reported (videocardprices.com) |
| 2026-11-29 | [$7,275.00](https://www.amazon.com/dp/B0DS2X13PH) | reported (videocardprices.com) |
| 2026-11-28 | [$7,280.00](https://www.amazon.com/dp/B0DS2X13PH) | reported (videocardprices.com) |
| 2026-11-27 | [$7,280.00](https://www.amazon.com/dp/B0DS2X13PH) | reported (videocardprices.com) |
| 2026-11-26 | [$7,280.00](https://www.amazon.com/dp/B0DS2X13PH) | reported (videocardprices.com) |
| 2026-11-25 | [$7,280.00](https://www.amazon.com/dp/B0DS2X13PH) | reported (videocardprices.com) |
| 2026-11-24 | [$7,280.00](https://www.amazon.com/dp/B0DS2X13PH) | reported (videocardprices.com) |
| 2026-11-23 | [$7,280.00](https://www.amazon.com/dp/B0DS2X13PH) | reported (videocardprices.com) |
| 2026-11-22 | [$7,350.00](https://www.amazon.com/dp/B0DS2X13PH) | reported (videocardprices.com) |
| 2026-11-21 | [$7,350.00](https://www.amazon.com/dp/B0DS2X13PH) | reported (videocardprices.com) |
| 2026-11-20 | [$7,350.00](https://www.amazon.com/dp/B0DS2X13PH) | reported (videocardprices.com) |
| 2026-11-19 | [$7,350.00](https://www.amazon.com/dp/B0DS2X13PH) | reported (videocardprices.com) |
| 2026-11-18 | [$7,400.00](https://www.amazon.com/dp/B0DS2X13PH) | reported (videocardprices.com) |
| 2026-11-17 | [$7,444.44](https://www.amazon.com/dp/B0DS2X13PH) | reported (videocardprices.com) |
| 2026-11-16 | [$7,450.00](https://www.amazon.com/dp/B0DS2X13PH) | reported (videocardprices.com) |
| 2026-11-15 | [$7,450.00](https://videocardprices.com/card/nvidia-rtx-5090/) | reported (videocardprices.com) |
| 2026-11-14 | [$7,450.00](https://videocardprices.com/card/nvidia-rtx-5090/) | reported (videocardprices.com) |
| 2026-11-14 | [$7,450.00](https://videocardprices.com/card/nvidia-rtx-5090/) | reported (videocardprices.com) |

##### RTX 5090 (ASUS TUF Gaming) — Amazon (new)
Low $7,249.00 · High $7,799.99 · 11 entries

| Date | Price | Basis |
|---|--:|---|
| 2027-01-01 | [$7,799.99](https://www.amazon.com/dp/B0DS2Z8854) | reported (videocardprices.com) |
| 2026-12-31 | [$7,799.99](https://www.amazon.com/dp/B0DS2Z8854) | reported (videocardprices.com) |
| 2026-12-30 | [$7,799.99](https://www.amazon.com/dp/B0DS2Z8854) | reported (videocardprices.com) |
| 2026-12-29 | [$7,799.99](https://www.amazon.com/dp/B0DS2Z8854) | reported (videocardprices.com) |
| 2026-12-28 | [$7,599.99](https://www.amazon.com/dp/B0DS2Z8854) | reported (videocardprices.com) |
| 2026-12-27 | [$7,599.99](https://www.amazon.com/dp/B0DS2Z8854) | reported (videocardprices.com) |
| 2026-12-26 | [$7,599.99](https://www.amazon.com/dp/B0DS2Z8854) | reported (videocardprices.com) |
| 2026-12-25 | [$7,599.99](https://www.amazon.com/dp/B0DS2Z8854) | reported (videocardprices.com) |
| 2026-12-24 | [$7,249.00](https://www.amazon.com/dp/B0DS2Z8854) | reported (videocardprices.com) |
| 2026-12-23 | [$7,249.00](https://www.amazon.com/dp/B0DS2Z8854) | reported (videocardprices.com) |
| 2026-12-22 | [$7,249.00](https://www.amazon.com/dp/B0DS2Z8854) | reported (videocardprices.com) |

##### RTX 5090 (GIGABYTE AORUS) — Newegg (new)
Low $6,549.99 · High $6,799.99 · 4 entries

| Date | Price | Basis |
|---|--:|---|
| 2026-11-27 | [$6,799.99](https://www.newegg.com/gigabyte-gv-n5090aorusm-ice-32gd-geforce-rtx-5090-32gb-graphics-card-triple-fans/p/N82E16814932765?item=N82E16814932765) | reported (videocardprices.com) |
| 2026-11-25 | [$6,549.99](https://www.newegg.com/gigabyte-gv-n5090aorusx-w-32gd-geforce-rtx-5090-32gb-graphics-card/p/N82E16814932763?item=N82E16814932763) | reported (videocardprices.com) |
| 2026-11-17 | [$6,599.99](https://www.newegg.com/gigabyte-gv-n5090aorusx-w-32gd-geforce-rtx-5090-32gb-graphics-card/p/N82E16814932763?item=N82E16814932763) | reported (videocardprices.com) |
| 2026-11-16 | [$6,599.99](https://www.newegg.com/gigabyte-gv-n5090aorusx-w-32gd-geforce-rtx-5090-32gb-graphics-card/p/N82E16814932763?item=N82E16814932763) | reported (videocardprices.com) |

##### RTX 5090 (GIGABYTE Gaming OC) — Newegg (new)
Low $6,999.99 · High $7,099.99 · 12 entries

| Date | Price | Basis |
|---|--:|---|
| 2027-01-02 | [$7,099.99](https://www.newegg.com/gigabyte-gv-n5090gaming-oc-32gd-geforce-rtx-5090-32gb-graphics-card-triple-fans/p/N82E16814932761?item=N82E16814932761) | reported (videocardprices.com) |
| 2027-01-01 | [$7,099.99](https://www.newegg.com/gigabyte-gv-n5090gaming-oc-32gd-geforce-rtx-5090-32gb-graphics-card-triple-fans/p/N82E16814932761?item=N82E16814932761) | reported (videocardprices.com) |
| 2026-12-31 | [$6,999.99](https://www.newegg.com/gigabyte-gv-n5090gaming-oc-32gd-geforce-rtx-5090-32gb-graphics-card-triple-fans/p/N82E16814932761?item=N82E16814932761) | reported (videocardprices.com) |
| 2026-12-30 | [$6,999.99](https://www.newegg.com/gigabyte-gv-n5090gaming-oc-32gd-geforce-rtx-5090-32gb-graphics-card-triple-fans/p/N82E16814932761?item=N82E16814932761) | reported (videocardprices.com) |
| 2026-12-29 | [$6,999.99](https://www.newegg.com/gigabyte-gv-n5090gaming-oc-32gd-geforce-rtx-5090-32gb-graphics-card-triple-fans/p/N82E16814932761?item=N82E16814932761) | reported (videocardprices.com) |
| 2026-12-28 | [$6,999.99](https://www.newegg.com/gigabyte-gv-n5090gaming-oc-32gd-geforce-rtx-5090-32gb-graphics-card-triple-fans/p/N82E16814932761?item=N82E16814932761) | reported (videocardprices.com) |
| 2026-12-27 | [$6,999.99](https://www.newegg.com/gigabyte-gv-n5090gaming-oc-32gd-geforce-rtx-5090-32gb-graphics-card-triple-fans/p/N82E16814932761?item=N82E16814932761) | reported (videocardprices.com) |
| 2026-12-26 | [$6,999.99](https://www.newegg.com/gigabyte-gv-n5090gaming-oc-32gd-geforce-rtx-5090-32gb-graphics-card-triple-fans/p/N82E16814932761?item=N82E16814932761) | reported (videocardprices.com) |
| 2026-12-25 | [$6,999.99](https://www.newegg.com/gigabyte-gv-n5090gaming-oc-32gd-geforce-rtx-5090-32gb-graphics-card-triple-fans/p/N82E16814932761?item=N82E16814932761) | reported (videocardprices.com) |
| 2026-12-24 | [$6,999.99](https://www.newegg.com/gigabyte-gv-n5090gaming-oc-32gd-geforce-rtx-5090-32gb-graphics-card-triple-fans/p/N82E16814932761?item=N82E16814932761) | reported (videocardprices.com) |
| 2026-12-23 | [$6,999.99](https://www.newegg.com/gigabyte-gv-n5090gaming-oc-32gd-geforce-rtx-5090-32gb-graphics-card-triple-fans/p/N82E16814932761?item=N82E16814932761) | reported (videocardprices.com) |
| 2026-12-22 | [$6,999.99](https://www.newegg.com/gigabyte-gv-n5090gaming-oc-32gd-geforce-rtx-5090-32gb-graphics-card-triple-fans/p/N82E16814932761?item=N82E16814932761) | reported (videocardprices.com) |

##### RTX 5090 (GIGABYTE Gaming) — Newegg (new)
Low $6,449.99 · High $7,099.99 · 20 entries

| Date | Price | Basis |
|---|--:|---|
| 2026-12-21 | [$6,999.99](https://www.newegg.com/gigabyte-gv-n5090gaming-oc-32gd-geforce-rtx-5090-32gb-graphics-card-triple-fans/p/N82E16814932761?item=N82E16814932761) | reported (videocardprices.com) |
| 2026-12-20 | [$6,999.99](https://www.newegg.com/gigabyte-gv-n5090gaming-oc-32gd-geforce-rtx-5090-32gb-graphics-card-triple-fans/p/N82E16814932761?item=N82E16814932761) | reported (videocardprices.com) |
| 2026-12-19 | [$6,999.99](https://www.newegg.com/gigabyte-gv-n5090gaming-oc-32gd-geforce-rtx-5090-32gb-graphics-card-triple-fans/p/N82E16814932761?item=N82E16814932761) | reported (videocardprices.com) |
| 2026-12-18 | [$6,999.99](https://www.newegg.com/gigabyte-gv-n5090gaming-oc-32gd-geforce-rtx-5090-32gb-graphics-card-triple-fans/p/N82E16814932761?item=N82E16814932761) | reported (videocardprices.com) |
| 2026-12-17 | [$6,999.99](https://www.newegg.com/gigabyte-gv-n5090gaming-oc-32gd-geforce-rtx-5090-32gb-graphics-card-triple-fans/p/N82E16814932761?item=N82E16814932761) | reported (videocardprices.com) |
| 2026-12-16 | [$7,099.99](https://www.newegg.com/gigabyte-gv-n5090gaming-oc-32gd-geforce-rtx-5090-32gb-graphics-card-triple-fans/p/N82E16814932761?item=N82E16814932761) | reported (videocardprices.com) |
| 2026-12-15 | [$7,099.99](https://www.newegg.com/gigabyte-gv-n5090gaming-oc-32gd-geforce-rtx-5090-32gb-graphics-card-triple-fans/p/N82E16814932761?item=N82E16814932761) | reported (videocardprices.com) |
| 2026-12-14 | [$7,099.99](https://www.newegg.com/gigabyte-gv-n5090gaming-oc-32gd-geforce-rtx-5090-32gb-graphics-card-triple-fans/p/N82E16814932761?item=N82E16814932761) | reported (videocardprices.com) |
| 2026-12-13 | [$7,099.99](https://www.newegg.com/gigabyte-gv-n5090gaming-oc-32gd-geforce-rtx-5090-32gb-graphics-card-triple-fans/p/N82E16814932761?item=N82E16814932761) | reported (videocardprices.com) |
| 2026-12-12 | [$7,099.99](https://www.newegg.com/gigabyte-gv-n5090gaming-oc-32gd-geforce-rtx-5090-32gb-graphics-card-triple-fans/p/N82E16814932761?item=N82E16814932761) | reported (videocardprices.com) |
| 2026-12-11 | [$7,099.99](https://www.newegg.com/gigabyte-gv-n5090gaming-oc-32gd-geforce-rtx-5090-32gb-graphics-card-triple-fans/p/N82E16814932761?item=N82E16814932761) | reported (videocardprices.com) |
| 2026-12-03 | [$6,499.99](https://www.newegg.com/gigabyte-gv-n5090gaming-oc-32gd-geforce-rtx-5090-32gb-graphics-card-triple-fans/p/N82E16814932761?item=N82E16814932761) | reported (videocardprices.com) |
| 2026-12-02 | [$6,499.99](https://www.newegg.com/gigabyte-gv-n5090gaming-oc-32gd-geforce-rtx-5090-32gb-graphics-card-triple-fans/p/N82E16814932761?item=N82E16814932761) | reported (videocardprices.com) |
| 2026-12-01 | [$6,499.99](https://www.newegg.com/gigabyte-gv-n5090gaming-oc-32gd-geforce-rtx-5090-32gb-graphics-card-triple-fans/p/N82E16814932761?item=N82E16814932761) | reported (videocardprices.com) |
| 2026-11-30 | [$6,499.99](https://www.newegg.com/gigabyte-gv-n5090gaming-oc-32gd-geforce-rtx-5090-32gb-graphics-card-triple-fans/p/N82E16814932761?item=N82E16814932761) | reported (videocardprices.com) |
| 2026-11-29 | [$6,499.99](https://www.newegg.com/gigabyte-gv-n5090gaming-oc-32gd-geforce-rtx-5090-32gb-graphics-card-triple-fans/p/N82E16814932761?item=N82E16814932761) | reported (videocardprices.com) |
| 2026-11-28 | [$6,499.99](https://www.newegg.com/gigabyte-gv-n5090gaming-oc-32gd-geforce-rtx-5090-32gb-graphics-card-triple-fans/p/N82E16814932761?item=N82E16814932761) | reported (videocardprices.com) |
| 2026-11-26 | [$6,599.99](https://www.newegg.com/gigabyte-gv-n5090gaming-oc-32gd-geforce-rtx-5090-32gb-graphics-card-triple-fans/p/N82E16814932761?item=N82E16814932761) | reported (videocardprices.com) |
| 2026-11-24 | [$6,449.99](https://www.newegg.com/gigabyte-gv-n5090gaming-oc-32gd-geforce-rtx-5090-32gb-graphics-card-triple-fans/p/N82E16814932761?item=N82E16814932761) | reported (videocardprices.com) |
| 2026-11-19 | [$6,549.99](https://www.newegg.com/gigabyte-gv-n5090gaming-oc-32gd-geforce-rtx-5090-32gb-graphics-card-triple-fans/p/N82E16814932761?item=N82E16814932761) | reported (videocardprices.com) |

##### RTX 5090 (Gigabyte AORUS Master) — eBay (used)
Low $5,999.00 · High $5,999.00 · 1 entry

| Date | Price | Basis |
|---|--:|---|
| 2026-11-20 | [$5,999.00](https://www.ebay.com/itm/880045706132) | reported (videocardprices.com) |

##### RTX 5090 (Gigabyte AORUS Xtreme WATERFORCE) — Amazon (new)
Low $7,269.99 · High $7,269.99 · 1 entry

| Date | Price | Basis |
|---|--:|---|
| 2027-01-02 | [$7,269.99](https://www.amazon.com/dp/B0DVCB114L) | reported (videocardprices.com) |

##### RTX 5090 (Gigabyte GAMING OC) — eBay (used)
Low $5,749.00 · High $5,749.00 · 1 entry

| Date | Price | Basis |
|---|--:|---|
| 2026-11-19 | [$5,749.00](https://www.ebay.com/itm/860153194427) | reported (videocardprices.com) |

##### RTX 5090 (Gigabyte Gaming OC) — eBay (used)
Low $4,500.00 · High $5,750.00 · 20 entries

| Date | Price | Basis |
|---|--:|---|
| 2027-01-02 | [$4,999.99](https://www.ebay.com/itm/960287895825) | reported (videocardprices.com) |
| 2027-01-01 | [$4,999.99](https://www.ebay.com/itm/960287895825) | reported (videocardprices.com) |
| 2026-12-31 | [$4,999.99](https://www.ebay.com/itm/960287895825) | reported (videocardprices.com) |
| 2026-12-30 | [$4,999.99](https://www.ebay.com/itm/960287895825) | reported (videocardprices.com) |
| 2026-12-29 | [$4,999.99](https://www.ebay.com/itm/960287895825) | reported (videocardprices.com) |
| 2026-12-28 | [$4,999.99](https://www.ebay.com/itm/960287895825) | reported (videocardprices.com) |
| 2026-12-27 | [$4,999.99](https://www.ebay.com/itm/960287895825) | reported (videocardprices.com) |
| 2026-12-26 | [$4,999.99](https://www.ebay.com/itm/960287895825) | reported (videocardprices.com) |
| 2026-12-25 | [$4,999.99](https://www.ebay.com/itm/960287895825) | reported (videocardprices.com) |
| 2026-12-24 | [$4,999.99](https://www.ebay.com/itm/960287895825) | reported (videocardprices.com) |
| 2026-12-23 | [$4,999.99](https://www.ebay.com/itm/960287895825) | reported (videocardprices.com) |
| 2026-12-22 | [$4,999.99](https://www.ebay.com/itm/960287895825) | reported (videocardprices.com) |
| 2026-12-21 | [$4,999.99](https://www.ebay.com/itm/960287895825) | reported (videocardprices.com) |
| 2026-12-20 | [$4,999.99](https://www.ebay.com/itm/960287895825) | reported (videocardprices.com) |
| 2026-12-19 | [$4,999.99](https://www.ebay.com/itm/960287895825) | reported (videocardprices.com) |
| 2026-12-12 | [$4,500.00](https://www.ebay.com/itm/960287895825) | reported (videocardprices.com) |
| 2026-12-11 | [$4,500.00](https://www.ebay.com/itm/960287895825) | reported (videocardprices.com) |
| 2026-11-18 | [$5,750.00](https://www.ebay.com/itm/407331778909) | reported (videocardprices.com) |
| 2026-11-17 | [$5,750.00](https://www.ebay.com/itm/407331778909) | reported (videocardprices.com) |
| 2026-11-16 | [$5,750.00](https://www.ebay.com/itm/407331778909) | reported (videocardprices.com) |

##### RTX 5090 (MSI Gaming) — Newegg (new)
Low $6,999.99 · High $6,999.99 · 1 entry

| Date | Price | Basis |
|---|--:|---|
| 2026-12-05 | [$6,999.99](https://www.newegg.com/msi-rtx-5090-32g-gaming-trio-oc-geforce-rtx-5090-32gb-graphics-card/p/N82E16814137919?item=N82E16814137919) | reported (videocardprices.com) |

##### RTX 5090 (MSI VENTUS OC) — eBay (used)
Low $5,999.00 · High $5,999.00 · 1 entry

| Date | Price | Basis |
|---|--:|---|
| 2026-11-21 | [$5,999.00](https://www.ebay.com/itm/407351329773) | reported (videocardprices.com) |

##### RTX 5090 (MSI Ventus) — Newegg (new)
Low $6,999.99 · High $6,999.99 · 5 entries

| Date | Price | Basis |
|---|--:|---|
| 2026-12-10 | [$6,999.99](https://www.newegg.com/msi-rtx-5090-32g-ventus-3x-oc-geforce-rtx-5090-32gb-graphics-card/p/N82E16814137920?item=N82E16814137920) | reported (videocardprices.com) |
| 2026-12-09 | [$6,999.99](https://www.newegg.com/msi-rtx-5090-32g-ventus-3x-oc-geforce-rtx-5090-32gb-graphics-card/p/N82E16814137920?item=N82E16814137920) | reported (videocardprices.com) |
| 2026-12-08 | [$6,999.99](https://www.newegg.com/msi-rtx-5090-32g-ventus-3x-oc-geforce-rtx-5090-32gb-graphics-card/p/N82E16814137920?item=N82E16814137920) | reported (videocardprices.com) |
| 2026-12-07 | [$6,999.99](https://www.newegg.com/msi-rtx-5090-32g-ventus-3x-oc-geforce-rtx-5090-32gb-graphics-card/p/N82E16814137920?item=N82E16814137920) | reported (videocardprices.com) |
| 2026-12-06 | [$6,999.99](https://www.newegg.com/msi-rtx-5090-32g-ventus-3x-oc-geforce-rtx-5090-32gb-graphics-card/p/N82E16814137920?item=N82E16814137920) | reported (videocardprices.com) |

##### RTX 5090 (MSI) — eBay (used)
Low $6,000.00 · High $6,000.00 · 17 entries

| Date | Price | Basis |
|---|--:|---|
| 2026-12-09 | [$6,000.00](https://www.ebay.com/itm/860138968144) | reported (videocardprices.com) |
| 2026-12-08 | [$6,000.00](https://www.ebay.com/itm/860138968144) | reported (videocardprices.com) |
| 2026-12-07 | [$6,000.00](https://www.ebay.com/itm/860138968144) | reported (videocardprices.com) |
| 2026-12-06 | [$6,000.00](https://www.ebay.com/itm/860138968144) | reported (videocardprices.com) |
| 2026-12-05 | [$6,000.00](https://www.ebay.com/itm/860138968144) | reported (videocardprices.com) |
| 2026-12-03 | [$6,000.00](https://www.ebay.com/itm/860138968144) | reported (videocardprices.com) |
| 2026-12-02 | [$6,000.00](https://www.ebay.com/itm/860138968144) | reported (videocardprices.com) |
| 2026-12-01 | [$6,000.00](https://www.ebay.com/itm/860138968144) | reported (videocardprices.com) |
| 2026-11-30 | [$6,000.00](https://www.ebay.com/itm/860138968144) | reported (videocardprices.com) |
| 2026-11-29 | [$6,000.00](https://www.ebay.com/itm/860138968144) | reported (videocardprices.com) |
| 2026-11-28 | [$6,000.00](https://www.ebay.com/itm/860138968144) | reported (videocardprices.com) |
| 2026-11-27 | [$6,000.00](https://www.ebay.com/itm/860138968144) | reported (videocardprices.com) |
| 2026-11-26 | [$6,000.00](https://www.ebay.com/itm/860138968144) | reported (videocardprices.com) |
| 2026-11-25 | [$6,000.00](https://www.ebay.com/itm/860138968144) | reported (videocardprices.com) |
| 2026-11-24 | [$6,000.00](https://www.ebay.com/itm/860138968144) | reported (videocardprices.com) |
| 2026-11-23 | [$6,000.00](https://www.ebay.com/itm/860138968144) | reported (videocardprices.com) |
| 2026-11-22 | [$6,000.00](https://www.ebay.com/itm/860138968144) | reported (videocardprices.com) |

</details>

### AMD GPUs

> **Cheapest new AMD GPU on 2027-01-02:** RX 9070 (ASRock Challenger OC) (16GB GDDR6) at **$999.90** (Amazon) — [source](https://www.amazon.com/dp/B0DTTKCTRD)

#### Cheapest by model

| Model | Cheapest new | Cheapest used / refurbished |
|---|---|---|
| RX 9070 XT | [$979.99](https://www.newegg.com/xfx-mercury-rx-97trgbbba-radeon-rx-9070-xt-16gb-graphics-card-triple-fans/p/N82E16814150923?item=N82E16814150923) Newegg, 2026-11-22 | [$820.00](https://www.ebay.com/itm/840143580053) eBay, 2026-11-20 |
| RX 9070 | [$749.99](https://www.newegg.com/asrock-challenger-rx9070-cl-16g-radeon-rx-9070-16gb-graphics-card-triple-fans/p/N82E16814930138?item=N82E16814930138) Newegg, 2026-12-24 | [$750.00](https://www.ebay.com/itm/407407912661) eBay, 2026-12-04 |
| RX 7900 XTX | [$1,989.00](https://www.amazon.com/dp/B0BSN878GR) Amazon, 2026-12-21 | [$739.99](https://www.ebay.com/itm/128256534586) eBay, 2026-12-21 |
| RX 7900 XT | [$900.00](https://www.amazon.com/dp/B0BMNGT8XM) Amazon, 2026-12-17 | [$940.00](https://www.ebay.com/itm/237242954939) eBay, 2026-12-12 |

<sub>Uses the most recent logged price for each item, store and condition.</sub>

#### Latest new price by model (cheapest store)

```mermaid
xychart-beta
    title "Most recent logged new price (USD)"
    x-axis ["RX 9070 XT", "RX 9070", "RX 7900 XTX", "RX 7900 XT"]
    y-axis "USD" 560 --> 2180
    bar [979.99, 749.99, 1989.00, 900.00]
```

<details>
<summary><b>New price over time, by model</b></summary>

#### RX 9070 XT: cheapest new price over time

```mermaid
xychart-beta
    title "Lowest new RX 9070 XT price per day (USD)"
    x-axis ["11-15", "11-16", "11-17", "11-18", "11-19", "11-20", "11-21", "11-22", "11-23", "11-24", "11-25", "11-26", "11-27", "11-28", "11-29", "11-30", "12-01", "12-02", "12-03", "12-04", "12-05", "12-06", "12-07", "12-08", "12-09", "12-10", "12-11", "12-12", "12-13", "12-14", "12-15", "12-16", "12-17", "12-18", "12-19", "12-20", "12-21", "12-22", "12-23", "12-24", "12-25", "12-26", "12-27", "12-28", "12-29", "12-30", "12-31", "01-01", "01-02"]
    y-axis "USD" 930 --> 1060
    line [949.99, 949.99, 999.99, 999.99, 999.99, 979.99, 979.99, 979.99, 979.99, 979.99, 979.99, 999.99, 979.99, 979.99, 979.99, 999.99, 999.99, 999.99, 1019.99, 1034.99, 1034.99, 1034.99, 1045.00, 1031.88, 1034.99, 1032.30, 1034.99, 1034.99, 1034.99, 1034.99, 1034.99, 1034.99, 1034.99, 1019.99, 1045.00, 1045.00, 1045.00, 1019.99, 1019.99, 999.99, 999.99, 999.99, 1045.00, 1045.00, 1045.00, 1045.00, 1045.00, 1045.00, 1045.00]
```

#### RX 9070: cheapest new price over time

```mermaid
xychart-beta
    title "Lowest new RX 9070 price per day (USD)"
    x-axis ["11-15", "11-16", "11-17", "11-18", "11-19", "11-20", "11-21", "11-22", "11-23", "11-24", "11-25", "11-26", "11-27", "11-28", "11-29", "11-30", "12-01", "12-02", "12-03", "12-04", "12-05", "12-06", "12-07", "12-08", "12-09", "12-10", "12-11", "12-12", "12-13", "12-14", "12-15", "12-16", "12-17", "12-18", "12-19", "12-20", "12-21", "12-22", "12-23", "12-24", "12-25", "12-26", "12-27", "12-28", "12-29", "12-30", "12-31", "01-01", "01-02"]
    y-axis "USD" 710 --> 1040
    line [879.99, 879.99, 879.99, 879.99, 879.99, 879.99, 879.99, 879.99, 859.99, 859.99, 749.99, 859.99, 899.99, 899.99, 899.99, 899.99, 899.99, 899.99, 899.99, 899.99, 949.90, 949.90, 949.90, 949.90, 949.90, 949.90, 879.99, 879.99, 879.99, 879.99, 879.99, 879.99, 879.99, 879.99, 949.90, 949.90, 949.90, 949.90, 949.90, 749.99, 949.90, 949.90, 949.90, 949.90, 949.90, 949.99, 949.99, 949.99, 999.90]
```

#### RX 7900 XTX: cheapest new price over time

```mermaid
xychart-beta
    title "Lowest new RX 7900 XTX price per day (USD)"
    x-axis ["11-15", "11-16", "11-17", "11-18", "11-19", "11-20", "11-21", "11-22", "11-23", "11-24", "11-25", "11-26", "11-27", "11-28", "11-29", "11-30", "12-01", "12-02", "12-03", "12-04", "12-05", "12-06", "12-07", "12-08", "12-09", "12-10", "12-11", "12-12", "12-13", "12-14", "12-15", "12-16", "12-17", "12-18", "12-19", "12-20", "12-21", "12-22", "12-23", "12-24", "12-25", "12-26", "12-27", "12-28", "12-29", "12-30", "12-31", "01-01", "01-02"]
    y-axis "USD" 910 --> 2520
    line [1099.99, 1099.99, 1099.99, 1099.99, 1099.99, 1099.99, 1099.99, 1099.99, 1099.99, 1099.99, 1099.99, 2330.00, 2275.00, 2275.00, 2249.00, 2249.00, 2249.00, 2249.00, 2249.00, 2249.00, 2249.00, 2249.00, 2249.00, 2249.00, 2249.00, 2245.00, 2245.00, 2245.00, 2245.00, 1989.00, 1989.00, 1989.00, 1989.00, 1989.00, 1989.00, 1989.00, 1989.00, 1699.99, 1699.99, 1699.99, 1650.00, 1858.30, 1750.00, 1750.00, 1750.00, 1750.00, 2245.00, 2245.00, 2245.00]
```

#### RX 7900 XT: cheapest new price over time

```mermaid
xychart-beta
    title "Lowest new RX 7900 XT price per day (USD)"
    x-axis ["11-15", "11-16", "11-17", "11-18", "11-19", "11-20", "11-21", "11-22", "11-23", "11-24", "11-25", "11-26", "11-27", "11-28", "11-29", "11-30", "12-01", "12-02", "12-03", "12-04", "12-05", "12-06", "12-07", "12-08", "12-09", "12-10", "12-11", "12-12", "12-13", "12-14", "12-15", "12-16", "12-17"]
    y-axis "USD" 890 --> 980
    line [946.00, 946.00, 946.00, 946.00, 946.00, 946.00, 946.00, 946.00, 946.00, 946.00, 946.00, 946.00, 946.00, 946.00, 966.00, 966.00, 966.00, 966.00, 966.00, 966.00, 966.00, 966.00, 966.00, 966.00, 966.00, 966.00, 966.00, 966.00, 900.00, 900.00, 900.00, 900.00, 900.00]
```

</details>

#### Latest prices

| Model | Item | Spec | Store | Condition | Price | Change | As of | Basis | Link |
|---|---|---|---|---|--:|--:|---|---|---|
| RX 9070 XT | RX 9070 XT (XFX Swift Triple Fan HDMI) | 16GB GDDR6 | eBay | used | **$820.00** | new | 2026-11-20 | reported (videocardprices.com) | [link](https://www.ebay.com/itm/840143580053) |
| RX 9070 XT | RX 9070 XT (XFX Black) | 16GB GDDR6 | eBay | used | **$850.00** | new | 2026-11-19 | reported (videocardprices.com) | [link](https://www.ebay.com/itm/227620281550) |
| RX 9070 XT | RX 9070 XT (PowerColor Reaper) | 16GB GDDR6 | eBay | used | **$850.00** | — | 2026-12-21 | reported (videocardprices.com) | [link](https://www.ebay.com/itm/801050590033) |
| RX 9070 XT | RX 9070 XT (GIGABYTE Gaming OC) | 16GB GDDR6 | eBay | used | **$880.00 🔥** | 🔻 $19.99 | 2026-12-27 | reported (videocardprices.com) | [link](https://www.ebay.com/itm/206792317109) |
| RX 9070 XT | RX 9070 XT (GIGABYTE Gaming OC Windforce) | 16GB GDDR6 | eBay | used | **$880.00** | new | 2026-11-22 | reported (videocardprices.com) | [link](https://www.ebay.com/itm/206717711694) |
| RX 9070 XT | RX 9070 XT (PowerColor OC) | 16GB GDDR6 | eBay | used | **$899.00** | new | 2026-11-15 | reported (videocardprices.com) | [link](https://www.ebay.com/itm/168853292500) |
| RX 9070 XT | RX 9070 XT (XFX Quicksilver Triple Fan) | 16GB GDDR6 | eBay | used | **$900.00** | — | 2026-12-13 | reported (videocardprices.com) | [link](https://www.ebay.com/itm/377717947034) |
| RX 9070 XT | RX 9070 XT (SAPPHIRE PULSE) | 16GB GDDR6 | eBay | used | **$900.00** | new | 2026-12-26 | reported (videocardprices.com) | [link](https://www.ebay.com/itm/900196249668) |
| RX 9070 XT | RX 9070 XT (ASRock Steel Legend) | 16GB GDDR6 | eBay | used | **$920.00** | new | 2026-12-09 | reported (videocardprices.com) | [link](https://www.ebay.com/itm/880182403597) |
| RX 9070 XT | RX 9070 XT (XFX Swift White) | 16GB GDDR6 | eBay | used | **$925.00** | new | 2027-01-01 | reported (videocardprices.com) | [link](https://www.ebay.com/itm/377778765522) |
| RX 9070 XT | RX 9070 XT (ASRock Steel Legend Dark) | 16GB GDDR6 | eBay | used | **$928.00 🔥** | 🔻 $10.00 | 2026-12-04 | reported (videocardprices.com) | [link](https://www.ebay.com/itm/327482940515) |
| RX 9070 XT | RX 9070 XT (XFX Gaming) | 16GB GDDR6 | eBay | used | **$929.97** | — | 2026-11-26 | reported (videocardprices.com) | [link](https://www.ebay.com/itm/117519818319) |
| RX 9070 XT | RX 9070 XT (Gigabyte GAMING OC) | 16GB GDDR6 | eBay | used | **$929.99** | new | 2026-12-14 | reported (videocardprices.com) | [link](https://www.ebay.com/itm/137998943716) |
| RX 9070 XT | RX 9070 XT (GIGABYTE GAMING OC) | 16GB GDDR6 | eBay | used | **$949.95** | 🔺 $20.50 | 2026-12-23 | reported (videocardprices.com) | [link](https://www.ebay.com/itm/206784707277) |
| RX 9070 XT | RX 9070 XT (ASUS Prime OC) | 16GB GDDR6 | eBay | used | **$949.99** | 🔺 $70.99 | 2026-12-10 | reported (videocardprices.com) | [link](https://www.ebay.com/itm/801011906076) |
| RX 9070 XT | RX 9070 XT (ASUS PRIME OC) | 16GB GDDR6 | eBay | used | **$950.00** | new | 2026-12-24 | reported (videocardprices.com) | [link](https://www.ebay.com/itm/237268568385) |
| RX 9070 XT | RX 9070 XT (XFX Mercury OC Gaming) | 16GB GDDR6 | Newegg | new | **$979.99** | new | 2026-11-22 | reported (videocardprices.com) | [link](https://www.newegg.com/xfx-mercury-rx-97trgbbba-radeon-rx-9070-xt-16gb-graphics-card-triple-fans/p/N82E16814150923?item=N82E16814150923) |
| RX 9070 XT | RX 9070 XT (ASRock) | 16GB GDDR6 | eBay | used | **$995.00** | new | 2026-12-25 | reported (videocardprices.com) | [link](https://www.ebay.com/itm/960334456862) |
| RX 9070 XT | RX 9070 XT (ASRock Challenger) | 16GB GDDR6 | eBay | used | **$999.00** | — | 2026-12-31 | reported (videocardprices.com) | [link](https://www.ebay.com/itm/377709977421) |
| RX 9070 XT | RX 9070 XT (ASUS PRIME) | 16GB GDDR6 | eBay | used | **$999.00 🔥** | 🔻 $0.99 | 2027-01-02 | reported (videocardprices.com) | [link](https://www.ebay.com/itm/377646638106) |
| RX 9070 XT | RX 9070 XT (ASRock Steel Legend) | 16GB GDDR6 | Newegg | new | **$999.99** | — | 2026-12-26 | reported (videocardprices.com) | [link](https://www.newegg.com/asrock-steel-legend-rx9070xt-sl-16g-radeon-rx-9070-xt-16gb-graphics-card-triple-fans/p/N82E16814930136?item=N82E16814930136) |
| RX 9070 XT | RX 9070 XT (ASRock Challenger) | 16GB GDDR6 | Newegg | new | **$1,019.99** | — | 2026-12-23 | reported (videocardprices.com) | [link](https://www.newegg.com/asrock-challenger-rx9070xt-cl-16g-radeon-rx-9070-xt-16gb-graphics-card-triple-fans/p/N82E16814930145?item=N82E16814930145) |
| RX 9070 XT | RX 9070 XT (GIGABYTE Gaming) | 16GB GDDR6 | Newegg | new | **$1,034.99** | — | 2026-12-11 | reported (videocardprices.com) | [link](https://www.newegg.com/gigabyte-gv-r9070xtgaming-oc-16gd-radeon-rx-9070-xt-16gb-graphics-card-triple-fans/p/N82E16814932751?item=N82E16814932751) |
| RX 9070 XT | RX 9070 XT (ASUS PRIME) | 16GB GDDR6 | Newegg | new | **$1,045.00** | — | 2026-12-21 | reported (videocardprices.com) | [link](https://www.newegg.com/asus-prime-rx9070xt-o16g-radeon-rx-9070-xt-16gb-graphics-card-triple-fans/p/N82E16814126746?item=N82E16814126746) |
| RX 9070 XT | RX 9070 XT (ASUS PRIME OC) | 16GB GDDR6 | Newegg | new | **$1,045.00** | — | 2027-01-02 | reported (videocardprices.com) | [link](https://www.newegg.com/asus-prime-rx9070xt-o16g-radeon-rx-9070-xt-16gb-graphics-card-triple-fans/p/N82E16814126746?item=N82E16814126746) |
| RX 9070 XT | RX 9070 XT (ASUS Prime OC) | 16GB GDDR6 | Amazon | new | **$1,045.00** | — | 2027-01-02 | reported (videocardprices.com) | [link](https://www.amazon.com/dp/B0DRRMZDH6) |
| RX 9070 XT | RX 9070 XT (GIGABYTE Gaming OC) | 16GB GDDR6 | Amazon | new | **$1,049.99** | — | 2026-12-29 | reported (videocardprices.com) | [link](https://www.amazon.com/dp/B0DS2QG2KW) |
| RX 9070 XT | RX 9070 XT (XFX Swift Triple Fan Gaming) | 16GB GDDR6 | Amazon | new | **$1,059.99** | — | 2026-12-07 | reported (videocardprices.com) | [link](https://www.amazon.com/dp/B0DXLG4FJ3) |
| RX 9070 | RX 9070 (ASRock Challenger) | 16GB GDDR6 | Newegg | new | **$749.99** | — | 2026-12-24 | reported (videocardprices.com) | [link](https://www.newegg.com/asrock-challenger-rx9070-cl-16g-radeon-rx-9070-16gb-graphics-card-triple-fans/p/N82E16814930138?item=N82E16814930138) |
| RX 9070 | RX 9070 (Gigabyte Gaming OC) | 16GB GDDR6 | eBay | used | **$750.00** | new | 2026-12-04 | reported (videocardprices.com) | [link](https://www.ebay.com/itm/407407912661) |
| RX 9070 | RX 9070 (AsRock Challenger) | 16GB GDDR6 | eBay | used | **$790.00 🔥** | 🔻 $29.99 | 2026-12-23 | reported (videocardprices.com) | [link](https://www.ebay.com/itm/860251011915) |
| RX 9070 | RX 9070 (ASRock Challenger) | 16GB GDDR6 | eBay | used | **$825.00 🔥** | 🔻 $25.00 | 2026-12-13 | reported (videocardprices.com) | [link](https://www.ebay.com/itm/407428099752) |
| RX 9070 | RX 9070 (Hellhound) | 16GB GDDR6 | eBay | used | **$825.00** | — | 2026-12-26 | reported (videocardprices.com) | [link](https://www.ebay.com/itm/960270490045) |
| RX 9070 | RX 9070 (PowerColor RX HDMI/DP) | 16GB GDDR6 | eBay | used | **$840.00** | new | 2026-12-27 | reported (videocardprices.com) | [link](https://www.ebay.com/itm/237276897787) |
| RX 9070 | RX 9070 (ASRock Steel Legend) | 16GB GDDR6 | eBay | used | **$848.99** | new | 2026-11-15 | reported (videocardprices.com) | [link](https://www.ebay.com/itm/327453479284) |
| RX 9070 | RX 9070 (ASUS TUF Gaming) | 16GB GDDR6 | eBay | used | **$849.99** | — | 2026-12-21 | reported (videocardprices.com) | [link](https://www.ebay.com/itm/257899737398) |
| RX 9070 | RX 9070 (XFX Swift OC Triple Fan) | 16GB GDDR6 | eBay | used | **$850.00** | new | 2027-01-02 | reported (videocardprices.com) | [link](https://www.ebay.com/itm/138009030923) |
| RX 9070 | RX 9070 (ASRock CL Challenger) | 16GB GDDR6 | eBay | used | **$890.00** | — | 2027-01-01 | reported (videocardprices.com) | [link](https://www.ebay.com/itm/920280363904) |
| RX 9070 | RX 9070 (XFX Swift OC Triple Fan) | 16GB GDDR6 | Amazon | new | **$899.99** | — | 2026-12-03 | reported (videocardprices.com) | [link](https://www.amazon.com/dp/B0F1GFKD47) |
| RX 9070 | RX 9070 (GIGABYTE Gaming) | 16GB GDDR6 | Newegg | new | **$949.99** | — | 2026-12-21 | reported (videocardprices.com) | [link](https://www.newegg.com/gigabyte-gv-r9070gaming-oc-16gd-radeon-rx-9070-16gb-graphics-card-triple-fans/p/N82E16814932752?item=N82E16814932752) |
| RX 9070 | RX 9070 (GIGABYTE Gaming OC) | 16GB GDDR6 | Newegg | new | **$949.99** | — | 2027-01-01 | reported (videocardprices.com) | [link](https://www.newegg.com/gigabyte-gv-r9070gaming-oc-16gd-radeon-rx-9070-16gb-graphics-card-triple-fans/p/N82E16814932752?item=N82E16814932752) |
| RX 9070 | RX 9070 (ASRock Challenger OC) | 16GB GDDR6 | Amazon | new | **$999.90** | — | 2027-01-02 | reported (videocardprices.com) | [link](https://www.amazon.com/dp/B0DTTKCTRD) |
| RX 9070 | RX 9070 (ASUS PRIME) | 16GB GDDR6 | Newegg | new | **$1,019.99** | — | 2027-01-02 | reported (videocardprices.com) | [link](https://www.newegg.com/asus-prime-rx9070-o16g-radeon-rx-9070-16gb-graphics-card-triple-fans/p/N82E16814126748?item=N82E16814126748) |
| RX 7900 XTX | RX 7900 XTX (Sapphire NITRO+ Vapor-X Gaming) | 24GB GDDR6 | eBay | used | **$739.99** | — | 2026-12-21 | reported (videocardprices.com) | [link](https://www.ebay.com/itm/128256534586) |
| RX 7900 XTX | RX 7900 XTX (XFX Speedster MERC310 HDMI DP) | 24GB GDDR6 | eBay | used | **$950.00** | new | 2026-11-19 | reported (videocardprices.com) | [link](https://www.ebay.com/itm/800926620046) |
| RX 7900 XTX | RX 7900 XTX (Triple Fan) | 24GB GDDR6 | eBay | used | **$1,030.00** | new | 2026-12-22 | reported (videocardprices.com) | [link](https://www.ebay.com/itm/227671128814) |
| RX 7900 XTX | RX 7900 XTX (GIGABYTE AORUS ELITE) | 24GB GDDR6 | eBay | used | **$1,100.00** | new | 2026-12-16 | reported (videocardprices.com) | [link](https://www.ebay.com/itm/801042247226) |
| RX 7900 XTX | RX 7900 XTX (ASRock Taichi RGB) | 24GB GDDR6 | eBay | used | **$1,100.00** | new | 2026-12-17 | reported (videocardprices.com) | [link](https://www.ebay.com/itm/336944017155) |
| RX 7900 XTX | RX 7900 XTX (Gigabyte Gaming OC) | 24GB GDDR6 | eBay | used | **$1,140.00** | new | 2026-11-27 | reported (videocardprices.com) | [link](https://www.ebay.com/itm/287759454827) |
| RX 7900 XTX | RX 7900 XTX (ASRock Phantom Gaming OC) | 24GB GDDR6 | eBay | used | **$1,169.99 🔥** | 🔻 $80.01 | 2027-01-01 | reported (videocardprices.com) | [link](https://www.ebay.com/itm/377778336757) |
| RX 7900 XTX | RX 7900 XTX (GIGABYTE) | 24GB GDDR6 | eBay | used | **$1,199.00** | — | 2026-12-26 | reported (videocardprices.com) | [link](https://www.ebay.com/itm/287797503296) |
| RX 7900 XTX | RX 7900 XTX (ASROCK WHITE DESKTOP) | 24GB GDDR6 | eBay | used | **$1,199.99** | new | 2026-11-28 | reported (videocardprices.com) | [link](https://www.ebay.com/itm/168881347048) |
| RX 7900 XTX | RX 7900 XTX (XFX RGB HDMI/DP) | 24GB GDDR6 | eBay | used | **$1,200.00 🔥** | 🔻 $50.00 | 2026-11-25 | reported (videocardprices.com) | [link](https://www.ebay.com/itm/820380845536) |
| RX 7900 XTX | RX 7900 XTX (Sapphire Pulse) | 24GB GDDR6 | eBay | used | **$1,200.00** | new | 2026-12-14 | reported (videocardprices.com) | [link](https://www.ebay.com/itm/227659214086) |
| RX 7900 XTX | RX 7900 XTX (XFX Speedster MERC310 Black) | 24GB GDDR6 | eBay | used | **$1,209.99** | new | 2026-12-11 | reported (videocardprices.com) | [link](https://www.ebay.com/itm/801024785184) |
| RX 7900 XTX | RX 7900 XTX (Sapphire) | 24GB GDDR6 | eBay | used | **$1,250.00** | — | 2026-12-06 | reported (videocardprices.com) | [link](https://www.ebay.com/itm/880117406268) |
| RX 7900 XTX | RX 7900 XTX (ASRock Phantom Gaming Raytracing) | 24GB GDDR6 | eBay | used | **$1,250.00** | new | 2027-01-02 | reported (videocardprices.com) | [link](https://www.ebay.com/itm/860275804200) |
| RX 7900 XTX | RX 7900 XTX (SAPPHIRE PULSE GAMING OC) | 24GB GDDR6 | eBay | used | **$1,269.99 🔥** | 🔻 $29.01 | 2026-12-13 | reported (videocardprices.com) | [link](https://www.ebay.com/itm/267870363589) |
| RX 7900 XTX | RX 7900 XTX (PowerColor Red Devil Limited) | 24GB GDDR6 | eBay | used | **$1,295.00** | new | 2026-12-28 | reported (videocardprices.com) | [link](https://www.ebay.com/itm/307352926387) |
| RX 7900 XTX | RX 7900 XTX (ASRock Taichi White OC) | 24GB GDDR6 | eBay | used | **$1,299.00** | new | 2026-12-09 | reported (videocardprices.com) | [link](https://www.ebay.com/itm/880178871098) |
| RX 7900 XTX | RX 7900 XTX (ASRock Phantom Gaming PG) | 24GB GDDR6 | eBay | used | **$1,299.00** | new | 2026-12-27 | reported (videocardprices.com) | [link](https://www.ebay.com/itm/880227224010) |
| RX 7900 XTX | RX 7900 XTX (PowerColor Gaming) | 24GB GDDR6 | eBay | used | **$1,299.97** | new | 2026-11-26 | reported (videocardprices.com) | [link](https://www.ebay.com/itm/117538929102) |
| RX 7900 XTX | RX 7900 XTX (Sapphire Gaming) | 24GB GDDR6 | eBay | used | **$1,299.97** | new | 2026-11-29 | reported (videocardprices.com) | [link](https://www.ebay.com/itm/117538931841) |
| RX 7900 XTX | RX 7900 XTX (XFX Speedster MERC310 Black Gaming) | 24GB GDDR6 | eBay | used | **$1,299.99** | new | 2026-12-10 | reported (videocardprices.com) | [link](https://www.ebay.com/itm/126730355517) |
| RX 7900 XTX | RX 7900 XTX (PowerColor Hellhound OC) | 24GB GDDR6 | eBay | used | **$1,300.00** | — | 2026-12-08 | reported (videocardprices.com) | [link](https://www.ebay.com/itm/920215380696) |
| RX 7900 XTX | RX 7900 XTX (MSI Gaming Trio Classic) | 24GB GDDR6 | Amazon | new | **$1,989.00** | — | 2026-12-21 | reported (videocardprices.com) | [link](https://www.amazon.com/dp/B0BSN878GR) |
| RX 7900 XTX | RX 7900 XTX (ASRock Phantom Gaming OC) | 24GB GDDR6 | Amazon | new | **$2,245.00** | — | 2027-01-02 | reported (videocardprices.com) | [link](https://www.amazon.com/dp/B0F6YRGX5Z) |
| RX 7900 XT | RX 7900 XT | 20GB GDDR6 | Amazon | new | **$900.00** | — | 2026-12-17 | reported (gpudeals.net) | [link](https://www.amazon.com/dp/B0BMNGT8XM) |
| RX 7900 XT | RX 7900 XT | 20GB GDDR6 | eBay | used | **$940.00** | 🔻 $28.00 | 2026-12-12 | reported (gpudeals.net) | [link](https://www.ebay.com/itm/237242954939) |

<details>
<summary><b>AMD GPUs: price history</b></summary>

##### RX 7900 XT — Amazon (new)
Low $900.00 · High $966.00 · 33 entries

| Date | Price | Basis |
|---|--:|---|
| 2026-12-17 | [$900.00](https://www.amazon.com/dp/B0BMNGT8XM) | reported (gpudeals.net) |
| 2026-12-16 | [$900.00](https://www.amazon.com/dp/B0BMNGT8XM) | reported (gpudeals.net) |
| 2026-12-15 | [$900.00](https://www.amazon.com/dp/B0BMNGT8XM) | reported (gpudeals.net) |
| 2026-12-14 | [$900.00](https://www.amazon.com/dp/B0BMNGT8XM) | reported (gpudeals.net) |
| 2026-12-13 | [$900.00](https://www.amazon.com/dp/B0BMNGT8XM) | reported (gpudeals.net) |
| 2026-12-12 | [$966.00](https://www.amazon.com/dp/B0BMNGT8XM) | reported (gpudeals.net) |
| 2026-12-11 | [$966.00](https://www.amazon.com/dp/B0BMNGT8XM) | reported (gpudeals.net) |
| 2026-12-10 | [$966.00](https://www.amazon.com/dp/B0BMNGT8XM) | reported (gpudeals.net) |
| 2026-12-09 | [$966.00](https://www.amazon.com/dp/B0BMNGT8XM) | reported (gpudeals.net) |
| 2026-12-08 | [$966.00](https://www.amazon.com/dp/B0BMNGT8XM) | reported (gpudeals.net) |
| 2026-12-07 | [$966.00](https://www.amazon.com/dp/B0BMNGT8XM) | reported (gpudeals.net) |
| 2026-12-06 | [$966.00](https://www.amazon.com/dp/B0BMNGT8XM) | reported (gpudeals.net) |
| 2026-12-05 | [$966.00](https://www.amazon.com/dp/B0BMNGT8XM) | reported (gpudeals.net) |
| 2026-12-04 | [$966.00](https://www.amazon.com/dp/B0BMNGT8XM) | reported (gpudeals.net) |
| 2026-12-03 | [$966.00](https://www.amazon.com/dp/B0BMNGT8XM) | reported (gpudeals.net) |
| 2026-12-02 | [$966.00](https://www.amazon.com/dp/B0BMNGT8XM) | reported (gpudeals.net) |
| 2026-12-01 | [$966.00](https://www.amazon.com/dp/B0BMNGT8XM) | reported (gpudeals.net) |
| 2026-11-30 | [$966.00](https://www.amazon.com/dp/B0BMNGT8XM) | reported (gpudeals.net) |
| 2026-11-29 | [$966.00](https://www.amazon.com/dp/B0BMNGT8XM) | reported (gpudeals.net) |
| 2026-11-28 | [$946.00](https://www.amazon.com/dp/B0BMNGT8XM) | reported (gpudeals.net) |
| 2026-11-27 | [$946.00](https://www.amazon.com/dp/B0BMNGT8XM) | reported (gpudeals.net) |
| 2026-11-26 | [$946.00](https://www.amazon.com/dp/B0BMNGT8XM) | reported (gpudeals.net) |
| 2026-11-25 | [$946.00](https://www.amazon.com/dp/B0BMNGT8XM) | reported (gpudeals.net) |
| 2026-11-24 | [$946.00](https://www.amazon.com/dp/B0BMNGT8XM) | reported (gpudeals.net) |
| 2026-11-23 | [$946.00](https://www.amazon.com/dp/B0BMNGT8XM) | reported (gpudeals.net) |
| 2026-11-22 | [$946.00](https://www.amazon.com/dp/B0BMNGT8XM) | reported (gpudeals.net) |
| 2026-11-21 | [$946.00](https://www.amazon.com/dp/B0BMNGT8XM) | reported (gpudeals.net) |
| 2026-11-20 | [$946.00](https://www.amazon.com/dp/B0BMNGT8XM) | reported (gpudeals.net) |
| 2026-11-19 | [$946.00](https://www.amazon.com/dp/B0BMNGT8XM) | reported (gpudeals.net) |
| 2026-11-18 | [$946.00](https://www.amazon.com/dp/B0BMNGT8XM) | reported (gpudeals.net) |

##### RX 7900 XT — eBay (used)
Low $850.00 · High $986.00 · 28 entries

| Date | Price | Basis |
|---|--:|---|
| 2026-12-12 | [$940.00](https://www.ebay.com/itm/237242954939) | reported (gpudeals.net) |
| 2026-12-11 | [$968.00](https://www.ebay.com/itm/128104800925) | reported (gpudeals.net) |
| 2026-12-10 | [$979.00](https://www.ebay.com/itm/128104800925) | reported (gpudeals.net) |
| 2026-12-09 | [$870.00](https://www.ebay.com/itm/198855702772) | reported (gpudeals.net) |
| 2026-12-08 | [$977.00](https://www.ebay.com/itm/128104800925) | reported (gpudeals.net) |
| 2026-12-07 | [$973.00](https://www.ebay.com/itm/128104800925) | reported (gpudeals.net) |
| 2026-12-06 | [$900.00](https://www.ebay.com/itm/128235680681) | reported (gpudeals.net) |
| 2026-12-05 | [$900.00](https://www.ebay.com/itm/960269524708) | reported (gpudeals.net) |
| 2026-12-04 | [$850.00](https://www.ebay.com/itm/237210027783) | reported (gpudeals.net) |
| 2026-12-03 | [$850.00](https://www.ebay.com/itm/237210027783) | reported (gpudeals.net) |
| 2026-12-02 | [$850.00](https://www.ebay.com/itm/237210027783) | reported (gpudeals.net) |
| 2026-12-01 | [$850.00](https://www.ebay.com/itm/237210027783) | reported (gpudeals.net) |
| 2026-11-30 | [$850.00](https://www.ebay.com/itm/237210027783) | reported (gpudeals.net) |
| 2026-11-29 | [$850.00](https://www.ebay.com/itm/237210027783) | reported (gpudeals.net) |
| 2026-11-28 | [$850.00](https://www.ebay.com/itm/237210027783) | reported (gpudeals.net) |
| 2026-11-27 | [$850.00](https://www.ebay.com/itm/237210027783) | reported (gpudeals.net) |
| 2026-11-26 | [$885.00](https://www.ebay.com/itm/198821080561) | reported (gpudeals.net) |
| 2026-11-25 | [$885.00](https://www.ebay.com/itm/198821080561) | reported (gpudeals.net) |
| 2026-11-24 | [$980.00](https://www.ebay.com/itm/128104800925) | reported (gpudeals.net) |
| 2026-11-23 | [$986.00](https://www.ebay.com/itm/128104800925) | reported (gpudeals.net) |
| 2026-11-22 | [$970.00](https://www.ebay.com/itm/407201083826) | reported (gpudeals.net) |
| 2026-11-21 | [$970.00](https://www.ebay.com/itm/407201083826) | reported (gpudeals.net) |
| 2026-11-20 | [$970.00](https://www.ebay.com/itm/407201083826) | reported (gpudeals.net) |
| 2026-11-19 | [$875.00](https://www.ebay.com/itm/198803765805) | reported (gpudeals.net) |
| 2026-11-18 | [$970.00](https://www.ebay.com/itm/407201083826) | reported (gpudeals.net) |
| 2026-11-17 | [$970.00](https://www.ebay.com/itm/407201083826) | reported (gpudeals.net) |
| 2026-11-16 | [$900.00](https://www.ebay.com/itm/960194484387) | reported (gpudeals.net) |
| 2026-11-15 | [$900.00](https://www.ebay.com/itm/960194484387) | reported (gpudeals.net) |

##### RX 7900 XTX (ASROCK WHITE DESKTOP) — eBay (used)
Low $1,199.99 · High $1,199.99 · 1 entry

| Date | Price | Basis |
|---|--:|---|
| 2026-11-28 | [$1,199.99](https://www.ebay.com/itm/168881347048) | reported (videocardprices.com) |

##### RX 7900 XTX (ASRock Phantom Gaming OC) — Amazon (new)
Low $1,099.99 · High $2,330.00 · 41 entries

| Date | Price | Basis |
|---|--:|---|
| 2027-01-02 | [$2,245.00](https://www.amazon.com/dp/B0F6YRGX5Z) | reported (videocardprices.com) |
| 2027-01-01 | [$2,245.00](https://www.amazon.com/dp/B0F6YRGX5Z) | reported (videocardprices.com) |
| 2026-12-31 | [$2,245.00](https://www.amazon.com/dp/B0F6YRGX5Z) | reported (videocardprices.com) |
| 2026-12-30 | [$1,750.00](https://www.amazon.com/dp/B0BTPK5J68) | reported (videocardprices.com) |
| 2026-12-29 | [$1,750.00](https://www.amazon.com/dp/B0BTPK5J68) | reported (videocardprices.com) |
| 2026-12-28 | [$1,750.00](https://www.amazon.com/dp/B0BTPK5J68) | reported (videocardprices.com) |
| 2026-12-27 | [$1,750.00](https://www.amazon.com/dp/B0BTPK5J68) | reported (videocardprices.com) |
| 2026-12-26 | [$1,858.30](https://www.amazon.com/dp/B0BTPK5J68) | reported (videocardprices.com) |
| 2026-12-25 | [$1,650.00](https://www.amazon.com/dp/B0BTPK5J68) | reported (videocardprices.com) |
| 2026-12-24 | [$1,699.99](https://www.amazon.com/dp/B0BTPK5J68) | reported (videocardprices.com) |
| 2026-12-23 | [$1,699.99](https://www.amazon.com/dp/B0BTPK5J68) | reported (videocardprices.com) |
| 2026-12-22 | [$1,699.99](https://www.amazon.com/dp/B0BTPK5J68) | reported (videocardprices.com) |
| 2026-12-13 | [$2,245.00](https://www.amazon.com/dp/B0F6YRGX5Z) | reported (videocardprices.com) |
| 2026-12-12 | [$2,245.00](https://www.amazon.com/dp/B0F6YRGX5Z) | reported (videocardprices.com) |
| 2026-12-11 | [$2,245.00](https://www.amazon.com/dp/B0F6YRGX5Z) | reported (videocardprices.com) |
| 2026-12-10 | [$2,245.00](https://www.amazon.com/dp/B0F6YRGX5Z) | reported (videocardprices.com) |
| 2026-12-09 | [$2,249.00](https://www.amazon.com/dp/B0F6YRGX5Z) | reported (videocardprices.com) |
| 2026-12-08 | [$2,249.00](https://www.amazon.com/dp/B0F6YRGX5Z) | reported (videocardprices.com) |
| 2026-12-07 | [$2,249.00](https://www.amazon.com/dp/B0F6YRGX5Z) | reported (videocardprices.com) |
| 2026-12-06 | [$2,249.00](https://www.amazon.com/dp/B0F6YRGX5Z) | reported (videocardprices.com) |
| 2026-12-05 | [$2,249.00](https://www.amazon.com/dp/B0F6YRGX5Z) | reported (videocardprices.com) |
| 2026-12-04 | [$2,249.00](https://www.amazon.com/dp/B0F6YRGX5Z) | reported (videocardprices.com) |
| 2026-12-03 | [$2,249.00](https://www.amazon.com/dp/B0F6YRGX5Z) | reported (videocardprices.com) |
| 2026-12-02 | [$2,249.00](https://www.amazon.com/dp/B0F6YRGX5Z) | reported (videocardprices.com) |
| 2026-12-01 | [$2,249.00](https://www.amazon.com/dp/B0F6YRGX5Z) | reported (videocardprices.com) |
| 2026-11-30 | [$2,249.00](https://www.amazon.com/dp/B0F6YRGX5Z) | reported (videocardprices.com) |
| 2026-11-29 | [$2,249.00](https://www.amazon.com/dp/B0F6YRGX5Z) | reported (videocardprices.com) |
| 2026-11-28 | [$2,275.00](https://www.amazon.com/dp/B0F6YRGX5Z) | reported (videocardprices.com) |
| 2026-11-27 | [$2,275.00](https://www.amazon.com/dp/B0F6YRGX5Z) | reported (videocardprices.com) |
| 2026-11-26 | [$2,330.00](https://www.amazon.com/dp/B0F6YRGX5Z) | reported (videocardprices.com) |

##### RX 7900 XTX (ASRock Phantom Gaming OC) — eBay (used)
Low $1,169.99 · High $1,250.00 · 7 entries

| Date | Price | Basis |
|---|--:|---|
| 2027-01-01 | [$1,169.99](https://www.ebay.com/itm/377778336757) | reported (videocardprices.com) |
| 2026-12-31 | [$1,250.00](https://www.ebay.com/itm/227664674593) | reported (videocardprices.com) |
| 2026-12-30 | [$1,250.00](https://www.ebay.com/itm/227664674593) | reported (videocardprices.com) |
| 2026-12-29 | [$1,250.00](https://www.ebay.com/itm/227664674593) | reported (videocardprices.com) |
| 2026-12-02 | [$1,199.99](https://www.ebay.com/itm/206734074515) | reported (videocardprices.com) |
| 2026-12-01 | [$1,199.99](https://www.ebay.com/itm/206734074515) | reported (videocardprices.com) |
| 2026-11-30 | [$1,199.99](https://www.ebay.com/itm/206734074515) | reported (videocardprices.com) |

##### RX 7900 XTX (ASRock Phantom Gaming PG) — eBay (used)
Low $1,299.00 · High $1,299.00 · 1 entry

| Date | Price | Basis |
|---|--:|---|
| 2026-12-27 | [$1,299.00](https://www.ebay.com/itm/880227224010) | reported (videocardprices.com) |

##### RX 7900 XTX (ASRock Phantom Gaming Raytracing) — eBay (used)
Low $1,250.00 · High $1,250.00 · 1 entry

| Date | Price | Basis |
|---|--:|---|
| 2027-01-02 | [$1,250.00](https://www.ebay.com/itm/860275804200) | reported (videocardprices.com) |

##### RX 7900 XTX (ASRock Taichi RGB) — eBay (used)
Low $1,100.00 · High $1,100.00 · 1 entry

| Date | Price | Basis |
|---|--:|---|
| 2026-12-17 | [$1,100.00](https://www.ebay.com/itm/336944017155) | reported (videocardprices.com) |

##### RX 7900 XTX (ASRock Taichi White OC) — eBay (used)
Low $1,299.00 · High $1,299.00 · 1 entry

| Date | Price | Basis |
|---|--:|---|
| 2026-12-09 | [$1,299.00](https://www.ebay.com/itm/880178871098) | reported (videocardprices.com) |

##### RX 7900 XTX (GIGABYTE AORUS ELITE) — eBay (used)
Low $1,100.00 · High $1,100.00 · 1 entry

| Date | Price | Basis |
|---|--:|---|
| 2026-12-16 | [$1,100.00](https://www.ebay.com/itm/801042247226) | reported (videocardprices.com) |

##### RX 7900 XTX (GIGABYTE) — eBay (used)
Low $1,199.00 · High $1,199.00 · 5 entries

| Date | Price | Basis |
|---|--:|---|
| 2026-12-26 | [$1,199.00](https://www.ebay.com/itm/287797503296) | reported (videocardprices.com) |
| 2026-12-25 | [$1,199.00](https://www.ebay.com/itm/287797503296) | reported (videocardprices.com) |
| 2026-12-24 | [$1,199.00](https://www.ebay.com/itm/287797503296) | reported (videocardprices.com) |
| 2026-12-23 | [$1,199.00](https://www.ebay.com/itm/287797503296) | reported (videocardprices.com) |
| 2026-12-15 | [$1,199.00](https://www.ebay.com/itm/287797503296) | reported (videocardprices.com) |

##### RX 7900 XTX (Gigabyte Gaming OC) — eBay (used)
Low $1,140.00 · High $1,140.00 · 1 entry

| Date | Price | Basis |
|---|--:|---|
| 2026-11-27 | [$1,140.00](https://www.ebay.com/itm/287759454827) | reported (videocardprices.com) |

##### RX 7900 XTX (MSI Gaming Trio Classic) — Amazon (new)
Low $1,989.00 · High $1,989.00 · 8 entries

| Date | Price | Basis |
|---|--:|---|
| 2026-12-21 | [$1,989.00](https://www.amazon.com/dp/B0BSN878GR) | reported (videocardprices.com) |
| 2026-12-20 | [$1,989.00](https://www.amazon.com/dp/B0BSN878GR) | reported (videocardprices.com) |
| 2026-12-19 | [$1,989.00](https://www.amazon.com/dp/B0BSN878GR) | reported (videocardprices.com) |
| 2026-12-18 | [$1,989.00](https://www.amazon.com/dp/B0BSN878GR) | reported (videocardprices.com) |
| 2026-12-17 | [$1,989.00](https://www.amazon.com/dp/B0BSN878GR) | reported (videocardprices.com) |
| 2026-12-16 | [$1,989.00](https://www.amazon.com/dp/B0BSN878GR) | reported (videocardprices.com) |
| 2026-12-15 | [$1,989.00](https://www.amazon.com/dp/B0BSN878GR) | reported (videocardprices.com) |
| 2026-12-14 | [$1,989.00](https://www.amazon.com/dp/B0BSN878GR) | reported (videocardprices.com) |

##### RX 7900 XTX (PowerColor Gaming) — eBay (used)
Low $1,299.97 · High $1,299.97 · 1 entry

| Date | Price | Basis |
|---|--:|---|
| 2026-11-26 | [$1,299.97](https://www.ebay.com/itm/117538929102) | reported (videocardprices.com) |

##### RX 7900 XTX (PowerColor Hellhound OC) — eBay (used)
Low $1,300.00 · High $1,300.00 · 2 entries

| Date | Price | Basis |
|---|--:|---|
| 2026-12-08 | [$1,300.00](https://www.ebay.com/itm/920215380696) | reported (videocardprices.com) |
| 2026-12-07 | [$1,300.00](https://www.ebay.com/itm/920215380696) | reported (videocardprices.com) |

##### RX 7900 XTX (PowerColor Red Devil Limited) — eBay (used)
Low $1,295.00 · High $1,295.00 · 1 entry

| Date | Price | Basis |
|---|--:|---|
| 2026-12-28 | [$1,295.00](https://www.ebay.com/itm/307352926387) | reported (videocardprices.com) |

##### RX 7900 XTX (SAPPHIRE PULSE GAMING OC) — eBay (used)
Low $1,269.99 · High $1,299.00 · 2 entries

| Date | Price | Basis |
|---|--:|---|
| 2026-12-13 | [$1,269.99](https://www.ebay.com/itm/267870363589) | reported (videocardprices.com) |
| 2026-12-12 | [$1,299.00](https://www.ebay.com/itm/327500333618) | reported (videocardprices.com) |

##### RX 7900 XTX (Sapphire Gaming) — eBay (used)
Low $1,299.97 · High $1,299.97 · 1 entry

| Date | Price | Basis |
|---|--:|---|
| 2026-11-29 | [$1,299.97](https://www.ebay.com/itm/117538931841) | reported (videocardprices.com) |

##### RX 7900 XTX (Sapphire NITRO+ Vapor-X Gaming) — eBay (used)
Low $699.99 · High $739.99 · 4 entries

| Date | Price | Basis |
|---|--:|---|
| 2026-12-21 | [$739.99](https://www.ebay.com/itm/128256534586) | reported (videocardprices.com) |
| 2026-12-20 | [$739.99](https://www.ebay.com/itm/128256534586) | reported (videocardprices.com) |
| 2026-12-19 | [$739.99](https://www.ebay.com/itm/128256534586) | reported (videocardprices.com) |
| 2026-12-18 | [$699.99](https://www.ebay.com/itm/377741604046) | reported (videocardprices.com) |

##### RX 7900 XTX (Sapphire Pulse) — eBay (used)
Low $1,200.00 · High $1,200.00 · 1 entry

| Date | Price | Basis |
|---|--:|---|
| 2026-12-14 | [$1,200.00](https://www.ebay.com/itm/227659214086) | reported (videocardprices.com) |

##### RX 7900 XTX (Sapphire) — eBay (used)
Low $1,250.00 · High $1,250.00 · 4 entries

| Date | Price | Basis |
|---|--:|---|
| 2026-12-06 | [$1,250.00](https://www.ebay.com/itm/880117406268) | reported (videocardprices.com) |
| 2026-12-05 | [$1,250.00](https://www.ebay.com/itm/880117406268) | reported (videocardprices.com) |
| 2026-12-04 | [$1,250.00](https://www.ebay.com/itm/880117406268) | reported (videocardprices.com) |
| 2026-12-03 | [$1,250.00](https://www.ebay.com/itm/880117406268) | reported (videocardprices.com) |

##### RX 7900 XTX (Triple Fan) — eBay (used)
Low $1,030.00 · High $1,030.00 · 1 entry

| Date | Price | Basis |
|---|--:|---|
| 2026-12-22 | [$1,030.00](https://www.ebay.com/itm/227671128814) | reported (videocardprices.com) |

##### RX 7900 XTX (XFX RGB HDMI/DP) — eBay (used)
Low $1,200.00 · High $1,250.00 · 2 entries

| Date | Price | Basis |
|---|--:|---|
| 2026-11-25 | [$1,200.00](https://www.ebay.com/itm/820380845536) | reported (videocardprices.com) |
| 2026-11-24 | [$1,250.00](https://www.ebay.com/itm/820380845536) | reported (videocardprices.com) |

##### RX 7900 XTX (XFX Speedster MERC310 Black Gaming) — eBay (used)
Low $1,299.99 · High $1,299.99 · 1 entry

| Date | Price | Basis |
|---|--:|---|
| 2026-12-10 | [$1,299.99](https://www.ebay.com/itm/126730355517) | reported (videocardprices.com) |

##### RX 7900 XTX (XFX Speedster MERC310 Black) — eBay (used)
Low $1,209.99 · High $1,209.99 · 1 entry

| Date | Price | Basis |
|---|--:|---|
| 2026-12-11 | [$1,209.99](https://www.ebay.com/itm/801024785184) | reported (videocardprices.com) |

##### RX 7900 XTX (XFX Speedster MERC310 HDMI DP) — eBay (used)
Low $950.00 · High $950.00 · 1 entry

| Date | Price | Basis |
|---|--:|---|
| 2026-11-19 | [$950.00](https://www.ebay.com/itm/800926620046) | reported (videocardprices.com) |

##### RX 9070 (ASRock CL Challenger) — eBay (used)
Low $890.00 · High $890.00 · 5 entries

| Date | Price | Basis |
|---|--:|---|
| 2027-01-01 | [$890.00](https://www.ebay.com/itm/920280363904) | reported (videocardprices.com) |
| 2026-12-31 | [$890.00](https://www.ebay.com/itm/920280363904) | reported (videocardprices.com) |
| 2026-12-30 | [$890.00](https://www.ebay.com/itm/920280363904) | reported (videocardprices.com) |
| 2026-12-29 | [$890.00](https://www.ebay.com/itm/920280363904) | reported (videocardprices.com) |
| 2026-12-28 | [$890.00](https://www.ebay.com/itm/920280363904) | reported (videocardprices.com) |

##### RX 9070 (ASRock Challenger OC) — Amazon (new)
Low $949.90 · High $999.90 · 30 entries

| Date | Price | Basis |
|---|--:|---|
| 2027-01-02 | [$999.90](https://www.amazon.com/dp/B0DTTKCTRD) | reported (videocardprices.com) |
| 2027-01-01 | [$999.90](https://www.amazon.com/dp/B0DTTKCTRD) | reported (videocardprices.com) |
| 2026-12-31 | [$999.90](https://www.amazon.com/dp/B0DTTKCTRD) | reported (videocardprices.com) |
| 2026-12-30 | [$999.90](https://www.amazon.com/dp/B0DTTKCTRD) | reported (videocardprices.com) |
| 2026-12-29 | [$949.90](https://www.amazon.com/dp/B0DTTKCTRD) | reported (videocardprices.com) |
| 2026-12-28 | [$949.90](https://www.amazon.com/dp/B0DTTKCTRD) | reported (videocardprices.com) |
| 2026-12-27 | [$949.90](https://www.amazon.com/dp/B0DTTKCTRD) | reported (videocardprices.com) |
| 2026-12-26 | [$949.90](https://www.amazon.com/dp/B0DTTKCTRD) | reported (videocardprices.com) |
| 2026-12-25 | [$949.90](https://www.amazon.com/dp/B0DTTKCTRD) | reported (videocardprices.com) |
| 2026-12-24 | [$949.90](https://www.amazon.com/dp/B0DTTKCTRD) | reported (videocardprices.com) |
| 2026-12-23 | [$949.90](https://www.amazon.com/dp/B0DTTKCTRD) | reported (videocardprices.com) |
| 2026-12-22 | [$949.90](https://www.amazon.com/dp/B0DTTKCTRD) | reported (videocardprices.com) |
| 2026-12-21 | [$949.90](https://www.amazon.com/dp/B0DTTKCTRD) | reported (videocardprices.com) |
| 2026-12-20 | [$949.90](https://www.amazon.com/dp/B0DTTKCTRD) | reported (videocardprices.com) |
| 2026-12-19 | [$949.90](https://www.amazon.com/dp/B0DTTKCTRD) | reported (videocardprices.com) |
| 2026-12-18 | [$949.90](https://www.amazon.com/dp/B0DTTKCTRD) | reported (videocardprices.com) |
| 2026-12-17 | [$949.90](https://www.amazon.com/dp/B0DTTKCTRD) | reported (videocardprices.com) |
| 2026-12-16 | [$949.90](https://www.amazon.com/dp/B0DTTKCTRD) | reported (videocardprices.com) |
| 2026-12-15 | [$949.90](https://www.amazon.com/dp/B0DTTKCTRD) | reported (videocardprices.com) |
| 2026-12-14 | [$949.90](https://www.amazon.com/dp/B0DTTKCTRD) | reported (videocardprices.com) |
| 2026-12-13 | [$949.90](https://www.amazon.com/dp/B0DTTKCTRD) | reported (videocardprices.com) |
| 2026-12-12 | [$949.90](https://www.amazon.com/dp/B0DTTKCTRD) | reported (videocardprices.com) |
| 2026-12-11 | [$949.90](https://www.amazon.com/dp/B0DTTKCTRD) | reported (videocardprices.com) |
| 2026-12-10 | [$949.90](https://www.amazon.com/dp/B0DTTKCTRD) | reported (videocardprices.com) |
| 2026-12-09 | [$949.90](https://www.amazon.com/dp/B0DTTKCTRD) | reported (videocardprices.com) |
| 2026-12-08 | [$949.90](https://www.amazon.com/dp/B0DTTKCTRD) | reported (videocardprices.com) |
| 2026-12-07 | [$949.90](https://www.amazon.com/dp/B0DTTKCTRD) | reported (videocardprices.com) |
| 2026-12-06 | [$949.90](https://www.amazon.com/dp/B0DTTKCTRD) | reported (videocardprices.com) |
| 2026-12-05 | [$949.90](https://www.amazon.com/dp/B0DTTKCTRD) | reported (videocardprices.com) |
| 2026-12-04 | [$949.90](https://www.amazon.com/dp/B0DTTKCTRD) | reported (videocardprices.com) |

##### RX 9070 (ASRock Challenger) — Newegg (new)
Low $749.99 · High $749.99 · 2 entries

| Date | Price | Basis |
|---|--:|---|
| 2026-12-24 | [$749.99](https://www.newegg.com/asrock-challenger-rx9070-cl-16g-radeon-rx-9070-16gb-graphics-card-triple-fans/p/N82E16814930138?item=N82E16814930138) | reported (videocardprices.com) |
| 2026-11-25 | [$749.99](https://www.newegg.com/asrock-challenger-rx9070-cl-16g-radeon-rx-9070-16gb-graphics-card-triple-fans/p/N82E16814930138?item=N82E16814930138) | reported (videocardprices.com) |

##### RX 9070 (ASRock Challenger) — eBay (used)
Low $825.00 · High $850.00 · 11 entries

| Date | Price | Basis |
|---|--:|---|
| 2026-12-13 | [$825.00](https://www.ebay.com/itm/407428099752) | reported (videocardprices.com) |
| 2026-12-02 | [$850.00](https://www.ebay.com/itm/920173064953) | reported (videocardprices.com) |
| 2026-12-01 | [$850.00](https://www.ebay.com/itm/920173064953) | reported (videocardprices.com) |
| 2026-11-30 | [$850.00](https://www.ebay.com/itm/920173064953) | reported (videocardprices.com) |
| 2026-11-29 | [$850.00](https://www.ebay.com/itm/920173064953) | reported (videocardprices.com) |
| 2026-11-28 | [$850.00](https://www.ebay.com/itm/920173064953) | reported (videocardprices.com) |
| 2026-11-27 | [$850.00](https://www.ebay.com/itm/920173064953) | reported (videocardprices.com) |
| 2026-11-26 | [$850.00](https://www.ebay.com/itm/920173064953) | reported (videocardprices.com) |
| 2026-11-25 | [$850.00](https://www.ebay.com/itm/920173064953) | reported (videocardprices.com) |
| 2026-11-24 | [$850.00](https://www.ebay.com/itm/920173064953) | reported (videocardprices.com) |
| 2026-11-23 | [$850.00](https://www.ebay.com/itm/920173064953) | reported (videocardprices.com) |

##### RX 9070 (ASRock Steel Legend) — eBay (used)
Low $848.99 · High $848.99 · 1 entry

| Date | Price | Basis |
|---|--:|---|
| 2026-11-15 | [$848.99](https://www.ebay.com/itm/327453479284) | reported (videocardprices.com) |

##### RX 9070 (ASUS PRIME) — Newegg (new)
Low $1,019.99 · High $1,019.99 · 3 entries

| Date | Price | Basis |
|---|--:|---|
| 2027-01-02 | [$1,019.99](https://www.newegg.com/asus-prime-rx9070-o16g-radeon-rx-9070-16gb-graphics-card-triple-fans/p/N82E16814126748?item=N82E16814126748) | reported (videocardprices.com) |
| 2026-12-10 | [$1,019.99](https://www.newegg.com/asus-prime-rx9070-o16g-radeon-rx-9070-16gb-graphics-card-triple-fans/p/N82E16814126748?item=N82E16814126748) | reported (videocardprices.com) |
| 2026-12-09 | [$1,019.99](https://www.newegg.com/asus-prime-rx9070-o16g-radeon-rx-9070-16gb-graphics-card-triple-fans/p/N82E16814126748?item=N82E16814126748) | reported (videocardprices.com) |

##### RX 9070 (ASUS TUF Gaming) — eBay (used)
Low $849.99 · High $849.99 · 5 entries

| Date | Price | Basis |
|---|--:|---|
| 2026-12-21 | [$849.99](https://www.ebay.com/itm/257899737398) | reported (videocardprices.com) |
| 2026-12-20 | [$849.99](https://www.ebay.com/itm/257899737398) | reported (videocardprices.com) |
| 2026-12-19 | [$849.99](https://www.ebay.com/itm/257899737398) | reported (videocardprices.com) |
| 2026-12-18 | [$849.99](https://www.ebay.com/itm/257899737398) | reported (videocardprices.com) |
| 2026-12-17 | [$849.99](https://www.ebay.com/itm/257899737398) | reported (videocardprices.com) |

##### RX 9070 (AsRock Challenger) — eBay (used)
Low $790.00 · High $830.00 · 9 entries

| Date | Price | Basis |
|---|--:|---|
| 2026-12-23 | [$790.00](https://www.ebay.com/itm/860251011915) | reported (videocardprices.com) |
| 2026-12-11 | [$819.99](https://www.ebay.com/itm/407419993611) | reported (videocardprices.com) |
| 2026-11-22 | [$800.00](https://www.ebay.com/itm/267843983228) | reported (videocardprices.com) |
| 2026-11-21 | [$800.00](https://www.ebay.com/itm/267843983228) | reported (videocardprices.com) |
| 2026-11-20 | [$800.00](https://www.ebay.com/itm/267843983228) | reported (videocardprices.com) |
| 2026-11-19 | [$800.00](https://www.ebay.com/itm/267843983228) | reported (videocardprices.com) |
| 2026-11-18 | [$800.00](https://www.ebay.com/itm/267843983228) | reported (videocardprices.com) |
| 2026-11-17 | [$830.00](https://www.ebay.com/itm/267843983228) | reported (videocardprices.com) |
| 2026-11-16 | [$830.00](https://www.ebay.com/itm/267843983228) | reported (videocardprices.com) |

##### RX 9070 (GIGABYTE Gaming OC) — Newegg (new)
Low $949.99 · High $949.99 · 10 entries

| Date | Price | Basis |
|---|--:|---|
| 2027-01-01 | [$949.99](https://www.newegg.com/gigabyte-gv-r9070gaming-oc-16gd-radeon-rx-9070-16gb-graphics-card-triple-fans/p/N82E16814932752?item=N82E16814932752) | reported (videocardprices.com) |
| 2026-12-31 | [$949.99](https://www.newegg.com/gigabyte-gv-r9070gaming-oc-16gd-radeon-rx-9070-16gb-graphics-card-triple-fans/p/N82E16814932752?item=N82E16814932752) | reported (videocardprices.com) |
| 2026-12-30 | [$949.99](https://www.newegg.com/gigabyte-gv-r9070gaming-oc-16gd-radeon-rx-9070-16gb-graphics-card-triple-fans/p/N82E16814932752?item=N82E16814932752) | reported (videocardprices.com) |
| 2026-12-29 | [$949.99](https://www.newegg.com/gigabyte-gv-r9070gaming-oc-16gd-radeon-rx-9070-16gb-graphics-card-triple-fans/p/N82E16814932752?item=N82E16814932752) | reported (videocardprices.com) |
| 2026-12-28 | [$949.99](https://www.newegg.com/gigabyte-gv-r9070gaming-oc-16gd-radeon-rx-9070-16gb-graphics-card-triple-fans/p/N82E16814932752?item=N82E16814932752) | reported (videocardprices.com) |
| 2026-12-27 | [$949.99](https://www.newegg.com/gigabyte-gv-r9070gaming-oc-16gd-radeon-rx-9070-16gb-graphics-card-triple-fans/p/N82E16814932752?item=N82E16814932752) | reported (videocardprices.com) |
| 2026-12-26 | [$949.99](https://www.newegg.com/gigabyte-gv-r9070gaming-oc-16gd-radeon-rx-9070-16gb-graphics-card-triple-fans/p/N82E16814932752?item=N82E16814932752) | reported (videocardprices.com) |
| 2026-12-25 | [$949.99](https://www.newegg.com/gigabyte-gv-r9070gaming-oc-16gd-radeon-rx-9070-16gb-graphics-card-triple-fans/p/N82E16814932752?item=N82E16814932752) | reported (videocardprices.com) |
| 2026-12-23 | [$949.99](https://www.newegg.com/gigabyte-gv-r9070gaming-oc-16gd-radeon-rx-9070-16gb-graphics-card-triple-fans/p/N82E16814932752?item=N82E16814932752) | reported (videocardprices.com) |
| 2026-12-22 | [$949.99](https://www.newegg.com/gigabyte-gv-r9070gaming-oc-16gd-radeon-rx-9070-16gb-graphics-card-triple-fans/p/N82E16814932752?item=N82E16814932752) | reported (videocardprices.com) |

##### RX 9070 (GIGABYTE Gaming) — Newegg (new)
Low $879.99 · High $949.99 · 23 entries

| Date | Price | Basis |
|---|--:|---|
| 2026-12-21 | [$949.99](https://www.newegg.com/gigabyte-gv-r9070gaming-oc-16gd-radeon-rx-9070-16gb-graphics-card-triple-fans/p/N82E16814932752?item=N82E16814932752) | reported (videocardprices.com) |
| 2026-12-20 | [$949.99](https://www.newegg.com/gigabyte-gv-r9070gaming-oc-16gd-radeon-rx-9070-16gb-graphics-card-triple-fans/p/N82E16814932752?item=N82E16814932752) | reported (videocardprices.com) |
| 2026-12-19 | [$949.99](https://www.newegg.com/gigabyte-gv-r9070gaming-oc-16gd-radeon-rx-9070-16gb-graphics-card-triple-fans/p/N82E16814932752?item=N82E16814932752) | reported (videocardprices.com) |
| 2026-12-18 | [$879.99](https://www.newegg.com/gigabyte-gv-r9070gaming-oc-16gd-radeon-rx-9070-16gb-graphics-card-triple-fans/p/N82E16814932752?item=N82E16814932752) | reported (videocardprices.com) |
| 2026-12-17 | [$879.99](https://www.newegg.com/gigabyte-gv-r9070gaming-oc-16gd-radeon-rx-9070-16gb-graphics-card-triple-fans/p/N82E16814932752?item=N82E16814932752) | reported (videocardprices.com) |
| 2026-12-16 | [$879.99](https://www.newegg.com/gigabyte-gv-r9070gaming-oc-16gd-radeon-rx-9070-16gb-graphics-card-triple-fans/p/N82E16814932752?item=N82E16814932752) | reported (videocardprices.com) |
| 2026-12-15 | [$879.99](https://www.newegg.com/gigabyte-gv-r9070gaming-oc-16gd-radeon-rx-9070-16gb-graphics-card-triple-fans/p/N82E16814932752?item=N82E16814932752) | reported (videocardprices.com) |
| 2026-12-14 | [$879.99](https://www.newegg.com/gigabyte-gv-r9070gaming-oc-16gd-radeon-rx-9070-16gb-graphics-card-triple-fans/p/N82E16814932752?item=N82E16814932752) | reported (videocardprices.com) |
| 2026-12-13 | [$879.99](https://www.newegg.com/gigabyte-gv-r9070gaming-oc-16gd-radeon-rx-9070-16gb-graphics-card-triple-fans/p/N82E16814932752?item=N82E16814932752) | reported (videocardprices.com) |
| 2026-12-12 | [$879.99](https://www.newegg.com/gigabyte-gv-r9070gaming-oc-16gd-radeon-rx-9070-16gb-graphics-card-triple-fans/p/N82E16814932752?item=N82E16814932752) | reported (videocardprices.com) |
| 2026-12-11 | [$879.99](https://www.newegg.com/gigabyte-gv-r9070gaming-oc-16gd-radeon-rx-9070-16gb-graphics-card-triple-fans/p/N82E16814932752?item=N82E16814932752) | reported (videocardprices.com) |
| 2026-12-04 | [$899.99](https://www.newegg.com/gigabyte-gv-r9070gaming-oc-16gd-radeon-rx-9070-16gb-graphics-card-triple-fans/p/N82E16814932752?item=N82E16814932752) | reported (videocardprices.com) |
| 2026-12-03 | [$899.99](https://www.newegg.com/gigabyte-gv-r9070gaming-oc-16gd-radeon-rx-9070-16gb-graphics-card-triple-fans/p/N82E16814932752?item=N82E16814932752) | reported (videocardprices.com) |
| 2026-11-24 | [$934.99](https://www.newegg.com/gigabyte-gv-r9070gaming-oc-16gd-radeon-rx-9070-16gb-graphics-card-triple-fans/p/N82E16814932752?item=N82E16814932752) | reported (videocardprices.com) |
| 2026-11-23 | [$934.99](https://www.newegg.com/gigabyte-gv-r9070gaming-oc-16gd-radeon-rx-9070-16gb-graphics-card-triple-fans/p/N82E16814932752?item=N82E16814932752) | reported (videocardprices.com) |
| 2026-11-22 | [$934.99](https://www.newegg.com/gigabyte-gv-r9070gaming-oc-16gd-radeon-rx-9070-16gb-graphics-card-triple-fans/p/N82E16814932752?item=N82E16814932752) | reported (videocardprices.com) |
| 2026-11-21 | [$934.99](https://www.newegg.com/gigabyte-gv-r9070gaming-oc-16gd-radeon-rx-9070-16gb-graphics-card-triple-fans/p/N82E16814932752?item=N82E16814932752) | reported (videocardprices.com) |
| 2026-11-20 | [$934.99](https://www.newegg.com/gigabyte-gv-r9070gaming-oc-16gd-radeon-rx-9070-16gb-graphics-card-triple-fans/p/N82E16814932752?item=N82E16814932752) | reported (videocardprices.com) |
| 2026-11-19 | [$934.99](https://www.newegg.com/gigabyte-gv-r9070gaming-oc-16gd-radeon-rx-9070-16gb-graphics-card-triple-fans/p/N82E16814932752?item=N82E16814932752) | reported (videocardprices.com) |
| 2026-11-18 | [$934.99](https://www.newegg.com/gigabyte-gv-r9070gaming-oc-16gd-radeon-rx-9070-16gb-graphics-card-triple-fans/p/N82E16814932752?item=N82E16814932752) | reported (videocardprices.com) |
| 2026-11-17 | [$934.99](https://www.newegg.com/gigabyte-gv-r9070gaming-oc-16gd-radeon-rx-9070-16gb-graphics-card-triple-fans/p/N82E16814932752?item=N82E16814932752) | reported (videocardprices.com) |
| 2026-11-16 | [$934.99](https://www.newegg.com/gigabyte-gv-r9070gaming-oc-16gd-radeon-rx-9070-16gb-graphics-card-triple-fans/p/N82E16814932752?item=N82E16814932752) | reported (videocardprices.com) |
| 2026-11-15 | [$934.99](https://www.newegg.com/gigabyte-gv-r9070gaming-oc-16gd-radeon-rx-9070-16gb-graphics-card-triple-fans/p/N82E16814932752?item=N82E16814932752) | reported (videocardprices.com) |

##### RX 9070 (Gigabyte Gaming OC) — eBay (used)
Low $750.00 · High $750.00 · 1 entry

| Date | Price | Basis |
|---|--:|---|
| 2026-12-04 | [$750.00](https://www.ebay.com/itm/407407912661) | reported (videocardprices.com) |

##### RX 9070 (Hellhound) — eBay (used)
Low $825.00 · High $850.00 · 14 entries

| Date | Price | Basis |
|---|--:|---|
| 2026-12-26 | [$825.00](https://www.ebay.com/itm/960270490045) | reported (videocardprices.com) |
| 2026-12-25 | [$825.00](https://www.ebay.com/itm/960270490045) | reported (videocardprices.com) |
| 2026-12-24 | [$825.00](https://www.ebay.com/itm/960270490045) | reported (videocardprices.com) |
| 2026-12-22 | [$825.00](https://www.ebay.com/itm/960270490045) | reported (videocardprices.com) |
| 2026-12-16 | [$850.00](https://www.ebay.com/itm/960270490045) | reported (videocardprices.com) |
| 2026-12-15 | [$850.00](https://www.ebay.com/itm/960270490045) | reported (videocardprices.com) |
| 2026-12-14 | [$850.00](https://www.ebay.com/itm/960270490045) | reported (videocardprices.com) |
| 2026-12-12 | [$850.00](https://www.ebay.com/itm/960270490045) | reported (videocardprices.com) |
| 2026-12-10 | [$850.00](https://www.ebay.com/itm/960270490045) | reported (videocardprices.com) |
| 2026-12-09 | [$850.00](https://www.ebay.com/itm/960270490045) | reported (videocardprices.com) |
| 2026-12-08 | [$850.00](https://www.ebay.com/itm/960270490045) | reported (videocardprices.com) |
| 2026-12-07 | [$850.00](https://www.ebay.com/itm/960270490045) | reported (videocardprices.com) |
| 2026-12-06 | [$850.00](https://www.ebay.com/itm/960270490045) | reported (videocardprices.com) |
| 2026-12-05 | [$850.00](https://www.ebay.com/itm/960270490045) | reported (videocardprices.com) |

##### RX 9070 (PowerColor RX HDMI/DP) — eBay (used)
Low $840.00 · High $840.00 · 1 entry

| Date | Price | Basis |
|---|--:|---|
| 2026-12-27 | [$840.00](https://www.ebay.com/itm/237276897787) | reported (videocardprices.com) |

##### RX 9070 (XFX Swift OC Triple Fan) — Amazon (new)
Low $859.99 · High $899.99 · 19 entries

| Date | Price | Basis |
|---|--:|---|
| 2026-12-03 | [$899.99](https://www.amazon.com/dp/B0F1GFKD47) | reported (videocardprices.com) |
| 2026-12-02 | [$899.99](https://www.amazon.com/dp/B0F1GFKD47) | reported (videocardprices.com) |
| 2026-12-01 | [$899.99](https://www.amazon.com/dp/B0F1GFKD47) | reported (videocardprices.com) |
| 2026-11-30 | [$899.99](https://www.amazon.com/dp/B0F1GFKD47) | reported (videocardprices.com) |
| 2026-11-29 | [$899.99](https://www.amazon.com/dp/B0F1GFKD47) | reported (videocardprices.com) |
| 2026-11-28 | [$899.99](https://www.amazon.com/dp/B0F1GFKD47) | reported (videocardprices.com) |
| 2026-11-27 | [$899.99](https://www.amazon.com/dp/B0F1GFKD47) | reported (videocardprices.com) |
| 2026-11-26 | [$859.99](https://www.amazon.com/dp/B0F1GFKD47) | reported (videocardprices.com) |
| 2026-11-25 | [$859.99](https://www.amazon.com/dp/B0F1GFKD47) | reported (videocardprices.com) |
| 2026-11-24 | [$859.99](https://www.amazon.com/dp/B0F1GFKD47) | reported (videocardprices.com) |
| 2026-11-23 | [$859.99](https://www.amazon.com/dp/B0F1GFKD47) | reported (videocardprices.com) |
| 2026-11-22 | [$879.99](https://www.amazon.com/dp/B0DXLBTL4B) | reported (videocardprices.com) |
| 2026-11-21 | [$879.99](https://www.amazon.com/dp/B0DXLBTL4B) | reported (videocardprices.com) |
| 2026-11-20 | [$879.99](https://www.amazon.com/dp/B0DXLBTL4B) | reported (videocardprices.com) |
| 2026-11-19 | [$879.99](https://www.amazon.com/dp/B0DXLBTL4B) | reported (videocardprices.com) |
| 2026-11-18 | [$879.99](https://www.amazon.com/dp/B0DXLBTL4B) | reported (videocardprices.com) |
| 2026-11-17 | [$879.99](https://www.amazon.com/dp/B0DXLBTL4B) | reported (videocardprices.com) |
| 2026-11-16 | [$879.99](https://www.amazon.com/dp/B0DXLBTL4B) | reported (videocardprices.com) |
| 2026-11-15 | [$879.99](https://www.amazon.com/dp/B0DXLBTL4B) | reported (videocardprices.com) |

##### RX 9070 (XFX Swift OC Triple Fan) — eBay (used)
Low $850.00 · High $850.00 · 1 entry

| Date | Price | Basis |
|---|--:|---|
| 2027-01-02 | [$850.00](https://www.ebay.com/itm/138009030923) | reported (videocardprices.com) |

##### RX 9070 XT (ASRock Challenger) — Newegg (new)
Low $949.99 · High $1,019.99 · 13 entries

| Date | Price | Basis |
|---|--:|---|
| 2026-12-23 | [$1,019.99](https://www.newegg.com/asrock-challenger-rx9070xt-cl-16g-radeon-rx-9070-xt-16gb-graphics-card-triple-fans/p/N82E16814930145?item=N82E16814930145) | reported (videocardprices.com) |
| 2026-12-22 | [$1,019.99](https://www.newegg.com/asrock-challenger-rx9070xt-cl-16g-radeon-rx-9070-xt-16gb-graphics-card-triple-fans/p/N82E16814930145?item=N82E16814930145) | reported (videocardprices.com) |
| 2026-12-18 | [$1,019.99](https://www.newegg.com/asrock-challenger-rx9070xt-cl-16g-radeon-rx-9070-xt-16gb-graphics-card-triple-fans/p/N82E16814930145?item=N82E16814930145) | reported (videocardprices.com) |
| 2026-11-29 | [$979.99](https://www.newegg.com/asrock-challenger-rx9070xt-cl-16g-radeon-rx-9070-xt-16gb-graphics-card-triple-fans/p/N82E16814930145?item=N82E16814930145) | reported (videocardprices.com) |
| 2026-11-28 | [$979.99](https://www.newegg.com/asrock-challenger-rx9070xt-cl-16g-radeon-rx-9070-xt-16gb-graphics-card-triple-fans/p/N82E16814930145?item=N82E16814930145) | reported (videocardprices.com) |
| 2026-11-27 | [$979.99](https://www.newegg.com/asrock-challenger-rx9070xt-cl-16g-radeon-rx-9070-xt-16gb-graphics-card-triple-fans/p/N82E16814930145?item=N82E16814930145) | reported (videocardprices.com) |
| 2026-11-25 | [$979.99](https://www.newegg.com/asrock-challenger-rx9070xt-cl-16g-radeon-rx-9070-xt-16gb-graphics-card-triple-fans/p/N82E16814930145?item=N82E16814930145) | reported (videocardprices.com) |
| 2026-11-24 | [$979.99](https://www.newegg.com/asrock-challenger-rx9070xt-cl-16g-radeon-rx-9070-xt-16gb-graphics-card-triple-fans/p/N82E16814930145?item=N82E16814930145) | reported (videocardprices.com) |
| 2026-11-23 | [$979.99](https://www.newegg.com/asrock-challenger-rx9070xt-cl-16g-radeon-rx-9070-xt-16gb-graphics-card-triple-fans/p/N82E16814930145?item=N82E16814930145) | reported (videocardprices.com) |
| 2026-11-21 | [$979.99](https://www.newegg.com/asrock-challenger-rx9070xt-cl-16g-radeon-rx-9070-xt-16gb-graphics-card-triple-fans/p/N82E16814930145?item=N82E16814930145) | reported (videocardprices.com) |
| 2026-11-20 | [$979.99](https://www.newegg.com/asrock-challenger-rx9070xt-cl-16g-radeon-rx-9070-xt-16gb-graphics-card-triple-fans/p/N82E16814930145?item=N82E16814930145) | reported (videocardprices.com) |
| 2026-11-16 | [$949.99](https://www.newegg.com/asrock-challenger-rx9070xt-cl-16g-radeon-rx-9070-xt-16gb-graphics-card-triple-fans/p/N82E16814930145?item=N82E16814930145) | reported (videocardprices.com) |
| 2026-11-15 | [$949.99](https://www.newegg.com/asrock-challenger-rx9070xt-cl-16g-radeon-rx-9070-xt-16gb-graphics-card-triple-fans/p/N82E16814930145?item=N82E16814930145) | reported (videocardprices.com) |

##### RX 9070 XT (ASRock Challenger) — eBay (used)
Low $850.00 · High $999.00 · 8 entries

| Date | Price | Basis |
|---|--:|---|
| 2026-12-31 | [$999.00](https://www.ebay.com/itm/377709977421) | reported (videocardprices.com) |
| 2026-12-30 | [$999.00](https://www.ebay.com/itm/377709977421) | reported (videocardprices.com) |
| 2026-12-29 | [$999.00](https://www.ebay.com/itm/377709977421) | reported (videocardprices.com) |
| 2026-12-28 | [$999.00](https://www.ebay.com/itm/377709977421) | reported (videocardprices.com) |
| 2026-12-22 | [$869.00](https://www.ebay.com/itm/407446801478) | reported (videocardprices.com) |
| 2026-12-15 | [$850.00](https://www.ebay.com/itm/227661635891) | reported (videocardprices.com) |
| 2026-11-24 | [$899.99](https://www.ebay.com/itm/206720337146) | reported (videocardprices.com) |
| 2026-11-23 | [$899.99](https://www.ebay.com/itm/206720337146) | reported (videocardprices.com) |

##### RX 9070 XT (ASRock Steel Legend Dark) — eBay (used)
Low $928.00 · High $938.00 · 4 entries

| Date | Price | Basis |
|---|--:|---|
| 2026-12-04 | [$928.00](https://www.ebay.com/itm/327482940515) | reported (videocardprices.com) |
| 2026-12-02 | [$938.00](https://www.ebay.com/itm/327482940515) | reported (videocardprices.com) |
| 2026-12-01 | [$938.00](https://www.ebay.com/itm/327482940515) | reported (videocardprices.com) |
| 2026-11-30 | [$938.00](https://www.ebay.com/itm/327482940515) | reported (videocardprices.com) |

##### RX 9070 XT (ASRock Steel Legend) — Newegg (new)
Low $999.99 · High $999.99 · 10 entries

| Date | Price | Basis |
|---|--:|---|
| 2026-12-26 | [$999.99](https://www.newegg.com/asrock-steel-legend-rx9070xt-sl-16g-radeon-rx-9070-xt-16gb-graphics-card-triple-fans/p/N82E16814930136?item=N82E16814930136) | reported (videocardprices.com) |
| 2026-12-25 | [$999.99](https://www.newegg.com/asrock-steel-legend-rx9070xt-sl-16g-radeon-rx-9070-xt-16gb-graphics-card-triple-fans/p/N82E16814930136?item=N82E16814930136) | reported (videocardprices.com) |
| 2026-12-24 | [$999.99](https://www.newegg.com/asrock-steel-legend-rx9070xt-sl-16g-radeon-rx-9070-xt-16gb-graphics-card-triple-fans/p/N82E16814930136?item=N82E16814930136) | reported (videocardprices.com) |
| 2026-12-02 | [$999.99](https://www.newegg.com/asrock-steel-legend-rx9070xt-sl-16g-radeon-rx-9070-xt-16gb-graphics-card-triple-fans/p/N82E16814930136?item=N82E16814930136) | reported (videocardprices.com) |
| 2026-12-01 | [$999.99](https://www.newegg.com/asrock-steel-legend-rx9070xt-sl-16g-radeon-rx-9070-xt-16gb-graphics-card-triple-fans/p/N82E16814930136?item=N82E16814930136) | reported (videocardprices.com) |
| 2026-11-30 | [$999.99](https://www.newegg.com/asrock-steel-legend-rx9070xt-sl-16g-radeon-rx-9070-xt-16gb-graphics-card-triple-fans/p/N82E16814930136?item=N82E16814930136) | reported (videocardprices.com) |
| 2026-11-26 | [$999.99](https://www.newegg.com/asrock-steel-legend-rx9070xt-sl-16g-radeon-rx-9070-xt-16gb-graphics-card-triple-fans/p/N82E16814930136?item=N82E16814930136) | reported (videocardprices.com) |
| 2026-11-19 | [$999.99](https://www.newegg.com/asrock-steel-legend-rx9070xt-sl-16g-radeon-rx-9070-xt-16gb-graphics-card-triple-fans/p/N82E16814930136?item=N82E16814930136) | reported (videocardprices.com) |
| 2026-11-18 | [$999.99](https://www.newegg.com/asrock-steel-legend-rx9070xt-sl-16g-radeon-rx-9070-xt-16gb-graphics-card-triple-fans/p/N82E16814930136?item=N82E16814930136) | reported (videocardprices.com) |
| 2026-11-17 | [$999.99](https://www.newegg.com/asrock-steel-legend-rx9070xt-sl-16g-radeon-rx-9070-xt-16gb-graphics-card-triple-fans/p/N82E16814930136?item=N82E16814930136) | reported (videocardprices.com) |

##### RX 9070 XT (ASRock Steel Legend) — eBay (used)
Low $920.00 · High $920.00 · 1 entry

| Date | Price | Basis |
|---|--:|---|
| 2026-12-09 | [$920.00](https://www.ebay.com/itm/880182403597) | reported (videocardprices.com) |

##### RX 9070 XT (ASRock) — eBay (used)
Low $995.00 · High $995.00 · 1 entry

| Date | Price | Basis |
|---|--:|---|
| 2026-12-25 | [$995.00](https://www.ebay.com/itm/960334456862) | reported (videocardprices.com) |

##### RX 9070 XT (ASUS PRIME OC) — Newegg (new)
Low $1,045.00 · High $1,045.00 · 7 entries

| Date | Price | Basis |
|---|--:|---|
| 2027-01-02 | [$1,045.00](https://www.newegg.com/asus-prime-rx9070xt-o16g-radeon-rx-9070-xt-16gb-graphics-card-triple-fans/p/N82E16814126746?item=N82E16814126746) | reported (videocardprices.com) |
| 2027-01-01 | [$1,045.00](https://www.newegg.com/asus-prime-rx9070xt-o16g-radeon-rx-9070-xt-16gb-graphics-card-triple-fans/p/N82E16814126746?item=N82E16814126746) | reported (videocardprices.com) |
| 2026-12-31 | [$1,045.00](https://www.newegg.com/asus-prime-rx9070xt-o16g-radeon-rx-9070-xt-16gb-graphics-card-triple-fans/p/N82E16814126746?item=N82E16814126746) | reported (videocardprices.com) |
| 2026-12-30 | [$1,045.00](https://www.newegg.com/asus-prime-rx9070xt-o16g-radeon-rx-9070-xt-16gb-graphics-card-triple-fans/p/N82E16814126746?item=N82E16814126746) | reported (videocardprices.com) |
| 2026-12-29 | [$1,045.00](https://www.newegg.com/asus-prime-rx9070xt-o16g-radeon-rx-9070-xt-16gb-graphics-card-triple-fans/p/N82E16814126746?item=N82E16814126746) | reported (videocardprices.com) |
| 2026-12-28 | [$1,045.00](https://www.newegg.com/asus-prime-rx9070xt-o16g-radeon-rx-9070-xt-16gb-graphics-card-triple-fans/p/N82E16814126746?item=N82E16814126746) | reported (videocardprices.com) |
| 2026-12-27 | [$1,045.00](https://www.newegg.com/asus-prime-rx9070xt-o16g-radeon-rx-9070-xt-16gb-graphics-card-triple-fans/p/N82E16814126746?item=N82E16814126746) | reported (videocardprices.com) |

##### RX 9070 XT (ASUS PRIME OC) — eBay (used)
Low $950.00 · High $950.00 · 1 entry

| Date | Price | Basis |
|---|--:|---|
| 2026-12-24 | [$950.00](https://www.ebay.com/itm/237268568385) | reported (videocardprices.com) |

##### RX 9070 XT (ASUS PRIME) — Newegg (new)
Low $1,045.00 · High $1,045.00 · 13 entries

| Date | Price | Basis |
|---|--:|---|
| 2026-12-21 | [$1,045.00](https://www.newegg.com/asus-prime-rx9070xt-o16g-radeon-rx-9070-xt-16gb-graphics-card-triple-fans/p/N82E16814126746?item=N82E16814126746) | reported (videocardprices.com) |
| 2026-12-20 | [$1,045.00](https://www.newegg.com/asus-prime-rx9070xt-o16g-radeon-rx-9070-xt-16gb-graphics-card-triple-fans/p/N82E16814126746?item=N82E16814126746) | reported (videocardprices.com) |
| 2026-12-19 | [$1,045.00](https://www.newegg.com/asus-prime-rx9070xt-o16g-radeon-rx-9070-xt-16gb-graphics-card-triple-fans/p/N82E16814126746?item=N82E16814126746) | reported (videocardprices.com) |
| 2026-12-17 | [$1,045.00](https://www.newegg.com/asus-prime-rx9070xt-o16g-radeon-rx-9070-xt-16gb-graphics-card-triple-fans/p/N82E16814126746?item=N82E16814126746) | reported (videocardprices.com) |
| 2026-12-16 | [$1,045.00](https://www.newegg.com/asus-prime-rx9070xt-o16g-radeon-rx-9070-xt-16gb-graphics-card-triple-fans/p/N82E16814126746?item=N82E16814126746) | reported (videocardprices.com) |
| 2026-12-15 | [$1,045.00](https://www.newegg.com/asus-prime-rx9070xt-o16g-radeon-rx-9070-xt-16gb-graphics-card-triple-fans/p/N82E16814126746?item=N82E16814126746) | reported (videocardprices.com) |
| 2026-12-14 | [$1,045.00](https://www.newegg.com/asus-prime-rx9070xt-o16g-radeon-rx-9070-xt-16gb-graphics-card-triple-fans/p/N82E16814126746?item=N82E16814126746) | reported (videocardprices.com) |
| 2026-12-13 | [$1,045.00](https://www.newegg.com/asus-prime-rx9070xt-o16g-radeon-rx-9070-xt-16gb-graphics-card-triple-fans/p/N82E16814126746?item=N82E16814126746) | reported (videocardprices.com) |
| 2026-12-12 | [$1,045.00](https://www.newegg.com/asus-prime-rx9070xt-o16g-radeon-rx-9070-xt-16gb-graphics-card-triple-fans/p/N82E16814126746?item=N82E16814126746) | reported (videocardprices.com) |
| 2026-12-10 | [$1,045.00](https://www.newegg.com/asus-prime-rx9070xt-o16g-radeon-rx-9070-xt-16gb-graphics-card-triple-fans/p/N82E16814126746?item=N82E16814126746) | reported (videocardprices.com) |
| 2026-12-09 | [$1,045.00](https://www.newegg.com/asus-prime-rx9070xt-o16g-radeon-rx-9070-xt-16gb-graphics-card-triple-fans/p/N82E16814126746?item=N82E16814126746) | reported (videocardprices.com) |
| 2026-12-08 | [$1,045.00](https://www.newegg.com/asus-prime-rx9070xt-o16g-radeon-rx-9070-xt-16gb-graphics-card-triple-fans/p/N82E16814126746?item=N82E16814126746) | reported (videocardprices.com) |
| 2026-12-07 | [$1,045.00](https://www.newegg.com/asus-prime-rx9070xt-o16g-radeon-rx-9070-xt-16gb-graphics-card-triple-fans/p/N82E16814126746?item=N82E16814126746) | reported (videocardprices.com) |

##### RX 9070 XT (ASUS PRIME) — eBay (used)
Low $999.00 · High $999.99 · 4 entries

| Date | Price | Basis |
|---|--:|---|
| 2027-01-02 | [$999.00](https://www.ebay.com/itm/377646638106) | reported (videocardprices.com) |
| 2026-12-06 | [$999.99](https://www.ebay.com/itm/960163691561) | reported (videocardprices.com) |
| 2026-12-05 | [$999.99](https://www.ebay.com/itm/960163691561) | reported (videocardprices.com) |
| 2026-12-03 | [$999.99](https://www.ebay.com/itm/960163691561) | reported (videocardprices.com) |

##### RX 9070 XT (ASUS Prime OC) — Amazon (new)
Low $1,045.00 · High $1,045.00 · 4 entries

| Date | Price | Basis |
|---|--:|---|
| 2027-01-02 | [$1,045.00](https://www.amazon.com/dp/B0DRRMZDH6) | reported (videocardprices.com) |
| 2027-01-01 | [$1,045.00](https://www.amazon.com/dp/B0DRRMZDH6) | reported (videocardprices.com) |
| 2026-12-31 | [$1,045.00](https://www.amazon.com/dp/B0DRRMZDH6) | reported (videocardprices.com) |
| 2026-12-30 | [$1,045.00](https://www.amazon.com/dp/B0DRRMZDH6) | reported (videocardprices.com) |

##### RX 9070 XT (ASUS Prime OC) — eBay (used)
Low $820.00 · High $949.99 · 3 entries

| Date | Price | Basis |
|---|--:|---|
| 2026-12-10 | [$949.99](https://www.ebay.com/itm/801011906076) | reported (videocardprices.com) |
| 2026-11-21 | [$879.00](https://www.ebay.com/itm/147689700087) | reported (videocardprices.com) |
| 2026-11-18 | [$820.00](https://www.ebay.com/itm/900098987363) | reported (videocardprices.com) |

##### RX 9070 XT (GIGABYTE GAMING OC) — eBay (used)
Low $929.45 · High $949.95 · 3 entries

| Date | Price | Basis |
|---|--:|---|
| 2026-12-23 | [$949.95](https://www.ebay.com/itm/206784707277) | reported (videocardprices.com) |
| 2026-12-08 | [$929.45](https://www.ebay.com/itm/840197746611) | reported (videocardprices.com) |
| 2026-12-07 | [$939.00](https://www.ebay.com/itm/307320365542) | reported (videocardprices.com) |

##### RX 9070 XT (GIGABYTE Gaming OC Windforce) — eBay (used)
Low $880.00 · High $880.00 · 1 entry

| Date | Price | Basis |
|---|--:|---|
| 2026-11-22 | [$880.00](https://www.ebay.com/itm/206717711694) | reported (videocardprices.com) |

##### RX 9070 XT (GIGABYTE Gaming OC) — Amazon (new)
Low $1,025.99 · High $1,049.99 · 40 entries

| Date | Price | Basis |
|---|--:|---|
| 2026-12-29 | [$1,049.99](https://www.amazon.com/dp/B0DS2QG2KW) | reported (videocardprices.com) |
| 2026-12-28 | [$1,049.99](https://www.amazon.com/dp/B0DS2QG2KW) | reported (videocardprices.com) |
| 2026-12-27 | [$1,049.99](https://www.amazon.com/dp/B0DS2QG2KW) | reported (videocardprices.com) |
| 2026-12-26 | [$1,049.99](https://www.amazon.com/dp/B0DS2QG2KW) | reported (videocardprices.com) |
| 2026-12-25 | [$1,048.00](https://www.amazon.com/dp/B0DS2QG2KW) | reported (videocardprices.com) |
| 2026-12-24 | [$1,048.00](https://www.amazon.com/dp/B0DS2QG2KW) | reported (videocardprices.com) |
| 2026-12-23 | [$1,048.00](https://www.amazon.com/dp/B0DS2QG2KW) | reported (videocardprices.com) |
| 2026-12-22 | [$1,049.99](https://www.amazon.com/dp/B0DS2QG2KW) | reported (videocardprices.com) |
| 2026-12-21 | [$1,049.99](https://www.amazon.com/dp/B0DS2QG2KW) | reported (videocardprices.com) |
| 2026-12-20 | [$1,049.99](https://www.amazon.com/dp/B0DS2QG2KW) | reported (videocardprices.com) |
| 2026-12-19 | [$1,049.99](https://www.amazon.com/dp/B0DS2QG2KW) | reported (videocardprices.com) |
| 2026-12-18 | [$1,049.99](https://www.amazon.com/dp/B0DS2QG2KW) | reported (videocardprices.com) |
| 2026-12-17 | [$1,034.99](https://www.amazon.com/dp/B0DS2QG2KW) | reported (videocardprices.com) |
| 2026-12-16 | [$1,034.99](https://www.amazon.com/dp/B0DS2QG2KW) | reported (videocardprices.com) |
| 2026-12-15 | [$1,034.99](https://www.amazon.com/dp/B0DS2QG2KW) | reported (videocardprices.com) |
| 2026-12-14 | [$1,034.99](https://www.amazon.com/dp/B0DS2QG2KW) | reported (videocardprices.com) |
| 2026-12-13 | [$1,034.99](https://www.amazon.com/dp/B0DS2QG2KW) | reported (videocardprices.com) |
| 2026-12-12 | [$1,034.99](https://www.amazon.com/dp/B0DS2QG2KW) | reported (videocardprices.com) |
| 2026-12-11 | [$1,034.99](https://www.amazon.com/dp/B0DS2QG2KW) | reported (videocardprices.com) |
| 2026-12-10 | [$1,032.30](https://www.amazon.com/dp/B0DS2QG2KW) | reported (videocardprices.com) |
| 2026-12-09 | [$1,034.99](https://www.amazon.com/dp/B0DS2QG2KW) | reported (videocardprices.com) |
| 2026-12-08 | [$1,031.88](https://www.amazon.com/dp/B0DS2QG2KW) | reported (videocardprices.com) |
| 2026-12-02 | [$1,034.99](https://www.amazon.com/dp/B0DS2QG2KW) | reported (videocardprices.com) |
| 2026-12-01 | [$1,034.99](https://www.amazon.com/dp/B0DS2QG2KW) | reported (videocardprices.com) |
| 2026-11-30 | [$1,034.99](https://www.amazon.com/dp/B0DS2QG2KW) | reported (videocardprices.com) |
| 2026-11-29 | [$1,034.99](https://www.amazon.com/dp/B0DS2QG2KW) | reported (videocardprices.com) |
| 2026-11-28 | [$1,034.99](https://www.amazon.com/dp/B0DS2QG2KW) | reported (videocardprices.com) |
| 2026-11-27 | [$1,034.99](https://www.amazon.com/dp/B0DS2QG2KW) | reported (videocardprices.com) |
| 2026-11-26 | [$1,025.99](https://www.amazon.com/dp/B0DS2QG2KW) | reported (videocardprices.com) |
| 2026-11-25 | [$1,034.99](https://www.amazon.com/dp/B0DS2QG2KW) | reported (videocardprices.com) |

##### RX 9070 XT (GIGABYTE Gaming OC) — eBay (used)
Low $880.00 · High $925.00 · 6 entries

| Date | Price | Basis |
|---|--:|---|
| 2026-12-27 | [$880.00](https://www.ebay.com/itm/206792317109) | reported (videocardprices.com) |
| 2026-12-17 | [$899.99](https://www.ebay.com/itm/168927347602) | reported (videocardprices.com) |
| 2026-12-16 | [$899.99](https://www.ebay.com/itm/168927347602) | reported (videocardprices.com) |
| 2026-11-28 | [$899.99](https://www.ebay.com/itm/168872385219) | reported (videocardprices.com) |
| 2026-11-27 | [$899.99](https://www.ebay.com/itm/168872385219) | reported (videocardprices.com) |
| 2026-11-17 | [$925.00](https://www.ebay.com/itm/840132001019) | reported (videocardprices.com) |

##### RX 9070 XT (GIGABYTE Gaming) — Newegg (new)
Low $1,034.99 · High $1,034.99 · 5 entries

| Date | Price | Basis |
|---|--:|---|
| 2026-12-11 | [$1,034.99](https://www.newegg.com/gigabyte-gv-r9070xtgaming-oc-16gd-radeon-rx-9070-xt-16gb-graphics-card-triple-fans/p/N82E16814932751?item=N82E16814932751) | reported (videocardprices.com) |
| 2026-12-06 | [$1,034.99](https://www.newegg.com/gigabyte-gv-r9070xtgaming-oc-16gd-radeon-rx-9070-xt-16gb-graphics-card-triple-fans/p/N82E16814932751?item=N82E16814932751) | reported (videocardprices.com) |
| 2026-12-05 | [$1,034.99](https://www.newegg.com/gigabyte-gv-r9070xtgaming-oc-16gd-radeon-rx-9070-xt-16gb-graphics-card-triple-fans/p/N82E16814932751?item=N82E16814932751) | reported (videocardprices.com) |
| 2026-12-04 | [$1,034.99](https://www.newegg.com/gigabyte-gv-r9070xtgaming-oc-16gd-radeon-rx-9070-xt-16gb-graphics-card-triple-fans/p/N82E16814932751?item=N82E16814932751) | reported (videocardprices.com) |
| 2026-12-03 | [$1,034.99](https://www.newegg.com/gigabyte-gv-r9070xtgaming-oc-16gd-radeon-rx-9070-xt-16gb-graphics-card-triple-fans/p/N82E16814932751?item=N82E16814932751) | reported (videocardprices.com) |

##### RX 9070 XT (Gigabyte GAMING OC) — eBay (used)
Low $929.99 · High $929.99 · 1 entry

| Date | Price | Basis |
|---|--:|---|
| 2026-12-14 | [$929.99](https://www.ebay.com/itm/137998943716) | reported (videocardprices.com) |

##### RX 9070 XT (PowerColor OC) — eBay (used)
Low $899.00 · High $899.00 · 1 entry

| Date | Price | Basis |
|---|--:|---|
| 2026-11-15 | [$899.00](https://www.ebay.com/itm/168853292500) | reported (videocardprices.com) |

##### RX 9070 XT (PowerColor Reaper) — eBay (used)
Low $850.00 · High $900.00 · 5 entries

| Date | Price | Basis |
|---|--:|---|
| 2026-12-21 | [$850.00](https://www.ebay.com/itm/801050590033) | reported (videocardprices.com) |
| 2026-12-20 | [$850.00](https://www.ebay.com/itm/801050590033) | reported (videocardprices.com) |
| 2026-12-19 | [$850.00](https://www.ebay.com/itm/801050590033) | reported (videocardprices.com) |
| 2026-12-18 | [$850.00](https://www.ebay.com/itm/801050590033) | reported (videocardprices.com) |
| 2026-11-29 | [$900.00](https://www.ebay.com/itm/920190722023) | reported (videocardprices.com) |

##### RX 9070 XT (SAPPHIRE PULSE) — eBay (used)
Low $900.00 · High $900.00 · 1 entry

| Date | Price | Basis |
|---|--:|---|
| 2026-12-26 | [$900.00](https://www.ebay.com/itm/900196249668) | reported (videocardprices.com) |

##### RX 9070 XT (XFX Black) — eBay (used)
Low $850.00 · High $850.00 · 1 entry

| Date | Price | Basis |
|---|--:|---|
| 2026-11-19 | [$850.00](https://www.ebay.com/itm/227620281550) | reported (videocardprices.com) |

##### RX 9070 XT (XFX Gaming) — eBay (used)
Low $929.97 · High $929.97 · 3 entries

| Date | Price | Basis |
|---|--:|---|
| 2026-11-26 | [$929.97](https://www.ebay.com/itm/117519818319) | reported (videocardprices.com) |
| 2026-11-25 | [$929.97](https://www.ebay.com/itm/117519818319) | reported (videocardprices.com) |
| 2026-11-16 | [$929.97](https://www.ebay.com/itm/117519818319) | reported (videocardprices.com) |

##### RX 9070 XT (XFX Mercury OC Gaming) — Newegg (new)
Low $979.99 · High $979.99 · 1 entry

| Date | Price | Basis |
|---|--:|---|
| 2026-11-22 | [$979.99](https://www.newegg.com/xfx-mercury-rx-97trgbbba-radeon-rx-9070-xt-16gb-graphics-card-triple-fans/p/N82E16814150923?item=N82E16814150923) | reported (videocardprices.com) |

##### RX 9070 XT (XFX Quicksilver Triple Fan) — eBay (used)
Low $900.00 · High $900.00 · 3 entries

| Date | Price | Basis |
|---|--:|---|
| 2026-12-13 | [$900.00](https://www.ebay.com/itm/377717947034) | reported (videocardprices.com) |
| 2026-12-12 | [$900.00](https://www.ebay.com/itm/377717947034) | reported (videocardprices.com) |
| 2026-12-11 | [$900.00](https://www.ebay.com/itm/377717947034) | reported (videocardprices.com) |

##### RX 9070 XT (XFX Swift Triple Fan Gaming) — Amazon (new)
Low $1,019.99 · High $1,059.99 · 5 entries

| Date | Price | Basis |
|---|--:|---|
| 2026-12-07 | [$1,059.99](https://www.amazon.com/dp/B0DXLG4FJ3) | reported (videocardprices.com) |
| 2026-12-06 | [$1,059.99](https://www.amazon.com/dp/B0DXLG4FJ3) | reported (videocardprices.com) |
| 2026-12-05 | [$1,059.99](https://www.amazon.com/dp/B0DXLG4FJ3) | reported (videocardprices.com) |
| 2026-12-04 | [$1,059.99](https://www.amazon.com/dp/B0DXLG4FJ3) | reported (videocardprices.com) |
| 2026-12-03 | [$1,019.99](https://www.amazon.com/dp/B0DXLG4FJ3) | reported (videocardprices.com) |

##### RX 9070 XT (XFX Swift Triple Fan HDMI) — eBay (used)
Low $820.00 · High $820.00 · 1 entry

| Date | Price | Basis |
|---|--:|---|
| 2026-11-20 | [$820.00](https://www.ebay.com/itm/840143580053) | reported (videocardprices.com) |

##### RX 9070 XT (XFX Swift White) — eBay (used)
Low $925.00 · High $925.00 · 1 entry

| Date | Price | Basis |
|---|--:|---|
| 2027-01-01 | [$925.00](https://www.ebay.com/itm/377778765522) | reported (videocardprices.com) |

</details>

### eGPUs

> No new eGPU price was found on 2027-01-02.

#### Cheapest new eGPU price over time

```mermaid
xychart-beta
    title "Lowest new eGPU price per day (USD)"
    x-axis ["11-15", "11-16", "11-17", "11-18", "11-19", "12-04", "01-01"]
    y-axis "USD" 190 --> 370
    line [219.00, 219.00, 219.00, 219.00, 219.00, 349.99, 329.99]
```

#### Latest price by item (new, cheapest store)

```mermaid
xychart-beta
    title "Most recent logged price (USD)"
    x-axis ["AOOSTAR EG02", "Razer Core X V2", "GPD G2", "Sonnet Breakaway Box 850 T5", "ONEXGPU 2 (Radeon RX 7800M)"]
    y-axis "USD" 90 --> 1180
    bar [219.00, 329.99, 429.99, 599.99, 1049.99]
```

#### Latest prices

| Item | Spec | Store | Condition | Price | Change | As of | Basis | Link |
|---|---|---|---|--:|--:|---|---|---|
| AOOSTAR EG02 | Enclosure, TB5, No PSU / ATX required | Amazon (third-party seller) | new | **$219.00** | — | 2026-11-19 | direct | [link](https://www.amazon.com/dp/B0G3TV5HKJ) |
| Razer Core X V2 | Enclosure, TB5, No PSU | Amazon | new | **$329.99 🔥** | 🔻 $20.00 | 2027-01-01 | reported (TrackPin) | [link](https://trackpin.co/p/B0FFQFDZWX) |
| GPD G2 | Enclosure, USB4, Built-in 800W | Amazon (third-party seller) | new | **$429.99** | — | 2026-12-04 | direct | [link](https://www.amazon.com/dp/B0HGPVYS21) |
| Sonnet Breakaway Box 850 T5 | Enclosure, TB5, Built-in 850W | Amazon (third-party seller) | new | **$599.99** | — | 2026-12-04 | direct | [link](https://www.amazon.com/dp/B0FX86P6T8) |
| ONEXGPU 2 (Radeon RX 7800M) | Complete eGPU, USB4, Included | Amazon (third-party seller) | new | **$1,049.99** | — | 2026-11-19 | direct | [link](https://www.amazon.com/dp/B0DNSLBSG8) |

<details>
<summary><b>eGPUs: price history</b></summary>

##### AOOSTAR EG02 — Amazon (third-party seller) (new)
Low $219.00 · High $219.00 · 5 entries

| Date | Price | Basis |
|---|--:|---|
| 2026-11-19 | [$219.00](https://www.amazon.com/dp/B0G3TV5HKJ) | direct |
| 2026-11-18 | [$219.00](https://www.amazon.com/dp/B0G3TV5HKJ) | direct |
| 2026-11-17 | [$219.00](https://www.amazon.com/dp/B0G3TV5HKJ) | direct |
| 2026-11-16 | [$219.00](https://www.amazon.com/dp/B0G3TV5HKJ) | direct |
| 2026-11-15 | [$219.00](https://www.amazon.com/dp/B0G3TV5HKJ) | direct |

##### GPD G2 — Amazon (third-party seller) (new)
Low $429.99 · High $429.99 · 3 entries

| Date | Price | Basis |
|---|--:|---|
| 2026-12-04 | [$429.99](https://www.amazon.com/dp/B0HGPVYS21) | direct |
| 2026-11-19 | [$429.99](https://www.amazon.com/dp/B0HGPVYS21) | direct |
| 2026-11-18 | [$429.99](https://www.amazon.com/dp/B0HGPVYS21) | direct |

##### ONEXGPU 2 (Radeon RX 7800M) — Amazon (third-party seller) (new)
Low $1,049.99 · High $1,049.99 · 2 entries

| Date | Price | Basis |
|---|--:|---|
| 2026-11-19 | [$1,049.99](https://www.amazon.com/dp/B0DNSLBSG8) | direct |
| 2026-11-18 | [$1,049.99](https://www.amazon.com/dp/B0DNSLBSG8) | direct |

##### Razer Core X V2 — Amazon (new)
Low $329.99 · High $349.99 · 7 entries

| Date | Price | Basis |
|---|--:|---|
| 2027-01-01 | [$329.99](https://trackpin.co/p/B0FFQFDZWX) | reported (TrackPin) |
| 2026-12-04 | [$349.99](https://www.amazon.com/dp/B0FFQFDZWX) | direct |
| 2026-11-19 | [$349.99](https://www.amazon.com/dp/B0FFQFDZWX) | direct |
| 2026-11-18 | [$349.99](https://www.amazon.com/dp/B0FFQFDZWX) | direct |
| 2026-11-17 | [$349.99](https://www.amazon.com/dp/B0FFQFDZWX) | direct |
| 2026-11-16 | [$349.99](https://www.amazon.com/dp/B0FFQFDZWX) | direct |
| 2026-11-15 | [$349.99](https://www.amazon.com/dp/B0FFQFDZWX) | direct |

##### Sonnet Breakaway Box 850 T5 — Amazon (third-party seller) (new)
Low $599.99 · High $599.99 · 3 entries

| Date | Price | Basis |
|---|--:|---|
| 2026-12-04 | [$599.99](https://www.amazon.com/dp/B0FX86P6T8) | direct |
| 2026-11-19 | [$599.99](https://www.amazon.com/dp/B0FX86P6T8) | direct |
| 2026-11-18 | [$599.99](https://www.amazon.com/dp/B0FX86P6T8) | direct |

</details>

### MacBooks

> **Cheapest new high-memory MacBook on 2027-01-02:** MacBook Pro 16 M4 Max 48GB (48GB RAM, 1TB SSD, 16C CPU/40C GPU) at **$3,099.95** (Amazon (third-party seller)) — [source](https://www.amazon.com/dp/B0GSHHBP4M)

#### Cheapest new high-memory MacBook price over time

```mermaid
xychart-beta
    title "Lowest new high-memory MacBook price per day (USD)"
    x-axis ["11-17", "11-18", "11-19", "11-20", "11-21", "11-22", "11-23", "11-24", "11-25", "11-26", "11-27", "11-28", "11-29", "11-30", "12-01", "12-02", "12-03", "12-04", "12-05", "12-06", "12-07", "12-08", "12-09", "12-10", "12-11", "12-12", "12-13", "12-14", "12-15", "12-16", "12-17", "12-18", "12-19", "12-20", "12-21", "12-22", "12-23", "12-24", "12-25", "12-26", "12-27", "12-28", "12-29", "12-30", "12-31", "01-01", "01-02"]
    y-axis "USD" 3020 --> 3340
    line [3239.09, 3239.10, 3299.74, 3299.74, 3089.95, 3299.74, 3299.74, 3299.74, 3299.74, 3299.74, 3299.74, 3299.74, 3299.74, 3249.00, 3249.00, 3249.00, 3249.00, 3249.00, 3249.00, 3249.00, 3249.00, 3072.00, 3072.00, 3072.00, 3072.00, 3249.00, 3249.00, 3249.00, 3249.00, 3249.00, 3099.00, 3249.00, 3249.00, 3249.00, 3249.00, 3249.00, 3249.00, 3249.00, 3064.00, 3249.00, 3249.00, 3249.00, 3249.00, 3249.00, 3099.95, 3099.95, 3099.95]
```

#### Latest price by item (new, cheapest store)

```mermaid
xychart-beta
    title "Most recent logged price (USD)"
    x-axis ["MacBook Pro 16 M4 Max 48GB", "MacBook Pro 14 M2 Max 96GB", "MacBook Pro 14 M2 Max 64GB", "MacBook Pro 16 M5 Pro 48GB", "MacBook Pro 14 M5 Pro 48GB", "MacBook Pro 14 M3 Max 64GB", "MacBook Pro 14 M5 Pro 64GB", "MacBook Pro 16 M5 Max 48GB", "MacBook Pro 16 M4 Max 64GB", "MacBook Pro 14 M4 Max 64GB", "MacBook Pro 16 M5 Pro 64GB", "MacBook Pro 16 M5 Max 64GB", "MacBook Pro 14 M5 Max 64GB", "MacBook Pro 16 M4 Max 128GB", "MacBook Pro 16 M5 Max 128GB", "MacBook Pro 14 M5 Max 128GB"]
    y-axis "USD" 2560 --> 7240
    bar [3099.95, 3299.74, 3500.00, 3559.99, 3599.00, 3599.99, 3699.00, 4149.00, 4299.99, 4399.99, 4599.00, 4759.50, 5099.00, 6250.00, 6500.00, 6699.00]
```

#### Latest prices

| Item | Spec | Store | Condition | Price | Change | As of | Basis | Link |
|---|---|---|---|--:|--:|---|---|---|
| MacBook Pro 16 M1 Max 64GB | 64GB RAM, 1TB SSD | Amazon (third-party seller) | refurbished | **$1,544.40 🔥** | 🔻 $454.60 | 2027-01-02 | direct | [link](https://www.amazon.com/dp/B0CGMN3YNL) |
| MacBook Pro 16 M2 Max 64GB | 64GB RAM, 1TB SSD | eBay | refurbished | **$1,597.06** | — | 2026-11-23 | direct | [link](https://www.ebay.com/itm/880130330092) |
| MacBook Pro 14 M1 Max 64GB | 64GB RAM, 2TB SSD | Amazon (third-party seller) | refurbished | **$1,599.95** | — | 2026-12-21 | direct | [link](https://www.amazon.com/dp/B0DTMCKPX3) |
| MacBook Pro 14 M2 Max 64GB | 64GB RAM, 1TB SSD | eBay | used | **$1,754.99** | — | 2027-01-02 | direct | [link](https://www.ebay.com/itm/307335196559) |
| MacBook Pro 16 M2 Max 64GB | 64GB RAM, 1TB SSD | eBay | used | **$1,794.99** | — | 2027-01-02 | direct | [link](https://www.ebay.com/itm/900086487857) |
| MacBook Pro 14 M2 Max 64GB | 64GB RAM, 1TB SSD | eBay | refurbished | **$1,799.10** | — | 2026-12-04 | direct | [link](https://www.ebay.com/itm/237217852699) |
| MacBook Pro 16 M2 Max 64GB | 64GB RAM, 1TB SSD | Amazon (third-party seller) | refurbished | **$2,100.00** | 🔺 $171.00 | 2027-01-02 | direct | [link](https://www.amazon.com/dp/B0FHP6C3BL) |
| MacBook Pro 16 M4 Pro 48GB | 48GB RAM, 512GB SSD | Amazon (third-party seller) | refurbished | **$2,299.99** | — | 2027-01-02 | direct | [link](https://www.amazon.com/dp/B0DSFNC8GQ) |
| MacBook Pro 14 M3 Max 64GB | 64GB RAM, 2TB SSD | eBay | used | **$2,329.99 🔥** | 🔻 $20.00 | 2027-01-02 | direct | [link](https://www.ebay.com/itm/227685237741) |
| MacBook Pro 14 M3 Max 64GB | 64GB RAM, 1TB SSD | eBay | refurbished | **$2,490.30** | — | 2027-01-01 | direct | [link](https://www.ebay.com/itm/237209404983) |
| MacBook Pro 14 M2 Max 96GB | 96GB RAM, 2TB SSD, 12C CPU/38C GPU | eBay | refurbished | **$2,499.00** | 🔺 $8.70 | 2026-12-06 | direct | [link](https://www.ebay.com/itm/900140736857) |
| MacBook Pro 16 M3 Max 64GB | 64GB RAM, 512GB SSD | eBay | used | **$2,499.99** | — | 2027-01-02 | direct | [link](https://www.ebay.com/itm/307287309323) |
| MacBook Pro 16 M3 Max 48GB | 48GB RAM, 1TB SSD | Amazon (third-party seller) | refurbished | **$2,609.00** | — | 2026-12-02 | direct | [link](https://www.amazon.com/dp/B0CVLM2532) |
| MacBook Pro 16 M2 Max 96GB | 96GB RAM, 2TB SSD | Amazon (third-party seller) | refurbished | **$2,699.00** | — | 2026-12-15 | direct | [link](https://www.amazon.com/dp/B0HBM96LZS) |
| MacBook Pro 14 M3 Max 96GB | 96GB RAM | eBay | refurbished | **$2,789.10** | — | 2026-12-27 | direct | [link](https://www.ebay.com/itm/336923502121) |
| MacBook Pro 16 M3 Max 96GB | 96GB RAM | eBay | refurbished | **$2,924.10** | — | 2026-12-29 | direct | [link](https://www.ebay.com/itm/237218206479) |
| MacBook Pro 16 M3 Max 64GB | 64GB RAM, 1TB SSD, 16C CPU/40C GPU | Amazon (third-party seller) | refurbished | **$2,989.00** | — | 2026-12-30 | direct | [link](https://www.amazon.com/dp/B0F1Z7BR77) |
| MacBook Pro 14 M4 Max 64GB | 64GB RAM, 1TB SSD | eBay | refurbished | **$3,050.10** | — | 2027-01-02 | direct | [link](https://www.ebay.com/itm/237082123940) |
| MacBook Pro 14 M4 Max 64GB | 64GB RAM, 1TB SSD | eBay | used | **$3,079.99** | — | 2026-12-14 | direct | [link](https://www.ebay.com/itm/298636560028) |
| MacBook Pro 16 M4 Max 48GB | 48GB RAM, 1TB SSD, 16C CPU/40C GPU | Amazon (third-party seller) | new | **$3,099.95** | — | 2027-01-02 | direct | [link](https://www.amazon.com/dp/B0GSHHBP4M) |
| MacBook Pro 16 M4 Max 48GB | 48GB RAM, 1TB SSD, 16C CPU/40C GPU | Amazon | new | **$3,099.95** | new | 2026-12-31 | direct | [link](https://www.amazon.com/dp/B0GSHHBP4M) |
| MacBook Pro 16 M2 Max 96GB | 96GB RAM, 512GB SSD | eBay | refurbished | **$3,099.99** | — | 2026-12-30 | direct | [link](https://www.ebay.com/itm/900121849253) |
| MacBook Pro 16 M2 Max 96GB | 96GB RAM, 4TB SSD | eBay | used | **$3,199.00** | — | 2027-01-02 | direct | [link](https://www.ebay.com/itm/206798281226) |
| MacBook Pro 14 M4 Pro 48GB | 48GB RAM, 2TB SSD, 14C CPU/20C GPU | Apple (Certified Refurbished) | refurbished | **$3,269.00** | — | 2027-01-02 | direct | [link](https://www.apple.com/shop/product/g1ff9ll/a/Refurbished-14-inch-MacBook-Pro-Apple-M4-Pro-Chip-with-14%E2%80%91Core-CPU-and-20%E2%80%91Core-GPU-Nano-texture-display-Space-Black) |
| MacBook Pro 14 M5 Pro 64GB | 64GB RAM, 1TB SSD, 18C CPU/20C GPU | Apple (Certified Refurbished) | refurbished | **$3,269.00** | 🔺 $130.00 | 2026-12-31 | direct | [link](https://www.apple.com/shop/product/g1mh9ll/a/Refurbished-14-inch-MacBook-Pro-Apple-M5-Pro-chip-with-18%E2%80%91Core-CPU-and-20%E2%80%91Core-GPU-Nano-texture-display-Silver) |
| MacBook Pro 16 M4 Max 48GB | 48GB RAM, 1TB SSD | Amazon (third-party seller) | refurbished | **$3,272.00** | 🔺 $342.01 | 2026-11-19 | direct | [link](https://www.amazon.com/dp/B0DN25LGK8) |
| MacBook Pro 14 M2 Max 96GB | 96GB RAM, 8TB SSD | eBay | used | **$3,298.89** | — | 2027-01-02 | direct | [link](https://www.ebay.com/itm/327503849175) |
| MacBook Pro 14 M2 Max 96GB | 96GB RAM, 512GB SSD | eBay | new | **$3,299.74** | — | 2027-01-02 | direct | [link](https://www.ebay.com/itm/227398467227) |
| MacBook Pro 14 M5 Pro 48GB | 48GB RAM, 2TB SSD, 18C CPU/20C GPU | Apple (Certified Refurbished) | refurbished | **$3,359.00** | 🔺 $130.00 | 2027-01-02 | direct | [link](https://www.apple.com/shop/product/g1mj3ll/a/Refurbished-14-inch-MacBook-Pro-Apple-M5-Pro-chip-with-18%E2%80%91Core-CPU-and-20%E2%80%91Core-GPU-Nano-texture-display-Silver) |
| MacBook Pro 16 M4 Max 64GB | 64GB RAM, 2TB SSD | eBay | refurbished | **$3,379.95** | 🔺 $290.00 | 2026-12-31 | direct | [link](https://www.ebay.com/itm/900158128556) |
| MacBook Pro 16 M4 Max 64GB | 64GB RAM, 1TB SSD | Amazon (third-party seller) | refurbished | **$3,429.99** | 🔺 $130.04 | 2026-12-04 | direct | [link](https://www.amazon.com/dp/B0F1KYQBXN) |
| MacBook Pro 16 M5 Pro 48GB | 48GB RAM, 2TB SSD, 18C CPU/20C GPU | Apple (Certified Refurbished) | refurbished | **$3,479.00** | 🔺 $420.00 | 2026-12-31 | direct | [link](https://www.apple.com/shop/product/g1n01ll/a/Refurbished-16-inch-MacBook-Pro-Apple-M5-Pro-chip-with-18%E2%80%91Core-CPU-and-20%E2%80%91Core-GPU-Space-Black) |
| MacBook Pro 14 M2 Max 64GB | 64GB RAM, 2TB SSD | eBay | new | **$3,500.00** | — | 2027-01-02 | direct | [link](https://www.ebay.com/itm/375011618605) |
| MacBook Pro 16 M4 Max 64GB | 64GB RAM, 2TB SSD | eBay | used | **$3,500.00** | 🔻 $14.05 | 2027-01-02 | direct | [link](https://www.ebay.com/itm/820481185756) |
| MacBook Pro 16 M5 Pro 64GB | 64GB RAM, 1TB SSD, 18C CPU/20C GPU | Apple (Certified Refurbished) | refurbished | **$3,529.00 🔥** | 🔻 $420.00 | 2026-12-30 | direct | [link](https://www.apple.com/shop/product/g1n07ll/a/Refurbished-16-inch-MacBook-Pro-Apple-M5-Pro-chip-with-18%E2%80%91Core-CPU-and-20%E2%80%91Core-GPU-Nano-texture-display-Space-Black) |
| MacBook Pro 14 M3 Max 128GB | 128GB RAM | eBay | refurbished | **$3,558.60** | — | 2026-12-23 | direct | [link](https://www.ebay.com/itm/237217850842) |
| MacBook Pro 16 M5 Pro 48GB | 48GB RAM, 1TB SSD, 18C CPU/20C GPU | Amazon | new | **$3,559.99 🔥** | new | 2026-12-09 | direct | [link](https://www.amazon.com/dp/B0GR11PFM2) |
| MacBook Pro 14 M5 Pro 48GB | 48GB RAM, 1TB SSD, 15C CPU/16C GPU | Amazon (third-party seller) | new | **$3,599.00** | 🔺 $350.00 | 2027-01-02 | direct | [link](https://www.amazon.com/dp/B0H4FDN7Y4) |
| MacBook Pro 14 M3 Max 64GB | 64GB RAM, 2TB SSD | eBay | new | **$3,599.99** | 🔻 $100.00 | 2027-01-02 | direct | [link](https://www.ebay.com/itm/236127680110) |
| MacBook Pro 14 M5 Pro 64GB | 64GB RAM, 1TB SSD | Amazon (third-party seller) | new | **$3,699.00** | — | 2026-12-16 | direct | [link](https://www.amazon.com/dp/B0GVPWTR1T) |
| MacBook Pro 16 M4 Max 48GB | 48GB RAM, 1TB SSD, 16C CPU/40C GPU | Apple (Certified Refurbished) | refurbished | **$3,739.00** | — | 2026-11-26 | direct | [link](https://www.apple.com/shop/product/fx313ll/a/Refurbished-16-inch-MacBook-Pro-Apple-M4-Max-Chip-with-16%E2%80%91Core-CPU-and-40%E2%80%91Core-GPU-Space-Black) |
| MacBook Pro 14 M3 Max 128GB | 128GB RAM, 1TB SSD | eBay | used | **$3,799.00** | — | 2027-01-02 | direct | [link](https://www.ebay.com/itm/960304730873) |
| MacBook Pro 16 M3 Max 128GB | 128GB RAM, 1TB SSD | eBay | used | **$3,799.00** | — | 2026-12-23 | direct | [link](https://www.ebay.com/itm/336935371218) |
| MacBook Pro 14 M5 Max 48GB | 48GB RAM, 2TB SSD, 18C CPU/40C GPU | Apple (Certified Refurbished) | refurbished | **$3,989.00** | — | 2027-01-02 | direct | [link](https://www.apple.com/shop/product/g1mnell/a/Refurbished-14-inch-MacBook-Pro-Apple-M5-Max-chip-with-18%E2%80%91Core-CPU-and-40%E2%80%91Core-GPU-Space-Black) |
| MacBook Pro 16 M3 Max 96GB | 96GB RAM, 1TB SSD | eBay | used | **$3,990.00** | — | 2027-01-02 | direct | [link](https://www.ebay.com/itm/277060197180) |
| MacBook Pro 14 M5 Max 64GB | 64GB RAM, 2TB SSD, 18C CPU/40C GPU | eBay | refurbished | **$4,099.00** | — | 2026-12-30 | direct | [link](https://www.ebay.com/itm/307285973817) |
| MacBook Pro 16 M5 Pro 48GB | 48GB RAM, 2TB SSD, 18C CPU/20C GPU | Amazon (third-party seller) | new | **$4,099.00** | — | 2027-01-02 | direct | [link](https://www.amazon.com/dp/B0GV5ZCZ44) |
| MacBook Pro 16 M5 Max 48GB | 48GB RAM, 2TB SSD, 18C CPU/40C GPU | Amazon | new | **$4,149.00** | 🔻 $350.00 | 2026-11-18 | direct | [link](https://www.amazon.com/dp/B0GR1G6V6H) |
| MacBook Pro 16 M5 Max 48GB | 48GB RAM, 2TB SSD, 18C CPU/40C GPU | Apple (Certified Refurbished) | refurbished | **$4,249.00** | — | 2027-01-02 | direct | [link](https://www.apple.com/shop/product/fge94ll/a/Refurbished-16-inch-MacBook-Pro-Apple-M5-Max-chip-with-18%E2%80%91Core-CPU-and-40%E2%80%91Core-GPU-Silver) |
| MacBook Pro 16 M4 Pro 48GB | 48GB RAM, 4TB SSD, 14C CPU/20C GPU | Apple (Certified Refurbished) | refurbished | **$4,249.00** | — | 2027-01-02 | direct | [link](https://www.apple.com/shop/product/g1fu5ll/a/refurbished-16-inch-macbook-pro-apple-m4-pro-chip-with-14%E2%80%91core-cpu-and-20%E2%80%91core-gpu-space-black) |
| MacBook Pro 16 M4 Max 64GB | 64GB RAM, 2TB SSD | eBay | new | **$4,299.99** | — | 2026-12-23 | direct | [link](https://www.ebay.com/itm/307341851935) |
| MacBook Pro 16 M3 Max 128GB | 128GB RAM, 8TB SSD | eBay | refurbished | **$4,399.00** | 🔺 $600.00 | 2027-01-02 | direct | [link](https://www.ebay.com/itm/336972404836) |
| MacBook Pro 14 M4 Max 64GB | 64GB RAM, 4TB SSD | eBay | new | **$4,399.99** | — | 2026-12-09 | direct | [link](https://www.ebay.com/itm/820343708882) |
| MacBook Pro 14 M5 Max 64GB | 64GB RAM, 2TB SSD | eBay | used | **$4,399.99** | — | 2027-01-02 | direct | [link](https://www.ebay.com/itm/147739462131) |
| MacBook Pro 16 M4 Max 128GB | 128GB RAM, 4TB SSD | eBay | refurbished | **$4,449.95** | — | 2026-12-23 | direct | [link](https://www.ebay.com/itm/900187512495) |
| MacBook Pro 14 M5 Max 64GB | 64GB RAM, 2TB SSD, 18C CPU/40C GPU | Apple (Certified Refurbished) | refurbished | **$4,459.00** | — | 2026-12-31 | direct | [link](https://www.apple.com/shop/product/g1mklll/a/Refurbished-14-inch-MacBook-Pro-Apple-M5-Max-chip-with-18%E2%80%91Core-CPU-and-40%E2%80%91Core-GPU-Nano-texture-display-Silver) |
| MacBook Pro 16 M5 Max 64GB | 64GB RAM, 2TB SSD | eBay | refurbished | **$4,499.00** | — | 2026-12-12 | direct | [link](https://www.ebay.com/itm/336919749162) |
| MacBook Pro 16 M5 Pro 64GB | 64GB RAM, 1TB SSD, 18C CPU/20C GPU | Amazon (third-party seller) | new | **$4,599.00** | — | 2027-01-02 | direct | [link](https://www.amazon.com/dp/B0H7Z68CLL) |
| MacBook Pro 14 M4 Max 128GB | 128GB RAM, 2TB SSD | eBay | used | **$4,700.00** | — | 2027-01-02 | direct | [link](https://www.ebay.com/itm/880246405862) |
| MacBook Pro 16 M5 Max 64GB | 64GB RAM, 2TB SSD, 18C CPU/40C GPU | Apple (Certified Refurbished) | refurbished | **$4,719.00** | 🔺 $130.00 | 2026-12-17 | direct | [link](https://www.apple.com/shop/product/g1n24ll/a/Refurbished-16-inch-MacBook-Pro-Apple-M5-Max-chip-with-18%E2%80%91Core-CPU-and-40%E2%80%91Core-GPU-Nano-texture-display-Space-Black) |
| MacBook Pro 16 M5 Max 64GB | 64GB RAM, 2TB SSD | eBay | new | **$4,759.50** | — | 2027-01-02 | direct | [link](https://www.ebay.com/itm/127952390214) |
| MacBook Pro 16 M5 Max 48GB | 48GB RAM, 2TB SSD, 18C CPU/40C GPU | Amazon (third-party seller) | new | **$4,941.00** | — | 2026-12-07 | direct | [link](https://www.amazon.com/dp/B0GR17WKN3) |
| MacBook Pro 16 M4 Max 128GB | 128GB RAM, 1TB SSD | eBay | used | **$4,944.99** | — | 2027-01-02 | direct | [link](https://www.ebay.com/itm/900193050170) |
| MacBook Pro 16 M5 Max 64GB | 64GB RAM, 2TB SSD | eBay | used | **$4,999.00** | 🔺 $599.00 | 2027-01-02 | direct | [link](https://www.ebay.com/itm/206805252549) |
| MacBook Pro 14 M5 Max 64GB | 64GB RAM, 2TB SSD, 18C CPU/40C GPU | Amazon (third-party seller) | new | **$5,099.00** | — | 2027-01-02 | direct | [link](https://www.amazon.com/dp/B0GV55S6Y2) |
| MacBook Pro 14 M4 Max 128GB | 128GB RAM, 4TB SSD | eBay | refurbished | **$5,699.00** | — | 2026-12-26 | direct | [link](https://www.ebay.com/itm/336960023700) |
| MacBook Pro 16 M5 Max 128GB | 128GB RAM, 2TB SSD | eBay | refurbished | **$5,699.05** | — | 2026-12-23 | direct | [link](https://www.ebay.com/itm/377706150575) |
| MacBook Pro 16 M5 Max 64GB | 64GB RAM, 2TB SSD | Amazon (third-party seller) | new | **$5,799.99** | — | 2027-01-02 | direct | [link](https://www.amazon.com/dp/B0HS24RGVZ) |
| MacBook Pro 16 M5 Max 128GB | 128GB RAM, 2TB SSD | eBay | used | **$5,990.00** | — | 2027-01-02 | direct | [link](https://www.ebay.com/itm/227644004565) |
| MacBook Pro 14 M5 Max 64GB | 64GB RAM, 2TB SSD | eBay | new | **$5,999.99** | — | 2027-01-02 | direct | [link](https://www.ebay.com/itm/307212063187) |
| MacBook Pro 14 M5 Max 128GB | 128GB RAM, 2TB SSD | eBay | used | **$6,159.00** | 🔺 $784.00 | 2027-01-02 | direct | [link](https://www.ebay.com/itm/880023866326) |
| MacBook Pro 16 M4 Max 128GB | 128GB RAM, 8TB SSD | eBay | new | **$6,250.00** | — | 2026-12-28 | direct | [link](https://www.ebay.com/itm/237207082090) |
| MacBook Pro 16 M5 Max 128GB | 128GB RAM, 2TB SSD | eBay | new | **$6,500.00** | — | 2027-01-02 | direct | [link](https://www.ebay.com/itm/227683716604) |
| MacBook Pro 14 M5 Max 128GB | 128GB RAM, 4TB SSD, 18C CPU/40C GPU | Apple (Certified Refurbished) | refurbished | **$6,669.00** | 🔺 $850.00 | 2026-12-31 | direct | [link](https://www.apple.com/shop/product/g1mk7ll/a/Refurbished-14-inch-MacBook-Pro-Apple-M5-Max-chip-with-18%E2%80%91Core-CPU-and-40%E2%80%91Core-GPU-Nano-texture-display-Silver) |
| MacBook Pro 14 M5 Max 128GB | 128GB RAM, 2TB SSD, 18C CPU/40C GPU | Amazon (third-party seller) | new | **$6,699.00** | — | 2027-01-02 | direct | [link](https://www.amazon.com/dp/B0GZ4SQXGD) |
| MacBook Pro 16 M5 Max 128GB | 128GB RAM, 4TB SSD, 18C CPU/40C GPU | Apple (Certified Refurbished) | refurbished | **$6,799.00** | 🔺 $850.00 | 2026-12-17 | direct | [link](https://www.apple.com/shop/product/g1myfll/a/Refurbished-16-inch-MacBook-Pro-Apple-M5-Max-chip-with-18%E2%80%91Core-CPU-and-40%E2%80%91Core-GPU-Silver) |
| MacBook Pro 16 M5 Max 128GB | 128GB RAM, 2TB SSD, 18C CPU/40C GPU | Amazon (third-party seller) | new | **$6,999.00 🔥** | 🔻 $875.00 | 2027-01-02 | direct | [link](https://www.amazon.com/dp/B0GV1GX1F7) |
| MacBook Pro 14 M5 Max 128GB | 128GB RAM, 4TB SSD | eBay | new | **$7,599.00** | — | 2027-01-02 | direct | [link](https://www.ebay.com/itm/880034667493) |

<details>
<summary><b>MacBooks: price history</b></summary>

##### MacBook Pro 14 M1 Max 64GB — Amazon (third-party seller) (refurbished)
Low $1,599.95 · High $1,779.99 · 4 entries

| Date | Price | Basis |
|---|--:|---|
| 2026-12-21 | [$1,599.95](https://www.amazon.com/dp/B0DTMCKPX3) | direct |
| 2026-12-20 | [$1,599.95](https://www.amazon.com/dp/B0DTMCKPX3) | direct |
| 2026-12-19 | [$1,599.95](https://www.amazon.com/dp/B0DTMCKPX3) | direct |
| 2026-11-17 | [$1,779.99](https://www.amazon.com/dp/B0F8JNXBY4) | direct |

##### MacBook Pro 14 M2 Max 64GB — eBay (new)
Low $3,500.00 · High $3,500.00 · 46 entries

| Date | Price | Basis |
|---|--:|---|
| 2027-01-02 | [$3,500.00](https://www.ebay.com/itm/375011618605) | direct |
| 2027-01-01 | [$3,500.00](https://www.ebay.com/itm/375011618605) | direct |
| 2026-12-31 | [$3,500.00](https://www.ebay.com/itm/375011618605) | direct |
| 2026-12-30 | [$3,500.00](https://www.ebay.com/itm/375011618605) | direct |
| 2026-12-29 | [$3,500.00](https://www.ebay.com/itm/375011618605) | direct |
| 2026-12-28 | [$3,500.00](https://www.ebay.com/itm/375011618605) | direct |
| 2026-12-27 | [$3,500.00](https://www.ebay.com/itm/375011618605) | direct |
| 2026-12-26 | [$3,500.00](https://www.ebay.com/itm/375011618605) | direct |
| 2026-12-25 | [$3,500.00](https://www.ebay.com/itm/375011618605) | direct |
| 2026-12-24 | [$3,500.00](https://www.ebay.com/itm/375011618605) | direct |
| 2026-12-23 | [$3,500.00](https://www.ebay.com/itm/375011618605) | direct |
| 2026-12-22 | [$3,500.00](https://www.ebay.com/itm/375011618605) | direct |
| 2026-12-21 | [$3,500.00](https://www.ebay.com/itm/375011618605) | direct |
| 2026-12-20 | [$3,500.00](https://www.ebay.com/itm/375011618605) | direct |
| 2026-12-19 | [$3,500.00](https://www.ebay.com/itm/375011618605) | direct |
| 2026-12-18 | [$3,500.00](https://www.ebay.com/itm/375011618605) | direct |
| 2026-12-17 | [$3,500.00](https://www.ebay.com/itm/375011618605) | direct |
| 2026-12-16 | [$3,500.00](https://www.ebay.com/itm/375011618605) | direct |
| 2026-12-15 | [$3,500.00](https://www.ebay.com/itm/375011618605) | direct |
| 2026-12-14 | [$3,500.00](https://www.ebay.com/itm/375011618605) | direct |
| 2026-12-13 | [$3,500.00](https://www.ebay.com/itm/375011618605) | direct |
| 2026-12-12 | [$3,500.00](https://www.ebay.com/itm/375011618605) | direct |
| 2026-12-11 | [$3,500.00](https://www.ebay.com/itm/375011618605) | direct |
| 2026-12-10 | [$3,500.00](https://www.ebay.com/itm/375011618605) | direct |
| 2026-12-09 | [$3,500.00](https://www.ebay.com/itm/375011618605) | direct |
| 2026-12-08 | [$3,500.00](https://www.ebay.com/itm/375011618605) | direct |
| 2026-12-07 | [$3,500.00](https://www.ebay.com/itm/375011618605) | direct |
| 2026-12-06 | [$3,500.00](https://www.ebay.com/itm/375011618605) | direct |
| 2026-12-05 | [$3,500.00](https://www.ebay.com/itm/375011618605) | direct |
| 2026-12-04 | [$3,500.00](https://www.ebay.com/itm/375011618605) | direct |

##### MacBook Pro 14 M2 Max 64GB — eBay (refurbished)
Low $1,799.10 · High $1,799.10 · 4 entries

| Date | Price | Basis |
|---|--:|---|
| 2026-12-04 | [$1,799.10](https://www.ebay.com/itm/237217852699) | direct |
| 2026-12-03 | [$1,799.10](https://www.ebay.com/itm/237217852699) | direct |
| 2026-12-02 | [$1,799.10](https://www.ebay.com/itm/237217852699) | direct |
| 2026-12-01 | [$1,799.10](https://www.ebay.com/itm/237217852699) | direct |

##### MacBook Pro 14 M2 Max 64GB — eBay (used)
Low $1,630.00 · High $1,894.99 · 42 entries

| Date | Price | Basis |
|---|--:|---|
| 2027-01-02 | [$1,754.99](https://www.ebay.com/itm/307335196559) | direct |
| 2027-01-01 | [$1,754.99](https://www.ebay.com/itm/307335196559) | direct |
| 2026-12-31 | [$1,754.99](https://www.ebay.com/itm/307335196559) | direct |
| 2026-12-30 | [$1,754.99](https://www.ebay.com/itm/307335196559) | direct |
| 2026-12-29 | [$1,754.99](https://www.ebay.com/itm/307335196559) | direct |
| 2026-12-28 | [$1,754.99](https://www.ebay.com/itm/307335196559) | direct |
| 2026-12-27 | [$1,754.99](https://www.ebay.com/itm/307335196559) | direct |
| 2026-12-26 | [$1,630.00](https://www.ebay.com/itm/327518264628) | direct |
| 2026-12-25 | [$1,630.00](https://www.ebay.com/itm/327518264628) | direct |
| 2026-12-24 | [$1,650.00](https://www.ebay.com/itm/327518264628) | direct |
| 2026-12-23 | [$1,650.00](https://www.ebay.com/itm/327518264628) | direct |
| 2026-12-22 | [$1,680.00](https://www.ebay.com/itm/327501091185) | direct |
| 2026-12-21 | [$1,690.00](https://www.ebay.com/itm/327501091185) | direct |
| 2026-12-20 | [$1,690.00](https://www.ebay.com/itm/327501091185) | direct |
| 2026-12-19 | [$1,720.00](https://www.ebay.com/itm/327501091185) | direct |
| 2026-12-18 | [$1,740.00](https://www.ebay.com/itm/327501091185) | direct |
| 2026-12-17 | [$1,740.00](https://www.ebay.com/itm/327501091185) | direct |
| 2026-12-16 | [$1,750.00](https://www.ebay.com/itm/327501091185) | direct |
| 2026-12-15 | [$1,754.99](https://www.ebay.com/itm/307161299385) | direct |
| 2026-12-14 | [$1,769.95](https://www.ebay.com/itm/327501091185) | direct |
| 2026-12-13 | [$1,779.95](https://www.ebay.com/itm/327501091185) | direct |
| 2026-12-12 | [$1,789.95](https://www.ebay.com/itm/327501091185) | direct |
| 2026-12-11 | [$1,789.95](https://www.ebay.com/itm/327501091185) | direct |
| 2026-12-10 | [$1,799.95](https://www.ebay.com/itm/327501091185) | direct |
| 2026-12-09 | [$1,884.99](https://www.ebay.com/itm/900138472338) | direct |
| 2026-12-08 | [$1,884.99](https://www.ebay.com/itm/900138472338) | direct |
| 2026-12-07 | [$1,884.99](https://www.ebay.com/itm/900138472338) | direct |
| 2026-12-06 | [$1,884.99](https://www.ebay.com/itm/900138472338) | direct |
| 2026-12-05 | [$1,884.99](https://www.ebay.com/itm/900138472338) | direct |
| 2026-11-30 | [$1,894.99](https://www.ebay.com/itm/307297982522) | direct |

##### MacBook Pro 14 M2 Max 96GB — eBay (new)
Low $3,299.74 · High $3,299.74 · 46 entries

| Date | Price | Basis |
|---|--:|---|
| 2027-01-02 | [$3,299.74](https://www.ebay.com/itm/227398467227) | direct |
| 2027-01-01 | [$3,299.74](https://www.ebay.com/itm/227398467227) | direct |
| 2026-12-31 | [$3,299.74](https://www.ebay.com/itm/227398467227) | direct |
| 2026-12-30 | [$3,299.74](https://www.ebay.com/itm/227398467227) | direct |
| 2026-12-29 | [$3,299.74](https://www.ebay.com/itm/227398467227) | direct |
| 2026-12-28 | [$3,299.74](https://www.ebay.com/itm/227398467227) | direct |
| 2026-12-27 | [$3,299.74](https://www.ebay.com/itm/227398467227) | direct |
| 2026-12-26 | [$3,299.74](https://www.ebay.com/itm/227398467227) | direct |
| 2026-12-25 | [$3,299.74](https://www.ebay.com/itm/227398467227) | direct |
| 2026-12-24 | [$3,299.74](https://www.ebay.com/itm/227398467227) | direct |
| 2026-12-23 | [$3,299.74](https://www.ebay.com/itm/227398467227) | direct |
| 2026-12-22 | [$3,299.74](https://www.ebay.com/itm/227398467227) | direct |
| 2026-12-21 | [$3,299.74](https://www.ebay.com/itm/227398467227) | direct |
| 2026-12-20 | [$3,299.74](https://www.ebay.com/itm/227398467227) | direct |
| 2026-12-19 | [$3,299.74](https://www.ebay.com/itm/227398467227) | direct |
| 2026-12-18 | [$3,299.74](https://www.ebay.com/itm/227398467227) | direct |
| 2026-12-17 | [$3,299.74](https://www.ebay.com/itm/227398467227) | direct |
| 2026-12-16 | [$3,299.74](https://www.ebay.com/itm/227398467227) | direct |
| 2026-12-15 | [$3,299.74](https://www.ebay.com/itm/227398467227) | direct |
| 2026-12-14 | [$3,299.74](https://www.ebay.com/itm/227398467227) | direct |
| 2026-12-13 | [$3,299.74](https://www.ebay.com/itm/227398467227) | direct |
| 2026-12-12 | [$3,299.74](https://www.ebay.com/itm/227398467227) | direct |
| 2026-12-11 | [$3,299.74](https://www.ebay.com/itm/227398467227) | direct |
| 2026-12-10 | [$3,299.74](https://www.ebay.com/itm/227398467227) | direct |
| 2026-12-09 | [$3,299.74](https://www.ebay.com/itm/227398467227) | direct |
| 2026-12-08 | [$3,299.74](https://www.ebay.com/itm/227398467227) | direct |
| 2026-12-07 | [$3,299.74](https://www.ebay.com/itm/227398467227) | direct |
| 2026-12-06 | [$3,299.74](https://www.ebay.com/itm/227398467227) | direct |
| 2026-12-05 | [$3,299.74](https://www.ebay.com/itm/227398467227) | direct |
| 2026-12-04 | [$3,299.74](https://www.ebay.com/itm/227398467227) | direct |

##### MacBook Pro 14 M2 Max 96GB — eBay (refurbished)
Low $2,236.50 · High $2,499.00 · 4 entries

| Date | Price | Basis |
|---|--:|---|
| 2026-12-06 | [$2,499.00](https://www.ebay.com/itm/900140736857) | direct |
| 2026-11-30 | [$2,490.30](https://www.ebay.com/itm/237211686034) | direct |
| 2026-11-29 | [$2,236.50](https://www.ebay.com/itm/237211683001) | direct |
| 2026-11-28 | [$2,236.50](https://www.ebay.com/itm/237211683001) | direct |

##### MacBook Pro 14 M2 Max 96GB — eBay (used)
Low $2,744.99 · High $3,499.99 · 35 entries

| Date | Price | Basis |
|---|--:|---|
| 2027-01-02 | [$3,298.89](https://www.ebay.com/itm/327503849175) | direct |
| 2027-01-01 | [$3,298.89](https://www.ebay.com/itm/327503849175) | direct |
| 2026-12-31 | [$3,298.89](https://www.ebay.com/itm/327503849175) | direct |
| 2026-12-30 | [$3,298.89](https://www.ebay.com/itm/327503849175) | direct |
| 2026-12-29 | [$3,298.89](https://www.ebay.com/itm/327503849175) | direct |
| 2026-12-28 | [$3,298.89](https://www.ebay.com/itm/327503849175) | direct |
| 2026-12-27 | [$2,744.99](https://www.ebay.com/itm/307325196698) | direct |
| 2026-12-26 | [$2,744.99](https://www.ebay.com/itm/307325196698) | direct |
| 2026-12-25 | [$2,744.99](https://www.ebay.com/itm/307325196698) | direct |
| 2026-12-24 | [$2,744.99](https://www.ebay.com/itm/307325196698) | direct |
| 2026-12-23 | [$2,744.99](https://www.ebay.com/itm/307325196698) | direct |
| 2026-12-22 | [$2,744.99](https://www.ebay.com/itm/307325196698) | direct |
| 2026-12-21 | [$2,744.99](https://www.ebay.com/itm/307325196698) | direct |
| 2026-12-20 | [$2,744.99](https://www.ebay.com/itm/307325196698) | direct |
| 2026-12-19 | [$2,744.99](https://www.ebay.com/itm/307325196698) | direct |
| 2026-12-18 | [$2,744.99](https://www.ebay.com/itm/307325196698) | direct |
| 2026-12-17 | [$2,744.99](https://www.ebay.com/itm/307325196698) | direct |
| 2026-12-16 | [$2,744.99](https://www.ebay.com/itm/307325196698) | direct |
| 2026-12-15 | [$2,744.99](https://www.ebay.com/itm/307325196698) | direct |
| 2026-12-14 | [$2,744.99](https://www.ebay.com/itm/307325196698) | direct |
| 2026-12-13 | [$2,744.99](https://www.ebay.com/itm/307325196698) | direct |
| 2026-12-12 | [$2,744.99](https://www.ebay.com/itm/307325196698) | direct |
| 2026-12-11 | [$2,744.99](https://www.ebay.com/itm/307325196698) | direct |
| 2026-12-10 | [$2,744.99](https://www.ebay.com/itm/307325196698) | direct |
| 2026-12-09 | [$2,744.99](https://www.ebay.com/itm/307325196698) | direct |
| 2026-11-27 | [$3,324.99](https://www.ebay.com/itm/960183817160) | direct |
| 2026-11-26 | [$3,324.99](https://www.ebay.com/itm/960183817160) | direct |
| 2026-11-25 | [$3,324.99](https://www.ebay.com/itm/960183817160) | direct |
| 2026-11-24 | [$3,324.99](https://www.ebay.com/itm/960183817160) | direct |
| 2026-11-23 | [$3,499.99](https://www.ebay.com/itm/960183817160) | direct |

##### MacBook Pro 14 M3 Max 128GB — eBay (refurbished)
Low $3,558.60 · High $3,558.60 · 23 entries

| Date | Price | Basis |
|---|--:|---|
| 2026-12-23 | [$3,558.60](https://www.ebay.com/itm/237217850842) | direct |
| 2026-12-22 | [$3,558.60](https://www.ebay.com/itm/237217850842) | direct |
| 2026-12-21 | [$3,558.60](https://www.ebay.com/itm/237217850842) | direct |
| 2026-12-20 | [$3,558.60](https://www.ebay.com/itm/237217850842) | direct |
| 2026-12-19 | [$3,558.60](https://www.ebay.com/itm/237217850842) | direct |
| 2026-12-18 | [$3,558.60](https://www.ebay.com/itm/237217850842) | direct |
| 2026-12-17 | [$3,558.60](https://www.ebay.com/itm/237217850842) | direct |
| 2026-12-16 | [$3,558.60](https://www.ebay.com/itm/237217850842) | direct |
| 2026-12-12 | [$3,558.60](https://www.ebay.com/itm/237217850842) | direct |
| 2026-12-11 | [$3,558.60](https://www.ebay.com/itm/237217850842) | direct |
| 2026-12-10 | [$3,558.60](https://www.ebay.com/itm/237217850842) | direct |
| 2026-12-09 | [$3,558.60](https://www.ebay.com/itm/237217850842) | direct |
| 2026-12-08 | [$3,558.60](https://www.ebay.com/itm/237217850842) | direct |
| 2026-12-07 | [$3,558.60](https://www.ebay.com/itm/237217850842) | direct |
| 2026-12-06 | [$3,558.60](https://www.ebay.com/itm/237217850842) | direct |
| 2026-12-05 | [$3,558.60](https://www.ebay.com/itm/237217850842) | direct |
| 2026-12-04 | [$3,558.60](https://www.ebay.com/itm/237211694114) | direct |
| 2026-12-03 | [$3,558.60](https://www.ebay.com/itm/237211694114) | direct |
| 2026-12-02 | [$3,558.60](https://www.ebay.com/itm/237211694114) | direct |
| 2026-12-01 | [$3,558.60](https://www.ebay.com/itm/237211694114) | direct |
| 2026-11-30 | [$3,558.60](https://www.ebay.com/itm/237211694114) | direct |
| 2026-11-29 | [$3,558.60](https://www.ebay.com/itm/237211694114) | direct |
| 2026-11-28 | [$3,558.60](https://www.ebay.com/itm/237211694114) | direct |

##### MacBook Pro 14 M3 Max 128GB — eBay (used)
Low $3,799.00 · High $3,849.00 · 23 entries

| Date | Price | Basis |
|---|--:|---|
| 2027-01-02 | [$3,799.00](https://www.ebay.com/itm/960304730873) | direct |
| 2027-01-01 | [$3,799.00](https://www.ebay.com/itm/960304730873) | direct |
| 2026-12-31 | [$3,799.00](https://www.ebay.com/itm/960304730873) | direct |
| 2026-12-30 | [$3,799.00](https://www.ebay.com/itm/960304730873) | direct |
| 2026-12-29 | [$3,799.00](https://www.ebay.com/itm/960304730873) | direct |
| 2026-12-28 | [$3,799.00](https://www.ebay.com/itm/960304730873) | direct |
| 2026-12-27 | [$3,799.00](https://www.ebay.com/itm/960304730873) | direct |
| 2026-12-26 | [$3,799.00](https://www.ebay.com/itm/960304730873) | direct |
| 2026-12-25 | [$3,799.00](https://www.ebay.com/itm/960304730873) | direct |
| 2026-12-24 | [$3,799.00](https://www.ebay.com/itm/960304730873) | direct |
| 2026-12-15 | [$3,799.00](https://www.ebay.com/itm/960304730873) | direct |
| 2026-12-14 | [$3,799.00](https://www.ebay.com/itm/960304730873) | direct |
| 2026-12-13 | [$3,799.00](https://www.ebay.com/itm/960304730873) | direct |
| 2026-11-27 | [$3,849.00](https://www.ebay.com/itm/960188540623) | direct |
| 2026-11-26 | [$3,849.00](https://www.ebay.com/itm/960188540623) | direct |
| 2026-11-25 | [$3,849.00](https://www.ebay.com/itm/960188540623) | direct |
| 2026-11-24 | [$3,849.00](https://www.ebay.com/itm/960188540623) | direct |
| 2026-11-23 | [$3,849.00](https://www.ebay.com/itm/960188540623) | direct |
| 2026-11-22 | [$3,849.00](https://www.ebay.com/itm/960188540623) | direct |
| 2026-11-21 | [$3,849.00](https://www.ebay.com/itm/960188540623) | direct |
| 2026-11-20 | [$3,849.00](https://www.ebay.com/itm/960188540623) | direct |
| 2026-11-19 | [$3,849.00](https://www.ebay.com/itm/960188540623) | direct |
| 2026-11-18 | [$3,849.00](https://www.ebay.com/itm/960188540623) | direct |

##### MacBook Pro 14 M3 Max 64GB — eBay (new)
Low $3,499.99 · High $4,299.99 · 45 entries

| Date | Price | Basis |
|---|--:|---|
| 2027-01-02 | [$3,599.99](https://www.ebay.com/itm/236127680110) | direct |
| 2027-01-01 | [$3,699.99](https://www.ebay.com/itm/236127680110) | direct |
| 2026-12-31 | [$3,699.99](https://www.ebay.com/itm/236127680110) | direct |
| 2026-12-30 | [$3,699.99](https://www.ebay.com/itm/236127680110) | direct |
| 2026-12-29 | [$3,699.99](https://www.ebay.com/itm/236127680110) | direct |
| 2026-12-28 | [$3,799.99](https://www.ebay.com/itm/236127680110) | direct |
| 2026-12-27 | [$3,599.99](https://www.ebay.com/itm/236127680110) | direct |
| 2026-12-26 | [$3,699.99](https://www.ebay.com/itm/236127680110) | direct |
| 2026-12-25 | [$3,699.99](https://www.ebay.com/itm/236127680110) | direct |
| 2026-12-24 | [$3,499.99](https://www.ebay.com/itm/236127680110) | direct |
| 2026-12-23 | [$3,499.99](https://www.ebay.com/itm/236127680110) | direct |
| 2026-12-22 | [$3,499.99](https://www.ebay.com/itm/236127680110) | direct |
| 2026-12-20 | [$3,599.99](https://www.ebay.com/itm/236127680110) | direct |
| 2026-12-19 | [$3,599.99](https://www.ebay.com/itm/236127680110) | direct |
| 2026-12-18 | [$3,699.99](https://www.ebay.com/itm/236127680110) | direct |
| 2026-12-17 | [$3,599.99](https://www.ebay.com/itm/236127680110) | direct |
| 2026-12-16 | [$3,699.99](https://www.ebay.com/itm/236127680110) | direct |
| 2026-12-15 | [$3,699.99](https://www.ebay.com/itm/236127680110) | direct |
| 2026-12-14 | [$3,799.99](https://www.ebay.com/itm/236127680110) | direct |
| 2026-12-13 | [$3,799.99](https://www.ebay.com/itm/236127680110) | direct |
| 2026-12-12 | [$3,899.99](https://www.ebay.com/itm/236127680110) | direct |
| 2026-12-11 | [$3,899.99](https://www.ebay.com/itm/236127680110) | direct |
| 2026-12-10 | [$3,899.99](https://www.ebay.com/itm/236127680110) | direct |
| 2026-12-09 | [$3,799.99](https://www.ebay.com/itm/236127680110) | direct |
| 2026-12-08 | [$3,799.99](https://www.ebay.com/itm/236127680110) | direct |
| 2026-12-07 | [$3,799.99](https://www.ebay.com/itm/236127680110) | direct |
| 2026-12-06 | [$3,899.99](https://www.ebay.com/itm/236127680110) | direct |
| 2026-12-05 | [$3,899.99](https://www.ebay.com/itm/236127680110) | direct |
| 2026-12-04 | [$3,899.99](https://www.ebay.com/itm/236127680110) | direct |
| 2026-12-03 | [$3,799.99](https://www.ebay.com/itm/236127680110) | direct |

##### MacBook Pro 14 M3 Max 64GB — eBay (refurbished)
Low $2,196.00 · High $2,490.30 · 32 entries

| Date | Price | Basis |
|---|--:|---|
| 2027-01-01 | [$2,490.30](https://www.ebay.com/itm/237209404983) | direct |
| 2026-12-31 | [$2,490.30](https://www.ebay.com/itm/237209404983) | direct |
| 2026-12-28 | [$2,242.95](https://www.ebay.com/itm/307198824281) | direct |
| 2026-12-27 | [$2,242.95](https://www.ebay.com/itm/307198824281) | direct |
| 2026-12-26 | [$2,242.95](https://www.ebay.com/itm/307198824281) | direct |
| 2026-12-25 | [$2,242.95](https://www.ebay.com/itm/307198824281) | direct |
| 2026-12-24 | [$2,386.95](https://www.ebay.com/itm/298387492198) | direct |
| 2026-12-23 | [$2,386.95](https://www.ebay.com/itm/298387492198) | direct |
| 2026-12-22 | [$2,386.95](https://www.ebay.com/itm/298387492198) | direct |
| 2026-12-21 | [$2,490.30](https://www.ebay.com/itm/237209404983) | direct |
| 2026-12-20 | [$2,490.30](https://www.ebay.com/itm/237209404983) | direct |
| 2026-12-19 | [$2,490.30](https://www.ebay.com/itm/237209404983) | direct |
| 2026-12-18 | [$2,490.30](https://www.ebay.com/itm/237209404983) | direct |
| 2026-12-17 | [$2,490.30](https://www.ebay.com/itm/237209404983) | direct |
| 2026-12-16 | [$2,490.30](https://www.ebay.com/itm/237209404983) | direct |
| 2026-12-12 | [$2,490.30](https://www.ebay.com/itm/237209404983) | direct |
| 2026-12-11 | [$2,490.30](https://www.ebay.com/itm/237209404983) | direct |
| 2026-12-10 | [$2,490.30](https://www.ebay.com/itm/237209404983) | direct |
| 2026-12-09 | [$2,490.30](https://www.ebay.com/itm/237209404983) | direct |
| 2026-12-08 | [$2,490.30](https://www.ebay.com/itm/237209404983) | direct |
| 2026-12-07 | [$2,196.00](https://www.ebay.com/itm/237211682742) | direct |
| 2026-12-06 | [$2,196.00](https://www.ebay.com/itm/237211682742) | direct |
| 2026-12-05 | [$2,196.00](https://www.ebay.com/itm/237211682742) | direct |
| 2026-12-04 | [$2,196.00](https://www.ebay.com/itm/237211682742) | direct |
| 2026-12-03 | [$2,196.00](https://www.ebay.com/itm/237211682742) | direct |
| 2026-12-02 | [$2,196.00](https://www.ebay.com/itm/237211682742) | direct |
| 2026-12-01 | [$2,196.00](https://www.ebay.com/itm/237211682742) | direct |
| 2026-11-30 | [$2,196.00](https://www.ebay.com/itm/237211682560) | direct |
| 2026-11-29 | [$2,196.00](https://www.ebay.com/itm/237211682560) | direct |
| 2026-11-28 | [$2,196.00](https://www.ebay.com/itm/237211682560) | direct |

##### MacBook Pro 14 M3 Max 64GB — eBay (used)
Low $2,329.99 · High $2,599.99 · 14 entries

| Date | Price | Basis |
|---|--:|---|
| 2027-01-02 | [$2,329.99](https://www.ebay.com/itm/227685237741) | direct |
| 2026-12-30 | [$2,349.99](https://www.ebay.com/itm/327527675443) | direct |
| 2026-12-29 | [$2,349.99](https://www.ebay.com/itm/327527675443) | direct |
| 2026-12-15 | [$2,599.99](https://www.ebay.com/itm/227661838384) | direct |
| 2026-12-14 | [$2,514.99](https://www.ebay.com/itm/298665135818) | direct |
| 2026-12-13 | [$2,514.99](https://www.ebay.com/itm/298665135818) | direct |
| 2026-11-26 | [$2,514.99](https://www.ebay.com/itm/298665135818) | direct |
| 2026-11-25 | [$2,514.99](https://www.ebay.com/itm/298665135818) | direct |
| 2026-11-24 | [$2,514.99](https://www.ebay.com/itm/298665135818) | direct |
| 2026-11-23 | [$2,514.99](https://www.ebay.com/itm/298665135818) | direct |
| 2026-11-22 | [$2,514.99](https://www.ebay.com/itm/298665135818) | direct |
| 2026-11-20 | [$2,514.99](https://www.ebay.com/itm/298665135818) | direct |
| 2026-11-19 | [$2,514.99](https://www.ebay.com/itm/298665135818) | direct |
| 2026-11-18 | [$2,514.99](https://www.ebay.com/itm/298665135818) | direct |

##### MacBook Pro 14 M3 Max 96GB — eBay (refurbished)
Low $2,464.95 · High $3,099.00 · 27 entries

| Date | Price | Basis |
|---|--:|---|
| 2026-12-27 | [$2,789.10](https://www.ebay.com/itm/336923502121) | direct |
| 2026-12-26 | [$2,789.10](https://www.ebay.com/itm/336923502121) | direct |
| 2026-12-25 | [$2,464.95](https://www.ebay.com/itm/307351605357) | direct |
| 2026-12-24 | [$2,789.10](https://www.ebay.com/itm/336923502121) | direct |
| 2026-12-23 | [$2,789.10](https://www.ebay.com/itm/336923502121) | direct |
| 2026-12-22 | [$2,789.10](https://www.ebay.com/itm/336923502121) | direct |
| 2026-12-21 | [$2,789.10](https://www.ebay.com/itm/336923502121) | direct |
| 2026-12-20 | [$2,789.10](https://www.ebay.com/itm/336923502121) | direct |
| 2026-12-19 | [$2,789.10](https://www.ebay.com/itm/336923502121) | direct |
| 2026-12-18 | [$2,789.10](https://www.ebay.com/itm/336923502121) | direct |
| 2026-12-17 | [$2,696.07](https://www.ebay.com/itm/900170501326) | direct |
| 2026-12-16 | [$2,789.10](https://www.ebay.com/itm/336923502121) | direct |
| 2026-12-15 | [$2,899.00](https://www.ebay.com/itm/900170501326) | direct |
| 2026-12-14 | [$3,099.00](https://www.ebay.com/itm/336923502121) | direct |
| 2026-12-13 | [$3,099.00](https://www.ebay.com/itm/336923502121) | direct |
| 2026-12-12 | [$2,789.10](https://www.ebay.com/itm/336923502121) | direct |
| 2026-12-11 | [$2,789.10](https://www.ebay.com/itm/336923502121) | direct |
| 2026-12-10 | [$2,789.10](https://www.ebay.com/itm/336923502121) | direct |
| 2026-12-09 | [$2,789.10](https://www.ebay.com/itm/336923502121) | direct |
| 2026-12-08 | [$2,789.10](https://www.ebay.com/itm/336923502121) | direct |
| 2026-12-07 | [$2,789.10](https://www.ebay.com/itm/336923502121) | direct |
| 2026-12-06 | [$2,789.10](https://www.ebay.com/itm/336923502121) | direct |
| 2026-12-05 | [$2,789.10](https://www.ebay.com/itm/336923502121) | direct |
| 2026-12-04 | [$2,789.10](https://www.ebay.com/itm/336923502121) | direct |
| 2026-12-03 | [$2,789.10](https://www.ebay.com/itm/336923502121) | direct |
| 2026-12-02 | [$2,789.10](https://www.ebay.com/itm/336923502121) | direct |
| 2026-12-01 | [$2,789.10](https://www.ebay.com/itm/336923502121) | direct |

##### MacBook Pro 14 M4 Max 128GB — eBay (refurbished)
Low $3,405.60 · High $5,799.00 · 13 entries

| Date | Price | Basis |
|---|--:|---|
| 2026-12-26 | [$5,699.00](https://www.ebay.com/itm/336960023700) | direct |
| 2026-12-25 | [$5,699.00](https://www.ebay.com/itm/336960023700) | direct |
| 2026-12-21 | [$5,799.00](https://www.ebay.com/itm/336942608480) | direct |
| 2026-12-20 | [$5,799.00](https://www.ebay.com/itm/336942608480) | direct |
| 2026-12-19 | [$5,799.00](https://www.ebay.com/itm/336942608480) | direct |
| 2026-12-05 | [$4,249.80](https://www.ebay.com/itm/336919748540) | direct |
| 2026-12-04 | [$4,249.80](https://www.ebay.com/itm/336919748540) | direct |
| 2026-12-03 | [$4,249.80](https://www.ebay.com/itm/336919748540) | direct |
| 2026-12-02 | [$4,249.80](https://www.ebay.com/itm/336919748540) | direct |
| 2026-12-01 | [$4,249.80](https://www.ebay.com/itm/336919748540) | direct |
| 2026-11-30 | [$3,466.80](https://www.ebay.com/itm/336919748450) | direct |
| 2026-11-29 | [$3,466.80](https://www.ebay.com/itm/336919748450) | direct |
| 2026-11-28 | [$3,405.60](https://www.ebay.com/itm/237211693940) | direct |

##### MacBook Pro 14 M4 Max 128GB — eBay (used)
Low $4,049.50 · High $4,769.00 · 30 entries

| Date | Price | Basis |
|---|--:|---|
| 2027-01-02 | [$4,700.00](https://www.ebay.com/itm/880246405862) | direct |
| 2027-01-01 | [$4,700.00](https://www.ebay.com/itm/880246405862) | direct |
| 2026-12-31 | [$4,700.00](https://www.ebay.com/itm/880246405862) | direct |
| 2026-12-30 | [$4,700.00](https://www.ebay.com/itm/880246405862) | direct |
| 2026-12-29 | [$4,769.00](https://www.ebay.com/itm/128275237255) | direct |
| 2026-12-28 | [$4,499.00](https://www.ebay.com/itm/227680954073) | direct |
| 2026-12-27 | [$4,049.50](https://www.ebay.com/itm/336963150937) | direct |
| 2026-12-18 | [$4,600.00](https://www.ebay.com/itm/860183351308) | direct |
| 2026-12-17 | [$4,600.00](https://www.ebay.com/itm/860183351308) | direct |
| 2026-12-16 | [$4,600.00](https://www.ebay.com/itm/860183351308) | direct |
| 2026-12-15 | [$4,600.00](https://www.ebay.com/itm/860183351308) | direct |
| 2026-12-14 | [$4,680.00](https://www.ebay.com/itm/327507302850) | direct |
| 2026-12-13 | [$4,700.00](https://www.ebay.com/itm/860183351308) | direct |
| 2026-12-12 | [$4,700.00](https://www.ebay.com/itm/860183351308) | direct |
| 2026-12-11 | [$4,700.00](https://www.ebay.com/itm/860183351308) | direct |
| 2026-12-10 | [$4,700.00](https://www.ebay.com/itm/860183351308) | direct |
| 2026-12-09 | [$4,700.00](https://www.ebay.com/itm/860183351308) | direct |
| 2026-12-08 | [$4,700.00](https://www.ebay.com/itm/860183351308) | direct |
| 2026-12-07 | [$4,399.00](https://www.ebay.com/itm/407411189990) | direct |
| 2026-12-06 | [$4,499.00](https://www.ebay.com/itm/407411189990) | direct |
| 2026-11-27 | [$4,699.00](https://www.ebay.com/itm/407205046476) | direct |
| 2026-11-26 | [$4,699.00](https://www.ebay.com/itm/407205046476) | direct |
| 2026-11-25 | [$4,699.00](https://www.ebay.com/itm/407205046476) | direct |
| 2026-11-24 | [$4,699.00](https://www.ebay.com/itm/407205046476) | direct |
| 2026-11-23 | [$4,199.00](https://www.ebay.com/itm/960175867500) | direct |
| 2026-11-22 | [$4,199.00](https://www.ebay.com/itm/960175867500) | direct |
| 2026-11-21 | [$4,199.00](https://www.ebay.com/itm/960175867500) | direct |
| 2026-11-20 | [$4,199.00](https://www.ebay.com/itm/960175867500) | direct |
| 2026-11-19 | [$4,449.00](https://www.ebay.com/itm/960175867500) | direct |
| 2026-11-18 | [$4,449.00](https://www.ebay.com/itm/960175867500) | direct |

##### MacBook Pro 14 M4 Max 64GB — eBay (new)
Low $4,399.99 · High $4,499.99 · 22 entries

| Date | Price | Basis |
|---|--:|---|
| 2026-12-09 | [$4,399.99](https://www.ebay.com/itm/820343708882) | direct |
| 2026-12-08 | [$4,399.99](https://www.ebay.com/itm/820343708882) | direct |
| 2026-12-07 | [$4,399.99](https://www.ebay.com/itm/820343708882) | direct |
| 2026-12-06 | [$4,399.99](https://www.ebay.com/itm/820343708882) | direct |
| 2026-12-05 | [$4,399.99](https://www.ebay.com/itm/820343708882) | direct |
| 2026-12-04 | [$4,399.99](https://www.ebay.com/itm/820343708882) | direct |
| 2026-12-03 | [$4,399.99](https://www.ebay.com/itm/820343708882) | direct |
| 2026-12-02 | [$4,399.99](https://www.ebay.com/itm/820343708882) | direct |
| 2026-12-01 | [$4,499.99](https://www.ebay.com/itm/820343708882) | direct |
| 2026-11-30 | [$4,499.99](https://www.ebay.com/itm/820343708882) | direct |
| 2026-11-29 | [$4,499.99](https://www.ebay.com/itm/820343708882) | direct |
| 2026-11-28 | [$4,499.99](https://www.ebay.com/itm/820343708882) | direct |
| 2026-11-27 | [$4,499.99](https://www.ebay.com/itm/820343708882) | direct |
| 2026-11-26 | [$4,499.99](https://www.ebay.com/itm/820343708882) | direct |
| 2026-11-25 | [$4,499.99](https://www.ebay.com/itm/820343708882) | direct |
| 2026-11-24 | [$4,499.99](https://www.ebay.com/itm/820343708882) | direct |
| 2026-11-23 | [$4,499.99](https://www.ebay.com/itm/820343708882) | direct |
| 2026-11-22 | [$4,499.99](https://www.ebay.com/itm/820343708882) | direct |
| 2026-11-21 | [$4,499.99](https://www.ebay.com/itm/820343708882) | direct |
| 2026-11-20 | [$4,499.99](https://www.ebay.com/itm/820343708882) | direct |
| 2026-11-19 | [$4,499.99](https://www.ebay.com/itm/820343708882) | direct |
| 2026-11-18 | [$4,499.99](https://www.ebay.com/itm/820343708882) | direct |

##### MacBook Pro 14 M4 Max 64GB — eBay (refurbished)
Low $2,609.10 · High $3,050.10 · 37 entries

| Date | Price | Basis |
|---|--:|---|
| 2027-01-02 | [$3,050.10](https://www.ebay.com/itm/237082123940) | direct |
| 2027-01-01 | [$3,050.10](https://www.ebay.com/itm/237082123940) | direct |
| 2026-12-31 | [$3,050.10](https://www.ebay.com/itm/237082123940) | direct |
| 2026-12-30 | [$3,050.10](https://www.ebay.com/itm/237082123940) | direct |
| 2026-12-29 | [$3,050.10](https://www.ebay.com/itm/237082123940) | direct |
| 2026-12-28 | [$3,050.10](https://www.ebay.com/itm/237082123940) | direct |
| 2026-12-27 | [$3,050.10](https://www.ebay.com/itm/237082123940) | direct |
| 2026-12-26 | [$3,050.10](https://www.ebay.com/itm/237082123940) | direct |
| 2026-12-25 | [$2,999.00](https://www.ebay.com/itm/307335435375) | direct |
| 2026-12-24 | [$2,999.00](https://www.ebay.com/itm/307335435375) | direct |
| 2026-12-23 | [$2,999.00](https://www.ebay.com/itm/307335435375) | direct |
| 2026-12-22 | [$2,999.00](https://www.ebay.com/itm/307335435375) | direct |
| 2026-12-21 | [$2,999.00](https://www.ebay.com/itm/307335435375) | direct |
| 2026-12-20 | [$2,999.00](https://www.ebay.com/itm/307335435375) | direct |
| 2026-12-19 | [$2,999.00](https://www.ebay.com/itm/307335435375) | direct |
| 2026-12-18 | [$2,999.00](https://www.ebay.com/itm/307335435375) | direct |
| 2026-12-17 | [$2,999.00](https://www.ebay.com/itm/307335435375) | direct |
| 2026-12-16 | [$3,029.00](https://www.ebay.com/itm/307335435375) | direct |
| 2026-12-15 | [$3,029.00](https://www.ebay.com/itm/307335435375) | direct |
| 2026-12-12 | [$3,050.10](https://www.ebay.com/itm/237082123940) | direct |
| 2026-12-11 | [$3,050.10](https://www.ebay.com/itm/237082123940) | direct |
| 2026-12-10 | [$3,050.10](https://www.ebay.com/itm/237082123940) | direct |
| 2026-12-09 | [$3,050.10](https://www.ebay.com/itm/237082123940) | direct |
| 2026-12-08 | [$3,050.10](https://www.ebay.com/itm/237082123940) | direct |
| 2026-12-07 | [$3,050.10](https://www.ebay.com/itm/237082123940) | direct |
| 2026-12-06 | [$3,050.10](https://www.ebay.com/itm/237082123940) | direct |
| 2026-12-05 | [$3,050.10](https://www.ebay.com/itm/237082123940) | direct |
| 2026-12-04 | [$3,050.10](https://www.ebay.com/itm/237082123940) | direct |
| 2026-12-03 | [$3,050.10](https://www.ebay.com/itm/237082123940) | direct |
| 2026-12-02 | [$3,050.10](https://www.ebay.com/itm/237082123940) | direct |

##### MacBook Pro 14 M4 Max 64GB — eBay (used)
Low $3,079.99 · High $3,079.99 · 9 entries

| Date | Price | Basis |
|---|--:|---|
| 2026-12-14 | [$3,079.99](https://www.ebay.com/itm/298636560028) | direct |
| 2026-12-13 | [$3,079.99](https://www.ebay.com/itm/298636560028) | direct |
| 2026-11-24 | [$3,079.99](https://www.ebay.com/itm/298636560028) | direct |
| 2026-11-23 | [$3,079.99](https://www.ebay.com/itm/298636560028) | direct |
| 2026-11-22 | [$3,079.99](https://www.ebay.com/itm/298636560028) | direct |
| 2026-11-21 | [$3,079.99](https://www.ebay.com/itm/298636560028) | direct |
| 2026-11-20 | [$3,079.99](https://www.ebay.com/itm/298636560028) | direct |
| 2026-11-19 | [$3,079.99](https://www.ebay.com/itm/298636560028) | direct |
| 2026-11-18 | [$3,079.99](https://www.ebay.com/itm/298636560028) | direct |

##### MacBook Pro 14 M4 Pro 48GB — Apple (Certified Refurbished) (refurbished)
Low $3,269.00 · High $3,269.00 · 47 entries

| Date | Price | Basis |
|---|--:|---|
| 2027-01-02 | [$3,269.00](https://www.apple.com/shop/product/g1ff9ll/a/Refurbished-14-inch-MacBook-Pro-Apple-M4-Pro-Chip-with-14%E2%80%91Core-CPU-and-20%E2%80%91Core-GPU-Nano-texture-display-Space-Black) | direct |
| 2027-01-01 | [$3,269.00](https://www.apple.com/shop/product/g1ff9ll/a/Refurbished-14-inch-MacBook-Pro-Apple-M4-Pro-Chip-with-14%E2%80%91Core-CPU-and-20%E2%80%91Core-GPU-Nano-texture-display-Space-Black) | direct |
| 2026-12-31 | [$3,269.00](https://www.apple.com/shop/product/g1ff9ll/a/Refurbished-14-inch-MacBook-Pro-Apple-M4-Pro-Chip-with-14%E2%80%91Core-CPU-and-20%E2%80%91Core-GPU-Nano-texture-display-Space-Black) | direct |
| 2026-12-30 | [$3,269.00](https://www.apple.com/shop/product/g1ff9ll/a/Refurbished-14-inch-MacBook-Pro-Apple-M4-Pro-Chip-with-14%E2%80%91Core-CPU-and-20%E2%80%91Core-GPU-Nano-texture-display-Space-Black) | direct |
| 2026-12-29 | [$3,269.00](https://www.apple.com/shop/product/g1ff9ll/a/Refurbished-14-inch-MacBook-Pro-Apple-M4-Pro-Chip-with-14%E2%80%91Core-CPU-and-20%E2%80%91Core-GPU-Nano-texture-display-Space-Black) | direct |
| 2026-12-28 | [$3,269.00](https://www.apple.com/shop/product/g1ff9ll/a/Refurbished-14-inch-MacBook-Pro-Apple-M4-Pro-Chip-with-14%E2%80%91Core-CPU-and-20%E2%80%91Core-GPU-Nano-texture-display-Space-Black) | direct |
| 2026-12-27 | [$3,269.00](https://www.apple.com/shop/product/g1ff9ll/a/Refurbished-14-inch-MacBook-Pro-Apple-M4-Pro-Chip-with-14%E2%80%91Core-CPU-and-20%E2%80%91Core-GPU-Nano-texture-display-Space-Black) | direct |
| 2026-12-26 | [$3,269.00](https://www.apple.com/shop/product/g1ff9ll/a/Refurbished-14-inch-MacBook-Pro-Apple-M4-Pro-Chip-with-14%E2%80%91Core-CPU-and-20%E2%80%91Core-GPU-Nano-texture-display-Space-Black) | direct |
| 2026-12-25 | [$3,269.00](https://www.apple.com/shop/product/g1ff9ll/a/Refurbished-14-inch-MacBook-Pro-Apple-M4-Pro-Chip-with-14%E2%80%91Core-CPU-and-20%E2%80%91Core-GPU-Nano-texture-display-Space-Black) | direct |
| 2026-12-24 | [$3,269.00](https://www.apple.com/shop/product/g1ff9ll/a/Refurbished-14-inch-MacBook-Pro-Apple-M4-Pro-Chip-with-14%E2%80%91Core-CPU-and-20%E2%80%91Core-GPU-Nano-texture-display-Space-Black) | direct |
| 2026-12-23 | [$3,269.00](https://www.apple.com/shop/product/g1ff9ll/a/Refurbished-14-inch-MacBook-Pro-Apple-M4-Pro-Chip-with-14%E2%80%91Core-CPU-and-20%E2%80%91Core-GPU-Nano-texture-display-Space-Black) | direct |
| 2026-12-22 | [$3,269.00](https://www.apple.com/shop/product/g1ff9ll/a/Refurbished-14-inch-MacBook-Pro-Apple-M4-Pro-Chip-with-14%E2%80%91Core-CPU-and-20%E2%80%91Core-GPU-Nano-texture-display-Space-Black) | direct |
| 2026-12-21 | [$3,269.00](https://www.apple.com/shop/product/g1ff9ll/a/Refurbished-14-inch-MacBook-Pro-Apple-M4-Pro-Chip-with-14%E2%80%91Core-CPU-and-20%E2%80%91Core-GPU-Nano-texture-display-Space-Black) | direct |
| 2026-12-20 | [$3,269.00](https://www.apple.com/shop/product/g1ff9ll/a/Refurbished-14-inch-MacBook-Pro-Apple-M4-Pro-Chip-with-14%E2%80%91Core-CPU-and-20%E2%80%91Core-GPU-Nano-texture-display-Space-Black) | direct |
| 2026-12-19 | [$3,269.00](https://www.apple.com/shop/product/g1ff9ll/a/Refurbished-14-inch-MacBook-Pro-Apple-M4-Pro-Chip-with-14%E2%80%91Core-CPU-and-20%E2%80%91Core-GPU-Nano-texture-display-Space-Black) | direct |
| 2026-12-18 | [$3,269.00](https://www.apple.com/shop/product/g1ff9ll/a/Refurbished-14-inch-MacBook-Pro-Apple-M4-Pro-Chip-with-14%E2%80%91Core-CPU-and-20%E2%80%91Core-GPU-Nano-texture-display-Space-Black) | direct |
| 2026-12-17 | [$3,269.00](https://www.apple.com/shop/product/g1ff9ll/a/Refurbished-14-inch-MacBook-Pro-Apple-M4-Pro-Chip-with-14%E2%80%91Core-CPU-and-20%E2%80%91Core-GPU-Nano-texture-display-Space-Black) | direct |
| 2026-12-16 | [$3,269.00](https://www.apple.com/shop/product/g1ff9ll/a/Refurbished-14-inch-MacBook-Pro-Apple-M4-Pro-Chip-with-14%E2%80%91Core-CPU-and-20%E2%80%91Core-GPU-Nano-texture-display-Space-Black) | direct |
| 2026-12-15 | [$3,269.00](https://www.apple.com/shop/product/g1ff9ll/a/Refurbished-14-inch-MacBook-Pro-Apple-M4-Pro-Chip-with-14%E2%80%91Core-CPU-and-20%E2%80%91Core-GPU-Nano-texture-display-Space-Black) | direct |
| 2026-12-14 | [$3,269.00](https://www.apple.com/shop/product/g1ff9ll/a/Refurbished-14-inch-MacBook-Pro-Apple-M4-Pro-Chip-with-14%E2%80%91Core-CPU-and-20%E2%80%91Core-GPU-Nano-texture-display-Space-Black) | direct |
| 2026-12-13 | [$3,269.00](https://www.apple.com/shop/product/g1ff9ll/a/Refurbished-14-inch-MacBook-Pro-Apple-M4-Pro-Chip-with-14%E2%80%91Core-CPU-and-20%E2%80%91Core-GPU-Nano-texture-display-Space-Black) | direct |
| 2026-12-12 | [$3,269.00](https://www.apple.com/shop/product/g1ff9ll/a/Refurbished-14-inch-MacBook-Pro-Apple-M4-Pro-Chip-with-14%E2%80%91Core-CPU-and-20%E2%80%91Core-GPU-Nano-texture-display-Space-Black) | direct |
| 2026-12-11 | [$3,269.00](https://www.apple.com/shop/product/g1ff9ll/a/Refurbished-14-inch-MacBook-Pro-Apple-M4-Pro-Chip-with-14%E2%80%91Core-CPU-and-20%E2%80%91Core-GPU-Nano-texture-display-Space-Black) | direct |
| 2026-12-10 | [$3,269.00](https://www.apple.com/shop/product/g1ff9ll/a/Refurbished-14-inch-MacBook-Pro-Apple-M4-Pro-Chip-with-14%E2%80%91Core-CPU-and-20%E2%80%91Core-GPU-Nano-texture-display-Space-Black) | direct |
| 2026-12-09 | [$3,269.00](https://www.apple.com/shop/product/g1ff9ll/a/Refurbished-14-inch-MacBook-Pro-Apple-M4-Pro-Chip-with-14%E2%80%91Core-CPU-and-20%E2%80%91Core-GPU-Nano-texture-display-Space-Black) | direct |
| 2026-12-08 | [$3,269.00](https://www.apple.com/shop/product/g1ff9ll/a/Refurbished-14-inch-MacBook-Pro-Apple-M4-Pro-Chip-with-14%E2%80%91Core-CPU-and-20%E2%80%91Core-GPU-Nano-texture-display-Space-Black) | direct |
| 2026-12-07 | [$3,269.00](https://www.apple.com/shop/product/g1ff9ll/a/Refurbished-14-inch-MacBook-Pro-Apple-M4-Pro-Chip-with-14%E2%80%91Core-CPU-and-20%E2%80%91Core-GPU-Nano-texture-display-Space-Black) | direct |
| 2026-12-06 | [$3,269.00](https://www.apple.com/shop/product/g1ff9ll/a/Refurbished-14-inch-MacBook-Pro-Apple-M4-Pro-Chip-with-14%E2%80%91Core-CPU-and-20%E2%80%91Core-GPU-Nano-texture-display-Space-Black) | direct |
| 2026-12-05 | [$3,269.00](https://www.apple.com/shop/product/g1ff9ll/a/Refurbished-14-inch-MacBook-Pro-Apple-M4-Pro-Chip-with-14%E2%80%91Core-CPU-and-20%E2%80%91Core-GPU-Nano-texture-display-Space-Black) | direct |
| 2026-12-04 | [$3,269.00](https://www.apple.com/shop/product/g1ff9ll/a/Refurbished-14-inch-MacBook-Pro-Apple-M4-Pro-Chip-with-14%E2%80%91Core-CPU-and-20%E2%80%91Core-GPU-Nano-texture-display-Space-Black) | direct |

##### MacBook Pro 14 M5 Max 128GB — Amazon (third-party seller) (new)
Low $6,699.00 · High $6,699.00 · 30 entries

| Date | Price | Basis |
|---|--:|---|
| 2027-01-02 | [$6,699.00](https://www.amazon.com/dp/B0GZ4SQXGD) | direct |
| 2027-01-01 | [$6,699.00](https://www.amazon.com/dp/B0GZ4SQXGD) | direct |
| 2026-12-31 | [$6,699.00](https://www.amazon.com/dp/B0GZ4SQXGD) | direct |
| 2026-12-30 | [$6,699.00](https://www.amazon.com/dp/B0GZ4SQXGD) | direct |
| 2026-12-29 | [$6,699.00](https://www.amazon.com/dp/B0GZ4SQXGD) | direct |
| 2026-12-28 | [$6,699.00](https://www.amazon.com/dp/B0GZ4SQXGD) | direct |
| 2026-12-27 | [$6,699.00](https://www.amazon.com/dp/B0GZ4SQXGD) | direct |
| 2026-12-26 | [$6,699.00](https://www.amazon.com/dp/B0GZ4SQXGD) | direct |
| 2026-12-25 | [$6,699.00](https://www.amazon.com/dp/B0GZ4SQXGD) | direct |
| 2026-12-24 | [$6,699.00](https://www.amazon.com/dp/B0GZ4SQXGD) | direct |
| 2026-12-23 | [$6,699.00](https://www.amazon.com/dp/B0GZ4SQXGD) | direct |
| 2026-12-22 | [$6,699.00](https://www.amazon.com/dp/B0GZ4SQXGD) | direct |
| 2026-12-21 | [$6,699.00](https://www.amazon.com/dp/B0GZ4SQXGD) | direct |
| 2026-12-20 | [$6,699.00](https://www.amazon.com/dp/B0GZ4SQXGD) | direct |
| 2026-12-19 | [$6,699.00](https://www.amazon.com/dp/B0GZ4SQXGD) | direct |
| 2026-12-18 | [$6,699.00](https://www.amazon.com/dp/B0GZ4SQXGD) | direct |
| 2026-12-17 | [$6,699.00](https://www.amazon.com/dp/B0GZ4SQXGD) | direct |
| 2026-12-14 | [$6,699.00](https://www.amazon.com/dp/B0GZ4SQXGD) | direct |
| 2026-12-13 | [$6,699.00](https://www.amazon.com/dp/B0GZ4SQXGD) | direct |
| 2026-12-12 | [$6,699.00](https://www.amazon.com/dp/B0GZ4SQXGD) | direct |
| 2026-12-11 | [$6,699.00](https://www.amazon.com/dp/B0GZ4SQXGD) | direct |
| 2026-12-10 | [$6,699.00](https://www.amazon.com/dp/B0H1T4GWX6) | direct |
| 2026-12-09 | [$6,699.00](https://www.amazon.com/dp/B0H1T4GWX6) | direct |
| 2026-12-08 | [$6,699.00](https://www.amazon.com/dp/B0H1T4GWX6) | direct |
| 2026-12-07 | [$6,699.00](https://www.amazon.com/dp/B0H1T4GWX6) | direct |
| 2026-12-06 | [$6,699.00](https://www.amazon.com/dp/B0H1T4GWX6) | direct |
| 2026-12-05 | [$6,699.00](https://www.amazon.com/dp/B0H1T4GWX6) | direct |
| 2026-12-04 | [$6,699.00](https://www.amazon.com/dp/B0GZ4SQXGD) | direct |
| 2026-11-18 | [$6,699.00](https://www.amazon.com/dp/B0GZ4SQXGD) | direct |
| 2026-11-17 | [$6,699.00](https://www.amazon.com/dp/B0GZ4SQXGD) | direct |

##### MacBook Pro 14 M5 Max 128GB — Apple (Certified Refurbished) (refurbished)
Low $5,689.00 · High $8,369.00 · 7 entries

| Date | Price | Basis |
|---|--:|---|
| 2026-12-31 | [$6,669.00](https://www.apple.com/shop/product/g1mk7ll/a/Refurbished-14-inch-MacBook-Pro-Apple-M5-Max-chip-with-18%E2%80%91Core-CPU-and-40%E2%80%91Core-GPU-Nano-texture-display-Silver) | direct |
| 2026-12-12 | [$5,819.00](https://www.apple.com/shop/product/g1mk5ll/a/Refurbished-14-inch-MacBook-Pro-Apple-M5-Max-chip-with-18%E2%80%91Core-CPU-and-40%E2%80%91Core-GPU-Nano-texture-display-Silver) | direct |
| 2026-12-11 | [$5,819.00](https://www.apple.com/shop/product/g1mk5ll/a/Refurbished-14-inch-MacBook-Pro-Apple-M5-Max-chip-with-18%E2%80%91Core-CPU-and-40%E2%80%91Core-GPU-Nano-texture-display-Silver) | direct |
| 2026-12-10 | [$5,819.00](https://www.apple.com/shop/product/g1mk5ll/a/Refurbished-14-inch-MacBook-Pro-Apple-M5-Max-chip-with-18%E2%80%91Core-CPU-and-40%E2%80%91Core-GPU-Nano-texture-display-Silver) | direct |
| 2026-12-09 | [$5,689.00](https://www.apple.com/shop/product/g1mn4ll/a/Refurbished-14-inch-MacBook-Pro-Apple-M5-Max-chip-with-18%E2%80%91Core-CPU-and-40%E2%80%91Core-GPU-Space-Black) | direct |
| 2026-12-08 | [$5,819.00](https://www.apple.com/shop/product/g1mn5ll/a/Refurbished-14-inch-MacBook-Pro-Apple-M5-Max-chip-with-18%E2%80%91Core-CPU-and-40%E2%80%91Core-GPU-Nano-texture-display-Space-Black) | direct |
| 2026-11-19 | [$8,369.00](https://www.apple.com/shop/product/g1mk9ll/a/Refurbished-14-inch-MacBook-Pro-Apple-M5-Max-chip-with-18%E2%80%91Core-CPU-and-40%E2%80%91Core-GPU-Nano-texture-display-Silver) | direct |

##### MacBook Pro 14 M5 Max 128GB — eBay (new)
Low $5,400.00 · High $7,599.00 · 46 entries

| Date | Price | Basis |
|---|--:|---|
| 2027-01-02 | [$7,599.00](https://www.ebay.com/itm/880034667493) | direct |
| 2027-01-01 | [$7,599.00](https://www.ebay.com/itm/880034667493) | direct |
| 2026-12-31 | [$7,499.00](https://www.ebay.com/itm/880034667493) | direct |
| 2026-12-30 | [$7,499.00](https://www.ebay.com/itm/880034667493) | direct |
| 2026-12-29 | [$7,499.00](https://www.ebay.com/itm/880034667493) | direct |
| 2026-12-28 | [$7,499.00](https://www.ebay.com/itm/880034667493) | direct |
| 2026-12-27 | [$7,499.00](https://www.ebay.com/itm/880034667493) | direct |
| 2026-12-26 | [$7,499.00](https://www.ebay.com/itm/880034667493) | direct |
| 2026-12-25 | [$7,499.00](https://www.ebay.com/itm/880034667493) | direct |
| 2026-12-24 | [$7,499.00](https://www.ebay.com/itm/880034667493) | direct |
| 2026-12-23 | [$7,499.00](https://www.ebay.com/itm/880034667493) | direct |
| 2026-12-22 | [$7,499.00](https://www.ebay.com/itm/880034667493) | direct |
| 2026-12-21 | [$7,499.00](https://www.ebay.com/itm/880034667493) | direct |
| 2026-12-20 | [$7,499.00](https://www.ebay.com/itm/880034667493) | direct |
| 2026-12-19 | [$7,499.00](https://www.ebay.com/itm/880034667493) | direct |
| 2026-12-18 | [$7,499.00](https://www.ebay.com/itm/880034667493) | direct |
| 2026-12-17 | [$5,400.00](https://www.ebay.com/itm/840225249304) | direct |
| 2026-12-16 | [$5,400.00](https://www.ebay.com/itm/840225249304) | direct |
| 2026-12-15 | [$7,499.00](https://www.ebay.com/itm/880034667493) | direct |
| 2026-12-14 | [$6,899.00](https://www.ebay.com/itm/940053163792) | direct |
| 2026-12-13 | [$6,899.00](https://www.ebay.com/itm/940053163792) | direct |
| 2026-12-12 | [$6,899.00](https://www.ebay.com/itm/940053163792) | direct |
| 2026-12-11 | [$6,899.00](https://www.ebay.com/itm/940053163792) | direct |
| 2026-12-10 | [$6,899.00](https://www.ebay.com/itm/940053163792) | direct |
| 2026-12-09 | [$6,899.00](https://www.ebay.com/itm/940053163792) | direct |
| 2026-12-08 | [$6,899.00](https://www.ebay.com/itm/940053163792) | direct |
| 2026-12-07 | [$6,899.00](https://www.ebay.com/itm/940053163792) | direct |
| 2026-12-06 | [$6,899.00](https://www.ebay.com/itm/940053163792) | direct |
| 2026-12-05 | [$6,899.00](https://www.ebay.com/itm/940053163792) | direct |
| 2026-12-04 | [$6,899.00](https://www.ebay.com/itm/940053163792) | direct |

##### MacBook Pro 14 M5 Max 128GB — eBay (used)
Low $4,999.99 · High $6,159.00 · 46 entries

| Date | Price | Basis |
|---|--:|---|
| 2027-01-02 | [$6,159.00](https://www.ebay.com/itm/880023866326) | direct |
| 2027-01-01 | [$5,375.00](https://www.ebay.com/itm/237290421745) | direct |
| 2026-12-31 | [$5,599.00](https://www.ebay.com/itm/880023866326) | direct |
| 2026-12-30 | [$5,599.00](https://www.ebay.com/itm/880023866326) | direct |
| 2026-12-29 | [$5,649.00](https://www.ebay.com/itm/880023866326) | direct |
| 2026-12-28 | [$5,649.00](https://www.ebay.com/itm/880023866326) | direct |
| 2026-12-27 | [$5,649.00](https://www.ebay.com/itm/880023866326) | direct |
| 2026-12-26 | [$5,649.00](https://www.ebay.com/itm/880023866326) | direct |
| 2026-12-25 | [$5,649.00](https://www.ebay.com/itm/880023866326) | direct |
| 2026-12-24 | [$5,799.00](https://www.ebay.com/itm/880023866326) | direct |
| 2026-12-23 | [$5,799.00](https://www.ebay.com/itm/880023866326) | direct |
| 2026-12-22 | [$5,799.00](https://www.ebay.com/itm/880023866326) | direct |
| 2026-12-21 | [$5,799.00](https://www.ebay.com/itm/880023866326) | direct |
| 2026-12-20 | [$5,799.00](https://www.ebay.com/itm/880023866326) | direct |
| 2026-12-19 | [$5,799.00](https://www.ebay.com/itm/880023866326) | direct |
| 2026-12-18 | [$5,799.00](https://www.ebay.com/itm/880023866326) | direct |
| 2026-12-17 | [$5,799.00](https://www.ebay.com/itm/880023866326) | direct |
| 2026-12-16 | [$5,799.00](https://www.ebay.com/itm/880023866326) | direct |
| 2026-12-15 | [$5,799.00](https://www.ebay.com/itm/880023866326) | direct |
| 2026-12-14 | [$5,799.00](https://www.ebay.com/itm/880023866326) | direct |
| 2026-12-13 | [$5,799.00](https://www.ebay.com/itm/880023866326) | direct |
| 2026-12-12 | [$5,799.00](https://www.ebay.com/itm/880023866326) | direct |
| 2026-12-11 | [$5,799.00](https://www.ebay.com/itm/880023866326) | direct |
| 2026-12-10 | [$5,799.00](https://www.ebay.com/itm/880023866326) | direct |
| 2026-12-09 | [$4,999.99](https://www.ebay.com/itm/366826119274) | direct |
| 2026-12-08 | [$4,999.99](https://www.ebay.com/itm/366826119274) | direct |
| 2026-12-07 | [$4,999.99](https://www.ebay.com/itm/366826119274) | direct |
| 2026-12-06 | [$4,999.99](https://www.ebay.com/itm/366826119274) | direct |
| 2026-12-05 | [$4,999.99](https://www.ebay.com/itm/366826119274) | direct |
| 2026-12-04 | [$4,999.99](https://www.ebay.com/itm/366826119274) | direct |

##### MacBook Pro 14 M5 Max 48GB — Apple (Certified Refurbished) (refurbished)
Low $3,989.00 · High $4,839.00 · 22 entries

| Date | Price | Basis |
|---|--:|---|
| 2027-01-02 | [$3,989.00](https://www.apple.com/shop/product/g1mnell/a/Refurbished-14-inch-MacBook-Pro-Apple-M5-Max-chip-with-18%E2%80%91Core-CPU-and-40%E2%80%91Core-GPU-Space-Black) | direct |
| 2027-01-01 | [$3,989.00](https://www.apple.com/shop/product/g1mnell/a/Refurbished-14-inch-MacBook-Pro-Apple-M5-Max-chip-with-18%E2%80%91Core-CPU-and-40%E2%80%91Core-GPU-Space-Black) | direct |
| 2026-12-31 | [$3,989.00](https://www.apple.com/shop/product/g1mnell/a/Refurbished-14-inch-MacBook-Pro-Apple-M5-Max-chip-with-18%E2%80%91Core-CPU-and-40%E2%80%91Core-GPU-Space-Black) | direct |
| 2026-12-19 | [$4,839.00](https://www.apple.com/shop/product/g1mngll/a/Refurbished-14-inch-MacBook-Pro-Apple-M5-Max-chip-with-18%E2%80%91Core-CPU-and-40%E2%80%91Core-GPU-Space-Black) | direct |
| 2026-12-18 | [$4,839.00](https://www.apple.com/shop/product/g1mngll/a/Refurbished-14-inch-MacBook-Pro-Apple-M5-Max-chip-with-18%E2%80%91Core-CPU-and-40%E2%80%91Core-GPU-Space-Black) | direct |
| 2026-12-17 | [$4,839.00](https://www.apple.com/shop/product/g1mngll/a/Refurbished-14-inch-MacBook-Pro-Apple-M5-Max-chip-with-18%E2%80%91Core-CPU-and-40%E2%80%91Core-GPU-Space-Black) | direct |
| 2026-12-16 | [$4,119.00](https://www.apple.com/shop/product/g1mkfll/a/Refurbished-14-inch-MacBook-Pro-Apple-M5-Max-chip-with-18%E2%80%91Core-CPU-and-40%E2%80%91Core-GPU-Nano-texture-display-Silver) | direct |
| 2026-12-15 | [$4,119.00](https://www.apple.com/shop/product/g1mkfll/a/Refurbished-14-inch-MacBook-Pro-Apple-M5-Max-chip-with-18%E2%80%91Core-CPU-and-40%E2%80%91Core-GPU-Nano-texture-display-Silver) | direct |
| 2026-12-14 | [$4,119.00](https://www.apple.com/shop/product/g1mkfll/a/Refurbished-14-inch-MacBook-Pro-Apple-M5-Max-chip-with-18%E2%80%91Core-CPU-and-40%E2%80%91Core-GPU-Nano-texture-display-Silver) | direct |
| 2026-12-13 | [$4,119.00](https://www.apple.com/shop/product/g1mkfll/a/Refurbished-14-inch-MacBook-Pro-Apple-M5-Max-chip-with-18%E2%80%91Core-CPU-and-40%E2%80%91Core-GPU-Nano-texture-display-Silver) | direct |
| 2026-12-12 | [$4,119.00](https://www.apple.com/shop/product/g1mkfll/a/Refurbished-14-inch-MacBook-Pro-Apple-M5-Max-chip-with-18%E2%80%91Core-CPU-and-40%E2%80%91Core-GPU-Nano-texture-display-Silver) | direct |
| 2026-12-11 | [$3,989.00](https://www.apple.com/shop/product/g1mnell/a/Refurbished-14-inch-MacBook-Pro-Apple-M5-Max-chip-with-18%E2%80%91Core-CPU-and-40%E2%80%91Core-GPU-Space-Black) | direct |
| 2026-12-10 | [$3,989.00](https://www.apple.com/shop/product/g1mnell/a/Refurbished-14-inch-MacBook-Pro-Apple-M5-Max-chip-with-18%E2%80%91Core-CPU-and-40%E2%80%91Core-GPU-Space-Black) | direct |
| 2026-12-09 | [$3,989.00](https://www.apple.com/shop/product/g1mnell/a/Refurbished-14-inch-MacBook-Pro-Apple-M5-Max-chip-with-18%E2%80%91Core-CPU-and-40%E2%80%91Core-GPU-Space-Black) | direct |
| 2026-12-08 | [$3,989.00](https://www.apple.com/shop/product/g1mnell/a/Refurbished-14-inch-MacBook-Pro-Apple-M5-Max-chip-with-18%E2%80%91Core-CPU-and-40%E2%80%91Core-GPU-Space-Black) | direct |
| 2026-11-27 | [$3,989.00](https://www.apple.com/shop/product/g1mnell/a/Refurbished-14-inch-MacBook-Pro-Apple-M5-Max-chip-with-18%E2%80%91Core-CPU-and-40%E2%80%91Core-GPU-Space-Black) | direct |
| 2026-11-26 | [$3,989.00](https://www.apple.com/shop/product/g1mnell/a/Refurbished-14-inch-MacBook-Pro-Apple-M5-Max-chip-with-18%E2%80%91Core-CPU-and-40%E2%80%91Core-GPU-Space-Black) | direct |
| 2026-11-25 | [$3,989.00](https://www.apple.com/shop/product/g1mnell/a/Refurbished-14-inch-MacBook-Pro-Apple-M5-Max-chip-with-18%E2%80%91Core-CPU-and-40%E2%80%91Core-GPU-Space-Black) | direct |
| 2026-11-24 | [$3,989.00](https://www.apple.com/shop/product/g1mnell/a/Refurbished-14-inch-MacBook-Pro-Apple-M5-Max-chip-with-18%E2%80%91Core-CPU-and-40%E2%80%91Core-GPU-Space-Black) | direct |
| 2026-11-21 | [$4,119.00](https://www.apple.com/shop/product/g1mkfll/a/Refurbished-14-inch-MacBook-Pro-Apple-M5-Max-chip-with-18%E2%80%91Core-CPU-and-40%E2%80%91Core-GPU-Nano-texture-display-Silver) | direct |
| 2026-11-20 | [$4,119.00](https://www.apple.com/shop/product/g1mnfll/a/Refurbished-14-inch-MacBook-Pro-Apple-M5-Max-chip-with-18%E2%80%91Core-CPU-and-40%E2%80%91Core-GPU-Nano-texture-display-Space-Black) | direct |
| 2026-11-19 | [$4,119.00](https://www.apple.com/shop/product/g1mkfll/a/Refurbished-14-inch-MacBook-Pro-Apple-M5-Max-chip-with-18%E2%80%91Core-CPU-and-40%E2%80%91Core-GPU-Nano-texture-display-Silver) | direct |

##### MacBook Pro 14 M5 Max 64GB — Amazon (third-party seller) (new)
Low $5,099.00 · High $5,249.00 · 44 entries

| Date | Price | Basis |
|---|--:|---|
| 2027-01-02 | [$5,099.00](https://www.amazon.com/dp/B0GV55S6Y2) | direct |
| 2027-01-01 | [$5,099.00](https://www.amazon.com/dp/B0GV55S6Y2) | direct |
| 2026-12-31 | [$5,099.00](https://www.amazon.com/dp/B0GV55S6Y2) | direct |
| 2026-12-30 | [$5,099.00](https://www.amazon.com/dp/B0GWS9J8KY) | direct |
| 2026-12-29 | [$5,099.00](https://www.amazon.com/dp/B0GWS9J8KY) | direct |
| 2026-12-28 | [$5,099.00](https://www.amazon.com/dp/B0GV55S6Y2) | direct |
| 2026-12-27 | [$5,099.00](https://www.amazon.com/dp/B0GV55S6Y2) | direct |
| 2026-12-26 | [$5,249.00](https://www.amazon.com/dp/B0HQF65KSP) | direct |
| 2026-12-25 | [$5,099.00](https://www.amazon.com/dp/B0GV55S6Y2) | direct |
| 2026-12-24 | [$5,099.00](https://www.amazon.com/dp/B0GWS9J8KY) | direct |
| 2026-12-23 | [$5,099.00](https://www.amazon.com/dp/B0GWS9J8KY) | direct |
| 2026-12-22 | [$5,099.00](https://www.amazon.com/dp/B0GWS9J8KY) | direct |
| 2026-12-21 | [$5,099.00](https://www.amazon.com/dp/B0GWS9J8KY) | direct |
| 2026-12-20 | [$5,099.00](https://www.amazon.com/dp/B0GWS9J8KY) | direct |
| 2026-12-19 | [$5,099.00](https://www.amazon.com/dp/B0GWS9J8KY) | direct |
| 2026-12-18 | [$5,099.00](https://www.amazon.com/dp/B0GWS9J8KY) | direct |
| 2026-12-17 | [$5,099.00](https://www.amazon.com/dp/B0GWS9J8KY) | direct |
| 2026-12-16 | [$5,099.00](https://www.amazon.com/dp/B0GWS9J8KY) | direct |
| 2026-12-15 | [$5,099.00](https://www.amazon.com/dp/B0GWS9J8KY) | direct |
| 2026-12-14 | [$5,249.00](https://www.amazon.com/dp/B0H5JNFY5W) | direct |
| 2026-12-13 | [$5,249.00](https://www.amazon.com/dp/B0H5JNFY5W) | direct |
| 2026-12-12 | [$5,249.00](https://www.amazon.com/dp/B0H5JNFY5W) | direct |
| 2026-12-11 | [$5,249.00](https://www.amazon.com/dp/B0H5JNFY5W) | direct |
| 2026-12-10 | [$5,099.00](https://www.amazon.com/dp/B0GWS9J8KY) | direct |
| 2026-12-09 | [$5,099.00](https://www.amazon.com/dp/B0GWS9J8KY) | direct |
| 2026-12-08 | [$5,099.00](https://www.amazon.com/dp/B0GWS9J8KY) | direct |
| 2026-12-05 | [$5,099.00](https://www.amazon.com/dp/B0GWS9J8KY) | direct |
| 2026-12-04 | [$5,099.00](https://www.amazon.com/dp/B0GWS9J8KY) | direct |
| 2026-12-03 | [$5,099.00](https://www.amazon.com/dp/B0GWS9J8KY) | direct |
| 2026-12-02 | [$5,249.00](https://www.amazon.com/dp/B0H5JNFY5W) | direct |

##### MacBook Pro 14 M5 Max 64GB — Apple (Certified Refurbished) (refurbished)
Low $4,329.00 · High $5,179.00 · 7 entries

| Date | Price | Basis |
|---|--:|---|
| 2026-12-31 | [$4,459.00](https://www.apple.com/shop/product/g1mklll/a/Refurbished-14-inch-MacBook-Pro-Apple-M5-Max-chip-with-18%E2%80%91Core-CPU-and-40%E2%80%91Core-GPU-Nano-texture-display-Silver) | direct |
| 2026-12-12 | [$4,459.00](https://www.apple.com/shop/product/g1mklll/a/Refurbished-14-inch-MacBook-Pro-Apple-M5-Max-chip-with-18%E2%80%91Core-CPU-and-40%E2%80%91Core-GPU-Nano-texture-display-Silver) | direct |
| 2026-12-11 | [$4,459.00](https://www.apple.com/shop/product/g1mklll/a/Refurbished-14-inch-MacBook-Pro-Apple-M5-Max-chip-with-18%E2%80%91Core-CPU-and-40%E2%80%91Core-GPU-Nano-texture-display-Silver) | direct |
| 2026-12-10 | [$4,329.00](https://www.apple.com/shop/product/g1mn1ll/a/Refurbished-14-inch-MacBook-Pro-Apple-M5-Max-chip-with-18%E2%80%91Core-CPU-and-40%E2%80%91Core-GPU-Space-Black) | direct |
| 2026-12-09 | [$4,329.00](https://www.apple.com/shop/product/g1mn1ll/a/Refurbished-14-inch-MacBook-Pro-Apple-M5-Max-chip-with-18%E2%80%91Core-CPU-and-40%E2%80%91Core-GPU-Space-Black) | direct |
| 2026-12-08 | [$4,329.00](https://www.apple.com/shop/product/g1mn1ll/a/Refurbished-14-inch-MacBook-Pro-Apple-M5-Max-chip-with-18%E2%80%91Core-CPU-and-40%E2%80%91Core-GPU-Space-Black) | direct |
| 2026-11-19 | [$5,179.00](https://www.apple.com/shop/product/g1mnmll/a/Refurbished-14-inch-MacBook-Pro-Apple-M5-Max-chip-with-18%E2%80%91Core-CPU-and-40%E2%80%91Core-GPU-Space-Black) | direct |

##### MacBook Pro 14 M5 Max 64GB — eBay (new)
Low $4,999.00 · High $5,999.99 · 46 entries

| Date | Price | Basis |
|---|--:|---|
| 2027-01-02 | [$5,999.99](https://www.ebay.com/itm/307212063187) | direct |
| 2027-01-01 | [$5,999.99](https://www.ebay.com/itm/307212063187) | direct |
| 2026-12-31 | [$5,999.99](https://www.ebay.com/itm/307212063187) | direct |
| 2026-12-30 | [$5,999.99](https://www.ebay.com/itm/307212063187) | direct |
| 2026-12-29 | [$5,999.99](https://www.ebay.com/itm/307212063187) | direct |
| 2026-12-28 | [$5,999.99](https://www.ebay.com/itm/307212063187) | direct |
| 2026-12-27 | [$5,999.99](https://www.ebay.com/itm/307212063187) | direct |
| 2026-12-26 | [$5,999.99](https://www.ebay.com/itm/307212063187) | direct |
| 2026-12-25 | [$5,999.99](https://www.ebay.com/itm/307212063187) | direct |
| 2026-12-24 | [$5,999.99](https://www.ebay.com/itm/307212063187) | direct |
| 2026-12-23 | [$5,999.99](https://www.ebay.com/itm/307212063187) | direct |
| 2026-12-22 | [$5,999.99](https://www.ebay.com/itm/307212063187) | direct |
| 2026-12-21 | [$5,999.99](https://www.ebay.com/itm/307212063187) | direct |
| 2026-12-20 | [$5,999.99](https://www.ebay.com/itm/307212063187) | direct |
| 2026-12-19 | [$5,999.99](https://www.ebay.com/itm/307212063187) | direct |
| 2026-12-18 | [$5,999.99](https://www.ebay.com/itm/307212063187) | direct |
| 2026-12-17 | [$5,999.99](https://www.ebay.com/itm/307212063187) | direct |
| 2026-12-16 | [$5,999.99](https://www.ebay.com/itm/307212063187) | direct |
| 2026-12-15 | [$5,999.99](https://www.ebay.com/itm/307212063187) | direct |
| 2026-12-14 | [$5,999.99](https://www.ebay.com/itm/307212063187) | direct |
| 2026-12-13 | [$5,999.99](https://www.ebay.com/itm/307212063187) | direct |
| 2026-12-12 | [$5,999.99](https://www.ebay.com/itm/307212063187) | direct |
| 2026-12-11 | [$5,999.99](https://www.ebay.com/itm/307212063187) | direct |
| 2026-12-10 | [$5,649.00](https://www.ebay.com/itm/307326985638) | direct |
| 2026-12-09 | [$5,999.99](https://www.ebay.com/itm/307212063187) | direct |
| 2026-12-08 | [$5,999.99](https://www.ebay.com/itm/307212063187) | direct |
| 2026-12-07 | [$5,999.99](https://www.ebay.com/itm/307212063187) | direct |
| 2026-12-06 | [$5,999.99](https://www.ebay.com/itm/307212063187) | direct |
| 2026-12-05 | [$5,999.99](https://www.ebay.com/itm/307212063187) | direct |
| 2026-12-04 | [$5,999.99](https://www.ebay.com/itm/307212063187) | direct |

##### MacBook Pro 14 M5 Max 64GB — eBay (refurbished)
Low $4,099.00 · High $4,699.99 · 43 entries

| Date | Price | Basis |
|---|--:|---|
| 2026-12-30 | [$4,099.00](https://www.ebay.com/itm/307285973817) | direct |
| 2026-12-29 | [$4,099.00](https://www.ebay.com/itm/307285973817) | direct |
| 2026-12-28 | [$4,129.00](https://www.ebay.com/itm/307285973817) | direct |
| 2026-12-27 | [$4,129.00](https://www.ebay.com/itm/307285973817) | direct |
| 2026-12-26 | [$4,129.00](https://www.ebay.com/itm/307285973817) | direct |
| 2026-12-25 | [$4,129.00](https://www.ebay.com/itm/307285973817) | direct |
| 2026-12-24 | [$4,129.00](https://www.ebay.com/itm/307285973817) | direct |
| 2026-12-23 | [$4,199.00](https://www.ebay.com/itm/307285973817) | direct |
| 2026-12-22 | [$4,199.00](https://www.ebay.com/itm/307285973817) | direct |
| 2026-12-21 | [$4,269.00](https://www.ebay.com/itm/307285973817) | direct |
| 2026-12-20 | [$4,269.00](https://www.ebay.com/itm/307285973817) | direct |
| 2026-12-19 | [$4,269.00](https://www.ebay.com/itm/307285973817) | direct |
| 2026-12-18 | [$4,269.00](https://www.ebay.com/itm/307285973817) | direct |
| 2026-12-17 | [$4,269.00](https://www.ebay.com/itm/307285973817) | direct |
| 2026-12-16 | [$4,269.00](https://www.ebay.com/itm/307285973817) | direct |
| 2026-12-15 | [$4,269.00](https://www.ebay.com/itm/307285973817) | direct |
| 2026-12-14 | [$4,249.00](https://www.ebay.com/itm/307285973817) | direct |
| 2026-12-13 | [$4,249.00](https://www.ebay.com/itm/307285973817) | direct |
| 2026-12-12 | [$4,249.00](https://www.ebay.com/itm/307285973817) | direct |
| 2026-12-11 | [$4,249.00](https://www.ebay.com/itm/307285973817) | direct |
| 2026-12-10 | [$4,249.00](https://www.ebay.com/itm/307285973817) | direct |
| 2026-12-09 | [$4,249.00](https://www.ebay.com/itm/307285973817) | direct |
| 2026-12-08 | [$4,370.99](https://www.ebay.com/itm/307285973817) | direct |
| 2026-12-07 | [$4,370.99](https://www.ebay.com/itm/307285973817) | direct |
| 2026-12-06 | [$4,370.99](https://www.ebay.com/itm/900086415863) | direct |
| 2026-12-05 | [$4,370.99](https://www.ebay.com/itm/900086415863) | direct |
| 2026-12-04 | [$4,370.99](https://www.ebay.com/itm/900086415863) | direct |
| 2026-12-03 | [$4,699.99](https://www.ebay.com/itm/900086415863) | direct |
| 2026-12-02 | [$4,699.99](https://www.ebay.com/itm/900086415863) | direct |
| 2026-12-01 | [$4,699.99](https://www.ebay.com/itm/900086415863) | direct |

##### MacBook Pro 14 M5 Max 64GB — eBay (used)
Low $4,399.99 · High $4,399.99 · 3 entries

| Date | Price | Basis |
|---|--:|---|
| 2027-01-02 | [$4,399.99](https://www.ebay.com/itm/147739462131) | direct |
| 2027-01-01 | [$4,399.99](https://www.ebay.com/itm/147739462131) | direct |
| 2026-12-31 | [$4,399.99](https://www.ebay.com/itm/147739462131) | direct |

##### MacBook Pro 14 M5 Pro 48GB — Amazon (third-party seller) (new)
Low $3,064.00 · High $3,599.00 · 47 entries

| Date | Price | Basis |
|---|--:|---|
| 2027-01-02 | [$3,599.00](https://www.amazon.com/dp/B0H4FDN7Y4) | direct |
| 2027-01-01 | [$3,249.00](https://www.amazon.com/dp/B0H4FDN7Y4) | direct |
| 2026-12-31 | [$3,249.00](https://www.amazon.com/dp/B0H4FDN7Y4) | direct |
| 2026-12-30 | [$3,249.00](https://www.amazon.com/dp/B0H4FDN7Y4) | direct |
| 2026-12-29 | [$3,249.00](https://www.amazon.com/dp/B0H4FDN7Y4) | direct |
| 2026-12-28 | [$3,249.00](https://www.amazon.com/dp/B0H4FDN7Y4) | direct |
| 2026-12-27 | [$3,249.00](https://www.amazon.com/dp/B0H4FDN7Y4) | direct |
| 2026-12-26 | [$3,249.00](https://www.amazon.com/dp/B0H4FDN7Y4) | direct |
| 2026-12-25 | [$3,064.00](https://www.amazon.com/dp/B0GSX5YTW3) | direct |
| 2026-12-24 | [$3,249.00](https://www.amazon.com/dp/B0H4FDN7Y4) | direct |
| 2026-12-23 | [$3,249.00](https://www.amazon.com/dp/B0H4FDN7Y4) | direct |
| 2026-12-22 | [$3,249.00](https://www.amazon.com/dp/B0H4FDN7Y4) | direct |
| 2026-12-21 | [$3,249.00](https://www.amazon.com/dp/B0H4FDN7Y4) | direct |
| 2026-12-20 | [$3,249.00](https://www.amazon.com/dp/B0H4FDN7Y4) | direct |
| 2026-12-19 | [$3,249.00](https://www.amazon.com/dp/B0H4FDN7Y4) | direct |
| 2026-12-18 | [$3,249.00](https://www.amazon.com/dp/B0H4FDN7Y4) | direct |
| 2026-12-17 | [$3,099.00](https://www.amazon.com/dp/B0GVKXD6F8) | direct |
| 2026-12-16 | [$3,249.00](https://www.amazon.com/dp/B0H46QQ5KM) | direct |
| 2026-12-15 | [$3,249.00](https://www.amazon.com/dp/B0H46QQ5KM) | direct |
| 2026-12-14 | [$3,249.00](https://www.amazon.com/dp/B0H46QQ5KM) | direct |
| 2026-12-13 | [$3,249.00](https://www.amazon.com/dp/B0H46QQ5KM) | direct |
| 2026-12-12 | [$3,249.00](https://www.amazon.com/dp/B0H46QQ5KM) | direct |
| 2026-12-11 | [$3,072.00](https://www.amazon.com/dp/B0GVKXD6F8) | direct |
| 2026-12-10 | [$3,072.00](https://www.amazon.com/dp/B0GVKXD6F8) | direct |
| 2026-12-09 | [$3,072.00](https://www.amazon.com/dp/B0GVKXD6F8) | direct |
| 2026-12-08 | [$3,072.00](https://www.amazon.com/dp/B0GVKXD6F8) | direct |
| 2026-12-07 | [$3,249.00](https://www.amazon.com/dp/B0H46QQ5KM) | direct |
| 2026-12-06 | [$3,249.00](https://www.amazon.com/dp/B0H46QQ5KM) | direct |
| 2026-12-05 | [$3,249.00](https://www.amazon.com/dp/B0H46QQ5KM) | direct |
| 2026-12-04 | [$3,249.00](https://www.amazon.com/dp/B0H46QQ5KM) | direct |

##### MacBook Pro 14 M5 Pro 48GB — Apple (Certified Refurbished) (refurbished)
Low $2,629.00 · High $3,359.00 · 29 entries

| Date | Price | Basis |
|---|--:|---|
| 2027-01-02 | [$3,359.00](https://www.apple.com/shop/product/g1mj3ll/a/Refurbished-14-inch-MacBook-Pro-Apple-M5-Pro-chip-with-18%E2%80%91Core-CPU-and-20%E2%80%91Core-GPU-Nano-texture-display-Silver) | direct |
| 2027-01-01 | [$3,229.00](https://www.apple.com/shop/product/g1mj2ll/a/Refurbished-14-inch-MacBook-Pro-Apple-M5-Pro-chip-with-18%E2%80%91Core-CPU-and-20%E2%80%91Core-GPU-Silver) | direct |
| 2026-12-31 | [$2,629.00](https://www.apple.com/shop/product/g1mhell/a/Refurbished-14-inch-MacBook-Pro-Apple-M5-Pro-chip-with-15%E2%80%91Core-CPU-and-16%E2%80%91Core-GPU-Silver) | direct |
| 2026-12-22 | [$3,359.00](https://www.apple.com/shop/product/g1mm3ll/a/Refurbished-14-inch-MacBook-Pro-Apple-M5-Pro-chip-with-18%E2%80%91Core-CPU-and-20%E2%80%91Core-GPU-Nano-texture-display-Space-Black) | direct |
| 2026-12-21 | [$3,359.00](https://www.apple.com/shop/product/g1mm3ll/a/Refurbished-14-inch-MacBook-Pro-Apple-M5-Pro-chip-with-18%E2%80%91Core-CPU-and-20%E2%80%91Core-GPU-Nano-texture-display-Space-Black) | direct |
| 2026-12-20 | [$3,359.00](https://www.apple.com/shop/product/g1mm3ll/a/Refurbished-14-inch-MacBook-Pro-Apple-M5-Pro-chip-with-18%E2%80%91Core-CPU-and-20%E2%80%91Core-GPU-Nano-texture-display-Space-Black) | direct |
| 2026-12-19 | [$2,759.00](https://www.apple.com/shop/product/g1mlfll/a/Refurbished-14-inch-MacBook-Pro-Apple-M5-Pro-chip-with-15%E2%80%91Core-CPU-and-16%E2%80%91Core-GPU-Nano-texture-display-Space-Black) | direct |
| 2026-12-18 | [$2,629.00](https://www.apple.com/shop/product/g1mhell/a/Refurbished-14-inch-MacBook-Pro-Apple-M5-Pro-chip-with-15%E2%80%91Core-CPU-and-16%E2%80%91Core-GPU-Silver) | direct |
| 2026-12-17 | [$3,359.00](https://www.apple.com/shop/product/g1mm3ll/a/Refurbished-14-inch-MacBook-Pro-Apple-M5-Pro-chip-with-18%E2%80%91Core-CPU-and-20%E2%80%91Core-GPU-Nano-texture-display-Space-Black) | direct |
| 2026-12-16 | [$3,359.00](https://www.apple.com/shop/product/g1mm3ll/a/Refurbished-14-inch-MacBook-Pro-Apple-M5-Pro-chip-with-18%E2%80%91Core-CPU-and-20%E2%80%91Core-GPU-Nano-texture-display-Space-Black) | direct |
| 2026-12-15 | [$3,359.00](https://www.apple.com/shop/product/g1mm3ll/a/Refurbished-14-inch-MacBook-Pro-Apple-M5-Pro-chip-with-18%E2%80%91Core-CPU-and-20%E2%80%91Core-GPU-Nano-texture-display-Space-Black) | direct |
| 2026-12-14 | [$3,359.00](https://www.apple.com/shop/product/g1mm3ll/a/Refurbished-14-inch-MacBook-Pro-Apple-M5-Pro-chip-with-18%E2%80%91Core-CPU-and-20%E2%80%91Core-GPU-Nano-texture-display-Space-Black) | direct |
| 2026-12-13 | [$3,359.00](https://www.apple.com/shop/product/g1mm3ll/a/Refurbished-14-inch-MacBook-Pro-Apple-M5-Pro-chip-with-18%E2%80%91Core-CPU-and-20%E2%80%91Core-GPU-Nano-texture-display-Space-Black) | direct |
| 2026-12-12 | [$3,359.00](https://www.apple.com/shop/product/g1mj3ll/a/Refurbished-14-inch-MacBook-Pro-Apple-M5-Pro-chip-with-18%E2%80%91Core-CPU-and-20%E2%80%91Core-GPU-Nano-texture-display-Silver) | direct |
| 2026-12-11 | [$3,229.00](https://www.apple.com/shop/product/g1mj2ll/a/Refurbished-14-inch-MacBook-Pro-Apple-M5-Pro-chip-with-18%E2%80%91Core-CPU-and-20%E2%80%91Core-GPU-Silver) | direct |
| 2026-12-10 | [$3,049.00](https://www.apple.com/shop/product/g1mlgll/a/Refurbished-14-inch-MacBook-Pro-Apple-M5-Pro-chip-with-15%E2%80%91Core-CPU-and-16%E2%80%91Core-GPU-Space-Black) | direct |
| 2026-12-09 | [$2,629.00](https://www.apple.com/shop/product/g1mlell/a/Refurbished-14-inch-MacBook-Pro-Apple-M5-Pro-chip-with-15%E2%80%91Core-CPU-and-16%E2%80%91Core-GPU-Space-Black) | direct |
| 2026-12-08 | [$2,629.00](https://www.apple.com/shop/product/g1mlell/a/Refurbished-14-inch-MacBook-Pro-Apple-M5-Pro-chip-with-15%E2%80%91Core-CPU-and-16%E2%80%91Core-GPU-Space-Black) | direct |
| 2026-12-03 | [$3,359.00](https://www.apple.com/shop/product/g1mm3ll/a/Refurbished-14-inch-MacBook-Pro-Apple-M5-Pro-chip-with-18%E2%80%91Core-CPU-and-20%E2%80%91Core-GPU-Nano-texture-display-Space-Black) | direct |
| 2026-11-27 | [$3,359.00](https://www.apple.com/shop/product/g1mm3ll/a/Refurbished-14-inch-MacBook-Pro-Apple-M5-Pro-chip-with-18%E2%80%91Core-CPU-and-20%E2%80%91Core-GPU-Nano-texture-display-Space-Black) | direct |
| 2026-11-26 | [$3,359.00](https://www.apple.com/shop/product/g1mj3ll/a/Refurbished-14-inch-MacBook-Pro-Apple-M5-Pro-chip-with-18%E2%80%91Core-CPU-and-20%E2%80%91Core-GPU-Nano-texture-display-Silver) | direct |
| 2026-11-25 | [$2,629.00](https://www.apple.com/shop/product/g1mhell/a/Refurbished-14-inch-MacBook-Pro-Apple-M5-Pro-chip-with-15%E2%80%91Core-CPU-and-16%E2%80%91Core-GPU-Silver) | direct |
| 2026-11-24 | [$3,179.00](https://www.apple.com/shop/product/g1ml1ll/a/Refurbished-14-inch-MacBook-Pro-Apple-M5-Pro-chip-with-15%E2%80%91Core-CPU-and-16%E2%80%91Core-GPU-Nano-texture-display-Space-Black) | direct |
| 2026-11-23 | [$3,359.00](https://www.apple.com/shop/product/g1mm3ll/a/Refurbished-14-inch-MacBook-Pro-Apple-M5-Pro-chip-with-18%E2%80%91Core-CPU-and-20%E2%80%91Core-GPU-Nano-texture-display-Space-Black) | direct |
| 2026-11-22 | [$3,359.00](https://www.apple.com/shop/product/g1mm3ll/a/Refurbished-14-inch-MacBook-Pro-Apple-M5-Pro-chip-with-18%E2%80%91Core-CPU-and-20%E2%80%91Core-GPU-Nano-texture-display-Space-Black) | direct |
| 2026-11-21 | [$3,179.00](https://www.apple.com/shop/product/g1ml1ll/a/Refurbished-14-inch-MacBook-Pro-Apple-M5-Pro-chip-with-15%E2%80%91Core-CPU-and-16%E2%80%91Core-GPU-Nano-texture-display-Space-Black) | direct |
| 2026-11-20 | [$2,629.00](https://www.apple.com/shop/product/g1mhell/a/Refurbished-14-inch-MacBook-Pro-Apple-M5-Pro-chip-with-15%E2%80%91Core-CPU-and-16%E2%80%91Core-GPU-Silver) | direct |
| 2026-11-19 | [$2,629.00](https://www.apple.com/shop/product/g1mhell/a/Refurbished-14-inch-MacBook-Pro-Apple-M5-Pro-chip-with-15%E2%80%91Core-CPU-and-16%E2%80%91Core-GPU-Silver) | direct |
| 2026-11-18 | [$3,229.00](https://www.apple.com/shop/product/g1mm2ll/a/Refurbished-14-inch-MacBook-Pro-Apple-M5-Pro-chip-with-18%E2%80%91Core-CPU-and-20%E2%80%91Core-GPU-Space-Black) | direct |

##### MacBook Pro 14 M5 Pro 64GB — Amazon (third-party seller) (new)
Low $3,699.00 · High $3,699.00 · 28 entries

| Date | Price | Basis |
|---|--:|---|
| 2026-12-16 | [$3,699.00](https://www.amazon.com/dp/B0GVPWTR1T) | direct |
| 2026-12-15 | [$3,699.00](https://www.amazon.com/dp/B0GVPWTR1T) | direct |
| 2026-12-14 | [$3,699.00](https://www.amazon.com/dp/B0GVPWTR1T) | direct |
| 2026-12-13 | [$3,699.00](https://www.amazon.com/dp/B0GVPWTR1T) | direct |
| 2026-12-12 | [$3,699.00](https://www.amazon.com/dp/B0GVPWTR1T) | direct |
| 2026-12-11 | [$3,699.00](https://www.amazon.com/dp/B0GVPWTR1T) | direct |
| 2026-12-10 | [$3,699.00](https://www.amazon.com/dp/B0GVPWTR1T) | direct |
| 2026-12-09 | [$3,699.00](https://www.amazon.com/dp/B0GVPWTR1T) | direct |
| 2026-12-08 | [$3,699.00](https://www.amazon.com/dp/B0GVPWTR1T) | direct |
| 2026-12-05 | [$3,699.00](https://www.amazon.com/dp/B0GYZKZ2WX) | direct |
| 2026-12-04 | [$3,699.00](https://www.amazon.com/dp/B0GVPWTR1T) | direct |
| 2026-12-03 | [$3,699.00](https://www.amazon.com/dp/B0GVPWTR1T) | direct |
| 2026-12-02 | [$3,699.00](https://www.amazon.com/dp/B0GVPWTR1T) | direct |
| 2026-12-01 | [$3,699.00](https://www.amazon.com/dp/B0GYZKZ2WX) | direct |
| 2026-11-30 | [$3,699.00](https://www.amazon.com/dp/B0GYZKZ2WX) | direct |
| 2026-11-29 | [$3,699.00](https://www.amazon.com/dp/B0GYZKZ2WX) | direct |
| 2026-11-28 | [$3,699.00](https://www.amazon.com/dp/B0GYZKZ2WX) | direct |
| 2026-11-27 | [$3,699.00](https://www.amazon.com/dp/B0GYZKZ2WX) | direct |
| 2026-11-26 | [$3,699.00](https://www.amazon.com/dp/B0GYZKZ2WX) | direct |
| 2026-11-25 | [$3,699.00](https://www.amazon.com/dp/B0GYZKZ2WX) | direct |
| 2026-11-24 | [$3,699.00](https://www.amazon.com/dp/B0GYZKZ2WX) | direct |
| 2026-11-23 | [$3,699.00](https://www.amazon.com/dp/B0GYZKZ2WX) | direct |
| 2026-11-22 | [$3,699.00](https://www.amazon.com/dp/B0GYZKZ2WX) | direct |
| 2026-11-21 | [$3,699.00](https://www.amazon.com/dp/B0GYZKZ2WX) | direct |
| 2026-11-20 | [$3,699.00](https://www.amazon.com/dp/B0GYZKZ2WX) | direct |
| 2026-11-19 | [$3,699.00](https://www.amazon.com/dp/B0GYZKZ2WX) | direct |
| 2026-11-18 | [$3,699.00](https://www.amazon.com/dp/B0GYZKZ2WX) | direct |
| 2026-11-17 | [$3,699.00](https://www.amazon.com/dp/B0GYZKZ2WX) | direct |

##### MacBook Pro 14 M5 Pro 64GB — Apple (Certified Refurbished) (refurbished)
Low $3,139.00 · High $4,419.00 · 7 entries

| Date | Price | Basis |
|---|--:|---|
| 2026-12-31 | [$3,269.00](https://www.apple.com/shop/product/g1mh9ll/a/Refurbished-14-inch-MacBook-Pro-Apple-M5-Pro-chip-with-18%E2%80%91Core-CPU-and-20%E2%80%91Core-GPU-Nano-texture-display-Silver) | direct |
| 2026-12-18 | [$3,139.00](https://www.apple.com/shop/product/g1mh8ll/a/Refurbished-14-inch-MacBook-Pro-Apple-M5-Pro-chip-with-18%E2%80%91Core-CPU-and-20%E2%80%91Core-GPU-Silver) | direct |
| 2026-12-13 | [$4,419.00](https://www.apple.com/shop/product/g1mm8ll/a/Refurbished-14-inch-MacBook-Pro-Apple-M5-Pro-chip-with-18%E2%80%91Core-CPU-and-20%E2%80%91Core-GPU-Space-Black) | direct |
| 2026-12-12 | [$4,419.00](https://www.apple.com/shop/product/g1mm8ll/a/Refurbished-14-inch-MacBook-Pro-Apple-M5-Pro-chip-with-18%E2%80%91Core-CPU-and-20%E2%80%91Core-GPU-Space-Black) | direct |
| 2026-12-11 | [$4,419.00](https://www.apple.com/shop/product/g1mm8ll/a/Refurbished-14-inch-MacBook-Pro-Apple-M5-Pro-chip-with-18%E2%80%91Core-CPU-and-20%E2%80%91Core-GPU-Space-Black) | direct |
| 2026-12-10 | [$4,419.00](https://www.apple.com/shop/product/g1mm8ll/a/Refurbished-14-inch-MacBook-Pro-Apple-M5-Pro-chip-with-18%E2%80%91Core-CPU-and-20%E2%80%91Core-GPU-Space-Black) | direct |
| 2026-12-09 | [$3,699.00](https://www.apple.com/shop/product/g1mm7ll/a/Refurbished-14-inch-MacBook-Pro-Apple-M5-Pro-chip-with-18%E2%80%91Core-CPU-and-20%E2%80%91Core-GPU-Nano-texture-display-Space-Black) | direct |

##### MacBook Pro 16 M1 Max 64GB — Amazon (third-party seller) (refurbished)
Low $1,358.27 · High $1,999.00 · 42 entries

| Date | Price | Basis |
|---|--:|---|
| 2027-01-02 | [$1,544.40](https://www.amazon.com/dp/B0CGMN3YNL) | direct |
| 2027-01-01 | [$1,999.00](https://www.amazon.com/dp/B0FMSV9ZPX) | direct |
| 2026-12-30 | [$1,544.40](https://www.amazon.com/dp/B0CGMN3YNL) | direct |
| 2026-12-29 | [$1,544.40](https://www.amazon.com/dp/B0CGMN3YNL) | direct |
| 2026-12-28 | [$1,544.40](https://www.amazon.com/dp/B0CGMN3YNL) | direct |
| 2026-12-27 | [$1,490.99](https://www.amazon.com/dp/B0CGMN3YNL) | direct |
| 2026-12-26 | [$1,490.99](https://www.amazon.com/dp/B0CGMN3YNL) | direct |
| 2026-12-25 | [$1,490.99](https://www.amazon.com/dp/B0CGMN3YNL) | direct |
| 2026-12-24 | [$1,358.27](https://www.amazon.com/dp/B0CGMN3YNL) | direct |
| 2026-12-23 | [$1,544.40](https://www.amazon.com/dp/B0CGMN3YNL) | direct |
| 2026-12-22 | [$1,544.40](https://www.amazon.com/dp/B0CGMN3YNL) | direct |
| 2026-12-21 | [$1,645.00](https://www.amazon.com/dp/B0CGMN3YNL) | direct |
| 2026-12-20 | [$1,499.00](https://www.amazon.com/dp/B0CLJTSXHF) | direct |
| 2026-12-19 | [$1,519.99](https://www.amazon.com/dp/B0CGMN3YNL) | direct |
| 2026-12-18 | [$1,664.00](https://www.amazon.com/dp/B0CGMN3YNL) | direct |
| 2026-12-17 | [$1,599.95](https://www.amazon.com/dp/B0CGMN3YNL) | direct |
| 2026-12-16 | [$1,649.00](https://www.amazon.com/dp/B0CGMN3YNL) | direct |
| 2026-12-15 | [$1,664.00](https://www.amazon.com/dp/B0CGMN3YNL) | direct |
| 2026-12-14 | [$1,649.00](https://www.amazon.com/dp/B0CGMN3YNL) | direct |
| 2026-12-13 | [$1,649.00](https://www.amazon.com/dp/B0CGMN3YNL) | direct |
| 2026-12-12 | [$1,649.00](https://www.amazon.com/dp/B0CGMN3YNL) | direct |
| 2026-12-11 | [$1,666.95](https://www.amazon.com/dp/B0CLJTSXHF) | direct |
| 2026-12-10 | [$1,663.00](https://www.amazon.com/dp/B0CGMN3YNL) | direct |
| 2026-12-09 | [$1,663.00](https://www.amazon.com/dp/B0CGMN3YNL) | direct |
| 2026-12-08 | [$1,649.00](https://www.amazon.com/dp/B0CLJTSXHF) | direct |
| 2026-12-05 | [$1,463.63](https://www.amazon.com/dp/B0CGMN3YNL) | direct |
| 2026-12-04 | [$1,463.63](https://www.amazon.com/dp/B0CGMN3YNL) | direct |
| 2026-12-03 | [$1,358.27](https://www.amazon.com/dp/B0CGMN3YNL) | direct |
| 2026-12-02 | [$1,589.99](https://www.amazon.com/dp/B0CLJTSXHF) | direct |
| 2026-12-01 | [$1,589.99](https://www.amazon.com/dp/B0CLJTSXHF) | direct |

##### MacBook Pro 16 M2 Max 64GB — Amazon (third-party seller) (refurbished)
Low $1,929.00 · High $2,488.80 · 33 entries

| Date | Price | Basis |
|---|--:|---|
| 2027-01-02 | [$2,100.00](https://www.amazon.com/dp/B0FHP6C3BL) | direct |
| 2027-01-01 | [$1,929.00](https://www.amazon.com/dp/B0FHP6C3BL) | direct |
| 2026-12-31 | [$1,929.00](https://www.amazon.com/dp/B0FHP6C3BL) | direct |
| 2026-12-27 | [$2,099.95](https://www.amazon.com/dp/B0FHP6C3BL) | direct |
| 2026-12-26 | [$2,099.95](https://www.amazon.com/dp/B0FHP6C3BL) | direct |
| 2026-12-25 | [$2,099.95](https://www.amazon.com/dp/B0FHP6C3BL) | direct |
| 2026-12-24 | [$2,099.95](https://www.amazon.com/dp/B0FHP6C3BL) | direct |
| 2026-12-23 | [$2,099.95](https://www.amazon.com/dp/B0FHP6C3BL) | direct |
| 2026-12-22 | [$2,161.97](https://www.amazon.com/dp/B0FHP6C3BL) | direct |
| 2026-12-21 | [$2,161.97](https://www.amazon.com/dp/B0FHP6C3BL) | direct |
| 2026-12-20 | [$2,099.00](https://www.amazon.com/dp/B0FHP6C3BL) | direct |
| 2026-12-19 | [$2,099.00](https://www.amazon.com/dp/B0FHP6C3BL) | direct |
| 2026-12-18 | [$2,099.00](https://www.amazon.com/dp/B0FHP6C3BL) | direct |
| 2026-12-17 | [$2,199.99](https://www.amazon.com/dp/B0FHP6C3BL) | direct |
| 2026-12-16 | [$2,099.00](https://www.amazon.com/dp/B0FHP6C3BL) | direct |
| 2026-12-15 | [$2,099.00](https://www.amazon.com/dp/B0FHP6C3BL) | direct |
| 2026-12-12 | [$2,488.80](https://www.amazon.com/dp/B0FHP6C3BL) | direct |
| 2026-12-11 | [$2,099.00](https://www.amazon.com/dp/B0FHP6C3BL) | direct |
| 2026-12-04 | [$2,488.80](https://www.amazon.com/dp/B0FHP6C3BL) | direct |
| 2026-12-03 | [$2,488.80](https://www.amazon.com/dp/B0FHP6C3BL) | direct |
| 2026-12-02 | [$2,488.80](https://www.amazon.com/dp/B0FHP6C3BL) | direct |
| 2026-12-01 | [$2,099.00](https://www.amazon.com/dp/B0FHP6C3BL) | direct |
| 2026-11-30 | [$2,099.00](https://www.amazon.com/dp/B0FHP6C3BL) | direct |
| 2026-11-29 | [$2,099.00](https://www.amazon.com/dp/B0FHP6C3BL) | direct |
| 2026-11-27 | [$2,394.00](https://www.amazon.com/dp/B0FHP6C3BL) | direct |
| 2026-11-26 | [$2,394.00](https://www.amazon.com/dp/B0FHP6C3BL) | direct |
| 2026-11-25 | [$2,394.00](https://www.amazon.com/dp/B0FHP6C3BL) | direct |
| 2026-11-23 | [$2,394.00](https://www.amazon.com/dp/B0FHP6C3BL) | direct |
| 2026-11-22 | [$2,398.00](https://www.amazon.com/dp/B0FHP6C3BL) | direct |
| 2026-11-21 | [$2,406.00](https://www.amazon.com/dp/B0FHP6C3BL) | direct |

##### MacBook Pro 16 M2 Max 64GB — eBay (refurbished)
Low $1,597.06 · High $1,597.06 · 3 entries

| Date | Price | Basis |
|---|--:|---|
| 2026-11-23 | [$1,597.06](https://www.ebay.com/itm/880130330092) | direct |
| 2026-11-22 | [$1,597.06](https://www.ebay.com/itm/880130330092) | direct |
| 2026-11-21 | [$1,597.06](https://www.ebay.com/itm/880130330092) | direct |

##### MacBook Pro 16 M2 Max 64GB — eBay (used)
Low $1,299.00 · High $1,794.99 · 43 entries

| Date | Price | Basis |
|---|--:|---|
| 2027-01-02 | [$1,794.99](https://www.ebay.com/itm/900086487857) | direct |
| 2027-01-01 | [$1,794.99](https://www.ebay.com/itm/900086487857) | direct |
| 2026-12-31 | [$1,794.99](https://www.ebay.com/itm/900086487857) | direct |
| 2026-12-30 | [$1,574.99](https://www.ebay.com/itm/900049870477) | direct |
| 2026-12-29 | [$1,574.99](https://www.ebay.com/itm/900049870477) | direct |
| 2026-12-28 | [$1,574.99](https://www.ebay.com/itm/900049870477) | direct |
| 2026-12-27 | [$1,574.99](https://www.ebay.com/itm/900049870477) | direct |
| 2026-12-26 | [$1,574.99](https://www.ebay.com/itm/900049870477) | direct |
| 2026-12-25 | [$1,574.99](https://www.ebay.com/itm/900049870477) | direct |
| 2026-12-24 | [$1,574.99](https://www.ebay.com/itm/900049870477) | direct |
| 2026-12-23 | [$1,574.99](https://www.ebay.com/itm/900049870477) | direct |
| 2026-12-22 | [$1,574.99](https://www.ebay.com/itm/900049870477) | direct |
| 2026-12-21 | [$1,574.99](https://www.ebay.com/itm/900049870477) | direct |
| 2026-12-20 | [$1,574.99](https://www.ebay.com/itm/900049870477) | direct |
| 2026-12-19 | [$1,574.99](https://www.ebay.com/itm/900049870477) | direct |
| 2026-12-18 | [$1,574.99](https://www.ebay.com/itm/900049870477) | direct |
| 2026-12-17 | [$1,574.99](https://www.ebay.com/itm/900049870477) | direct |
| 2026-12-16 | [$1,574.99](https://www.ebay.com/itm/900049870477) | direct |
| 2026-12-15 | [$1,574.99](https://www.ebay.com/itm/900049870477) | direct |
| 2026-12-14 | [$1,794.99](https://www.ebay.com/itm/900086487857) | direct |
| 2026-12-13 | [$1,794.99](https://www.ebay.com/itm/900086487857) | direct |
| 2026-12-12 | [$1,779.99](https://www.ebay.com/itm/327500181649) | direct |
| 2026-12-11 | [$1,779.99](https://www.ebay.com/itm/327500181649) | direct |
| 2026-12-10 | [$1,779.99](https://www.ebay.com/itm/327500181649) | direct |
| 2026-12-09 | [$1,789.99](https://www.ebay.com/itm/306761268815) | direct |
| 2026-12-08 | [$1,789.99](https://www.ebay.com/itm/306761268815) | direct |
| 2026-12-07 | [$1,794.99](https://www.ebay.com/itm/900086487857) | direct |
| 2026-12-06 | [$1,794.99](https://www.ebay.com/itm/900086487857) | direct |
| 2026-12-05 | [$1,794.99](https://www.ebay.com/itm/900086487857) | direct |
| 2026-12-04 | [$1,794.99](https://www.ebay.com/itm/900086487857) | direct |

##### MacBook Pro 16 M2 Max 96GB — Amazon (third-party seller) (refurbished)
Low $2,699.00 · High $2,899.00 · 19 entries

| Date | Price | Basis |
|---|--:|---|
| 2026-12-15 | [$2,699.00](https://www.amazon.com/dp/B0HBM96LZS) | direct |
| 2026-12-14 | [$2,699.00](https://www.amazon.com/dp/B0HBM96LZS) | direct |
| 2026-12-13 | [$2,699.00](https://www.amazon.com/dp/B0HBM96LZS) | direct |
| 2026-12-12 | [$2,699.00](https://www.amazon.com/dp/B0HBM96LZS) | direct |
| 2026-12-11 | [$2,699.00](https://www.amazon.com/dp/B0HBM96LZS) | direct |
| 2026-12-10 | [$2,899.00](https://www.amazon.com/dp/B0HBM96LZS) | direct |
| 2026-12-09 | [$2,899.00](https://www.amazon.com/dp/B0HBM96LZS) | direct |
| 2026-12-08 | [$2,899.00](https://www.amazon.com/dp/B0HBM96LZS) | direct |
| 2026-12-07 | [$2,899.00](https://www.amazon.com/dp/B0HBM96LZS) | direct |
| 2026-12-06 | [$2,899.00](https://www.amazon.com/dp/B0HBM96LZS) | direct |
| 2026-12-05 | [$2,899.00](https://www.amazon.com/dp/B0HBM96LZS) | direct |
| 2026-12-04 | [$2,899.00](https://www.amazon.com/dp/B0HBM96LZS) | direct |
| 2026-12-03 | [$2,899.00](https://www.amazon.com/dp/B0HBM96LZS) | direct |
| 2026-12-02 | [$2,899.00](https://www.amazon.com/dp/B0HBM96LZS) | direct |
| 2026-12-01 | [$2,899.00](https://www.amazon.com/dp/B0HBM96LZS) | direct |
| 2026-11-30 | [$2,899.00](https://www.amazon.com/dp/B0HBM96LZS) | direct |
| 2026-11-29 | [$2,899.00](https://www.amazon.com/dp/B0HBM96LZS) | direct |
| 2026-11-28 | [$2,899.00](https://www.amazon.com/dp/B0HBM96LZS) | direct |
| 2026-11-27 | [$2,899.00](https://www.amazon.com/dp/B0HBM96LZS) | direct |

##### MacBook Pro 16 M2 Max 96GB — eBay (refurbished)
Low $2,388.60 · High $3,099.99 · 37 entries

| Date | Price | Basis |
|---|--:|---|
| 2026-12-30 | [$3,099.99](https://www.ebay.com/itm/900121849253) | direct |
| 2026-12-29 | [$3,099.99](https://www.ebay.com/itm/900121849253) | direct |
| 2026-12-28 | [$3,099.99](https://www.ebay.com/itm/900121849253) | direct |
| 2026-12-26 | [$3,099.99](https://www.ebay.com/itm/900121849253) | direct |
| 2026-12-25 | [$3,099.99](https://www.ebay.com/itm/900121849253) | direct |
| 2026-12-24 | [$3,099.99](https://www.ebay.com/itm/900121849253) | direct |
| 2026-12-23 | [$3,099.99](https://www.ebay.com/itm/900121849253) | direct |
| 2026-12-22 | [$3,099.99](https://www.ebay.com/itm/900121849253) | direct |
| 2026-12-21 | [$3,099.99](https://www.ebay.com/itm/900121849253) | direct |
| 2026-12-20 | [$3,099.99](https://www.ebay.com/itm/900121849253) | direct |
| 2026-12-19 | [$3,099.99](https://www.ebay.com/itm/900121849253) | direct |
| 2026-12-18 | [$3,099.99](https://www.ebay.com/itm/900121849253) | direct |
| 2026-12-17 | [$2,968.20](https://www.ebay.com/itm/237211688090) | direct |
| 2026-12-16 | [$2,388.60](https://www.ebay.com/itm/237211685290) | direct |
| 2026-12-15 | [$2,654.00](https://www.ebay.com/itm/237211685290) | direct |
| 2026-12-14 | [$2,654.00](https://www.ebay.com/itm/237211685290) | direct |
| 2026-12-13 | [$2,654.00](https://www.ebay.com/itm/237211685290) | direct |
| 2026-12-12 | [$2,388.60](https://www.ebay.com/itm/237211685290) | direct |
| 2026-12-11 | [$2,388.60](https://www.ebay.com/itm/237211685290) | direct |
| 2026-12-10 | [$2,388.60](https://www.ebay.com/itm/237211685290) | direct |
| 2026-12-09 | [$2,388.60](https://www.ebay.com/itm/237211685290) | direct |
| 2026-12-08 | [$2,388.60](https://www.ebay.com/itm/237211685290) | direct |
| 2026-12-07 | [$2,388.60](https://www.ebay.com/itm/237211685290) | direct |
| 2026-12-06 | [$2,388.60](https://www.ebay.com/itm/237211685290) | direct |
| 2026-12-05 | [$2,388.60](https://www.ebay.com/itm/237211685290) | direct |
| 2026-12-04 | [$2,388.60](https://www.ebay.com/itm/237211685290) | direct |
| 2026-12-03 | [$2,388.60](https://www.ebay.com/itm/237211685290) | direct |
| 2026-12-02 | [$2,388.60](https://www.ebay.com/itm/237211685290) | direct |
| 2026-12-01 | [$2,388.60](https://www.ebay.com/itm/237211685290) | direct |
| 2026-11-30 | [$2,388.60](https://www.ebay.com/itm/237211685290) | direct |

##### MacBook Pro 16 M2 Max 96GB — eBay (used)
Low $2,275.00 · High $3,808.99 · 9 entries

| Date | Price | Basis |
|---|--:|---|
| 2027-01-02 | [$3,199.00](https://www.ebay.com/itm/206798281226) | direct |
| 2027-01-01 | [$3,199.00](https://www.ebay.com/itm/206798281226) | direct |
| 2026-12-31 | [$3,299.00](https://www.ebay.com/itm/206798281226) | direct |
| 2026-12-27 | [$2,300.00](https://www.ebay.com/itm/366906565994) | direct |
| 2026-11-25 | [$2,550.00](https://www.ebay.com/itm/377674208539) | direct |
| 2026-11-21 | [$2,275.00](https://www.ebay.com/itm/227624007983) | direct |
| 2026-11-20 | [$3,808.99](https://www.ebay.com/itm/900057933198) | direct |
| 2026-11-19 | [$3,808.99](https://www.ebay.com/itm/900057933198) | direct |
| 2026-11-18 | [$3,808.99](https://www.ebay.com/itm/900057933198) | direct |

##### MacBook Pro 16 M3 Max 128GB — eBay (refurbished)
Low $3,151.80 · High $5,279.99 · 26 entries

| Date | Price | Basis |
|---|--:|---|
| 2027-01-02 | [$4,399.00](https://www.ebay.com/itm/336972404836) | direct |
| 2027-01-01 | [$3,799.00](https://www.ebay.com/itm/336972698077) | direct |
| 2026-12-31 | [$3,801.95](https://www.ebay.com/itm/900059320890) | direct |
| 2026-12-30 | [$3,801.95](https://www.ebay.com/itm/900059320890) | direct |
| 2026-12-29 | [$3,762.00](https://www.ebay.com/itm/336919748484) | direct |
| 2026-12-28 | [$3,762.00](https://www.ebay.com/itm/336919748484) | direct |
| 2026-12-27 | [$3,762.00](https://www.ebay.com/itm/336919748484) | direct |
| 2026-12-26 | [$3,762.00](https://www.ebay.com/itm/336919748484) | direct |
| 2026-12-25 | [$3,762.00](https://www.ebay.com/itm/336919748484) | direct |
| 2026-12-24 | [$3,151.80](https://www.ebay.com/itm/237209405178) | direct |
| 2026-12-10 | [$3,151.80](https://www.ebay.com/itm/237209405178) | direct |
| 2026-12-08 | [$4,799.99](https://www.ebay.com/itm/287021044469) | direct |
| 2026-12-07 | [$4,799.99](https://www.ebay.com/itm/287021044469) | direct |
| 2026-12-02 | [$3,699.00](https://www.ebay.com/itm/336919748484) | direct |
| 2026-12-01 | [$3,699.00](https://www.ebay.com/itm/336919748484) | direct |
| 2026-11-30 | [$3,762.00](https://www.ebay.com/itm/336919748484) | direct |
| 2026-11-29 | [$3,762.00](https://www.ebay.com/itm/336919748484) | direct |
| 2026-11-28 | [$3,151.80](https://www.ebay.com/itm/237209405178) | direct |
| 2026-11-27 | [$3,151.80](https://www.ebay.com/itm/237209405178) | direct |
| 2026-11-26 | [$5,279.99](https://www.ebay.com/itm/287021044469) | direct |
| 2026-11-25 | [$5,279.99](https://www.ebay.com/itm/287021044469) | direct |
| 2026-11-24 | [$5,279.99](https://www.ebay.com/itm/287021044469) | direct |
| 2026-11-23 | [$5,279.99](https://www.ebay.com/itm/287021044469) | direct |
| 2026-11-22 | [$5,279.99](https://www.ebay.com/itm/287021044469) | direct |
| 2026-11-21 | [$5,279.99](https://www.ebay.com/itm/287021044469) | direct |
| 2026-11-20 | [$5,279.99](https://www.ebay.com/itm/287021044469) | direct |

##### MacBook Pro 16 M3 Max 128GB — eBay (used)
Low $3,550.00 · High $4,499.00 · 20 entries

| Date | Price | Basis |
|---|--:|---|
| 2026-12-23 | [$3,799.00](https://www.ebay.com/itm/336935371218) | direct |
| 2026-12-22 | [$3,799.00](https://www.ebay.com/itm/336935371218) | direct |
| 2026-12-21 | [$3,799.00](https://www.ebay.com/itm/336935371218) | direct |
| 2026-12-20 | [$3,799.00](https://www.ebay.com/itm/336935371218) | direct |
| 2026-12-19 | [$3,699.00](https://www.ebay.com/itm/801036779355) | direct |
| 2026-12-18 | [$3,699.00](https://www.ebay.com/itm/801036779355) | direct |
| 2026-12-17 | [$3,699.00](https://www.ebay.com/itm/801036779355) | direct |
| 2026-12-16 | [$3,699.00](https://www.ebay.com/itm/801036779355) | direct |
| 2026-12-15 | [$3,699.00](https://www.ebay.com/itm/801036779355) | direct |
| 2026-12-14 | [$3,699.00](https://www.ebay.com/itm/801036779355) | direct |
| 2026-12-13 | [$3,699.00](https://www.ebay.com/itm/801036779355) | direct |
| 2026-12-12 | [$3,799.00](https://www.ebay.com/itm/336935371218) | direct |
| 2026-12-11 | [$3,799.00](https://www.ebay.com/itm/336935371218) | direct |
| 2026-12-09 | [$3,799.00](https://www.ebay.com/itm/336935371218) | direct |
| 2026-12-06 | [$3,550.00](https://www.ebay.com/itm/267863900159) | direct |
| 2026-12-05 | [$3,550.00](https://www.ebay.com/itm/267863900159) | direct |
| 2026-12-04 | [$3,550.00](https://www.ebay.com/itm/267857457966) | direct |
| 2026-12-03 | [$3,550.00](https://www.ebay.com/itm/267857457966) | direct |
| 2026-11-19 | [$4,499.00](https://www.ebay.com/itm/940099895248) | direct |
| 2026-11-18 | [$4,499.00](https://www.ebay.com/itm/940099895248) | direct |

##### MacBook Pro 16 M3 Max 48GB — Amazon (third-party seller) (refurbished)
Low $2,609.00 · High $2,609.00 · 2 entries

| Date | Price | Basis |
|---|--:|---|
| 2026-12-02 | [$2,609.00](https://www.amazon.com/dp/B0CVLM2532) | direct |
| 2026-12-01 | [$2,609.00](https://www.amazon.com/dp/B0CVLM2532) | direct |

##### MacBook Pro 16 M3 Max 64GB — Amazon (third-party seller) (refurbished)
Low $2,899.00 · High $3,199.00 · 23 entries

| Date | Price | Basis |
|---|--:|---|
| 2026-12-30 | [$2,989.00](https://www.amazon.com/dp/B0F1Z7BR77) | direct |
| 2026-12-29 | [$2,989.00](https://www.amazon.com/dp/B0F1Z7BR77) | direct |
| 2026-12-28 | [$2,989.00](https://www.amazon.com/dp/B0F1Z7BR77) | direct |
| 2026-12-27 | [$2,989.00](https://www.amazon.com/dp/B0F1Z7BR77) | direct |
| 2026-12-26 | [$2,989.00](https://www.amazon.com/dp/B0F1Z7BR77) | direct |
| 2026-12-24 | [$2,949.99](https://www.amazon.com/dp/B0F1Z7BR77) | direct |
| 2026-12-14 | [$2,899.00](https://www.amazon.com/dp/B0F1Z7BR77) | direct |
| 2026-12-09 | [$3,199.00](https://www.amazon.com/dp/B0F1Z7BR77) | direct |
| 2026-12-08 | [$3,199.00](https://www.amazon.com/dp/B0F1Z7BR77) | direct |
| 2026-12-04 | [$3,199.00](https://www.amazon.com/dp/B0F1Z7BR77) | direct |
| 2026-12-03 | [$3,199.00](https://www.amazon.com/dp/B0F1Z7BR77) | direct |
| 2026-12-02 | [$3,199.00](https://www.amazon.com/dp/B0F1Z7BR77) | direct |
| 2026-12-01 | [$3,199.00](https://www.amazon.com/dp/B0F1Z7BR77) | direct |
| 2026-11-30 | [$3,199.00](https://www.amazon.com/dp/B0F1Z7BR77) | direct |
| 2026-11-27 | [$3,199.00](https://www.amazon.com/dp/B0F1Z7BR77) | direct |
| 2026-11-25 | [$3,199.00](https://www.amazon.com/dp/B0F1Z7BR77) | direct |
| 2026-11-24 | [$3,199.00](https://www.amazon.com/dp/B0F1Z7BR77) | direct |
| 2026-11-23 | [$3,199.00](https://www.amazon.com/dp/B0F1Z7BR77) | direct |
| 2026-11-21 | [$2,949.00](https://www.amazon.com/dp/B0F1Z7BR77) | direct |
| 2026-11-20 | [$3,199.00](https://www.amazon.com/dp/B0F1Z7BR77) | direct |
| 2026-11-19 | [$3,199.00](https://www.amazon.com/dp/B0F1Z7BR77) | direct |
| 2026-11-18 | [$3,199.00](https://www.amazon.com/dp/B0F1Z7BR77) | direct |
| 2026-11-17 | [$3,199.00](https://www.amazon.com/dp/B0F1Z7BR77) | direct |

##### MacBook Pro 16 M3 Max 64GB — eBay (used)
Low $2,295.00 · High $2,499.99 · 46 entries

| Date | Price | Basis |
|---|--:|---|
| 2027-01-02 | [$2,499.99](https://www.ebay.com/itm/307287309323) | direct |
| 2027-01-01 | [$2,499.99](https://www.ebay.com/itm/307287309323) | direct |
| 2026-12-31 | [$2,379.00](https://www.ebay.com/itm/900179969020) | direct |
| 2026-12-30 | [$2,389.00](https://www.ebay.com/itm/900179969020) | direct |
| 2026-12-29 | [$2,295.00](https://www.ebay.com/itm/960361860503) | direct |
| 2026-12-28 | [$2,389.00](https://www.ebay.com/itm/900179969020) | direct |
| 2026-12-27 | [$2,389.00](https://www.ebay.com/itm/900179969020) | direct |
| 2026-12-26 | [$2,389.00](https://www.ebay.com/itm/900179969020) | direct |
| 2026-12-25 | [$2,389.00](https://www.ebay.com/itm/900179969020) | direct |
| 2026-12-24 | [$2,389.00](https://www.ebay.com/itm/900179969020) | direct |
| 2026-12-23 | [$2,389.00](https://www.ebay.com/itm/900179969020) | direct |
| 2026-12-22 | [$2,389.00](https://www.ebay.com/itm/900179969020) | direct |
| 2026-12-21 | [$2,389.00](https://www.ebay.com/itm/900179969020) | direct |
| 2026-12-20 | [$2,300.00](https://www.ebay.com/itm/307341837210) | direct |
| 2026-12-19 | [$2,389.00](https://www.ebay.com/itm/900179969020) | direct |
| 2026-12-18 | [$2,419.99](https://www.ebay.com/itm/298598919121) | direct |
| 2026-12-17 | [$2,419.99](https://www.ebay.com/itm/298598919121) | direct |
| 2026-12-16 | [$2,419.99](https://www.ebay.com/itm/298598919121) | direct |
| 2026-12-15 | [$2,419.99](https://www.ebay.com/itm/298598919121) | direct |
| 2026-12-14 | [$2,419.99](https://www.ebay.com/itm/298598919121) | direct |
| 2026-12-13 | [$2,419.99](https://www.ebay.com/itm/298598919121) | direct |
| 2026-12-12 | [$2,419.99](https://www.ebay.com/itm/298598919121) | direct |
| 2026-12-11 | [$2,419.99](https://www.ebay.com/itm/298598919121) | direct |
| 2026-12-10 | [$2,419.99](https://www.ebay.com/itm/298598919121) | direct |
| 2026-12-09 | [$2,419.99](https://www.ebay.com/itm/298598919121) | direct |
| 2026-12-08 | [$2,419.99](https://www.ebay.com/itm/298598919121) | direct |
| 2026-12-07 | [$2,419.99](https://www.ebay.com/itm/298598919121) | direct |
| 2026-12-06 | [$2,419.99](https://www.ebay.com/itm/298598919121) | direct |
| 2026-12-05 | [$2,419.99](https://www.ebay.com/itm/298598919121) | direct |
| 2026-12-04 | [$2,419.99](https://www.ebay.com/itm/298598919121) | direct |

##### MacBook Pro 16 M3 Max 96GB — eBay (refurbished)
Low $2,924.10 · High $3,249.00 · 32 entries

| Date | Price | Basis |
|---|--:|---|
| 2026-12-29 | [$2,924.10](https://www.ebay.com/itm/237218206479) | direct |
| 2026-12-28 | [$2,924.10](https://www.ebay.com/itm/237218206479) | direct |
| 2026-12-27 | [$2,924.10](https://www.ebay.com/itm/237218206479) | direct |
| 2026-12-26 | [$2,924.10](https://www.ebay.com/itm/237218206479) | direct |
| 2026-12-25 | [$2,924.10](https://www.ebay.com/itm/237218206479) | direct |
| 2026-12-24 | [$2,924.10](https://www.ebay.com/itm/237218206479) | direct |
| 2026-12-23 | [$2,924.10](https://www.ebay.com/itm/237218206479) | direct |
| 2026-12-22 | [$2,924.10](https://www.ebay.com/itm/237218206479) | direct |
| 2026-12-21 | [$2,924.10](https://www.ebay.com/itm/237218206479) | direct |
| 2026-12-20 | [$2,924.10](https://www.ebay.com/itm/237218206479) | direct |
| 2026-12-19 | [$2,924.10](https://www.ebay.com/itm/237218206479) | direct |
| 2026-12-18 | [$2,924.10](https://www.ebay.com/itm/237218206479) | direct |
| 2026-12-17 | [$2,924.10](https://www.ebay.com/itm/237218206479) | direct |
| 2026-12-16 | [$2,924.10](https://www.ebay.com/itm/237218206479) | direct |
| 2026-12-15 | [$3,249.00](https://www.ebay.com/itm/237218206479) | direct |
| 2026-12-14 | [$3,249.00](https://www.ebay.com/itm/237218206479) | direct |
| 2026-12-13 | [$3,249.00](https://www.ebay.com/itm/237218206479) | direct |
| 2026-12-12 | [$2,924.10](https://www.ebay.com/itm/237218206479) | direct |
| 2026-12-11 | [$2,924.10](https://www.ebay.com/itm/237218206479) | direct |
| 2026-12-10 | [$2,924.10](https://www.ebay.com/itm/237218206479) | direct |
| 2026-12-09 | [$2,924.10](https://www.ebay.com/itm/237218206479) | direct |
| 2026-12-08 | [$2,924.10](https://www.ebay.com/itm/237218206479) | direct |
| 2026-12-07 | [$2,924.10](https://www.ebay.com/itm/237218206479) | direct |
| 2026-12-06 | [$2,924.10](https://www.ebay.com/itm/237218206479) | direct |
| 2026-12-05 | [$2,924.10](https://www.ebay.com/itm/237218206479) | direct |
| 2026-12-04 | [$2,924.10](https://www.ebay.com/itm/237218206479) | direct |
| 2026-12-03 | [$2,924.10](https://www.ebay.com/itm/237218206479) | direct |
| 2026-12-02 | [$2,924.10](https://www.ebay.com/itm/237218206479) | direct |
| 2026-12-01 | [$2,924.10](https://www.ebay.com/itm/237218206479) | direct |
| 2026-11-30 | [$2,998.80](https://www.ebay.com/itm/237211688823) | direct |

##### MacBook Pro 16 M3 Max 96GB — eBay (used)
Low $3,990.00 · High $3,990.00 · 14 entries

| Date | Price | Basis |
|---|--:|---|
| 2027-01-02 | [$3,990.00](https://www.ebay.com/itm/277060197180) | direct |
| 2027-01-01 | [$3,990.00](https://www.ebay.com/itm/277060197180) | direct |
| 2026-12-31 | [$3,990.00](https://www.ebay.com/itm/277060197180) | direct |
| 2026-12-30 | [$3,990.00](https://www.ebay.com/itm/277060197180) | direct |
| 2026-11-27 | [$3,990.00](https://www.ebay.com/itm/277060197180) | direct |
| 2026-11-26 | [$3,990.00](https://www.ebay.com/itm/277060197180) | direct |
| 2026-11-25 | [$3,990.00](https://www.ebay.com/itm/277060197180) | direct |
| 2026-11-24 | [$3,990.00](https://www.ebay.com/itm/277060197180) | direct |
| 2026-11-23 | [$3,990.00](https://www.ebay.com/itm/277060197180) | direct |
| 2026-11-22 | [$3,990.00](https://www.ebay.com/itm/277060197180) | direct |
| 2026-11-21 | [$3,990.00](https://www.ebay.com/itm/277060197180) | direct |
| 2026-11-20 | [$3,990.00](https://www.ebay.com/itm/277060197180) | direct |
| 2026-11-19 | [$3,990.00](https://www.ebay.com/itm/277060197180) | direct |
| 2026-11-18 | [$3,990.00](https://www.ebay.com/itm/277060197180) | direct |

##### MacBook Pro 16 M4 Max 128GB — eBay (new)
Low $4,499.00 · High $6,749.00 · 34 entries

| Date | Price | Basis |
|---|--:|---|
| 2026-12-28 | [$6,250.00](https://www.ebay.com/itm/237207082090) | direct |
| 2026-12-27 | [$6,250.00](https://www.ebay.com/itm/237207082090) | direct |
| 2026-12-26 | [$6,275.00](https://www.ebay.com/itm/237207082090) | direct |
| 2026-12-25 | [$6,275.00](https://www.ebay.com/itm/237207082090) | direct |
| 2026-12-24 | [$6,275.00](https://www.ebay.com/itm/237207082090) | direct |
| 2026-12-23 | [$6,300.00](https://www.ebay.com/itm/237207082090) | direct |
| 2026-12-22 | [$6,300.00](https://www.ebay.com/itm/237207082090) | direct |
| 2026-12-21 | [$6,300.00](https://www.ebay.com/itm/237207082090) | direct |
| 2026-12-20 | [$6,325.00](https://www.ebay.com/itm/237207082090) | direct |
| 2026-12-19 | [$6,325.00](https://www.ebay.com/itm/237207082090) | direct |
| 2026-12-18 | [$6,325.00](https://www.ebay.com/itm/237207082090) | direct |
| 2026-12-17 | [$6,350.00](https://www.ebay.com/itm/237207082090) | direct |
| 2026-12-16 | [$6,350.00](https://www.ebay.com/itm/237207082090) | direct |
| 2026-12-15 | [$6,350.00](https://www.ebay.com/itm/237207082090) | direct |
| 2026-12-14 | [$6,375.00](https://www.ebay.com/itm/237207082090) | direct |
| 2026-12-13 | [$6,375.00](https://www.ebay.com/itm/237207082090) | direct |
| 2026-12-12 | [$6,375.00](https://www.ebay.com/itm/237207082090) | direct |
| 2026-12-11 | [$6,400.00](https://www.ebay.com/itm/237207082090) | direct |
| 2026-12-10 | [$6,400.00](https://www.ebay.com/itm/237207082090) | direct |
| 2026-12-09 | [$6,400.00](https://www.ebay.com/itm/237207082090) | direct |
| 2026-12-08 | [$6,150.00](https://www.ebay.com/itm/237207082090) | direct |
| 2026-12-07 | [$6,150.00](https://www.ebay.com/itm/237207082090) | direct |
| 2026-12-06 | [$6,150.00](https://www.ebay.com/itm/237207082090) | direct |
| 2026-12-05 | [$6,200.00](https://www.ebay.com/itm/237207082090) | direct |
| 2026-12-04 | [$6,250.00](https://www.ebay.com/itm/237207082090) | direct |
| 2026-12-03 | [$6,300.00](https://www.ebay.com/itm/237207082090) | direct |
| 2026-12-02 | [$6,500.00](https://www.ebay.com/itm/237207082090) | direct |
| 2026-12-01 | [$6,500.00](https://www.ebay.com/itm/237207082090) | direct |
| 2026-11-30 | [$6,749.00](https://www.ebay.com/itm/237207082090) | direct |
| 2026-11-29 | [$6,749.00](https://www.ebay.com/itm/237207082090) | direct |

##### MacBook Pro 16 M4 Max 128GB — eBay (refurbished)
Low $3,558.60 · High $5,799.00 · 20 entries

| Date | Price | Basis |
|---|--:|---|
| 2026-12-23 | [$4,449.95](https://www.ebay.com/itm/900187512495) | direct |
| 2026-12-22 | [$4,449.95](https://www.ebay.com/itm/900187512495) | direct |
| 2026-12-21 | [$5,799.00](https://www.ebay.com/itm/336946762874) | direct |
| 2026-12-20 | [$5,799.00](https://www.ebay.com/itm/336946762874) | direct |
| 2026-12-19 | [$5,799.00](https://www.ebay.com/itm/336946762874) | direct |
| 2026-12-18 | [$5,799.00](https://www.ebay.com/itm/336946762874) | direct |
| 2026-12-16 | [$4,499.00](https://www.ebay.com/itm/336938938077) | direct |
| 2026-12-15 | [$4,999.00](https://www.ebay.com/itm/336938938077) | direct |
| 2026-12-14 | [$4,999.00](https://www.ebay.com/itm/336938938077) | direct |
| 2026-12-13 | [$4,999.00](https://www.ebay.com/itm/336938938077) | direct |
| 2026-12-12 | [$4,999.00](https://www.ebay.com/itm/336938938077) | direct |
| 2026-12-05 | [$4,249.80](https://www.ebay.com/itm/336919748527) | direct |
| 2026-12-04 | [$4,249.80](https://www.ebay.com/itm/336919748527) | direct |
| 2026-12-03 | [$4,249.80](https://www.ebay.com/itm/336919748527) | direct |
| 2026-12-02 | [$4,179.00](https://www.ebay.com/itm/336919748609) | direct |
| 2026-12-01 | [$4,179.00](https://www.ebay.com/itm/336919748609) | direct |
| 2026-11-30 | [$3,914.10](https://www.ebay.com/itm/336919748495) | direct |
| 2026-11-29 | [$3,914.10](https://www.ebay.com/itm/336919748495) | direct |
| 2026-11-28 | [$3,558.60](https://www.ebay.com/itm/336919748480) | direct |
| 2026-11-27 | [$4,249.80](https://www.ebay.com/itm/237209404026) | direct |

##### MacBook Pro 16 M4 Max 128GB — eBay (used)
Low $4,390.00 · High $6,000.00 · 26 entries

| Date | Price | Basis |
|---|--:|---|
| 2027-01-02 | [$4,944.99](https://www.ebay.com/itm/900193050170) | direct |
| 2027-01-01 | [$4,944.99](https://www.ebay.com/itm/900193050170) | direct |
| 2026-12-31 | [$4,944.99](https://www.ebay.com/itm/900193050170) | direct |
| 2026-12-30 | [$4,944.99](https://www.ebay.com/itm/900193050170) | direct |
| 2026-12-29 | [$4,944.99](https://www.ebay.com/itm/900193050170) | direct |
| 2026-12-28 | [$4,944.99](https://www.ebay.com/itm/900193050170) | direct |
| 2026-12-27 | [$4,944.99](https://www.ebay.com/itm/900193050170) | direct |
| 2026-12-26 | [$4,944.99](https://www.ebay.com/itm/900193050170) | direct |
| 2026-12-25 | [$4,944.99](https://www.ebay.com/itm/900193050170) | direct |
| 2026-12-24 | [$4,944.99](https://www.ebay.com/itm/900193050170) | direct |
| 2026-12-17 | [$6,000.00](https://www.ebay.com/itm/366790976242) | direct |
| 2026-12-11 | [$4,449.99](https://www.ebay.com/itm/257893657509) | direct |
| 2026-12-10 | [$6,000.00](https://www.ebay.com/itm/366790976242) | direct |
| 2026-12-09 | [$6,000.00](https://www.ebay.com/itm/366790976242) | direct |
| 2026-12-08 | [$6,000.00](https://www.ebay.com/itm/366790976242) | direct |
| 2026-12-07 | [$6,000.00](https://www.ebay.com/itm/366790976242) | direct |
| 2026-12-06 | [$6,000.00](https://www.ebay.com/itm/366790976242) | direct |
| 2026-11-26 | [$5,599.99](https://www.ebay.com/itm/227631932522) | direct |
| 2026-11-25 | [$5,649.99](https://www.ebay.com/itm/227627893303) | direct |
| 2026-11-24 | [$5,649.99](https://www.ebay.com/itm/227627893303) | direct |
| 2026-11-23 | [$4,390.00](https://www.ebay.com/itm/168880198995) | direct |
| 2026-11-22 | [$5,699.99](https://www.ebay.com/itm/327467414019) | direct |
| 2026-11-21 | [$5,799.99](https://www.ebay.com/itm/327467414019) | direct |
| 2026-11-20 | [$5,199.00](https://www.ebay.com/itm/128186161157) | direct |
| 2026-11-19 | [$5,199.00](https://www.ebay.com/itm/128186161157) | direct |
| 2026-11-18 | [$5,199.00](https://www.ebay.com/itm/128186161157) | direct |

##### MacBook Pro 16 M4 Max 48GB — Amazon (new)
Low $3,099.95 · High $3,099.95 · 1 entry

| Date | Price | Basis |
|---|--:|---|
| 2026-12-31 | [$3,099.95](https://www.amazon.com/dp/B0GSHHBP4M) | direct |

##### MacBook Pro 16 M4 Max 48GB — Amazon (third-party seller) (new)
Low $3,089.95 · High $3,099.95 · 3 entries

| Date | Price | Basis |
|---|--:|---|
| 2027-01-02 | [$3,099.95](https://www.amazon.com/dp/B0GSHHBP4M) | direct |
| 2027-01-01 | [$3,099.95](https://www.amazon.com/dp/B0GSHHBP4M) | direct |
| 2026-11-21 | [$3,089.95](https://www.amazon.com/dp/B0GSHHBP4M) | direct |

##### MacBook Pro 16 M4 Max 48GB — Amazon (third-party seller) (refurbished)
Low $2,929.99 · High $3,272.00 · 3 entries

| Date | Price | Basis |
|---|--:|---|
| 2026-11-19 | [$3,272.00](https://www.amazon.com/dp/B0DN25LGK8) | direct |
| 2026-11-18 | [$2,929.99](https://www.amazon.com/dp/B0DN25LGK8) | direct |
| 2026-11-17 | [$3,272.00](https://www.amazon.com/dp/B0DN25LGK8) | direct |

##### MacBook Pro 16 M4 Max 48GB — Apple (Certified Refurbished) (refurbished)
Low $3,739.00 · High $3,739.00 · 3 entries

| Date | Price | Basis |
|---|--:|---|
| 2026-11-26 | [$3,739.00](https://www.apple.com/shop/product/fx313ll/a/Refurbished-16-inch-MacBook-Pro-Apple-M4-Max-Chip-with-16%E2%80%91Core-CPU-and-40%E2%80%91Core-GPU-Space-Black) | direct |
| 2026-11-25 | [$3,739.00](https://www.apple.com/shop/product/fx313ll/a/Refurbished-16-inch-MacBook-Pro-Apple-M4-Max-Chip-with-16%E2%80%91Core-CPU-and-40%E2%80%91Core-GPU-Space-Black) | direct |
| 2026-11-24 | [$3,739.00](https://www.apple.com/shop/product/fx313ll/a/Refurbished-16-inch-MacBook-Pro-Apple-M4-Max-Chip-with-16%E2%80%91Core-CPU-and-40%E2%80%91Core-GPU-Space-Black) | direct |

##### MacBook Pro 16 M4 Max 64GB — Amazon (third-party seller) (refurbished)
Low $3,299.95 · High $3,429.99 · 4 entries

| Date | Price | Basis |
|---|--:|---|
| 2026-12-04 | [$3,429.99](https://www.amazon.com/dp/B0F1KYQBXN) | direct |
| 2026-11-22 | [$3,299.95](https://www.amazon.com/dp/B0F1KYQBXN) | direct |
| 2026-11-21 | [$3,299.95](https://www.amazon.com/dp/B0F1KYQBXN) | direct |
| 2026-11-20 | [$3,299.95](https://www.amazon.com/dp/B0F1KYQBXN) | direct |

##### MacBook Pro 16 M4 Max 64GB — eBay (new)
Low $4,299.99 · High $4,299.99 · 5 entries

| Date | Price | Basis |
|---|--:|---|
| 2026-12-23 | [$4,299.99](https://www.ebay.com/itm/307341851935) | direct |
| 2026-12-22 | [$4,299.99](https://www.ebay.com/itm/307341851935) | direct |
| 2026-12-21 | [$4,299.99](https://www.ebay.com/itm/307341851935) | direct |
| 2026-12-20 | [$4,299.99](https://www.ebay.com/itm/307341851935) | direct |
| 2026-12-19 | [$4,299.99](https://www.ebay.com/itm/307341851935) | direct |

##### MacBook Pro 16 M4 Max 64GB — eBay (refurbished)
Low $3,059.10 · High $3,379.95 · 22 entries

| Date | Price | Basis |
|---|--:|---|
| 2026-12-31 | [$3,379.95](https://www.ebay.com/itm/900158128556) | direct |
| 2026-12-30 | [$3,089.95](https://www.ebay.com/itm/307111029662) | direct |
| 2026-12-29 | [$3,089.95](https://www.ebay.com/itm/307111029662) | direct |
| 2026-12-12 | [$3,151.80](https://www.ebay.com/itm/237211693652) | direct |
| 2026-12-11 | [$3,151.80](https://www.ebay.com/itm/237211693652) | direct |
| 2026-12-10 | [$3,151.80](https://www.ebay.com/itm/237211693652) | direct |
| 2026-12-09 | [$3,151.80](https://www.ebay.com/itm/237211693652) | direct |
| 2026-12-08 | [$3,151.80](https://www.ebay.com/itm/237211693652) | direct |
| 2026-12-07 | [$3,151.80](https://www.ebay.com/itm/237211693652) | direct |
| 2026-12-06 | [$3,151.80](https://www.ebay.com/itm/237211693652) | direct |
| 2026-12-05 | [$3,151.80](https://www.ebay.com/itm/237211693652) | direct |
| 2026-12-04 | [$3,059.10](https://www.ebay.com/itm/237217850952) | direct |
| 2026-12-03 | [$3,059.10](https://www.ebay.com/itm/237217850952) | direct |
| 2026-12-02 | [$3,059.10](https://www.ebay.com/itm/237217850952) | direct |
| 2026-12-01 | [$3,059.10](https://www.ebay.com/itm/237217850952) | direct |
| 2026-11-30 | [$3,151.80](https://www.ebay.com/itm/237211693652) | direct |
| 2026-11-29 | [$3,151.80](https://www.ebay.com/itm/237211693652) | direct |
| 2026-11-28 | [$3,151.80](https://www.ebay.com/itm/237211693652) | direct |
| 2026-11-26 | [$3,199.00](https://www.ebay.com/itm/307255647271) | direct |
| 2026-11-25 | [$3,199.00](https://www.ebay.com/itm/307255647271) | direct |
| 2026-11-24 | [$3,097.00](https://www.ebay.com/itm/366748286165) | direct |
| 2026-11-18 | [$3,097.00](https://www.ebay.com/itm/366748286165) | direct |

##### MacBook Pro 16 M4 Max 64GB — eBay (used)
Low $2,899.99 · High $3,514.05 · 25 entries

| Date | Price | Basis |
|---|--:|---|
| 2027-01-02 | [$3,500.00](https://www.ebay.com/itm/820481185756) | direct |
| 2027-01-01 | [$3,514.05](https://www.ebay.com/itm/117518415619) | direct |
| 2026-12-28 | [$2,899.99](https://www.ebay.com/itm/327527683016) | direct |
| 2026-12-27 | [$2,899.99](https://www.ebay.com/itm/327527683016) | direct |
| 2026-12-26 | [$2,949.99](https://www.ebay.com/itm/327523319078) | direct |
| 2026-12-25 | [$2,949.99](https://www.ebay.com/itm/327523319078) | direct |
| 2026-12-24 | [$2,949.99](https://www.ebay.com/itm/327523319078) | direct |
| 2026-12-23 | [$2,999.99](https://www.ebay.com/itm/227672571632) | direct |
| 2026-12-22 | [$2,999.99](https://www.ebay.com/itm/227672571632) | direct |
| 2026-12-21 | [$3,074.99](https://www.ebay.com/itm/227669247840) | direct |
| 2026-12-20 | [$3,074.99](https://www.ebay.com/itm/227669247840) | direct |
| 2026-12-19 | [$3,099.99](https://www.ebay.com/itm/327511759242) | direct |
| 2026-12-18 | [$3,099.99](https://www.ebay.com/itm/327511759242) | direct |
| 2026-12-17 | [$2,999.00](https://www.ebay.com/itm/336943592892) | direct |
| 2026-12-16 | [$2,999.00](https://www.ebay.com/itm/336943592892) | direct |
| 2026-12-15 | [$2,999.00](https://www.ebay.com/itm/336942176178) | direct |
| 2026-12-14 | [$3,199.99](https://www.ebay.com/itm/327500182019) | direct |
| 2026-12-13 | [$3,100.00](https://www.ebay.com/itm/227659687165) | direct |
| 2026-11-27 | [$3,299.99](https://www.ebay.com/itm/147696024905) | direct |
| 2026-11-23 | [$2,964.99](https://www.ebay.com/itm/227585032379) | direct |
| 2026-11-22 | [$2,984.99](https://www.ebay.com/itm/227585032379) | direct |
| 2026-11-21 | [$2,999.00](https://www.ebay.com/itm/227585032379) | direct |
| 2026-11-20 | [$3,049.00](https://www.ebay.com/itm/227585032379) | direct |
| 2026-11-19 | [$3,077.00](https://www.ebay.com/itm/227585032379) | direct |
| 2026-11-18 | [$2,950.00](https://www.ebay.com/itm/168860884127) | direct |

##### MacBook Pro 16 M4 Pro 48GB — Amazon (third-party seller) (refurbished)
Low $1,999.00 · High $2,474.99 · 44 entries

| Date | Price | Basis |
|---|--:|---|
| 2027-01-02 | [$2,299.99](https://www.amazon.com/dp/B0DSFNC8GQ) | direct |
| 2027-01-01 | [$2,299.99](https://www.amazon.com/dp/B0DSFNC8GQ) | direct |
| 2026-12-31 | [$2,375.00](https://www.amazon.com/dp/B0DNDH1W77) | direct |
| 2026-12-30 | [$2,428.37](https://www.amazon.com/dp/B0DSFNC8GQ) | direct |
| 2026-12-29 | [$2,209.00](https://www.amazon.com/dp/B0DSFNC8GQ) | direct |
| 2026-12-28 | [$2,449.90](https://www.amazon.com/dp/B0DSFNC8GQ) | direct |
| 2026-12-27 | [$2,449.90](https://www.amazon.com/dp/B0DSFNC8GQ) | direct |
| 2026-12-26 | [$2,449.90](https://www.amazon.com/dp/B0DSFNC8GQ) | direct |
| 2026-12-25 | [$2,283.00](https://www.amazon.com/dp/B0DSFNC8GQ) | direct |
| 2026-12-24 | [$1,999.00](https://www.amazon.com/dp/B0DSFNC8GQ) | direct |
| 2026-12-23 | [$1,999.00](https://www.amazon.com/dp/B0DSFNC8GQ) | direct |
| 2026-12-22 | [$2,375.00](https://www.amazon.com/dp/B0DSFNC8GQ) | direct |
| 2026-12-21 | [$2,111.00](https://www.amazon.com/dp/B0DNDH1W77) | direct |
| 2026-12-20 | [$2,111.00](https://www.amazon.com/dp/B0DNDH1W77) | direct |
| 2026-12-19 | [$2,111.00](https://www.amazon.com/dp/B0DNDH1W77) | direct |
| 2026-12-18 | [$2,199.00](https://www.amazon.com/dp/B0DSFNC8GQ) | direct |
| 2026-12-17 | [$1,999.00](https://www.amazon.com/dp/B0DSFNC8GQ) | direct |
| 2026-12-16 | [$2,099.99](https://www.amazon.com/dp/B0DNDH1W77) | direct |
| 2026-12-15 | [$2,149.99](https://www.amazon.com/dp/B0DNDH1W77) | direct |
| 2026-12-14 | [$2,199.00](https://www.amazon.com/dp/B0DSFNC8GQ) | direct |
| 2026-12-13 | [$2,199.00](https://www.amazon.com/dp/B0DSFNC8GQ) | direct |
| 2026-12-12 | [$2,199.00](https://www.amazon.com/dp/B0DSFNC8GQ) | direct |
| 2026-12-11 | [$2,099.00](https://www.amazon.com/dp/B0DSFNC8GQ) | direct |
| 2026-12-10 | [$2,099.00](https://www.amazon.com/dp/B0DSFNC8GQ) | direct |
| 2026-12-09 | [$2,099.99](https://www.amazon.com/dp/B0DNDH1W77) | direct |
| 2026-12-08 | [$2,099.99](https://www.amazon.com/dp/B0DNDH1W77) | direct |
| 2026-12-07 | [$2,099.99](https://www.amazon.com/dp/B0DNDH1W77) | direct |
| 2026-12-05 | [$2,199.00](https://www.amazon.com/dp/B0DSFNC8GQ) | direct |
| 2026-12-04 | [$2,259.00](https://www.amazon.com/dp/B0DNDH1W77) | direct |
| 2026-12-02 | [$2,099.98](https://www.amazon.com/dp/B0DSFNC8GQ) | direct |

##### MacBook Pro 16 M4 Pro 48GB — Apple (Certified Refurbished) (refurbished)
Low $2,719.00 · High $4,249.00 · 6 entries

| Date | Price | Basis |
|---|--:|---|
| 2027-01-02 | [$4,249.00](https://www.apple.com/shop/product/g1fu5ll/a/refurbished-16-inch-macbook-pro-apple-m4-pro-chip-with-14%E2%80%91core-cpu-and-20%E2%80%91core-gpu-space-black) | direct |
| 2027-01-01 | [$4,249.00](https://www.apple.com/shop/product/g1fu5ll/a/refurbished-16-inch-macbook-pro-apple-m4-pro-chip-with-14%E2%80%91core-cpu-and-20%E2%80%91core-gpu-space-black) | direct |
| 2026-12-31 | [$4,249.00](https://www.apple.com/shop/product/g1fu5ll/a/refurbished-16-inch-macbook-pro-apple-m4-pro-chip-with-14%E2%80%91core-cpu-and-20%E2%80%91core-gpu-space-black) | direct |
| 2026-12-30 | [$4,249.00](https://www.apple.com/shop/product/g1fu5ll/a/refurbished-16-inch-macbook-pro-apple-m4-pro-chip-with-14%E2%80%91core-cpu-and-20%E2%80%91core-gpu-space-black) | direct |
| 2026-11-26 | [$2,719.00](https://www.apple.com/shop/product/fx2u3ll/a/Refurbished-16-inch-MacBook-Pro-Apple-M4-Pro-Chip-with-14%E2%80%91Core-CPU-and-20%E2%80%91Core-GPU-Silver) | direct |
| 2026-11-24 | [$2,719.00](https://www.apple.com/shop/product/fx2u3ll/a/Refurbished-16-inch-MacBook-Pro-Apple-M4-Pro-Chip-with-14%E2%80%91Core-CPU-and-20%E2%80%91Core-GPU-Silver) | direct |

##### MacBook Pro 16 M5 Max 128GB — Amazon (third-party seller) (new)
Low $6,999.00 · High $7,874.00 · 39 entries

| Date | Price | Basis |
|---|--:|---|
| 2027-01-02 | [$6,999.00](https://www.amazon.com/dp/B0GV1GX1F7) | direct |
| 2027-01-01 | [$7,874.00](https://www.amazon.com/dp/B0GSXC4TZ9) | direct |
| 2026-12-23 | [$6,999.00](https://www.amazon.com/dp/B0GV1GX1F7) | direct |
| 2026-12-22 | [$6,999.00](https://www.amazon.com/dp/B0GV1GX1F7) | direct |
| 2026-12-21 | [$6,999.00](https://www.amazon.com/dp/B0GV1GX1F7) | direct |
| 2026-12-20 | [$6,999.00](https://www.amazon.com/dp/B0GV1GX1F7) | direct |
| 2026-12-19 | [$6,999.00](https://www.amazon.com/dp/B0GV1GX1F7) | direct |
| 2026-12-18 | [$6,999.00](https://www.amazon.com/dp/B0GV1GX1F7) | direct |
| 2026-12-17 | [$6,999.00](https://www.amazon.com/dp/B0GV1GX1F7) | direct |
| 2026-12-16 | [$6,999.00](https://www.amazon.com/dp/B0GV1GX1F7) | direct |
| 2026-12-15 | [$6,999.00](https://www.amazon.com/dp/B0GV1GX1F7) | direct |
| 2026-12-14 | [$6,999.00](https://www.amazon.com/dp/B0GV1GX1F7) | direct |
| 2026-12-13 | [$6,999.00](https://www.amazon.com/dp/B0GV1GX1F7) | direct |
| 2026-12-12 | [$6,999.00](https://www.amazon.com/dp/B0GV1GX1F7) | direct |
| 2026-12-11 | [$6,999.00](https://www.amazon.com/dp/B0GYZYQC19) | direct |
| 2026-12-10 | [$6,999.00](https://www.amazon.com/dp/B0GV1GX1F7) | direct |
| 2026-12-09 | [$6,999.00](https://www.amazon.com/dp/B0GV1GX1F7) | direct |
| 2026-12-08 | [$6,999.00](https://www.amazon.com/dp/B0GV1GX1F7) | direct |
| 2026-12-07 | [$6,999.00](https://www.amazon.com/dp/B0GV1GX1F7) | direct |
| 2026-12-06 | [$6,999.00](https://www.amazon.com/dp/B0GV1GX1F7) | direct |
| 2026-12-05 | [$6,999.00](https://www.amazon.com/dp/B0GYZYQC19) | direct |
| 2026-12-04 | [$7,699.99](https://www.amazon.com/dp/B0H4HYD6PX) | direct |
| 2026-12-03 | [$6,999.00](https://www.amazon.com/dp/B0GV1GX1F7) | direct |
| 2026-12-02 | [$7,699.99](https://www.amazon.com/dp/B0H4HYD6PX) | direct |
| 2026-12-01 | [$7,699.99](https://www.amazon.com/dp/B0H4HYD6PX) | direct |
| 2026-11-30 | [$7,699.99](https://www.amazon.com/dp/B0H4HYD6PX) | direct |
| 2026-11-29 | [$7,699.99](https://www.amazon.com/dp/B0HNQZNNSK) | direct |
| 2026-11-28 | [$7,699.99](https://www.amazon.com/dp/B0H4HYD6PX) | direct |
| 2026-11-27 | [$7,699.99](https://www.amazon.com/dp/B0H4HYD6PX) | direct |
| 2026-11-26 | [$7,699.99](https://www.amazon.com/dp/B0H4HYD6PX) | direct |

##### MacBook Pro 16 M5 Max 128GB — Apple (Certified Refurbished) (refurbished)
Low $5,949.00 · High $8,629.00 · 5 entries

| Date | Price | Basis |
|---|--:|---|
| 2026-12-17 | [$6,799.00](https://www.apple.com/shop/product/g1myfll/a/Refurbished-16-inch-MacBook-Pro-Apple-M5-Max-chip-with-18%E2%80%91Core-CPU-and-40%E2%80%91Core-GPU-Silver) | direct |
| 2026-12-16 | [$5,949.00](https://www.apple.com/shop/product/g1myell/a/Refurbished-16-inch-MacBook-Pro-Apple-M5-Max-chip-with-18%E2%80%91Core-CPU-and-40%E2%80%91Core-GPU-Silver) | direct |
| 2026-12-10 | [$8,629.00](https://www.apple.com/shop/product/g1my9ll/a/Refurbished-16-inch-MacBook-Pro-Apple-M5-Max-chip-with-18%E2%80%91Core-CPU-and-40%E2%80%91Core-GPU-Nano-texture-display-Silver) | direct |
| 2026-11-25 | [$6,799.00](https://www.apple.com/shop/product/g1myfll/a/Refurbished-16-inch-MacBook-Pro-Apple-M5-Max-chip-with-18%E2%80%91Core-CPU-and-40%E2%80%91Core-GPU-Silver) | direct |
| 2026-11-19 | [$8,499.00](https://www.apple.com/shop/product/g1mygll/a/Refurbished-16-inch-MacBook-Pro-Apple-M5-Max-chip-with-18%E2%80%91Core-CPU-and-40%E2%80%91Core-GPU-Silver) | direct |

##### MacBook Pro 16 M5 Max 128GB — eBay (new)
Low $5,799.00 · High $6,600.00 · 46 entries

| Date | Price | Basis |
|---|--:|---|
| 2027-01-02 | [$6,500.00](https://www.ebay.com/itm/227683716604) | direct |
| 2027-01-01 | [$6,500.00](https://www.ebay.com/itm/227683716604) | direct |
| 2026-12-31 | [$6,500.00](https://www.ebay.com/itm/227683716604) | direct |
| 2026-12-30 | [$6,500.00](https://www.ebay.com/itm/227683716604) | direct |
| 2026-12-29 | [$6,500.00](https://www.ebay.com/itm/227610055525) | direct |
| 2026-12-28 | [$6,500.00](https://www.ebay.com/itm/227610055525) | direct |
| 2026-12-27 | [$6,500.00](https://www.ebay.com/itm/227610055525) | direct |
| 2026-12-26 | [$6,500.00](https://www.ebay.com/itm/227610055525) | direct |
| 2026-12-25 | [$6,500.00](https://www.ebay.com/itm/227610055525) | direct |
| 2026-12-24 | [$6,500.00](https://www.ebay.com/itm/227610055525) | direct |
| 2026-12-23 | [$6,500.00](https://www.ebay.com/itm/227610055525) | direct |
| 2026-12-22 | [$6,199.00](https://www.ebay.com/itm/227610055525) | direct |
| 2026-12-21 | [$6,199.00](https://www.ebay.com/itm/227610055525) | direct |
| 2026-12-20 | [$6,199.00](https://www.ebay.com/itm/227610055525) | direct |
| 2026-12-19 | [$6,210.00](https://www.ebay.com/itm/227610055525) | direct |
| 2026-12-18 | [$6,210.00](https://www.ebay.com/itm/227610055525) | direct |
| 2026-12-17 | [$6,210.00](https://www.ebay.com/itm/227610055525) | direct |
| 2026-12-16 | [$6,210.00](https://www.ebay.com/itm/227610055525) | direct |
| 2026-12-15 | [$6,210.00](https://www.ebay.com/itm/227610055525) | direct |
| 2026-12-14 | [$6,250.00](https://www.ebay.com/itm/227610055525) | direct |
| 2026-12-13 | [$6,250.00](https://www.ebay.com/itm/227610055525) | direct |
| 2026-12-12 | [$5,799.00](https://www.ebay.com/itm/900163850932) | direct |
| 2026-12-11 | [$6,250.00](https://www.ebay.com/itm/227610055525) | direct |
| 2026-12-10 | [$6,300.00](https://www.ebay.com/itm/227610055525) | direct |
| 2026-12-09 | [$6,300.00](https://www.ebay.com/itm/227610055525) | direct |
| 2026-12-08 | [$6,300.00](https://www.ebay.com/itm/227610055525) | direct |
| 2026-12-07 | [$6,400.00](https://www.ebay.com/itm/227610055525) | direct |
| 2026-12-06 | [$6,400.00](https://www.ebay.com/itm/227610055525) | direct |
| 2026-12-05 | [$6,400.00](https://www.ebay.com/itm/227610055525) | direct |
| 2026-12-04 | [$6,000.00](https://www.ebay.com/itm/960271443101) | direct |

##### MacBook Pro 16 M5 Max 128GB — eBay (refurbished)
Low $5,653.47 · High $5,769.00 · 7 entries

| Date | Price | Basis |
|---|--:|---|
| 2026-12-23 | [$5,699.05](https://www.ebay.com/itm/377706150575) | direct |
| 2026-12-22 | [$5,699.05](https://www.ebay.com/itm/377706150575) | direct |
| 2026-12-11 | [$5,769.00](https://www.ebay.com/itm/900153781962) | direct |
| 2026-12-10 | [$5,769.00](https://www.ebay.com/itm/900153781962) | direct |
| 2026-12-09 | [$5,769.00](https://www.ebay.com/itm/900153781962) | direct |
| 2026-12-08 | [$5,769.00](https://www.ebay.com/itm/900153781962) | direct |
| 2026-11-27 | [$5,653.47](https://www.ebay.com/itm/128214474626) | direct |

##### MacBook Pro 16 M5 Max 128GB — eBay (used)
Low $5,299.00 · High $6,000.00 · 39 entries

| Date | Price | Basis |
|---|--:|---|
| 2027-01-02 | [$5,990.00](https://www.ebay.com/itm/227644004565) | direct |
| 2027-01-01 | [$5,990.00](https://www.ebay.com/itm/227644004565) | direct |
| 2026-12-31 | [$5,990.00](https://www.ebay.com/itm/227644004565) | direct |
| 2026-12-30 | [$5,990.00](https://www.ebay.com/itm/227644004565) | direct |
| 2026-12-29 | [$5,990.00](https://www.ebay.com/itm/227644004565) | direct |
| 2026-12-28 | [$5,990.00](https://www.ebay.com/itm/227644004565) | direct |
| 2026-12-27 | [$5,990.00](https://www.ebay.com/itm/227644004565) | direct |
| 2026-12-26 | [$5,990.00](https://www.ebay.com/itm/227644004565) | direct |
| 2026-12-25 | [$5,990.00](https://www.ebay.com/itm/227644004565) | direct |
| 2026-12-24 | [$5,669.00](https://www.ebay.com/itm/128267454985) | direct |
| 2026-12-21 | [$5,700.00](https://www.ebay.com/itm/366892896735) | direct |
| 2026-12-20 | [$5,700.00](https://www.ebay.com/itm/366892896735) | direct |
| 2026-12-19 | [$5,750.00](https://www.ebay.com/itm/147730189888) | direct |
| 2026-12-18 | [$5,750.00](https://www.ebay.com/itm/147730189888) | direct |
| 2026-12-17 | [$5,750.00](https://www.ebay.com/itm/147730189888) | direct |
| 2026-12-16 | [$5,750.00](https://www.ebay.com/itm/147730189888) | direct |
| 2026-12-15 | [$5,900.00](https://www.ebay.com/itm/366881484615) | direct |
| 2026-12-14 | [$5,990.00](https://www.ebay.com/itm/227644004565) | direct |
| 2026-12-13 | [$5,990.00](https://www.ebay.com/itm/227644004565) | direct |
| 2026-12-12 | [$5,990.00](https://www.ebay.com/itm/227644004565) | direct |
| 2026-12-07 | [$5,900.00](https://www.ebay.com/itm/366847841718) | direct |
| 2026-12-06 | [$5,900.00](https://www.ebay.com/itm/366847841718) | direct |
| 2026-12-05 | [$5,900.00](https://www.ebay.com/itm/366847841718) | direct |
| 2026-12-04 | [$5,900.00](https://www.ebay.com/itm/366847841718) | direct |
| 2026-12-03 | [$5,900.00](https://www.ebay.com/itm/366847841718) | direct |
| 2026-12-02 | [$5,900.00](https://www.ebay.com/itm/366847841718) | direct |
| 2026-12-01 | [$5,900.00](https://www.ebay.com/itm/366847841718) | direct |
| 2026-11-30 | [$5,299.00](https://www.ebay.com/itm/147703154905) | direct |
| 2026-11-29 | [$6,000.00](https://www.ebay.com/itm/366841273170) | direct |
| 2026-11-28 | [$6,000.00](https://www.ebay.com/itm/366841273170) | direct |

##### MacBook Pro 16 M5 Max 48GB — Amazon (new)
Low $4,149.00 · High $4,499.00 · 2 entries

| Date | Price | Basis |
|---|--:|---|
| 2026-11-18 | [$4,149.00](https://www.amazon.com/dp/B0GR1G6V6H) | direct |
| 2026-11-17 | [$4,499.00](https://www.amazon.com/dp/B0GR1G6V6H) | direct |

##### MacBook Pro 16 M5 Max 48GB — Amazon (third-party seller) (new)
Low $4,496.50 · High $4,941.00 · 5 entries

| Date | Price | Basis |
|---|--:|---|
| 2026-12-07 | [$4,941.00](https://www.amazon.com/dp/B0GR17WKN3) | direct |
| 2026-12-06 | [$4,941.00](https://www.amazon.com/dp/B0GR17WKN3) | direct |
| 2026-12-05 | [$4,941.00](https://www.amazon.com/dp/B0GR17WKN3) | direct |
| 2026-12-04 | [$4,941.00](https://www.amazon.com/dp/B0GR17WKN3) | direct |
| 2026-11-18 | [$4,496.50](https://www.amazon.com/dp/B0GR1G6V6H) | direct |

##### MacBook Pro 16 M5 Max 48GB — Apple (Certified Refurbished) (refurbished)
Low $4,249.00 · High $4,249.00 · 47 entries

| Date | Price | Basis |
|---|--:|---|
| 2027-01-02 | [$4,249.00](https://www.apple.com/shop/product/fge94ll/a/Refurbished-16-inch-MacBook-Pro-Apple-M5-Max-chip-with-18%E2%80%91Core-CPU-and-40%E2%80%91Core-GPU-Silver) | direct |
| 2027-01-01 | [$4,249.00](https://www.apple.com/shop/product/fge94ll/a/Refurbished-16-inch-MacBook-Pro-Apple-M5-Max-chip-with-18%E2%80%91Core-CPU-and-40%E2%80%91Core-GPU-Silver) | direct |
| 2026-12-31 | [$4,249.00](https://www.apple.com/shop/product/fge94ll/a/Refurbished-16-inch-MacBook-Pro-Apple-M5-Max-chip-with-18%E2%80%91Core-CPU-and-40%E2%80%91Core-GPU-Silver) | direct |
| 2026-12-30 | [$4,249.00](https://www.apple.com/shop/product/fge94ll/a/Refurbished-16-inch-MacBook-Pro-Apple-M5-Max-chip-with-18%E2%80%91Core-CPU-and-40%E2%80%91Core-GPU-Silver) | direct |
| 2026-12-29 | [$4,249.00](https://www.apple.com/shop/product/fge94ll/a/Refurbished-16-inch-MacBook-Pro-Apple-M5-Max-chip-with-18%E2%80%91Core-CPU-and-40%E2%80%91Core-GPU-Silver) | direct |
| 2026-12-28 | [$4,249.00](https://www.apple.com/shop/product/fge94ll/a/Refurbished-16-inch-MacBook-Pro-Apple-M5-Max-chip-with-18%E2%80%91Core-CPU-and-40%E2%80%91Core-GPU-Silver) | direct |
| 2026-12-27 | [$4,249.00](https://www.apple.com/shop/product/fge94ll/a/Refurbished-16-inch-MacBook-Pro-Apple-M5-Max-chip-with-18%E2%80%91Core-CPU-and-40%E2%80%91Core-GPU-Silver) | direct |
| 2026-12-26 | [$4,249.00](https://www.apple.com/shop/product/fge94ll/a/Refurbished-16-inch-MacBook-Pro-Apple-M5-Max-chip-with-18%E2%80%91Core-CPU-and-40%E2%80%91Core-GPU-Silver) | direct |
| 2026-12-25 | [$4,249.00](https://www.apple.com/shop/product/fge94ll/a/Refurbished-16-inch-MacBook-Pro-Apple-M5-Max-chip-with-18%E2%80%91Core-CPU-and-40%E2%80%91Core-GPU-Silver) | direct |
| 2026-12-24 | [$4,249.00](https://www.apple.com/shop/product/fge94ll/a/Refurbished-16-inch-MacBook-Pro-Apple-M5-Max-chip-with-18%E2%80%91Core-CPU-and-40%E2%80%91Core-GPU-Silver) | direct |
| 2026-12-23 | [$4,249.00](https://www.apple.com/shop/product/fge94ll/a/Refurbished-16-inch-MacBook-Pro-Apple-M5-Max-chip-with-18%E2%80%91Core-CPU-and-40%E2%80%91Core-GPU-Silver) | direct |
| 2026-12-22 | [$4,249.00](https://www.apple.com/shop/product/fge94ll/a/Refurbished-16-inch-MacBook-Pro-Apple-M5-Max-chip-with-18%E2%80%91Core-CPU-and-40%E2%80%91Core-GPU-Silver) | direct |
| 2026-12-21 | [$4,249.00](https://www.apple.com/shop/product/fge94ll/a/Refurbished-16-inch-MacBook-Pro-Apple-M5-Max-chip-with-18%E2%80%91Core-CPU-and-40%E2%80%91Core-GPU-Silver) | direct |
| 2026-12-20 | [$4,249.00](https://www.apple.com/shop/product/fge94ll/a/Refurbished-16-inch-MacBook-Pro-Apple-M5-Max-chip-with-18%E2%80%91Core-CPU-and-40%E2%80%91Core-GPU-Silver) | direct |
| 2026-12-19 | [$4,249.00](https://www.apple.com/shop/product/fge94ll/a/Refurbished-16-inch-MacBook-Pro-Apple-M5-Max-chip-with-18%E2%80%91Core-CPU-and-40%E2%80%91Core-GPU-Silver) | direct |
| 2026-12-18 | [$4,249.00](https://www.apple.com/shop/product/fge94ll/a/Refurbished-16-inch-MacBook-Pro-Apple-M5-Max-chip-with-18%E2%80%91Core-CPU-and-40%E2%80%91Core-GPU-Silver) | direct |
| 2026-12-17 | [$4,249.00](https://www.apple.com/shop/product/fge94ll/a/Refurbished-16-inch-MacBook-Pro-Apple-M5-Max-chip-with-18%E2%80%91Core-CPU-and-40%E2%80%91Core-GPU-Silver) | direct |
| 2026-12-16 | [$4,249.00](https://www.apple.com/shop/product/fge94ll/a/Refurbished-16-inch-MacBook-Pro-Apple-M5-Max-chip-with-18%E2%80%91Core-CPU-and-40%E2%80%91Core-GPU-Silver) | direct |
| 2026-12-15 | [$4,249.00](https://www.apple.com/shop/product/fge94ll/a/Refurbished-16-inch-MacBook-Pro-Apple-M5-Max-chip-with-18%E2%80%91Core-CPU-and-40%E2%80%91Core-GPU-Silver) | direct |
| 2026-12-14 | [$4,249.00](https://www.apple.com/shop/product/fge94ll/a/Refurbished-16-inch-MacBook-Pro-Apple-M5-Max-chip-with-18%E2%80%91Core-CPU-and-40%E2%80%91Core-GPU-Silver) | direct |
| 2026-12-13 | [$4,249.00](https://www.apple.com/shop/product/fge94ll/a/Refurbished-16-inch-MacBook-Pro-Apple-M5-Max-chip-with-18%E2%80%91Core-CPU-and-40%E2%80%91Core-GPU-Silver) | direct |
| 2026-12-12 | [$4,249.00](https://www.apple.com/shop/product/fge94ll/a/Refurbished-16-inch-MacBook-Pro-Apple-M5-Max-chip-with-18%E2%80%91Core-CPU-and-40%E2%80%91Core-GPU-Silver) | direct |
| 2026-12-11 | [$4,249.00](https://www.apple.com/shop/product/fge94ll/a/Refurbished-16-inch-MacBook-Pro-Apple-M5-Max-chip-with-18%E2%80%91Core-CPU-and-40%E2%80%91Core-GPU-Silver) | direct |
| 2026-12-10 | [$4,249.00](https://www.apple.com/shop/product/fge94ll/a/Refurbished-16-inch-MacBook-Pro-Apple-M5-Max-chip-with-18%E2%80%91Core-CPU-and-40%E2%80%91Core-GPU-Silver) | direct |
| 2026-12-09 | [$4,249.00](https://www.apple.com/shop/product/fge94ll/a/Refurbished-16-inch-MacBook-Pro-Apple-M5-Max-chip-with-18%E2%80%91Core-CPU-and-40%E2%80%91Core-GPU-Silver) | direct |
| 2026-12-08 | [$4,249.00](https://www.apple.com/shop/product/fge94ll/a/Refurbished-16-inch-MacBook-Pro-Apple-M5-Max-chip-with-18%E2%80%91Core-CPU-and-40%E2%80%91Core-GPU-Silver) | direct |
| 2026-12-07 | [$4,249.00](https://www.apple.com/shop/product/fge94ll/a/Refurbished-16-inch-MacBook-Pro-Apple-M5-Max-chip-with-18%E2%80%91Core-CPU-and-40%E2%80%91Core-GPU-Silver) | direct |
| 2026-12-06 | [$4,249.00](https://www.apple.com/shop/product/fge94ll/a/Refurbished-16-inch-MacBook-Pro-Apple-M5-Max-chip-with-18%E2%80%91Core-CPU-and-40%E2%80%91Core-GPU-Silver) | direct |
| 2026-12-05 | [$4,249.00](https://www.apple.com/shop/product/fge94ll/a/Refurbished-16-inch-MacBook-Pro-Apple-M5-Max-chip-with-18%E2%80%91Core-CPU-and-40%E2%80%91Core-GPU-Silver) | direct |
| 2026-12-04 | [$4,249.00](https://www.apple.com/shop/product/fge94ll/a/Refurbished-16-inch-MacBook-Pro-Apple-M5-Max-chip-with-18%E2%80%91Core-CPU-and-40%E2%80%91Core-GPU-Silver) | direct |

##### MacBook Pro 16 M5 Max 64GB — Amazon (third-party seller) (new)
Low $5,299.00 · High $5,799.99 · 35 entries

| Date | Price | Basis |
|---|--:|---|
| 2027-01-02 | [$5,799.99](https://www.amazon.com/dp/B0HS24RGVZ) | direct |
| 2027-01-01 | [$5,799.99](https://www.amazon.com/dp/B0HS24RGVZ) | direct |
| 2026-12-31 | [$5,799.99](https://www.amazon.com/dp/B0HS24RGVZ) | direct |
| 2026-12-30 | [$5,799.99](https://www.amazon.com/dp/B0HS24RGVZ) | direct |
| 2026-12-29 | [$5,799.99](https://www.amazon.com/dp/B0HS24RGVZ) | direct |
| 2026-12-28 | [$5,799.99](https://www.amazon.com/dp/B0HS24RGVZ) | direct |
| 2026-12-27 | [$5,799.99](https://www.amazon.com/dp/B0HS24RGVZ) | direct |
| 2026-12-26 | [$5,799.99](https://www.amazon.com/dp/B0HS24RGVZ) | direct |
| 2026-12-25 | [$5,799.99](https://www.amazon.com/dp/B0HS24RGVZ) | direct |
| 2026-12-24 | [$5,499.00](https://www.amazon.com/dp/B0GV53HBZ5) | direct |
| 2026-12-23 | [$5,499.00](https://www.amazon.com/dp/B0GV53HBZ5) | direct |
| 2026-12-22 | [$5,799.99](https://www.amazon.com/dp/B0HS24RGVZ) | direct |
| 2026-12-21 | [$5,299.00](https://www.amazon.com/dp/B0GSX1K964) | direct |
| 2026-12-20 | [$5,299.00](https://www.amazon.com/dp/B0GSX1K964) | direct |
| 2026-12-19 | [$5,299.00](https://www.amazon.com/dp/B0GSX1K964) | direct |
| 2026-12-18 | [$5,299.00](https://www.amazon.com/dp/B0GSX1K964) | direct |
| 2026-12-17 | [$5,499.00](https://www.amazon.com/dp/B0GV53HBZ5) | direct |
| 2026-12-16 | [$5,799.99](https://www.amazon.com/dp/B0HS24RGVZ) | direct |
| 2026-12-15 | [$5,799.99](https://www.amazon.com/dp/B0HS24RGVZ) | direct |
| 2026-12-14 | [$5,799.99](https://www.amazon.com/dp/B0HS24RGVZ) | direct |
| 2026-12-13 | [$5,799.99](https://www.amazon.com/dp/B0HS24RGVZ) | direct |
| 2026-12-12 | [$5,499.00](https://www.amazon.com/dp/B0GV53HBZ5) | direct |
| 2026-12-11 | [$5,299.00](https://www.amazon.com/dp/B0GV1L6Z8Y) | direct |
| 2026-12-10 | [$5,799.99](https://www.amazon.com/dp/B0HS24RGVZ) | direct |
| 2026-12-09 | [$5,299.00](https://www.amazon.com/dp/B0GV1L6Z8Y) | direct |
| 2026-12-08 | [$5,299.00](https://www.amazon.com/dp/B0GV1L6Z8Y) | direct |
| 2026-12-05 | [$5,799.99](https://www.amazon.com/dp/B0HS24RGVZ) | direct |
| 2026-12-04 | [$5,799.99](https://www.amazon.com/dp/B0HS24RGVZ) | direct |
| 2026-12-03 | [$5,799.99](https://www.amazon.com/dp/B0HS24RGVZ) | direct |
| 2026-12-02 | [$5,799.99](https://www.amazon.com/dp/B0HS24RGVZ) | direct |

##### MacBook Pro 16 M5 Max 64GB — Apple (Certified Refurbished) (refurbished)
Low $4,589.00 · High $5,569.00 · 8 entries

| Date | Price | Basis |
|---|--:|---|
| 2026-12-17 | [$4,719.00](https://www.apple.com/shop/product/g1n24ll/a/Refurbished-16-inch-MacBook-Pro-Apple-M5-Max-chip-with-18%E2%80%91Core-CPU-and-40%E2%80%91Core-GPU-Nano-texture-display-Space-Black) | direct |
| 2026-12-16 | [$4,589.00](https://www.apple.com/shop/product/g1mybll/a/Refurbished-16-inch-MacBook-Pro-Apple-M5-Max-chip-with-18%E2%80%91Core-CPU-and-40%E2%80%91Core-GPU-Silver) | direct |
| 2026-12-09 | [$5,569.00](https://www.apple.com/shop/product/g1n25ll/a/Refurbished-16-inch-MacBook-Pro-Apple-M5-Max-chip-with-18%E2%80%91Core-CPU-and-40%E2%80%91Core-GPU-Nano-texture-display-Space-Black) | direct |
| 2026-12-03 | [$5,569.00](https://www.apple.com/shop/product/g1n25ll/a/Refurbished-16-inch-MacBook-Pro-Apple-M5-Max-chip-with-18%E2%80%91Core-CPU-and-40%E2%80%91Core-GPU-Nano-texture-display-Space-Black) | direct |
| 2026-11-26 | [$5,569.00](https://www.apple.com/shop/product/g1my5ll/a/Refurbished-16-inch-MacBook-Pro-Apple-M5-Max-chip-with-18%E2%80%91Core-CPU-and-40%E2%80%91Core-GPU-Nano-texture-display-Silver) | direct |
| 2026-11-25 | [$4,719.00](https://www.apple.com/shop/product/g1my4ll/a/Refurbished-16-inch-MacBook-Pro-Apple-M5-Max-chip-with-18%E2%80%91Core-CPU-and-40%E2%80%91Core-GPU-Nano-texture-display-Silver) | direct |
| 2026-11-21 | [$4,719.00](https://www.apple.com/shop/product/g1n24ll/a/Refurbished-16-inch-MacBook-Pro-Apple-M5-Max-chip-with-18%E2%80%91Core-CPU-and-40%E2%80%91Core-GPU-Nano-texture-display-Space-Black) | direct |
| 2026-11-19 | [$4,589.00](https://www.apple.com/shop/product/g1mybll/a/Refurbished-16-inch-MacBook-Pro-Apple-M5-Max-chip-with-18%E2%80%91Core-CPU-and-40%E2%80%91Core-GPU-Silver) | direct |

##### MacBook Pro 16 M5 Max 64GB — eBay (new)
Low $4,499.00 · High $4,759.50 · 46 entries

| Date | Price | Basis |
|---|--:|---|
| 2027-01-02 | [$4,759.50](https://www.ebay.com/itm/127952390214) | direct |
| 2027-01-01 | [$4,759.50](https://www.ebay.com/itm/127952390214) | direct |
| 2026-12-31 | [$4,699.99](https://www.ebay.com/itm/198898774595) | direct |
| 2026-12-30 | [$4,589.00](https://www.ebay.com/itm/128265128322) | direct |
| 2026-12-29 | [$4,589.00](https://www.ebay.com/itm/128265128322) | direct |
| 2026-12-28 | [$4,589.00](https://www.ebay.com/itm/128265128322) | direct |
| 2026-12-27 | [$4,589.00](https://www.ebay.com/itm/128265128322) | direct |
| 2026-12-26 | [$4,569.00](https://www.ebay.com/itm/128265128322) | direct |
| 2026-12-25 | [$4,569.00](https://www.ebay.com/itm/128265128322) | direct |
| 2026-12-24 | [$4,499.00](https://www.ebay.com/itm/128265128322) | direct |
| 2026-12-23 | [$4,499.00](https://www.ebay.com/itm/128265128322) | direct |
| 2026-12-22 | [$4,529.00](https://www.ebay.com/itm/128262484893) | direct |
| 2026-12-21 | [$4,659.00](https://www.ebay.com/itm/128262484893) | direct |
| 2026-12-20 | [$4,659.00](https://www.ebay.com/itm/128260966048) | direct |
| 2026-12-19 | [$4,599.00](https://www.ebay.com/itm/128259245794) | direct |
| 2026-12-18 | [$4,759.50](https://www.ebay.com/itm/127952390214) | direct |
| 2026-12-17 | [$4,659.00](https://www.ebay.com/itm/128256176634) | direct |
| 2026-12-16 | [$4,759.50](https://www.ebay.com/itm/127952390214) | direct |
| 2026-12-15 | [$4,759.50](https://www.ebay.com/itm/127952390214) | direct |
| 2026-12-14 | [$4,759.50](https://www.ebay.com/itm/127952390214) | direct |
| 2026-12-13 | [$4,759.50](https://www.ebay.com/itm/127952390214) | direct |
| 2026-12-12 | [$4,759.50](https://www.ebay.com/itm/127952390214) | direct |
| 2026-12-11 | [$4,759.50](https://www.ebay.com/itm/127952390214) | direct |
| 2026-12-10 | [$4,759.50](https://www.ebay.com/itm/127952390214) | direct |
| 2026-12-09 | [$4,759.50](https://www.ebay.com/itm/127952390214) | direct |
| 2026-12-08 | [$4,749.99](https://www.ebay.com/itm/307316154529) | direct |
| 2026-12-07 | [$4,699.99](https://www.ebay.com/itm/307316154529) | direct |
| 2026-12-06 | [$4,699.99](https://www.ebay.com/itm/307316154529) | direct |
| 2026-12-05 | [$4,699.99](https://www.ebay.com/itm/307316154529) | direct |
| 2026-12-04 | [$4,699.99](https://www.ebay.com/itm/307316154529) | direct |

##### MacBook Pro 16 M5 Max 64GB — eBay (refurbished)
Low $3,999.00 · High $4,499.10 · 20 entries

| Date | Price | Basis |
|---|--:|---|
| 2026-12-12 | [$4,499.00](https://www.ebay.com/itm/336919749162) | direct |
| 2026-12-11 | [$4,499.00](https://www.ebay.com/itm/336919749162) | direct |
| 2026-12-10 | [$4,499.00](https://www.ebay.com/itm/336919749162) | direct |
| 2026-12-09 | [$4,499.00](https://www.ebay.com/itm/336919749162) | direct |
| 2026-12-08 | [$3,999.00](https://www.ebay.com/itm/336919749185) | direct |
| 2026-12-07 | [$3,999.00](https://www.ebay.com/itm/336919749185) | direct |
| 2026-12-06 | [$3,999.00](https://www.ebay.com/itm/336919749185) | direct |
| 2026-12-05 | [$3,999.00](https://www.ebay.com/itm/336919749185) | direct |
| 2026-12-04 | [$3,999.00](https://www.ebay.com/itm/336919749185) | direct |
| 2026-12-03 | [$3,999.00](https://www.ebay.com/itm/336919749185) | direct |
| 2026-12-02 | [$3,999.00](https://www.ebay.com/itm/336919749185) | direct |
| 2026-12-01 | [$3,999.00](https://www.ebay.com/itm/336919749185) | direct |
| 2026-11-30 | [$4,499.10](https://www.ebay.com/itm/336919749185) | direct |
| 2026-11-29 | [$4,499.10](https://www.ebay.com/itm/336919749185) | direct |
| 2026-11-28 | [$4,499.10](https://www.ebay.com/itm/336919749185) | direct |
| 2026-11-24 | [$4,199.95](https://www.ebay.com/itm/147371684774) | direct |
| 2026-11-23 | [$4,249.95](https://www.ebay.com/itm/147371684774) | direct |
| 2026-11-22 | [$4,299.95](https://www.ebay.com/itm/147371684774) | direct |
| 2026-11-21 | [$4,299.95](https://www.ebay.com/itm/147371684774) | direct |
| 2026-11-20 | [$4,399.95](https://www.ebay.com/itm/147371684774) | direct |

##### MacBook Pro 16 M5 Max 64GB — eBay (used)
Low $3,799.99 · High $5,999.00 · 26 entries

| Date | Price | Basis |
|---|--:|---|
| 2027-01-02 | [$4,999.00](https://www.ebay.com/itm/206805252549) | direct |
| 2027-01-01 | [$4,400.00](https://www.ebay.com/itm/138044248805) | direct |
| 2026-12-31 | [$4,400.00](https://www.ebay.com/itm/138042213617) | direct |
| 2026-12-30 | [$5,999.00](https://www.ebay.com/itm/267827013555) | direct |
| 2026-12-29 | [$5,999.00](https://www.ebay.com/itm/267827013555) | direct |
| 2026-12-28 | [$5,999.00](https://www.ebay.com/itm/267827013555) | direct |
| 2026-12-27 | [$5,999.00](https://www.ebay.com/itm/267827013555) | direct |
| 2026-12-26 | [$5,999.00](https://www.ebay.com/itm/267827013555) | direct |
| 2026-12-25 | [$5,999.00](https://www.ebay.com/itm/267827013555) | direct |
| 2026-12-24 | [$5,999.00](https://www.ebay.com/itm/267827013555) | direct |
| 2026-12-23 | [$5,999.00](https://www.ebay.com/itm/267827013555) | direct |
| 2026-12-22 | [$5,999.00](https://www.ebay.com/itm/267827013555) | direct |
| 2026-12-21 | [$3,799.99](https://www.ebay.com/itm/206778164154) | direct |
| 2026-12-20 | [$3,799.99](https://www.ebay.com/itm/206778164154) | direct |
| 2026-12-19 | [$3,799.99](https://www.ebay.com/itm/206778164154) | direct |
| 2026-12-18 | [$4,499.99](https://www.ebay.com/itm/237218226855) | direct |
| 2026-12-17 | [$4,499.99](https://www.ebay.com/itm/237218226855) | direct |
| 2026-12-16 | [$4,499.99](https://www.ebay.com/itm/237218226855) | direct |
| 2026-12-15 | [$4,499.99](https://www.ebay.com/itm/237218226855) | direct |
| 2026-12-14 | [$4,499.99](https://www.ebay.com/itm/237218226855) | direct |
| 2026-12-13 | [$4,499.99](https://www.ebay.com/itm/237218226855) | direct |
| 2026-11-27 | [$4,699.00](https://www.ebay.com/itm/880031864692) | direct |
| 2026-11-26 | [$4,699.00](https://www.ebay.com/itm/880031864692) | direct |
| 2026-11-25 | [$4,699.00](https://www.ebay.com/itm/880031864692) | direct |
| 2026-11-19 | [$3,999.00](https://www.ebay.com/itm/198803468812) | direct |
| 2026-11-18 | [$3,999.00](https://www.ebay.com/itm/198803468812) | direct |

##### MacBook Pro 16 M5 Pro 48GB — Amazon (new)
Low $3,559.99 · High $3,559.99 · 1 entry

| Date | Price | Basis |
|---|--:|---|
| 2026-12-09 | [$3,559.99](https://www.amazon.com/dp/B0GR11PFM2) | direct |

##### MacBook Pro 16 M5 Pro 48GB — Amazon (third-party seller) (new)
Low $4,099.00 · High $4,099.00 · 30 entries

| Date | Price | Basis |
|---|--:|---|
| 2027-01-02 | [$4,099.00](https://www.amazon.com/dp/B0GV5ZCZ44) | direct |
| 2027-01-01 | [$4,099.00](https://www.amazon.com/dp/B0GV5ZCZ44) | direct |
| 2026-12-31 | [$4,099.00](https://www.amazon.com/dp/B0GV5ZCZ44) | direct |
| 2026-12-30 | [$4,099.00](https://www.amazon.com/dp/B0GV5ZCZ44) | direct |
| 2026-12-29 | [$4,099.00](https://www.amazon.com/dp/B0GV5ZCZ44) | direct |
| 2026-12-28 | [$4,099.00](https://www.amazon.com/dp/B0GV5ZCZ44) | direct |
| 2026-12-27 | [$4,099.00](https://www.amazon.com/dp/B0GV5ZCZ44) | direct |
| 2026-12-26 | [$4,099.00](https://www.amazon.com/dp/B0GV5ZCZ44) | direct |
| 2026-12-25 | [$4,099.00](https://www.amazon.com/dp/B0GV5ZCZ44) | direct |
| 2026-12-24 | [$4,099.00](https://www.amazon.com/dp/B0GV5ZCZ44) | direct |
| 2026-12-23 | [$4,099.00](https://www.amazon.com/dp/B0GV5ZCZ44) | direct |
| 2026-12-22 | [$4,099.00](https://www.amazon.com/dp/B0GV5ZCZ44) | direct |
| 2026-12-21 | [$4,099.00](https://www.amazon.com/dp/B0GV5ZCZ44) | direct |
| 2026-12-20 | [$4,099.00](https://www.amazon.com/dp/B0GV5ZCZ44) | direct |
| 2026-12-19 | [$4,099.00](https://www.amazon.com/dp/B0GV5ZCZ44) | direct |
| 2026-12-18 | [$4,099.00](https://www.amazon.com/dp/B0GV5ZCZ44) | direct |
| 2026-12-17 | [$4,099.00](https://www.amazon.com/dp/B0GV5ZCZ44) | direct |
| 2026-12-16 | [$4,099.00](https://www.amazon.com/dp/B0GV5ZCZ44) | direct |
| 2026-12-15 | [$4,099.00](https://www.amazon.com/dp/B0GV5ZCZ44) | direct |
| 2026-12-14 | [$4,099.00](https://www.amazon.com/dp/B0GV5ZCZ44) | direct |
| 2026-12-12 | [$4,099.00](https://www.amazon.com/dp/B0GV5ZCZ44) | direct |
| 2026-12-11 | [$4,099.00](https://www.amazon.com/dp/B0GV5ZCZ44) | direct |
| 2026-11-30 | [$4,099.00](https://www.amazon.com/dp/B0GV5ZCZ44) | direct |
| 2026-11-29 | [$4,099.00](https://www.amazon.com/dp/B0GV5ZCZ44) | direct |
| 2026-11-28 | [$4,099.00](https://www.amazon.com/dp/B0GV5ZCZ44) | direct |
| 2026-11-26 | [$4,099.00](https://www.amazon.com/dp/B0GV5ZCZ44) | direct |
| 2026-11-25 | [$4,099.00](https://www.amazon.com/dp/B0GV5ZCZ44) | direct |
| 2026-11-24 | [$4,099.00](https://www.amazon.com/dp/B0GV5ZCZ44) | direct |
| 2026-11-22 | [$4,099.00](https://www.amazon.com/dp/B0GV5ZCZ44) | direct |
| 2026-11-20 | [$4,099.00](https://www.amazon.com/dp/B0GV5ZCZ44) | direct |

##### MacBook Pro 16 M5 Pro 48GB — Apple (Certified Refurbished) (refurbished)
Low $3,059.00 · High $3,479.00 · 17 entries

| Date | Price | Basis |
|---|--:|---|
| 2026-12-31 | [$3,479.00](https://www.apple.com/shop/product/g1n01ll/a/Refurbished-16-inch-MacBook-Pro-Apple-M5-Pro-chip-with-18%E2%80%91Core-CPU-and-20%E2%80%91Core-GPU-Space-Black) | direct |
| 2026-12-30 | [$3,059.00](https://www.apple.com/shop/product/fge64ll/a/Refurbished-16-inch-MacBook-Pro-Apple-M5-Pro-chip-with-18%E2%80%91Core-CPU-and-20%E2%80%91Core-GPU-Silver) | direct |
| 2026-12-19 | [$3,189.00](https://www.apple.com/shop/product/g1mw0ll/a/Refurbished-16-inch-MacBook-Pro-Apple-M5-Pro-chip-with-18%E2%80%91Core-CPU-and-20%E2%80%91Core-GPU-Nano-texture-display-Silver) | direct |
| 2026-12-18 | [$3,059.00](https://www.apple.com/shop/product/fge64ll/a/Refurbished-16-inch-MacBook-Pro-Apple-M5-Pro-chip-with-18%E2%80%91Core-CPU-and-20%E2%80%91Core-GPU-Silver) | direct |
| 2026-12-17 | [$3,059.00](https://www.apple.com/shop/product/fge64ll/a/Refurbished-16-inch-MacBook-Pro-Apple-M5-Pro-chip-with-18%E2%80%91Core-CPU-and-20%E2%80%91Core-GPU-Silver) | direct |
| 2026-12-16 | [$3,059.00](https://www.apple.com/shop/product/fge64ll/a/Refurbished-16-inch-MacBook-Pro-Apple-M5-Pro-chip-with-18%E2%80%91Core-CPU-and-20%E2%80%91Core-GPU-Silver) | direct |
| 2026-12-09 | [$3,059.00](https://www.apple.com/shop/product/fgec4ll/a/Refurbished-16-inch-MacBook-Pro-Apple-M5-Pro-chip-with-18%E2%80%91Core-CPU-and-20%E2%80%91Core-GPU-Space-Black) | direct |
| 2026-12-03 | [$3,059.00](https://www.apple.com/shop/product/fge64ll/a/Refurbished-16-inch-MacBook-Pro-Apple-M5-Pro-chip-with-18%E2%80%91Core-CPU-and-20%E2%80%91Core-GPU-Silver) | direct |
| 2026-11-26 | [$3,059.00](https://www.apple.com/shop/product/fgec4ll/a/Refurbished-16-inch-MacBook-Pro-Apple-M5-Pro-chip-with-18%E2%80%91Core-CPU-and-20%E2%80%91Core-GPU-Space-Black) | direct |
| 2026-11-25 | [$3,059.00](https://www.apple.com/shop/product/fge64ll/a/Refurbished-16-inch-MacBook-Pro-Apple-M5-Pro-chip-with-18%E2%80%91Core-CPU-and-20%E2%80%91Core-GPU-Silver) | direct |
| 2026-11-23 | [$3,189.00](https://www.apple.com/shop/product/g1n00ll/a/Refurbished-16-inch-MacBook-Pro-Apple-M5-Pro-chip-with-18%E2%80%91Core-CPU-and-20%E2%80%91Core-GPU-Nano-texture-display-Space-Black) | direct |
| 2026-11-22 | [$3,059.00](https://www.apple.com/shop/product/fgec4ll/a/Refurbished-16-inch-MacBook-Pro-Apple-M5-Pro-chip-with-18%E2%80%91Core-CPU-and-20%E2%80%91Core-GPU-Space-Black) | direct |
| 2026-11-21 | [$3,059.00](https://www.apple.com/shop/product/fgec4ll/a/Refurbished-16-inch-MacBook-Pro-Apple-M5-Pro-chip-with-18%E2%80%91Core-CPU-and-20%E2%80%91Core-GPU-Space-Black) | direct |
| 2026-11-20 | [$3,059.00](https://www.apple.com/shop/product/fge64ll/a/Refurbished-16-inch-MacBook-Pro-Apple-M5-Pro-chip-with-18%E2%80%91Core-CPU-and-20%E2%80%91Core-GPU-Silver) | direct |
| 2026-11-19 | [$3,059.00](https://www.apple.com/shop/product/fge64ll/a/Refurbished-16-inch-MacBook-Pro-Apple-M5-Pro-chip-with-18%E2%80%91Core-CPU-and-20%E2%80%91Core-GPU-Silver) | direct |
| 2026-11-18 | [$3,059.00](https://www.apple.com/shop/product/fgec4ll/a/Refurbished-16-inch-MacBook-Pro-Apple-M5-Pro-chip-with-18%E2%80%91Core-CPU-and-20%E2%80%91Core-GPU-Space-Black) | direct |
| 2026-11-17 | [$3,059.00](https://www.apple.com/shop/product/fgec4ll/a/Refurbished-16-inch-MacBook-Pro-Apple-M5-Pro-chip-with-18%E2%80%91Core-CPU-and-20%E2%80%91Core-GPU-Space-Black) | direct |

##### MacBook Pro 16 M5 Pro 64GB — Amazon (third-party seller) (new)
Low $3,999.00 · High $4,599.00 · 40 entries

| Date | Price | Basis |
|---|--:|---|
| 2027-01-02 | [$4,599.00](https://www.amazon.com/dp/B0H7Z68CLL) | direct |
| 2027-01-01 | [$4,599.00](https://www.amazon.com/dp/B0H7Z68CLL) | direct |
| 2026-12-31 | [$4,599.00](https://www.amazon.com/dp/B0H7Z68CLL) | direct |
| 2026-12-30 | [$4,599.00](https://www.amazon.com/dp/B0H7Z68CLL) | direct |
| 2026-12-29 | [$4,599.00](https://www.amazon.com/dp/B0H7Z68CLL) | direct |
| 2026-12-28 | [$4,599.00](https://www.amazon.com/dp/B0H7Z68CLL) | direct |
| 2026-12-27 | [$4,599.00](https://www.amazon.com/dp/B0H7Z68CLL) | direct |
| 2026-12-26 | [$4,599.00](https://www.amazon.com/dp/B0H7Z68CLL) | direct |
| 2026-12-25 | [$4,599.00](https://www.amazon.com/dp/B0H7Z68CLL) | direct |
| 2026-12-24 | [$4,599.00](https://www.amazon.com/dp/B0H7Z68CLL) | direct |
| 2026-12-23 | [$4,599.00](https://www.amazon.com/dp/B0H7Z68CLL) | direct |
| 2026-12-22 | [$4,599.00](https://www.amazon.com/dp/B0H7Z68CLL) | direct |
| 2026-12-21 | [$4,599.00](https://www.amazon.com/dp/B0H7Z68CLL) | direct |
| 2026-12-20 | [$3,999.00](https://www.amazon.com/dp/B0GYZWRQMH) | direct |
| 2026-12-19 | [$3,999.00](https://www.amazon.com/dp/B0GYZWRQMH) | direct |
| 2026-12-18 | [$4,599.00](https://www.amazon.com/dp/B0H7Z68CLL) | direct |
| 2026-12-17 | [$4,599.00](https://www.amazon.com/dp/B0H7Z68CLL) | direct |
| 2026-12-16 | [$3,999.00](https://www.amazon.com/dp/B0GYZWRQMH) | direct |
| 2026-12-15 | [$4,599.00](https://www.amazon.com/dp/B0H7Z68CLL) | direct |
| 2026-12-14 | [$4,599.00](https://www.amazon.com/dp/B0H7Z68CLL) | direct |
| 2026-12-13 | [$4,599.00](https://www.amazon.com/dp/B0H7Z68CLL) | direct |
| 2026-12-12 | [$4,599.00](https://www.amazon.com/dp/B0H7Z68CLL) | direct |
| 2026-12-11 | [$4,599.00](https://www.amazon.com/dp/B0H7Z68CLL) | direct |
| 2026-12-03 | [$4,599.00](https://www.amazon.com/dp/B0H7Z68CLL) | direct |
| 2026-12-02 | [$4,599.00](https://www.amazon.com/dp/B0H7Z68CLL) | direct |
| 2026-12-01 | [$4,599.00](https://www.amazon.com/dp/B0H7Z68CLL) | direct |
| 2026-11-30 | [$4,599.00](https://www.amazon.com/dp/B0H7Z68CLL) | direct |
| 2026-11-29 | [$4,599.00](https://www.amazon.com/dp/B0H7Z68CLL) | direct |
| 2026-11-28 | [$4,599.00](https://www.amazon.com/dp/B0H7Z68CLL) | direct |
| 2026-11-27 | [$4,599.00](https://www.amazon.com/dp/B0H7Z68CLL) | direct |

##### MacBook Pro 16 M5 Pro 64GB — Apple (Certified Refurbished) (refurbished)
Low $3,529.00 · High $3,949.00 · 5 entries

| Date | Price | Basis |
|---|--:|---|
| 2026-12-30 | [$3,529.00](https://www.apple.com/shop/product/g1n07ll/a/Refurbished-16-inch-MacBook-Pro-Apple-M5-Pro-chip-with-18%E2%80%91Core-CPU-and-20%E2%80%91Core-GPU-Nano-texture-display-Space-Black) | direct |
| 2026-12-17 | [$3,949.00](https://www.apple.com/shop/product/g1n08ll/a/Refurbished-16-inch-MacBook-Pro-Apple-M5-Pro-chip-with-18%E2%80%91Core-CPU-and-20%E2%80%91Core-GPU-Nano-texture-display-Space-Black) | direct |
| 2026-12-16 | [$3,819.00](https://www.apple.com/shop/product/g1mw3ll/a/Refurbished-16-inch-MacBook-Pro-Apple-M5-Pro-chip-with-18%E2%80%91Core-CPU-and-20%E2%80%91Core-GPU-Silver) | direct |
| 2026-11-25 | [$3,949.00](https://www.apple.com/shop/product/g1mw8ll/a/Refurbished-16-inch-MacBook-Pro-Apple-M5-Pro-chip-with-18%E2%80%91Core-CPU-and-20%E2%80%91Core-GPU-Nano-texture-display-Silver) | direct |
| 2026-11-19 | [$3,529.00](https://www.apple.com/shop/product/g1n07ll/a/Refurbished-16-inch-MacBook-Pro-Apple-M5-Pro-chip-with-18%E2%80%91Core-CPU-and-20%E2%80%91Core-GPU-Nano-texture-display-Space-Black) | direct |

</details>

🔥 = DEAL: a price at least 10% below the previous logged price for the same item, store and condition, or strictly below every earlier price for that item and condition once prices.csv has at least 7 days of history. Change is against the previous logged price for the same item, store and condition.

<sub>Generated from [`prices.csv`](prices.csv) by [`scripts/build_readme.py`](scripts/build_readme.py). Daily notes are in [`claude.md`](claude.md).</sub>
<!-- PRICES:END -->
