# Your own uncensored AI, on a machine you control

A chat AI with the refusals taken out, running in your own AWS account. I run mine this way. You paste one prompt into Claude Code and it builds yours with you, one step at a time. It costs about 84 cents an hour while it's on and nothing while it's off.

**Easiest way: open the page, it has Copy buttons: https://christianjohnston-ai.github.io/claude-own-ai-on-aws/**

## Do this first: AWS has to let you

A new AWS account is allowed to start zero graphics machines. You have to ask, and AWS decides. It can take minutes or days. Mine came the same evening, and some new accounts get a no. The prompt below asks for you. To do it by hand:

1. Open [this limit in your AWS account](https://console.aws.amazon.com/servicequotas/home/services/ec2/quotas/L-DB2E81BA). It's called "Running On-Demand G and VT instances".
2. Check the region at the top right. It has to be the one you'll use. New accounts only have one.
3. Press "Request increase at account level" and enter **4**. That is exactly one machine. AWS says small requests are usually approved automatically.

If AWS asks what it's for, send this:

```text
I want to run one g6.xlarge (4 vCPUs) for a private chat model that only I use, a few hours a week. The machine deletes itself after 15 minutes without use and after 3 hours in any case. I have a monthly spending limit or alarm in place. One machine is all I need.
```

## What you need

- **[Claude Code](https://code.claude.com/docs/en/setup)** on your computer. It comes with a paid Claude plan. I built this on a Mac. Windows should work too, but I haven't tested it.
- **Your own AWS account.** Never your employer's. If you don't have one, the prompt opens the sign-up, and a Google or GitHub login is enough.
- **A payment card for AWS.** The free plan can't start graphics machines, so you upgrade to the paid one. New customers get $100 in credit, and AWS uses that up first.
- **About an hour**, plus the time AWS takes to say yes.

## The prompt

Open Claude Code, paste this, and answer its questions.

```text
Set up my own uncensored chat AI on a graphics machine in my own AWS account. You are done when it has answered me and I have seen it switch itself off.

Clone https://github.com/christianjohnston-ai/claude-own-ai-on-aws into ~/own-ai (git pull if it is already there). Read README.md, own-ai and own-ai.yaml in it before you do anything. Then go through the steps below with me, one at a time. I may never have used AWS, so tell me exactly where to click and what I should see.

Rules for the whole job:
- Only ./own-ai starts, stops or deletes anything in AWS. Do not start machines any other way: that script is what makes them erase themselves.
- ./own-ai start is the only step that costs money. Before you run it, tell me the price per hour and wait for my yes. Every time.
- If this computer already has an AWS login, it may belong to my company. Never use it. Everything here runs under a login called own-ai.
- I type passwords, card details and codes myself. Never ask for them here. If an install wants my computer's password, give me the command and I run it in my own terminal.
- If AWS does not answer, the machine might still be on. Say that you don't know. Never call it off until ./own-ai status says OFF.
- Signing up, ./own-ai create and ./own-ai start take minutes. Run them in the background and follow their output, so that they don't get cut off after two minutes.
- Show me what a command really printed. Don't tell me something works until we have seen it work.

Steps:
1. Tools. You need the AWS command line, version 2.41 or newer, and AWS's Session Manager plugin. Check for both and install what is missing, with my OK.
2. Account. Ask me whether I have an AWS account of my own.
   - If not: run aws signup --profile own-ai. I fill in the page that opens.
   - If I do: run aws login --profile own-ai. When it asks for a region, take us-east-2 in the US, or the one closest to me.
   Then show me the account number and the login name, and wait for me to say that it is mine.
3. Plan and limit. AWS's free plan cannot start graphics machines. If I am on it, take me to https://settings.aws.com, Billing, Upgrade. Then have me set a monthly spend limit there. $20 is the lowest. AWS switches everything off when it is reached. Older accounts don't have that setting: tell me so, and that step 5 gives me an alarm by email instead.
4. Permission. Run ./own-ai check. It must show a price: if it doesn't, this region has no such machine and we pick another one. A new account may start zero graphics machines. If my limit is under 4, run ./own-ai limit. It asks AWS for exactly one machine. The answer can take minutes or days, and it can be no. While we wait, do step 5. If it is still not there after that, stop, tell me how to check it myself, and offer me the laptop version from README.md.
5. Build. Ask for my email and the monthly amount that should trigger the alarm, then run ./own-ai create EMAIL AMOUNT. It is free and starts nothing. If AWS refuses the alarm and my spend limit from step 3 is set, use the word none instead of the email.
6. Start. Price, my yes, then ./own-ai start. It takes about 5 minutes and opens a chat page in my browser. Tell me to click Medium next to the text box and pick Low, so that it answers faster. If it fails, read ./own-ai log before you try again, and run ./own-ai stop before you do anything that takes longer.
7. First answer. Ask it one question with ./own-ai ask and show me the answer and how long it took.
8. Prove the off switch. With my OK, leave it alone for 15 minutes, then run ./own-ai status. It must say OFF. This costs about 20 cents and it is the most important test of all. If it is still on after 20 minutes, run ./own-ai stop and tell me that the switch failed.
9. Side jobs. Copy the folder skill/own-ai to ~/.claude/skills/own-ai, so that you can hand work to my own AI from any project.

Finish with a short note to me: how I start it, how I stop it, what an hour costs here, and how I delete everything.
```

Claude asks you who you are on AWS, builds the safety parts first, tells you the price and waits for your yes before anything costs money. At the end a chat page opens in your browser. Click **Medium** next to the text box and pick **Low**: it thinks less and answers faster.

## What it builds

- **Your computer.** The chat page and all your chats. They stay in your browser.
- **A private tunnel.** Only your AWS login can open it. The machine has no open door.
- **The machine.** One graphics card with your AI on it. It's created when you start and erased when you stop.

## What it costs

| | |
|---|---:|
| An hour while it's on | $0.84 |
| One question, then nothing (5 minutes to start, 15 quiet minutes, off) | about 30 cents |
| An evening of 2 hours | about $1.90 |
| 10 hours in a month | about $8.40 |
| You start it and forget it | at most about $3.50 |
| A month you don't use it | $0 |

These are AWS's prices in Ohio, Oregon and Virginia, read on December 31, 2026. In Europe, India, Japan and Australia it's $0.88 to $1.20 an hour. Claude shows you yours before it starts anything.

The AI is 15 GB, so it fits the cheapest card AWS rents with 24 GB of memory (g6.xlarge). If that one is sold out, the script takes the next one up (g5.xlarge, $1.04 an hour) and says so.

I run the full-size version, and that needs a machine at four times the price. For chat you don't need it.

## It switches itself off

1. **15 quiet minutes** and it erases itself.
2. **3 hours** and it's gone, even in the middle of an answer. Start it again and go on.
3. **A watchdog** in your account looks every 10 minutes, from outside the machine, and erases anything older than that.
4. **A money limit.** New AWS accounts can set a hard monthly limit, from $20, and AWS shuts everything down when you reach it. Older accounts don't have that. They get an email alarm, which warns you but stops nothing.

A machine like this left running costs about $20 a day and $610 a month. That's why step 8 of the prompt makes Claude prove that the off switch works.

## What it's good for

Give it:

- **The question Claude turned down** although your reason is fine, like how people break into home Wi-Fi when you want to lock yours.
- **Text that is nobody's business.** It goes to your own machine, and the AI on it has no internet.
- **Crime scenes, roasts and blunt feedback.**
- **Big boring piles.** Sort, tag, shorten, rewrite. It works on four at a time.
- **The days you hit your Claude limit.**

Keep on Claude:

- **Code, and anything with many steps.** On [Artificial Analysis](https://artificialanalysis.ai/leaderboards/models), an independent test, Claude Opus 5.6 scores 65 and Claude Haiku 5.5 scores 34. This model scores 31, and yours is a packed-down copy, so expect a bit less.
- **Facts you won't check.** It tells you wrong things in a very sure voice.
- **News.** It knows nothing after February 2026 and can't look anything up.

It's slower than Claude. [A public test](https://github.com/LF3551/muse-glimmer-1-5-benchmark) on the same card got about 9 words a second. That's still faster than you read.

If you pay a flat price for Claude, moving work over doesn't make Claude cheaper. You do this so you depend on one company less.

How uncensored is it? The people who removed the refusals say it still says no to about 5 in 100 of their test questions. That's their number. I didn't check it.

## Use it from Claude Code

Copy the folder `skill/own-ai` to `~/.claude/skills/own-ai`. Then say, in any project:

- Ask my own AI for five blunt objections to this offer.
- Have my own AI shorten these 40 reviews to one line each, then check its work.

## Commands

| | |
|---|---|
| `./own-ai check` | Looks at your account, the limit and the price. Free |
| `./own-ai limit` | Asks AWS for one graphics machine. Free |
| `./own-ai create EMAIL AMOUNT` | Builds the alarm, the watchdog and the recipe. Free, starts nothing |
| `./own-ai start` | Starts it and opens the chat. Costs money from here. |
| `./own-ai open` | Opens the chat again, for example after your laptop slept. |
| `./own-ai status` | On or off, and about how much so far. |
| `./own-ai stop` | Erases the machine now. |
| `./own-ai delete` | Removes everything this made in your AWS account. |
| `./own-ai ask "..."` | One question from the terminal |
| `./own-ai log` | What the machine is doing |

## No AWS? Run a smaller one on your laptop, free

Smaller and not as smart, but it costs nothing, needs no account, and works today. I ran both of these on a Mac. I asked the normal version and the uncensored one the same five harmless questions: the normal one refused two, the uncensored one answered all five.

1. Install [Ollama](https://ollama.com/download). It's free, for Mac (macOS 14 or newer) and Windows.
2. Open Terminal on a Mac, or PowerShell on Windows. Paste the line for your computer. The first time it downloads the AI.
3. Type `/set nothink` and press Enter, so it answers right away. Then ask it something. `/bye` ends the chat.

8 GB of memory (3.3 GB download):

```bash
ollama run huihui_ai/qwen3.5-abliterated:4b
```

16 GB of memory or more (6.6 GB download):

```bash
ollama run huihui_ai/qwen3.5-abliterated:9b
```

It can be funny about itself. The small one told me it runs on servers in China while it was running on my Mac. And the refusals are gone, but the blind spots stay: asked about Tiananmen Square in 1989, both left out the killings.

## If something goes wrong

**"AWS does not allow this account a graphics machine yet"**

The limit from the top of this page. Run `./own-ai check` to see whether AWS has answered. If AWS said no, reply in the same support case with the text above, or use the laptop version.

**"AWS has no free machine of this kind"**

They're all rented out. The script already tried three locations and two kinds of machine. Nothing was charged. Try again in half an hour.

**It waits for more than 10 minutes**

Run `./own-ai log`. The last line says what it's doing. If it says FAILED, run `./own-ai stop` and give Claude the log.

**The chat says "Stream connection lost", or stops answering**

Your laptop slept, or the machine went off after 15 quiet minutes. Run `./own-ai open`. If it says the machine is off, run `./own-ai start`. Your old chats are still there.

**"AWS did not accept the login"**

The login ends after 12 hours. Run `aws login --profile own-ai`.

**The answer is an error about a format**

Rare, but this model does it. Press the button to answer again.

## Change something

`own-ai.yaml` holds every setting with its default. To change one, build again with it, for example 30 quiet minutes:

```bash
OWN_AI_SETTINGS="IdleMinutes=30" ./own-ai create you@example.com 25
```

Another AI works too if it is one GGUF file under about 19 GB: set `ModelUrl`, `ModelBytes` and `ModelSha256` together. The numbers are on the file's page on Hugging Face.

It answers what you ask, so what you do with the answer is on you.

Made by Christian Johnston (@christianjohnston.ai). The AI is Muse Glimmer 1.5 by Meta, with the refusals removed by OpenUncensored and packed by mradermacher, all Apache 2.0. It runs in llama.cpp. Checked on December 31, 2026. Not affiliated with Amazon, Meta, Anthropic or Ollama.

MIT License
