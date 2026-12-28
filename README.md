# Build log

Your AI writes down what you build, then shows you what's worth posting.

I used to write my posts from scratch but found myself struggling to come up with anything after spending hours building. So now, my AI writes down what I build while I work, and I take ideas from those notes. This is the free version, so you can set up yours.

The full guide is at [obitodontmiss.com/resources/build-log](https://www.obitodontmiss.com/resources/build-log/).

## Set it up in Claude Code

Paste this in:

```
Set up the build log from https://github.com/ObitoDontMiss/build-log on my computer.
Download the files, read setup.md and follow it.
Don't overwrite anything I already have. Ask me first.
```

Answer its questions, then start a new session. From there:

- Work as normal. Claude logs each piece of work when you finish it. If it forgets, type `/log-work`.
- Type `/find-ideas` once a week.
- Type `/first-draft` when you pick an idea.

## Already set it up? Get the newest version

Paste this into Claude Code:

```
Update my build log from https://github.com/ObitoDontMiss/build-log.
Download the files, read update.md and follow it.
Show me what's new before you change anything. Leave my log, my ideas and my answers alone.
```

It shows you what's new and waits for your yes. Your log, your ideas and your answers stay as they are.

## Use it with Gemini, ChatGPT or Claude chat

1. When you finish a piece of work, paste [browser/log-prompt.md](browser/log-prompt.md) into the same chat. Save the answer in one document.
2. Once a week, paste [browser/ideas-prompt.md](browser/ideas-prompt.md) into a new chat with your entries under it.

## What's in here

| File | What it does |
|---|---|
| [setup.md](setup.md) | The steps Claude follows to set everything up |
| [update.md](update.md) | The steps Claude follows to bring in a newer version |
| [rule.md](rule.md) | Tells Claude to log finished work without being asked |
| [skills/log-work](skills/log-work/SKILL.md) | Writes one entry in your log |
| [skills/find-ideas](skills/find-ideas/SKILL.md) | Finds the ideas in your log |
| [skills/first-draft](skills/first-draft/SKILL.md) | Turns one idea into a first draft |
| [build-log](build-log) | Your profile and your list of ideas, empty until you fill them in |
| [browser](browser) | The two prompts for AI you use in a browser |

## Your work stays with you

The log is a folder called `build-log` on your own computer. Claude reads it to help you, so never put passwords or keys in a chat. To stop using it, ask Claude to remove the Build log rule and the three skills.

Free to use and change, under the [MIT licence](LICENSE). By Leslie Odiaka, [@ObitoDontMiss](https://x.com/ObitoDontMiss).
