# FundPath for your Claude

A Claude Code plugin for founder-led fundraising. Your own Claude chooses investors for your round with
[FundPath](https://fundpath-app.onrender.com)'s fund database and method, and runs your pipeline with you, on your machine.

It is a fork of [fundraising-skills](https://github.com/oncesylvia/fundraising-skills) by oncesylvia (MIT). One change sits at
its heart: to choose funds, your Claude doesn't search the web. It builds a request by FundPath's rules, shows it to you,
and FundPath answers with the funds that fit your round best, each with why. The rest stays as in the original: the story,
the right person, warm paths, warm intros, cold email, calls and the pipeline.

## Getting access

The plugin is free and open. **Using FundPath is by invitation, to one work email.**
[Ask for an invitation](https://fundpath-app.onrender.com/join): the FundPath team reviews each request by hand. Your Claude
then registers your company with the address the invitation reached.

## Install

FundPath works in the Claude desktop app, in Claude in your browser (claude.ai) and in Claude Code. Using it is by invitation,
to one work email: [ask for an invitation](https://fundpath-app.onrender.com/join).

### With your invitation: two clicks (the Claude desktop app or claude.ai)

1. **Press "Add FundPath to Claude"** in your invitation email. Claude opens its "Add custom connector" dialog with your
   personal FundPath address filled in: press **Add**.
2. **In a new chat, say "Connect me to FundPath".** Your Claude explains what is shared and FundPath's terms, then registers
   your company with the address the invitation reached. There is no key to copy and no email to confirm.

If the button doesn't open the dialog: Customize > Connectors > Add > Add custom connector, name `FundPath`, and the personal
address from your email (`https://fundpath-app.onrender.com/mcp/fpl_…`), no sign-in. On a Team or Enterprise plan, your
organisation's Owner may need to add the connector. The address is your own access to FundPath: don't share it.

**Optional, for FundPath's fundraising skills** (a paid Claude plan): Customize > Plugins > Add > Add marketplace, enter
`JordiMaker/fundpath-for-claude`, then add **FundPath**.

In the desktop app, Cowork with a folder for your fundraising works best: Claude keeps its notes there. In a chat, Claude
can't keep files between conversations, so it gives you its files to download; your history with each fund and your dashboard
stay in FundPath.

### In Claude Code

```
/plugin marketplace add JordiMaker/fundpath-for-claude
/plugin install fundpath@amplitude-partners
```

When it asks for your **FundPath API key**, paste the personal code from your invitation email (`fpl_…`), then say "connect
to FundPath": the `fundpath-connect` skill explains what is shared and FundPath's terms, and registers your company. Without
the code, leave the key empty: the skill registers your company by the emailed confirmation and gives you a key once, which
you paste with `/plugin configure fundpath`, then `/reload-plugins`. The key lives only in the plugin's secure setting.

Then talk to Claude naturally: "help me with my pitch", "find investors for our seed", "research this fund", "my friend can
intro me to <fund>", "write to them", "they replied", "show my pipeline".

The plugin's own page: [plugins/fundpath](plugins/fundpath/README.md).

## What changed from the original

| Skill | Change |
| --- | --- |
| investor-targeting | Builds a request by FundPath's rules (minimums, scoring table, rules), shows it to the founder, sends it with the opinions on the last funds, and tiers the funds FundPath returns. No web search for funds. |
| investor-research | Starts from FundPath's card (`get_fund`), then the fund's own site and news; ends with the founder's opinion against the mandate. |
| pipeline-tracker | Builds and runs the pipeline by FundPath's method (stages, the way in, the next step and when), keeps the local CSV, and, with the founder's yes, records each step in FundPath and reads it back. |
| fundraising-agents | A fairer view of paid advisors; the vetting stays. |
| outreach-diagnosis | One optional line: `get_history` to rebuild the funnel. |
| fundpath-connect | New: the connection, the key, what is shared and the founder's yes, the local `fundpath/` folder. |

Unchanged: pitch-narrative, warm-path-finder, warm-intro, cold-email, cold-call, the references, the Chinese talk tracks and
the China playbook.

FundPath's rulebook (credits, scoring, rules, judging, the pipeline, the history and what is shared) lives on its server, read
through the `guide` tool, so the numbers are always current. [plugins/fundpath/shared/fundpath-api.md](plugins/fundpath/shared/fundpath-api.md)
describes the tools, and [plugins/fundpath/shared/sharing.md](plugins/fundpath/shared/sharing.md) explains what is shared.

## What is shared with FundPath

You say yes once, at registration, and your Claude doesn't ask again before each request.

- **Once, at registration:** your company's name and website, your name and work email.
- **Each request:** the round's minimums, the scoring table and rules written with you, how many funds, and your opinions on
  the funds of the last answer.
- **Only if you join the collective** (a separate box, unticked unless you tick it): your steps with each fund, and their dates.
- **Never:** your deck, your cap table, people and contacts, email text, notes, figures beyond the minimums.

FundPath never sells what you share, and never shares it with any third party without your explicit consent.

## Credits

FundPath charges no money. You start with 20 credits. Each fund proposed uses one, and your opinion on that fund gives it back
10 minutes later.

## License

MIT: see [LICENSE](LICENSE). Based on [fundraising-skills](https://github.com/oncesylvia/fundraising-skills) by oncesylvia.
Changed by Amplitude Partners. Nothing here is legal or financial advice; founders are responsible for their own outreach and
compliance.
