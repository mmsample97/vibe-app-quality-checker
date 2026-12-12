# Vibe App Quality Checker

Check an AI-built app before it goes live, against 5 common quality problems, and get a pass or fail report with evidence and fixes.

Give Claude a folder of app files, a demo link, or a description of the app plus code access. Claude goes through the 5 checks, marks each one with the evidence it found, and says plainly what it could not verify instead of guessing. It is made for simple apps built with AI help: a few screens, a database, and real users who expect the app to work first time.

## The 5 checks

1. Bottom navigation is clear
2. Save actions feel instant
3. Lists load in pages, not all at once
4. Database calls are not excessive
5. Heavy work runs in the background

It also gives separate quality notes: no AI slop layouts, consistent number formatting, plain readable labels, and no placeholder data shown as real.

## Example prompts

1. "Check my app with vibe-app-quality-checker. Here is the folder of app files. It is a booking app for a small salon and it goes live next week."
2. "My AI-built store app feels slow and confusing. Run the quality check on this demo link and list the blockers first."
3. "I am handing this app to a client on Friday. Check it and tell me what to fix before handoff, in plain words."

## How to use it

1. Install the plugin.
2. Give Claude your folder of app files, demo link, or a description of the app plus code access.
3. Read the report. Fix the blockers first: a failed save that silently loses user work always blocks a Ready verdict.

Some checks need code access, and the report lists them separately if you only gave a demo link. For example, counting database calls per screen cannot be proven from outside.

Never paste real passwords, API keys, tokens, or customer records. Replace secrets with the word REDACTED.

## Read-only limits

- It checks and reports. It does not redesign your app.
- It will not mark a check as passed without evidence.
- It will not invent statistics, user counts, or performance numbers.
- It will not test with real user data, or submit a real payment, unless you say it may.

## Data handling

This plugin is instructions only. It collects no data, stores no data, and sends nothing to any outside service. It uses only what you share in your Claude conversation.

## Files

- `skills/vibe-app-quality-checker/SKILL.md` - the full skill: instructions, checklist, hard rules, and report format.
- `SKILL.md` - the same skill at the repository root, for AI agents that read a root skill file.

## Optional paid version

This free plugin gives the full quality check. A separate paid version adds a ready fix kit with templates, examples, and a client-ready report:

- Agensi: https://www.agensi.io/skills/vibe-app-quality-checker
- PromptBase: https://promptbase.com/skill/vibe-app-quality-checker

## License

MIT - free to use and adapt. If you improve it, a credit is appreciated but not required.
