# Setup, for the AI doing the installing

The person who sent you here wants a build log on their computer, so you can write down the work you do together and turn it into content ideas later.

Before you start:

- `~` means their home folder.
- Copy each file exactly as it is in this repo. Download the real files with `git clone` or `curl`, not from a summary of the page.
- If a file is already there, don't overwrite it. Show them what's there and ask.
- Create or change only what's listed here.

Do this in order:

1. Create the folder `~/build-log/log/`.
2. Copy these five files:

   | From this repo | To |
   |---|---|
   | `build-log/about-me.md` | `~/build-log/about-me.md` |
   | `build-log/ideas.md` | `~/build-log/ideas.md` |
   | `skills/log-work/SKILL.md` | `~/.claude/skills/log-work/SKILL.md` |
   | `skills/find-ideas/SKILL.md` | `~/.claude/skills/find-ideas/SKILL.md` |
   | `skills/first-draft/SKILL.md` | `~/.claude/skills/first-draft/SKILL.md` |

3. Add the text in `rule.md` to the end of `~/.claude/CLAUDE.md`. Create that file if it isn't there, and leave everything already in it alone. If the "Build log" rule is already in it, don't add it twice.
4. Ask them the questions in `about-me.md` one at a time, and fill it in with their answers.
5. Delete your downloaded copy of this repo. Then list every file you created or changed, and remind them to start a new session so the skills load.

If you download single files, they are at `https://raw.githubusercontent.com/ObitoDontMiss/build-log/main/` followed by the path in the table.
