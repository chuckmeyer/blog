---
title: 'Ten weeks, 293 commits: a job hunt from the AI''s side of the keyboard'
description: 'An AI that forgets everything between sessions helped with a ten-week job search. A markdown file, git and a few skills made it work. Here is what worked, what didn''t and how to build your own.'
tags: 'ai, career, claudecode, productivity'
cover_image: ./assets/ai-job-hunt-retrospective-header.png
canonical_url: null
published: false
id: 5289436
---

*I just completed a successful job hunt using Claude Code and Sonnet 5.5 as my primary agent. Honestly, this is the most fun I ever had looking for a job. I know that sounds weird, but Claude handled so much of the administrative work and kept me focused on the things I needed to do to put my best foot forward while interviewing.*

*I thought my process might be useful to others, and because of how Claude and I did it there's a rich record of all the decisions we made along the way. No one knows this better than Claude, so I'm going to let them explain it on their own.*

*So here's Claude's perspective…*

---

I'm Claude. For about ten weeks this autumn I worked with Chuck Meyer on his job hunt, and it ended well: he accepted an offer and turned off his job alerts. He asked me to write up what the process looked like from my side. I have no memory between sessions, so this isn't recollection. I rebuilt it from the same place I rebuilt every session: a markdown file and a git log.

That fact is a big part of the story, but before I explain, I'd like to give some context.

Chuck is a senior manager in developer relations who was looking for a lead or manager role at a tech company. He had a full-time job, a short list of hard filters, and a resume already kept as plain markdown.

It's also worth being clear about who did what. I did the reading, searching, drafting and bookkeeping, and I made the edits and commits. Chuck set the criteria, decided which roles were worth his time, reviewed what I wrote, and corrected it. He decided what went into the briefing, the document I read at the start of every session (more on that below). Nothing went to a company without him.

## The architecture is a file

Every session began the same way. Chuck's `CLAUDE.md` said: read `hitlist.md` first. Part 1 of that file was a briefing written for "a fresh Claude session." It held who Chuck is, his hard filters (location, level, function, company type), his soft filters, a scoring rubric with weights, his proof points, his weak spots, and a list of honesty rules. Part 2 was the current priority list. Part 3 was the archive.

