---
name: find-ideas
description: Reads the build log and pulls out content ideas that come from real work. Use when I ask for content ideas, or when I type /find-ideas.
---
# Find ideas in my build log

1. Read `~/build-log/about-me.md`, so you know who I'm talking to.
2. Read `~/build-log/ideas.md`. The "Read up to" line at the top says which log entries were already used.
3. Read every newer entry in `~/build-log/log/`. Skip anything marked "Private: yes".
4. Look for the moments people can use: something broke and I fixed it, I changed my mind, a small change made a big difference, or something surprised me.
5. Pick the best ideas, five at most. If only one is good, give me one. If none are good, tell me.

Before you keep an idea, ask: could someone who didn't do this work have written it? If yes, drop it.

Add each new idea to the end of `ideas.md`:

    ## <the idea in one plain sentence>
    - **From:** the date and name of the log entry
    - **The line that sparked it:** copied exactly from the log
    - **Who it helps, and how:** one sentence
    - **What I can show:** the proof from the log, or "nothing yet"
    - **Ask me:** one question that would make it stronger
    - **Status:** new

Then update the "Read up to" line with the date and time of the last entry you read, show me the ideas, and tell me which one you'd post first and why. Never add an idea that's already there.
