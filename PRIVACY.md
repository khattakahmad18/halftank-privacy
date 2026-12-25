# Halftank Privacy Policy

Last updated: 25 December 2026

Halftank is a Chrome extension. It shows how much of your Claude, Gemini and ChatGPT usage is gone, when it resets, and which AI to use now.

## The short version

- Your data stays on your computer.
- Halftank has no server, no accounts, no analytics and no ads.
- The developer cannot see your data. It is never sold or shared.
- Halftank never reads or saves what your chats say, your passwords, your cookies or your files.
- Halftank reads nothing until you click "Agree and find my AIs".

## What Halftank reads

### On Claude (claude.ai)

- The percent used, names and reset times of your limits, and your plan name.
- The ID of your Claude organisation, to ask for the right usage. After you agree, a small script finds this ID in the addresses Claude's own page asks for. It reads nothing else.
- Claude's message that a limit is reached, if your plan has no usage page. Halftank looks only outside the chat and the text you type. It saves the return time and when it saw the message, not the message itself.
- How many messages are on the page, to remind you when a chat gets long. This number is not saved.

Claude's answer about your plan also holds your organisation's name, which can include your name or email. Halftank does not use or save it.

### On Gemini (gemini.google.com)

- The percent used, names and reset times of your limits, and your plan name.
- Whether the account is a paid, company or school account.
- The account number in the address, such as "account 2". Never your name or email.

### On ChatGPT (chatgpt.com)

- The percent used, names and reset times of your limits, and your plan name.
- Whether you are signed in, and the language of the page.
- On ChatGPT Free, how many files you attach, and ChatGPT's own upload limit notices. Halftank never reads file names or file contents.
- Your ChatGPT sign-in key, only if you turn on "Fast updates". This is explained below.

With "Fast updates" off, Halftank reads the text on your ChatGPT usage page to find your usage numbers. That page can also show other text, such as chat titles. Halftank does not keep it.

### On all three websites, while you use them

- Which of the three sites you are on, and the sizes, positions, colors and fonts on the page, to place the usage bar well.
- The size of the last reply, to notice when it is finished. On ChatGPT this happens only with "Fast updates" on.
- The page's address, to notice when you open another chat. It is kept in memory only until you close the page.
- The time you opened a Claude or ChatGPT page. It is kept in memory only until Chrome closes.

Halftank does not keep a list of the pages you visit.

## ChatGPT "Fast updates"

This switch is **off** when you install Halftank. It updates your ChatGPT usage without opening a tab, and Halftank asks you before turning it on.

A sign-in key, also called a login token, proves to ChatGPT that you are signed in. With the switch on, and only while a ChatGPT tab is open, Halftank:

1. asks chatgpt.com for your key, the way ChatGPT's own page does,
2. uses it for one request to chatgpt.com that returns your usage,
3. forgets it.

The key is sent only to chatgpt.com. It is never saved, shown, put in a problem report or sent to the developer.

ChatGPT's answers also hold your name and email. Halftank does not use or save them. It keeps the percent used, the length and reset time of each limit, your plan and the ID of your workspace.

You can turn the switch off at any time. Halftank then stops using the key and deletes the workspace IDs.

## How and when Halftank checks

- **Claude and Gemini:** Halftank sends a small request to claude.ai and gemini.google.com. No tab is opened. Chrome adds your sign-in, and Halftank never sees it.
- **ChatGPT with "Fast updates" off:** Halftank opens your usage page in a background tab for a few seconds, reads it and closes it. It never sees your sign-in.
- **ChatGPT with "Fast updates" on:** Halftank uses your sign-in key as described above. No tab is opened.

**Claude, Gemini, and ChatGPT with "Fast updates" on** are checked when you:

- agree at the start, turn an AI on, refresh or click Clear,
- open Halftank or one of the websites, or come back to its tab,
- get a reply, or switch account or organisation,

and after a limit resets.

**ChatGPT with "Fast updates" off** is checked when you agree at the start, turn it on, refresh or click Clear, and by itself at most once every 12 hours.

You can turn automatic checks off in **Settings > Check automatically**.

## What is saved on your computer

- Your settings.
- Your latest usage numbers, reset times and plan names, and the time of the last check.
- The number of your Gemini account and the IDs of your Claude organisations. With "Fast updates" on, also the IDs of your ChatGPT workspaces.
- On ChatGPT Free, the times of your recent file uploads, when a limit notice was seen, the time uploads come back, and a mark that you are on the Free plan.
- On Claude Free, the return time from a limit message and when it was seen.
- Any reset you are waiting for.
- How often you clicked "Open" on a suggestion, how often each small reminder was shown, and when you last clicked a coffee button.
- The format of any part of a usage page that Halftank could not read. Every digit becomes 0, and every word that is not about usage becomes "x".

Each new reading replaces the old one. If a check fails, Halftank keeps the last number and its time. It keeps no longer usage history.

## Who gets your data

Nobody gets it from Halftank. It talks only to the three AI websites, to ask for your own usage:

- Your Claude organisation ID goes only to claude.ai.
- Your Gemini account number goes only to gemini.google.com.
- Your ChatGPT workspace ID and sign-in key go only to chatgpt.com.

Halftank follows the [Chrome Web Store User Data Policy](https://developer.chrome.com/docs/webstore/program-policies/user-data-faq), including the Limited Use requirements. Your data is used only to show your usage, recommend an AI, alert you, show how often Halftank helped you and decide when to show a small reminder.

## Things you copy yourself

- **"Copy problem report"** copies a short text: the Halftank version, the AI, what could not be read and the format of that text. You see it before it is copied.
- **"Copy summary request"** copies one fixed sentence. Nothing from your chat is copied.

Halftank never sends either of these anywhere.

## Optional tips

"Buy me a coffee" shows a link to a tip page on Gumroad. Nothing is sent to Gumroad unless you open that link, and Halftank passes no usage data to it. On that page, [Gumroad's own privacy policy](https://gumroad.com/privacy) applies.

## Permissions

| Permission | Why Halftank needs it |
| --- | --- |
| Access to claude.ai, gemini.google.com and chatgpt.com | To read your usage and show it on those sites |
| `scripting` | To read the usage numbers there, and to use your ChatGPT sign-in key when "Fast updates" is on |
| `storage` | To save your settings and latest numbers on your computer |
| `alarms` | To check again later and after a reset, and to time when uploads come back |
| `notifications` | To tell you when a limit has reset or uploads are back |

## How to delete your data

- **Delete everything saved:** click **Settings > Your data > Clear**. Halftank then starts fresh and checks your usage again. It remembers only that you agreed and when you clicked Clear.
- **Delete one AI's numbers:** turn that AI off.
- **Delete only your upload data:** turn off **Settings > More settings > Count ChatGPT uploads**.
- **Remove it all for good:** remove Halftank from Chrome.

## Changes to this policy

New versions are published on this page with a new date. If Halftank ever wants to read something new, it will ask you first.

## Contact

khattakahmed706@gmail.com

Halftank is an independent project. It is not affiliated with, endorsed by or made by Anthropic, Google or OpenAI. Claude, Gemini and ChatGPT are trademarks of their owners.
