# Attention Is All You Trade


> **Welcome, Variant.** The Trade Variance Authority has flagged you for six weeks of Python, trading bots and AI. Resistance is futile. Snacks are recommended.

You'll learn Python from scratch, build a bot that trades stocks (on paper, relax), and finish by writing **attention**, the idea behind ChatGPT, yourself.

(using gpt to make gpt??, don't do too much ai pls)

---

## Step 0: Get your gear
- A **GitHub account**: [github.com/signup](https://github.com/signup). Pick a username you won't regret during placements.
- **Git** on your laptop: [git-scm.com/downloads](https://git-scm.com/downloads). Check it worked with `git --version`.
(would recommend using wsl broo, windows too hard to maintain, trust me, I use arch btw.)

## Step 0.5: Play the git game
New to git? No issues, we've got you covered. Already know it? Play anyway, it's fun.
Clone it **somewhere outside this repo** (a repo inside a repo is git inception, nobody wins):

```bash
cd ~
git clone https://github.com/git-game/git-game.git
cd git-game
cat README.md 
```
Every level's clue is in the README. Recommended to do **up to level 6**, after that it's up to your enthusiasm.

> **Stuck on what to type?** (we've all been there, i definitely was) Run `git branch -a`. The game hides levels in branches, mostly remote ones, so this shows where you can go next. `git log` and `git log --all` also help.

Keep this [git cheat sheet](https://github.com/mikeizbicki/ucr-cs100/blob/2015winter/textbook/cheatsheets/git-cheatsheet.md) open while you play.

## Step 1: Fork this repo (create your own timeline)
Click the **Fork** button at the top right(i think) of this page. You now have your own copy at `github.com/<your-variant-id-here>/attention-is-all-you-trade`.

Yayyyy

It's your branch of the multiverse, so break whatever you like.(not the screen tho)

## Step 2: Clone it to your laptop
```bash
git clone https://github.com/<your-variant-id-here>/attention-is-all-you-trade.git
cd attention-is-all-you-trade
```
also google every command i make you run lol

## Step 3: Link back to the Sacred Timeline
This lets you pull in new weeks when they drop.
```bash
git remote add upstream https://github.com/rishabhmeel/attention-is-all-you-trade.git
```

## Step 4: Make your own branch
```bash
git checkout -b <your-name>
```
pls don't name your branch to doom, other people will also have the same idea and cockblock you in the PR list.

For example, `git checkout -b not-doom` (also don't use this example). **All your work goes on this branch.** Never work on `main`. `main` belongs to the Sacred Timeline, and the TVA prunes people who mess with it.

## Step 5: Start Week 1
Head to [week1-python/README.md](week1-python/README.md). Everything else is explained there.

---

## Every week after that

**1. Pull in the new week**
```bash
git checkout main
git pull upstream main
git push origin main
git checkout <your-name>
git merge main
```
Merging is a bit complicated sometimes, i will try my best to not induce errors but try not to fuck up by spamming random git commands. That's how Nexus events happen.

May 'git reflog' save us.

**2. Do the week.** Read that week's README, finish the **core** task, and try the **optional** ones if you're feeling heroic. (i may be lazy some week to make optional tasks lol, but will try my best :)

**3. Save your work**
```bash
git add .
git commit -m "week 2 done"
git push origin <your-name>
```
**4. Submit when asked.** Open a **Pull Request** from your branch to this repo. I'll review it and approve it.

---

## The six weeks

| Week | What you'll do | Start here |
|---|---|---|
| 1 | Python for C++ people | [week1-python](week1-python/) |
| 2 | Build a rule-based trading bot | [week2-trading](week2-trading/) |
| 3 | Neural networks, just enough | coming soon |
| 4 | Attention, the idea behind modern AI | coming soon |
| 5 | Attention on real stock prices | coming soon |
| 6 | Catch up and doubts i guess | coming soon |

---

## TVA rules
- **Skip a core task and you'll be lost by Week 4.** Consider yourself warned.

- **Use AI to get unstuck, not to do the work.** The `assert` checks are there so you know when you've actually got it.

- **About 5 hours a week.** Core tasks are a must. Optional tasks are actually optional.

- **Your bot will probably not make you rich.** Coin-flip results are normal. Working out *why* is the real lesson.

---

## Stuck?
Your mentors are me Rishabh Meel, and Adhyayan Saha(he/she has yet and probably will not have a commit on this repo but anyways), please reach out to us on the whatsapp group.  

Nobody gets pruned for asking(I promise).

---

*For learning only. Not financial advice. Don't trade real money with anything in here. The TVA does not cover your losses.*

**For all time. Always.**
