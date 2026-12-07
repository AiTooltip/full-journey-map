---
name: full-journey-map
description: Map the full user journey of an app you built (or planned), not just its screens. Everything a person goes through to use it, inside and outside the app - how they arrive (shared links, emails, notifications, deep links), what the app tells them and when, what they see the first time when it's empty, and what happens when things go wrong. Checks the 4 gaps AI-built apps almost always miss (communication, initial state, entry point, fallback) plus any other journey gaps it finds, draws the whole journey on one page, and proposes fixes the user picks. Use when the user says "full journey map", "map my app's journey", "what did AI forget in my app", "user journey gaps", "is my app ready for real users", or invokes /full-journey-map.
license: MIT. Complete terms in LICENSE.txt
metadata:
  author: Jad (AI Tooltip)
  version: "1.1"
---

# Full journey map

AI builds screens. People live a journey. A journey is everything a person goes through to use an app, and part of it happens **outside the app**: the email they get, the link someone sends them in a group chat, the notification that brings them back, the moment something goes wrong.

Apps built with AI usually look finished, screen by screen. What's missing is between the screens. This skill maps the **full** journey, checks the 4 gaps AI almost always misses plus any other gap it finds on the way, and helps fix them.

| Reads | Writes | Changes the app? |
|---|---|---|
| The app's code and the running app (or `ux-brief.md` / `requirements.md` if nothing is built yet) | `full-journey-map.html` (the picture), `full-journey-map.md` (the findings) | Only the fixes the user picks, only after a yes |

## Keep it easy

Most people running this are not designers or developers.

- **Short messages,** plain words, no jargon ("the link you send your family", not "the share URL route").
- **Don't ask what you can work out.** At most one or two questions in the whole run, each with your guess to confirm.
- **Say what's happening** and roughly how long it takes.
- **Stop at every 🛑 and wait.** Never answer your own checkpoint.
- **Clear beats pretty.** When you propose a fix, prefer the one a first-time user can't miss over the one that looks nicest. A huge button nobody can miss beats a beautiful screen that makes people think.

## The 4 gaps

Check every one, for every kind of person who uses the app.

### 1. Communication: what the app tells people

Every app talks to its users, mostly when they're not looking at it. AI rarely builds this.

- **Every event that should tell someone something:** signing up (confirm the email), a forgotten password, an invite, something another person did, a reminder, a receipt. Who gets it, on which channel (email, push, SMS, in-app), and when?
- **What it says and where its button goes.** Is it designed like the product, or a plain default?
- **Trust:** does it come from a verified domain the person recognizes?
- **What must never be sent:** messages that leak private information, ruin a surprise, or spam people.

### 2. Initial state: the first time, before there's anything in it

The first impression can make or break the whole experience. People design apps full of content, and almost nobody designs them empty. AI does the same: it fills screens with sample data, so everything looks great.

- **Every key screen with no data:** a new account, an empty list, a search with no results, a new member who joined someone else's space.
- **Does a first-time person know what to do within a few seconds?** Is the main action impossible to miss?
- **Sample data that hides an empty screen** (seed data, demo content, placeholder items).

### 3. Entry point: how people arrive

People rarely arrive on the home page. They arrive from a link someone sent them, an email, a notification, an invite, a search or an ad. The journey starts before the app even opens.

- **Every way in, and where it lands.** A shared link should open the thing that was shared, not the home page. That's a **deep link**: it goes straight to a specific place inside the app.
- **Signed out:** does the deep link survive signing up or signing in, and bring the person back to where they were going? Or do they land on an empty home screen?
- **Invited people:** is the app built only for the person who created something, and not for the person invited to it?
- **Notifications are entry points too:** does each one open the exact thing it's about?
- **Link previews:** what does the link look like in a chat app (title, picture, description)? It's the first thing people see of the app, and it's not even inside it.
- **Coming back:** can someone who lost the link find their way back?

### 4. Fallback: when things don't go perfectly

AI builds the happy path: everything works, and everybody does the right thing at the right time. Real people don't.

- **Two people doing the same thing at once** (both reserve, both edit, both claim the last one).
- **Changing your mind:** undo, cancel, give back, delete by mistake.
- **Things that don't arrive or don't work:** an email that never comes (resend), an expired or wrong link, no connection, a server error, a missing picture.
- **Seeing what you shouldn't:** private or secret information visible to the wrong person.
- **Wrong input:** what does the person see, and can they recover without starting over?

### Other gaps: anything else on the journey

AI always misses the 4 gaps above. Some apps have other journey gaps too. While you walk the journey, note anything else that breaks it or hurts it, for example:

