# Nitro V 16S Hardware Price Watch (`claude.md`)

## 1. Purpose & Schedule
A cloud routine runs daily at **9:00 AM Eastern** to track current US street prices across four hardware upgrade categories for an **Acer Nitro V 16S (ANV16S-71)** laptop setup, plus a fifth category of high-memory MacBooks as an alternative to upgrading.

**SSDs are no longer tracked.** The `ssd` category (4 TB NVMe drives) was retired after the 2026-11-29 run. Do not log SSD prices; the old `ssd` rows stay in `prices.csv` as history and are hidden from the README and dashboard.

**CSV-Only Output Rule:** Each run **must only write to `prices.csv`** (appending rows with their source date). Do **not** modify or append logs to `claude.md`, `README.md` (auto-regenerated from `prices.csv` by GitHub Actions), `scripts/build_readme.py`, `scripts/visualize_prices.py`, or any other file in the repository.

---

## 2. Tracked Categories & Target Specs

### (1) `ram` — Single 64 GB DDR5 SO-DIMM Module
* **Specs:** 1x64 GB (single module only), DDR5 SO-DIMM (262-pin laptop form factor), non-ECC, unbuffered, **5600 MT/s or faster**.
* **Known Part Numbers / Lines:** Crucial `CT64G56C46S5`, G.Skill Ripjaws `F5-5600S4645A64GX1-RS`, Kingston FURY Impact, Corsair Vengeance, TeamGroup Elite, Samsung/SK Hynix/Micron OEM 64 GB modules.
* **Source:** `scripts/track_ram.py --write` checks the Amazon product page of each module in its `MODULES` list (currently Crucial `CT64G56C46S5` and G.Skill `F5-5600S4645A64GX1-RS`) and logs in-stock prices as `direct`. Run it on every price check. Add any other qualifying single 64 GB module found during a run to `MODULES`, or log it by hand with `scripts/add_price.py`.
* **eBay Source:** `scripts/track_ebay.py --write` logs the cheapest qualifying **New** and the cheapest **Used/Refurbished** eBay listing (US, Buy It Now) of each module in its `RAM_MODULES` list, as `direct` rows with store `eBay`. It uses the eBay Browse API and needs `EBAY_CLIENT_ID` and `EBAY_CLIENT_SECRET` in the environment. Run it on every price check; if the keys are missing or eBay blocks the request, find eBay listings by web search and log them with `scripts/add_price.py`.
* **Exclusions:** 2x32 GB kits, desktop UDIMMs/CUDIMMs, ECC/registered modules, or speeds below DDR5-5600 (do not log to `prices.csv`).

### (2) `nvidia_gpu` — High-VRAM Desktop NVIDIA GPUs
* **Models:** GeForce RTX 5090 (32 GB), RTX 4090 (24 GB), RTX 3090 Ti (24 GB), RTX 3090 (24 GB).
* **Tracking Target:** Log the **cheapest New** listing and the **cheapest Used/Refurbished** listing for each model.
* **Sources:** `scripts/track_gpus.py --write` logs every GPU model in categories (2) and (3). It reads `videocardprices.com`, and falls back to `gpudeals.net` for the models that site lacks (RTX 4090, RTX 3090 Ti, RTX 3090, RX 7900 XT). `gpudeals.net` gives no board name or condition, so those rows use the bare model name as `item` (e.g., `RTX 4090`), with Amazon logged as `new` and eBay as `used`.

### (3) `amd_gpu` — High-End Desktop AMD Radeon GPUs
* **Models:** Radeon RX 9070 XT, RX 9070, RX 7900 XTX, RX 7900 XT, plus **any newer Radeon model positioned above the RX 9070 XT**.
* **Tracking Target:** Log the **cheapest New** listing and the **cheapest Used/Refurbished** listing for each model.

### (4) `egpu` — Thunderbolt / USB4 External GPU Solutions
* **Specs:** Thunderbolt 3/4/5 or USB4 enclosures and complete all-in-one external GPUs (e.g., Razer Core X V2, Sonnet Breakaway Box 850 T5 / 750ex, AOOSTAR AG02, GPD G1, ONEXGPU).
* **Details to Record (in `spec`):** Type (`Enclosure` vs. `Complete eGPU`), Connection (`TB3`, `TB4`, `TB5`, `USB4`), and PSU (`Built-in XW`, `Included`, or `No PSU / ATX required`).
* **Exclusions:** OCuLink-only docks or proprietary-connector-only docks without Thunderbolt/USB4 support.

