---
name: investor-targeting
description: Build a tiered, stage- and sector-fit list of investors for a founder's raise from FundPath's investor database. Builds the founder's mandate by FundPath's rules (the round's minimums, a scoring table, the rules) and saves it on their yes, tiers the funds FundPath returns, and, before each new batch of leads, improves the mandate with what the pipeline taught. Use when a founder asks "who should I raise from", "find investors for my startup", "which funds invest in <sector> at <stage>", "give me more funds", or wants to build or qualify a fundraising target list. Never invents firms or partners, and never searches the web for funds — every fund comes from FundPath.
allowed-tools: mcp__plugin_fundpath_fundpath__guide mcp__plugin_fundpath_fundpath__credits mcp__plugin_fundpath_fundpath__get_values
---

# Investor targeting, with FundPath as step one

Help a founder build a **tiered target list** of investors that actually fit their stage, sector, geography and check size.
The funds come from FundPath's investor database, never from memory and never from a web search: the founder's Claude learns
FundPath's rules and valuation system from its API, builds a **request** with the founder, and FundPath answers with the funds
that fit best, each with why. A wrong or invented name wastes the founder's scarcest resource (warm intros and credibility),
so the prime directive stays: **never fabricate.**

Read first: `shared/references/outreach-ethics.md`, `${CLAUDE_PLUGIN_ROOT}/shared/fundpath-api.md`,
`${CLAUDE_PLUGIN_ROOT}/shared/sharing.md`, and the founder's `fundpath/profile.md` and `fundpath/consent.md`. No key yet, or
no `consent.md`? Run `fundpath-connect` first.

## The hard rule on hallucination

You do **not** have a reliable investor database in your weights. FundPath does. Therefore:

- **Every fund on the list comes from a FundPath proposal** (`get_proposals`). A fund the founder already knows may be added
  only as theirs, marked "known to the founder"; FundPath has no card for it.
- **Do not search the web to find funds**, and do not "complete" FundPath's list from memory. Other ways of finding funds may
  come later; for now FundPath is step one.
- If FundPath returns few funds, say so and change the request with the founder. A short true list beats a long fabricated one.

## Step 1 — Profile the raise: draft first, ask after

Never open with questions. First do the work, then show it, then ask:

- **Research the company yourself**: its website and the product or app it presents there, the web, its news and LinkedIn.
- **Read what the founder shares**: a pitch deck, a one-pager, a financial model or any document. Extract its facts first; they
  win over what you found on the web.
- **Draft `fundpath/profile.md` and the whole mandate card** (Step 2: the minimums, the scoring table and the rules), every
  field filled, each with where it comes from or marked as your estimate.
- **Show it as "This is what I would put"**, the result and not the method: in the chat, five lines at most (the round, the
  sectors, the markets, the investor types you will look for and who is left out), in plain words; the whole card goes on the
  dashboard artifact (`dashboard_page`), without points.
- **Only then ask** the founder to confirm and correct, with at most three questions about facts they know, the one that
  changes the results most first. Ask about a field only when nothing you read gives even an estimate.

The profile covers:

1. **One-liner**: what you do, for whom, the wedge.
2. **Stage & round**: pre-seed / seed / Series A / Series B+ (or FOAK, a first-of-a-kind plant, or project finance); how much you're raising (in euros); how much is committed. (See
   `references/stage-map.md` for what each stage means for targeting.)
3. **Sector / category** + business model. See `references/sector-taxonomy.md`.
4. **Geography**: where you're based, where you can take money from, your target markets.
5. **Traction**: revenue status and ARR, technology readiness (TRL), the 1–2 metrics that make you fundable now. This drives
   *who* is a fit: a fund's check size and risk appetite must match your stage.
6. **Constraints**: strategic investors to court or avoid, competitors (the same product for the same customers), values
   requirements.

