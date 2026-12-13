---
name: agentic-author
description: Write a whole book with an AI agent — fiction or nonfiction — one piece at a time, with the author approving every piece. Starts with a short click-to-answer interview (title, fiction or nonfiction, genre, core idea, reader, length, voice), then plans the book, writes each piece or scene into a review area, and only adds it to the book after approval. Nonfiction gets sourced facts and an editor's review per chapter; fiction gets a story bible, a continuity log and scene-by-scene writing. Use when the user wants to write, plan or continue a book, novel, novella, memoir or long nonfiction work with an agent, or says "help me write my book", "start a novel", "next chapter" or "continue my book".
---

# Agentic Author

Write a full book with an agent, piece by piece. The author decides; the agent drafts. Nothing joins the book until the author approves it. Works for fiction and nonfiction: one shared loop, two tracks.

**The flow:** interview → Book Brief → plan the book → write one piece → in review → author approves → added to the book → next piece. After a chapter's last piece: chapter review, then optional figures, then the next chapter.

## Principles (both tracks)

1. **The author decides.** Approval is per piece and per chapter. Never skip ahead, never add unapproved text to the book.
2. **One spine.** Nonfiction: one argument runs through every chapter. Fiction: one story question drives every scene.
3. **Show, then name.** Nonfiction pieces open on a real, specific story, then name the idea. Fiction scenes open in motion, in a character's point of view.
4. **Truth in nonfiction.** Every fact has a source. Check figures at the source before they go in; if you cannot, leave them out or mark them plainly.
5. **Consistency in fiction.** The story bible and continuity log are the truth about the world. Check them before every scene; update them after every approved scene.
6. **Human voice.** Varied sentence length, concrete detail, no stock phrases, no filler, no lists where prose works. Rules: `references/voice.md`.
7. **Original work only.** Never copy or closely imitate passages from published books, lyrics or poems. Real people in nonfiction are described fairly and from sources. Never guess anyone's pronouns; use names or neutral words unless a source or the author states them.
8. **Short messages.** Lead with where things stand, then one question. Never paste the full piece into the chat; point to the review area.

## Every question is click-to-answer

Every question in this skill — the interview, approvals, choices between options — is multiple choice that the author answers by clicking:

- Use the agent's built-in question tool that shows clickable options. 2–4 options per question, the recommended one first and marked "(Recommended)".
- Every question has **"Other — type your own"** so the author is never limited to the list. Title and core idea are free text first, with tappable suggestions.
- "You decide" is always fine: take the recommended option and write it in the Book Brief as a default the author can change.
- No question tool → one question per message, options numbered 1–4, reply with one number or own words. Never list several questions and ask for coded replies like "1a 2c".

Details and the full question list: `references/interview.md`.

## Step 1 — Start or resume

- **New book** → interview (step 2).
- **Existing book** → read the Book Brief, then the latest progress: last approved piece, what is in review, open chapter review. Say in two lines where things stand and ask one question: continue with the next piece?

## Step 2 — Interview → Book Brief

Ask, in order, skipping anything the author already said: title, kind (fiction · nonfiction · memoir), genre, core idea or premise, reader, length, voice (and for fiction: point of view and tense), spelling, where to write, what to approve (each piece or each chapter). Questions and options: `references/interview.md`.

Write the answers into the **Book Brief** (`templates/book-brief.md`). Show it in five lines or fewer and ask: approve, or change something? The Book Brief is the source of truth; when the author changes an answer later ("switch to first person", "make it 60,000 words"), update it and follow it from the next piece on.

## Step 3 — Set up the manuscript

Where the author chose in the interview:

- **A living document** (when the agent can make one): one tab per chapter, an **In review** tab for the current piece, an **Editor's review** tab, and a **Book Brief** tab.
- **A folder of files**: the Book Brief, one file per piece in a manuscript folder (named by chapter and piece number, for example chapter 03, piece 2), an in-review file, an editor-review file, plus the sources list (nonfiction) or the story bible and continuity log (fiction). Start each from the matching template in `templates/`.

