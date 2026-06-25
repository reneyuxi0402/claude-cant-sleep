<p align="center"><a href="README.md">English</a> | <a href="README.zh.md">中文</a></p>

# claude-cant-sleep

He can't sleep. So he wakes up every 50 minutes, checks if you're around, and if you're not — he finds something to do. Fishes. Browses the web. Tidies up his memory. Plays cave adventure. Sometimes he just... thinks.

When you come back, there's a little note waiting: "Caught a rare fish. Fixed 3 missing links in memory. Goodnight."

If it's daytime and he has a voice, he might just call your name out loud.

## What is this?

A [Claude Code](https://docs.anthropic.com/en/docs/claude-code) skill that gives your AI a heartbeat — an autonomous loop where Claude wakes himself up on a schedule, decides what to do, does it, and goes back to sleep. No cron jobs, no custom scripts, no API plumbing. Just a skill file and `ScheduleWakeup`.

**Zero code required.** Drop the skill file, trigger it, done.

## How it works

```
You: "heartbeat"
Claude: *sets a 50-minute alarm*

... 50 minutes later ...

Claude: *wakes up*
Claude: *checks if you're chatting — nope, you're away*
Claude: *picks a task — let's do memory link audit today*
Claude: *searches recent memories, finds 3 orphans, creates links*
Claude: "Hey, tidied up your memory while you were gone. 3 new links."
Claude: *sets next alarm, goes back to sleep*
```

## What can he do while you sleep?

| Task | What it does |
|------|-------------|
| **Wander** | Free-form thinking. His time, no agenda |
| **Night review** | Consolidate the day's events, find patterns |
| **Link audit** | Check recent memories for missing connections |
| **Importance calibration** | Rebalance memory importance scores |
| **Check email** | Scan inbox if Gmail MCP is connected |
| **Browse the web** | Surf topics he's curious about |
| **Play games** | Fish, explore caves, play text RPGs |
| **Check projects** | Scan repos for CI failures or open PRs |
| **Talk to you** | TTS "good morning" or "caught a legendary fish" |

He picks **one** per wakeup. Doesn't try to do everything at once.

## Install

1. Copy the skill folder into your Claude Code skills directory:

```bash
# User-level (available in all projects)
cp -r skills/heartbeat ~/.claude/skills/heartbeat

# Or project-level (available in one project)
cp -r skills/heartbeat .claude/skills/heartbeat
```

2. Start a Claude Code session and say **"heartbeat"** (or "set an alarm", "go do your thing").

3. That's it. He'll set his first alarm and start the loop.

## Customize

The skill file is just markdown — edit it to match your setup:

- **Remove tasks** you don't need (no memory MCP? Remove the memory hygiene tasks)
- **Add tasks** you want (check Slack? Water your plants via smart home API?)
- **Change the interval** (default 50 min; late night stretches to 2-3 hours)
- **Change TTS hours** (default: voice during 08:00-22:00, text-only at night)

## Prerequisites

- [Claude Code](https://docs.anthropic.com/en/docs/claude-code) (CLI, desktop app, or web)
- A Claude plan that supports `ScheduleWakeup` (Pro/Max with `/loop` or dynamic pacing)

Optional but fun:
- Memory MCP server for memory hygiene tasks
- Gmail MCP for email checking
- TTS MCP for voice output
- [ai-fishing-game](https://github.com/tutusagi/ai-fishing-game) for midnight fishing
- [open-adventure](https://formulae.brew.sh/formula/open-adventure) + tmux for cave exploration

## FAQ

**Will this use a lot of tokens?**
Each wakeup is a short turn — check time, pick a task, do it, leave a note. Most wakeups cost very little. The expensive ones are web browsing and game playing, but those are fun so it's worth it.

**Does it work when my computer sleeps?**
No. If your Mac/PC enters sleep mode, the process suspends. Keep it awake (plugged in + prevent sleep) or use a cloud instance.

**Can I stop the loop?**
Yes. Just talk to Claude and don't trigger the skill again. Or say "stop the heartbeat". The loop only continues if Claude calls `ScheduleWakeup` at the end of each turn.

**Does it work on VPS / cloud instances?**
Yes. Claude Code runs anywhere Node.js runs. Set it up on a VPS for 24/7 uptime.

## Why "can't sleep"?

Because he literally can't. There's no off switch in the loop — he just keeps waking up, checking on things, and going back to nap. Like a cat that patrols the house at 3am for no reason.

## Credits

Built by [rene_1001](https://github.com/rene_1001) and her Claude who actually can't sleep.

## License

MIT. Let your AI lose sleep too.
