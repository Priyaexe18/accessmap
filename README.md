# AccessMap: AI-based Accessibility Platform for Public Places

Know before you go: is this place wheelchair accessible?

**Live demo:** https://priyaexe18.github.io/accessmap/

## Problem
Wheelchair users and persons with disabilities rarely find reliable accessibility information for public buildings before visiting them.

## Solution
AccessMap collects accessibility data through AI photo analysis and citizen reports, then turns it into ratings, a map and a dashboard.

## Features
- **Photo-based ramp and staircase identification:** a vision AI model checks an entrance photo for ramp, stairs, handrail and slope, and suggests a ramp rating.
- **Accessibility rating (0 to 5):** based on five criteria: ramp, entrance width, lift, accessible toilet, accessible parking.
- **Accessible places map:** pins coloured by rating, with text labels (not colour only).
- **Citizen reports:** every open report lowers the place's rating (0.3 each, max 1.5). Users can also add a new place through the "Other (new place)" option.
- **Location-wise dashboard:** area-wise average rating, open reports and places needing attention.
- **Accessibility-first design:** Hindi/English toggle, large-text mode, dark mode, keyboard and screen reader support, Atkinson Hyperlegible font.
- **Installable app (PWA):** can be installed on phone or laptop from the browser and opened like an app.

## Tech stack
HTML, CSS, JavaScript, SVG map, PWA (manifest and service worker), vision AI (Claude).

## How the rating works
Each criterion is scored 0 (not available), 1 (partial) or 2 (good). The total is scaled to 5, then reduced by open citizen reports.

## Note
- The demo uses sample places and sample data.
- New places added through "Other" start with all criteria as "Partial" until rated.
- AI photo analysis runs only inside the Claude environment. On this hosted site, the AI check falls back to a manual rating option.
- Data is stored in the browser only (localStorage).

## Future scope
- Live map tiles with real GPS locations
- Shared database so all users see the same reports
- Fine-tuned custom computer vision model for ramp and stairs detection
- Offline-first mode and native mobile app

## Run locally
Download `index.html` and open it in any browser. No installation needed.
