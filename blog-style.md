# Blog Style Guide

Conventions for posts in `blog/_posts/`, distilled from the 2026 posts. "Web Dev for Data People" is the cleanest reference for a survey or decision post; "The Model Only Asks" is the reference for a post that explains how something works (see [Explaining How Something Works](#explaining-how-something-works)). Follow these so new posts read as one blog. A copy-paste skeleton is at the bottom.

## File and front matter

- Filename: `YYYY-MM-DD-slug.md`. The slug should match the title (title "Web Dev for Data People" gives `web-dev-for-data-people`).
- Front matter:

```yaml
---
layout: post
title: "Short Hook: Subtitle That Says What the Reader Gets"
description: >
  Two to four sentences. What the post covers, the angle it takes, and the
  concrete thing the reader leaves with (a framework, a repo, a skill file).
author: author1
comments: true
---
```

- Title: Title Case, usually `Hook: Subtitle`. The hook is a phrase with a twist ("One DP Engine, Thirteen Rosalind Problems", "An Optimization Framework, Not Just an Optimization Script").
- Description: name the source if the post is built on a book, paper or course (author and title), and the main artifacts or ideas.
- Assets live under `assets/blog/YYYY-MM-DD/` (the post's date) and are referenced as `/assets/blog/YYYY-MM-DD/name.ext`. Name figures `figNN-short-name.svg` (keep a `.png` export next to any `.svg`).

## Structure

1. **Intro, 1 to 4 short paragraphs, before the table of contents.** Cover, in this order:
   - Why the post exists (a personal trigger or a problem I ran into). Open with a concrete scene or observation, not a definition ("Almost every analysis I have worked on ends in the same small moment: someone needs to *see* it."). For an explainer, admitting what I could not explain works well ("if you had asked me what actually happens ..., I would have waved my hands. So I built a small one to find out.").
   - What the reader gets (the main ideas or artifacts).
   - How the post is organised, in a sentence or two ("This post walks through that choice in four moves. First, ... Second, ... Last, ...").
   - Prerequisites, as one plain sentence inside the intro (no separate `**Prerequisite**` line). State the real minimum, concretely: "You only need to read Python and to have called a chat API once; no agent framework is used or assumed."
   - The companion repo, if there is one, as an inline link in the intro.
2. **Table of contents**: a bullet list of anchor links to the `##` sections, placed right after the intro. No "Table of Contents" heading. Sub-bullets are allowed for long posts.
3. **Body**: one `##` per major idea, `###` for sub-parts. Headings are short phrases with a hook ("Two Gaps That Bite Later", "One Table, Three Questions"), not generic labels. No section numbers, except for a real sequence ("Stage 1: ...", "Use Case 2: ...").
4. **Ending**: finish on `## Summary` or `## Closing Thought`. The last paragraph is the takeaway. Nothing follows it, no trailing separators or link lists.

### Inside a section

- Open each `##` with the section's point, stated directly in one or two sentences, then the detail. No rhetorical set-up such as "The question for this part is..." or "The honest answer is...".
- Use a **running example** for the whole post, introduced in bold in the intro or first section ("As the use case, I picked **NYC taxi fare prediction**").
- **Carry one concrete example end to end.** Pick one small, real artifact and follow it through every stage (in "Case Closed by Schema", lead 63 NW goes from photo to Markdown to extraction to figure). Use the real data, never a placeholder such as "First paragraph of the lead...".
- **Purpose before numbers.** Say what a stage or component is *for*, and keep a number only when it supports that purpose.
- For a sequence of steps or stages, use a numbered list with a bold label ending in a period: `1. **Fully local.** Code and data on the laptop.`
- To split a long section without another heading, start paragraphs with a bold lead-in: `**Feature engineering.** For each day ...`
- End major sections on the practical consequence: "My default for anyone working on a laptop: ...", or "The practical consequence: **write error messages for the model, not for yourself.**".
- Link sections to each other: promise what is coming ("You will see this happen for real in Stage 6") and point back when it pays off ("Compare it with the answer the model wrote in ...").

### Summary or Closing Thought

- Name the throughline in bold in the first sentence ("The throughline is to **decompose before you choose**.").
- Then the two to four lessons, as a short paragraph or a bullet list with bold lead-ins.
- Optionally one line on what comes next or where the code lives. The final sentence is the idea I want the reader to keep. If the post has a central analogy, the last sentence can close it ("Once you have seen the note go through the slot, you cannot unsee it: ...").

## Tone

- First person, practitioner voice: "I have worked on", "the rule I keep repeating to myself", "my default suggestion".
- Address the reader as "you" when giving advice.
- Concrete before abstract. Show the example, then name the idea.
- Be honest about limits: say what was and was not verified or run ("Everything shown ran end to end on Free Edition in October 2026", "I have not run every starter snippet myself"). Say when a snippet is simplified from the real code.
- Caveats only when they change a conclusion. Keep a limit that changes what the reader should take away ("one call wins, *here*", "the checks had nothing to remove this time"); leave out a flawed check or side issue that does not change the result.
- State design decisions as intentions, affirmatively: "I designed it in two modes", "I chose X because...". Never hedge about your own choices ("it turns out to be a good test bed", "I expected... and that is not quite what happens", "this surprised me once I wrote it out"), and never call a part of your own work "boring".
- Credit tools and AI help accurately. Say which steps an LLM or assistant did ("Claude read the photos", "a gold set prepared with help from Claude"), and do not imply a person did them.
- Write in a narrative flow. Join related facts into one sentence that reads aloud naturally; avoid both strings of terse clauses ("A governess has been kidnapped. The clues are spread... The witnesses lie.") and long sentences broken up by many asides. The intro of "Case Closed by Schema" is the reference for rhythm. Keep paragraphs short. Expand an acronym on first use: "single-page application (SPA)".
- Write for a reader who has not seen the repo. Leave out internal milestone names (M0, M1), internal terms (say "source", not "unit", and define it once), class names, mechanics that do not matter to the point, and details of the running example the reader cannot know yet.
- Bold key terms on first use; use italics for light emphasis (*see*, *lightest*).
- Use `>` blockquotes for the one rule or definition worth remembering, at most one or two per post.
- British spelling (organised, behaviour, recognise).

## Explaining How Something Works

For posts that open up a mechanism (a library, a protocol, an algorithm), the aim is the Feynman test: a reader who knows the basics could rebuild the idea from the post alone. These habits get there:

- **Whole picture first.** Show the full trip in one figure and a short numbered list before any section zooms in, so every later detail has a place to land.
- **One analogy, pinned down.** Pick a single physical image (a closed room with a slot in the door), introduce it once, and fix its terms: "From here on, a **note** always means that second kind". Use those terms the same way to the end; do not switch to a synonym.
- **Plain names over jargon, with the reason.** When my word beats the official one, say both and why: "I call this list the **transcript**. The API docs call it the conversation history, which is accurate but undersells it."
- **Play computer.** Push one real input through the code and show the actual value after each step (`'4.7'` becomes `Decimal('4.7')`, `"*"` becomes `Operation.MULTIPLY`). Real values, not placeholders.
- **Say what it is not.** Strip the mystery out loud: "That is the whole trick.", "Chaining is not a feature in the code. It is the model being handed a longer transcript each time."
- **Name the surprise, in results only.** Flag findings that changed my mind or are easy to miss: "Three things about this menu surprised me.", "This is the stage that changed my mental model." Keep surprise for what was measured or observed, never for choices I made myself; those are stated as intentions (see [Tone](#tone)).
- **Show how a metric is computed.** Before a results table, work one metric through from its real counts ("64 of 77 predicted entities match, so $$P = 64/77 = 0.83$$"), so the reader can rebuild the rest of the table.
- **Break it on purpose.** Show what happens with bad input, ideally as a table of inputs and what comes back, then one real run where the failure is recovered.
- **Show real traces, with provenance.** Say which model or version, the date, how the traces were captured, and how cuts are marked ("`...` or `…` marks text I cut").
- **Costs where they arise.** Mention a cost or limit in the section that causes it (token growth in the transcript section, the round cap in the loop section), not in a caveats section at the end.
- **Land on a short sentence.** After a long explanation, compress it to a few words the reader can carry: "A tool call is a note.", "That is what 'remembering' means here: reading."

## Punctuation

- **No em-dashes.** Do not use `—` (or ` — `). Rewrite with a comma, colon, period, or parentheses instead. If a real trace or data value contains one, pick a different example rather than altering the trace.
- Balance clauses: neither a chain of short fragments nor one long sentence with many asides (see the narrative-flow rule in [Tone](#tone)).
- A colon to introduce a list, table or punchline: "The shape of the fix is always the same: ...".

## Figures

Use either form, with a caption and the figure class:

```markdown
![Fig01](/assets/blog/YYYY-MM-DD/name.svg){:data-width="900" data-height="500"}
Fig. 1. What the figure shows and what to notice.
{:.figure}
```

or `<img src="/assets/blog/YYYY-MM-DD/name.png" alt="Describe the image" />` for images with no caption. Number figures in order and always give alt text.

- The caption says what to notice, not only what it is, and can run two or three sentences.
- After the figure, a paragraph points out what is easy to miss ("Two things in this map are easy to miss. First, ...").

Choose the figure's source by what it shows:

- **Screenshots of the real app** for anything with a UI (a graph view, a map, a timeline, a chat panel), cropped to the part that matters. If the post describes a feature, show it.
- **SVG drawn in code** for diagrams: pipelines, schemas, prompt layouts, data flow. Use the real ids and values of the running example inside the diagram.
- **A composed photo figure** for source material (photos rotated upright, cropped and laid out in a grid with captions), generated by a script.
- **Charts** follow the dataviz rules: one axis, a palette run through the validator, and a value label on every bar so identity never rests on colour alone.

Number figures in reading order, and renumber the files (`figNN-...`) when you insert one. Generate every figure with a script kept in the project repo, so it can be redrawn when the data changes.

### Video

Embed a video in the intro with a responsive YouTube iframe (the video uploaded as unlisted is fine). Put any spoiler or content warning in the sentence just before it:

```html
<div style="position:relative;padding-bottom:56.25%;height:0;overflow:hidden;margin:1.5em 0;">
  <iframe src="https://www.youtube.com/embed/VIDEO_ID" title="Short title" style="position:absolute;top:0;left:0;width:100%;height:100%;border:0;" allow="accelerometer; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>
</div>
```

## Math, code, tables

- Math: `$$...$$` for both inline and block (kramdown).
- Code: fenced blocks with a language tag. Explain the idea in words first, and show code only when it carries something prose cannot: a schema, a real input and output, a prompt. Leave out implementation detail the reader does not need to follow the idea. When you do show code, prefer the real code over pseudocode, and say when it is trimmed. Use inline code for identifiers, file names and commands (`build_features`, `/docs`, `pip`).
- Tables for comparisons and lookups, with a short lead-in sentence ending in a colon, and a paragraph after that draws the conclusion.

## References

- Cite inline: `text<sup><a href="URL">(1)</a></sup>`, numbered in order of appearance, or a normal markdown link `[text](URL)`.
- Do not add a trailing list of bare URLs; the inline links are the references.

## Pre-publish checklist

- [ ] `layout: post` is set and not commented out.
- [ ] Slug matches the title; date matches the assets folder.
- [ ] Intro covers why, what, how, prerequisites; sits before the ToC.
- [ ] Every ToC anchor matches a heading.
- [ ] A blank line before every heading.
- [ ] No em-dashes (search for `—`).
- [ ] Figures use `/assets/blog/YYYY-MM-DD/` paths, are numbered and captioned, and have alt text.
- [ ] Every claim about a tool or version links to its source.
- [ ] Every term or analogy word is defined once and used the same way throughout.
- [ ] Traces and outputs say where they came from (model or version, date) and how cuts are marked.
- [ ] No trailing references list; post ends on the Summary or Closing Thought.
- [ ] No internal jargon or milestone names; every term a newcomer meets is defined once.
- [ ] Design choices are stated as intentions; no hedging openers or rhetorical set-ups.
- [ ] Every step done by an LLM or assistant is credited.
- [ ] Figures are numbered in reading order, file names match their numbers, and every UI feature the post describes has a screenshot.

## Skeleton

````markdown
---
layout: post
title: "Short Hook: Subtitle That Says What the Reader Gets"
description: >
  What the post covers and the angle it takes. The concrete thing the reader
  leaves with.
author: author1
comments: true
---

A concrete scene or problem that made me write this. Why it matters to someone who does what I do.

What changed, or what most explanations skip, and what this post offers instead.

<!-- Optional: a demo video, with any spoiler warning in the sentence before it (snippet under Figures > Video). -->

This post walks through it in three moves. First, ... Second, ... Last, ... You only need X and Y; no Z background is assumed. The code is on [GitHub](https://github.com/hovinh/REPO).

- [First Idea With a Hook](#first-idea-with-a-hook)
- [Second Idea With a Hook](#second-idea-with-a-hook)
- [Summary](#summary)

## First Idea With a Hook

One or two sentences framing the question this section answers.

![Fig01](/assets/blog/YYYY-MM-DD/fig01-name.svg){:data-width="900" data-height="500"}
Fig. 1. What the figure shows and what to notice.
{:.figure}

> The one rule worth remembering.

## Second Idea With a Hook

### A Sub-part

A lead-in sentence for the table:

| Option | Good for |
|---|---|
| A | ... |

What the table tells you, and my default.

## Summary

The throughline is to **one bolded idea**. Two to four lessons that recur.

The sentence I want the reader to keep.
````

## LinkedIn Post

Every post gets a LinkedIn share once it is live. Draft it from the finished post, not from scratch: the post's intro and Summary already hold most of the material.

### Process

1. Reread the intro and the Summary. Pick the hook, the one idea that makes the post work, and one extra the post covers that tutorials usually skip.
2. Draft with the structure below, reusing the post's own phrasing where it is strong, so the two read as one voice.
3. Cut to four or five paragraphs. Merge short paragraphs; do not give every sentence its own line.
4. Run the same checks as the post: no em-dashes, plain words, honest about what was run.
5. Post it, then add the blog link as the first comment.

### Structure

1. **Opening line**: the post title, or a follow-up opener when the post is part of a series ("Following up on the last post, the blog series I mentioned is officially underway.").
2. **Hook**: the problem or observation from the intro, in first person, three or four sentences.
3. **The core idea**: what the post proposes. For a sequence (stages, axes, steps), use a short numbered list (`1)`, `2)`, `3)`) or `-` bullets; otherwise keep it as prose. Define one or two terms in plain words if the audience may not know them.
4. **One more thing**: what else the post covers that readers will not find in a tutorial, plus anything that lowers the barrier to trying it (free tier, skill file, repo).
5. **Closing question** that invites people to share their own practice ("Curious how others handle this: ...?").
6. **Last line**: "Link to the post is in the comments."

### Format

- Plain text only. LinkedIn does not render Markdown, so no `**bold**`, headings or inline code.
- About 200 to 350 words.
- No hashtags, emojis or calls to like and share.

### Template

```text
<Post title>

<Hook: the familiar situation, and why it is harder than it looks. 3 to 4 sentences.>

<The core idea in one or two sentences, then the sequence if there is one:>
1) <first stage or step>
2) <second>
3) <third>

<The one rule or insight that makes it work, and what it buys you.>

The post also covers <the part tutorials skip>. <What lowers the barrier: free tier, repo, skill file.>

Curious how others handle this: <a question about the reader's own practice>?

Link to the post is in the comments.
```
