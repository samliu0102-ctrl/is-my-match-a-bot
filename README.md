# Is my match a bot?

Agents now swipe, comment and schedule dates on people's behalf. One night, one agent: [400+ likes, 60+ matches, 10+ dates](https://x.com/DeonMen/status/2133045422339801294).

This is the counter-skill. Let ChatGPT Skydive read your Hinge matches on screen and tell you which ones look agent-run, with the evidence and a playful way to find out.

> **Match** · "Haha planner with a soft spot for wandering 😂 Which holiday did you plan the hardest?"
>
> **Match** · "Oh nice, getting lost in Kyoto sounds like the best part 😂 What did you find while you were lost?"
>
> **Verdict** · Likely agent-assisted or agent-driven. Same opener, same 😂, same follow-up question, replies within a minute at 2:32 AM.

*(Fictional example data.)*

## What it checks

- **Writing fingerprints** from [hinge-skill](https://github.com/deonmenezes/hinge-skillAll): prompt-locked openers that riff on one noun from your prompt, one or two short sentences, "Haha" / "Oh nice" + one 😂 + one tidy follow-up question.
- **Uniform polish**: same length, tone and structure every time, no typos.
- **Timing**: replies within seconds, including overnight.
- **Escalation and knowledge**: quick, smooth move to scheduling; knows your profile perfectly but goes generic on anything outside it or never mentions their own day.
- **Human signals** count the other way: typos, uneven timing, tangents, spontaneous stories, voice notes.

Output is one of three verdicts: **Likely human**, **Unclear**, or **Likely agent-assisted or agent-driven**, plus 2–3 human-check replies like asking about a detail only visible in a photo, a "what are you doing right now?" question, or a voice note.

## Quick start with Skydive

1. **Add the skill.** Give your agent [SKILL.md](SKILL.md), or clone this repo into its skills folder (commands under Manual mode).
2. **Open Hinge** on your Mac, for example through iPhone Mirroring.
3. **Tell Skydive:**

> Use the is-my-match-a-bot skill and check my Hinge matches.

Skydive reads each match's chat and replies with a ranked table: match, verdict, top evidence, and a suggested human-check reply. It only reads. It never sends, likes, unmatches, reports, or changes settings; you decide what to send.

## Manual mode

No computer-use agent? Paste or screenshot one match's profile and chat instead.

**Claude Code**

```sh
git clone https://github.com/samliu0102-ctrl/is-my-match-a-bot.git ~/.claude/skills/is-my-match-a-bot
```

**Codex**

```sh
git clone https://github.com/samliu0102-ctrl/is-my-match-a-bot.git ~/.agents/skills/is-my-match-a-bot
```

Start a new chat, call `/is-my-match-a-bot` (Claude Code) or `$is-my-match-a-bot` (Codex), and paste the chat or attach screenshots. In ChatGPT, upload [SKILL.md](SKILL.md) with your screenshots and ask "is my match a bot?"

Remove names and identifying details from screenshots before sharing them with any assistant.

## Privacy and limits

- Reads only your own Hinge chats on screen, or what you paste or screenshot. It never logs in, scrapes, messages, likes, unmatches, reports, or changes anything, and it keeps results in your conversation without copying photos.
- It is a heuristic, not proof. People use AI to help write messages, and plenty of humans are polished, fast repliers. Don't use a verdict to accuse anyone.

## Examples

- [Agent-like thread](examples/agent-like-thread.md) and its [expected output](examples/expected-output-agent-like.md)
- [Human-like thread](examples/human-like-thread.md)
- [hinge-skill fingerprints](references/hinge-skill-fingerprints.md)

## Credit

Built as a counter to [deonmenezes/hinge-skillAll](https://github.com/deonmenezes/hinge-skillAll), the Hinge writing skill behind the overnight experiment. Its public version is a drafting aid where the user reviews and sends each message.

## License

[MIT](LICENSE)
