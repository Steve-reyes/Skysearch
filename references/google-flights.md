# Google Flights Search

URL: `https://www.google.com/travel/flights`

## Form fields

- **Origin**: Text input, type airport/city, press Enter or click suggestion
- **Destination**: Text input next to origin
- **Departure**: Click date field, select from calendar popup
- **Return**: Click return date field, select from calendar
- **Passengers**: Click dropdown, usually defaults to 1 Economy
- **Search**: Click "Search" button or press Enter

## Selector notes

- Google Flights renders in a shadow DOM. Snapshots may show limited structure.
- Use `evaluate()` to get raw text when snapshot fails.
- Datepicker is standard Google Material — click day numbers directly.
- Results are lazy-loaded as you scroll.

## Extracting results

Scroll to bottom. Look for:

- Flight cards with price (most prominent number)
- Each card shows: departure time → arrival time, airline name, duration, price, stops
- Click a card to expand and get flight numbers, layover airports, aircraft type

## Known issues

- Price may be in USD or local currency — note and convert to EUR
- Baggage info is NOT shown on Google Flights — must check airline site
- Trips with bags included are marked with a "bags included" badge on some cards
- Search URL can be constructed directly: `https://www.google.com/travel/flights?q=Flights+to+DEST+from+ORIG+on+DATE+return+RETURN`
