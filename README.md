# House rules for Claude: your personal CLAUDE.md generator

Create your own CLAUDE.md by answering a few simple questions. There is no blank page and no guessing what to include.

**[Use it in your browser](https://sayantan92sanyal.github.io/house-rules/)** or [open it on Claude](https://claude.ai/artifact/Uy9S8Qy3fwo75iv5XDH6iZ).

![The home page, showing a house with seven labelled floors](docs/home.png)

## What is a CLAUDE.md?

It is a short text file of standing instructions for Claude. Claude Code reads it at the start of every session. In the Claude app, the same text goes into your saved instructions and applies to all your chats.

Without one, you type the same corrections again and again: keep it short, do not flatter me, do not make up numbers. With one, you write them down once.

## How it works

1. **Pick a starting point.** Choose Everyday, Developer, Writer, Business and data, or Student, or start blank.
2. **Answer the questions.** Each section adds a floor to the house, and your rules appear beside it as you go. Use the + button to add your own answers.
3. **Copy your rules into Claude.** The last step shows you where they go.

![The builder, with the house on the left, questions in the middle and the finished rules on the right](docs/builder.png)

## What it asks

| Floor | What it covers |
| --- | --- |
| You | Who you are, what you know and what you are still learning |
| Style | Length, tone, format, how to explain new things, what to leave out |
| Honesty | When to push back, admit doubt and show sources |
| Working | When to ask, when to plan and when to just start |
| Guardrails | What needs your approval, and what must never happen |
| Your work | Rules for writing, coding, research, data, planning, learning, or uses you add |
| Your own | What Claude keeps getting wrong, and your shortcuts |

## Where to put your rules

**Claude app, on any plan.** Select **Copy my rules**. In Claude, open Settings, then Your Claude, and paste under Instructions.

**Claude Code.** Select **Copy setup message** and paste it into a session. Claude creates the file for you and asks before changing one you already have. You can also download `CLAUDE.md` and save it yourself:

| System | Location |
| --- | --- |
| macOS and Linux | `~/.claude/CLAUDE.md` |
| Windows | `%USERPROFILE%\.claude\CLAUDE.md` |

Rules in that location apply to all your projects. Claude treats them as guidance, not as a lock. To block an action completely in Claude Code, use [permission rules](https://code.claude.com/docs/en/permissions).

## Privacy

There is no account, no server and no tracking code. Your answers are kept in your own browser, and they leave the page only when you copy or download them. The page loads its font from Google Fonts, so your browser contacts Google for that.

Do not put passwords or keys in your rules.

## Run it on your computer

The whole tool is one HTML file, with nothing to install or build.

```bash
git clone https://github.com/sayantan92sanyal/house-rules.git
cd house-rules
python3 -m http.server 8000
```

Then open <http://localhost:8000>. Opening `index.html` directly also works in most browsers.

## Change the questions

All the questions are in one list in `index.html`, named `S`. Each option has three parts: an id, the label on the button, and the rule it writes.

```js
['short', 'Short by default', 'Keep answers short. Go longer only when I ask or the task needs it.']
```

Add a line to add an option. The starting points are in the list named `P`, just below. Keep existing ids as they are, because saved answers in people's browsers depend on them.

## Contributing

Ideas for better questions and clearer rules are welcome. Open an issue, or send a pull request with a short note on the problem your rule solves.

## License

[MIT](LICENSE)

House rules is an independent project. It is not made or endorsed by Anthropic. I built it with Claude.
