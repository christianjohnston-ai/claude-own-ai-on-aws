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
