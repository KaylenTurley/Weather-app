# Jobsite Weather Planner — Draft Specification

## Overview

Fieldcast helps construction teams compare a seven-day local forecast with common outdoor work activities, select a jobsite on a map, and plan a lower-risk concrete pour window. It is a planning aid, not a safety determination.

## Inputs

- Jobsite coordinates, chosen by map click, draggable marker, device location, or manual latitude/longitude.
- User-selected local work start and end times. Overnight windows are not supported.
- Weather data from Open-Meteo: current conditions, hourly wind/gusts, temperature, precipitation and precipitation probability, and seven daily forecasts.
- Default location is Denver, Colorado.

## Calculations and rating assumptions

Weather units are °C, km/h, and mm. Open-Meteo's automatically detected timezone is used for work-hour filtering and display.

- **Crane planning:** No-Go for sustained wind above 50 km/h, gusts above 60 km/h, or forecast thunderstorms during the work window; Caution above 35 km/h wind or 45 km/h gusts; otherwise Good.
- **Roofing planning:** No-Go above 40 km/h wind, more than 5 mm work-window precipitation, or forecast thunder, freezing precipitation, or snow; Caution above 25 km/h wind, more than 0.5 mm precipitation, or at least 50% precipitation probability; otherwise Good.
- **Concrete planning:** No-Go for thunderstorms, more than 5 mm precipitation, a work-window high above 35°C, or low below 0°C; Caution for more than 0.5 mm precipitation, at least 40% precipitation probability, high above 30°C, or low below 5°C; otherwise Good.
- Ratings aggregate hourly conditions in the selected window: maximum sustained wind/gust and probability, summed precipitation, and minimum/maximum temperature. Missing readings produce a conservative Caution with an explanation.
- **Three-day pour window:** Score every consecutive three-day window as 0 per Good concrete day, 2 per Caution day, and 5 per No-Go day. Display the lowest-score window; ties prefer the earliest.
- **Seven-day risk score:** Average precipitation, wind, and temperature exposure components, then add a severe-weather contribution for snow, freezing rain, or thunderstorms. Clamp the displayed score to 0–100; lower is less exposure. This is a relative planning indicator, not a probability.

Thresholds are general educational planning assumptions, not engineering limits. Follow local regulations, manufacturer instructions, project specifications, and the site's safety plan.

## Outputs

- Current conditions and a seven-day forecast at the selected jobsite.
- Hourly forecast for today, with the selected work period highlighted.
- Good/Caution/No-Go ratings and concise reasons for crane, roofing, and concrete work.
- Best available consecutive three-day concrete window.
- Seven-day project weather exposure score and component bars.
- Visible errors when forecast retrieval fails or coordinates are invalid.

## Look and feel

Responsive, dark field-operations dashboard with high-contrast ratings, concise forecast cards, a Leaflet/ OpenStreetMap location picker, and mobile-friendly stacked panels.

## Build Stages

### Stage 1 — Responsive mockup

- **Build:** Dashboard shell, labeled weather, forecast, activity, and location sections; responsive layout.
- **Test before continuing:** Confirm every section is labeled and the layout remains readable on a phone-sized viewport.

### Stage 2 — Jobsite map selection

- **Build:** Leaflet map with a draggable marker, map-click selection, device location, and manual coordinate entry.
- **Test before continuing:** Confirm the map and marker load, clicking or dragging updates coordinates, and a new location refreshes the forecast.

### Stage 3 — Weather retrieval

- **Build:** Open-Meteo current, hourly, and seven-day forecast retrieval with visible loading and error states.
- **Test before continuing:** Confirm the request succeeds, seven daily cards and hourly conditions display, and failed requests show an error.

### Stage 4 — Weather-based activity ratings

- **Build:** Crane, roofing, and concrete Good/Caution/No-Go ratings with concise reasons and threshold-based colors.
- **Test before continuing:** Check each activity against the spec thresholds, including boundary values and missing forecast readings.

### Stage 5 — Final interface

- **Build:** Responsive polish, forecast explanations, hourly work-window highlighting, project risk score, and pour-window presentation.
- **Test before continuing:** Check mobile layout, rating reasons, coordinate and work-hour controls, forecast errors, and browser console.

## Validation

1. Select a location and confirm coordinates, marker, and forecast all update.
2. Compare displayed forecast values with Open-Meteo for the same coordinates and timezone.
3. For the selected work window, manually check hourly wind/gust maxima, precipitation sum, probability maximum, temperature low/high, and weather codes; apply the thresholds above to verify each activity status.
4. Check all three-day windows by summing the concrete daily scores and confirm the lowest score is displayed.
5. Test invalid coordinates, unavailable network, denied location permission, a zero-hour work window, and mobile layout.

### Validation results

- **Checked:** 2026-12-07, shortly after 20:45 America/Denver
- **Location:** 39.7392, -104.9903 (Denver); Open-Meteo timezone `America/Denver`
- **Work window:** 07:00–17:00 local, hourly points 07:00 through 16:00
- **Manually checked:** hourly temperature, precipitation, precipitation probability, sustained wind, gusts, and weather codes from the Open-Meteo hourly response.
- **Observed for the work window:** temperature low −8.3°C and high 5.9°C; precipitation 0.0 mm total; maximum precipitation probability 0%; sustained wind maximum 8.6 km/h; gust maximum 16.2 km/h; codes 0 (clear), 1 (mainly clear), and 2 (partly cloudy).
- **Hand calculation:** crane: 8.6 ≤ 35 km/h wind, 16.2 ≤ 45 km/h gust, no thunder → **Good**. Roofing: 8.6 ≤ 25 km/h, 0.0 ≤ 0.5 mm, 0% < 50%, no ice/snow/thunder → **Good**. Concrete: low −8.3°C < 0°C → **No-Go**.
- **Result:** app ratings matched the manual calculations. The current conditions, seven daily cards, hourly values, and map loaded in the browser. The hourly precipitation probability also matched the API after matching current time to its hour.
- **Pour planner:** the best consecutive three-day window is ranked from each day's concrete status during the chosen work hours; the displayed window values now use that same work-hour range.

This is a point-in-time comparison with a forecast, not proof of actual field conditions. Recheck live conditions and site safety requirements before work.

## Out of scope

- Replacing a qualified safety professional's decision, official warnings, site-specific rules, or equipment manuals.
- User accounts, saved projects, notifications, crew scheduling, and guaranteed forecast availability.
- Forecasting beyond the provider's available horizon or guaranteeing concrete curing outcomes.

## Features

- Map and manual/device jobsite selection.
- Custom work hours.
- Crane, roofing, and concrete planning ratings.
- Best Three-Day Pour Window.
- Seven-day Project Weather Risk Score.
