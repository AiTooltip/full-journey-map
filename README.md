# Full journey map: a free Claude skill that finds the 4 gaps AI always misses

AI builds screens. People live a journey. Your app can look finished on every screen and still fall apart the moment a real person uses it, because the gaps are **between** the screens, and some of them aren't even inside the app: the email people get, the link someone sends them, the moment something goes wrong.

`/full-journey-map` maps everything a person goes through to use your app, inside and outside it, finds the gaps, and helps you fix them.

Made by Jad at [AI Tooltip](https://aitooltip.com).

## The 4 gaps it checks

| Gap | The question |
|---|---|
| **Communication** | What does your app tell people, when, and where does each message take them? What must it never send? |
| **Initial state** | What does a brand-new person see before there's anything in the app? Do they know what to do in a few seconds? |
| **Entry point** | How do people arrive: a shared link, an email, a notification? Does each one open the right place (a deep link), even when they're signed out? |
| **Fallback** | What happens when things don't go perfectly: two people at once, an email that never arrives, changing your mind? |

Plus anything else it finds on the journey (at most 5, worst first): people not coming back, a long road to the main job, asking for trust too early, dead ends. It sticks to the journey, between screens and outside the app; for problems inside one screen, use a UX review.

## What it does

| Step | What happens | You |
|---|---|---|
| 1 | It reads your app and works out what it does, who uses it and their main jobs. | Say go, or correct it. |
| 2 | It walks the full journey as each person, from first hearing about the app to coming back a week later, including the inbox and the group chat. | Nothing. |
| 3 | It checks the 4 gaps, plus any other journey gaps, and notes what's missing, with the evidence. | Nothing. |
| 4 | It draws the whole journey on one page, `full-journey-map.html`, with every step marked handled, partly or missing. | Look at it. |
| 5 | It proposes fixes, worst first. For design choices it offers a familiar, a simpler and a bold way. | Pick. Nothing changes without your yes. |

It works on an app you've already built (it reads the code and, if it can, runs the app) or on a plan (`ux-brief.md` or `requirements.md`).

## Install

Install it per project, not in your Claude account.

### The easy way: paste the link

Open your app's folder in Claude Code and send:

> Install the skill from https://github.com/AiTooltip/full-journey-map into this project.

Then start a new session so the skill loads, and type:

```
/full-journey-map
```

### Or install it yourself

1. Download [full-journey-map.zip](https://github.com/AiTooltip/full-journey-map/raw/main/full-journey-map.zip) and unzip it, or clone this repo.
2. Put the `full-journey-map` folder inside your app's folder.
3. In your app's folder, run:

   ```bash
   mkdir -p .claude/skills && cp -R full-journey-map .claude/skills/
   ```

4. Start a new session so the skill loads, then type `/full-journey-map`.

## Don't want to install anything?

Ask your AI to list every step a new user goes through, from the first time they hear about your app to coming back a week later, including what happens outside the app. Then ask which of those steps your app actually handles, and go through the 4 gaps above.

## License

MIT. See [LICENSE](LICENSE).
