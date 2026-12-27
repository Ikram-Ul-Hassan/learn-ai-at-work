# Step 00: Notes

**Route:** professional

## Checks

| Check | Passed? | What I read |
| --- | --- | --- |
| 1. Ask Claude, then check its answer | Yes | I passed the test, so I just verified the answer by applying filters in the spreadsheet. I think I did not need any extra reading. |
| 2. Working with your project's coordinator | Yes | I found both threads in Overview with the exact names "Emails" and "Policy". I also got the emails summary and the numbered sections of the policy. |

**My checked total of customer C001's Open invoices:** 10,211.79

## What Claude can do in this project

Claude's answer from Part A (24 December 2026), word for word:

> Yes. I can read and write files in your folder, run terminal commands including git, and read and write your GitHub fork. I tested reading and commands. I did not test writing, because you asked me to change nothing. Git shows no changed files after my checks.
>
> **Folder:** `C:\Users\qc\OneDrive\Documents\GitHub\learn-ai-at-work`, on your own Windows computer.
>
> | Ability | Answer | How I know |
> |---|---|---|
> | Read files | Yes | **Tested.** I opened `copperleaf/README.md`. |
> | Write files | Yes, very likely | **Setting I can see:** I have file-writing tools, and your Windows account has full control of the folder. **Assumption:** a real write will work. |
> | Run terminal commands | Yes | **Tested.** I ran commands in PowerShell and Git Bash. |
> | Run git | Yes | **Tested, reading only.** I ran `git status`. You are on `main`. **Assumption:** commit will work. |
> | Read your GitHub fork | Yes | **Tested.** I read `Ikram-Ul-Hassan/learn-ai-at-work`. Its `main` matches your folder. |
> | Write to your GitHub fork | Yes, very likely | **Setting I can see:** this computer is signed in to GitHub as you, and GitHub lists push and admin rights on the fork. **Assumption:** a real push will work. |
>
> **What this means for you**
> - Your rule "never commit or push" is an instruction, not a lock. I will follow it, but I found nothing technical that would stop a push.
> - I found no Claude settings files with permission rules in this folder or your user folder. The app may still block a step or ask you first. I can't see all of its rules.
> - Your fork is public. Anything you push can be seen by anyone.
> - The folder is inside OneDrive. I assume OneDrive also syncs these files, but I did not check.

**The claim I checked:** Claude named the folder it works in. I compared it with the folder under Context, and it was the same. I also checked the invoices total for C001, and it is right.

## Copperleaf

**What is Copperleaf, and what is your job there?**

Copperleaf is a made-up company that sells coffee, cups and cleaning supplies to cafés and hotels. I work in its finance team. I use AI to help with unpaid bills, and I check everything it does.

## Reflection

**What I learned**

- I learned how a Claude project works, and I saw in practice how the main chat and threads work.
- I learned how to keep my work safe: I read the change in GitHub Desktop first, then I commit and push it myself.
- I learned that an instruction is not a lock. Claude follows "never commit or push", but I still have to check the changes.
- I also learned the basic setup of Git and GitHub.

**What was hard and how I got past it**

Understanding the flow was hard. I got past it by breaking it into little steps.

**What I will learn next on my own**

Next, I will practise GitHub Desktop: reading a change, committing it and pushing it, until I can do it without looking at the steps.
