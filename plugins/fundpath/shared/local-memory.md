# The founder's local memory

The FundPath skills keep the raise in a `fundpath/` folder in the founder's working directory, on their machine. Read the
files a step needs before you act, and update them after. FundPath sees only what `shared/sharing.md` lists.

```
fundpath/
  profile.md                the company, the round, the minimums, and who signs the messages
  consent.md                what the founder agreed to send to FundPath, with dates
  request.json              the mandate as saved: minimums, scoringTable, rules
  opinions-pending.json     opinions agreed with the founder and not sent yet (a JSON list)
  funds/<fundId>.md         one file per fund: FundPath's card, the research, the opinion, the ways in, the conversation
  fundraising-pipeline.csv  the tracker (skill pipeline-tracker)
  dashboard.html            the founder's dashboard, downloaded from FundPath (dashboard_page) and shown as an artifact
  dashboard.json            the dashboard artifact's id, so the same one is updated every time
  sent-log.md               every call that sent something to FundPath: date, tool, what was sent, credits
```

Start from the templates in `${CLAUDE_PLUGIN_ROOT}/shared/templates/` the first time (skill `fundpath-connect`).

## Without a folder

Claude Code works in a folder on the founder's machine, and so does a Cowork task in the Claude desktop app once the founder
gives it one: keep `fundpath/` there. A chat (in the browser, or the desktop app's chat) can't keep files from one conversation
to the next, so:

- Suggest Cowork with a folder for the fundraising when they use the desktop app.
- Otherwise, write the files the step changed (the tracker, a fund's file, the sent log) as files the founder downloads, and
  ask them to attach the ones a later step needs; a Claude Project can hold them.
- The shared part needs no files: FundPath's history (`get_history`, with the founder's yes) and their dashboard
  (`dashboard_link`) show the funds, the opinions and the steps.

## Rules

- **Private by default.** If the working directory is a git repository, suggest adding `fundpath/` to `.gitignore`, and ask
  before you change it.
- **No secrets.** Never write the FundPath key, a password or a registration token that is no longer needed into these files.
- **Dates as YYYY-MM-DD.** Every row and every entry carries the date it happened.
- **One source of truth per fact.** The stage of a fund lives in the tracker; its story lives in `funds/<fundId>.md`.
- **Log what leaves.** Each call that sends something to FundPath (`register`, `save_mandate`, `share_previous_contacts`, `get_proposals`,
  `give_opinions`, `contribute`, `withdraw_step`, `forget_history`) gets a line in `sent-log.md` with what was sent and the credits it moved.
  The founder can read exactly what FundPath knows, and `my_data` shows it from FundPath's side.
