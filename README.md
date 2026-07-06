# Prologue - PR Writer

**Status:** Concept / early prototype. Not fully built.

In a play, the prologue sets the scene, explains the background, and tells the audience exactly what they need to know before the curtain rises.

That's what a good PR description should do too — and most don't.

## The problem

Good code review starts with good context, but most PR descriptions are an afterthought — a list of changed files, maybe a one-line summary, written quickly right before requesting review.

That means the reviewer opens a diff with no real sense of why the change was made, what was considered and rejected, or where to even start looking. The context that would help them review faster and more accurately usually exists — it's just in the author's head, not in the PR.

I tend to write PR descriptions the way I'd write a small design doc — not just what changed, but why, and what I considered along the way. Partly for the reviewer, but honestly just as much for future me, six months later, trying to remember what I was thinking. Most people don't have time to write that way on every PR, even when it would help.

## The idea

A tool that gathers the actual context behind a change — the ticket or issue it's tied to, the relevant discussion, the parts of the diff that carry the most risk — and turns it into a clear, useful PR description automatically.

Not just a summary of *what* changed. A starting point for *why*, so a reviewer knows where to spend their attention before diving into hundreds of lines of code.

## Why this, and not just writing better descriptions manually

Writing a good PR description takes real effort, and it's the kind of thing that quietly gets skipped when someone's moving fast — not because engineers don't care, but because there's no consistent process forcing the context to surface in the first place. Automating the gathering part means the good description happens even on a rushed day.

## Status

This started as a personal prototype after noticing how much faster my own reviews went when the author had actually explained their thinking. It's not production-ready — right now it's a concept I keep coming back to, and I'm sharing it because it's part of how I think about reducing friction between AI-assisted development and human review.
