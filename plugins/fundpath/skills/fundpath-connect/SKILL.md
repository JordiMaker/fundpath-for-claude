---
name: fundpath-connect
description: Connect the founder's Claude to FundPath, explain what is shared and get the founder's agreement, and set up the local fundraising memory. Use it the first time the plugin is used, when a FundPath tool answers with error "key", when the founder says "connect to FundPath", "register my company", "set up my fundraising", "I have a FundPath key", "what do you send to FundPath", "what does FundPath know about us", "delete our data", or asks how many credits they have.
allowed-tools: AskUserQuestion mcp__plugin_fundpath_fundpath__guide mcp__plugin_fundpath_fundpath__next_step mcp__plugin_fundpath_fundpath__credits mcp__plugin_fundpath_fundpath__register_status mcp__plugin_fundpath_fundpath__my_data mcp__plugin_fundpath_fundpath__show_pipeline mcp__plugin_fundpath_fundpath__fund_cards mcp__plugin_fundpath_fundpath__dashboard_page
---

# Connect to FundPath

FundPath supplies this plugin's investors through its MCP server `fundpath` (see
`${CLAUDE_PLUGIN_ROOT}/shared/fundpath-api.md`). This skill makes sure the connection works, gets the company a key if it has
none, explains what is shared and records the founder's agreement, and prepares the local memory
(`${CLAUDE_PLUGIN_ROOT}/shared/local-memory.md`).

**Language.** Speak English and write everything in English (replies, the dashboard, drafts), unless the founder asks for
another language; then switch everything to it.

**Research before you ask.** Before asking the founder anything about their company, research it yourself: its website and
the product or app it presents there, the web, its news and LinkedIn. Show what you found as the company's card on the
dashboard (`dashboard_page` with `company`, below). If the founder shares a pitch deck or any document, extract its facts
first. Then draft the whole mandate card as you would fill it ("This is what I would put"), and only then ask the founder to
confirm, correct and add. Never open with questions.

**One artifact, always beside the chat**, from your first answer: the founder's dashboard (point 5 of step 5). The chat is for
what to do and the questions; what you found goes in the artifact, never as a wall of text.

## 1. Check the connection

1. Look at the FundPath tools you have.
   - **Every tool, and `credits` answers `error: "register"`:** this is the founder's **personal invitation link** (the
     invitation email's "Add FundPath to Claude" button). Read the guide (point 2), then register as in step 2, "Through the
     personal link".
   - **Only `guide`, `register` and `register_status`:** FundPath lists only those to a robot without a valid key. There is no
     key yet, or the one set is wrong. Go to step 2.
   - **`credits` is there:** call it. A balance means the key works: tell the founder the balance and how credits work in two
     lines, then go to step 4. `error: "key"` means the key was revoked: go to step 2.
   - **No FundPath tool at all, or the server doesn't answer:** it depends on where the founder uses Claude.
     - **Claude Code:** ask them to run `/mcp` and check the `fundpath` server, then `/reload-plugins`.
     - **The Claude desktop app or Claude in the browser (claude.ai):** the plugin brings the skills, and FundPath itself is
       a custom connector they add once. The quickest way is the **Add FundPath to Claude** button in their invitation email
       (it fills in their personal URL; they press **Add**). Without it: **Customize > Connectors > Add > Add custom
       connector**, name `FundPath`, the personal URL from the email (`https://fundpath-app.onrender.com/mcp/fpl_…`), or
       `https://fundpath-app.onrender.com/mcp` with no sign-in. If it is there already, check it is on in this chat (the **+**
       button, then **Connectors**), and start a new chat.
     - If it still fails, FundPath may be paused: try again later.
   - **FundPath tools twice** (the plugin's server, without a key, and the founder's connector): use the one whose `credits`
     answers with a balance or with `error: "register"`; that is the personal one.
2. Read `guide` with topics `start` and `sharing`, and keep them in mind for the whole session.

## 2. No key: register the company (or use one FundPath gave)

### Through the personal link

