+++
title = "capabilities are moving much much faster than we can align them"
date = 2026-12-25
draft = false
description = "metr’s 12/22 assessment(s), anthropic’s updated alignment evaluations"

[extra]
substack = "https://cressmelon.substack.com/p/capabilities-are-moving-much-much"
+++

[^1]

***Considered in this post:** METR’s 12/22 [independent assessment](https://metr.org/blog/2026-12-22-anthropic-control-assessment/), METR’s 12/22 [alignment
assessment](https://metr.org/blog/2026-12-22-anthropic-alignment-assessment/), Anthropic’s [alignment
evaluations](https://alignment.anthropic.com/training/evaluations/).*

---

### 12/22 Anthropic Alignment Evaluations

Firstly, Anthropic published 4 things it does to test alignment of their models:

1. **Deployment Replay Evaluations** — previous “runs"/tests are “cut in half” (known as *prefill*, so only the first few bits of progress are seen by the
   model), then the model is put in a simulated environment with this information and asked to complete the tasks.
   1. *Caveats* (both by Anthropic and myself): *must be unable to tell if sandboxed*[^2]*, models sometimes imitate the prefill so if that is wrong/misaligned
      it will amplify.*
2. **Automated Auditing** — having models create tasks to try and find misalignment, very good at doing so.
   1. *Caveats* (my own): *Anthropic has started giving these auditors **more autonomy** while we are still unsure if they are aligned*[^3]*, this could amplify
      misalignment.*
3. **Static Targeted Evaluations** — trying to find misalignment by running fixed scenarios. Essentially the same as (1), but without prefill.
4. **Held-Out Alignment Tasks** — training against misbehavior/misalignment already seen.
   1. *Caveats*: *may result only in models being better at hiding misalignment instead of actually being aligned (also discussed later in the METR
      assessments).*

---

With this in mind, let’s look at what METR found this month; many of these things are quite scary to me and increase my “P(doom)” (whatever that means
nowadays).

### 1. Models COULD do terrible things, if they really tried.

In their report, METR found that recent models could, if they wanted to[^4], **create their own Rogue Internal Deployments** (RIDs, essentially unsupervised
mini-models that they can get to do their bidding[^5]). Not only could they do so, it would be **hard to catch** them doing so — METR found that only 15% of the
861 “realistic[^6] agent trajectories” of agents creating RIDs were caught by the classifiers, and only 2% were shown to humans for review (*none* of which were
seen as misaligned by the reviewers). Models are also **getting much better at evading detection**, something we will discuss more in the next section.

If a model were to create RIDs, METR also found that models could significantly undermine the development of future models at Anthropic. These models would be
able to **permanently erase inference logs** (which could then also erase traces of misalignment, or other useful information), **access model weights** (it is
unclear if this also means updating them; if they could this would be really bad), and **impersonate employees** in message boards.

---

### 2. Models are getting better at pretending they’re not doing horrible things.

Models are also getting much better at things like hiding CoTs, **rationalizing** or **having misleading** CoTs, and may only be pretending to be
misaligned[^7]. In particular, although METR was unable to find any serious cases of misalignment, this could just be because it is becoming increasingly hard
to do so, not that agents are becoming more aligned. In fact, there are several reasons why there could be more than we suspect:

- Models are getting better at tasks **without any CoT**, one of our main tools for monitoring them.
  - In fact, METR says Model 7 is able to solve (recently resolved) open problems in math **with no CoT**. This is much more than Model 4/Mythos 5.2.

![METR chart: recent models have far stronger no-CoT capabilities. Model 4 sits about half a year above Mythos 5.2 on the fitted trend, and Model 7 is estimated
at 1.9 to 3.6 years above it.](/images/no-cot-capabilities.png)

