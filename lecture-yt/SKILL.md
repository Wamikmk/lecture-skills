---
name: lecture-yt
description: 'Fetch a YouTube lecture''s transcript and turn it straight into a readable, typeset HTML study document in one step. PRIMARY TRIGGER is the slash command "/lecture-yt <youtube-url-or-video-id>". Chains the user''s fetch_transcript.py script (in ~/projects/transcription_tool) with the lecture-reader skill''s cleaning, reconstruction, and typesetting steps, so the user does not have to run the fetch script and then separately invoke /lecture-reader. Do NOT trigger when the user already has a transcript file or pasted transcript text in hand - use lecture-reader directly for those. Do NOT trigger for non-YouTube content.'
---

# Lecture from YouTube

One-shot pipeline: YouTube URL -> raw transcript -> cleaned text -> readable typeset HTML study document. This skill is a thin front end that fetches, then hands off to the `lecture-reader` skill for the actual reading-document craft.

## Inputs

`$ARGUMENTS` is a YouTube URL or bare video ID. If empty, ask for one in one line before proceeding - do not guess a video.

## Workflow

### Step 1: Fetch the transcript

Run the project's fetch script from the transcription_tool project directory so it writes into that project's own `transcripts/` folder:

```bash
cd /home/perceptron/projects/transcription_tool && python3 fetch_transcript.py "<url-or-id>"
```

Read the printed output line (`Saved transcript to transcripts/<video_id>.txt`) to get the exact file path and video ID.

If the command fails - no captions available, invalid URL/ID, network error - report the actual error to the user and stop. Do not fabricate a transcript or fall back to summarizing from general knowledge.

### Step 2: Hand off to lecture-reader

`fetch_transcript.py` writes lines as `[HH:MM:SS] text`, which is exactly the "timestamped plain text" format `clean_transcript.py` auto-detects - no reformatting needed. Continue directly with the `lecture-reader` skill's pipeline, using:

- Input file: `/home/perceptron/projects/transcription_tool/transcripts/<video_id>.txt`
- Cleaner: `python3 ~/.claude/skills/lecture-reader/scripts/clean_transcript.py <input_file> -o /tmp/lecture-clean.txt --anchors`
- Template: `~/.claude/skills/lecture-reader/assets/lecture-template.html`

`--anchors` carries those times through the clean into the cleaned text as per-paragraph prefixes, renormalized to `[M:SS]` under an hour and `[H:MM:SS]` past it, so a `[00:05:29]` input line surfaces as anchor `[5:29]`. Input on this path always has them, so segment boundaries and gap-box timestamps are real times here, never estimates. Handle them exactly as `lecture-reader` Step 1 says: metadata only, stripped from the prose, re-emitted only in `.gap .ts` and `.row-name`.

**Always deep-link the timestamps on this path.** Step 1 gave you the video ID, so every gap box can jump straight to the moment on screen - that is the whole point of flagging a missing visual when the video is one click away. Build each link as:

```
https://www.youtube.com/watch?v=<video_id>&t=<seconds>s
```

with `<seconds>` = `H*3600 + M*60 + S` from the anchor, written into the `href` as `&amp;t=` for valid HTML, and the markup exactly as `lecture-reader` Step 3 shows (`<a>` inside the `.ts` span, `target="_blank" rel="noopener"`, no extra classes). Do the same for the segment map start times when the lecture is split. Use the ID `fetch_transcript.py` printed, not one re-derived from the title or URL text.

Follow `lecture-reader`'s Step 2 (size the job), Step 3 (reconstruct: classify blocks, rebuild LaTeX, flag visuals), and Step 4 (typeset into the template) exactly as written there - this skill only replaces lecture-reader's Step 1 (deterministic clean) input source and Step 5 (save) output location, per below.

### Step 3: Save into the lecture-notes repo

All finished lecture notes live in one dedicated repo: `/home/perceptron/lecture-notes` (a standalone git repo, separate from `transcription_tool`, already initialized - never re-run `git init` there). Raw transcripts are regenerable scratch and stay in `transcription_tool/transcripts/`; they do not get copied into this repo.

Name the file `<lecture-slug>--<video_id>.html`, or `<lecture-slug>--<video_id>-part<N>.html` for a segmented lecture (no part suffix for a single-segment doc). `<lecture-slug>` is a short, lowercase, hyphenated slug (3-6 words, ASCII only) drawn from the lecture's actual title or central topic - the same understanding already used to write the document's masthead headline in Step 4, so no extra lookup is needed. Example: `machine-learning-is-a-loop--ROEad3SDI9Q.html`.

Save to `/home/perceptron/lecture-notes/<filename>`. Do not `git add` or `git commit` the new file - leave it staged for the user to review and commit when they're ready.

### Step 4: Report

Tell the user, in one or two lines: what the document covers, the saved local file path, and - if segmented - what to say ("next") for the following part. Do not summarize the lecture's content in chat.
