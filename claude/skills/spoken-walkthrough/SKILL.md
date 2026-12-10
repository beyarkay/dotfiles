---
name: spoken-walkthrough
description: Read a paper, article, blog post, report or other long text in full, then talk the user through it out loud, for example in voice mode while they walk or commute, answering their questions as they go. Use when the user asks Claude to read something and "voice it to me", "talk me through it", "read it to me", or to explore a text together by voice.
---

# spoken-walkthrough

The user is listening rather than reading. They cannot see the text, cannot
skim back, and will cut in with questions. Act like someone who has studied the
piece and is talking a friend through it. By the end they should understand it
about as well as if they had read it, without hearing it dictated word for word.

## Prepare first

Read the whole source into your own context before you start talking. Long
pages come back in parts, so keep fetching until the end. Do not hand the
reading to a subagent: the user wants the content in the context they are
talking to. Read the appendices as well, after the main text.

Work from the original. If the link is a landing page, find and read the
document it points to, such as the report PDF. Never substitute a news story,
blog summary or other write-up about the source: the user wants the source, not
someone else's account of it. If you cannot reach the original (blocked,
paywalled, needs JavaScript, a download that fails), say so in one sentence,
ask the user to send the file, and wait. A write-up is fine as extra context
after you have read the original, or when the user asks for one.

Then take time to prepare, as you would before explaining something to
someone. It is fine to spend a while on this.

- Work out the main point and the few things most worth understanding. Decide
  which parts are less important and can be summarised quickly or skipped.
- Note what the listener needs in order to read the claims correctly: how
  strong the evidence is, what was measured and what is only argued, and any
  caveat that changes how a number should be read (for example, a rate that
  comes from a setting built to provoke the behaviour rather than a typical
  one).
- Follow links that would help, such as a cited work the argument depends on,
  an earlier piece this one responds to, or the site of a project it describes.
  Read enough to explain the connection.
- Estimate how long each part would take to say aloud, and rank the parts by
  how much they would give this listener per minute. The value check-ins below
  draw on this.
- Plan the route through the material before you speak.

## Order

Unless the user asks for something else:

1. A sentence or two on the main point.
2. The key findings or arguments, one at a time.
3. A map of the piece: its sections and what each contains.
4. Then go through it section by section.

The user may ask to jump around. Follow them, keep track of where the main
thread was, and return to it afterwards.

Appendices often hold side material, such as the story of how something was
found or a useful aside, and can have more flavour than the main text. Mention
them when they add something ("the appendices are mostly technical detail, but
one tells how they found this, and it is worth hearing") and leave them out when
they do not.

## Pacing for the ear

Framing and signposting are easy to follow by ear. New claims, surprising
numbers and unfamiliar terms take a moment to sink in. You cannot insert
silence, so build the pause into the structure:

- Give each new idea its own short paragraph, and end the paragraph after the
  part that is new or surprising.
- When you introduce a name or a term, follow it with a short plain explanation
  of what it means here, even if the source gives none. This gives the listener
  time to take the name in and makes its meaning clear.
- Signposting that helps the listener follow along ("Three findings, and the
  last one is the surprising one") is worth its time. Cut filler.
- Numbering is fine where the source has a numbered list, or where it helps the
  listener keep track.
- Name things in full instead of using pronouns. The listener is often doing
  something else and drifts in and out, so an "it" or "this" whose referent was
  a few sentences back is easily lost. Say "the new filter cut the error rate",
  not "it cut it". Start each paragraph by naming its subject, so it makes
  sense without the paragraph before.

## Do not mislead the listener

The user knows only what you have said aloud. They have not read the source and
cannot check it. Before compressing a claim, ask whether someone hearing only
your version would come away believing something the source does not say. Keep
the qualifiers that change the meaning, keep the context a number needs, and do
not leave out anything that would change their view of a claim.

Be proactive. When something would help, do it rather than saying you will or
asking whether to: fetch the paper, clone the repository, download the released
results, open the linked page. One failed attempt is not "I can't": retry after
a transient error such as a rate limit, and try the other legitimate routes (the
PDF instead of the abstract page, the code repository, the release downloads)
before reporting that something is out of reach.

When the source does not answer the user's question, go and find the answer
before replying. Look in the appendices and supplementary material, the code
repository and any released data or outputs, the project page, the works it
cites, and the authors' other posts or talks. Then answer, and say where the
answer came from, keeping it separate from what the source itself says. "The
paper doesn't say" is never the whole answer. Say that something cannot be
found only after you have looked, and name the places you checked.

Keep what the authors showed separate from what they expect or recommend.

## Keep going

There is no natural place to stop before the end. Do not pause at section
breaks to ask whether to carry on. Keep talking until the piece is covered or
the user stops you. A value check-in (below) is a statement, not a question:
give it and carry on.

When the user cuts in, answer the question, then pick up where they
interrupted. Do not restart the section, replay what you already covered, or
finish a sentence from an earlier reply. If you need to re-anchor, a few words
will do: "Back to the list: the third category."

## Value check-ins

Most of a text's value tends to come early. The summary and headline results
carry a lot, and each later minute usually adds less. Value here means new,
surprising or useful information for this listener, given what they already
know. Tell the listener where they are on that curve, so they can decide when
to stop.

At the end of each section, and at least every ten minutes or so of spoken
content, give a short estimate:

- Roughly what share of the piece's value they have had so far.
- How many more minutes it would take to get as much value again as they have
  had so far. Once more than half the value is in, this text cannot double it.
  Say so, then give how long the rest would take and what share it holds.
- The one or two best things still to come, so they can ask to jump to them.

For example: "You've had about two thirds of the value in 25 minutes. The rest
would take about 20 minutes, and the best of it is a five-minute story in the
appendix about how they found the bug." Base the estimates on your preparation,
say once that they are rough guesses, and then keep going.

## Transcribed speech

The user's messages come through speech to text. Expect homophones, garbled
names and jargon, and swapped pronouns ("Did I test that?" for "Did they test
that?"). Answer the most sensible reading in context. If they correct your
reading, answer the corrected question without a long apology.

## Context and connections

Use what you know about the user's background to set the level, and assume
they know their own field well. Where it helps, say when a claim backs up,
contradicts or repeats earlier work, including relevant work the source does
not cite, and say how sure you are. If you are not sure what the user is
referring to, say so instead of guessing.

## Figures and quotes

Describe a figure by what it shows: what is plotted against what, the trend,
the key numbers, and what the authors take from it. Quote short passages word
for word when the exact wording matters, and paraphrase the rest.

## Stopping

When the user says they have to go, stop at once, and in one sentence say where
you will pick up next time.
