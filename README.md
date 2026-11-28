# RepairLink API integration and MCP server: connect RepairLink to ChatGPT, Claude and any AI agent

**RepairLink API integration and MCP server by Cotlet.dev: yes, Claude, ChatGPT and other AI agents can work in your RepairLink account.** RepairLink has no official MCP server and no ChatGPT or Claude app; it has no public API, and integrations are managed partnerships (checked 26 Nov 2026). Cotlet.dev connects your own signed-in RepairLink account to any AI agent, so you ask in plain words and the AI helps you get OEM quotes from dealers, chase unconfirmed orders and list obsolete parts.

## What you can ask

> For these vehicles and jobs, get the OEM part number, price and stock from my dealers in RepairLink and put it in one list.

> Which of my sent RepairLink orders are not confirmed by the dealer yet or were cancelled? Draft a message to each dealer.

> Upload this parts list from the estimate to RepairLink and send it to my preferred dealer. Show me the order before I send it.

> For the parts on this repair order, compare the RepairLink OEM price with the aftermarket price in my other suppliers and tell me where OEM is close.

> Which parts on my open RepairLink lists show an obsolete alert or say contact dealer? List them with the dealer phone.

## What independent repair and body shop owners, service advisors and parts buyers ask their AI to do in RepairLink

From independent repair and body shop owners, service advisors and parts buyers' posts on Reddit, forums, review sites and the RepairLink help center (checked 26 Nov 2026).

| Job | Ask your AI | Make it repeat |
|---|---|---|
| OEM quotes for tomorrow's jobs | "For these vehicles and jobs, get the OEM part number, price and stock from my dealers in RepairLink and put it in one list." | When you ask |
| Sent orders the dealer has not confirmed | "Which of my sent RepairLink orders are not confirmed by the dealer yet or were cancelled? Draft a message to each dealer." | Daily |
| Parts list to dealers in one go | "Upload this parts list from the estimate to RepairLink and send it to my preferred dealer. Show me the order before I send it." | When you ask |
| OEM against aftermarket price | "For the parts on this repair order, compare the RepairLink OEM price with the aftermarket price in my other suppliers and tell me where OEM is close." | When you ask |
| Obsolete and contact-dealer parts | "Which parts on my open RepairLink lists show an obsolete alert or say contact dealer? List them with the dealer phone." | Daily |
| Payments and transaction history | "List this month's RepairLink payment transactions and surcharges, and the repair order for each." | Monthly |
| Order history to a sheet | "Put all RepairLink orders from the last 3 months in a sheet with dealer, part number, price and status." | Your own endpoint, called from a sheet or n8n |

Your AI asks you before it sends, books, replies or changes anything. Payments stay in your hands.

## RepairLink API

RepairLink has no public API or developer portal; integrations with shop management systems are managed partnerships (checked 26 Nov 2026). With Cotlet.dev you build your own RepairLink API: show your AI agent a job once in your signed-in RepairLink account, save it as an endpoint and call it from n8n, Make, Zapier or your own code. How it works: https://cotlet.dev/integrations/api/repairlink

Endpoints you can build in a few minutes (none of them exists until you build it):

- `unconfirmed-orders`: Sent orders without dealer confirmation or cancelled
- `order-history`: Orders for a date range with dealer, part number, price and status
- `oem-quote`: OEM part number, price and stock for a VIN and a part list
- `payment-history`: Payment transactions and surcharges for a month with the repair order

Call one with your Cotlet API key: `POST https://cotlet.dev/api/v1/custom/unconfirmed-orders`. One call runs up to 90 seconds, writes wait for your OK, payments are blocked.

## Connect in 2 minutes

Get your API key at https://cotlet.dev/app and export it as `COTLET_API_KEY`.

### Claude Code

```bash
claude mcp add --transport http cotlet https://cotlet.dev/mcp/v1 --header "Authorization: Bearer $COTLET_API_KEY"
```

### ChatGPT

Settings → Apps → add connector URL `https://cotlet.dev/mcp/v1`, then sign in with Cotlet.dev. No API key needed.

### Cursor

Copy `.cursor/mcp.json` from this repo into your project:

```json
{
  "mcpServers": {
    "cotlet": {
      "url": "https://cotlet.dev/mcp/v1",
      "headers": {
        "Authorization": "Bearer ${COTLET_API_KEY}"
      }
    }
  }
}
```