Then fill the profile's **Minimums for FundPath**: `round`, `amountEur`, `revenueStatus`, `arrEur`, `trl`, `country`. These six
facts are all FundPath receives about the company; a fact left empty only switches off the rule that needs it.

## Step 2 — Build the mandate by FundPath's rules, and save it

The mandate is what FundPath looks for on the founder's behalf: the minimums, the scoring table and the rules. It comes first,
before the funds the founder already talked to, and FundPath keeps it, so each request for leads only says how many. The first
leads come straight from it; every later batch only after Step 7, the improvement.

1. Read `guide` with topics `scoring` and `rules` (and `credits` the first time): they are FundPath's current instructions,
   with examples, and they win over this summary.
2. Call `get_values` (free) for the values FundPath's funds use per filter. Use only those values, written exactly as listed.
3. Draft, from the profile (never ask the founder to fill the table: you draft it, they correct it):
   - **the scoring table** (how FundPath values funds for this company): investor type, stage, investment focus, geography,
     ticket (euro thresholds on the maximum ticket) and thesis (terms), each with its ideal and similar values and their points,
     and a one-line why per field;
   - **the rules** (who cannot take part in this round): investor types, stages and far sectors ruled out, competitors, the
     minimum ticket as a share of the round, each with its reason.
4. Tell the founder in plain words which investors you will look for and which you will leave out, and change it as they
   ask. Never show the scoring table or the points unless they ask for them.
5. Once they agree it is right, call `save_mandate` with `minimums`, `scoringTable` and `rules` (free), save the same to
   `fundpath/request.json`, and log it in `fundpath/sent-log.md`. Their permission to send it was given at registration:
   don't ask again, and don't announce the save.

## Step 3 — The funds the founder already talked to (once, after the mandate and before the first leads)

FundPath must never propose a fund the founder has already approached. Once the mandate is saved and before the first leads
(and whenever `next_step` asks for it), ask the founder which funds they already talked to:

1. **A pipeline file** (a spreadsheet, a CSV, a CRM export): read it on their machine. For each fund take only its name,
   website, status (`open`, `passed` or `no_reply`), when, and a few words on where it stands. Never people's names, emails
   or messages.
2. **No file:** ask them to name the funds, or say there are none.
3. Call `share_previous_contacts` with `funds` and `source` (the file's name), or `none: true`, without asking again (their
   permission was given at registration). Log it in `fundpath/sent-log.md`; tell the founder only what changes for them (the
   open ones are in their pipeline).
4. Put the ones still `open` in the tracker (skill `pipeline-tracker`) at the stage the file shows (Contacted if unknown),
   with `Previous contact` in `notes` and the `fundId` FundPath matched, if any; their steps stay local. The others stay out
   of play.

## Step 4 — New leads

0. Not the first leads? The mandate must be improved first (Step 7): what the pipeline taught since the last leads. FundPath
   answers `error: "mandate_review"` until it is saved (or kept, `keep: true`).
1. Call `credits` for the balance and today's limit.
2. Read `fundpath/opinions-pending.json`: the opinions on funds of the last answer that were agreed with the founder (skill
   `investor-research`) and not sent yet. If funds of the last answer have no opinion yet, suggest judging them first: each
   opinion gives a credit back 10 minutes later.
3. **No yes before sending** (`shared/sharing.md`: permission once, at registration). Ask for 5 to 10 funds the founder will
   actually look at soon (`next_step` gives the default). Nothing else about the company is sent.
4. Call `get_proposals` with `count` and `opinions`: FundPath uses the saved mandate. (A request may still bring `minimums`,
   `scoringTable` and `rules`; then it becomes the mandate as sent.)
5. Read the answer's `opinions`: move the `taken` ones out of `opinions-pending.json` and mark them sent in each
   `funds/<fundId>.md`; tell the founder about any `refused` one and fix it with them.
6. Don't announce what was sent. Tell the founder what changes for them ("10 new funds are in your pipeline at New leads;
   8 credits come back at 10:42"), and log the call in `fundpath/sent-log.md`.
