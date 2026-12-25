# Halftank Privacy Policy

Last updated: 25 December 2026

Halftank is a Chrome extension that shows how much of your Claude, Gemini and ChatGPT usage is gone, and which AI to use now.

**In short: Halftank keeps its data on your computer. It has no server, no accounts, no analytics and no ads. Nothing it reads is sent to the developer or to anyone else.**

## Before you agree

After installing, Halftank shows a welcome screen that explains what it reads. It reads nothing until you click "Agree and find my AIs".

## What Halftank reads

- **From claude.ai:** the percent used, the names and reset times of your limits and your plan name. Claude's answer about your plan also holds the name of your organisation, which can include your name or email. Halftank does not use or save it. To ask for the right organisation, it takes the organisation's ID from the addresses Claude's page asks for. After you have agreed, a small script looks for this ID from the moment a Claude page opens. It reads nothing else.
- **From gemini.google.com:** the percent used, the names and reset times of your limits, your plan name, and whether the account is a paid, company or school one. It reads the account number in the address (such as "account 2"), never your name or email.
- **From your usage page on chatgpt.com:** the percent used, the names and reset times of your limits and your plan name. It also notices whether you are signed in and which language the page is in. With "Fast updates" off, Halftank reads the text on this page to find the "% remaining" wording. It keeps only the usage numbers, the names and reset times of your limits and your plan. It does not keep any other text on the page, such as chat titles.
- **Your ChatGPT sign-in key, only if you turn on "Fast updates":** see the next part.
- **On those websites while you use them:** sizes, positions, colors and fonts, to find a good place for the usage bar, and which of the three sites you are on.
- **Next to the message box on claude.ai:** if your plan has no usage page, Halftank looks for Claude's own message that a limit is reached. It looks only outside the chat and the text you type. It saves the return time, not the message.
- On ChatGPT Free, Halftank counts how many files you attach and reads ChatGPT's upload limit notices. It saves only the times on your computer. It never reads file names, file contents or your chats.
- **In a chat:** how many messages are on the page, to remind you when a chat gets long. Only the number is used. It is not saved. On claude.ai and gemini.google.com, and on chatgpt.com with "Fast updates" on, it also looks at the size of the last reply, to see when it is finished. To notice that you opened another chat, the page's address is kept in memory until you close the page.
- **When you open a page:** Halftank notes the time a Claude or ChatGPT page was opened. This is kept in memory only, until Chrome closes. Halftank does not keep a list of the pages you visit.

"Copy problem report" puts a short text on your clipboard: the Halftank version, the AI, what could not be read and the format of the text. You see it before it is copied, and it is never sent.

"Copy summary request" puts one fixed sentence on your clipboard when you click it. Nothing from the chat is copied.

Halftank never reads or saves what your chats say, your passwords or your cookies.

## ChatGPT "Fast updates" and your sign-in key

This switch is off when you install Halftank. Before you turn it on, Halftank shows: "To update without opening a tab, Halftank uses your ChatGPT sign-in key for a moment. It is sent only to chatgpt.com and never saved."

A sign-in key (also called a login token) is what proves to ChatGPT that you are signed in. With the switch on, and only while a ChatGPT tab is open, Halftank:

1. asks chatgpt.com for your key, the way ChatGPT's own page does,
2. uses it for one request to chatgpt.com that returns your usage,
3. forgets it.

The answers from chatgpt.com also hold your name and email. Halftank does not use or save them. It keeps the percent used, the length and reset time of each limit, your plan and the ID of your workspace.

The key is used only for chatgpt.com. It is never saved, shown, put in a problem report or sent to the developer or any other website. You can turn the switch off at any time. Then Halftank does not use the key again and deletes the workspace IDs.

## How it reads

For Claude and Gemini, Halftank asks claude.ai and gemini.google.com directly with a small request. No tab is opened. Chrome adds your sign-in to both. Halftank never sees it.

For ChatGPT it depends on "Fast updates". With the switch off, Halftank opens the usage page in a background tab for a few seconds, reads it and closes it, and never sees your sign-in. With the switch on, it opens no tab and uses your sign-in key as described above.

This happens when you first agree, when you turn an AI on, when you open Halftank or one of the websites, when you refresh, after a limit resets and after you click Clear. Claude and Gemini are also asked after a reply, when you come back to the tab and when you switch account or organisation. ChatGPT with "Fast updates" works the same way. Without it, ChatGPT is read when you first agree, turn it on, refresh or click Clear, and by itself at most once every 12 hours. You can turn the automatic checks off with **Settings > Check automatically**.

## What is saved

Chrome's storage on your computer holds your settings, the latest usage numbers, reset times, plan names, the number of the Gemini account, the IDs of your Claude organisations and, with "Fast updates" on, of your ChatGPT workspaces, the time of the last check and any reset you are waiting for. It also holds how often you clicked "Open" on a suggestion, how often each small reminder was shown and when you last clicked a coffee button. If a part of a usage page cannot be read, it also saves the format of that text. Every digit becomes 0 and every word that is not about usage becomes "x". Each new reading replaces the old one. If a check fails, the last number is kept with its time, so there is no longer history.

## Who gets your data

Nobody. Nothing is sent to the developer or to any other company. Halftank does not sell or share your data, and the developer cannot see it.

Halftank talks only to the three AI websites, to ask for your own usage:

- The ID of your Claude organisation is sent only to claude.ai, the ID of your ChatGPT workspace only to chatgpt.com, and the number of your Gemini account only to gemini.google.com. Each goes back only to the site it came from.
- Some answers from Claude and ChatGPT also hold a name or email. Halftank does not use, save or send them.

Halftank follows the [Chrome Web Store User Data Policy](https://developer.chrome.com/docs/webstore/program-policies/user-data-faq), including the Limited Use requirements. Data is used only to show your usage, recommend an AI, alert you, show how often Halftank helped you and decide when to show a small reminder.

## Optional tips

"Buy me a coffee" opens a screen with a link to a tip page on Gumroad. Nothing is sent to Gumroad unless you open that link. Halftank passes no usage data to it. On that page, [Gumroad's own privacy policy](https://gumroad.com/privacy) applies.

## Permissions

| Permission | Why it is needed |
| --- | --- |
| Access to claude.ai, gemini.google.com and chatgpt.com | To read your usage and show the usage bar there |
| `scripting` | To read the usage numbers on those sites. With "Fast updates" on, the small script that uses your ChatGPT sign-in key runs this way |
| `storage` | To save your settings and the latest numbers on your computer |
| `alarms` | To check again later and after a reset |
| `notifications` | To tell you when a limit has reset |

## Deleting your data

- **Settings > Your data > Clear** deletes the saved numbers, accounts and settings. Halftank then starts fresh and checks your usage again. It only remembers that you agreed and when you clicked Clear.
- Turning one AI off deletes its numbers.
- Removing Halftank from Chrome deletes everything it saved.

## Changes

If this policy changes, the new version is published here with a new date. If Halftank ever wants to read something new, it will ask you first.

## Contact

khattakahmed706@gmail.com

Halftank is an independent project. It is not affiliated with, endorsed by or made by Anthropic, Google or OpenAI. Claude, Gemini and ChatGPT are trademarks of their owners.