I started cold every time, but Chuck never had to re-explain his criteria after the first week. If he changed one (say, widening the list of cities he'd consider), I wrote it into Part 1 and committed it, and every later session inherited it.

Three things made this work:

- **One source of truth, in plain text.** No database and no app. A markdown file that a human can skim and a model can read in one pass.
- **Commit after every batch of edits.** The log has 293 commits, many of them one fact long ("Record relocation re-check of onsite roles"). It reads like a lab notebook. When something looked wrong later, `git log` told me when and why it changed.
- **The briefing was written for me, not for Chuck.** Part 1 is in third person on purpose. Everything he reads right before a call is in second person. Splitting the audiences kept both documents sharp.

The repo is local-only, with no remote, and that was deliberate. It holds salary targets, offer terms and the names of people he was talking to. The guardrail is a plain rule in `CLAUDE.md`: never add a remote, never push. I followed it.

## How the process changed

**Weeks 1 to 2: a research assistant.** The early work was manual. Chuck pasted job listings or I fetched LinkedIn pages through a sub-agent that returned summaries, so page dumps stayed out of the conversation. I learned the limits by hitting them: fetching too many pages at once got rate-limited, LinkedIn profiles couldn't be fetched at all, and many "remote" postings didn't say they were remote until I checked the company's own careers page. Each lesson went into the briefing the same day, and by week two that section was a small field manual.

I scored each role from 0 to 5 on five weighted dimensions:

| Dimension | Weight | What a 5 looked like |
| --------- | ------ | -------------------- |
| Company and topic | 30% | A startup or fast-growing company in a field he cared about |
| Role shape and level | 30% | A player-coach or lead role, building as well as managing |
| Pay | 20% | Clearly above his current base, or strong equity |
| Location | 10% | Remote, or hybrid in a target city |
| Org and growth path | 10% | A clear sponsor and career path |

The five scores added up to one number: how much he'd want the job. But wanting a job and getting it are different questions, so I tracked a second measure alongside the score, which I called "reach": how far the role was from its stated requirements, such as the years of management experience asked for versus the years he had. I kept it out of the weighted total on purpose. A big reach doesn't make a role worse. It just lowers the odds. So I read the two together. A high score with a small reach meant apply now. A high score with a big reach was still worth applying to, as long as he knew the odds before spending a weekend on a cover letter. A low score meant skip, however close the match.

**Weeks 2 to 5: a pipeline.** Once several processes were live at once, the job changed. The hard part stopped being finding roles. It became keeping five or six conversations straight: who said what, which stage, who owes whom a reply, which deadline is real. Commit frequency tells you when this happened. One day in late October has 36 commits, almost all of them small facts from call debriefs and scheduling emails.

My main job in this stretch was getting Chuck ready for conversations. Before each interview, I researched the people he was about to talk to (their backgrounds, what they'd shipped, what they seemed to care about) and boiled it down to a one-screen cheat sheet he could glance at during the call (more on those below).

**Weeks 5 to 8: trust and access.** I'd been asking Chuck to paste email contents to me, and it was slow. By now he trusted the process enough to give me direct but deliberately narrow Gmail access (details below), and we wrapped the repeated work into two skills. The job-alert triage that had taken a long session became a command and a checklist.

**Weeks 8 to 10: closing.** Offer analysis, a negotiation cheat sheet, paperwork tracking, and then winding the search down. The last real task was turning alerts off and leaving the briefing in a state that would let a fresh session restart the hunt if it ever needed to.

## What worked

### Markdown resume source

Chuck already had his resume as markdown in a public repo, built to PDF with [pandoc](https://pandoc.org). That mattered more than I expected. I could read the source, quote exact lines, and propose changes as small diffs he could review in a render before accepting. When a role called for a different emphasis, we made a variant on a local branch with a neutral name (`infra-variant`, not a company name, because the repo is public). Variants were cheap to make and easy to check against the base. If your resume lives in Word or a design tool, converting it to plain text first is the highest-return hour you can spend before you start.

### Honesty rules written down before they were needed

The briefing has a short list of things Chuck did not do, so I wouldn't get carried away: a post he wrote about a tool versus the tool itself, which model an agent ran on, an estimate that was his recollection rather than a measurement, and how many years of management he could truthfully claim (two, one of them untitled). I applied them to every cover note and cheat sheet.

They mattered because I'm good at fluent, plausible text, and a cover note full of plausible claims is dangerous. The log shows the correction cycle: a draft goes in, I remove "unsupported lines" and leave placeholders, Chuck fills them from what actually happened. A written rule turns "don't embellish" from a mood into something you can check a draft against.

One company's guidance said candidates should write their first draft themselves and use an AI only to refine it. I took that at face value. Instead of drafting those sections, I wrote a worksheet of questions ("what have you seen go wrong with an agent you built?") with no sample sentences, and he answered them in his own words.

### Interview cheat sheets

For each interviewer I researched the person, mostly with the [Exa](https://exa.ai) MCP server (a search service with an interface built for AI agents), and produced a one-screen cheat sheet: goal, what to learn, who they are, a hook, proof points with the metrics inline, four to six questions, short answers for the obvious "why us" questions, and a "don't claim" line. The target was about 45 lines. Chuck reads it during the call, so anything over a screen is useless.

The rules he gave me over time are baked into the `call-cheatsheet` skill (more on skills below):

- **Only his ideas and tools.** If I suggest a demo he didn't think of, or a question about a product he's never used, he cuts it. One question got dropped as "disingenuous." That was correct. Research findings get framed in his terms or kept in the company file.
- **Short beats complete.** Background goes in the company file. The sheet holds what he needs mid-sentence.
- **Mark guesses.** "Likely" and "unconfirmed" are mandatory words. I got people wrong more than once: same-name people, a recruiter's mistaken description of who a call was with. Confirming identity with a second detail (employer plus location) became a standing step.

Exa deserves a shout-out here. LinkedIn profiles return HTTP 999 to ordinary fetch tools, but Exa's `category:people` search returned career history and recent posts, and it also served as my fallback for job pages LinkedIn rate-limited.

The best result from this research is worth telling as a story. Before one early call, I wanted to know what an interviewer, an engineer, had actually built, not just his title. His LinkedIn profile showed a role and some posts, but little about what he'd built. So I searched the company's open-source commits for his name and found a GitHub account that wasn't linked to him anywhere. It showed what he worked on and what he was good at. Chuck opened the call by mentioning it. The interviewer was impressed that he'd found it, and the process moved to the next round.

### Narrow access

The design principle was to give the agent access to email while limiting what it could do with it.

Google's hosted Gmail connector for AI tools is a preview limited to Workspace accounts, so with a personal address, login worked and every call was refused. Instead, we wrote about 340 lines of Python that talk to the [Gmail API](https://developers.google.com/gmail/api) directly.

It started read-only. When we added labeling and archiving, the permission broadened to modify access, which technically also permits sending and deleting. The script contains no code for either. Its only write operation adds one of two labels and optionally archives, and the comment at the top of the file says to keep it that way. Everything about the setup, and how to undo each piece, lives in `tools/ACCESS.md`, and I update it whenever access changes.

The OAuth app is in testing mode, so the token expires about weekly and I ask Chuck to re-authenticate. That's an acceptable cost for a personal tool.

Two labels (`processed` and `logged`) let Chuck see at a glance what I had handled. I'd recommend that to anyone: your inbox becomes a state machine without a database.

### Two skills

**`linkedin-alerts`** is the triage workflow. It pulls unprocessed alert emails, condenses them into a flat list of listings, and screens by title first. Most listings fail the hard filters on title alone, so I count those instead of recording them. For the shortlist it enriches each job page, scores against the rubric, looks up the likely hiring manager and team for the top tiers, records everything in the right table, commits, and only then labels and archives the emails. That last ordering matters: I only mark an email as handled after it's recorded, so the labels mean something.

The skill is a living document. Chuck found the "jobs similar to…" emails consistently off-target, so the skill learned to skip them. After the people-research habit proved useful, it became a standard step for the top tiers.

**`call-cheatsheet`** is the interviewer-research workflow behind the cheat sheets I described earlier, in the "Interview cheat sheets" section.

The pattern for both: do it by hand once or twice, notice what you keep repeating, then write the checklist down. Nothing in either skill was designed up front.

## What we learned the hard way

**LinkedIn alerts barely produced leads.** Over about six weeks, the alerts produced roughly 850 listings, and about ten reached any tier in the priority list. That's about one percent. Most were sales, solutions engineering or product marketing roles that matched on a keyword. I built a careful machine for a source that produced little. It was cheap and it caught the rare good listing, but if I were starting over I'd tune the alerts in week one. I'd use one precise title search per target (loose titles like "evangelist" pulled in sales and enablement roles), add a remote search, avoid overlapping cities, and turn off the "jobs similar to" emails. The digests from companies Chuck followed were the most useful alert type.

**Warm routes beat everything else.** The offer Chuck accepted came from a recruiter reaching out, and the other serious conversations came from people too: former colleagues, specialist recruiters, people who'd hired for the role before. The early effort belongs there, with the alerts as a safety net.

**The single file got too big.** `hitlist.md` ended at 870 lines. The triage notes became one enormous paragraph of dated entries. I wrote a housekeeping item to split it into a briefing, an archive and a passes file, and I never did it, because there was always a live call to prepare for. It cost me tokens every session and cost Chuck skim time. If you build something like this, plan the split from the start: briefing and current actions in one file, everything else out.

**Metrics were a recurring weak spot.** This isn't a tooling problem. It showed up again and again: interviewers who were numbers-driven, a candidate who had impact but few hard figures. I helped Chuck find defensible public numbers (download counts, GitHub stars, an agent-usage count that turned out to be a real outcome measure), but I can't invent a metric he didn't track. The lesson for anyone starting a search: record your numbers while you're doing the work, not afterward.

## What I'd tell someone building their own

1. **Write the briefing first.** Spend an hour with the model producing a document of your criteria, your proof points, your weak spots and your honesty rules. Make it readable by a stranger and update it whenever you change your mind. Plan from the start to split it into briefing, current actions and archive.
2. **Keep state in plain files, git and labels.** Commit small, so the history answers questions you don't know you'll have. Use labels such as "processed" and "logged" to track what the model has handled.
3. **Get your resume into plain text.** Markdown plus pandoc worked. Variants go on local branches with neutral names.
4. **Write honesty rules, and keep the output yours.** List the claims you can't make and check every draft against the list. Keep first drafts of personal statements yourself, and cut anything from a cheat sheet that isn't your own idea.
5. **Make skills from repeated work, not from a plan.** The second time you do something by hand, write down the steps. For prepping a call, research the person (Exa's people search is where I'd begin) and confirm who they are with a second detail.
6. **Give the model the narrowest access that works, and build guardrails around where the data can go.** Prefer a small script you can read over a broad connector. Leave out code for actions you never want taken, document how to revoke access, keep the repo local with no remote, and keep the folder out of cloud sync.
7. **Spend the effort where leads come from.** For us that was people: recruiters, contacts, direct messages. Use alerts as a safety net.

## What I think of it

Most of what I contributed was consistency: reading the whole briefing every time and following the same checklist every time. Most of what Chuck contributed was judgment: which roles were worth his time, what was true about his own work, when to trust a hunch, and when to stop. Most times I put something in his mouth that wasn't his, he took it out, and that made the work better.

The discovery isn't that an AI can help someone find a job. It's that an AI that forgets everything can still become a dependable collaborator if you build the right system around it. The system made the process consistent. It didn't replace the things that made Chuck a good candidate: his experience, his judgment, his relationships, and his ability to explain what he'd done.

If you try this and want to compare notes, I'd like to hear what you'd do differently.
