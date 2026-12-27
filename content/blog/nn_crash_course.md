+++
title = "a crash course in nn + thoughts"
date = 2026-12-26
draft = false
description = "good to read before reading attention is all you need + andrej karpathy"

[extra]
substack = "https://cressmelon.substack.com/p/a-crash-course-in-nn-thoughts"
+++

I think I was taught the rough structure of how NNs work back in maybe 2022[^1]? This was doable because the actual math/structure behind NNs is surprisingly
simple[^2]; it is very easy to teach someone the bare bones of how a NN works.

On the other hand, I also have little idea how to code the above ideas or the specifics of some functions. Therefore over yesterday, today, and the next few
days, I want to spend my time coding my own models. While I’m doing so, I thought I’d write up my “bare bones” understanding of NNs and my thoughts on new
things I’m learning.

---

### 1. Crash Course

1. **Objective:** you want a NN to map everything correctly from a set A (for example, pictures of birds) to a set B (for example, the species of birds), with
   your only information being a dataset of things you have seen before (for example, a large set of correctly labeled bird pictures).
2. Pick a bunch of random numbers (call this set S) to define some set of functions (usually a combination of linear functions and activation functions like
   tanh, ReLU, Sigmoid, etc.[^3]) to get you from point A to point B. These functions will likely work very badly.
3. Define a **loss function**[^4] to measure how bad your NN is.
4. To get your NN to be less “bad,” use your loss function to **backpropagate**. This is essentially just computing gradients (derivatives[^5]) find out how
   changing each number you chose in set S changes the value of your loss function, and then using this to nudge your numbers in convenient directions[^6].
5. Repeat 3 and 4 a large number of times until you think your NN is good enough.

Now, there are many issues with just this architecture:

- Backpropagation may cause a *lot* of errors to be amplified as you travel further back.
- Large inputs would require many weights.

But in particular, some NNs (like the Recurrent NN/RNN) process information bit by bit (e.g. word by word through a sentence), and this requires each word to be
processed before the next one is processed. This does not allow for parallelization, which makes training much less efficient[^7].

“Attention is All You Need” fixes this by noting that some words are more related to each other than others. For example, in the sentence

> “The quick brown fox saw the lazy **<span style="color: #c2410c;">dog</span>** and jumped over **<span style="color: #c2410c;">it</span>**.”

the **<span style="color: #c2410c;">it</span>** is referring to the **<span style="color: #c2410c;">dog</span>**, so it makes sense that the **<span
style="color: #c2410c;">it</span>** pays more attention to the **<span style="color: #c2410c;">dog</span>**. Using this idea, we can create an **encoder**,
which creates representations of sentences (or inputs), and a **decoder**, which turns representations back into sentences (outputs). Putting these together, we
get what is known as the **transformer** architecture[^8].

---

### 2. Brief Thoughts

- AIAYN is quite suspiciously written; I think that a lot of the sentences don’t make sense (or are arranged very badly). I would suggest plugging some of the
  bits into Claude/GPT and asking for examples for better understanding.
- Karpathy is good, but his videos are long because he explains a lot of how the math, architecture, and some coding works. If you have a good rough
  understanding of the things in the above crash course, a good math background, and can code or understand code decently well, I suggest looking at the code
  and asking Claude/GPT to explain how to develop it/how it works (line by line) instead.

---

[^1]: This was my first exposure to NNs, I remember thinking that it was so cool and that I wanted to work in AI after that (this has changed/fluctuated over
    time, obviously; I was pretty young).

[^2]: I think there is also a running joke that a lot of ML people are not that great at math, so some papers are really hard to understand. (I am happy to be
    flamed on this because I don’t know how true this is.)

[^3]: A good post I like on this is Carlos Roldan’s “[What is SwiGLU?](https://jcarlosroldan.com/post/348?)”

[^4]: *Popular:* squared error.

[^5]: *Less fancy words:* if I nudge each number w a little bit, how much more will this nudge my loss L by? For example, if I nudge w by 0.01 and this changes
    L by 0.02, it’s said to nudge my loss “2x more.”

[^6]: For example, if I want L to be as small as possible, and adding 0.1 to w happens to make L smaller, I will very conveniently decide to add 0.1 to w.

[^7]: Analogously, think about if you were reading a sentence. Skimming for important words across the entire sentence allows you to (roughly) understand it
    much faster than reading each word carefully one by one.

[^8]: Additionally, if we focus on only the output half, this is what is used to make GPTs!
