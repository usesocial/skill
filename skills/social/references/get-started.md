# Get started with /social

The guided first-run flow: install check → sign in → connect a platform → first
sync. This is the home of the **skill-owns-consent** pattern for X credits — the
CLI never prompts and never blocks on approval, so *you* (the agent) estimate X
cost, state it, and get the human's explicit yes before anything estimated at $5
or more. LinkedIn and Instagram reads, syncs, and writes have no per-action charge.
The policy core lives in `SKILL.md`; this reference applies it to first-run
onboarding.

Run it when the user says "let's get started with /social", "set me up", "log me
in", or asks to connect LinkedIn, Instagram, or X for the first time. The install/account
checks, login polling, and connect polling below are free, non-blocking checks.
An X live read used to size the first sync costs cents, so run it when it helps
and mention the spend. LinkedIn and Instagram actions have no per-action cost to
estimate, because the monthly seat covers them. Buying a seat is different:
when connect returns `purchase_confirmation_required`, always state the quoted
price and get the user's yes before confirming.

## The shape of onboarding

`social account setup` and `social account connect <platform>` are **pollable
state machines** in a non-TTY (agent) shell. Each call advances one step and
returns a tagged `status`; you call again to advance. Nothing blocks waiting for
the human — the human approves in their browser on their own time, and your next
call observes the result.

Read `.status` from the JSON, never the exit code alone. Drive the whole flow
without backgrounding anything.

## Step 1 — Install check

Bare `social account` answers install + login + connection in one free call. Do
not probe with a metered X live read.

```bash
social account 2>&1
```

- `command not found: social` → ask the user to install:
  `curl -fsSL https://usesocial.dev/install.sh | bash` (or
  `brew install usesocial/tap/cli`). Then re-run the check.
- Otherwise read `whoami.status` and `accounts`, then continue to Step 2.

## Step 2 — Set up the Social account (non-TTY poll loop)

In an agent shell, `social account setup` runs the device-authorization flow as a
poll. The states:

| `.status`          | Meaning                                   | What you do |
| ------------------ | ----------------------------------------- | ----------- |
| `pending_approval` | Device flow started; awaiting approval.   | Surface `verificationURL` to the human; poll again. |
| `ready`            | Authentication is complete.               | Go to Step 3. |
| `expired`          | The code lapsed before approval.          | Re-run `setup` to restart cleanly. |
| `error`            | Surface `.message`; stop.                 | |

First call starts the flow:

```bash
social account setup
```

A `pending_approval` response looks like:

```json
{
  "status": "pending_approval",
  "verificationURL": "https://usesocial.dev/device?user_code=WXYZ-1234",
  "userCode": "WXYZ-1234",
  "expiresAt": "2026-06-12T00:30:00.000Z",
  "scope": "read,write",
  "nextCommands": ["social account setup"]
}
```

**Surface `verificationURL` to the human verbatim** and ask them to open it and
approve. The browser collects their email and confirms the session — you never
ask for or store their email, phone, sign-in code, password, or bearer
token.

Then poll. Re-run the same command on a gentle interval (every ~5s, capped) until
the status changes:

```bash
social account setup   # call again; same JSON contract, advanced one step
```

If it returns `expired`, tell the user the code lapsed and re-run `setup` to
issue a fresh `verificationURL`.

The setup grant defaults to `read,write`, which is required for onboarding.
Do **not** background `setup`, pipe `yes` into it, or loop it without a cap.

## Step 3 — Connect a platform

Ask the user which platforms they want to connect, and connect only those;
never assume all of them. Each platform-specific connect command creates or
resumes a partial `connected_accounts` row. Like setup, connect is pollable in a
non-TTY shell:

```bash
social account connect linkedin   # or: social account connect instagram, social account connect x
```

| `.status`          | Meaning                                  | What you do |
| ------------------ | ---------------------------------------- | ----------- |
| `connected`        | Account is linked.                       | Done; show `.account.username`. Replaying this connected `accountId` is stable. |
| `pending_billing`  | The selected provider seat needs billing. | Surface `paymentURL` when present. For `purchase_confirmation_required`, get approval of the quoted price, then retry with `--confirm <requiredAction.quote>`. |
| `pending_approval` | Awaiting browser approval.               | Surface `connectURL`; retry with the returned `accountId`. |

Terminal connection responses include a machine-readable `.code` and `.retryable`;
surface the code and never silently start another purchase.

A first call without `--account-id` resumes the active unexpired partial account
or creates one. Capture `accountId` from every response, then retry only that
connection:

```bash
social account connect linkedin --account-id <accountId>
```

