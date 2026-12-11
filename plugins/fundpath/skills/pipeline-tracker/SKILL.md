---
name: pipeline-tracker
description: Run a fundraise like a sales pipeline — track every investor conversation, its stage, the next action, and follow-up timing in a simple file-based CRM on the founder's machine, and, if the founder agreed, keep each fund's relationship history in FundPath so it survives a new laptop and a co-founder's Claude sees the same pipeline. Use when a founder says "track my fundraising", "set up an investor CRM", "who do I need to follow up with", "update my pipeline", "they replied", "we had a call with <fund>", "<fund> passed", or wants to manage investor outreach and momentum.
allowed-tools: mcp__plugin_fundpath_fundpath__guide mcp__plugin_fundpath_fundpath__get_history mcp__plugin_fundpath_fundpath__get_updates mcp__plugin_fundpath_fundpath__show_pipeline mcp__plugin_fundpath_fundpath__fund_cards mcp__plugin_fundpath_fundpath__dashboard_page
---

# Fundraising pipeline tracker

A raise is a sales process, and the founder is running it against time. Momentum is everything: a tight, parallel process
creates urgency; a slow, serial one leaks energy and signals weakness. This skill sets up and maintains a **simple file-based
CRM** so nothing falls through and the founder always knows the next action. With the founder's yes, each step with a fund
FundPath proposed is also recorded in FundPath as that fund's **relationship history**.

Read `shared/references/outreach-ethics.md` — follow-up discipline here must stay on the right side of
persistent-vs-pestering. Read `fundpath/consent.md` (did they join the collective?) before recording a step in FundPath.

**FundPath's method is the rulebook.** Call `guide` with topic `pipeline` when you set the pipeline up and before every
update, and follow it. It is FundPath's way of building and running a raise's pipeline: what goes in, the stages, the way in,
the next step and when, how to write, and what to record. It lives on FundPath's server, so it is always current. Where this
skill and the guide differ, the guide wins.

## Set it up (first run)

1. Read `guide pipeline` and `guide history`.
2. Ask the founder what the guide's section 1 asks: who signs, the call times they can offer, and how many funds they want in
   play at once. Write it in `fundpath/profile.md`.
3. Create `fundpath/fundraising-pipeline.csv` with the guide's columns (`references/pipeline-template.md` has an example), and
   put in every fund FundPath proposed at **New leads**: those still without an opinion to judge, those with `pursue` to
   contact; dropped ones stay out. The funds the founder already talked to that are still open go in at the stage their
   own file shows, with `Previous contact` in `notes` (skill `investor-targeting`, step 0). Funds the founder brings go in
   with an empty `fund_id`. A tracker that already exists (another name, such as `fundpath/pipeline.csv`, or
   other columns) moves into this file as the guide's section 1 says; ask before deleting the old one.
4. Give each fund a next step and a date from the guide's table, and show the founder the board.

## Pipeline stages

FundPath's stages, the same as the steps of the history: **New leads → Contacted → Replied → Deck sent →
Meeting → NDA signed → Data room → Due diligence → Committed**, or **Passed** at any point. New leads is where every fund
FundPath proposes goes in: first it waits for the founder's opinion; `pursue` keeps it there to contact, `drop` takes it out. A fund only moves forward; it comes back
from Passed only if the fund answers.

## Running it (ongoing)

When the founder gives an update ("had a call with X", "Y passed", "Z asked for the deck"), do what the guide's section 6
says:

1. **Update the row and the timeline**: move the stage, set `last_event`, add the dated line to `fundpath/funds/<fundId>.md`.
2. **Set the next step and its date** from the guide's table. A fund between Contacted and Committed always has one.
3. **Record it in FundPath** (see below), if the fund came from FundPath and the founder agreed.
4. **Surface what's due**: overdue, today, this week. Draft them via `cold-email` or `warm-intro` if asked, by the guide's
   writing rules.
5. **Watch the funnel**: counts by stage. When the funds in play fall below the founder's number, offer to ask FundPath for
   more (`investor-targeting`, with the opinions on the funds already received).
6. **The progress chart**: FundPath's `founderProgress` (in every answer) is drawn on FundPath's card and the dashboard where
   the app draws them; only where it draws none (Claude Code), end with it as plain text, line by line as it is, then the next
   step.

