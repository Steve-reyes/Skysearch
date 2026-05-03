# Kayak Search

URL: `https://www.kayak.com/flights`

## Form fields

- **Origin**: "From" textbox — type city/airport code, select from dropdown
- **Destination**: "To" textbox — same process
- **Departure**: Click departure date, use datepicker. Click left/right arrows to change month
- **Return**: Click return date, select from datepicker
- **Search**: Click "Search" (blue button)

## Selector notes

- Kayak uses React. Standard clicks work on most elements.
- Datepicker months: click `<` and `>` arrow buttons (not always standard button elements)
- If datepicker struggles, use the direct URL format:

`https://www.kayak.com/flights/ORIG-DEST/DEPARTURE/RETURN?sort=price_a`

Example: `https://www.kayak.com/flights/MAD-MNL/2026-06-10/2026-07-09?sort=price_a`

## Extracting results

- Results load progressively. Scroll to bottom.
- Each result card shows: price (largest number), airline logo, departure/arrival times, duration, stops
- Click "View fare" or the card to expand details (flight numbers, layover airports)
- Kayak shows price + "View Deal" which links to booking site

## Baggage

- Kayak may show baggage info in filters ("Baggage" checkbox in left sidebar)
- Use "Baggage included" filter if available (usually under "Price" filters)
- For specific baggage details, click the fare rules link

## Known issues
- Datepicker can be finicky — use direct URL when possible
- Prices include Kayak's "price guarantee" markup sometimes
- Shows multiple OTAs (Kiwi, Gotogate, etc) — may have hidden fees
