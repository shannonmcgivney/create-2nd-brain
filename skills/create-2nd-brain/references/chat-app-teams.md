# Chat-app teams: Grok Bot and OpenMausBot

Some owners want their AI team to look like a group chat: each teammate is a contact they text a job to, from their phone. Two products do that. Checked 2026-12-05. Recheck before recommending, because these move fast.

| | Grok Bot (xAI) | OpenMausBot |
|---|---|---|
| What it is | A roster of bots on one shared cloud computer | An open-source desktop app (Mac, Windows, Ubuntu) where each chat is a real agent running Claude Code, Codex or Grok Build on your machine |
| Models | Grok only | Your own Claude, ChatGPT/Codex or Grok login; API keys optional |
| Cost | SuperGrok or Cursor plan | The app is free (Apache 2.0). Your AI subscription still applies. Optional extras cost money: Boat cloud computers (paid after a trial), Composio for connected apps (its own account), voice keys |
| Data | xAI's cloud | Local, in `~/.openmausbot`. Usage data and a daily check-in are **on by default**; Settings → Privacy → "Off the grid" turns them off |
| Safety | Approval cards | Asks before risky actions; control of your own computer is opt-in |
| Source | github.com/milind-soni/OpenMausBot (about 30.6K stars, active, sponsored by Boat and ModelGo). The `enterprise/` folder is source-available under its own license, so not all of it is open source |

## How to use this in a team build
- The brain, the teammates (skills) and the schedules from SKILL.md stay the same. A chat app only changes **where the owner talks to the team**.
- Suggest OpenMausBot only when the owner wants a phone-chat feel, already pays for Claude or ChatGPT, and is comfortable installing a desktop app. Point them to the official download on GitHub. Links passed around in comment threads can lead anywhere.
- Turn on "Off the grid" for anyone handling client data, and don't connect Composio or a cloud computer until a teammate needs it.
