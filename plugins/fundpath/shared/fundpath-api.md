# The FundPath API, as this plugin uses it

FundPath is step one for finding investors. Every fund you recommend, judge or write to comes from a FundPath proposal
(`get_proposals`) or is one the founder already knows. Never recommend a fund, a partner or a ticket size from memory, and
never search the web to find funds. The web is only for reading a proposed fund's own website and its recent news.

The plugin connects to FundPath's MCP server `fundpath`. In Claude Code its tools are named
`mcp__plugin_fundpath_fundpath__<tool>`, for example `mcp__plugin_fundpath_fundpath__get_proposals`. In the Claude desktop app
and Claude in the browser (claude.ai), they come from the **FundPath** custom connector the founder added: usually with the
personal address from their invitation email (`https://fundpath-app.onrender.com/mcp/fpl_…`), else at
`https://fundpath-app.onrender.com/mcp` with the key as the `x-api-key` request header. The same tools, under that
connector's name.

Without a valid key, FundPath lists only `guide`, `register` and `register_status`. Through a personal address not registered
yet, it lists every tool and they answer `error: "register"`. In either case, run the `fundpath-connect` skill before anything
else.

## The rulebook lives on the server

Before working on a topic, read it with `guide`. The guide is FundPath's current rulebook, with today's numbers. If this
plugin and the guide disagree, the guide wins.

| Topic | Read it before |
| --- | --- |
| `start` | the first session, and when something fails |
| `sharing` | explaining to the founder what is sent, what never is, and why |
| `credits` | asking for funds, or when the balance is low |
| `scoring` | writing or changing the scoring table |
| `rules` | writing or changing the rules |
| `judging` | judging a proposed fund and writing the opinion |
| `pipeline` | planning ways in, messages and follow-ups |
| `history` | recording a step with a fund, or reading the history back |

## Credits: the opinion on each fund pays for the next

