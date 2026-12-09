# How to build a "next step" guide for people in hardship

English ｜ [日本語（正本 / authoritative）](README.ja.md)

- Written: 9 December 2026. Author: Kurashi no Tasukebune (くらしの助け舟), https://tako430ox-eng.github.io/shien-news/
- The Japanese version is authoritative. This English version is a translation; where the two differ, the Japanese version is correct.
- On 9 December 2026 Kurashi no Tasukebune changed its policy from "no analytics" to "count page opens only". Chapter 2 is written to that policy.
- Based on: how Kurashi no Tasukebune, a free guidance site in Japan, was built and what rules it follows, as of 9 December 2026.
- What this document is: it is not a method with proven effect. It is a record of what we decided while building one site in Japan. In the research we looked at, we did not find a study that measured how much guidance without a human helper actually helps people.

## What this is

Many countries have benefits and help desks for people who cannot pay rent or who have lost a job. But some people never reach them, because they do not know where to call or what to say.

This document is a guide for people who want to build a guidance site that closes that gap, using the systems of their own country or region. The content of those systems differs from country to country, so it is not here. What is here is the way of building.

Included:

1. Principles
2. Promises that protect the user
3. The page pattern
4. Checking sources and keeping them current
5. Review and publishing
6. Appendix: a checklist for adapting to your country
7. `starter/`: a page skeleton that works as a single file

Not included: explanations of Japanese benefits, benefit calculators, a database of services, or any system that holds users' information.

## 1. Principles

**1-1. Show one thing to do today, not an explanation of the system.**
A person in trouble has no room to read and compare a list of benefits. Let them choose one situation, and show one "thing to do today" in a highlighted panel. Put the follow-up steps outside that panel.

**1-2. Give words they can say as they are.**
Write the first sentence to say on the phone or at the desk, in a form that can be read aloud (example: "I have nowhere to stay tonight. Please put me through to someone who can deal with this today."). Put in only the circumstances of the person who chose that situation. Do not assert circumstances that may not apply.

**1-3. Show deadlines as dates.**
Not "within 14 days". Ask for the starting date and show "by 14 March". Also say what can be done after the deadline has passed.

**1-4. Do not state whether they will qualify.**
The office decides. Write "you may be eligible" and "check at the office", not "you will receive" or "always". Equally, do not write in a way that makes someone who can apply read it as "you cannot".

**1-5. Do not blame. Do not alarm.**
Write what they can do and what they can choose first. Do not fill the screen with red.

**1-6. Do not write about using support as something to hide.**
Looking for support and using it is a right. Writing as if it were "something you would not want others to know" makes support look worse and pushes people away. Explain safety features (the "quick exit" in chapter 2) as tools for protecting oneself.

**1-7. Write only what you have checked in official sources.**
When you write your own judgment, say "this is this site's judgment" and keep it apart from the description of the system.

**1-8. The reader is in a hurry, on a small screen.**
The standard is that "what to do" fits in the first screen at phone width. Important words first. One idea per sentence.

## 2. Promises that protect the user

Some people who open the site are escaping violence, or have someone nearby for whom seeing the screen would put them in danger. Decide the following before you build, and write it on the site.

| Promise | Why | How to keep it |
|---|---|---|
| Do not send what the user enters to the operator or to any third party | What you do not hold cannot leak or be misused | Build no sending function. Everything runs inside the device |
| No advertising. No analytics that follow individuals | It damages trust. Do not hand anyone a record of who looked at what | Load nothing from outside servers (fonts, maps and videos included). Block outside connections with a Content-Security-Policy |
| If you count, count page opens only | To know which pages are used and decide what to fix first | No cookies. Send only the page path and the address of the site the visitor came from. Open one destination only. Say on the "about" page what is sent and where. Make it possible to switch off in settings |
| Save on the device only when the user presses "save" | For some people it is dangerous if someone who shares the device sees it | Before they press, say what is kept and where. Provide a delete button |
| Put "quick exit" on every page | They can move to another page at once when someone dangerous to them, such as an abuser, comes near | Rules below |
| Put urgent contacts on every guidance page | So they reach people whichever page they enter from | Danger to life, nowhere to sleep tonight, violence. Directly under the main heading |
| Take no money. Do not apply on anyone's behalf | To be distinguishable from businesses that target people in trouble | Write it on the "about" page |
| Say who runs the site | So it is clear this is not a public body | Individual or organisation, contact, and that individual cases cannot be answered |

**Rules for "quick exit"**

