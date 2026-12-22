# GitHub repositories that could be useful to us

Explored 22 December 2026 for Terence's setup: Home Assistant, Hue, Shelly, UniFi, Reolink, Sonos/Music Assistant, Solis solar, Aqara presence sensors, Chelsea/football, offshore wind and health & safety, and document/checklist work.

Nothing here has been installed, connected or starred. Stars and update dates are as found on 22 December 2026 and will drift. Anything that would run code or connect to the house still needs checking and Terence's approval first, per the daily learning report rules.

## Start here: curated lists

These are maps rather than tools — the fastest way to find good projects without wading through search results.

- **frenck/awesome-home-assistant** (8,801 stars, updated 22 Dec 2026) — curated Home Assistant resources. https://github.com/frenck/awesome-home-assistant
- **EPMatt/awesome-ha-blueprints** (1,490 stars, updated 17 Dec 2026) — automation blueprints, useful for presence lighting and notifications. https://github.com/EPMatt/awesome-ha-blueprints
- **punkpeye/awesome-mcp-servers** (99,494 stars, updated 22 Dec 2026) — the big MCP server catalogue; feeds the daily learning report. https://github.com/punkpeye/awesome-mcp-servers
- **legovaer/best-of-hassio** (550 stars, updated 14 Dec 2026) — ranked gallery of Home Assistant projects, refreshed weekly. https://github.com/legovaer/best-of-hassio

## Home Assistant core building blocks

- **music-assistant/server** (3,498 stars, updated 22 Dec 2026) — the Music Assistant server already in the plan for the seven Sonos speakers and Spotify. https://github.com/music-assistant/server
- **Koenkk/zigbee2mqtt** (15,955 stars, updated 22 Dec 2026) plus **zigbee2mqtt/hassio-zigbee2mqtt** (2,057 stars) — the Zigbee route that also unlocks Aqara FP300 aiming. https://github.com/Koenkk/zigbee2mqtt
- **esphome/esphome** (12,338 stars, updated 22 Dec 2026) — for DIY sensors/displays later; not needed day one. https://github.com/esphome/esphome
- **piitaya/lovelace-mushroom** (5,345 stars, updated 22 Dec 2026) — dashboard cards that make Home Assistant look good on a phone. https://github.com/piitaya/lovelace-mushroom
- **mampfes/hacs_waste_collection_schedule** (2,388 stars, updated 22 Dec 2026) — bin-collection reminders in Home Assistant; needs an Irish provider source to be useful. https://github.com/mampfes/hacs_waste_collection_schedule
- **Sian-Lee-SA/Home-Assistant-Switch-Manager** (586 stars, updated 20 Dec 2026) — tidies wireless switch/button automations; relevant to the wall-switch design. https://github.com/Sian-Lee-SA/Home-Assistant-Switch-Manager

## Your exact kit

- **Pho3niX90/solis_modbus** (183 stars, updated 20 Dec 2026) — Home Assistant integration for Solis inverters via Modbus; the local route to solar data without the SolisCloud API ticket. Needs checking against the S6-EH1P5K-L-PLUS and datalogger. https://github.com/Pho3niX90/solis_modbus
- **davidrapan/ha-solarman** (570 stars, updated 20 Dec 2026) — Solarman stick-logger integration; only relevant if the datalogger path fits. https://github.com/davidrapan/ha-solarman
- **stevebuk1/pv_opt** (38 stars, updated 10 Nov 2026) — PV optimisation for Solis; interesting once a battery or flexible loads arrive. https://github.com/stevebuk1/pv_opt
- **reolink/reolink-cli** (132 stars, updated 20 Dec 2026) — official Reolink CLI with MCP server, LAN-only. This is the item paused after the execution-risk check on 20 Dec; still needs Terence's explicit go-ahead before any install. https://github.com/reolink/reolink-cli
- **blakeblackshear/frigate** (38,847 stars, updated 22 Dec 2026) plus **blakeblackshear/frigate-hass-integration** (1,346 stars) — local AI object detection for cameras; a later option alongside the Reolink NVR, needs suitable hardware. https://github.com/blakeblackshear/frigate
- **rvben/unifi-cli** (50 stars, updated 20 Dec 2026) — CLI for UniFi controllers: clients, devices, networks, events. Small project; check before trusting with the network. https://github.com/rvben/unifi-cli
- **StyraHem/ShellyForHASS** (632 stars, updated 20 Dec 2026) — Shelly platform for Home Assistant; note Home Assistant's built-in Shelly integration may cover the basics first. https://github.com/StyraHem/ShellyForHASS
- **arallsopp/hass-hue-icons** (403 stars, updated 15 Dec 2026) — Hue bulb/fixture icons for dashboards. https://github.com/arallsopp/hass-hue-icons
- **absent42/fp300** (5 stars, updated Mar 2026) — Zigbee2MQTT external converter for the Aqara FP300; tiny and ageing, so verify current FP300 support in Zigbee2MQTT itself before relying on it. https://github.com/absent42/fp300