- **Coming back:** nothing brings people back, or they can't pick up where they left off.
- **A long road:** the main job takes more steps than it deserves, or goes through screens it doesn't need.
- **Trust:** people are asked for money, personal details or permissions before the app has earned it.
- **Dead ends:** a step with no next step and no way back.
- **Other people and devices:** the journey breaks when someone switches device, shares an account, or hands over to someone else.

Keep it to the **journey**: between screens or outside the app. Not how a screen looks or how one screen works. If a finding is really about one screen's UX, mention it in one line and suggest a UX review instead of going into detail. At most **5 other gaps**, worst first. If you found none, say so.

## Step 1: Figure out the app and its people

Read the code: screens and routes, the data, sign-in, anything that sends messages, how links are made and shared, page titles and link-preview tags, error handling, seed or sample data, the README. If you can run the app, open it.

Work out:

- **What it does,** in one sentence.
- **The people:** every kind of person who uses it (for example the person who creates a list, and the people invited to it). Each one gets their own journey.
- **The main jobs** of each person.
- **The stages,** from first hearing about the app to coming back a week later.

Show it back in about five lines.

🛑 "Did I get it right? Say go, or tell me what's off."

## Step 2: Walk the full journey

Tell the user: "Walking through your app as each person now. You don't need to do anything."

For each person, walk every stage: **hear about it → arrive → the first minute → the main jobs → hear from the app → come back → when things go wrong.** For every step, note:

- **Where they are:** in the app, in their inbox, in a chat, in a notification, on another device.
- **What they do,** and what the app shows or sends.
- **Whether the app handles it today:** handled, partly, or missing. Point to the evidence (the file, the screen).

If you can run the app: open it as a brand-new person in a private window, at phone size, with no data. Follow every link the app makes. Use fake data and test addresses only. Never send anything to real people.

**Draw what exists.** If the app doesn't handle a step, mark it missing. Don't assume it's handled somewhere.

## Step 3: Check the 4 gaps

Go through each gap's checklist for each person, then add the other gaps you noticed (at most 5). For every finding, write:

- **The gap** (one of the 4, or "other" with a short name) and **the person.**
- **What happens today,** with the evidence.
- **Why it matters,** in one sentence, from the person's point of view.
- **How bad it is:** breaks the journey, hurts it, or polish.
- **The fix,** as what the person should be able to do, not a UI part. Good: "Open the exact gift from the link, even when signed out." Not: "Add a redirect parameter."

Also note what the app already does well.

## Step 4: Draw it

Build **one self-contained HTML page**, `full-journey-map.html`: everything inline, no external files or libraries, readable on a laptop without zooming, printable. Draw the diagrams as inline SVG. Use a neutral diagram style, not the app's look, so nobody mistakes the map for a design. Add a short contents bar.

1. **Summary.** How many steps the full journey has, how many the app handles today, how many are missing. A count per gap, other gaps included. The 3 fixes that matter most.
2. **The journey.** One lane per person, steps left to right through the stages. Mark **where** each step happens (app, inbox, chat, notification), and shade everything outside the app as one band, so it's obvious how much of the journey happens outside it. Mark each step handled (solid), partly (dashed) or missing (hollow, highlighted).
3. **The gaps.** One card for each of the 4 gaps with its findings, worst first, then an **Other gaps** card (or "none found").
4. **Entry points.** A table: way in → where it lands today → what happens when signed out → where it should land.
5. **Messages.** A table: event → who → channel → sent today? → what it should say and where its button goes. Then a short list of what must never be sent.
6. **Initial states.** Each key screen: what it shows empty today → what it should show, and the one action it should make obvious.
7. **Fallbacks.** A table: step → what can go wrong → what the person sees today → what they should see.

Add a legend, the date, and what you read (files, and whether you ran the app), so anyone can tell later whether it's out of date.

Save the findings as text in `full-journey-map.md` too, so the work can be picked up later.

Open the page for the user: as an artifact or preview if you can, otherwise tell them which file to open.

## Step 5: Pick the fixes

In chat, list the findings worst first, one line each, and recommend which to fix now.

🛑 The user picks. They may also add things you missed.

For each picked fix:

- Say in one or two lines what you'll change.
- When there's more than one good answer (an empty first screen, what a person sees when a gift is already taken), offer **three ways: a familiar one, a simpler one and a bold one**, and let the user pick. If the `ui-rule-of-three` skill is installed, use it.
- If the app needs to send messages and has no service for it, ask the user which email or messaging service they use. Don't pick one for them.
- Keep any key or password in an environment variable, never in the code.

🛑 Apply only after a yes.

After the fixes, walk the affected steps again, update `full-journey-map.html` and `full-journey-map.md`, and add a short "Changes after the map" list at the bottom of the page.

## Finish

Recap in 3–5 bullets: how many steps the journey has, what was missing (the 4 gaps and any others), what you fixed, what's left open on purpose. Suggest running `/full-journey-map` again after big changes, or before sending the app to real people.