### (5) `macbook` — High-Memory MacBooks
* **Specs:** MacBook Pro or MacBook Air with **48 GB, 64 GB, 96 GB or 128 GB** of unified memory (the `RAM_LEVELS` list in `scripts/track_macbooks.py`), any Apple-silicon chip and screen size.
* **Series Naming:** One `item` per model, screen size, chip and memory level, e.g. `MacBook Pro 16 M5 Max 64GB`. `spec` records the memory, storage and core counts of the unit that was priced (`64GB RAM, 2TB SSD, 18C CPU/40C GPU`). Storage is not part of `item`, so the cheapest unit's storage can change between runs.
* **Sources:** `scripts/track_macbooks.py --write` logs the cheapest unit of each series from **Apple Certified Refurbished** (store `Apple (Certified Refurbished)`, condition `refurbished`) and from **Amazon** (new, and Renewed logged as `refurbished`). `scripts/track_ebay.py --write` logs the cheapest New and cheapest Used/Refurbished eBay listing for the 64 GB and larger MacBook Pro configurations in its `MACBOOKS` list. Run both on every price check.
* **Apple New Price:** The Apple Store price of a new custom-memory order is not read by the script. Log it by hand with `scripts/add_price.py` (store `Apple`) when it is seen.
* **Exclusions:** Mac Studio, Mac mini and iMac; accessories, parts and bundles; locked or damaged units; listings whose title names more than one memory or storage size.

---

## 3. Qualifying Stores & Verification Rules

* **Approved Stores (US, USD):** Amazon, eBay, Newegg, Best Buy, Walmart, B&H Photo, Micro Center, and Apple (the Apple Store and Apple Certified Refurbished; `macbook` category only).
* **No Date Window:** Log every price found by a direct live store check or a price tracker/deal report (`PC Gamer`, `9to5Toys`, `videocardprices.com`, `camelcamelcamel`, `Keepa`, etc.), **whatever its age**. Record the date the source gives in `source_date`; if the source gives no date, use the run date (the day the price was seen).
* **Still Excluded:** Out-of-stock prices and multi-listing tracker averages (such as eBay lowest-three averages or median asks).
* **eBay Used/Refurbished:** eBay used and refurbished listings are allowed, including ones reported by a tracker. Seller feedback and return policy do not have to be verified.
* **Three-Strike Fetch Fallback:** If direct page fetches fail on **3 consecutive attempts** (e.g., HTTP 403/503, truncated output, or captcha on PCPartPicker, Newegg, Best Buy, Micro Center, Walmart), immediately switch to web search and aggregator snapshots for the remainder of the run. Mention blocked sites only in the run's final response/commit message, never in `claude.md`.

---

## 4. DEAL Flag Criteria

`scripts/build_readme.py` and `scripts/visualize_prices.py` automatically flag **`DEAL`** items from `prices.csv` when any of the following hold (mention triggered deals in the run response/commit summary if applicable):
1. **10% Price Drop:** Any tracked item (in any category) priced **at least 10% below** its most recent earlier price in `prices.csv` (matching `category`, `item`, `store`, and `condition`).
2. **All-Time Low (7+ Days History):** Once `prices.csv` contains at least 7 distinct dates of history, any tracked item priced **strictly below every earlier logged price** for that `category`, `item`, and `condition` (across any store).

---

## 5. `prices.csv` Schema & Write Rules

Maintain `prices.csv` using the unified 10-column header:

```csv
date,category,item,spec,store,condition,price_usd,basis,source_date,url
```

* `date`: Run date (`YYYY-MM-DD`).
* `category`: One of `ram`, `nvidia_gpu`, `amd_gpu`, `egpu`, `macbook` (`ssd` is retired; existing rows are history only).
* `item`: Normalized model name, kept consistent with existing `prices.csv` entries for series continuity (e.g., `Crucial CT64G56C46S5`, `RTX 5090 (ASUS TUF Gaming OC)`).
* `spec`: Module size/speed/CL for RAM (`1x64GB DDR5-5600 CL46`), VRAM/memory type for GPUs (`32GB GDDR7`, `24GB GDDR6X`), type/connection/PSU for eGPUs (`Enclosure, TB5, No PSU`), or memory/storage/cores for MacBooks (`64GB RAM, 2TB SSD, 18C CPU/40C GPU`).
* `store`: Store name (note third-party seller if applicable, e.g., `Amazon (third-party seller)`).
* `condition`: Lowercase `new`, `used`, or `refurbished` (lowercase required by `scripts/build_readme.py`).
* `price_usd`: Numeric price without `$` or commas (e.g., `1199.89`).
* `basis`: `direct` or `reported (<Source Name>)`.
* `source_date`: Date the price was observed or reported (`YYYY-MM-DD`); the run date when the source is undated.
* `url`: Direct listing URL or reporting article URL.

### Write Constraints
* **Allowed File:** Append new rows to `prices.csv` **only**.
* **No Other File Edits:** Never edit `claude.md`, `README.md`, or scripts during a scheduled price-check run.
* **No Placeholder Rows:** If no qualifying price is found for an item or category, omit it from `prices.csv` rather than writing `None found` or empty rows.
* **Run Reporting:** Put any brief summary, blocked-site notes, or notable deals in the run response / commit message rather than modifying repository markdown files.