- Explain it as a tool for protecting oneself. Do not write as if it were for hiding something shameful.
- Once pressed, it always moves to another page (something ordinary, such as a weather forecast), whatever happens. It moves even if a clean-up step fails.
- Do not say that history is erased. Browsing history is not erased. Write: "The record that you opened this page is not erased. Pressing Back may open the previous page."
- Do not also erase what other pages of the same site have saved.
- When scripts run, replace the current page's single history entry before moving (so Back is less likely to return here). Blank the screen and change the tab title immediately. Do not add processing that piles up history entries to hide the page.
- Do not tell the destination where the visitor came from (`<meta name="referrer" content="no-referrer">`).
- Also place it where the keyboard reaches first.

Not verified by us: behaviour on real phones (iPhone, Android) and with screen readers.

## 3. The page pattern

From the top, in this order.

1. **Banner**: the site name and the page title ("When ..."). One lead paragraph only.
2. **Urgent rows**: "Nowhere to sleep tonight", "Danger to life", "If you need to close this quickly for your safety". Make them rows that open when pressed, so the main content starts sooner. The text of a row says *when* it applies.
3. **Choose a situation**: three to five, plus "Not sure / several apply". Nothing pre-selected. Say that the choice is not sent anywhere.
4. **Do today**: the coloured panel holds only the single top-priority action. Inside: the name of the action, then the key facts, then the main button.
5. **Key facts**: stacked in a fixed order. Who it is for, deadline, where to go, documents, cautions. Leave out fields that do not apply. No table that scrolls sideways.
6. **Words to say**: in a box, with a copy button.
7. **What to check next**: not boxed, separated by lines.
8. **If phoning or going out is hard**: chat, email, fax, or how to ask someone to call for you.
9. **Sources and date checked**: at the end of the page. Name of the document, publisher, date checked.

**What may be folded, and what may not**

- May be folded: extra detail that only some readers need.
- Not folded: content most readers need, and deadlines, conditions and things they must not do. If you fold a note that has a deadline or condition, write its key point in the clickable heading.
- Do not put a fold inside a fold. Use a component that opens without scripts (`<details>`). Open everything when printing, and restore the previous open/closed state afterwards (also when printing is cancelled).

**Minimums for appearance**

- Body text 16px or larger. Use only a fixed set of text sizes.
- Contrast of text against background 4.5:1 or more; borders of components 3:1 or more.
- Pressable components 44px or larger.
- Nothing breaks at 320px width, at 200% text size, in dark mode, in print, or without scripts.
- Do not show state by colour alone.

These are based on published standards: the Digital Agency Design System (Japan), the GOV.UK Design System and Service Manual, W3C WCAG 2.2, and Chayn's trauma-informed design principles. If your country has a design standard for public services, read that first.

**Process**

1. Write in one or two sentences who comes and to do what.
2. Decide the order of the content (the pattern above).
3. Build only from components you already have. Do not invent a look per page.
4. Measure by machine (text sizes, target sizes, overflow, broken links).
5. Capture before and after at phone width and desktop width, and put them side by side.
6. Check yourself against the table of rules, and write the reason wherever you depart from it.

## 4. Checking sources and keeping them current

Wrong or outdated information does real harm to people in trouble. This is the most important chapter.

**4-1. Only official sources count as evidence.**
Pages and documents issued by national or local government and public bodies. Use summary sites and news reports only as leads for finding them.

**4-2. Keep an evidence table for every page.**
For each sentence of the page, record which document, where in it, what it says, and when you checked. Amounts, deadlines, numbers of days, eligibility, office names, phone numbers (and the area they cover) and opening hours must always be in it.

| Sentence on the page | Source (publisher, title, URL) | What the source says | Date checked | Confidence |
|---|---|---|---|---|
| (example) Apply within 14 days from the day after leaving the job | Ministry of ..., "..." | "... within 14 days ..." | 2026-12-01 | Checked |

Confidence is one of three: checked / inferred / could not check. What you could not check is either left off the page or written as "please confirm at the office".

**4-3. How to show sources.**
Do not bundle several facts under one publisher as "(Ministry of ...)". Write in sentences so that it is clear which fact comes from which document.

**4-4. Put a date on numbers.**
"... per month (as of October 2026)".

**4-5. For sentences with an end date, write down the day to remove them.**
For a sentence such as "applications accepted until 4 January", write "remove after 4 January" in the evidence table, and review it on that day.

**4-6. Watch the source pages for changes.**
Read the pages you rely on by machine once a week and raise a notice when one has changed since last time. When a notice comes, a person opens the page and checks that the text is still right. The machine only knows that something changed.

**4-7. If updating stops, show it on the screen.**
For information collected automatically, show that it may be out of date once a set time has passed since the last successful fetch (72 hours on Kurashi no Tasukebune).

**4-8. Read the terms of use of official material.**
If you reproduce headings or text, read that body's terms first. Do not use sources that refuse redistribution. Do not machine-summarise official text.

**4-9. When you stop.**
If you stop updating, show "updates have ended" on the top page, or take the site down. Do not leave old guidance looking new.