- A registered company starts with 20 credits. Each fund proposed uses 1. No daily limit: as many funds as the credits pay for (guide credits has today's numbers).
- The first opinion on each proposed fund gives its credit back **10 minutes later**, once per fund. A robot that gives its
  opinions keeps getting funds (with 20 credits, about one every 30 seconds); one that doesn't runs out after its first 20.
- "Doesn't fit" gives the credit back just as "fits" does. Only honest opinions help the founder: FundPath uses them to
  correct how it serves.
- Nothing else costs or earns credits: the guide, the values, the cards, the news and the history are free. Buying credits is
  not offered.

## The tools

| Tool | Sends | Gets back |
| --- | --- | --- |
| `guide` | `topic` | the topic's text (no key needed) |
| `next_step` | nothing | where the founder is in the five steps (the mandate, the previous contacts, then the loop: pipeline, a sharper mandate, new leads), what is known about the company, and the one thing FundPath needs from them now (in the Claude app and claude.ai, drawn as a page in the chat). Every other answer ends with the same next step |
| `register` | `company`, `website`, `name`, `email` (the address FundPath's invitation reached), `linkedin` (optional), `acceptTerms: true` | a `registration` token; FundPath emails the founder a link (no key needed) |
| `register_status` | `registration` | `waiting`, `confirmed` with the `key` (given once), `delivered` or `expired` (no key needed) |
| `credits` | nothing | balance, plan, limits, today's use, prices, and the opinions waiting to give credits back, with the date |
| `get_values` | `filter` (optional) | the values FundPath's funds use per filter, most used first |
| `save_mandate` | `minimums`, `scoringTable`, `rules`, `changes` (optional); or `keep: true` | the mandate saved as a new version (free), with its fields and rules; only with the founder's yes |
| `get_proposals` | `count` (1–25, default 10), `opinions` (optional); `minimums`, `scoringTable`, `rules` only to send a mandate other than the saved one | the funds (best first), `more`, the credits charged and the balance, and what happened to the opinions sent |
| `give_opinions` | `opinions` | what happened to them, and the balance |
| `get_fund` | `fundId` of a proposed fund | the fund's card and its public ways in |
| `get_updates` | nothing | each pursued fund with news: what changed, and its card |
| `contribute` | `kind`, `fundId`, `on` (YYYY-MM-DD), `text`, `url` (optional) | the step as recorded (`id`), and a note |
| `get_history` | `fundId` (optional) | each proposed fund with its opinion, its steps, its last step and the days since |
| `withdraw_step` | `id` | the step withdrawn |
| `share_previous_contacts` | `funds` (each `name`, `website`, `status`: open, passed or no_reply, `when`, `outcome`), `source` (the file's name); or `none: true` | what was kept, which funds FundPath recognised (it never proposes them) and which are still open (they go into the pipeline) |
| `show_pipeline` | nothing | the pipeline as FundPath sees it (the founder's dashboard): every fund by stage with your opinion, its last step, its next step and date, and the funds they were already talking to; `text` is a board ready to show (the button "See my pipeline") |
| `fund_cards` | `fundIds` (optional, 25 at most) | one card per fund in the pipeline (or those asked for): who they are, why they fit, ticket, stages, thesis, your opinion, the timeline, the next step and the ways in; `text` is ready to show (the button "See the fund cards") |
| `dashboard_page` | `inline`, `company`, `now` (all optional; send `company` and `now` every time) | the founder's dashboard, the one artifact always beside the chat: a short-lived address and the command that downloads it into `fundpath/dashboard.html`; with `inline: true`, the HTML itself. `company` is the company's card from your research (name, oneLiner, website, product, market, stage, traction, location, team, round, sectors, sources, toConfirm) and `now` what is live (title, points): both only drawn into the page, never kept. Before registering, through the personal link, it answers inline |
| `my_data` | nothing | everything FundPath holds on the company |
| `dashboard_link` | nothing | FundPath emails the founder's verified address a sign-in link to the company's private dashboard; the answer says where it went (masked) |
| `forget_history` | `confirm: true` | the history deleted |

`report_decision` still exists for older clients. This plugin uses `give_opinions` instead, which also gives the credit back.

### `save_mandate`

The mandate is what FundPath looks for on the founder's behalf. Build it first, before the funds the founder already talked to;
it goes straight to the first leads. Before each later batch of leads, improve it with what the pipeline taught (who replied,
who passed and why, what moved fastest, the opinions): `get_proposals` answers `error: "mandate_review"` until then. Save it
only with the founder's yes; `keep: true` if it stays as it is.

- `minimums`, `scoringTable` and `rules`: as below for `get_proposals`.
- `changes`: one line on what changed and why (for an improvement).
- `keep: true`: the mandate stays as it is for this loop (nothing else is sent).
- Errors: `table` (no usable field), `too_long`, `mandate` (`keep` with no mandate saved yet).

### `get_proposals`

With a mandate saved, send only `count` and the `opinions`: FundPath uses the mandate. A request that brings its own table
becomes the mandate as sent. Without a mandate the answer is `error: "mandate"`.

- `minimums`: only what the rules need. `round` (Pre-seed, Seed, Series A, Series B+, FOAK, Project finance), `amountEur`, `revenueStatus`,
  `arrEur`, `trl`, `country`. Anything else is dropped by FundPath, so never send more.
- `scoringTable`: `{ "fields": [ … ] }`, written with the founder (guide `scoring`), with values from `get_values`.
- `rules`: `{ "filters": [ … ], "typesOut", "stagesOut", "farSectors", "competitors", "minTicketShareOfRound", "alsoIn" }`
  (guide `rules`).
- `opinions`: the founder's opinions on the funds of the last answer that were not sent yet (see below). FundPath takes them
  first, then charges the new funds.
- Each fund comes with `fundId`, `name`, `type`, `hq`, `website`, `score` (0–100), `points`, `why` (each field, the value
  that matched and its points) and `dataVerifiedOn` (when FundPath last verified it).
- The answer's `opinions` says which were `taken`, which were `refused` (with `error` and `message`), how many credits come
  back (`creditsBack`) and at what time (`backAt`, 10 minutes after the opinion).
- A fund proposed once is never proposed again. If `more` is false, loosen the mandate with the founder (`save_mandate`) before asking again.

### An opinion

```json
{ "fundId": "801", "verdict": "fits", "reason": "Seed climate fund in Spain, ticket covers a third of our round.", "decision": "pursue",
  "sources": [{ "url": "https://northwind.vc/about", "on": "2026-12-14", "what": "Stage and ticket" }],
  "corrections": [{ "field": "ticket", "cardSays": "up to €1.5M", "sourceSays": "€0.5–5M", "url": "https://northwind.vc/about" }] }
```

- `verdict`: `fits`, `partly` or `no_fit`, against the founder's mandate (their round and what they need).
- `reason`: one sentence of at least four words on why. Empty or repeated reasons are refused.
- `sources`: required. What you checked outside the card (the fund's website or a news item): `url`, `on` (the day it was published or you read it) and `what`. An opinion without one is refused: check the fund first.
- `corrections`: where the card was wrong or old, one item per fact (`field`, `cardSays`, `sourceSays`, `url`).
- `decision`: `pursue` or `drop`. A pursued fund gets news (`get_updates`); a dropped one is never proposed again.
- Only for a fund FundPath proposed to this company. The first opinion on a fund gives its credit back; a later one updates
  the opinion but gives nothing.

### `get_fund`

The card of a fund FundPath proposed to this company: `type`, `hq`, `website`, `stages`, `sectors`, `geography`,
`investsAbroad`, `ticket` (`minEur`, `maxEur`, `words`), `thesis`, `description`, `status`, `lastInvestment`, `roles` (leads or
follows), `dataVerifiedOn`, and `waysIn`:

- `forms`: the fund's own forms for founders;
- `addresses`: the addresses the fund publishes, with their `kind` (pitch, general…) and the page they are on;
- `contactPage` and `linkedinPage`;
- `whatTheyAsk`: how the fund says founders should approach it, in its own words, with the page (or null);
- `checkedOn`: when these ways in were collected.

The card names no person. Find the right person on the fund's own team page (skill `warm-path-finder`).

### `contribute`: a step of the history

Only if the founder joined the collective (`fundpath/consent.md`), never asked again before each step, only what happened, with the date it happened, and only for a fund
FundPath proposed. It earns no credits. Kinds: `contacted`, `replied`, `deck_sent`, `meeting`, `nda`, `data_room`,
`due_diligence`, `committed`, `passed` (the fund said no; its reason in `text`), `let_go` (the founder let it go without a
no; their reason in `text`: it moves to Passed and leaves the funds in play). Never put people's names, email text, the deck or
the terms in `text`. A wrong step is withdrawn with `withdraw_step`.

### Test mode and `record_test_message`

When an answer carries `testMode`, the account is in test mode: nothing may reach a real fund. Read `guide testing`. Every
message to a fund goes by email to `testMode.inbox`, subject `testMode.subjectPrefix` + the subject, starting with the
"SIMULATED MESSAGE" block and the fund's card (and the way in it would have used); a reply from that inbox naming a fund is that
fund's answer. Record each simulated message, sent (`direction: out`) and received (`direction: in`), with
`record_test_message` (`fundId`, `direction`, `channel`, `subject`, `text`, `on`). Outside test mode it is refused.

### `dashboard_link`: the founder's dashboard

When the founder asks to see their dashboard. FundPath emails a sign-in link to the company's verified address, never to
you: it works once, for 30 minutes, and opens a private page on FundPath with the last request's scoring table and rules,
the funds proposed with their points and opinions, the pipeline from the shared history (each next step and its date) and
the credits. The page updates by itself. Tell the founder where the link went; at most 5 links an hour (`limit`).

### `my_data` and `forget_history`

`my_data` shows the founder everything FundPath holds on the company: the company and the founder, the keys (by prefix), the
funds proposed, the opinions, the steps, the funds they had already talked to, and the credits. `forget_history` (with
`confirm: true`, only on the founder's explicit request) deletes the steps, the opinions' reasons and the funds they had
already talked to (which could then be proposed). FundPath keeps which funds were proposed, so none comes twice, and the
credits ledger. To close the account, the founder writes to the FundPath team.

## When something fails

Every answer carries `error` and `message`. Tell the founder the message in plain words.

| `error` | What to do |
| --- | --- |
| `key` | No key, or a wrong one: run the `fundpath-connect` skill |
| `not_invited` | FundPath is by invitation, to one email: register with the exact address the invitation reached; without one, or if it expired, the founder asks the FundPath team |
| `credits` | The balance is used up: send the opinions on the funds already received; their credits come back 10 minutes later |
| `limit` | Today's limit is used up: wait until tomorrow (UTC) |
| `rate` | Too many calls this minute, only before the company is registered: wait a minute, or register |
| `table` | The scoring table has no usable field: check the values with `get_values` |
| `contacts` | Leads asked for before the founder said which funds they already talked to: ask them, then `share_previous_contacts` (the funds, or `none: true` only if they said none) |
| `mandate` | No mandate saved yet: build it with the founder and save it with `save_mandate` (or there is none to keep) |
| `no_email` | FundPath has no verified email for this company, so the dashboard link can't be sent: the founder asks the FundPath team |
| `not_proposed` | That fund was not proposed to this company: only proposed funds have a card, an opinion or a history |
| `funds` | `share_previous_contacts` got no fund with a name: send each fund's name, or `none: true` |
| `none` | `none: true`, but FundPath already holds funds the founder talked to: send more with `funds`; `my_data` lists them |
| `paused` | FundPath has paused its API: try again later |
