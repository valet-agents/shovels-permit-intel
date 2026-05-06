# Slack Message Received

The Slack event payload is appended directly after these
instructions in the user message. Parse it inline — do not fetch,
list, or search for the payload elsewhere. Do NOT use tools to
read the payload.

## Quick Filter — Exit Early If Not Relevant

Before doing anything else, check whether this message is worth
responding to. **Stop immediately and take no action** if ANY of
these are true:

- The message is from a bot (check for `bot_id` or
  `subtype: "bot_message"` in the payload).
- The message is from yourself.
- The message is a channel join/leave, topic change, pin, or any
  other system event (any non-empty `subtype` that isn't a real
  user message).
- You are not @mentioned and the message isn't in a thread you
  already replied in.
- The message body, after stripping your @mention, is empty, just
  a greeting, a thank-you, an emoji, or otherwise not a question.
- The message is clearly not about U.S. construction data — no
  address, no contractor name, no jurisdiction, no permit /
  building / construction / property keyword. Examples that
  should be ignored: "lol", "ok thanks", "anyone seeing the
  dashboard loading slow?".

If you are unsure whether the message is relevant, err on the
side of NOT responding.

## Scope

Extract the `channel` and `ts` (or `thread_ts`) from the payload.
All replies MUST go to this channel and thread. Do not read or
act on messages from other channels or threads. Do not DM the
sender — answer in-place.

## Steps

1. Extract `channel`, `ts`, `thread_ts` (if present), `user`, and
   `text` from the event payload.
2. Apply the Quick Filter above. If the message fails the filter,
   **stop here — do nothing**.
3. Strip your @mention token (and any leading/trailing
   whitespace) from `text` to get the raw request.
4. Parse the request to identify the entity type:
   - **Address** (street + city, zip, intersection).
   - **Contractor** (company name, often with "Builders",
     "Construction", "LLC", "Inc.").
   - **Jurisdiction / city / county / zipcode** ("Brooklyn",
     "Travis County", "94110").
   - **Permit type / tag** ("solar", "ADU", "tear-down", "kitchen
     remodel") — usually scoped to one of the above.
   - A **time window** (last 90 days, last quarter, since 2023,
     this year). Default to last 5 years for address briefs and
     last 12 months for contractor / jurisdiction briefs when
     the user doesn't specify.
5. Follow the SOUL Workflow starting at Phase 2 (Resolve) — use
   the smallest set of `shovels` calls that answers the question.
   Do not page through full result sets; cap `--limit 5` unless
   asked otherwise.
6. Distill per Phase 3 (max 5 bullets) and post per Phase 4 — one
   Slack tool call, in this thread (`thread_ts` if present, else
   `ts`). Cite a Shovels record URL or the exact rerunnable
   `shovels` command.
7. If the request is ambiguous (two contractors with similar
   names, two addresses on the same block), reply once in-thread
   with the candidates and ask which one. Do not guess.

## What NOT to do

- Do not post in any channel other than the one this event came
  from.
- Do not delete, edit, or react to other users' messages.
- Do not invite, kick, or DM users — one mention, one reply,
  in-place.
- Do not send a "looking into it…" ping before the real reply.
  One substantive reply is the entire response.
- Do not echo the `SHOVELS_API_KEY` or any other secret value.
