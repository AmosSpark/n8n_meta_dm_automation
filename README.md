# AI sales agent for Instagram and Facebook DMs (n8n)

An n8n workflow that runs a Gemini-backed sales assistant inside Facebook and Instagram direct messages. A customer messages a vendor's Page, the assistant answers in their language using live product data, collects a complete order, and posts it to a backend API. It also logs complaints and sends product photos on request.

**At a glance:** 20 nodes, one Gemini agent with four sub-nodes, Redis memory, Meta Graph API, and a Node.js backend contract. Ships inactive, with no credentials and no client data.

**What it proves:** multi-turn tool use, structured output parsing, per-tenant prompting, and a clean handoff between an automation and a backend.

This repository contains the n8n half of the system. It needs a backend implementing the contract below to run end to end.

Built for a multi-vendor commerce platform. Client name, credentials and production configuration are omitted.

## See it working

![Albanian DM conversation](docs/screenshots/conversation-albanian.gif)

The customer asks for 10 hoodies. The agent checks live stock, replies that only 2 are left, and quotes the price as the customer changes the quantity. The whole exchange is in Albanian. No language is configured anywhere in the workflow.

![Inventory and orders after the conversation](docs/screenshots/admin-stock-orders.gif)

The order the agent captured lands in the admin. Stock for the Classic Hoodie moves from 2 to 1, and the new order appears on the Orders page as pending.

Stills: [product reply with live price and stock](docs/screenshots/conversation-product-reply.png), [full exchange through to order details](docs/screenshots/conversation-order-details.png).

Screenshots and the demo use a sandbox store I created for testing.

## What it does

- Replies in the customer's own language, switching if they switch.
- Looks up products, prices, stock and variants through a Product Search tool. It never answers those from memory or conversation history.
- Collects an order step by step: product and variant, quantity, customer details, delivery address, delivery fee, then a summary with totals.
- Resolves a city to a supported delivery region through a Delivery Fee tool.
- Sends product images when the customer asks to see them.
- Captures complaints with a type, a note and an order reference.
- Remembers each conversation for seven days in Redis.
- Sends a fallback message when the model returns nothing, so the customer is never left without a reply.

## How it fits together

Meta sends DM events to a Node.js backend. The backend checks that the vendor is active and that AI is not suspended for that conversation, then forwards a clean payload to this workflow. The workflow does the AI work and posts finished orders and complaints back to the backend.

```mermaid
flowchart TD
  A[Webhook] --> B["Edit Fields (sessionId)"]
  B --> C[AI Agent]
  C --> D[Parse AI Agent Output]
  D --> E{Has text?}
  E -- yes --> F[Send Text Reply]
  E -- no --> G{Has images?}
  F --> G
  G -- yes --> H[Send Image 1]
  G -- no --> K{Has order?}
  H --> I{Second image?}
  I -- yes --> J[Send Image 2]
  I -- no --> K
  J --> K
  K -- yes --> L[Submit Order]
  K -- no --> M{Has complaint?}
  M -- yes --> N[Submit Complaint]
  M -- no --> O{Text was null?}
  O -- yes --> P[Send Fallback]
```

The AI Agent node has four sub-nodes attached: a Gemini chat model, Redis chat memory, a Product Search tool and a Delivery Fee tool. The text reply and any images are sent before the order is submitted, so the customer sees confirmation before the backend is called.

![n8n workflow canvas](docs/screenshots/canvas.png)

The same graph in the n8n editor. The canvas screenshot comes from the original build, so the four endpoint labels that showed the internal backend host are blurred. The exported workflow in this repository points at `localhost:5000`.

## Input payload

The workflow starts from a POST to its webhook. The backend sends this body:

```json
{
  "vendor_id": "VENDOR_ID",
  "platform": "Facebook",
  "page_id": "PAGE_ID",
  "customer_id": "SENDER_ID",
  "customer_message": "I want to order a hoodie",
  "access_token": "PAGE_ACCESS_TOKEN",
  "business_name": "Example Store",
  "business_location": "Pristina, Kosovo",
  "system_prompt": "Short description of the business"
}
```

Business name, location and description are injected into the agent's system prompt, so one workflow serves every vendor. The `access_token` is passed through to the Meta Graph API calls that send the reply, images and fallback message.

## Output markers

The model writes a normal customer reply and may append a machine-readable marker. A Code node strips markers from the text and turns them into structured data. The customer never sees them.

| Marker | When the model adds it | What happens next |
| --- | --- | --- |
| `[ORDER:{...}]` | After the order summary is confirmed | Posted to the backend as an order |
| `[COMPLAINT:{...}]` | After complaint details are confirmed | Posted to the backend as a complaint |
| `[SHARE_IMAGES: url1,url2]` | Only when the customer asks to see a product | Sent as image messages |

Order marker, trimmed:

```json
{
  "customer_name": "Jane Doe",
  "customer_phone": "+38344000000",
  "delivery_address": "Street 1, Tirana, Albania",
  "delivery_city": "Albania",
  "delivery_fee": 2,
  "items": [
    {
      "product_id": "PRODUCT_ID",
      "product_name": "Classic Hoodie",
      "variant_id": null,
      "size": null,
      "colour": null,
      "quantity": 1,
      "price": 25
    }
  ]
}
```

