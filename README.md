# Create a 2nd Brain: a Claude skill

Say **"create my 2nd brain"** and Claude writes one page that holds what your business sells, to whom, in what voice and with which tools, then sets up your first team of AI teammates that work from it. Each one owns a specialty, works inside the tools you already use, and runs on a schedule where it makes sense. They all share that brain, and you can reach it from your phone. This skill used to be called Build Your AI Team.

**[⬇️ Download create-2nd-brain.zip](https://github.com/shannonmcgivney/create-2nd-brain/releases/latest/download/create-2nd-brain.zip)**

Use this link, not GitHub's green Code button. That button zips the whole repo, which Claude can't upload as a skill.

Most people start with skills by building one here and one there, and none of them talk to each other. This skill starts like a good manager would. Claude reads what it already knows about you (memory, project and brand files, your website, the tools you've connected), asks only about what's missing, and points the team at the biggest problem in your business first. Then it builds 3 to 5 teammates for that problem and recommends which ones should run on their own every day.

## What it does

| Step | What happens |
|---|---|
| **1. Read first** | Claude gathers what it already knows: memory, CLAUDE.md files, brand files, your website, your existing skills and which tools are connected (Notion, Gmail, Google Calendar, Todoist and so on). You correct a ten-line summary. |
| **2. Biggest problem** | "What should we point the team at first?" Then what it costs you today, and what you'd notice in a month if it were fixed. |
| **3. Your tools** | Your task board, calendar, notes app, files, email and pipeline. The team works inside them, so tasks land on *your* board with due dates and nobody starts a new list. |
| **4. What runs on its own** | Claude recommends automations: the pipeline loop for anyone who sells (track every conversation, put each next step on your board with a due date, draft follow-ups when a lead goes quiet, a morning brief), plus sweeps for anything you search for over and over. The pipeline loop is installed ready-made from [Admin Work Sweep](https://github.com/shannonmcgivney/admin-work-sweep), set up from your answers. |
| **5. Design** | 3 to 5 teammates, each owning one specialty (Pipeline, Follow-ups, Chief of staff, Research, Content, Operations...), with a daily run order. You approve the roster before anything is built. |
| **6. Build and check** | The shared brain, each teammate, any sweeps, and a `TEAM.md` roster. A checker makes sure every teammate has a specialty, triggers, a "done means", a never-do list and no secrets in it. |
| **7. Test with real work** | Every teammate runs once on something real so you see the actual output before you rely on it. |
| **8. Turn on the schedules** | Each schedule is created only after you say yes. Teammates start at "drafts only" or "organize and tell me", and only you can promote them. |

## The brain goes with you

Every teammate reads one page about your business first, so you never re-explain it. That page lives where you can reach it from your phone:
- **If you use Notion, Google Docs, Craft or Obsidian**, it's a page there.
- **If you don't**, it goes in a Claude Project, which syncs to the Claude phone app and claude.ai.

A local copy stays on your computer for the scheduled runs.

## Sweeps

A sweep is a teammate that looks for something on a schedule: leads, grants, RFPs, partners, podcasts, press. It scores what it finds against your own definition of a great find, skips anything it has already shown you, and writes a dated digest with a next step for each. Its finds come with links it actually opened, and an empty day is reported as empty. The included `sweep_ledger.py` script handles the memory and the digest, using Python 3 and nothing else.

## Install

**Claude.ai or the Claude app:** download `create-2nd-brain.zip` from the link above (don't unzip it), then go to **Customize → Skills → + Add → Upload skill** and pick the zip. In Claude.ai, the skill hands your teammates back as zips to upload the same way, and the brain goes in a Project. Scheduled automations need Claude Code or the Claude desktop app's Scheduled tasks.

**Claude Code** (best for scheduled teammates and sweeps):

```bash
git clone https://github.com/shannonmcgivney/create-2nd-brain.git
cp -R create-2nd-brain/skills/create-2nd-brain ~/.claude/skills/
```

Or install the folder as a plugin (it has `.claude-plugin/plugin.json`).

## Try it

- "Create my 2nd brain. My biggest problem is that leads go cold because I forget to follow up."
- "I use Notion for everything and Gmail for email. Set up a team that keeps my pipeline current."
- "Build me a sweep that finds small-business grants in Oregon every Monday."

## What it won't do

- Send, post, publish, pay, book meetings with other people or delete anything while it builds your team. Teammates that act on your behalf need your yes each time until you promote them.
- Store passwords, API keys, card or bank numbers, ID numbers or health details in any team file.
- Invent facts about your business, customer quotes or results.
- Read your private email or client files to build a profile. Names, summaries and what you tell it are enough.

## Two extras in the references

- **A Claude Code crew.** One strong model plans, cheaper models do the legwork and a checker signs off. The guide has the setup, the real token costs and when it doesn't pay.
- **Your team in a chat app.** If you'd rather text a teammate a job from your phone, the guide compares two products that do that, with what each costs and what to switch off.

Ask Claude "set up a model crew" or "can I text my AI team?" and it reads the right one.

## Works well with

- [Admin Work Sweep](https://github.com/shannonmcgivney/admin-work-sweep): the pipeline teammate this skill installs. Every afternoon it turns email and meetings into pipeline updates, follow-up drafts and next steps on your to-do list.
- [Self-Improving Claude](https://github.com/shannonmcgivney/self-improving-claude): after a couple of weeks, it finds what your team keeps getting wrong and builds the skills you're missing.
- [AI Brain Map](https://github.com/shannonmcgivney/ai-brain-map): draws your whole team as a 3D map in your brand colors.
- [Human](https://github.com/shannonmcgivney/human-writing): makes sure what your teammates draft sounds like you.

## Teaching notes (for instructors)

A good first build for students who are new to skills. Two moments matter. The first is narrowing "automate everything" down to one problem. The second is watching the pipeline loop run for a week, where every conversation turns into a dated next step without anyone typing it. Have students defend each teammate against the problem before they build it.

By McGivney Media.
