# What the founder shares with FundPath, and how they agree

The founder always knows what leaves their machine, why, and how to stop it. Explain it plainly, without pressure, in the
founder's language. Their answers live in `fundpath/consent.md`; read it before every call that sends something. The guide's
topic `sharing` is the server's current version of this page and wins if they differ.

## What is sent, and when

| What | When | Why |
| --- | --- | --- |
| The company and the founder: name, website, the founder's name and work email (and LinkedIn, if they give it) | once, at registration | to give the company its key |
| The mandate: the minimums (round, amount, revenue status, ARR, technology readiness, country), the scoring table and the rules | once it is built, and after each loop when the founder improves it; only after they have seen it and said yes | so FundPath looks for the right funds on their behalf |
| The funds the founder already talked to: each one's name, website, status (open, passed, no reply), when, and a few words on where it stands; never people, emails or messages | once, after the mandate and before the first leads, and when the founder adds some; only with their yes | so FundPath never proposes them |
| The request: how many funds (the mandate as saved, or a new one), and the opinions on the funds of the last answer | each time funds are asked for, after the founder has seen it and said yes | to choose the funds; the opinions give the credits back |
| The rest of the history: the steps with each fund and their dates (contacted, replied, meeting…) | only with a separate yes | a pipeline that survives a new laptop and that a co-founder's Claude can read, and news on the funds pursued |

## What never leaves the founder's machine

The deck, the cap table, people and contacts (the founder's and the funds'), email text, call notes, figures beyond the
minimums, and anything else not in the table above. FundPath's server drops any field outside a request's list, so nothing
extra is kept even if it were sent.

## Why FundPath asks for opinions

The request costs FundPath nothing, so the founder pays nothing. Credits only set the pace, and the opinion on each fund pays
for the next one. FundPath uses the opinions, in aggregate, to correct how it serves: where its rules, its scoring or a fund's
record miss what founders need. Say this openly. An honest "doesn't fit" is as useful as a "fits", and gives the credit back
just the same.

## What FundPath never does

FundPath never sells what the founder shares, and never shares it with any third party (a fund, another founder, anyone
else) without the founder's explicit consent. No founder and no fund ever sees another company's history.

## The founder's controls

- **See:** `my_data` shows everything FundPath holds on the company. `dashboard_link` emails the founder's verified address a
  sign-in link to the company's private dashboard on FundPath (the last request, the funds and opinions, the shared pipeline,
  the credits). Only that founder can open it; the FundPath team can look at it to help them.
- **Change their mind:** update `fundpath/consent.md`; from then on, the skills follow it.
- **Delete the history:** `forget_history`, only on their explicit request. It also deletes the funds they had already
  talked to, which could then be proposed. FundPath keeps which funds were proposed (so none
  comes twice) and the credits ledger. To close the account, they write to the FundPath team.

## How to tell the founder what was sent

- **Before each request:** show it in plain words and wait for the yes. For example: "This is what we'll send FundPath: Seed,
  €2M, no revenue yet, TRL 6, Spain; the scoring table and rules below; 10 funds; and our opinions on the 8 funds of the last
  answer (5 fit, 2 partly, 1 doesn't). Go ahead?"
- **After each call that carries company data:** one line. "Sent to FundPath: the request and 8 opinions. 10 funds came back;
  8 credits return in 10 minutes." Or "Recorded in FundPath: Northwind Ventures, contacted, 2026-12-02."
- Log the call in `fundpath/sent-log.md`.