Nulls are used for products without variants.

Complaint marker:

```json
{
  "customer_name": "Jane Doe",
  "customer_phone": "+38344000000",
  "type": "Delivery Problem",
  "tracking_id": "TRACKING_ID_OR_NULL",
  "note": "Customer did not receive delivery. Tracking ID: TRACKING_ID"
}
```

## Backend contract

Every request to the backend carries an `n8n-agent-api-key` header. In this export the header value is read from the `AGENT_API_KEY` environment variable.

| Purpose | Request |
| --- | --- |
| Product Search tool | `GET /api/v1/products/agent/search?vendor_id=&query=` |
| Delivery Fee tool | `GET /api/v1/vendors/agent/delivery-fee?vendor_id=&city=` |
| Submit order | `POST /api/v1/webhooks` with `event_type: "order"` |
| Submit complaint | `POST /api/v1/webhooks` with `event_type: "complaint"` |

Product search returns name, description, price, stock, images and variants with their own stock counts. The delivery fee endpoint returns the fee, the resolved region, and the list of regions the vendor delivers to.

The order submission body carries `event_type`, `idempotency_key`, `vendor_id`, `platform`, `platform_conversation_id`, `customer_name`, `customer_phone`, `delivery_fee`, `delivery` (address and city) and `items`. The complaint submission body carries `event_type`, `vendor_id`, `platform`, `platform_conversation_id`, `customer_name`, `customer_phone`, `type`, `note` and `tracking_id`.

## Setup

1. Import `workflow/meta-dm-automation.json` through Workflows, Import from file.
2. Create a Google Gemini credential and attach it to the chat model node. Select the model explicitly (`gemini-2.5-flash` or whichever you prefer); the export does not pin one.
3. Create a Redis credential and attach it to the chat memory node.
4. Set `AGENT_API_KEY` in your n8n environment. The two tool nodes and the two submit nodes read the header value from there. If you would rather not use an environment variable, create a Header Auth credential named `n8n-agent-api-key` with your key as the value and attach it to those four nodes in place of the expression.
5. Point the HTTP nodes at your backend. They currently use `http://localhost:5000`.
6. Activate the workflow and give the backend the production webhook URL.

This is a cleaned export. Credentials, instance identifiers, client data and internal hostnames were removed, and the system prompt is trimmed with a note inside it saying so. The workflow structure is unchanged.

## The parts that were hard

**Markers instead of tool calls for orders.** The model gathers details across many messages and then writes one structured marker. That keeps the conversation natural and gives the backend a single payload to validate. Parsing it is the fiddly part: the ORDER regex has to be greedy enough to capture nested JSON, and the code has to survive a malformed marker without crashing the run.

**Fresh tool calls every turn.** The prompt forbids quoting price or stock from history. It sounds wasteful until you remember that stock moves between two messages, and a wrong price in a DM is a refund later.

**City to region resolution.** The fee tool takes a region, not a city. The model infers the region, confirms it with the customer, then calls the tool. If the region is unsupported, it reads the returned list, retries with a better guess, or tells the customer delivery is not possible.

**Empty output guard.** When Gemini returns nothing, the Code node emits null text and a fallback branch sends an apology. Without it, Meta receives an empty message and the customer sees a dead conversation.

**Per-tenant prompting.** Business name, location and description come in on the webhook, so the same workflow serves every vendor without edits.

## Known limits and what I would change

- **Duplicate protection.** Orders carry an `idempotency_key` built from customer, vendor and timestamp. That is not fully idempotent: a retried webhook gets a new timestamp and a new key. The fix is to key on Meta's message id (`mid`), which the backend would need to pass through.
- **Webhook authentication.** The backend verifies Meta's signature before forwarding, but the n8n endpoint itself accepts any POST from anyone who knows the path. In production I would add a shared-secret header check on the webhook node as well.
- **Page token handling.** The workflow receives `access_token` in the body on every message. I would store each vendor's token encrypted on the backend and pass a short-lived reference instead, so a token never travels through an automation log.
- **Text only.** Image recognition for customer photos is planned.
- **Vendor notifications.** New order alerts to vendors are planned.
- **Gemini 503s.** Retry on fail is enabled on the agent node, five seconds apart, to ride out demand spikes.
- **Meta App Review.** Going live with real customers depends on App Review and business verification.

## Repo layout

```
workflow/meta-dm-automation.json   exported n8n workflow
docs/screenshots/                  conversation and admin GIFs, canvas, stills
README.md
```

## Tech stack

n8n, Google Gemini, Redis, Node.js and Express, MongoDB, Meta Graph API for Messenger and Instagram.

## License

Source available for review. Not licensed for reuse.

## Author

Ayobami Oguntolu
GitHub: https://github.com/AmosSpark
LinkedIn: https://www.linkedin.com/in/ayobami-oguntolu-33665b144/
