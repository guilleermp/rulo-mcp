<p align="center"><img src="icon.png" width="96" alt="rulo"></p>

# rulo MCP server

Create Secret Santa ("amigo invisible") draws from ChatGPT, Claude or any MCP client, and get one link to share with the group.

[rulo](https://rulooapp.com) does the draw and keeps it secret. Everyone opens the same link, picks their name and sees only who they're buying for. Not even the organizer sees the matches.

| | |
| --- | --- |
| Endpoint | `https://rulooapp.com/mcp` |
| Transport | Streamable HTTP, stateless, JSON responses |
| Auth | None needed. Clients that insist on OAuth get a one-click, no-account sign-in (see below) |
| Registry | [`io.github.guilleermp/rulo`](https://registry.modelcontextprotocol.io/v0/servers?search=io.github.guilleermp/rulo) |
| Docs | [Using rulo from ChatGPT or Claude](https://rulooapp.com/en/ayuda/desde-chatgpt-o-claude) |

This repository holds the public documentation and registry metadata. The server runs inside the rulo web app.

## Connect it

- **Claude:** Settings → Connectors → Add custom connector → `https://rulooapp.com/mcp` → Connect. rulo shows a page with a single «Conectar» button.
- **ChatGPT:** Plugins → Add → Add custom MCP server → `https://rulooapp.com/mcp`.
- **Any other client:**

  ```json
  { "mcpServers": { "rulo": { "type": "http", "url": "https://rulooapp.com/mcp" } } }
  ```

Then just ask: *"Organize a Secret Santa for Ana, Luis, Marta and me, 25 €, on 24 December."*

## Tools

| Tool | What it does | Annotations |
| --- | --- | --- |
| `check_draw` | Checks a draw without creating it: names, emails, exclusions that still allow a draw, and free-plan limits. Returns a prefilled create link too. | read-only, idempotent, closed world |
| `create_draw` | Creates the draw and returns the share link, a ready WhatsApp message and the organizer's link. Emails the organizer. | not read-only, not destructive, not idempotent, open world |

Both take the same input:

| Field | Type | Notes |
| --- | --- | --- |
| `organizer_name` | string | Required. |
| `organizer_email` | string | Required by `create_draw`, optional in `check_draw`. Assistants must ask for it, never guess it. |
| `organizer_takes_part` | boolean | Default `true`. If true, don't repeat the organizer in `participants`. |
| `participants` | `{ name, email? }[]` | Everyone else. 3 people or more in total, 20 on the free plan. |
| `event_type` | enum | `amigo_invisible`, `navidad`, `nochevieja`, `reyes`, `cumpleanos`, `otro`. |
| `draw_name`, `budget`, `note` | string | Optional. |
| `event_date` | `YYYY-MM-DD` | Optional. |
| `exclusions` | `{ giver, receiver }[]` | Optional, one-way pairs that must not be matched. Add both directions for a couple. |
| `language` | `es` \| `en` | Default `es`. Emails and links go out in it. |

## How it behaves

- **Never reveals matches.** No tool returns who gives to whom.
- **Invitations wait for the organizer.** Nobody proved they own the organizer email, so emails to other participants are held until the organizer confirms from their own inbox. A test never emails third parties.
- **Managing needs an account.** The email alone creates the draw and the share link. To edit names, add exclusions or see who opened it, the organizer creates a free rulo account from the button in the email.
- **Limits.** Free plan: 20 people per draw, 3 active draws per organizer, 3 exclusions per person. Bigger draws are created but wait for rulo Premium, paid on rulooapp.com. Rate limits per email, per connection and overall.

## Without the server

Assistants that don't have rulo connected can link a prefilled form instead (details in [llms.txt](https://rulooapp.com/llms.txt)):

```
https://rulooapp.com/crear?organiza=Ana&nombres=Luis,Marta,Pablo&ocasion=navidad&presupuesto=25+€&fecha=2026-12-24
```

Emails never go in the link: the person types theirs in the form.

## Sign-in (OAuth)

Some clients always run OAuth before they list a server. rulo answers with a minimal OAuth 2.1 server that needs no account: dynamic client registration, PKCE S256, consent at `/conectar` with one button. The token only names an anonymous connection, for rate limits; the tools work without it.

- `https://rulooapp.com/.well-known/oauth-protected-resource/mcp`
- `https://rulooapp.com/.well-known/oauth-authorization-server`

## Privacy and support

- [Privacy policy](https://rulooapp.com/privacidad) · [Terms](https://rulooapp.com/condiciones)
- Support: hola@rulooapp.com or [open an issue](../../issues).

---

**En español:** rulo hace el sorteo del amigo invisible desde ChatGPT o Claude y te da un enlace para compartir con el grupo. Conecta `https://rulooapp.com/mcp` y pide «Haz un amigo invisible para mi familia». Más en [la ayuda](https://rulooapp.com/ayuda/desde-chatgpt-o-claude).