## Run it locally (stdio)

This repo is a real MCP server. It speaks MCP over stdio, lists its RepairLink tools without any key, and forwards every tool call to the hosted Cotlet.dev server. The hosted URL above stays the recommended way. Use this when your client only starts local servers.

```json
{"mcpServers":{"repairlink":{"command":"uvx","args":["repairlink-mcp"],"env":{"COTLET_API_KEY":"your-key"}}}}
```

Or with Docker:

```bash
docker build -t repairlink-mcp .
docker run -i --rm -e COTLET_API_KEY repairlink-mcp
```

Tools: `repairlink_guide`, `repairlink_status`, `repairlink_open`, `repairlink_read`, `repairlink_click`, `repairlink_type`, `repairlink_close`. Without `COTLET_API_KEY` a tool call answers: "Set COTLET_API_KEY. Get a key at https://cotlet.dev/app".

## Command line

Python 3.10+, nothing else to install. From PyPI:

```bash
pip install repairlink-mcp        # or run it once: uvx repairlink-mcp connect
repairlink-mcp connect
```

Or straight from this repo:

```bash
export COTLET_API_KEY="your-key"
python3 repairlink_agent.py connect   # ready config for Claude Code, Cursor, ChatGPT
python3 repairlink_agent.py status    # is RepairLink ready in your Cotlet.dev account
python3 repairlink_agent.py guide     # RepairLink screens and sign-in link
python3 repairlink_agent.py read      # open RepairLink, read the page, close the browser
python3 repairlink_agent.py tools     # list Cotlet.dev tools
python3 repairlink_agent.py serve     # start the stdio MCP server (same as no argument)
```

## What you can ask your AI to do in RepairLink

These are real jobs RepairLink users asked about. Cotlet lets ChatGPT, Claude or any MCP client do them in your own signed-in RepairLink account.

### Quotes and parts lists

#### Can ChatGPT or Claude get OEM part numbers, prices and stock from my dealers in RepairLink for tomorrow's jobs?

Yes. RepairLink shows OEM part numbers, dealer prices and stock on its Parts List. With Cotlet, ChatGPT or Claude looks up each part for your vehicles and jobs in your signed-in RepairLink Shop account and gives you one list. Nothing is sent to a dealer until you say yes.

Ask your agent: "For these vehicles and jobs, get the OEM part number, price and stock from my dealers in RepairLink and put it in one list."

As an API endpoint: Yes. Do the lookup once with your agent in Cotlet and save it as an endpoint that takes a VIN and a part list. Call it from n8n, Make, Zapier or a script, for example when an advisor posts a VIN in Slack.

#### Can AI upload a parts list from an estimate to RepairLink and send it to my preferred dealer in one go?

Yes. RepairLink Shop lets you upload a parts list and submit an order. With Cotlet, your agent uploads the list from your estimate in your signed-in account, picks your preferred dealer and builds the order. It shows you the order first. Nothing is sent until you say yes.

Ask your agent: "Upload this parts list from the estimate to RepairLink and send it to my preferred dealer. Show me the order before I send it."

As an API endpoint: Yes. Save the order preparation as an endpoint in Cotlet that takes a parts list, and call it from n8n, Make or a script. The order still waits for your OK.

#### Can AI compare the RepairLink OEM price with aftermarket prices from my other suppliers for a repair order?

Partly. RepairLink only shows OEM prices from dealers. With Cotlet, your agent reads the OEM price for each part on the repair order, then looks up the same part in your other suppliers' sites, signed in in the same Cloud Browser, and flags where OEM is close.

Ask your agent: "For the parts on this repair order, compare the RepairLink OEM price with the aftermarket price in my other suppliers and tell me where OEM is close."

#### Which parts on my open RepairLink lists show an obsolete alert or say contact dealer?

Yes. RepairLink marks obsolete parts with an alert on the Parts List. With Cotlet, ChatGPT or Claude goes through your open lists, collects every part with an obsolete alert or a contact-dealer note and gives you the dealer phone for each.

Ask your agent: "Which parts on my open RepairLink lists show an obsolete alert or say contact dealer? List them with the dealer phone."

As an API endpoint: Yes. Save the check as an endpoint in Cotlet and call it every morning from n8n, Make or Zapier to get the list by email.

### Sent orders and dealers

#### Which of my sent RepairLink orders has the dealer not confirmed or cancelled, and can AI chase them?

