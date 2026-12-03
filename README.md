# Bills cards for Home Assistant (Romania)

Dashboard cards for five bill integrations, built with [custom:button-card](https://github.com/custom-cards/button-card):

| Integration | Repository |
|---|---|
| RETIM (waste) | [mbaciu/ha-retim](https://github.com/mbaciu/ha-retim) |
| Aqua Dumbrăvița (water) | [mbaciu/ha-aqua-dumbravita](https://github.com/mbaciu/ha-aqua-dumbravita) |
| PPC Energy (electricity) | [mbaciu/ha-ppc-energy](https://github.com/mbaciu/ha-ppc-energy) |
| Orange Romania (mobile) | [mbaciu/ha-orange-ro](https://github.com/mbaciu/ha-orange-ro) |
| Digi Romania (internet & TV) | [mbaciu/ha-digi-ro](https://github.com/mbaciu/ha-digi-ro) |

Any subset works: a provider you don't have shows as "not connected" (or leave its card out).

## Cards
- **`bills_agenda`** – this month as an agenda: today's date on top, then payments due (orange, first),
  the water-meter reading window, expected invoices. The whole card is the most urgent action
  (**Plătește …** / **Trimite index**).
- **`bills_utility`** (`variables.provider`: `ppc` | `aqua` | `retim` | `orange` | `digi`) – one card per
  utility: latest invoice and status, three key figures (this year vs the same months last year, paid
  this year, average / meter / data left), a chart with a value on every bar (kWh, m³ or lei per
  invoice) and a footer (meter-reading button, next invoice, **Plătește** when due). Tap = pay when
  due, else the latest invoice PDF; double-tap = history.
- `bills_usage`, `bills_year`, `bills_row` – a standalone usage chart, a "year so far" summary and a
  compact provider row.

The waste card also shows the next black-bin / recycling collection when `sensor.waste` and
`sensor.recycle` exist ([Waste Collection Schedule](https://github.com/mampfes/hacs_waste_collection_schedule),
optional, with `input_select.garbage_waste_status` / `garbage_recycle_status` for "out ✓").

## Install
1. Install **button-card** (Settings → Marketplace, search "button-card"; HACS → Frontend before 2026.12).
   These templates themselves are pasted into a dashboard: the Marketplace installs integrations,
   JavaScript cards, themes and Jinja templates, not button-card YAML.
2. Dashboard → ⋮ → Edit dashboard → ⋮ → **Raw configuration editor**: add the contents of
   [`button_card_templates.yaml`](button_card_templates.yaml) under `button_card_templates:`.
3. Add a view from [`bills-view.yaml`](bills-view.yaml) (+ Add view → ⋮ → Edit in YAML), or single cards:
   ```yaml
   type: custom:button-card
   template: bills_utility
   variables:
     provider: digi
   ```

Entities are found by entity-id suffix (e.g. `…_payment_due`, `…_latest_invoice`), so ids with area
prefixes (`sensor.bills_orange_romania_…`) work. Colours use optional `--house-*` theme variables and
fall back to your theme's own colours, in light and dark mode.

## License
MIT
