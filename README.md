# Vouch: a WhatsApp personal shopper that gets the fit right the first time

**Vouch** is an AI shopping agent for women's occasion wear that works entirely over WhatsApp. She sends a text or a voice note in Hinglish ("Cousin ki engagement hai 14 ko, outdoor, 2500 tak"). Vouch predicts her size from buyers with a similar build, shortlists dresses that will reach her pincode before the occasion, takes payment, ships the order, and books a same-visit doorstep size exchange if the fit is off.

Built for **The Ken × Pine Labs Case-Build Competition (Round 3)**. The agent runs on Pine Labs' AgenticOrg platform. **This repo is everything behind it**: one MCP server exposing 15 tools across payments, logistics, catalogue, WhatsApp and voice.

### ▶ [Watch the 2½-minute demo](https://github.com/manasvimittal27/vouch-mock/blob/main/docs/vouch-demo.mp4)

[![Vouch demo: a WhatsApp chat on the left, live MCP tool calls landing on the right](docs/demo-thumbnail.jpg)](https://github.com/manasvimittal27/vouch-mock/blob/main/docs/vouch-demo.mp4)

*Real WhatsApp conversation (left) and every tool call landing on this server (right): her size sells out mid-chat, Vouch swaps to an in-stock alternative, takes payment, ships, and books a doorstep size exchange before the occasion.*

**Live server:** [vouch-mock-drab.vercel.app](https://vouch-mock-drab.vercel.app/) (health JSON) · **Tests:** 40 end-to-end checks, all passing

---

## Why it's interesting

- **Real channels, mocked rails.** WhatsApp messages (Vonage, Meta Cloud API or Twilio) and Gnani speech-to-text and text-to-speech are **real API calls**. Pine Labs payments and Delhivery shipping are faithful mocks that mirror the real endpoint names, fields and units (amounts in paise), so you could swap in the real APIs without changing the agent.
- **Explainable fit and ranking, not LLM guesswork.** Size prediction and product ranking are deterministic rules ([`lib/rank.js`](lib/rank.js)). Every verdict cites its rule ID, for example *"Z3: 14 of 18 buyers like you happy in L"*. The LLM explains the picks; it never invents them.
- **Built to fail safely.** The mocks break the way real APIs do: they time out, return malformed JSON, throw 500 errors, change prices mid-checkout and run out of stock. The agent is tested against every one of these failures. For example, if Delhivery is down, the tool returns `delivery_check_failed`, never a false "not deliverable".
- **Shaped by platform limits.** AgenticOrg allows one custom connector per agent, so every integration sits behind a single `/mcp` endpoint. Workflows don't fire on the tenant, so a small browser bridge relays inbound WhatsApp events to the agent (see [`bridge/`](bridge/agenticorg-bridge.js)).

## How it works

```mermaid
flowchart LR
    U["Customer on WhatsApp<br/>(text or voice note)"] -->|webhook| S
    subgraph S["vouch-mock (Vercel, this repo)"]
      M["/mcp: one MCP endpoint, 15 tools"]
      R["Fit + ranking rules<br/>lib/rank.js"]
      ST[("Upstash Redis<br/>state + logs")]
    end
    S <-->|MCP tool calls| A["Vouch agent<br/>(Pine Labs AgenticOrg)"]
    M --> G["Gnani STT/TTS<br/>REAL"]
    M --> W["WhatsApp send<br/>REAL"]
    M --> P["Pine Labs Plural<br/>mock"]
    M --> D["Delhivery B2C<br/>mock"]
```

**A typical conversation:**
1. A voice note arrives, Gnani transcribes it, and the agent builds her profile (height, weight, usual size, fit notes, pincode, budget, occasion date).
2. `pinelabs_catalog_search` returns ranked picks (best match, cheaper option, safest fit) with a predicted size and feedback from buyers with a similar build.
3. `delhivery_expected_tat` checks that each pick arrives before the occasion.
4. `pinelabs_create_order` → she pays on a hosted checkout page → `pinelabs_get_order_status` → `pinelabs_place_seller_order`.
5. `delhivery_create_shipment` and `delhivery_track` share a tracking link, and the agent checks in on day two.
6. If the size is wrong, `delhivery_doorstep_exchange` books a same-visit swap, but only if it lands before the occasion. Otherwise `pinelabs_initiate_refund` handles a return.

## The 15 tools

| Rail | Real or mock | Tools |
|---|---|---|
| **Pine Labs** (Plural) | Mock, mirrors AgenticOrg's own `pinelabs_plural` connector | `pinelabs_create_order`, `pinelabs_get_order_status`, `pinelabs_initiate_refund` |
| **Pine Labs**, extra capability: catalogue | Mock | `pinelabs_catalog_search`, `pinelabs_catalog_get_item`: multi-merchant catalogue with size-level stock, 30-day low price and fit feedback from similar-build buyers |
| **Pine Labs**, extra capability: seller order | Mock | `pinelabs_place_seller_order`: places the order with the seller only once payment is `PROCESSED`; idempotent |
| **Delhivery** (B2C API) | Mock, same endpoint names and fields | `delhivery_pin_codes_json`, `delhivery_expected_tat`, `delhivery_create_shipment`, `delhivery_track` |
| **Delhivery**, extra capability: doorstep exchange | Mock | `delhivery_doorstep_exchange`: same-visit size swap, booked only if it lands before the occasion |
| **Gnani** (Vachana) | **Real** (`api.vachana.ai`) | `gnani_speech_to_text`, `gnani_text_to_speech` |
| **WhatsApp** | **Real**: Vonage, Meta Cloud API or Twilio, picked from env vars | `whatsapp_inbox`, `whatsapp_send` |

All catalogue listings, sellers and reviews are **sample data** made up for the demo. The checkout page is clearly labelled as a mock, and no real money moves.

## Failure modes (the mocks break like real APIs)

| Trigger | Behaviour |
|---|---|
| Pincode `000001` | Hangs 12 s (longer than AgenticOrg's 10 s connector timeout) |
| Pincode `000002` | Truncated, malformed JSON |
| Pincode `000003` | HTTP 500 HTML page |
| Pincode `744301`, `799999`, `190025` | Not serviceable (empty `delivery_codes`) |
| Pincode `194101`, `793001`, `176215` | Out of delivery area (ODA): prepaid only, +2 days, no replacement |
| `/admin` → checkout: `price_jump` / `out_of_stock` | Live price +₹300 / her size sold out at checkout |
| `/admin` → payment: `timeout` | Order-status call hangs 12 s |
| Payment page → "Simulate UPI timeout" | Order goes `FAILED` with `PAYMENT_TIMEOUT` |
| `/admin` → delivery: `delayed` / `delivered` | Delivery date slips 3 days / marked delivered now |
| `/admin` → exchange: `no_stock` / `slow` | Exchange size unavailable / exchange can't land in time |
| `/admin` → demo clock +N days | Fast-forwards "today" for the day-two check-in and return-window steps |

Scenarios are switched out of band, and no response ever says which one is armed, so the agent has to handle them as it would in production.

## Tests

```bash
npm run dev     # http://localhost:8787
npm test        # 40 end-to-end checks
SLOW=1 npm test # also runs the 12 s timeout case
```

The suite covers the full purchase path plus edge cases: a price change refuses the stale amount, a seller order is refused before payment, retrying a failed payment succeeds, an unknown occasion still returns ranked results instead of a false "out of scope", a men's-wear request returns nothing, an exchange that's too late is refused with the earliest possible date, and inbound webhooks from all three WhatsApp providers are handled.

## Project structure

```
api/
  index.js      Single entry point (Vercel rewrites every path here): MCP over Streamable HTTP
                (stateless JSON-RPC at /mcp), REST mirrors, pages, webhooks
  mcp.js, health.js, pincodes.js, dc/   Early v0.1 Delhivery-only handlers, kept for reference
lib/
  tools.js      The 15 MCP tool definitions and dispatcher
  rank.js       Deterministic size prediction + ranking rules (Z, F, S, P rule IDs)
  catalog.js    Sample multi-merchant catalogue and similar-build buyer data
  pinelabs.js   Pine Labs Plural mock (orders, status, refunds, seller orders)
  delhivery.js  Delhivery mock (serviceability, TAT, shipments, tracking, exchange)
  gnani.js      Real Gnani Vachana STT/TTS adapter
  whatsapp.js   Real WhatsApp send/receive (Vonage, Meta, Twilio)
  store.js      Upstash Redis state with an in-memory fallback
  clock.js      IST clock with a demo fast-forward
bridge/         Browser relay that hands inbound WhatsApp events to the AgenticOrg agent
scripts/        Local dev server and the end-to-end test suite
docs/           Demo video and thumbnail
RUNBOOK.md      Step-by-step deployment and registration on AgenticOrg
```

## Pages

- `/logs`: every tool call as it lands, with the exact arguments received
- `/admin?key=ADMIN_KEY`: scenario switches, demo clock, reset
- `/pay/{order_id}`: the hosted mock checkout she opens from WhatsApp
- `/track/{waybill}`: the parcel-tracking page

## Configuration

Copy [`.env.example`](.env.example) and set the variables in Vercel → Settings → Environment Variables.

| Variable | Needed for |
|---|---|
| `GNANI_API_KEY` | Real Gnani STT/TTS calls |
| `ADMIN_KEY` | Protects `/admin` (change the default) |
| `VONAGE_API_KEY`, `VONAGE_API_SECRET` (+ optional `VONAGE_WA_FROM`, `VONAGE_MESSAGES_URL`) | WhatsApp through Vonage (used when set) |
| `META_WA_TOKEN`, `META_WA_PHONE_ID`, `META_VERIFY_TOKEN` | WhatsApp through Meta Cloud API |
| `TWILIO_ACCOUNT_SID`, `TWILIO_AUTH_TOKEN`, `TWILIO_WHATSAPP_FROM` | WhatsApp through Twilio (fallback) and downloading voice notes |
| `KV_REST_API_URL`, `KV_REST_API_TOKEN` | Durable state through Upstash Redis (Vercel → Storage). Without it, state lives in memory |

## Deploy on AgenticOrg

Register one connector: name `mcp_vouch_all`, tick **MCP**, URL `https://<your-deployment>/mcp`, category Ecommerce, auth None. Then link it to the agent and authorize its tools through the API, because the UI tool picker doesn't list MCP tools. Full steps are in [`RUNBOOK.md`](RUNBOOK.md).

**Stack:** Node.js 18+ (no framework, no dependencies) · Vercel serverless · Upstash Redis · MCP (Streamable HTTP)
