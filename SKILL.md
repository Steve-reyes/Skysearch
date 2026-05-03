---
name: skysearch
description: Multi-engine flight search via browser automation. Search any origin/destination on Google Flights, Kayak, eDreams, and airline direct sites (Qatar, Emirates, Saudia, Turkish, Etihad, China airlines). Use browser to fill search forms, extract flight data with price, airline, baggage, and duration. Trigger: "skysearch" or "search flights on" or "compare flights".
---

# Skysearch

Multi-site flight search using browser automation. Same budget/baggage filters as skybook, but runs across multiple booking sites simultaneously for comparison.

## Parameters

| Param | Default | Notes |
|---|---|---|
| Origin | User-specified | Any airport code or city |
| Destination | User-specified | Any airport code or city |
| Departure | User-specified | Any date |
| Return | Departure + duration | Any date |
| Budget | < €900 | Total price |
| Baggage | ≥40kg or 2×23kg | Filter after scraping |
| Passengers | 1, Economy | |

## Sites & Status

| Site | Status | Notes |
|---|---|---|
| [Google Flights](references/google-flights.md) | ✅ Works | Best for price calendar |
| [Kayak](references/kayak.md) | ✅ Works | Good for multi-airline compare |
| [eDreams](references/edreams.md) | ✅ Works | OCU/EU-based |
| [Qatar Airways](references/airline-sites.md) | ✅ Works | 40kg on some fares |
| [Emirates](references/airline-sites.md) | ✅ Works | A380 routes, 30kg standard |
| [Saudia](references/airline-sites.md) | ✅ Works | 2×23kg |
| [Air China](references/airline-sites.md) | ✅ Works | 2×23kg |
| [China Eastern](references/airline-sites.md) | ✅ Works | 2×23kg |
| [China Southern](references/airline-sites.md) | ✅ Works | 2×23kg |
| [Turkish Airlines](references/airline-sites.md) | ✅ Works | 30kg standard |
| [Etihad](references/airline-sites.md) | ✅ Works | Up to 40kg on some fares |
| Skyscanner | ❌ Blocked | PerimeterX captcha |
| affaqtravel.golibe.com | ✅ Works | Use skybook skill for this |

## Workflow

### 1. Parse user request
Extract: origin, destination, departure date, return date, budget (default €900), baggage (default 40kg).

### 2. Select sites
If user specifies a site (e.g. "search flights on kayak"), use that. Otherwise, run 2-3 sites in parallel for best comparison.

### 3. For each site, load the reference file and execute
Load the relevant reference for site-specific selectors and workflow.

### 4. Extract & normalize
Collect: price, airline(s), flight numbers, departure/arrival times, layovers, duration, baggage allowance.

### 5. Compare & output
Merge results from all sites. Remove duplicates (same flight numbers/price). Sort by price ascending. Output table.

## General browser search tips
- Datepickers: dispatch native MouseEvents when regular click fails
- Scroll: `window.scrollTo(0, document.body.scrollHeight)` to lazy-load
- Currency: most sites auto-detect EUR from Madrid origin
- Login walls: note them, provide flight details for direct booking
