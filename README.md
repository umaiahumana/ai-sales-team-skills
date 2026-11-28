# AI Sales Team: a starter kit (5 skills)
by Loryane Lanne (Lory) · @ahumanaiof

I made this folder for my talk at CASE 2026 in São Paulo ("AI employees: how to build an AI team to sell, serve and operate better").
It's a **starter kit**: the "manual" for a small team of AI sales employees, with templates you fill in with how YOU sell. Free. Copy it, change it, make it yours.

The mental model I teach:
**platform = the office · project = the room · orchestrator = the manager · skill = the manual · .md file = the written instruction · connector (MCP) = the key · artifact = the delivered work**

---

## Who this is for
You sell something (a service, a product, a course) and you answer leads by hand on WhatsApp, email or DMs.
You don't need to code. You need to be able to explain how you sell today, like you'd explain it to an intern.

## How it works in 4 steps
| Step | What you do | Where | Time |
|---|---|---|---|
| 1 | Fill the 3 files in `base/` with how YOU sell today | Any text editor | the longest part |
| 2 | Edit `CLAUDE.md` (company name, tone, what the AI never does alone) | Any text editor | 5 min |
| 3 | Create a Project and load the files | Claude or ChatGPT | 5 min |
| 4 | Connect your keys and test with 5 old leads | Gmail, Calendar, Sheets or Notion | 5 min |

## Have this ready
- [ ] Your price list (the real one)
- [ ] The 5 questions customers always ask
- [ ] How you decide if a lead is hot or cold
- [ ] 5 real old leads to test with (not a live customer)

## Mini glossary
- **Skill:** the manual for one task. You write it once and the AI doesn't forget. A prompt you write every time.
- **Orchestrator:** the AI "manager". It doesn't do everything, it decides which skill works at each moment.
- **Connector / MCP:** the key that lets the AI open your apps. Without a connector, AI only talks. With one, it works.
- **Artifact:** the finished thing the AI hands you (a draft, a proposal, a lead dashboard).

---

## Step 1 · Fill `base/`
Write like you're explaining to an intern. **If an intern wouldn't get it, the AI won't either.**
- `base/how-we-sell.md`: your real sales process, with the exceptions ("when the client says X, I do Y").
- `base/faq.md`: questions the way customers write them, answers the way you'd answer.
- `base/price-list.md`: the only place where prices live.

✅ It worked if: someone who never sold for you could read the 3 files and answer a lead.

## Step 2 · Edit `CLAUDE.md`
Change the company name, the tone of voice, the value above which a human takes over, and the "never" list.

## Step 3 · Load it
**Claude:** create a Project, paste `CLAUDE.md` into the project instructions, upload the `base/` folder. In Settings > Skills, upload each folder in `skills/` as a skill, one zip per folder. To make the zip: on Mac, right-click the folder (for example `skills/qualify`) > Compress; on Windows, right-click > Send to > Compressed folder; in a terminal, `cd skills && zip -r qualify.zip qualify`.
**ChatGPT:** create a Project, paste `CLAUDE.md` into the instructions, upload `base/` and the five `SKILL.md` files as project files.

⚠️ If your screen looks different: menus change all the time. Look for "Project", "Instructions" and "Skills" or "Files". The idea stays the same.

## Step 4 · Connect and test
Connect only the keys you use (Gmail, Google Calendar, Google Sheets or Notion).
**Always start in "ask for approval" mode.** Nothing goes out without you.
Test with 5 real old leads before you use it with a live customer.

📋 Text to copy (first test):
```
New lead. Here is the first message they sent: [paste].
Run the team: qualify, decide the next step, and show me every draft before sending anything.
```

## The team
| Skill | Does | Never does alone |
|---|---|---|
| qualify | finds pain, budget and timing | talk price outside the list |
| proposals | builds a proposal from the price list | give a discount |
| calendar | suggests and books a meeting | book without the lead confirming |
| follow-up | reminds and wakes up quiet leads | insist more than 3 times |
| crm-logger | logs everything in your sheet or CRM | delete a record |

## If something goes wrong
- **The AI made up a price or a promise:** the answer wasn't in `base/`. Add it there. AI doesn't learn what you didn't document.
- **It sounds like a robot:** add 3 real messages you sent to customers in `base/how-we-sell.md` as tone examples.
- **It sent something without asking:** turn approval mode back on in the connector. Keep it on until the tests are over.

## Golden rule
Start with ONE skill working (`qualify`). Then add the others.
Every week, read 10 conversations and fix the manual.

## Next steps
- Add a skill for after-sales (onboarding, reviews).
- Ask the orchestrator for a lead dashboard (hot, warm, cold) as an artifact.

## License
MIT (see `LICENSE`). Free to use and adapt. A credit to @ahumanaiof is appreciated, never required.