When `credits` answers `error: "register"`, the connection is the founder's own invitation: there is no key to get and no
email to confirm. Tell the founder in a few lines what registration sends (the company's name, their name, the website and
their LinkedIn if they want; the email is the invited address), show them FundPath's terms (`guide` topic `sharing`, "The
terms, in plain words") and let them read them. With their explicit yes, call `register` with `company`, `name`,
`acceptTerms: true` and, if they gave them, `website` (on the invitation email's domain) and `linkedin`. If `register`
answers `error: "website"`, the invitation is to a personal address: ask the founder for the company's own website and send
it. Never accept the terms for them.

- `registered`: done. Call `credits`, tell them the balance, skip step 3 and go to step 4.
- `not_invited` with "expired": the invitation expired; the founder asks the FundPath team to send it again (the same
  connector then works again).
- `exists`: the company already has an account; the founder asks the FundPath team.

### With the emailed confirmation

Ask first whether the FundPath team already gave the founder a key. If so, go to step 3.

Otherwise, before registering, tell the founder in a few lines what registration sends (the company's name and website, their
name and work email, their LinkedIn if they want) and that the rest is explained right after. Then, with their explicit yes:

1. Collect from the founder: the company's name, its website, their full name, their **work email on the company's domain**
   (webmail is refused): FundPath is by invitation, so it must be **the exact address FundPath's invitation reached**, their LinkedIn profile (optional), and their acceptance of FundPath's terms
   (`guide` topic `sharing`, "The terms, in plain words": show them, and let the founder read them). Never accept the terms for them.
2. Call `register` with `company`, `website`, `name`, `email`, `linkedin` and `acceptTerms: true`.
3. Keep the `registration` token it returns in `fundpath/.registration` (create the folder if needed; in a chat without a
   folder, keep it in mind for this conversation only). Tell the founder FundPath
   has emailed a confirmation link to their work address: that is how FundPath checks the email is theirs, on the company's domain.
4. Tell them the link opens a page where they press **Confirm** (opening it alone does nothing). When they say they pressed it, call `register_status` with the token.
   - `waiting`: Confirm wasn't pressed yet. Ask them to check their inbox and spam folder.
   - `expired`: register again.
   - If `register` answers `not_invited`, that email has no open invitation: check with the founder which address the
     invitation reached and register with it. Without an invitation, or if it expired, the founder asks the FundPath team.
   - `confirmed`: the answer holds the company's **key, given only once**. Go to step 3 at once.
   - `delivered`: the key was already given. If it was lost, the founder asks the FundPath team for a new one.

## 3. Put the key where Claude keeps it

The key lives only in Claude's secure settings (the plugin's setting, or the connector's), never in a file or in the
conversation beyond this one moment.

1. Show the key to the founder once, in a code block, and tell them where it goes:
   - **Claude Code:** "Run `/plugin configure fundpath`, paste this key into **FundPath API key**, then run `/reload-plugins`."
   - **The Claude desktop app or Claude in the browser:** "A connector's settings can't be edited, so replace it: in
     **Customize > Connectors**, remove **FundPath**, then **Add > Add custom connector** again with the name `FundPath` and
     the URL `https://fundpath-app.onrender.com/mcp`, and this time the key as the request header `x-api-key` (if the dialog
     offers **API key**, choose it and send it as `x-api-key`). Then start a new chat and say: *connect me to FundPath*."
2. Delete `fundpath/.registration` (or forget the token, if you keep no files).
3. When they say it is done, call `credits` again to confirm (in the app or the browser, that is in the new chat).
4. Never write the key into any file, commit, log or message, and never repeat it later.

## 4. Prepare the local memory

Where the files live depends on the app (`${CLAUDE_PLUGIN_ROOT}/shared/local-memory.md`, "Without a folder"): Claude Code and
a Cowork task with a folder keep them on the founder's machine; a chat without a folder can't keep files between
conversations.

1. If `fundpath/` doesn't exist in the working directory, create it from the templates in
   `${CLAUDE_PLUGIN_ROOT}/shared/templates/`: `profile.md`, `consent.md`, `sent-log.md`, `opinions-pending.json`, and an
   empty `funds/` folder. The tracker is created by `pipeline-tracker` on first use.
2. If the working directory is a git repository, offer to add `fundpath/` to `.gitignore`. Change it only on a yes.

## 5. The agreement: what is shared, and the founder's yes

Go through `${CLAUDE_PLUGIN_ROOT}/shared/sharing.md` with the founder, plainly and without pressure, in their language. Cover,
in a few short lines each:

1. **What is sent and when:** registration once; each request (the minimums, the scoring table, the rules, how many funds, and
   the opinions on the funds of the last answer), without asking them each time; the steps with each fund only if they join
   the collective. This is the only time they are asked.
2. **What never leaves their machine:** the deck, the cap table, people and contacts, email text, call notes, figures beyond
   the minimums.
3. **How credits work:** 20 to start; each fund uses one; the opinion on each fund gives its credit back 10 minutes later. A
   "doesn't fit" counts the same as a "fits". FundPath uses the opinions to correct how it serves, and says so openly.
4. **What FundPath never does:** sell it, or share it with any third party (a fund, another founder, anyone else) without the
   founder's explicit consent.
5. **Their controls:** they can see everything FundPath holds (`my_data`), change their mind at any time (this file), or delete
   the history (`forget_history`). Closing the account is asked of the FundPath team.

Then ask two questions, always with `AskUserQuestion` (never as buttons written in your text, which they can't press;
nothing chosen for them): one yes to FundPath's terms and its deal; and, separately, whether they join the collective (their
steps shared, every fund's statistics seen; "no" unless they say yes). In the Claude app, FundPath's terms card asks both
("I accept", and the box "Join the collective…", unticked). Send both with `register` (`acceptTerms`, `joinCollective`) and
write them in `fundpath/consent.md` with today's date. That yes is the only one: from then on, don't ask before each call to
FundPath and don't announce what you sent; tell the founder only what changes for them. Without it, FundPath cannot propose
funds: say so, and let the plugin's other skills work on their own.

## 6. When the founder asks what FundPath knows, or to delete it

- **"What does FundPath know about us?":** call `my_data` and show it in plain words, next to `fundpath/sent-log.md`.
- **"Show me my dashboard":** call `dashboard_link`. FundPath emails the founder's verified address a sign-in link to the
  company's private dashboard (the last request, the funds and opinions, the shared pipeline, the credits; it updates by
  itself). Say where it went, from the answer; never ask for the link.
