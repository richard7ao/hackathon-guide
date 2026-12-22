# Hackathon guide

What I do at a hackathon, in the order I do it, written for someone who has never been to one.

I'm Richard, a founding engineer in London. I went to my first hackathon in April 2026, at Imperial College London, and came second. I kept going, and my profile now says "7x hackathon winner". The list at the bottom has ten of them, with a result only where a public page shows one.

Every tip points at something you can check: a repo, a commit time, a line in a README, or a public page. Commit times are UTC, straight from GitHub. It takes about six minutes to read.

Never been to one? Start at [Step 1](#step-1-understand-the-game) and read down. Got one this weekend? [Step 4](#step-4-build-the-smallest-thing-that-works) has the whole day in one table.

## Who this is for

| You | Read |
|---|---|
| You've never been to a hackathon | all of it, in order |
| You've been to one and didn't finish | Steps 4 and 5 |
| You finished and nobody understood it | Step 6 |

## The six steps

1. [Understand the game](#step-1-understand-the-game)
2. [Find your problem](#step-2-find-your-problem)
3. [Pick your stack](#step-3-pick-your-stack)
4. [Build the smallest thing that works](#step-4-build-the-smallest-thing-that-works)
5. [Put it where a judge can open it](#step-5-put-it-where-a-judge-can-open-it)
6. [Pitch it](#step-6-pitch-it)

Then the [templates](#templates), [my hackathons](#my-hackathons) and a few [questions](#questions-youll-have).

## Step 1: Understand the game

You get a theme and a deadline, you build something, and judges score it. The deadline can be very close. [Semantica](https://github.com/richard7ao/semantica) has 2 hours 16 minutes between its first commit and its last. [BRIDGE](https://github.com/richard7ao/bridge)'s commits run through the night: 96 of them across 19 hours.

**Read the judging criteria before you write any code.** Atlassian's Codegeist 2026 scores five things at 20% each: technology, design, impact, the idea and the presentation ([its page](https://codegeist2026.devpost.com/)). So a fifth of the score is how you explain it. Half-way through Overturn's day there's a commit called "[pitch lines mapped to each judging criterion](https://github.com/richard7ao/hack_computer_use_h_company/commit/55e3951f39)". My [plan template](templates/PLAN.md) starts with the deadline, the rules, the criteria and the tracks.

**Where to find one.** [Devpost](https://devpost.com/hackathons) for online ones. For London, [londonhackathons.com](https://londonhackathons.com) checks Luma, Eventbrite, Meetup and Devpost every morning. On the day I wrote this it listed 39 in the next 90 days.

## Step 2: Find your problem

**Pick a problem you can say in one line.** These are the taglines at the top of three of my READMEs:

- "Stop burning good medicine." ([PharmaBridge](https://github.com/richard7ao/pharmabridge))
- "Every legal AI tells you you're right. We tell you how you'll lose." ([Steelman](https://github.com/richard7ao/Hivelaw_hackathon))
- "An H computer-use agent that fights your health-insurance denial." ([Overturn](https://github.com/richard7ao/hack_computer_use_h_company))

**Boring pain beats clever.** Atlassian, after reviewing entries to its own hackathon: "A well-executed simple idea beats a poorly executed complex one every time" ([their post](https://www.atlassian.com/blog/development/codegeist-2025-forge-app-examples)). Pharmacies throwing away medicine isn't a clever problem. It came second.

**Put a number on it, and say where the number is from.** PharmaBridge's README has three numbers and no sources. Overturn's, seven months later, has four, and the line under them names who published them. Write yours the second way.

**Build for the track you entered.** Tracks often belong to a sponsor. Semantica's README says it was scoped for Neo4j's "Best Use of Graph" track, and has a section called "Why Neo4j".

## Step 3: Pick your stack

**Use the sponsor's tool for the main thing.** BRIDGE runs on Vercel's Workflow Development Kit, at Vercel's hackathon. [CoWoS](https://github.com/richard7ao/Hackathon_Real_World_Hack) finds chip defects with a model trained on imagery labelled in Encord, on the track Encord ran.

**Use what you already know for everything else.** PharmaBridge is Next.js, TypeScript and Tailwind. All three are on the list of what I build with on [my profile](https://github.com/richard7ao).

**Bring a starting point, and say what it was.** [Forkcast](https://github.com/richard7ao/forkcast)'s README ends with a section called "Pre-existing work, and what was built today". The dashboard template existed before. Everything about ads was built on the day. Check the event's rules on this first.

**If you build with a coding agent, give it rules before the day.** Mine are public in [Hackathon_Tools](https://github.com/richard7ao/Hackathon_Tools). The three I'd keep:

- every stage has to build, then pass its tests, before the next one starts
- three failures on the same thing and it stops, writes down what went wrong, and the next session starts fresh
- one commit for each finished stage, never one in the middle

## Step 4: Build the smallest thing that works

**Put the day on one clock.** The first two columns are what I'd aim for at a one-day event, as a share of the time you have. The third is what [Overturn's commits](https://github.com/richard7ao/hack_computer_use_h_company/commits/master) show across 5 hours 33 minutes, counted from the first one.

| By | Have | Overturn, after the first commit |
|---|---|---|
| 10% | the idea in one line, a plan and a demo script | plan and demo screenplay at 0:21 |
| 25% | one path working end to end, with one run saved as a replay | a clean run saved for replay at 1:22 |
| 45% | a README draft: what it is and how to run it | README with the run steps at 2:27 |
| 50% | the pitch, with a line for each judging criterion | pitch lines mapped to the criteria at 2:45 |
| 70% | the demo recorded, even roughly | recording and 60-second edit scripts committed at 3:43 |
| 75% | the demo path run unattended, more than once | four unattended runs written up at 4:00 |
| 90% | README and submission final, links tested | README updated with measured results at 4:57 |
| the last 10% | nothing new | a new feature at 5:25, last commit at 5:33. I used up the slack |

The same plan is in [PLAN.md](templates/PLAN.md), with a second one in days for contests that run for weeks.

**Write the plan before the code.** At my first hackathon the implementation plan went in 2 hours 49 minutes after the first commit. At Overturn in November the design doc went in after 19 minutes and the build plan after 21.

**Write the demo early.** That same Overturn commit, the fourth of 46, is called "add build plan and 60s demo screenplay". Devpost says the same about your script: "Write it before you record, and if you can, before you finish building" ([their guide](https://info.devpost.com/blog/6-tips-for-making-a-hackathon-demo-video)).

**Build one path from start to finish.** PharmaBridge does four things in a row: list surplus stock, find it on a map, record the hand-over, show the totals. It has a commit called "Working version" at 14:07, and the last commit is at 16:28. Get to your own "Working version" first.

**Commit small and often.** PharmaBridge has 39 commits in 7 hours 16 minutes. Overturn has 46 in 5 hours 33 minutes, which averages one every 7 minutes. When something breaks, the version that worked a few minutes ago is still there.

**Fake what isn't the point, and label it.** PharmaBridge runs on mock data. Overturn's insurer portal is simulated, and its README says so in a heading: "The scenario is simulated, the policy is real". Forkcast has a section called "Honesty and limits".

**Change the plan if you have to.** Forkcast has a commit called "v2 plan" 1 hour 43 minutes in. The repo's description still reads "Sealed AI forecasts for food ads, graded by the lunch room". The README now opens "Survival of the fittest for ads".

## Step 5: Put it where a judge can open it

**A link beats a laptop.** BRIDGE's README opens with a live demo link. Steelman's does too. Devpost's advice is the same: "give judges test credentials or a demo mode".

**Have a backup, and rehearse it.** Overturn has a replay: add `?mock=review` and it "replays a captured real run without calling the API". I'd already [saved a run for replay 1 hour 22 minutes in](https://github.com/richard7ao/hack_computer_use_h_company/commit/92497530f1). The switch for it in the page header went in 8 minutes before the last commit, which is later than I'd recommend. Before you're judged, open your replay with the wifi off, and keep a screen recording of a good run on the laptop too.

**Make the README the front door.** PharmaBridge's goes in this order: one line saying what it is, a picture, the problem with numbers, what it does in numbered steps, how to run it. It runs with two commands.

**Draft the README at half-time.** At my first hackathon the README went in with [the last commit of the day](https://github.com/richard7ao/pharmabridge/commit/692e4e1515). At Overturn a README with the numbers, the flow and the run steps [went in after 2 hours 27 minutes](https://github.com/richard7ao/hack_computer_use_h_company/commit/82dbae15cd), more than three hours before the last commit. It was [updated with measured results](https://github.com/richard7ao/hack_computer_use_h_company/commit/ae27b90c58) 37 minutes before the last one.

## Step 6: Pitch it

**Say what it is and who it's for straight away.** Devpost, who host a lot of these: "Within the first 30 seconds, a judge should know what problem you're solving and for whom." Your one line from Step 2 does this.

**Use a shape.** My [demo script template](templates/demo-script.md) has four rows: the product on screen from 0:00 with the problem said over it, the full walkthrough from 0:15, how it's built at 1:45, what's next at 2:15.

**Show the product in the first 10 seconds.** Devpost's test: drag through your video and note when the app first appears. "If it's past 10 seconds, cut." That's why the template's first row is the product and not a title slide.

**Lead with one thing you measured.** Overturn's is "9 min 31 s of agent work, 2 clicks from you." The README says where it came from: one end-to-end run, timed.

## Templates

Four files, adapted from the ones my own hackathon kit copies into every new entry. They're in [`templates/`](templates).

| File | What it's for |
|---|---|
| [PLAN.md](templates/PLAN.md) | The deadline, the rules, the judging criteria, the idea in one line, and two plans: one in shares of a day, one in days for a contest that runs for weeks |
| [feature-map.md](templates/feature-map.md) | One row per screen and feature, with its empty, loading and error states, so nothing on the demo path is half built |
| [demo-script.md](templates/demo-script.md) | The four-row demo: what's on screen and what's said, with the product on screen inside 10 seconds |
| [submission.md](templates/submission.md) | The headings a submission form asks for, so the write-up is drafted before the deadline |

## My hackathons

- **[PharmaBridge](https://github.com/richard7ao/pharmabridge)**, April 2026, National MedTech Foundation Hackathon at Imperial College London. Pharmacies pass surplus medicine to each other instead of destroying it. **2nd place** ([my post](https://www.linkedin.com/posts/richard1ao_pharmabridge-medtech-healthtech-activity-7452000566987079680-YrI7)).
- **[Remdex](https://github.com/richard7ao/MiFIR_Rejection_Remediation_Engine)**, April 2026, Cursor AI Hackathon. Agents that diagnose rejected trade reports and recommend the fix.
- **[BRIDGE](https://github.com/richard7ao/bridge)**, 1 May 2026, Vercel WDK Hackathon. Five agents investigate every deploy and wait for a human to approve.
- **[CoWoS](https://github.com/richard7ao/Hackathon_Real_World_Hack)**, May 2026, AI for the Real World Hack. Finds defects in chip packaging, works out the cause, prescribes the fix. **Winner** (the repo's README).
- **[Semantica](https://github.com/richard7ao/semantica)**, May 2026, Neo4j track, Best Use of Graph. Place search that shows you why it picked each result.
- **[FairLet](https://github.com/richard7ao/Hackathon_cursor-thrad)**, 28 May 2026, Cursor x Thrad hackathon, London. Checks AI chat housing ads against UK equality law.
- **[Steelman](https://github.com/richard7ao/Hivelaw_hackathon)**, 30 May 2026, Lawhive Hackathon. A legal AI that tells you how you'd lose.
- **RentalFinder**, summer 2026, Superlinked x Qwen. A voice agent rings the landlord, books the viewing and texts you. **Featured by Superlinked** ([my post](https://www.linkedin.com/posts/richard1ao_insanely-grateful-to-be-featured-on-the-superlinked-activity-7503917900186013697-wu6Q)).
- **[Forkcast](https://github.com/richard7ao/forkcast)**, 3 October 2026, EAT_HACK, London. One product photo becomes 48 ads, and a simulated test picks the winner.
- **[Overturn](https://github.com/richard7ao/hack_computer_use_h_company)**, 28 November 2026, H Company Computer Use Agents Hackathon, London. An agent that files your insurance claim and appeals the denial.

## Questions you'll have

**Do I need a team?** No. Semantica was me alone. Forkcast was two of us, Steelman three, CoWoS four. Each README says so.

**Can I use AI to write the code?** I do, and I say so. At my first one I had six Claude Code sessions open across two laptops (it's in [my post](https://www.linkedin.com/posts/richard1ao_pharmabridge-medtech-healthtech-activity-7452000566987079680-YrI7)). Check the event's rules, then put it in your README.

**What if it breaks during the demo?** Switch to the backup from Step 5. That's why you rehearsed it.

**What if I'm not a strong coder?** Presentation and design are 40% of the score at Codegeist 2026. Someone has to explain the thing.

## Sources

Read on 22 December 2026.

- The order of the six steps follows [Hackathon Starter Pack](https://github.com/udaysharmadev/Hackathon-Starter-Pack-Complete-Guide-Roadmap) by udaysharmadev (MIT). The words and every example here are mine.
- Commit counts and times: each repo's commit history on GitHub.
- Quoted lines: each repo's README, linked the first time the repo is named.
- Judging weights: [Codegeist 2026](https://codegeist2026.devpost.com/) on Devpost.
- "A well-executed simple idea...": [Atlassian's developer blog](https://www.atlassian.com/blog/development/codegeist-2025-forge-app-examples).
- Demo and video advice: [Devpost, "How to make a winning hackathon demo video"](https://info.devpost.com/blog/6-tips-for-making-a-hackathon-demo-video).
- London listings: [londonhackathons.com](https://londonhackathons.com).
- "7x hackathon winner": [my GitHub profile](https://github.com/richard7ao).