## The two buttons

Both update and open the founder's dashboard, kept as one artifact beside the chat (`dashboard_page`, skill `fundpath-connect`
section 7): its board and its cards. Update it after every change you record. In the chat, or where no page can be shown:

- **See my pipeline**: draw the board by stage from `fundpath/fundraising-pipeline.csv`, each fund with its next step and its
  date; call `show_pipeline` for FundPath's side (the funds it proposed, the opinions, the shared steps) and add any fund the
  local file is missing. Without a local file (a new machine, a co-founder), `show_pipeline` is the board.
- **See the fund cards**: call `fund_cards` (all the funds in play, or the `fundIds` the founder names) and show one card per
  fund: who they are, why they fit, the founder's opinion, the timeline, the next step and the ways in, plus what
  `fundpath/funds/<fundId>.md` adds (people found, messages, notes). Never send those local notes to FundPath.

## The relationship history in FundPath

Only for a fund FundPath proposed, only if the founder joined the collective (`fundpath/consent.md`), and only what happened,
with the date it happened. Don't ask before each step: that was agreed once, at registration.

| What happened | `contribute` kind |
|---|---|
| The first message went out (by any way in) | `contacted` (`text`: the way in — the fund's form, its address, an introduction) |
| The fund answered | `replied` |
| The deck went to the fund | `deck_sent` |
| A call or meeting took place | `meeting` |
| NDA signed · data room opened · due diligence started | `nda` · `data_room` · `due_diligence` |
| A term sheet or a commitment | `committed` |
| The fund said no | `passed` (`text`: its reason, in its own words if it gave one) |
| The founder lets the fund go without a no | `let_go` (`text`: the founder's reason, e.g. "no answer after three messages") |

1. Call `contribute` with `kind`, `fundId`, `on` (YYYY-MM-DD, the day it happened) and `text` when the table asks for it.
   Never put people's names, email text, the deck or the terms in it. It earns no credits.
2. Don't announce it: tell the founder the fund's new stage and its next step, not what went to FundPath. Write the step in
   the row's **In FundPath** column and log it in `fundpath/sent-log.md`.
3. A wrong step: with the founder, call `withdraw_step` with its `id` (from `get_history`), then record the right one.
4. **Reading it back:** `get_history` (all funds, or one `fundId`) gives each fund's opinion, its steps, its last step and the
   days since. Use it to rebuild the tracker on a new machine, to check the state before a follow-up, or when a co-founder's
   Claude takes over. The local tracker stays the fuller record (notes, people, next actions).
5. **The founder's dashboard:** once steps are shared, their private dashboard on FundPath shows this pipeline with each
   next step and its date (skill `fundpath-connect`, "Show me my dashboard"). It updates by itself after each `contribute`.
6. **News:** `get_updates` (free) tells what changed on the funds the founder pursues (a new fund, new ways in, a status
   change such as "not investing"). Fold it into the row's notes and the next action.

A fund the founder dropped (an opinion with `drop`, skill `investor-research`) never enters the pipeline. A fund the founder
lets go (after the guide's follow-ups, or because it no longer fits) moves to **Passed** with the founder's reason, and leaves
the funds in play: record it as `let_go`, never `passed`, because the fund didn't say no. If the fund answers later, record
`replied` and it comes back into play.

## Momentum coaching (the point of tracking)

- **Run in parallel, not serial.** Batch outreach so meetings cluster — multiple interested investors at once creates real
  (not fake) urgency and better terms.
- **Mind the follow-up cadence.** Persistent = two value-adding follow-ups, then stop (per the `cold-email` sequence).
  Pestering = more. The tracker enforces the gap, not just the nudge.
- **Log every pass and why.** Five passes for the same reason = a pitch or targeting problem to fix, not just bad luck
  (`outreach-diagnosis`).
- **Keep top-of-funnel full** until you have committed term sheets. A thin pipeline tempts founders to over-chase one
  lukewarm investor.

## Output

- On setup: the tracker file, created and explained.
- On update: confirm what changed (and what was recorded in FundPath), then a short **"due now / due this week"** action list
  and the current **funnel counts**.
- Never invent investor names or activity to fill the tracker — it holds only what the founder reports, what FundPath proposed,
  or what was researched (with sources) in `investor-research`.
