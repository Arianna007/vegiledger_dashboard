# VegiLedger — Smart Garden & Farm Analytics

VegiLedger is the analytics and alerting module inside AgDesk, a farm
management platform built as an industry-partnered capstone project at
QUT. It helps growers make planting, watering, and harvest decisions
using live weather data instead of guesswork.

## The problem

Small-scale growers lose crops to frost, heat stress, and missed harvest
windows they could have planned around — if the right weather signal
had reached them in time, in a form they'd actually check.

## What it does

- **Crop-aware weather alerts** — evaluates live forecast data against
  per-crop temperature and rainfall thresholds (not fixed defaults),
  so a frost warning for cold-hardy spinach doesn't fire the same as
  one for tomatoes.
- **Official warnings, not just forecasts** — pulls the Bureau of
  Meteorology's Queensland warnings feed directly, so users see
  authoritative alerts alongside the app's own predictive ones.
- **SMS escalation** — critical and warning-level alerts are pushed to
  growers' phones via Twilio; informational alerts stay in-app only.
- **Planting-to-harvest tracking** — garden beds, planting records,
  expected vs. actual harvest dates, failure-reason logging, and
  companion/antagonist plant relationships.
- **Dashboard** — Chart.js visualisations of growth tracking and farm
  performance, with a companion Tailwind/HTML design exploration
  (`vegiledger_dashboard`) used to prototype the UI direction.

## My contributions

- Weather alert engine (`weather_alert_service.py`): frost/heat/rain/wind
  threshold evaluation, crop-zone-aware via `PlantZoneRule`.
- BOM warnings integration: XML feed parsing + caching.
- Twilio SMS pipeline.
- Harvest-readiness and planting-failure data model + tracking UI.
- Analytics dashboard layout and navigation.

## Tech stack

Python · Django · PostgreSQL + PostGIS · JavaScript · Chart.js ·
Twilio API · Open-Meteo API · BOM (Australian Bureau of Meteorology) RSS

## Screenshots

_(add 2–3 screenshots of the dashboard, alert panel, and garden planner here)_

## Team

Built by an 8-person team as part of QUT's IFN735/736 industry project
unit, working with [industry partner name] on a real farm-management use case.

## Running it locally

See `README.md` in the Django project root for full PostGIS + environment
setup instructions.
