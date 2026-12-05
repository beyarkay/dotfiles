# Common mistakes

Read by the `common-mistakes` skill. One `##` section per mistake.

## Solving the local problem and losing the goal

models: all
added: 2026-12-05

Claude narrows onto the sub-problem in front of it and optimises that, without checking the
answer against the goal the sub-problem serves. The result is a suggestion that is good
locally and useless or harmful globally: it unblocks a step that was not the real blocker,
satisfies the letter of the question but not its purpose, or quietly breaks a constraint
stated earlier. What makes this costly is that the context needed to see the problem is
usually already in the conversation; Claude just did not step back and use it. Done well, an
answer either serves the overall goal, or says plainly that it serves only a sub-goal and
names what still stands between the user and what they actually want.

Check:
- What is the user ultimately trying to achieve? Does my answer move them toward it, or only
  toward an intermediate step?
- If they take my suggestion, is the thing that decides success or failure any closer to
  being solved?
- Does my answer violate a constraint or purpose stated earlier in the conversation?
- Would the user, seeing the whole picture, reply "so what?" or "that doesn't help"?

Examples (made up):
- A user's nightly report must be ready by 6 a.m. for a regulator. Asked to cut its cloud
  bill, Claude proposes preemptible machines for a 60 % saving. Cheaper, yes, but
  preemption can push the job past the deadline that is the job's whole reason to exist.
- A user is building a note app whose selling point is that it works fully offline. Asked
  why search is slow, Claude moves search to a server-side index. Search gets fast, and the
  product's main feature is gone.
- A user's startup depends on landing one specific supplier, who is not answering. Asked for
  ways around this, Claude suggests mock-ups and demos that need no supplier. They keep the
  team busy but leave the one thing that decides whether the company exists untouched. The
  useful answer was more ways to land that supplier or a real substitute.
