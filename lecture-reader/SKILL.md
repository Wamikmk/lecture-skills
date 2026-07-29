---
name: lecture-reader
description: 'Transform a raw YouTube lecture transcript (VTT auto-captions, SRT, or plain text) into a beautifully readable HTML study document with rendered LaTeX equations, imposed logical structure, visual-gap flags, and margin reading prompts. PRIMARY TRIGGER is the slash command "/lecture": when the user types this, ALWAYS trigger this skill. Also trigger on "/transcript" (alias) and on explicit phrases like "make this transcript readable", "clean up this lecture transcript", "turn this transcript into a study doc", "process the transcript from my script", or whenever the user uploads or pastes a lecture transcript and wants to read or study it. Reading front-end for the user''s WSL transcript-fetch script (ML, AI, data science, maths lectures). Do NOT trigger to summarize (this skill never summarizes), to drill or quiz (that is /drill), to build interactive visuals (that is /aha), or to typeset non-transcript content (that is /paper).'
---

# Lecture Reader

Turn a raw lecture transcript into one readable HTML study document. The transcript loses the visual channel and mangles the math; this skill repairs what is repairable (structure, equations) and honestly flags what is not (missing visuals). It never summarizes: a summary of a transcript is a worse transcript. The output preserves the lecture's full argument, just structured for a reader instead of a listener.

Output: one .html file per segment, in the user's established reading design (warm paper, serif, blueprint accents), saved to `./lecture-notes/` in the current working directory (create it if missing).

## Inputs it accepts

1. **An uploaded transcript file** (.vtt, .srt, .txt, .md).
2. **Pasted transcript text** in the message.
3. **Bare invocation** ("/lecture" with nothing): ask for the transcript in one line. Do not proceed empty.

## Workflow

### Step 1: Clean deterministically

Run the bundled cleaner on the raw input:

```bash
python3 ~/.claude/skills/lecture-reader/scripts/clean_transcript.py <input_file> -o /tmp/lecture-clean.txt --anchors
```

It auto-detects VTT / SRT / timestamped-plain / plain, strips timestamps and cue metadata, deduplicates the rolling-overlap lines that YouTube auto-captions produce, joins fragments into sentences, and reports word count and estimated lecture minutes. If input was pasted, save it to a file first. Read the cleaned output, not the raw file. Each paragraph of the cleaned file starts with its source timestamp, `[M:SS]` or `[H:MM:SS]`. These are position metadata, not content. Never copy an anchor into body prose. Use them only to fill `.gap .ts`, the segment map rows, and the resume line in Step 5.

### Step 2: Size the job

Estimated minutes come from the cleaner (~150 words per minute).

- **Under ~45 minutes (~7,000 words):** process the whole transcript into one document.
- **Longer:** split at topic boundaries into segments of roughly 20 to 30 minutes each. Emit the document for segment 1, and open it with a segment map (a `.rows` list of all segments with their rough timestamps and one-line topics). Tell the user to say "next" for the following segment. Never cram a multi-hour lecture into one document; an unfinishable document is a failed one.

Segment boundaries are anchor timestamps, not word counts. The segment map lists each segment's start anchor.

```html
<div class="rows">
  <div class="row row-now"><div class="row-name">0:00</div><div class="row-desc">Gradient descent and step size</div></div>
  <div class="row"><div class="row-name">24:10</div><div class="row-desc">Momentum and Adam</div></div>
</div>
```

### Step 3: Reconstruct (the model pass)

Read the cleaned text and do three things in one pass:

1. **Classify.** Break the flow into blocks and tag each: SETUP (problem being motivated), DEFINITION, DERIVATION, CLAIM, EXAMPLE, ASIDE (tangents, admin, jokes). Filler that carries nothing is dropped silently. Asides are kept but rendered visually quiet so the eye can skip them. Do not reorder the lecture; impose headings on the existing order.
2. **Rebuild equations.** Every spoken equation ("soft max of q k transpose over root d k") becomes proper LaTeX. Under each display equation, write a one-line plain-words gloss saying what it does and why ("divide by \(\sqrt{d_k}\) so large dot products do not saturate softmax"). If the speech is too mangled to reconstruct confidently, render the best guess and mark it `.eq-unsure` with a note; never silently invent math. Use standard notation for the field even if the ASR text differs.
3. **Flag visuals.** Wherever the lecturer references something visible ("as you can see here", "this plot", "on the board"), insert a gap box stating what the visual most likely showed and the timestamp so the user can jump to it in the video. Do not fabricate detailed descriptions of visuals; state the likely type and role in one or two lines. Take the timestamp from the anchor opening the paragraph that contains the reference, and mark it approximate. If that paragraph has no anchor, omit the timestamp rather than estimating one.

