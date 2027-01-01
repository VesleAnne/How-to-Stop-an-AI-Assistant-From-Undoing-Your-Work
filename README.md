# These are templates for my article "Stop your AI assistant from undoing your work"

Two small files that keep an AI coding assistant from quietly rewriting what already
works. Copy them into your project and you are done.

## The problem

You ask for one small change. The assistant hands back the whole file, rebuilt from
scratch. Most of it comes back intact — which is why nobody notices — but each pass
drops a detail, renames something, or "improves" logic that was written that way on
purpose. Twenty changes later, something that used to work does not, and you cannot
say when it stopped.

## The files

| File | What it does |
| --- | --- |
| `AGENTS.md` | Rules the assistant reads before every change: edit one part, never rewrite, show a diff, say what was removed |
| `FEATURES.md` | A list of what already works, which doubles as your checklist after each change |

Copy both into the root of your project. Most AI coding tools read `AGENTS.md`
automatically. Working in a plain chat instead? Paste it at the top of each new
conversation.

**Save a copy every time the project works.**

Use Git if you know it — `git commit` after each working change, `git diff` to see
exactly what the assistant touched. If you don't, a folder is enough:

    versions/
      2026-12-20-menu-and-search.html
      2026-12-22-filters.html
      2026-12-27-sortable-table.html

Copy it the moment it works, not later. Later is how you end up with twenty files and
no idea which one was correct.

## The loop

1. Start from the last saved working version
2. Ask for one scoped change, naming the part to edit
3. Read the diff — is anything here outside what you asked for?
4. Check the file didn't shrink
5. Run through `FEATURES.md`
6. Works? Save it. Doesn't? Throw the change away and ask again, more narrowly

## Licence

Public domain. Take it, change it, no attribution needed.