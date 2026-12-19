# iRide360 Booking MCP

The official MCP server for [iRide360](https://www.iride360.com), a Los Angeles chauffeur service with executive sedans and luxury SUVs. It lets an AI assistant quote, book and manage real iRide360 rides inside a conversation.

This is a hosted (remote) server run by iRide360 on the same booking engine as the website. There is nothing to install and no API key.

| | |
|---|---|
| **Server URL** | `https://www.iride360.com/api/public/mcp` |
| **Transport** | Streamable HTTP |
| **Authentication** | None |
| **Official MCP Registry name** | `com.iride360/booking` |
| **Tools** | 9 |

## Connect

### Claude (claude.ai and Claude Desktop)

Settings → Connectors → Add custom connector, then paste the server URL. Or use this link:

[Add to Claude](https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=iRide360&connectorUrl=https%3A%2F%2Fwww.iride360.com%2Fapi%2Fpublic%2Fmcp)

### Claude Code

```bash
claude mcp add --transport http iride360 https://www.iride360.com/api/public/mcp
```

### ChatGPT

Add a custom MCP server, name it `iRide360`, paste the server URL and choose "No authentication".

### Cursor, Windsurf and other clients that read `mcp.json`

```json
{
  "mcpServers": {
    "iride360": {
      "url": "https://www.iride360.com/api/public/mcp"
    }
  }
}
```

### VS Code

```json
{
  "servers": {
    "iride360": {
      "type": "http",
      "url": "https://www.iride360.com/api/public/mcp"
    }
  }
}
```

## Tools

| Tool | What it does | Type |
|---|---|---|
| `iride_get_quote` | Prices a trip with the live pricing engine. Returns the vehicles that fit and a quote id valid for 30 minutes. | Read-only |
| `iride_create_booking` | Creates a reservation from a saved quote and emails a secure payment link. The ride is confirmed once paid. | Write |
| `iride_find_booking` | Finds up to 3 bookings by confirmation number, or by last name and pickup date. Returns masked data only. | Read-only |
| `iride_verify_caller` | Checks two matching factors and returns a 15-minute token for that booking. | Write |
| `iride_get_booking` | Returns verified booking details. No email, card or payment data. | Read-only |
| `iride_modify_booking` | Changes a verified booking, within iRide360's change rules. Never charges or refunds. | Write |
| `iride_cancel_booking` | Records a cancellation request when the pickup is 3 or more hours away. | Write |
| `iride_get_knowledge` | Fleet, service area, airports, policies, child seats, current promotions and FAQ. | Read-only |
| `iride_request_callback` | Asks iRide360 dispatch to call the customer back. | Write |

## How a booking works

1. The assistant calls `iride_get_quote` and gets the live fare for each vehicle.
2. It reads the customer the exact fare, vehicle, pickup date and pickup time, and the customer approves them.
3. It calls `iride_create_booking`. iRide360 emails a secure review-and-pay link.
4. The ride is confirmed only after the customer pays through that link.

## Safety

- No card details are ever entered in chat. Payment happens on a secure page reached from the emailed link.
- Prices come only from the pricing engine. The assistant cannot set, change or negotiate a fare.
- Existing bookings are returned masked until two matching factors are verified.
- The server never charges or refunds a card.
- Requests are rate limited.

## Example prompts

- "How much is an SUV from LAX to Newport Beach this Friday at 3 pm?"
- "Book a sedan from my hotel in Santa Monica to LAX tomorrow at 6 am."
- "What is your cancellation policy?"
- "I need to move my pickup to an hour later."

## About this repository

This repository holds the documentation and the registry file ([`server.json`](server.json)) for the hosted server. The server code is part of iRide360's private booking system and is not published here.

## Links

- Website: https://www.iride360.com
- Privacy policy: https://www.iride360.com/privacy-policy
- Terms and conditions: https://www.iride360.com/terms-and-conditions
- Problems or questions: open an issue in this repository
