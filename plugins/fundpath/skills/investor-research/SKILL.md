---
name: investor-research
description: Deep-dive due diligence on a single investor FundPath proposed, before a founder reaches out or takes a meeting, ending in the founder's opinion of the fund against their mandate (fits, partly, no fit; pursue or drop). Use when a founder says "research <fund/partner>", "tell me about <investor>", "should we pursue <fund>", "should I take money from <fund>", "what's <partner>'s thesis", is prepping for an investor call, or after new proposals arrive. Starts from FundPath's card, then the fund's own site and news — sourced, never invented.
allowed-tools: mcp__plugin_fundpath_fundpath__guide mcp__plugin_fundpath_fundpath__get_fund mcp__plugin_fundpath_fundpath__fund_cards
---

# Investor research (single-firm diligence)

Before a founder spends a warm intro or sits in a meeting, they should know who they're talking to. This skill builds a
**fact-checked profile of one investor** — so the founder targets the right partner, references the right deals, avoids
conflicts, and walks in able to ask sharp questions. Fundraising is two-way diligence; a founder who's done their homework is
taken more seriously. It ends with the founder's **opinion** of the fund against their mandate, which goes back to FundPath.

Read `shared/references/outreach-ethics.md` and `guide` with topic `judging` first (FundPath's current method; its verdict
rules win over this summary). Same prime directive as `investor-targeting`: **research and cite, never fabricate.** Theses,
partners and activity change constantly — anything stated must come from FundPath's card or a live `WebSearch`/`WebFetch`
in this session, with a source link and a confidence flag.

## Where to start: FundPath's card

1. Call `get_fund` with the `fundId` (free, for a fund FundPath proposed). It gives the fund's type, HQ, stages, sectors,
   geography, ticket, thesis, status, last investment, whether it leads or follows, and its public ways in (forms, the
   addresses it publishes, what it asks founders to do). Note `dataVerifiedOn`: data older than 90 days must be checked on the
   fund's own site.
2. Read why FundPath proposed it in `fundpath/funds/<fundId>.md`, and the founder's history with it.
3. Then complete and check the card on the **fund's own site** and its **news of the last 12 months** (see
   `references/free-data-sources.md`): thesis in their own words, recent deals, team page, how they want to be contacted,
   any sign it stopped investing.

A fund the founder brought themselves has no FundPath card: research it from its own site and the press, and it takes no
opinion in FundPath.

## What to produce

A one-page profile with these sections, written into `fundpath/funds/<fundId>.md`. If a section can't be verified, say
"couldn't verify" rather than guessing.

1. **Snapshot** — firm/angel, fund size (if known), stage focus, typical check, sectors, geography. Source each (FundPath's card
   counts as a source, with its date).
2. **Thesis** — what they say they invest in, in their own words (quote their site/posts/podcasts). Distinguish stated thesis
   from revealed thesis (what their recent checks actually show).
3. **Recent activity (last ~12 months)** — representative recent investments, especially any in the founder's space. *Are they
   actively deploying?* A fund that hasn't led a deal in a year is a different conversation. (See
   `references/diligence-checklist.md`.)
4. **The right partner** — which specific person to target and why (they lead in this sector, wrote a relevant post, sit on a
   relevant board). Partner fit matters more than firm fit — you're pitching a person. FundPath's card names no person: find
   them on the fund's own team page. (To go deep on pinpointing the person *and* finding a warm path to them, use the
   **`warm-path-finder`** skill.)
5. **Portfolio fit & conflicts** — analogous wins that build appetite, and any **direct competitor** in their portfolio
   (usually a hard blocker; flag it).
6. **How they decide** — partnership process, speed, check/ownership targets, whether they lead or follow, board involvement —
   whatever is publicly known.
7. **Reputation / founder-friendliness** — signals from public founder references, their content, how they behave in
   downturns. Flag both green and red. Be fair: report what's sourced, label opinion as opinion.
8. **Contact path** — how they want to be approached (FundPath's `waysIn`: their form, the address they publish, what they
   ask founders to do, word for word), and whether a warm path likely exists.
9. **Smart questions to ask them** — 4–6 specific questions that show the founder did the work and surface whether this
   investor is right for *them* (reserve, follow-on behavior, where they add value, recent exits/markups).

## Method

- Start at **FundPath's card**, then the **firm's own site**: team, portfolio, thesis, "how we invest", submit page. The
  fund's own site is the source of truth when they differ.
- Cross-check **recent deals** via Crunchbase free pages, SEC Form D, and press (TechCrunch, Axios Pro Rata, Strictly VC,
  Term Sheet). In China: IT桔子 / 企查查 / 36氪 (see `shared/references/china-market-playbook.md`).
- Read the **target partner's** public footprint: their posts, podcasts, talks, their portfolio board seats.
- For **founder-friendliness**, look for public founder commentary, the partner's own writing, and how the firm is discussed
  — but weight verifiable facts over vibes, and never repeat unsourced gossip as fact.

## Two-way diligence reminder

Coach the founder that diligence runs both ways. Taking the wrong investor's money is worse than missing one — board dynamics,
reserves for follow-on, and behavior in a hard quarter all matter. The "smart questions" section is how they diligence the
investor back, politely.

## The opinion, with the founder

End every profile with the founder's opinion of the fund **against their mandate** (their round and what they need):

- **verdict**: `fits` (a stated or shown appetite for the company's focus, round or geography, and no significant friction),
  `partly` (plausible, but one key fact is missing or one doubt must be cleared), or `no_fit` (no alignment, or a stated
  constraint that makes it unworkable: an excluded sector or country, a round it never does, a competitor in its portfolio,
  not investing now);
- **reason**: one sentence on why, against the mandate;
- **decision**: `pursue` or `drop`.

Propose it; the founder decides. Then:

1. Write it in `fundpath/funds/<fundId>.md` ("The opinion", sent: pending) and update the fund's row in the tracker (tier,
   stage `Passed` with "dropped by the founder" for a drop).
2. If the founder agreed to send opinions (`fundpath/consent.md`), add it to `fundpath/opinions-pending.json` as
   `{ "fundId", "verdict", "reason", "decision" }`. It goes with the next request (`investor-targeting`). If the founder wants
   it sent now, or isn't asking for more funds, send the pending opinions with `give_opinions` after showing them, tell the
   founder in one line what was sent and when the credits come back, and log it in `fundpath/sent-log.md`.
3. An honest `no_fit` is as useful as a `fits`, and gives the credit back just the same. Never shade an opinion to please
   anyone.

## Output format

- The one-page profile above (sourced, with confidence flags).
- A 3-line **TL;DR**: are they a fit, who to target, what's the contact path.
- The **opinion** (verdict, reason, decision) and whether it was sent or is pending.
- A **verify-before-you-go** note: re-check recent activity and the partner's current focus right before the meeting — these
  go stale fastest.

## Refuse / push back when

- Asked to state a thesis or recent deal "from knowledge" without FundPath's card or a search.
- Asked to repeat unsourced negative gossip about a person — stick to sourced, fair signals.
- The user wants a yes/no "are they good" — reframe to "good *for you*, on these sourced dimensions," and let the founder
  judge.
- Asked to send FundPath anything beyond the opinion: no people's names, no notes, no documents.