7. If no fund comes back, or `more` is false, say so and loosen the mandate with the founder (Step 7) before asking again.
   `error: "credits"`: the opinions on the funds already received bring credits back 10 minutes later.

## Step 5 — Qualify and tier

For each fund that came back:

1. Create `fundpath/funds/<fundId>.md` from `${CLAUDE_PLUGIN_ROOT}/shared/templates/fund.md`, with what the proposal gave:
   name, type, HQ, website, score, the `why` (each field, the value that matched, its points) and `dataVerifiedOn`.
2. Give it a provisional tier from FundPath's `why`:
   - **Tier A (high conviction, lead with these)**: strong on thesis, stage and ticket; the way in is checked next.
   - **Tier B (good fit, second wave)**: solid fit, weaker on one axis.
   - **Tier C (worth watching / opportunistic)**: plausible, partial fit.
3. **Every fund proposed goes into the tracker at once** (skill `pipeline-tracker`), at stage **New leads**, with its FundPath
   ID and the next step "Judge it with the founder". Do this as soon as `get_proposals` answers, before judging.
4. The opinion decides: with `pursue`, it stays at **New leads**, to contact, with a next step from `guide pipeline`; with `drop`, remove its row
   (the opinion stays in `funds/<fundId>.md`).

Every fund needs an opinion against the founder's mandate (skill `investor-research`) before outreach: it is how the founder
decides, and how the credit comes back.

## Step 5.5 — Sequence the outreach (don't burn your best leads first)

Recommend running outreach in waves: start with a few Tier B firms to pressure-test the pitch and gather objections, refine,
**then** approach Tier A with the sharpened version and your best warm intros. Hand the Tier A targets to `warm-path-finder`,
then `warm-intro` and `cold-email`.

## Step 6 — Deliver

Output a table the founder can paste into the tracker:

| Fund | Tier | Score | Why FundPath proposed it | Stage & check | HQ | Verified on |
|---|---|---|---|---|---|---|

Then add:
- **Credits**: used, and when they come back.
- **Next**: judge the A and B funds one by one with `investor-research`, then work them in the pipeline. Before the next
  leads, improve the mandate with what the pipeline taught (Step 7).
- **Verify-before-send reminder**: re-check each fund's current stage focus and contact preference on its own site right
  before reaching out; data older than 90 days (`dataVerifiedOn`) especially.

## Step 7 — Improve the mandate before each new batch of leads

FundPath's loop is: work the pipeline, improve the mandate with what it taught, add new leads, and back to the pipeline. When
the founder wants more funds in play (not the first time: the new mandate goes straight to the first leads):

1. Read what they taught: the opinions and their reasons, the funds that passed and why, what moved fastest
   (`fundpath/funds/`, the tracker, `get_history`).
2. Propose the changes to the mandate in plain words (a field's values or points, a rule, the round or the amount), each with
   the reason it comes from.
3. Once the founder agrees, call `save_mandate` with the new `minimums`, `scoringTable`, `rules` and `changes` (one line on what
   changed and why), and update `fundpath/request.json`. If it stays as it is, `save_mandate` with `keep: true`.
4. Then the new leads with it (Step 4): `get_proposals` with `count` only.

## Bilingual / China market (中文)

If the founder is raising in the **China market**, read `shared/references/china-market-playbook.md` first. FundPath's
coverage there may be thin: say so plainly rather than filling the gap from memory. The China data sources (IT桔子 / 企查查 /
天眼查 / 36氪 / 投资界) serve `investor-research` to check a fund FundPath proposed.

## Anti-patterns to refuse

- Producing a list "from knowledge", or from a web search, instead of FundPath's proposals.
- Sending FundPath anything beyond the six minimums, the table, the rules (the mandate), the count and the opinions.
- Saving a mandate or sending a request the founder hasn't seen and agreed to.
- Guessing partner email addresses.
- Asking for many more funds than the founder will look at soon, just to lengthen the list.