```html
<div class="gap">
  <p class="tag">Missing visual</p>
  <p><span class="ts">~12:30</span> Loss surface contour plot; the lecturer traces the descent path across a ravine to contrast plain SGD with momentum.</p>
</div>
```

Omit the `.ts` span, keeping the rest of the box, when the transcript had no timestamps.

**When you know the video URL or ID, make the timestamp a deep link** so the flagged visual is one click away instead of a manual scrub. Wrap the timestamp text in an `<a>` inside the `.ts` span, never around it, and always open in a new tab so the document survives the click:

```html
<span class="ts"><a href="https://www.youtube.com/watch?v=VIDEO_ID&amp;t=750s" target="_blank" rel="noopener">~12:30</a></span>
```

`t` is in whole seconds: `H*3600 + M*60 + S`, so `12:30` is `750s`. The `~` stays in the link text; it never goes in the `t` value. Compute it, do not eyeball it. Write the query separator as `&amp;` inside the `href`; a bare `&` is invalid HTML in an attribute even though browsers forgive it. The link text stays the human-readable timestamp; only the `t` value is in seconds. The template styles these to read as the timestamp they already are, so do not add link classes or inline colour. Same treatment applies to a `.row-name` start time in the segment map.

Link only when the user gave a URL or ID, or the skill that called you did. Never guess an ID from the lecture title; a wrong video is worse than no link, so fall back to the plain `<span class="ts">` form.

### Step 4: Typeset

Copy `~/.claude/skills/lecture-reader/assets/lecture-template.html` and fill only the content inside `.wrap`. Keep the CSS byte-identical. The template extends the user's paper design with lecture components; read the comment block at the top of the template for the component list and usage rules:

- `.eq` for display equations with `.gloss` underneath (MathJax renders `\( \)` and `\[ \]`).
- `.gap` for missing-visual boxes, with the anchor timestamp in a `.ts` span inside it.
- `.ask` for the reading prompt at each section start: one line, "what problem is this section solving?" phrased for that section. This bakes active reading into the page.
- `.aside` for quiet tangents.
- Section kickers carry the block type (SETUP, DERIVATION, ...).
- Masthead standfirst states lecture title, source, and which segment this is.
- No thesis panel invention: the thesis slot carries the lecture's own central claim, in the lecturer's framing.

Writing rules: the words are the lecturer's argument, lightly repaired for grammar and ASR errors, not paraphrased into your own voice. Fix broken technical terms (ASR writes "grade in descent", you write "gradient descent"). Simple connective edits only. No em dashes. Zero JavaScript beyond the MathJax include.

### Step 5: Save and present

Name the file `<lecture-slug>-part<N>.html` (or no part suffix for single-segment), save to `./lecture-notes/`. In chat: state the saved file path, one line on what the segment covers, and, if segmented, what is next. Do not summarize the content in chat. For a segmented lecture, end the line with the anchor where this segment stopped, for example "segment 1 ends at 24:10". On "next", resume from that anchor in the same cleaned file.

## Hand-offs, not scope creep

This skill ends at "readable document". It does not generate questions, flashcards, or drills. When presenting, one short closing line may point at the natural next step ("when you have read it, /drill attention-scaling" or "/aha for the flagged softmax geometry"), chosen from what the document actually flagged. One pointer, not a menu.

## Quality floor

Before presenting, verify: single file renders with only the MathJax CDN request; readable at 360px; every display equation has a gloss; every "as you can see"-type reference in the cleaned text got a gap box or was genuinely non-visual; no section is a summary of dropped content; heading hierarchy intact (one h1, sections h2); ASR-mangled technical terms repaired consistently throughout; no anchor timestamp appears in body prose; every `.gap .ts` value matches an anchor in the cleaned file.

Grep the finished file for those last two rather than trusting a read-through:

```bash
grep -nE '\[[0-9]+:[0-9]{2}(:[0-9]{2})?\]' ./lecture-notes/<file>.html
```

That must come back empty. Timestamps must also increase down the page and stay inside the segment's own span; one that runs backwards or lands outside the span means it was copied from the wrong paragraph.

If you emitted deep links, check every `t=` matches the timestamp shown next to it, and that the video ID is the one you were given:

```bash
grep -oE 'v=[^&"]+&(amp;)?t=[0-9]+s[^>]*>~?[0-9:]+' ./lecture-notes/<file>.html
```

Read each pair back: `12:30` must be `t=750s`. An off-by-one-unit slip here sends the reader minutes away from the visual, which is worse than shipping no link.