## 5. Review and publishing

**5-1. Split reviewers by viewpoint.**
One reviewer asked to look at everything looks only at what stands out.

| Reviewer | Looks at |
|---|---|
| A. Correctness of the system | Names of benefits, eligibility, amounts, deadlines, office names, phone numbers, opening hours and URLs, each checked against the current official source. Over-assertion |
| B. A person in trouble reading for the first time | Whether the first screen says what to do. Jargon, contradictions, blaming language, places where "what next" breaks off |
| C. Safety and privacy | What stays on the device, wording or behaviour dangerous to someone escaping violence, anything sent outside, where the danger-to-life guidance sits |
| D. Flow and links | Link targets, phone links matching the text, connections between pages |
| E. Appearance and accessibility | Text, contrast, target size, narrow widths, dark mode, zoom, keyboard, no scripts |

**5-2. Do not hand the reviewer the author's explanation first.**
Give the reviewer only the page as it will be published.

**5-3. Do not accept findings as they come.**
A second pair of eyes opens the original text and the official source and confirms the finding holds before it is adopted. Findings that did not hold are also recorded, with the reason.

**5-4. Record what was looked at.**
In a page-by-viewpoint table, write looked at / partly / not looked at. Never write "no problems" for what was not looked at.

**5-5. Decide severity.**

- Severe: the reader may suffer loss or danger (wrong deadline, amount or phone number; an error in guidance on danger to life or violence; information left on the device that is dangerous if it stays; making someone who can apply read it as "cannot").
- Medium: misleading, or the reader gets stuck in the procedure.
- Minor: inconsistent spelling, small unevenness.

**5-6. When building with AI.**
Kurashi no Tasukebune uses AI to write its text and code. We keep the following.

- Do not publish an AI-written description of a benefit without opening the official source. Do not let AI make up numbers, quotations or sources.
- When AI reviews, apply 5-1 to 5-4 in the same way. Findings from another AI are also checked against official sources before they are adopted.
- Say on the "about" page that AI is used.

**5-7. Write what you could not do.**
That you did not actually call the phone numbers, that you did not test on real devices, and so on: record it as "could not do".

## 6. Appendix: a checklist for adapting to your country

Japan's answers cannot be used in another country. Research the following again for your own.

- [ ] Emergency numbers (police, ambulance) and 24-hour helplines. Number, the area where the number works, hours, call charges, and the source document.
- [ ] Add a phone link (`tel:`) only after checking the number and the area it covers in official sources. Never link a placeholder number (even a placeholder can be a real number somewhere; 000, for example, is the emergency number in Australia). This is why the numbers in the skeleton are not links.
- [ ] The name of the public office where a person with no housing, food or money today goes first, and how to find it.
- [ ] Where people escaping violence can get help.
- [ ] Services that can be used in other languages, in sign language, or in writing.
- [ ] Privacy and communications law. Whether saving on the device (including anything cookie-like) requires a consent notice.
- [ ] Terms of use of public bodies' pages (reproduction, linking, automated fetching).
- [ ] Whether there are rules against unqualified people giving legal advice, and how far you may go.
- [ ] Design standards for public services, and accessibility law.
- [ ] Rules for text size, line height and line breaking in your language (the values for Japanese cannot be reused). Layout too, for right-to-left languages.
- [ ] An ordinary page to use as the "quick exit" destination.
- [ ] How businesses target people in trouble in your country, and where to report them.
- [ ] The name of your site. Please do not use the name or logo of Kurashi no Tasukebune (くらしの助け舟). Please also say that your site's content has not been checked by Kurashi no Tasukebune.

## 7. The skeleton

`starter/index.html` (English) and `starter/index.ja.html` (Japanese) are pages that each work as a single file. They load nothing from outside servers. Replace the parts in [[ ]] (【 】 in the Japanese file) with content you have checked in your own country's official sources. How to use it is written at the top of the file.

The skeleton is a sample, not something to publish as it is. It meets the minimums in chapter 3 (contrast, target size, narrow width), but measure again with your own language and content.

## License

- The text of this guide: Creative Commons Attribution 4.0 International (CC BY 4.0), https://creativecommons.org/licenses/by/4.0/
  You may copy, adapt and redistribute it, including commercially, if you credit "Kurashi no Tasukebune (くらしの助け舟)", link to the original, and indicate this license. See `LICENSE-docs.md`.
- The program files under `starter/`: MIT License. See `LICENSE`.
- The name "くらしの助け舟" (Kurashi no Tasukebune) and its logo are not covered by these licenses.
- Kurashi no Tasukebune has not checked, and takes no responsibility for, the content of sites built with this kit.

## Contact

Please report errors or unclear parts in this repository's Issues. The site is run by one person, so a reply cannot be promised. We cannot answer individual cases or check the content of your site.
