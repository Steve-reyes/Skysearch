# Airline Direct Sites

General browser-based search on major airline websites. All work with the browser tool.

## Qatar Airways

URL: `https://www.qatarairways.com/`

- **Search form**: Origin/Destination typeahead, calendar datepicker
- **Fare types**: Economy Class, Business, First
- **Baggage**: Economy CLASSIC = 25kg (some routes 30kg), CONVENIENCE = 30-40kg
- **Search**: Click "Search flights" (or equivalent)
- Results show price in EUR or USD. Each option has "Fare rules" link showing baggage allowance
- **Direct URL**: `https://booking.qatarairways.com/nsp/select-flights?searchType=R&origin=MAD&destination=MNL&departingDate=2026-06-10&returningDate=2026-07-09&cabinClass=economy&adults=1`

## Emirates

URL: `https://www.emirates.com/`

- **Search form**: Origin/Destination dropdowns (type to search), calendar for dates
- **Calendar**: Click date, then click "Search" or "Book"
- **Results**: Shows price per person in EUR. Click "Select" to see flight details
- **Baggage**: Standard 30kg Economy, some fare classes include 35-40kg
- **Special**: A380 routes have better economy cabin
- Check fare rules on the selection page for exact baggage allowance

## Saudia

URL: `https://www.saudia.com/`

- **Search form**: Simple origin/destination/date inputs
- **Baggage**: 2×23kg (46kg) standard on Economy to Asia — excellent for budget
- **Results**: Shows price in SAR or USD. Click "Select" for details
- **Good for**: MAD→JED→MNL/CEB/CRK with short layover

## Air China

URL: `https://www.airchina.com/`

- **Search form**: Origin/Destination/date inputs
- **Baggage**: 2×23kg (46kg) standard Economy
- **Route**: MAD→PEK→MNL (long layover in Beijing usually)
- Prices in CNY or EUR on Spanish version
- Sometimes cheapest option on the MAD→Asia corridor

## China Eastern

URL: `https://www.ceair.com/`

- **Baggage**: 2×23kg standard on Economy long-haul
- **Route**: MAD→PVG→MNL
- Transit visa may be needed for PVG if >24h

## China Southern

URL: `https://www.csair.com/`

- **Baggage**: 2×23kg standard Economy
- **Route**: MAD→CAN→MNL (via Guangzhou)
- Competitive pricing on Asia routes

## Turkish Airlines

URL: `https://www.turkishairlines.com/`

- **Baggage**: 30kg standard Economy (sometimes 40kg on promotional fares)
- **Route**: MAD→IST→MNL (Istanbul hub, short layovers)
- Good service, meal included
- Star Alliance member

## Etihad

URL: `https://www.etihad.com/`

- **Baggage**: Economy Deal = 25kg, Economy Classic/Convenience = 30-40kg
- **Route**: MAD→AUH→MNL (Abu Dhabi hub)
- Competitive pricing, good for Philippines routes
- Currently operating MAD→AUH daily on 787

## General workflow for all airline sites

1. Navigate to URL
2. Fill origin/destination textboxes (type airport code or city)
3. Click departure date, use calendar to pick, click "Search" or "Book"
4. Wait for results to load (may take 5-15s for GDS query)
5. Snapshot results — look for price, flight numbers, times
6. Scroll to see more fare options (Economy CLASSIC, CONVENIENCE, etc.)
7. For baggage info, look for "Fare rules" or "Baggage" link — click it if visible
8. Note any login/auth requirements for booking flow
