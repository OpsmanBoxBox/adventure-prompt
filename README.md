# Adventure Prompts

Prompts that turn any AI chat (Claude, ChatGPT, Gemini, Copilot, and others) into a storyteller that runs a real interactive adventure. You make the choices; the AI keeps a hidden plot, a living world, characters with their own agendas, and consequences that stick.

Every prompt in this repo is plain Markdown. There's nothing to install.

## Which prompt to use

| Prompt | Who's playing | Best for |
| --- | --- | --- |
| [solo-adventure.md](solo-adventure.md) | One player | Your own story, at your own pace. You control the hero (or a whole party). |
| [coop-adventure.md](coop-adventure.md) | A group of 2 or more | Friends or family sharing one chat. Each player has a character card, and the storyteller calls on everyone in turn. |
| [couples-adventure.md](couples-adventure.md) | A couple | Two partners as a team. It gets to know the two of you first, then builds an adventure (or a TV show or reality competition to join) with physical, emotional, mental, and shared moments, plus a romance setting you choose. |

## How to use one

1. **Open a new chat** with any AI. A fresh conversation works best.
2. **Paste the whole prompt** into the first message. Open the file, copy everything, and paste it. If your chat supports file uploads, you can attach the `.md` file instead.
3. **Add a line after it**, like *"Let's start an adventure"* or *"Surprise me."*
4. **Answer the setup questions.** The storyteller leads with examples, and you can skip anything. When it's ready, it shows a 🔒 **Story Lock** to show the story is decided and waiting, then starts Scene 1.
5. **Play.** Type what your character says. Put actions in `*asterisks*` or `(parentheses)`. Use `((double parentheses))` to talk to the storyteller outside the story.

For a group or a couple, everyone can sit together with one person typing, pass a device around, or post in a shared chat. The storyteller always says whose turn it is.

## Handy commands

Type these anytime. Exact wording doesn't matter.

* **recap:** what you know so far
* **hint:** a gentle nudge when you're stuck
* **imagine:** a picture of the current scene (or an image prompt if your chat can't draw)
* **faster, slower, lighter, darker, funnier, spicier, tamer**, and similar: retune the story without starting over
* **skip that:** cut past something you'd rather not see
* **change style:** switch between multiple choice and free typing
* **story check:** a spoiler-free check that the story is still on track
* **reveal:** see the sealed plot, spoilers and all
* **save:** a short handoff you can paste into a new chat to keep going

The co-op and couples prompts add a few more, like **roster** or **us** (your characters), **vote**, and **pause**.

## Tips

* **Long adventures fill up a chat.** When the main story ends (or anytime with **save**), ask for a handoff, then paste the prompt plus the handoff into a new chat to continue with full detail.
* **The sealed notes are real.** The block under the Story Lock is the plot, encoded so you don't spoil it by accident. Decode it from Base64 anytime to confirm the story was set from the start.
* **Results vary by AI.** Stronger models follow the rules more closely. If the storyteller drifts, try **story check**, or remind it to follow the prompt.

## License

[Apache 2.0](LICENSE)
