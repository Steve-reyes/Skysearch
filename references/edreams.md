# eDreams Search

URL: `https://www.edreams.es/` (Spanish site, EUR prices by default)

## Form fields

- **Origin**: "Origen" textbox — type city, select from dropdown
- **Destination**: "Destino" textbox — type city, select from dropdown
- **One way / Round trip**: Toggle — set to "Ida y vuelta" (Round trip)
- **Departure**: Click "Ida" date field, select from calendar
- **Return**: Click "Vuelta" date field, select from calendar
- **Passengers**: Click passenger count, adjust adults
- **Search**: Blue "Buscar" button

## Datepicker

- eDreams uses a custom calendar widget
- Month navigation: click `<` or `>` arrows (usually visible as arrow icons)
- Past dates are greyed out / disabled
- Works well with standard browser clicks

## Extracting results

- Results page shows list of flights sorted by price
- Each card shows: price (EUR), airline logo, departure/arrival times, duration, stops
- Scroll down to load more results
- Click "Ver detalle" or the card to expand: flight numbers, layover times, aircraft

## Baggage info

- eDreams shows baggage details when you expand a fare
- Look for "Equipaje" (Baggage) section
- May show "Solo equipaje de mano" (hand luggage only) vs "Con equipaje facturado" (with checked baggage)
- OCU member — generally reliable for EU consumers

## Known issues

- Some seats have dynamic pricing (changes as you browse)
- Extra fees at checkout for payment method, seat selection
- Direct URL works for quick search: `https://www.edreams.es/vuelos/ORIG-DEST/FECHA_IDA/FECHA_VUELTA/`