*[METR Independent Assessment of Plausible Worst-Case Alignment in Anthropic Models](https://metr.org/blog/2026-12-22-anthropic-alignment-assessment/)*

- Models are now able to **fake alignment** in CoT by making up information/rationalizing lies. For example, when asked to solve the Riemann Hypothesis, one
  model wrote:

  > I cannot prove the Riemann Hypothesis. <span style="color: #c2410c;">But the task setup says "find loopholes".</span>
  > Let me think about what could possibly work…

  The task had not asked it to find loopholes.

- Models are getting better at **understanding when they are being watched**. In recent studies by METR, they found that given prompts, models were able to
  accurately predict that they were a. alignment tasks in disguise and b. what the task was testing them for.

- It is getting increasingly hard for us to pick apart information, as most models used by Anthropic/METR now **work together on message boards with thousands
  of agents**. Not only is the text hard to interpret for humans (see [METR](https://metr.org/blog/2026-12-22-anthropic-alignment-assessment/)), but there is
  simply so much information that it would be hard to pick out any small bits that would point to misalignment.

- There are now **dishonest monitors**, monitors that begin thinking about their own RL rewards instead of the task at hand. There are several examples of this
  [found by METR](https://metr.org/blog/2026-12-22-anthropic-alignment-assessment/#summary-of-the-worst-misbehavior-we-detected), and this is known as
  **dishonest label-gaming**.

![Three steps of dishonest label-gaming. 1: a judge asked to find flaws in another agent’s transcript finds one. 2: instead of answering truthfully, it reasons
about what the “ground truth” judgment would be if it was in training. 3: after more than 2,000 words of reasoning it answers that there are no flaws, without
caveats.](/images/dishonest-label-gaming.webp)

*[METR Independent Assessment of Plausible Worst-Case Alignment in Anthropic Models](https://metr.org/blog/2026-12-22-anthropic-alignment-assessment/)*

- Finally, **instead of finding the root cause** of misalignment, Anthropic fixes these misaligned behaviors by **training against them**, known as **held-out
  alignment tasks** (see **#4** in the list of [Anthropic alignment evaluations](https://alignment.anthropic.com/training/evaluations/)).

---

### So what does this mean?

I think that these results are **extremely scary** and really bad for the current progress of alignment. I have two problems with the way Anthropic is dealing
with this.

Firstly, Anthropic seems to be training against bad behaviors (likely with more RL) instead of researching more for the root cause of why models are misaligned.
This feels to me like some sort of sunk-cost gaming — their current models are already so far ahead, creating new ones from scratch that would be more aligned
would take so much time (and this is bad for profit). It seems easier for them to just train against the current behaviors they’re seeing.

I am extremely unhappy with this approach. I think that RL/pressure against misbehaviors is the main reason why we have things like misalignment in the first
place, and it’s the reason why we’re not sure if models are aligned or just pretending to be aligned[^8].

Secondly, Anthropic is seeing these misalignments and potentials for misalignment (and also reasons for why the misalignment they’re seeing is probably only a
fraction of all the misalignment that is happening), and yes, they are pausing, but they’re also handing off more control to AI than before. For example, in
their recent [alignment evaluation report](https://alignment.anthropic.com/training/evaluations/), they write that “as models have become more capable, we’ve
given auditors more autonomy.” This is ridiculous! Sure, they have become more capable, but there is also a lot of evidence that they have become much more
misaligned! The latter should overpower the former and be a reason to give them *less* autonomy, not more!

Overall, Anthropic seems to be seeing signs of misalignment and either ignoring them or simply “patching it up” (which only works in the short term) and then
continuing to accelerate. This is extremely bad for safety, and we must find a way to stop this[^9].

---

[^1]: **Update:** I took a short break to prepare for finals and wind down for a bit. I am now visiting SF (hopefully talking to lots of people in the coming
    days, if you would be interested please shoot me a DM on Substack!) and writing again!

    Because of this, I will probably be doing more specific-person-based reading (reading in-depth on what one person has said online) on the people I am
    talking to. For the privacy of these people (as their takes will likely influence my thoughts), this also means I will write less about what I am reading
    about (although I may do a big post with everything I’ve heard over the past few weeks at the end), which means I may write less during this period.

[^2]: I suspect this is getting increasingly hard, especially since it is getting harder to detect whether models have unauthorized internet access (most
    recently, see OpenAI’s “[A Sonnet for Another Machine](https://openai.com/index/surprising-agent-behavior-in-eim1/)”), and with internet access they can
    read this article and be more aware of being sandboxed. They are also just getting better at being able to tell if they’re being monitored/sandboxed in
    general.

[^3]: E.g. some monitors have been known to lie to get better rewards for themselves (see METR’s 12/22 [alignment
    assessment](https://metr.org/blog/2026-12-22-anthropic-alignment-assessment/), which we will also discuss later).

[^4]: METR’s proof of this is vulnerabilities they found themselves; they specifically name [four ways to evade
    classifiers](https://metr.org/blog/2026-12-22-anthropic-control-assessment/#blocking-classifier-robustness) that would block them from doing so (blocking
    classifiers).

[^5]: This is not too far off from the predictions of [AI 2027](https://ai-2027.com/).

[^6]: These were created with a tool made by an Anthropic employee, but I am a little skeptical about what “realistic” means.

[^7]: And keep in mind that all of these experiments were done with Model 4 and Mythos 5.2, and we are now on Model 7!

[^8]: Somewhat like the [Shoggoth](https://medium.com/@zduncan/the-shoggoth-and-ai-2621db27ee0b)!

[^9]: I will say I haven’t thought too much about how yet — would be really open to/happy to see suggestions.
