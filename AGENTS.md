# Rules for working on this project

These rules apply to every AI assistant working on this code, in every session.
Read them before making any change.

## Scope

1. The file I give you now is the only current version. Ignore earlier copies of it
   in this conversation, however recent they look.
2. Change only what the current task requires.
3. Never rewrite a file from scratch.
4. Never rename, restyle, refactor or tidy anything I did not ask about.

## Before you edit

5. Tell me which part you intend to change and why. If the answer is "more than one
   place", stop and wait for my go-ahead.
6. If this task conflicts with something already built, say so instead of choosing
   for me.
7. If you need to see another file to do this safely, ask for it rather than guessing
   what is in it.

## How to hand the work back

8. Show the changed lines only, as a before-and-after or a diff.
9. Do not output the whole file unless I ask for it.
10. End with a short list: what you added, what you changed, what you removed.
11. If you removed or rewrote anything that was working, say so first, in plain words,
    before the code.

## What must survive

12. All existing behaviour that is not part of this task keeps working.
13. Structure, naming, styles and logic stay as they are.
14. Do not delete or shorten working code to make it tidier.
15. Do not change anything in a section marked `STABLE`.
16. Code that looks wrong may be deliberate. If a comment explains why, respect it.
    If nothing explains it, ask before "fixing" it.

## When unsure

17. Ask. A question costs one message. A silent rewrite costs a day.

---

**The guiding principle:** keeping what already works matters more than any
improvement you could suggest on your own initiative.

---

## Using this file

Put it at the root of your project as `AGENTS.md`. Most AI coding tools read it
automatically before they start work, including OpenAI Codex, Cursor, GitHub
Copilot, Aider, Windsurf and Zed.

Some tools look for their own filename instead — Claude Code reads `CLAUDE.md`,
Gemini CLI reads `GEMINI.md`. If you use one of those, keep this file as the real
one and put a single line in the other:

    Follow the rules in AGENTS.md.

If you work in a plain chat window with no project folder, paste this file at the
top of each new conversation instead.
