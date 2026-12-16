# Fingerprints from deonmenezes/hinge-skill

Source: https://github.com/deonmenezes/hinge-skillAll (read at commit 70e1bf4, Dec 16, 2026) and the demo video in the author's X post. These are writing-style tendencies, not unique signatures. A thoughtful human can write exactly like this.

## What the public skill tells the model to do

- Default voice: "casual, warm, lightly playful, and one or two short sentences."
- Comments: "Pick one concrete detail that invites a story, opinion, or playful choice." Choose the prompt that "gives the other person an easy way in."
- Replies: "Answer their last question first. Pick up one detail from the thread." "Avoid turning every reply into another interview question."
- Quality check: "the line depends on this particular prompt, sounds natural aloud, and makes no invented claims about the user. Cut generic praise, canned pickup lines, and explanations of the joke."
- "Use emojis sparingly."
- "Keep names, handles, phone numbers, workplaces, and precise locations out of the draft." So agent drafts tend to avoid specifics like place names or workplaces.
- Plans: "Only suggest a date when requested. Use the user's actual availability. Leave times and venues open if unknown."
- Boundaries: "If someone declines or asks for space, suggest leaving it there."

## Its own examples

| Input | Draft |
|---|---|
| Prompt: "I make a spreadsheet for every holiday." | "Where does getting lost for two hours go on the spreadsheet?" |
| Match: "I won the pub quiz but completely carried my team." | "How many of them are getting traded before next week?" |

Pattern: reuse one noun from the other person ("spreadsheet", "team") and add a playful hypothetical question. Short, clean, ends with "?".

## The overnight experiment (from SKILL.md "How I did it")

- Hinge ran on an iPhone shown on a MacBook via iPhone Mirroring; a Python script on a Windows PC watched the Mac over TightVNC and sent clicks, scrolls and keystrokes over SSH.
- It checked for the verification badge first; for verified profiles it stitched four screenshots, and Claude decided like or skip against the author's preferences.
- Likes came with "a short comment based on one of their prompts."
- It read the text box back before sending because autocorrect changed words, and was taught to catch typos. So messages are typo-free.
- "I let it run overnight and reply to matches too." Overnight and evenly timed replies are a timing signal.
- The author's X post reports 400+ likes with custom prompts, 60+ matches and 10+ date nights scheduled in one night.

## Chat seen in the demo video (low resolution, partial)

The agent's replies (purple bubbles) read roughly:

- "Haha so the ... How long have you been in Mumbai? 😂"
- "Oh nice, ... How are you liking Mumbai so far? 😂"
- Draft in the text box: "Haha fair 😂 What's been the toughest part so far?"

Pattern: short reaction opener ("Haha", "Oh nice"), one 😂, then a single follow-up question about the detail the other person just mentioned.

## Preferences template

The repo's `preferences.example.md` asks the user for tone, "two short lines that sound like me", interests, dealbreakers, emoji and punctuation style, preferred length, and when they're comfortable suggesting a date. An agent following it will be very consistent in length, emoji and punctuation across many messages and days.
