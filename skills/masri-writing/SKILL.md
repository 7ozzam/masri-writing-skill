---
name: masri-writing
description: Write, rewrite, translate, or review natural Egyptian Arabic (Masri, عامية مصرية) for messages, product copy, social posts, articles, spoken scripts, ASR transcripts, video subtitles, and hooks. Use when the requested language is Egyptian Arabic, when existing Egyptian Arabic sounds formal or stiff, or when cleaning up raw speech-to-text transcripts and captions from Egyptian Arabic audio or video.
license: MIT
---

# Masri Writing

Write Egyptian Arabic that suits the reader, occasion, and format. Default to broadly understood Egyptian in Arabic script. Use the user's region, voice, terminology, and style guide when supplied.

## Workflow

1. **Identify the job.** Draft from the brief, edit with the requested level of intervention, translate for equivalent meaning and tone, or review with actionable examples. Infer the register from the source, audience, and format. Ask only when a missing detail would materially change the result.
2. **Preserve the facts.** Keep names, quotations, amounts, dates, certainty, and every condition or promise. Preserve identifiers, placeholders, markup, and meaningful formatting. For app strings, read nearby copy and reuse an existing line when the audience, state, and action match.
3. **Write the thought in Egyptian.** Rebuild the sentence in Egyptian syntax. Check verb forms, demonstratives, relative clauses, negation, and rhythm. If the wording feels translated, use [the language guide](references/language.md). For a new line, choose one comparable example from [the examples](references/examples.md) and adapt it to the facts.
4. **Read it back in context.** Check meaning against the source. Read aloud or read for spoken rhythm. Verify agreement, implied actor, audience, spelling, and placeholders. If a line still feels stiff, simplify it and try again.

## Choose the register

- **UI and alerts:** Name the action or state in a short line. An error says what happened and what the reader can do. Keep deadlines and outcomes precise.
- **Support and work:** Use clear, respectful everyday Egyptian. Match established forms of address and write a concrete next step.
- **Chat and social:** Match the relationship and the writer’s style. Particles like «طب»، «بقى»، and «خلاص» work when they carry meaning. Use Arabizi, expressive spelling, laughter, or heavier code-switching when the user requests that register or the source already uses it.
- **Articles and spoken scripts:** Give each sentence one main idea. Read for rhythm and use a longer explanation where the reader needs it. Keep technical terms the audience expects.
- **Transcripts, captions, and video hooks:** Fix speech-to-text phonetic errors using surrounding context while keeping the speaker’s exact meaning, dialect, and timestamps intact. Never turn spoken Egyptian into formal Arabic. For ASR repair patterns, Whisper hints, and subtitle sizing, use [the transcript and captions guide](references/transcript-and-captions.md).

## Return the requested output

For writing, editing, and translation, return the finished text in its original or requested format. For a review, point to the wording that feels off, explain the register or meaning problem, and offer an edit. Describe observable language issues without guessing who or what wrote the source.

For a small-model task, supply one audience, one situation, the facts to keep, and one nearby example. Keep the task to one line or short passage at a time.
