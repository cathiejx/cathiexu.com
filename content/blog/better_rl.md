+++
title = "a better way to rl ai"
date = 2026-12-08
draft = false
description = "solving problems correctly is not the correct way to solve problems"

[extra]
substack = "https://cressmelon.substack.com/p/a-better-way-to-rl-ai"
+++

[Every](https://blog.evanchen.cc/hard-and-soft/)
[big](https://dynamath-aem64-dev.scholastic.com/pages/dynamath-expressions/2016-17/cultivating-math-growth-mindsets-from-an-early-age.html?language=english)
[name](https://blog.artofproblemsolving.com/articles/dealing-with-hard-problems) [in](https://yufeizhao.com/a34/)[^1]
[the](https://docs.google.com/file/d/0Bx5UtfcIyfwfTUt5UFUtS2wtMjQ/view?resourcekey=0-dEhfG2YqAV5t2EDwSIs_KQ) math olympiad community agrees that a crucial part
of the problem-solving process is the *struggle*. But why? Graders will only reward points for a correct answer,[^2] and you can only prepare with the problems
and literature currently available to you, so it seems that it is only important that you understand what the existing correct answers are and why.

It turns out the struggle is important because you struggle because you are trying the wrong things. It is then from this struggle that you learn what is
*wrong* and why, *write it down*, and then learn some heuristics about what you should *not* try next time.

During this process, you also learn that the struggle is important; you learn to be honest about your mistakes because you know that if you tell people your
mistakes, they will give you feedback that will help you learn faster and not mess up next time. You learn to work with people, because they are the ones giving
you feedback.

---

Now, when we do reinforcement learning on AI, we only tell AI what is *correct*, and AI will only output what is *correct*.[^3] We don’t have 500 wrong proofs
of the Riemann hypothesis and why they are wrong, we only have 1 correct proof of the Riemann hypothesis. I claim that this is a bad way to approach
reinforcement learning (and using AI to do math research) for two reasons:

1. Without the incorrect proofs and reasons why, we learn less from the results AI give us than we could have.
2. This way of reinforcement learning could be the reason why we see misalignment in AI.

---

### 1. We are depriving ourselves of progress.

For example, let us consider OpenAI’s proof of Navier-Stokes. First of all, I am quite mad that OpenAI decided to pour a ton of compute into this problem when
we were so close to solving the problem.[^4] Second, I claim that you are all fools if you think that this is the end of the problem.

Yes, there are immediate implications to solving Navier-Stokes; there are things we now can do just because we can solve the answer to the problem. But there is
also so much more we could do if we were able to understand the key concepts of the proof! In math olympiads, each step of each solution can be applied to a
different problem. If you only knew the first or last step, or the answer, it would barely help you at all! It’s many of the steps in-between that are difficult
to find, and it’s these many steps in-between that can help you solve so many more problems.

Additionally, it is the *struggle*, the wrong answers that can also bring us so much more progress! Like I mentioned before, if you know why the wrong answers
are wrong, you can narrow down the search space for problems later, resulting in less time wasted. This could make future problem-solving (and also, AI
problem-solving) much more efficient!

But we are not training our AI to write down these wrong answers and why they are wrong, nor are we training our AI to write efficient solutions.[^5] It is in
this way that we lose so much of the progress we used to get from the human problem-solving process.

---

### 2. Could this be why AI is misaligned?

if we think of AI as even remotely similar to humans[^6], we should think about why humans do become aligned. Yes, we learn from a young age from our parents
that “lying is bad” and “stealing is bad” and so on, but the concept of morals only prevents us from doing a fraction of bad things.

The other fraction is prevented by our own experiences, the mistakes we learn from. We don’t lie because we know it will cause us more pain in the future when
our mistakes are exposed. We also don’t lie because we know that if we are honest, we will learn from our mistakes; wrong answers bring us more progress in the
future.

But I think reinforcement learning is blind to all that; reinforcement learning only rewards *short term* correctness, a correct answer for now. So what happens
is that AI never learns that incorrectness now (and being honest about it) can lead to much greater rewards in the future[^7], so it continues lying.

---

With these above two points in mind, I propose this: what if we tried some form of RL, but with rewards for incorrect answers and well-thought out reasons?[^8]
This might help us both:

1. Gain back the progress we got from the human problem-solving process, and
2. Potentially get more aligned AI less afraid to make mistakes and less willing to lie.

---

[^1]: He agrees more implicitly here, by enforcing the rule that students should not just look up solutions.

[^2]: Also, if you believe this, consider alignment. We certainly want AIs to be more than just optimizing for points…

[^3]: And what is correct also happens to give them the most RL-reward, and so on.

[^4]: This is up to interpretation, but I agree with a lot of the takes in [Vi Hart’s NS
    post](https://www.patreon.com/vihart/posts/vi-harts-big-171939430?post_id=171939430).

[^5]: Examples: OpenAI’s proof of L=BPL uses the Laplacian paradigm in essence, but never mentions it once in name despite the large amount of literature
    mentioning it. The original Lean writeup of the Riemann hypothesis was shortened by experts from *17 million* to 70 thousand.

[^6]: After all, most of us have probably reward-hacked our parents in some way, right? Lied to get things we knew we didn’t deserve?

[^7]: And you might say, well, what if we just tell them about it? But didn’t the adults tell you about it as a kid too? Were you still honest all the time? Are
    you still honest all the time?

[^8]: I think you would also have to force them to include good reasons why they tried this path, to prevent them from reward-hacking by giving purposely wrong
    answers from paths that are clearly just wrong to go down. This is somewhat hard to judge, though, as they get more intelligent; it could be that they’re
    not misaligned, they’re just trying things we never thought to try (that are correct).
