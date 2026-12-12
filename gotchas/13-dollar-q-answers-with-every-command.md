# $Q answers with a list of every command

> The long list is what may follow a finished command. An unknown word gets a syntax error.

**E3D prints:** `(no error — $Q prints the whole command list)`

**Commands:** `UNDODB` **Verified** · `MARKDB` **Verified**

## What you see

You ask `UNDODB $Q` what the command takes. E3D prints `ALL`, a few number forms, `Text` — and then more than a thousand words: `'MA/RKELE'  'UNM/ARK'  'FOR/WARDS' …`. It looks as if `$Q` answered with garbage.

## Why

The long list is every command of the build: what may come *after* yours. `$Q` prints what a command still accepts and then everything that can follow it. `UNDODB` **Verified** and `MARKDB` **Verified** accept something, so their options come first. A command that takes nothing more prints the list alone.

A word that is not in the grammar gets no list at all. There is no `UNDO` command, and `$Q` after it gives `(47,15) CP: Syntax error` — see [there is no UNDO command](../gotchas/04-there-is-no-undo.md).

## The rule

Read an answer from left to right: the first words are what the command takes; the long list only means "and then any command". A syntax error means the word cannot start a command line there: it is unknown, or it needs another word in front of it (`EVAR` is asked as `Q EVAR`).

## Check it yourself

Nothing changes: `$Q` only asks. The three answers were checked in E3D 3.1.12 on 12 December 2026.

```
UNDODB $Q
MARKDB $Q
```

The third answer is the syntax error:

```
UNDO $Q
```