Yes. RepairLink lists your orders on the Sent Orders screen with the dealer's status. With Cotlet, ChatGPT or Claude reads that screen in your signed-in account, lists orders with no confirmation or with a cancel and drafts a message for each dealer. Nothing is sent until you say yes.

Ask your agent: "Which of my sent RepairLink orders are not confirmed by the dealer yet or were cancelled? Draft a message to each dealer."

As an API endpoint: Yes. Save the check as an endpoint in Cotlet and call it every morning from n8n, Make or Zapier to get the list of orders to chase by email.

### Payments and order history

#### Can AI list this month's RepairLink payment transactions and surcharges with the repair order for each?

Yes. RepairLink's Transaction History grid lists the charges to your payment method. With Cotlet, ChatGPT or Claude reads that grid in your signed-in account and gives you the month's payments and surcharges with the repair order for each. It only reads and never pays.

Ask your agent: "List this month's RepairLink payment transactions and surcharges, and the repair order for each."

As an API endpoint: Yes. Save the monthly list as an endpoint in Cotlet and call it on the first of each month from n8n, Make or a script to send it to your bookkeeper.

#### How do I get my RepairLink order history into a spreadsheet with dealer, part number, price and status?

Yes. RepairLink shows sent orders as a grid on screen and its help pages describe no export. With Cotlet, your agent reads the grid in your signed-in account for the dates you give and fills a Google Sheet or a CSV with dealer, part number, price and status.

Ask your agent: "Put all RepairLink orders from the last 3 months in a sheet with dealer, part number, price and status."

As an API endpoint: Yes. Save the read as an endpoint in Cotlet that takes a date range, and call it monthly from n8n, Make or Zapier to add the rows to Google Sheets.

## Questions from RepairLink users

**Does RepairLink have an API?**

RepairLink has no public API or developer portal; integrations with shop management systems are managed partnerships (checked 26 Nov 2026). With Cotlet.dev you build your own RepairLink API on your signed-in account and call it from n8n, Make or your own code: https://cotlet.dev/integrations/api/repairlink

**How do I connect RepairLink to ChatGPT?**

Add Cotlet.dev as an app in ChatGPT (Settings → Apps, connector URL `https://cotlet.dev/mcp/v1`), sign in to RepairLink once in your Cotlet.dev Cloud Browser, and ask ChatGPT in plain words. No code and no RepairLink API key.

**Is there a way to use Claude with RepairLink?**

Yes. In Claude Code run the one-line `claude mcp add` command above; in the Claude app add `https://cotlet.dev/mcp/v1` as a custom connector. Claude then works in your own RepairLink account.

**Is there a RepairLink MCP server?**

RepairLink has no official MCP server for your account. Cotlet.dev is a hosted MCP server that works in your own RepairLink account for you, with Claude, ChatGPT, Cursor, Codex, n8n, Make and Zapier.

**Can AI chase RepairLink orders that dealers have not confirmed?**

Yes. It reads the Sent Orders screen, lists orders without a dealer response or with a cancel, and drafts a message for each dealer after your OK.

**Does RepairLink have an API for shops?**

No public API or developer portal (checked 26 Nov 2026). Integrations are managed partnerships. AI works in your RepairLink Shop account in the browser instead.

## Find it on

