# Pipeline tracker template

The columns are FundPath's (`guide pipeline`, section 1). Create the file in the founder's `fundpath/` folder.

## CSV

Save as `fundpath/fundraising-pipeline.csv`:

```csv
fund,fund_id,tier,verdict,stage,way_in,last_event,next_step,due,in_fundpath,notes
Acme Ventures,801,A,fits,Replied,LinkedIn connection to the climate partner,2026-06-18,Send the deck the same way with the call times,2026-06-18,replied 2026-06-18,"Accepted the request; asked about pilots"
Beta Capital,802,B,partly,Contacted,The fund's form for founders,2026-06-17,One short follow-up by the same way,2026-06-24,contacted 2026-06-17,"No reply yet"
Gamma Partners,803,A,fits,New leads,—,2026-06-16,First message to the pitch address,2026-06-18,not shared,"Card asks for a one-line summary"
Delta Climate,804,B,,New leads,—,2026-06-16,Judge it with the founder and send the opinion,2026-06-18,not shared,"Proposed by FundPath; no opinion yet"
Orbit Capital,805,,,Contacted,Their pitch address,2026-05-20,One short follow-up by the same way,2026-06-20,not shared,"Previous contact (from the founder's own tracker)"
Angel: Lee Wong,,A,fits,Meeting,Intro via the founder of Porta,2026-06-15,Thank-you with the next steps,2026-06-16,not shared,"Brought by the founder; stays local"
```

## The fund's timeline

In `fundpath/funds/<fundId>.md`, under "Timeline", one dated line per event:

```markdown
## Timeline

- 2026-06-16 · New leads · opinion fits, pursue
- 2026-06-17 · Contacted · connection request on LinkedIn to the climate partner (note, 186 characters)
- 2026-06-18 · Replied · accepted the request
```

## The board (when the founder asks)

```
NEW LEADS (2)       CONTACTED (1)        REPLIED (1)          MEETING (1)
Gamma Partners      Beta Capital         Acme Ventures        Lee Wong
→ first message     → follow-up          → send the deck      → thank-you
  due 2026-06-18      due 2026-06-24       due today            due 2026-06-16 (overdue)
Delta Climate
→ judge it
  due 2026-06-18
```

Funnel: 2 new leads · 1 contacted · 1 replied · 1 meeting.
