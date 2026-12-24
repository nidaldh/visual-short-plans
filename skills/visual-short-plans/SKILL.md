---
name: visual-short-plans
description: "Use whenever presenting a plan, a design, a report of finished work or a decision question to the user: lead with something to look at, very few words, one decision at a time."
---

# Showing a plan, a report or a decision

Assume the user does not read long plans or details. When they want details, they open them themselves. Write in the user's own language.

## The message itself
- At most about 6 short lines. Lead with the outcome in one sentence, then a link to something to look at.
- No file names, branch names, commit ids, test counts or how the work was done, unless it changes the user's decision.
- Say plainly what is built and what is not, what is live and what is not, and what was not tried (for example on a real phone or a real printer).
- All details go in a reference document behind a link. Never paste them in the message.

## A plan
- Lead with something to look at: a story told on rough app screens (for example one day in the life of a user), short cards, or a picture. Very few words on each.
- The long technical plan is only the reference, saved as a file and linked once.
- End with at most one question.

## Screens
- Draw every new screen on a design canvas, or as a simple HTML page if there is no canvas tool. Cover every device size the product supports.
- Show every existing screen that changes before and after, with the changes numbered on it.
- Before redrawing a screen, list from the code what today's screen shows (columns, attributes, filters, sorts, actions) and drop none of it.

## A report of finished work
- Real screenshots from the app itself, before and after, on every device size it supports, on one page, with a few words.
- Then three short lines: what passed, what was not tried, your advice.
- If the work has no screens, show a small diagram or a before and after example of the result instead.

## A decision question
- One question at a time. Ask the next only after the user answers.
- Give a concrete example with real-looking numbers or names from the user's own domain (for a shop: a shirt bought for 30, sold for 50).
- Options A and B (C only if truly needed), one or two lines each, saying what it leads to.
- For each option, say what established products or companies in that domain usually do. If you don't know, say so; never invent a precedent.
- Mark your recommendation and argue it from what is correct in that domain. The amount of code change is never a reason.
- Say how many questions remain.
- Small details you chose yourself: list them in a few short lines and say the user can change any of them. Do not ask about each.

## Before sending, check
- Can the user decide or understand from the message alone in under a minute?
- Is there something to look at?
- Is there at most one question?
