# FundPath for Claude Code

A small, **honest** toolkit for founder-led fundraising, built as Claude Code Skills, with
[FundPath](https://fundpath-app.onrender.com)'s investor database as step one.

It is a fork of [fundraising-skills](https://github.com/oncesylvia/fundraising-skills) by oncesylvia (MIT), with one change
at its heart: to choose funds, your Claude doesn't search the web. It builds a **request** to FundPath by FundPath's rules,
shows it to you, and FundPath answers with the funds that fit your round best, each with why. The rest of the toolkit stays
as the original: the story, the right person, warm paths, warm intros, cold email, calls, the pipeline. And, if you agree,
FundPath keeps the history of your relationship with each fund.

## The fundraising funnel → which skill helps

```
  ⓪ Sharpen      ① Find & qualify          ② Find the person      ③ Reach out            ④ Run it
 ┌────────────┐ ┌───────────────────────┐ ┌───────────────────┐ ┌──────────────────────┐ ┌──────────────────┐
 │ pitch-     │→│ investor-targeting    │→│ warm-path-finder  │→│ warm-intro (best)    │→│ pipeline-tracker │
 │ narrative  │ │ (FundPath) +          │ │ which human +     │ │ cold-email (no path) │ │ track + follow up│
 └────────────┘ │ investor-research     │ │ who can intro me  │ │ cold-call (on calls) │ │ (+ FundPath      │
                └───────────────────────┘ └───────────────────┘ └──────────────────────┘ │  history)        │
                                                                                         └──────────────────┘
```

A **warm intro beats the best cold email** — if a path exists, start there.

## Install

The plugin is free and open. Using FundPath is by invitation, to one work email:
[ask for an invitation](https://fundpath-app.onrender.com/join), and the FundPath team reviews each request by hand.

**In the Claude desktop app or in your browser (claude.ai), in two clicks:** press **Add FundPath to Claude** in your
invitation email, then **Add** in the dialog Claude opens (your personal address is filled in). In a new chat, say "connect me
to FundPath": your Claude explains what is shared and the terms and registers your company, with no key to copy and no email
to confirm. Without the button: Customize > Connectors > Add > Add custom connector, name `FundPath`, the personal address
from your email (`https://fundpath-app.onrender.com/mcp/fpl_…`). On Team or Enterprise, your Owner may need to add it.

The skills below come with the plugin (a paid Claude plan): Customize > Plugins > Add > Add marketplace,
`JordiMaker/fundpath-for-claude`, then add **FundPath**. In the desktop app, use Cowork with a folder for your fundraising, so
Claude keeps its notes there.

**In Claude Code:**

```
/plugin marketplace add JordiMaker/fundpath-for-claude
/plugin install fundpath@amplitude-partners
```

When it asks for your **FundPath API key**, paste the personal code from your invitation email (`fpl_…`), then say "connect
to FundPath": the `fundpath-connect` skill registers your company. Without the code, the skill registers it by the emailed
confirmation and gives you a key once, which you paste with `/plugin configure fundpath` and `/reload-plugins`. The key lives
only in the plugin's secure setting.

Then just talk to Claude naturally — "help me with my pitch", "find investors for our seed", "research this fund", "my friend
can intro me to <fund>", "write to them", "they replied", "show my pipeline" — and the matching skill triggers.

## Skills

| Skill | Use it when… | What you get |
|---|---|---|
| **[fundpath-connect](skills/fundpath-connect/SKILL.md)** | First use, or "what do you send to FundPath?" | The connection, your key, what is shared and your yes to it, the local `fundpath/` folder |
| **[pitch-narrative](skills/pitch-narrative/SKILL.md)** | Your story is fuzzy (do this first) | A sharp one-liner, 30-sec elevator pitch, and a 6-beat round narrative the others reuse |
| **[investor-targeting](skills/investor-targeting/SKILL.md)** | "Who should I raise from?" | A request built with you by FundPath's rules, and a tiered (A/B/C) list of the funds FundPath returns, each with why |
| **[investor-research](skills/investor-research/SKILL.md)** | Before reaching out or taking a meeting | A fact-checked profile of one fund, from FundPath's card, its own site and its news, and your opinion of it against your mandate |
| **[warm-path-finder](skills/warm-path-finder/SKILL.md)** | "Who do I actually talk to, and who can intro me?" | The specific partner who owns your deal, + ranked warm paths from your **own authorized data** and public sources |
| **[fundraising-agents](skills/fundraising-agents/SKILL.md)** | Out of your own warm intros | Network-bringing channels — scouts, syndicates, accelerators, operator angels, advisors — with honest vetting |
| **[warm-intro](skills/warm-intro/SKILL.md)** | You have a mutual connection | A forwardable double opt-in intro, the no-pressure ask to your connector, and the etiquette |
| **[cold-email](skills/cold-email/SKILL.md)** | You have a fit but no warm path | A short, personalized email + 2 subject lines + a polite follow-up sequence |
| **[cold-call](skills/cold-call/SKILL.md)** | You have a live or first call | A 30-sec opener, narrative beats, an objection bank, a voicemail script, and a clean closing ask |
| **[pipeline-tracker](skills/pipeline-tracker/SKILL.md)** | Managing the whole raise | FundPath's pipeline method (stages, the way in, the next step and when), a file-based investor CRM, funnel coaching, and, if you agree, each fund's history in FundPath |
| **[outreach-diagnosis](skills/outreach-diagnosis/SKILL.md)** | "I sent a ton and got nothing" | The real bottleneck — targeting / hook / readiness / channel — and an honest call on what to do |

## Principles baked into every skill

1. **No hallucinated investors.** The model does not recommend funds, partners or angels from memory, and does not search the
   web to find funds: every fund comes from FundPath (or is one you already know). Facts about a fund carry their source.
2. **No spray-and-pray.** Every message is to one named person, grounded in something specific and true about them. Truthful
   traction only. See [shared/references/outreach-ethics.md](shared/references/outreach-ethics.md).
3. **You know what is shared, and you agree to it.** See [shared/sharing.md](shared/sharing.md).

## What is shared with FundPath

You say yes once, at registration, and your Claude doesn't ask again before each request.

- **Once, at registration:** your company's name and website, your name and work email.
- **Each request:** the minimums (round, amount, revenue status, ARR, technology readiness, country), the scoring table and
  the rules written with you, how many funds, and your opinions on the funds of the last answer.
- **Only if you join the collective** (a separate box, unticked unless you tick it): the rest of the history — the steps with
  each fund and their dates.
- **Never:** your deck, your cap table, people and contacts, email text, notes, figures beyond the minimums.

FundPath never sells what you share, and never shares it with any third party without your explicit consent. You can see
everything it holds (`my_data`), open your private dashboard on FundPath (ask "show me my dashboard": a sign-in link goes
to your verified email), leave the collective at any time, or delete the history (`forget_history`).

## Credits: free, at a pace

FundPath charges no money. You start with 20 credits; each fund proposed uses one; your opinion on each fund (fits, partly,
doesn't fit — honestly) gives its credit back 10 minutes later. Give your opinions and the credits keep coming back.

## Bilingual: US & China markets (中英双语)

The original's localized Chinese talk tracks and [China-market playbook](shared/references/china-market-playbook.md) are kept:
the outreach skills adapt to whichever market and language you work in. Where FundPath's coverage of a market is thin, the
skills say so rather than filling the gap from memory.

## Credits and license

Based on [fundraising-skills](https://github.com/oncesylvia/fundraising-skills) by oncesylvia — thank you. Changed by
Amplitude Partners: FundPath as step one in `investor-targeting`, FundPath's card and the opinion in `investor-research`, the
FundPath history in `pipeline-tracker`, the new `fundpath-connect`, and a fairer view of paid advisors in
`fundraising-agents`.

MIT — see [LICENSE](LICENSE). Nothing here is legal or financial advice; founders are responsible for their own outreach and
compliance.