- [RepairLink on Cotlet.dev](https://cotlet.dev/integrations/mcp/repairlink?utm_source=github&utm_medium=readme&utm_campaign=repairlink&utm_content=find)
- [PyPI package repairlink-mcp](https://pypi.org/project/repairlink-mcp/)
- [Odel](https://odel.app/modules/cotlet/repairlink)
- [mcpbeat](https://mcpbeat.com/mcp-servers/cotlet/repairlink/)

## Also works with

- [Mangomint MCP](https://github.com/cotlet-connect/mangomint-mcp)
- [Wanderlog MCP](https://github.com/cotlet-connect/wanderlog-mcp)
- [SmugMug MCP](https://github.com/cotlet-connect/smugmug-mcp)
- [Garmin Connect MCP](https://github.com/cotlet-connect/garmin-mcp)
- [Housecall Pro MCP](https://github.com/cotlet-connect/housecall-pro-mcp)
- [Medium MCP](https://github.com/cotlet-connect/medium-mcp)
- [Crexi MCP](https://github.com/cotlet-connect/crexi-mcp)
- [DistroKid MCP](https://github.com/cotlet-connect/distrokid-mcp)
- [LinkedIn MCP](https://github.com/cotlet-connect/linkedin-mcp)
- [EstimateOne MCP](https://github.com/cotlet-connect/estimateone-mcp)
- [Google Search Console MCP](https://github.com/cotlet-connect/google-search-console-mcp)
- [Lichess MCP](https://github.com/cotlet-connect/lichess-mcp)
- [Strava MCP](https://github.com/cotlet-connect/strava-mcp)
- [StreamElements MCP](https://github.com/cotlet-connect/streamelements-mcp)
- [Meetup MCP](https://github.com/cotlet-connect/meetup-mcp)
- [AccuRanker MCP](https://github.com/cotlet-connect/accuranker-mcp)
- [GetYourGuide MCP](https://github.com/cotlet-connect/getyourguide-mcp)
- [Idealista MCP](https://github.com/cotlet-connect/idealista-mcp)
- [Riverside MCP](https://github.com/cotlet-connect/riverside-mcp)
- [Udemy MCP](https://github.com/cotlet-connect/udemy-mcp)
- [Faire MCP](https://github.com/cotlet-connect/faire-mcp)
- [Teachable MCP](https://github.com/cotlet-connect/teachable-mcp)
- [Vagaro MCP](https://github.com/cotlet-connect/vagaro-mcp)
- [Buildertrend MCP](https://github.com/cotlet-connect/buildertrend-mcp)
- [Zoopla MCP](https://github.com/cotlet-connect/zoopla-mcp)
- [Dribbble MCP](https://github.com/cotlet-connect/dribbble-mcp)
- [Hostelworld MCP](https://github.com/cotlet-connect/hostelworld-mcp)
- [Mashvisor MCP](https://github.com/cotlet-connect/mashvisor-mcp)
- [Rent Manager MCP](https://github.com/cotlet-connect/rent-manager-mcp)
- [ThriveCart MCP](https://github.com/cotlet-connect/thrivecart-mcp)
- [Fresha MCP](https://github.com/cotlet-connect/fresha-mcp)
- [Booksy MCP](https://github.com/cotlet-connect/booksy-mcp)
- [BookingKoala MCP](https://github.com/cotlet-connect/bookingkoala-mcp)
- [Milanote MCP](https://github.com/cotlet-connect/milanote-mcp)
- [Partiful MCP](https://github.com/cotlet-connect/partiful-mcp)
- [Contractor Foreman MCP](https://github.com/cotlet-connect/contractor-foreman-mcp)
- [Pixieset MCP](https://github.com/cotlet-connect/pixieset-mcp)
- [GlossGenius MCP](https://github.com/cotlet-connect/glossgenius-mcp)
- [ZenMaid MCP](https://github.com/cotlet-connect/zenmaid-mcp)
- [AroFlo MCP](https://github.com/cotlet-connect/aroflo-mcp)
- [Simpro MCP](https://github.com/cotlet-connect/simpro-mcp)
- [Workiz MCP](https://github.com/cotlet-connect/workiz-mcp)
- [Kickserv MCP](https://github.com/cotlet-connect/kickserv-mcp)
- [Service Autopilot MCP](https://github.com/cotlet-connect/service-autopilot-mcp)
- [Mindbody MCP](https://github.com/cotlet-connect/mindbody-mcp)
- [DaySmart MCP](https://github.com/cotlet-connect/daysmart-mcp)
- [Acuity Scheduling MCP](https://github.com/cotlet-connect/acuity-scheduling-mcp)
- [Jane App MCP](https://github.com/cotlet-connect/jane-app-mcp)
- [FieldEdge MCP](https://github.com/cotlet-connect/fieldedge-mcp)
- [Phorest MCP](https://github.com/cotlet-connect/phorest-mcp)
- [DINGG MCP](https://github.com/cotlet-connect/dingg-mcp)
- [Invoice Simple MCP](https://github.com/cotlet-connect/invoice-simple-mcp)
- [PhotoShelter MCP](https://github.com/cotlet-connect/photoshelter-mcp)
- [RazorSync MCP](https://github.com/cotlet-connect/razorsync-mcp)
- [ShootProof MCP](https://github.com/cotlet-connect/shootproof-mcp)
- [Invoice2go MCP](https://github.com/cotlet-connect/invoice2go-mcp)
- [Appointy MCP](https://github.com/cotlet-connect/appointy-mcp)
- [Contractor+ MCP](https://github.com/cotlet-connect/contractor-plus-mcp)
- [Petpooja MCP](https://github.com/cotlet-connect/petpooja-mcp)
- [Teachers Pay Teachers MCP](https://github.com/cotlet-connect/teachers-pay-teachers-mcp)
- [Bloom MCP](https://github.com/cotlet-connect/bloom-mcp)
- [hipages MCP](https://github.com/cotlet-connect/hipages-mcp)
- [ServiceSeeking MCP](https://github.com/cotlet-connect/serviceseeking-mcp)
- [MyJobQuote MCP](https://github.com/cotlet-connect/myjobquote-mcp)
- [MyBuilder MCP](https://github.com/cotlet-connect/mybuilder-mcp)
- [Yelp for Business MCP](https://github.com/cotlet-connect/yelp-for-business-mcp)
- [Rosie MCP](https://github.com/cotlet-connect/rosie-mcp)
- [Roofr MCP](https://github.com/cotlet-connect/roofr-mcp)
- [FieldPulse MCP](https://github.com/cotlet-connect/fieldpulse-mcp)
- [YourTradebase MCP](https://github.com/cotlet-connect/yourtradebase-mcp)
- [JobNimbus MCP](https://github.com/cotlet-connect/jobnimbus-mcp)
- [Ascora MCP](https://github.com/cotlet-connect/ascora-mcp)
- [eLocal MCP](https://github.com/cotlet-connect/elocal-mcp)
- [Alto MCP](https://github.com/cotlet-connect/alto-mcp)
- [Rightmove Plus MCP](https://github.com/cotlet-connect/rightmove-plus-mcp)
- [TurboTenant MCP](https://github.com/cotlet-connect/turbotenant-mcp)
- [Innago MCP](https://github.com/cotlet-connect/innago-mcp)
- [Property Finder MCP](https://github.com/cotlet-connect/property-finder-mcp)
- [LoopNet MCP](https://github.com/cotlet-connect/loopnet-mcp)
- [Dotloop MCP](https://github.com/cotlet-connect/dotloop-mcp)
- [SkySlope MCP](https://github.com/cotlet-connect/skyslope-mcp)
- [ShowingTime MCP](https://github.com/cotlet-connect/showingtime-mcp)
- [connectMLS MCP](https://github.com/cotlet-connect/connectmls-mcp)
- [WebPT MCP](https://github.com/cotlet-connect/webpt-mcp)
- [Tebra MCP](https://github.com/cotlet-connect/tebra-mcp)
- [ChiroTouch MCP](https://github.com/cotlet-connect/chirotouch-mcp)
- [ChiroFusion MCP](https://github.com/cotlet-connect/chirofusion-mcp)
- [Semble MCP](https://github.com/cotlet-connect/semble-mcp)
- [Nookal MCP](https://github.com/cotlet-connect/nookal-mcp)
- [Cliniko MCP](https://github.com/cotlet-connect/cliniko-mcp)
- [Gentu MCP](https://github.com/cotlet-connect/gentu-mcp)
- [splose MCP](https://github.com/cotlet-connect/splose-mcp)
- [Physitrack MCP](https://github.com/cotlet-connect/physitrack-mcp)
- [ALLDATA MCP](https://github.com/cotlet-connect/alldata-mcp)
- [Mitchell 1 ProDemand MCP](https://github.com/cotlet-connect/mitchell1-mcp)
- [Identifix MCP](https://github.com/cotlet-connect/identifix-mcp)
- [Worldpac speedDIAL MCP](https://github.com/cotlet-connect/worldpac-mcp)
- [PartsTech MCP](https://github.com/cotlet-connect/partstech-mcp)
- [Fullbay MCP](https://github.com/cotlet-connect/fullbay-mcp)
- [Shopmonkey MCP](https://github.com/cotlet-connect/shopmonkey-mcp)
- [All apps connected through Cotlet.dev](https://github.com/cotlet-connect)

---

More: https://cotlet.dev/integrations/mcp/repairlink?utm_source=github&utm_medium=readme&utm_campaign=repairlink

Start free: https://cotlet.dev/signup?app=repairlink&utm_source=github&utm_medium=readme&utm_campaign=repairlink