Connect shows the price before any charge. A `pending_billing` `paymentURL` is a page that shows the price: a checkout
when the plan needs a card (paying it approves the purchase and continues to
provider sign-in), or, for X, the Social done page, where the user confirms the
price. X signs in first and bills after. Otherwise, a call that would buy a seat
charges nothing and returns `pending_billing` with
`requiredAction.code: "purchase_confirmation_required"`, the seats and price in
`requiredAction.reason`, and `requiredAction.quote`. Tell the user that price
and ask them to approve it. Only after they agree, retry with the same account
ID and `--confirm <requiredAction.quote>`:

```bash
social account connect linkedin --account-id <accountId> --confirm "<requiredAction.quote>"
```

A `pending_approval` response carries a `connectURL` — surface it to the human,
ask them to approve in the browser/profile they want to use, then call connect
again with the same ID. When it returns `connected`, confirm the linked
`@username`. Replaying that connected ID returns the same result; omit
`--account-id` only when the user wants to connect another account.

Social LinkedIn is $20 per connected LinkedIn account per month. The seat covers
every LinkedIn read, sync, and write, with no credits, top-ups, or per-action
charges. Social Instagram is the same: $20 per connected Instagram account per
month with all activity included. Social X is $20 per connected X account per
month with 15,000 credits, one-month rollover, and $15 top-ups for another
15,000 credits. The plans coexist; two accounts on each provider cost $120 per
month and include 30,000 X credits. Re-run bare `social account` any time to
confirm a connected-account row exists for the platform.

## Step 4 — First sync, with the consent pattern

For X, this is the first step that can spend credits. The pattern is:
**estimate → state → confirm (at $5+) → run → verify.** A full-graph first sync
can clear $5; a small targeted sync often does not, and can run once you have
stated the estimate. Skip cost estimates and cost confirmations for every
LinkedIn and Instagram read, sync, and write.

### 1. Estimate

`sync` cost scales with how many objects it pulls. `social schema "x sync"` lists
no rate, so use these:

| Collection | USD per item |
| --- | --- |
| `followers`, `following`, `tweets`, `liked`, `bookmarks` | $0.0015 |
| `mentions` | $0.0075 |
| `messages` | $0.015 |

Multiply by counts the user or previous local sync/status output already gave
you. If you do not already know the count, say the estimate is rough until the
first sync reports the exact spend.

If you need a fresher X count than the user or local metadata can provide,
`social x profile --account <@username>` is a metered live read; run it to
improve the estimate and mention the spend.

### 2. State the estimate

Tell the human, in plain language, what the X sync will pull and roughly what it
will cost — e.g. "Syncing your ~4,200 X followers reads each one upstream and is
metered in usage dollars; at $0.0015/item, that's roughly $6.30 before cache effects.
Want me to run it?" Be honest that it is an estimate; the exact spend appears in
the sync output's `.data.usageUSDSpent`. If the estimate will likely run
past the included usage, say so: nothing blocks — the account auto-tops-up $15
of usage credits at a time, and that is the actual charge the human is agreeing
to.

### 3. Confirm

If the estimate reaches $5 — or you cannot bound it below $5 — get an explicit
yes. **Do not run a $5+ sync on assumption.** Under $5, the stated estimate is
enough; just run it. If the user only wanted, say, their DMs, sync just that
collection (`social x sync messages`) instead of the full graph. Smaller,
targeted syncs cost less and often duck under the threshold entirely.

### 4. Run

```bash
# Or the specific collection the user approved. Save the output to read the spend.
social x sync followers > /tmp/x-sync.json
```

Where the collection supports it, `--since <ISO date>` pulls only newer items and
spends less usage than a full re-pull.

### 5. Verify

Read the spend from the saved output. Do not run the sync again to see it: that
run is metered too.

```bash
# Actual spend for the sync.
jq '.data.usageUSDSpent' /tmp/x-sync.json

# Or audit after the fact.
social account usage
```

Report the real cost back to the user, and flag if it crossed a usage threshold
(25% / 50% / 75% / 100% of included usage).

## After onboarding

The user is now set up. Hand off to the platform references for day-to-day work:

- `references/x.md` — X command catalog and recipes.
- `references/linkedin.md` — LinkedIn command catalog and recipes.
- `references/instagram.md` — Instagram command catalog and recipes.
- `references/setup.md` — auth state machine details, scopes/billing, cache,
  error catalog, troubleshooting.

The consent pattern from Step 4 applies beyond the first sync: for any
usage-spending command, estimate and state the cost, and get a yes when the
estimate — for one command, or the task's metered commands taken together —
reaches $5. Every LinkedIn and Instagram action skips this cost gate because the
monthly seat covers it without a per-action charge.
For `destructive` and `outbound_write` hazards, a direct instruction from the user
is the approval. See the write rule and hazard vocabulary in `SKILL.md`; hazards are
advisory signals that *you* act on — the CLI itself never gates.
