# Working on this project

A static browser app: `index.html`, `animator.css`, `app.mjs`. `app.mjs` is a
compiled Gleam/Lustre bundle; its Gleam source is not in this repository. Keep
edits to it small and targeted, and never reformat it.

## Roles

**Codex is the lead.** It plans the work, splits it up, decides who does what,
reviews every change, and gives the user the final result.

**Claude Code is the teammate.** It does the task the lead sends, then reports
back. If you are Claude Code, do only that task: do not start Codex or another
Claude Code, and do not commit or push.

## How Codex works with Claude Code

For anything beyond a small fix:

1. Make a short plan and run `git status` before handing work over.
2. Send Claude Code one clear task: the goal, the files it may change, and how
   to tell it is done.
3. Do not edit those files until Claude Code finishes. Only one agent edits at
   a time.
4. Read the result with `git diff`, check it in the browser, then accept it,
   fix it, or send it back.

Ask for a plan or a review (no edits):

```bash
claude -p "You are the teammate; Codex is the lead. Review app.mjs for bugs. Do not edit files." --permission-mode plan
```

Hand over a coding task (may edit files):

```bash
claude -p "You are the teammate; Codex is the lead. TASK. Only change FILES. Done when CHECK. Report what you changed." --permission-mode acceptEdits
```

Send follow-up feedback on the last task:

```bash
claude -c -p "FEEDBACK" --permission-mode acceptEdits
```

Never use `--dangerously-skip-permissions`. If `claude` is missing, signed out,
or blocked, tell the user instead of pretending it helped.