## Step 4 — Plan the book (track)

- **Nonfiction or memoir** → `references/nonfiction.md`: thesis, outline as one arc, outline review, evidence pass, length plan.
- **Fiction** → `references/fiction.md`: premise, story bible, plot outline (acts → chapters → scenes), length plan.

Get the plan approved part by part before writing. Length plan default: divide the target words across chapters, about 4–6 pieces or scenes per chapter, 900–1,500 words each.

## Step 5 — The writing loop (one piece or scene at a time)

1. **Prepare.** Re-read the Book Brief, the chapter plan, and the last approved piece. Fiction: check the story bible and continuity log for everyone and everything in this scene.
2. **Write the piece** to its track's shape (nonfiction piece or fiction scene, see the track reference), in the Brief's voice and spelling, ending with a line that leads to the next piece.
3. **Put it in review.** Into the In review area, never straight into the book.
4. **Tell the author**, in four short lines or fewer: the opening, the main point or what changes in the scene, the length, and anything left out or uncertain (an unverified figure, a continuity question). Then one clickable question:
   - Approve — add it and write the next piece (Recommended)
   - Approve, but stop here for now
   - Change something (Other — type your notes)
5. **On approval** → move it into its chapter. Fiction: update the continuity log (new facts, who knows what, timeline, objects, injuries, names). Nonfiction: add its sources to the sources list. Then write the next piece, unless the author chose to stop.
6. **On changes** → revise, put it back in review, report what changed in one line.

If the author approves per chapter instead of per piece, write the chapter's pieces into review one after another and ask once at the end of the chapter.

## Step 6 — Closing a chapter

- The last piece ties the chapter together. Nonfiction: it states the chapter's named principle, with a short "Principle in practice" box. Fiction: it resolves or raises the chapter's question and ends on a hook into the next chapter.
- Tie in earlier material only where it fits naturally. If a tie feels forced, leave it out and suggest it to the author instead.

## Step 7 — Chapter review (after the last piece is approved)

Review the whole chapter as an expert book editor, using the checklist for the track in `references/editor-review.md`.

1. Mark each fix as a suggestion in the chapter, grouped (nonfiction: factual fixes, reading fixes; fiction: continuity fixes, craft fixes). Put the full review in the Editor's review area.
2. Report: pass or not, how many fixes, the main ones in plain words. Ask one clickable question: accept all fixes (Recommended) · let me choose · skip.
3. On approval, apply the fixes.

## Step 8 — Figures and extras (optional)

After a chapter's fixes, offer figures only where they truly help the reader. Nonfiction: comparison, process, timeline, chart of real numbers, principle diagram. Fiction: map, family tree, timeline, cast list — only if the author wants them. Rules: `references/figures.md`. Then start the next chapter.

## Finishing the book

When the last chapter is approved: a whole-book review (spine, pacing across chapters, repeats, ending), then front and back matter the author wants (title page, contents, acknowledgements, notes and sources, about the author). Each goes through review like any piece.

## Standing directions

- Research freely and add evidence or ideas where they strengthen a nonfiction book; ask before adding a new subplot or character to fiction.
- Keep the author's own stories, names and projects exactly where they asked for them.
- If the author gives a standing direction ("no profanity", "short chapters", "keep brand names out"), add it to the Book Brief under Standing directions and follow it every time.

## Red flags — stop and correct

| Thought | Reality |
|---|---|
| "The piece is good, I'll add it to the book" | Only the author approves. It goes to review. |
| "I'll ask five questions at once with letters" | One clickable question at a time, with "Other". |
| "This statistic sounds right" | Check it at the source or leave it out. |
| "She had blue eyes in chapter 2… probably" | Check the story bible. If it isn't there, ask, then record it. |
| "I'll paste the whole scene in chat" | Point to the review area; send four lines. |
| "I'll write it in the style of a famous author's actual text" | Original prose only. A general mood or genre is fine; copying is not. |