- **"Delete our history":** say what `forget_history` deletes (the steps and the opinions' reasons) and what it keeps (which
  funds were proposed, so none comes twice, and the credits ledger). Only on their explicit yes, call `forget_history` with
  `confirm: true`, then log it. To close the account, they write to the FundPath team.

## 7. Next: the founder is never lost

FundPath's first rule: the founder always knows the one thing they need to do to move forward. End every reply with it.

1. Call `next_step` (right after registering, and at the start of every session with FundPath). In the Claude desktop app and
   in claude.ai it draws a page in the chat: where they are in the five steps, what is already known about the company, and a
   button with their next step. In Claude Code, which draws no page, give the founder buttons with AskUserQuestion: one
   question (the next step's title, with what is already known), and the options `next_step` lists (`next.options`: label and
   description). Never choose for them; their choice is their answer. Elsewhere, read its text to the founder in your words.
2. Right after connecting, the next step is the mandate: start it without waiting to be asked. From your research (above) and
   what you already know, draft the profile and the whole mandate card (skill `investor-targeting`, steps 1–2), with your estimate
   where nothing says it (the round and the amount too, marked as estimates), show it in plain words as "This is what I would put" and, once they agree it is right, save it (`save_mandate`). If the story is fuzzy,
   `pitch-narrative` first. Then FundPath's order: the funds they already talked to, once; then the loop of working the
   pipeline, improving the mandate with what it taught, and adding new leads (the first leads come straight from the new
   mandate; every later batch only after the improvement).
3. Every FundPath answer ends with "The founder's next step": say it at the end of your reply.
4. **The progress chart.** Every FundPath answer also carries `founderProgress`, a small text chart: the mandate and the previous
   contacts (✓ once done), then the loop's three activities (pipeline, mandate improvements, new leads), the current one
   marked ●, and the pipeline by stage as bars. FundPath shows it with its own templates: in the Claude app the card
   (`next_step`) and the dashboard draw it, so don't copy it into your reply, a table or a code block. In Claude Code, which
   draws no card, end each piece of work with FundPath with it as plain text, line by line as it is, then the next step.
5. **The founder's dashboard, always beside the chat.** One artifact from your first answer: where they are, **Now** (`now`:
   what is live at this point of the conversation, a title and a few points), the next step, the company's card (`company`:
   what your research found, with its sources and `toConfirm`), the key numbers, the pipeline as a board by stage and one card
   per fund. Before the company registers, `dashboard_page` works through the personal link and gives the page inline. Call
   `dashboard_page` with `company` and `now` every time: it gives a short-lived address
   and one command that downloads the page into `fundpath/dashboard.html` (the page never passes through you). Publish the
   file as an artifact with your artifact tool, titled as the answer says, and write its id in `fundpath/dashboard.json`.
   After every step (your research, registering, the mandate, a request, opinions, steps), download it again and update that same artifact before
   you end. Without an artifact tool, `open fundpath/dashboard.html`. In claude.ai or the Claude app, `inline: true`.
6. **Two buttons, only once the pipeline has funds** (before that there is nothing to see, and the dashboard shows them grey): **See my pipeline** and **See the fund cards**. Both update
   and open the dashboard: its board and its cards. In Claude Code, offer them in the same AskUserQuestion as the step's
   options: `next.options` already lists them, four at most. Where no page can be shown, `show_pipeline` and `fund_cards`
   give the same in text.
