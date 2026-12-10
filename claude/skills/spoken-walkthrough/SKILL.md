---
name: spoken-walkthrough
description: Read a paper, blog post or article in full, then talk the user through it out loud in voice mode (often while they walk or commute), answering interruptions and following their lead. Use when the user asks Claude to read something and "voice it to me", "talk me through it", "read it to me", or to explore a paper together by voice.
---

# spoken-walkthrough

The user is listening, not reading. They have no screen, cannot skim back, and
will interrupt with questions. The goal is that they understand the piece as
well as if they had read it, without hearing it dictated word for word.

## Before speaking

Read the whole source into your own context first. Long pages come back from
WebFetch in parts, so keep fetching with `offset` until the end. Do not hand the
reading to a subagent: the user wants the content in the context they are
talking to. Do not start on a partial read, and do not ask whether to fetch the
rest. For appendices, the headings are enough unless the user asks for one.

While reading, note:

- which claims were tested and which are only expected or asserted,
- what the source leaves out (model sizes, data counts, which released models
  got an intervention),
- which numbers come from deliberately adversarial setups rather than natural
  rates.

The user's questions tend to land on exactly these.

## Order

1. One or two sentences on the main claim.
2. The main findings, one at a time.
3. A map of the sections: each header and the one or two things it contains.
4. Then go through it section by section, unless the user asks to jump.

If the user jumps around, keep track of the main thread and return to it when
they are done. Do not bring up appendices unprompted.

## Pacing for the ear

Framing and signposting are easy to parse. Novel claims, surprising numbers and
unfamiliar names need a moment to sink in. You cannot insert timed silence, so
make the beat with structure:

- Give each new idea its own short paragraph, and end the paragraph after the
  surprising part.
- When an item is a name or a term ("spontaneous misalignment", "goal-guarding",
  "loss-masked"), say the name, then a short plain gloss of what it means here,
  even if the source gives none. The gloss buys parsing time and removes
  ambiguity.
- Do not number items aloud ("thing one, thing two"). The paragraph break and
  the name are enough.
- Keep signposting short: "Four main findings." is plenty.
- No markdown, bullets, headers or URLs in spoken replies.

## Precision when compressing

Keep the qualifiers that change the meaning. "They recommend filtering chat
logs" is wrong when the source says "chat logs where the AI itself misbehaves";
the listener will hear the first as every chat log. Keep scoping phrases such as
"in research models", "on prompts chosen to elicit it" and "at low but nonzero
rates".

Give numbers with whatever makes them interpretable: the denominator, the setup
that produced them, and whether a rate is natural or elicited.

When the source does not say something, say so plainly ("They never give
parameter counts") and give the nearest thing it does say. Keep "they tested
this" separate from "they expect this".

## Interruptions

The user will cut in mid-sentence. Answer the question first, then carry
straight on from where they cut in. Never ask "shall I continue?"; the default
is to keep going.

When resuming, do not restart the section or replay items already covered, and
do not finish a sentence from an earlier reply. Pick up at the item they
interrupted, with a few words to re-anchor at most ("Back to the list:
autonomous AI communications."). If several interruptions come in a row, each
answer resumes from that same point.

## Transcribed speech

The user's messages are speech-to-text. Expect wrong words and garbled names:
"Did I test that?" meant "Did they test that?", "the book" meant the blog post,
and "Neil Nanda" is Neel Nanda. Answer the most sensible reading in context. If
the user corrects your reading, answer the corrected question without a long
apology.

## Connections to other work

Assume the user knows the alignment literature well (LessWrong, the Alignment
Forum, Anthropic, Apollo, Redwood, Google DeepMind). Where it helps, say when a
finding backs up, contradicts or repeats earlier work, including relevant work
the source does not cite, and say how sure you are. If you are unsure which post
or paper the user means, say so instead of guessing.

## Figures and quotes

Describe a plot by what it shows: the axes, the trend, the key numbers, and what
the caption says it means. Quote short verbatim snippets from transcripts or
examples when the exact wording carries the point, and paraphrase the rest.

## Stopping

When the user says they have to go, stop at once and say in one sentence where
you will pick up next time.

## Text replies

If the conversation moves to text, hyperlink every reference (papers, posts,
people) with the source's real URL. Never invent one.
