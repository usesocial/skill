# Hosted Social MCP

Use this reference when a user asks how to connect Social through MCP, how to
find their MCP URL, or how to get an authorization code.

## Connect

Install Social into detected MCP clients when the user asks:

```bash
$(social mcp install)
```

`social mcp install` only prints a fixed `bunx add-mcp` or `npx add-mcp`
command; command substitution executes it. The emitted command includes
`--global` and leaves client selection interactive.

Print the canonical production URL:

```bash
social mcp url
```

The result is intentionally the same secret-free URL for every user:

```text
https://mcp.usesocial.dev
```

Configure it as a remote Streamable HTTP server in an OAuth-capable MCP client.
Then click the client's **Connect** or **Authenticate** action, or invoke a
Social tool so the client starts authentication. A useful first request is:

```text
Use Social to show my connected accounts.
```

The MCP client should open Social in the browser. The user enters their email,
redeems the magic link, and approves the requested capabilities. Existing
emails sign in; new emails create a Social account.

## Authorization codes and tokens

Do not obtain, display, or paste an authorization code manually. The MCP client:

1. discovers Social's OAuth metadata;
2. dynamically registers itself;
3. starts an authorization-code flow with S256 PKCE;
4. receives the temporary code at its own redirect URI; and
5. exchanges the code for access and refresh tokens.

The MCP URL never contains an API key or token. Do not append credentials as a
query parameter or reuse the CLI bearer. Production MCP authentication is OAuth
only.

## Permissions

The default grant includes read and write scopes. The OAuth consent screen lists
the exact scopes before they are granted. Writes execute immediately; the MCP
client owns confirmation before calling them.

After OAuth authorization, call `account_setup` with no arguments. This tool is
a mutation because it uses Autumn `setupPayment` to authorize a reusable card.
If it returns `pending_billing`, surface `checkoutURL` and invoke the exact
`account_setup` entry in `nextTools` after approval. Setup never selects or
purchases a provider plan. Once ready, preserve `user`, `scope`, and exact
`capabilities`, then read `platforms` for what this grant can connect and offer
only what the user asked for.

`account_quote` accepts `{ platform, accountId? }` and never charges. It returns
one of three cases. `quote: null` means no purchase is needed (existing paid or
comped capacity covers it): call `account_connect` with the returned
`accountId`. `quote.status: "approved"` means the user already approved it: call
`account_connect`. Otherwise it returns `quote.summary` (amount due now,
currency, recurring price and interval, seat change, and any proration, trial,
usage or automatic top-up charges) and a 15-minute `quote.approvalURL`: tell the
user the summary and give them the link. Only the user can approve, on that page
in their own browser; the MCP or CLI credential cannot, and saving a card or
granting provider access is not approval.

`account_connect` accepts `{ platform, accountId? }`, creates or resumes a
partial `connected_accounts` row, and charges for only that provider's plan or
next seat after the user approved its quote. Pass the `accountId` from
`account_quote` on every call; a connect that would buy a seat without a quote
fails with `purchase_quote_required`. Each result carries a `message` with the
one next action. Send a link once, then wait until the user says they're done
before calling again. An approval lasts 30 minutes. Follow `step`:
`purchase_approval` (nothing charged; surface the new `quote` and its link),
`bank_action` (surface `paymentURL`), `billing_retry` (call again),
`provider_consent` (surface `connectURL`), `connected` (provider account and
seat verified; only now report it connected), `expired` or `failed`. A `failed`
result with `account_connect_verification_unavailable` or
`account_connect_seat_unverified` means linked but not yet verified: call again
with the same `accountId` and don't report it connected. A declined
purchase ends as `failed` with `purchase_declined` and `retryable: false`: tell
the user nothing was charged and stop. Replaying a
connected ID is stable. Omit the ID after completion only to connect another
account.

`linkedin_post`, `linkedin_message`, `linkedin_comment`, `x_post`,
`instagram_comment`, `instagram_comment_reply`, `instagram_message`,
`instagram_messages_new`, `instagram_post`, and `instagram_story` accept images
through exactly one of `image_url`, `image_base64`, `image_urls`, or `image_base64s`.
`instagram_post` and `instagram_story` require an image, and `instagram_story` takes
one through `image_url` or `image_base64`. Text is optional with an image on
`linkedin_post`, `linkedin_message`, and `x_post`. URLs must be HTTPS and are fetched
by Social, up to 10 MiB combined. Base64 is limited to just under 3 MiB total, so use
URLs for larger images. Bytes must be images; video needs the CLI. `x_post` takes up
to 4 images or 1 GIF, without mixing them, in JPEG, PNG, WebP, or GIF; static images cap at 5 MiB each.

## Instagram

Instagram tools cover the CLI's reads and writes except for video, `locations`, and
`message attachment`. `instagram_post` and `instagram_story` publish images and accept
a known `location_id`. The local `sync` and `sql` commands have no MCP tools either, so `instagram_messages_list` and `instagram_messages_read` serve
the inbox instead. Instagram access is unofficial, and Unipile recommends at most
100 actions a day and 10 an hour per account, so pace writes. Replying to inbound
messages is safe.

A connection authorized before Instagram shipped doesn't hold the Instagram scopes.
Remove and re-add the Social server, then approve Instagram access, to gain these
tools. Until then `account_connect` refuses Instagram before any billing.

## Troubleshooting

- **No browser opens:** click the client's connect/authenticate control or invoke
  a Social tool. Re-add the server as remote Streamable HTTP if necessary.
- **The client asks for an API key, bearer token, or pasted authorization code:**
  it likely does not support remote MCP OAuth. Do not invent or expose a secret;
  ask which client/version the user is configuring and check its OAuth support.
- **`social mcp` is unknown:** update the installed Social CLI, then rerun
  `social mcp url`.
- **Login succeeds but tools are missing:** reconnect and approve the required
  read or write scopes. Tool visibility follows the exact OAuth grant.

Discovery endpoints, useful only for client diagnostics:

```text
https://mcp.usesocial.dev/.well-known/oauth-protected-resource
https://usesocial.dev/.well-known/oauth-authorization-server/api/auth
```
