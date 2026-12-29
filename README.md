# Donor and recipient network map

**Open the live demo:** https://tommy200113.github.io/donor-recipient-map/

Nothing to install or download. The link opens the full interactive map in any modern browser, on desktop or phone.

> **This is a demo with synthetic data.** It is a desensitized rebuild of an internal tool, prepared for display as part of my data visualization portfolio. The real donor and recipient data belongs to the organization and stays confidential, so none of it appears here. Every organization, location, date and shipment in this repository is made up.

## What the original tool was

I built the original during a summer 2025 internship at Delivering Good, a nonprofit that moves donated new product from companies to community organizations. Staff needed a quick way to see the donor and recipient network: who sits near whom, who has been served recently, and what each partner's history looks like. Before the tool, answering those questions meant scanning CRM exports by hand.

The original let staff:

- see every corporate donor and recipient nonprofit on one map, clustered so the whole country stays readable;
- filter by partner type, state and how recently a recipient last received product;
- open the history and records of any donor or recipient straight from the map, so the map worked as a front end to the partner database rather than a picture of dots;
- pick a recipient and see the closest donors at once.

### How the original data was prepared

- CRM records of donors and recipients were geocoded in Python, using US Census gazetteer data first and Google geocoding for the rest.
- Results were cached so each address was looked up once.
- The front end was built with Leaflet and marker clustering.

## What is in this demo

The demo rebuilds that front end on a made-up copy of the network: 80 donors, 600 recipients and about 8,000 shipment records.

- **Map:** donors are red squares and recipients are blue dots. Nearby points group into rings that show the total count in the middle and the share of donors (red) and recipients (blue) around the edge, so counts are never hidden under other points.
- **Records:** click any point to open its record: profile, key figures, 24 months of activity, its partners and its full shipment history. Partners are links, so you can move from a recipient to a donor to the next recipient, with a Back button. Each record's history downloads as CSV.
- **Connections:** lines between a donor and a recipient get thicker the more often that donor has shipped there. Clicking a point shows only its own links. The Connections panel can also show the strongest links across the whole network, with a minimum shipment count you can set.
- **Nearest donors:** for any recipient, the five closest donors by straight-line (great-circle) distance, drawn as dashed lines, with existing partners marked.
- **Quick actions:** right-click a point (or press and hold on a phone) to open its record, show its links, zoom to its network, find nearest donors or copy its record ID.
- **Filters and summary:** recipients and donors, state, recipient type, donor sector, recipient status (active, lapsing, inactive) or a custom date range. The summary shows counts, shipments and units for the last 12 months, and recipients by state. The filtered list downloads as CSV.
- Light and dark mode follow your system setting.

### Data model behind the map

```
Donors ──1:many──> Shipments <──many:1── Recipients
record ID, sector,   date, donor,           record ID, type,
location, partner    recipient, category,   location, capacity,
since, program       units, est. value      people served
```

## How the data was desensitized

The goal was to keep the shape of the network (where partners cluster, how many there are, how often they ship) while making sure nothing in the demo can be traced back to a real partner.

1. **No real records were copied.** The demo data was generated from scratch. No CRM rows, names, contacts, addresses, emails, phone numbers or tax IDs are included.
2. **Names are placeholders.** Recipients are named "Sample …" and donors "Example …", with a number. Only the general category (for example, Family Shelter or Apparel) is kept.
3. **Locations are approximate.** Each point is placed near a real metro area with a random offset, so the map looks like a national network without pointing at any real building.
4. **IDs are new.** Record IDs such as `REC-10001` and `DON-2101` are made up and do not match any CRM ID.
5. **Activity is simulated.** Shipment dates, frequencies, product categories and units are generated. Donors closer to a recipient are more likely to ship there, the way real logistics work, but no real shipment is reproduced. Dates end on July 31, 2025, when the original tool was in use.
6. **Values are estimates.** Retail value is units times a flat per-category figure, not real donation values.

## Files

| File | What it is |
| --- | --- |
| `index.html` | The page, styles and app logic |
| `data.json` | Synthetic donors, recipients and shipments |
| `basemap.json` | State and country outlines (US Census us-atlas, Natural Earth world-atlas) |
| `leaflet.js`, `leaflet.css` | Leaflet 1.9.4 (BSD 2-Clause) |
| `leaflet.markercluster.js`, `MarkerCluster.css` | Leaflet.markercluster (MIT) |

## Run it locally (optional)

The live link above is all you need. To run a copy on your own machine:

```bash
python3 -m http.server 8000
# then open http://localhost:8000
```