## Letting Muse help with the house

- **homeassistant-ai/skills** (1,065 stars, updated 22 Dec 2026) — Home Assistant skills for agents; the best-practices skill from here is already installed and tested. https://github.com/homeassistant-ai/skills
- **tevonsb/homeassistant-mcp** (572 stars, updated 21 Dec 2026) — MCP server for Home Assistant. https://github.com/tevonsb/homeassistant-mcp
- **Coolver/home-assistant-vibecode-agent** (668 stars, updated 18 Dec 2026) — MCP agent for creating/debugging automations and dashboards in natural language. https://github.com/Coolver/home-assistant-vibecode-agent
- **voska/hass-mcp** (353 stars, updated 13 Nov 2026) — another Home Assistant MCP server; compare before choosing one. https://github.com/voska/hass-mcp

Any of these would give an AI agent a route into Home Assistant, so: read-only first, local network only, never exposed to the internet, and only with Terence's approval.

## Chelsea and sport

- **openfootball/football.json** (1,091 stars, updated 22 Dec 2026) — free public-domain football data including the Premier League, no API key. Good for fixtures/results without another account. https://github.com/openfootball/football.json
- **felipeall/transfermarkt-api** (477 stars, updated 22 Dec 2026) — Transfermarkt data API; check terms before regular use. https://github.com/felipeall/transfermarkt-api
- **dascr/dascr-board** (41 stars, updated Oct 2026) — darts scoreboard, if a home board ever appears. https://github.com/dascr/dascr-board

The football-data skill from machina-sports/sports-skills remains paused after its execution-risk check; openfootball is a simpler data source with no install.

## Work: documents, checklists, offshore wind

- **jaantollander/Markdown-Templates** (231 stars, updated 12 Dec 2026) — Markdown/Pandoc templates for technical documents; a model for turning work-templates documents into polished PDFs. https://github.com/jaantollander/Markdown-Templates
- **wikiti/pandoc-book-template** (473 stars, updated 15 Dec 2026) — Pandoc document/ebook template. https://github.com/wikiti/pandoc-book-template
- **CA683-Group99/Wind-Energy-Prediction** (13 stars, updated Sep 2026) — Irish wind generation forecasting from weather/demand data; small student-style project, interest rather than a tool. https://github.com/CA683-Group99/Wind-Energy-Prediction

Honest note: GitHub is thin on ready-made health-and-safety checklists worth trusting. The work-templates repo we just created is likely to be more valuable than anything public here — generic templates we write ourselves, versioned properly.

## Suggested order

1. Bookmark the four curated lists.
2. When Home Assistant hardware arrives: Music Assistant, Zigbee2MQTT decision, Mushroom dashboards.
3. Check solis_modbus against the inverter for local solar data in Home Assistant.
4. Pick one Home Assistant MCP server, read-only first, only after Home Assistant itself is stable and backed up.
5. Use openfootball for Chelsea fixtures data if a tracker is wanted.
