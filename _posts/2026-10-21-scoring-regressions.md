---
layout: post
series: l1-l2
title: Scoring Regressions
category: maths
image: /imgs/thumbs/scoring-regressions.svg
subtitle: MAE vs RMSE
read_time: 5-minute read
tags: ["L1 & L2, All Around Us", Optimisation]
style: fill
color: danger
description: "Two numbers that score a fitted model's errors, MAE and RMSE, and what the gap between them tells you."
---

We are surrounded by a plethora of engineering marvels and challenges, offering great examples and potential for improvement and optimisation: from something as simple as people's health schedules to determining the shape of a giant A380 aircraft wing. The modern world works on one word doing all the heavy lifting for us: <span class="hl">OPTIMISATION</span>. The word itself reflects the idea of improving, and continually improving, toward perfection, much like our human instincts for many things.

And here's the surprising part. Once you start looking, the same two characters keep showing up everywhere, each time in a different form: the **L1** and **L2** norms. This series is going to take a short tour (sometimes detours XD) through the four places I keep bumping into them.

<div class="kbox orange" markdown="1">
<p class="kbox-title" markdown="span">TL;DR of the series</p>
The same two norms wear four different hats:

1. **Measuring error** (this post): MAE and RMSE score a model that's already fitted.
2. **Choosing a loss** ([The Cost of Deviations]({{ site.baseurl }}{% post_url 2026-11-16-the-cost-of-deviations %})): the rule the optimiser uses to fit the model in the first place.
3. **Regularisation**: still a loss, but charged on the model's *parameters*, with a more nuanced meaning.
4. **Estimation**: L2 meets probability, in things like the Kalman filter and its robust cousins.

Choosing an objective function is choosing, in a way, **what kind of errors made by the model deserve the optimiser's attention, and by how much**. Looking at the behaviour of the objective function tells you a lot about what your model assumes.
</div>

## First: scoring vs. shaping
{: .purple}

Before we go deep into choosing which objective to optimise, and which model to fit, let us first talk about how to **score** the deviations (errors) our model's output is gonna give.

* A <span class="hl">metric</span> reports a model's error. Metrics describe a finished, fitted model. **(This post.)**
* A <span class="hl">loss</span> is the function we choose to shape the model. **(Next post: [The Cost of Deviations]({{ site.baseurl }}{% post_url 2026-11-16-the-cost-of-deviations %}).)**

Here we discuss the two metrics built on the L1 and L2 norms: **MAE** and **RMSE**. You'll see them quite often, for example whenever different SLAM algorithms are compared on the same datasets. For an error vector $$e \in \mathbb{R}^n$$ given by $$(e_1, e_2, \dots, e_n)$$:

<div class="kgrid" markdown="1">
<div class="kbox green" markdown="1">
<p class="kbox-title" markdown="span">MAE: Mean Absolute Error</p>

$$\text{MAE} = \frac{1}{n}\sum_{i=1}^{n} \lvert e_i \rvert = \frac{1}{n}\lVert e \rVert_1$$

Drop the minus signs, then take the average. Every unit of error counts the same.
</div>
<div class="kbox pink" markdown="1">
<p class="kbox-title" markdown="span">RMSE: Root Mean Squared Error</p>

$$\text{RMSE} = \sqrt{\frac{1}{n}\sum_{i=1}^{n} e_i^2} = \frac{\lVert e \rVert_2}{\sqrt{n}}$$

Square every error, average, then square-root back to normal units. Big errors count a **lot** more.
</div>
</div>

We will try to go beyond these mere formula definitions and understand qualitatively what implications they have. Now, let's look at some examples.

## Five models, five mistakes each

Take the same 5 data points and 5 different fitted models. Each model gives rise to a different set of error values on those points:

<div class="ktable" markdown="1">

| Model | Errors | MAE | RMSE |
|:-----:|:-------|:---:|:----:|
| **A** | 3, 3, 3, 3, 3 | 3 | 3 |
| **B** | 1, 2, 3, 4, 5 | 3 | $$\sqrt{11} \approx 3.32$$ |
| **C** | 0, 0, 0, 0, 15 | 3 | $$\sqrt{45} \approx 6.71$$ |
| **D** | 1, 1, 3, 3, 5 | 2.6 | 3 |
| **E** | 0, 0, 0, 0, $$\sqrt{45}$$ | $$\approx 1.34$$ | 3 |

</div>

## Story 1: Same MAE, different vibes
{: .pink}

<div class="kbars">
  <div class="kbm c-green">
    <div class="name">Model A</div>
    <div class="plot"><span style="height:20%"></span><span style="height:20%"></span><span style="height:20%"></span><span style="height:20%"></span><span style="height:20%"></span><div class="mae" style="bottom:20%"><b>MAE 3</b></div></div>
    <div class="cap">RMSE = 3</div>
  </div>
  <div class="kbm c-orange">
    <div class="name">Model B</div>
    <div class="plot"><span style="height:6.7%"></span><span style="height:13.3%"></span><span style="height:20%"></span><span style="height:26.7%"></span><span style="height:33.3%"></span><div class="mae" style="bottom:20%"><b>MAE 3</b></div></div>
    <div class="cap">RMSE &asymp; 3.32</div>
  </div>
  <div class="kbm c-pink">
    <div class="name">Model C</div>
    <div class="plot"><span style="height:0"></span><span style="height:0"></span><span style="height:0"></span><span style="height:0"></span><span style="height:100%"></span><div class="mae" style="bottom:20%"><b>MAE 3</b></div></div>
    <div class="cap">RMSE &asymp; 6.71</div>
  </div>
</div>

Look at A, B and C. All have the same MAE, but looking at the error values, they still feel different. A is steady. B wobbles. C is perfect four times, then makes one huge blunder.

If we look at RMSE, it captures this quite interestingly well: $$\text{RMSE}_A = 3 < \text{RMSE}_B \approx 3.32 < \text{RMSE}_C \approx 6.71$$. The larger the variation, the more RMSE picks it up. <span class="hl">RMSE dislikes big mistakes being made.</span>

<div class="kbox orange" markdown="1">
<p class="kbox-title" markdown="span">Fun fact: why does this happen?</p>
There's a neat identity hiding here:

$$\text{RMSE}^2 = \text{MAE}^2 + \big(\text{spread of the error sizes } \lvert e_i \rvert\big)^2$$

where "spread" is the standard deviation. So RMSE is MAE **plus a penalty for uneven mistakes**. For model C: $$3^2 + 6^2 = 45$$, and $$\sqrt{45} \approx 6.71$$.
</div>

## Story 2: Same RMSE, different MAE
{: .green}

<div class="kbars">
  <div class="kbm c-green">
    <div class="name">Model A</div>
    <div class="plot"><span style="height:20%"></span><span style="height:20%"></span><span style="height:20%"></span><span style="height:20%"></span><span style="height:20%"></span><div class="mae" style="bottom:20%"><b>MAE 3</b></div></div>
    <div class="cap">RMSE = 3</div>
  </div>
  <div class="kbm c-blue">
    <div class="name">Model D</div>
    <div class="plot"><span style="height:6.7%"></span><span style="height:6.7%"></span><span style="height:20%"></span><span style="height:20%"></span><span style="height:33.3%"></span><div class="mae" style="bottom:17.3%"><b>MAE 2.6</b></div></div>
    <div class="cap">RMSE = 3</div>
  </div>
  <div class="kbm c-purple">
    <div class="name">Model E</div>
    <div class="plot"><span style="height:0"></span><span style="height:0"></span><span style="height:0"></span><span style="height:0"></span><span style="height:44.7%"></span><div class="mae" style="bottom:8.9%"><b>MAE 1.34</b></div></div>
    <div class="cap">RMSE = 3</div>
  </div>
</div>

Now look at A, D and E. All have the same RMSE. But when you look at the data, they clearly differ in how many outliers they have: A is steady 3s (MAE 3), D is a mix (MAE 2.6), and E is four perfect predictions plus one big miss (MAE ≈ 1.34). MAE sees that E is mostly good: <span class="hl">it counts each mistake at its actual size</span>, so a rare outlier doesn't take over the score.

<div class="kbox purple" markdown="1">
<p class="kbox-title" markdown="span">A good interpretation</p>
**MAE:** the average error size.<br>
**RMSE:** the average mistake size, where **big mistakes weigh more**.
</div>

## Who should be graded how?
{: .orange}

<div class="kgrid" markdown="1">
<div class="kbox pink" markdown="1">
<p class="kbox-title" markdown="span">A surgical robot: use RMSE</p>
When a surgical robot positions its tool, lots of tiny errors are harmless, but a single large one can be fatal. Judge its precision on RMSE, not MAE, so that one big miss counts.
</div>
<div class="kbox green" markdown="1">
<p class="kbox-title" markdown="span">Airline delays: use MAE</p>
Delays in airline operations can be assessed using MAE. A 10-minute delay is a 10-minute delay.
</div>
</div>

## The bounds, and what the gap tells us
{: .purple}

$$\text{MAE} \;\le\; \text{RMSE} \;\le\; \sqrt{n}\cdot\text{MAE}$$

* **RMSE = MAE** holds when every error has the same absolute value: $$[-5, 5]$$, $$[5, 5]$$ and $$[-5, -5]$$ all count as "all fives". That's model A.
* **RMSE = $$\sqrt{n}\,$$MAE** when all errors except one are zero. That's models C and E (here $$n = 5$$, so $$\sqrt{5} \approx 2.24$$).

Both MAE and RMSE indicate the typical size of the error in their own ways. But their ratio, somewhere in $$[1, \sqrt{n}]$$, tells you how much the error magnitudes vary and how concentrated they are around a particular value:

<div class="kratio">
  <span class="m" style="left:0%">A</span>
  <span class="m" style="left:8.6%">B</span>
  <span class="m" style="left:12.4%">D</span>
  <span class="m end" style="left:100%">C, E</span>
</div>
<div class="kratio-labels">
  <div><strong>RMSE/MAE = 1</strong><br>all mistakes the same size</div>
  <div><strong>RMSE/MAE = &radic;n</strong><br>one big mistake, the rest zero</div>
</div>

<div class="kgrid" markdown="1">
<div class="kbox" markdown="1">
<p class="kbox-title" markdown="span">Quick read</p>
RMSE ≈ MAE ⇒ **consistent errors**<br>
RMSE ≫ MAE ⇒ **uneven errors**, usually a few big ones
</div>
<div class="kbox pink" markdown="1">
<p class="kbox-title" markdown="span">Side note: squaring doesn't always penalise more</p>
Note that $$0.5^2 = 0.25$$ but $$3^2 = 9$$. RMSE's squaring rule penalises errors smaller than 1 less and errors larger than 1 more, so it penalises large deviations **disproportionately** more than small ones.
</div>
</div>

## So, when do you want which metric?

<div class="kgrid" markdown="1">
<div class="kbox green" markdown="1">
<p class="kbox-title" markdown="span">Pick MAE when…</p>
* every unit of error matters equally
* you want robustness to outlier-like situations
* you like median-like behaviour (more in [The Cost of Deviations]({{ site.baseurl }}{% post_url 2026-11-16-the-cost-of-deviations %})!)
* large mistakes aren't catastrophic (nothing safety-critical)

**e.g.** predicting arrival times for fixed-schedule flights
</div>
<div class="kbox pink" markdown="1">
<p class="kbox-title" markdown="span">Pick RMSE when…</p>
* large errors should count extra
* you want to punish and measure outliers as well

**e.g.** collision avoidance; position estimation, so we know how badly a model behaves over the entire course
</div>
</div>

<div class="krule">
  <div class="big">A rule: report both!</div>
  <div class="small">The gap between these two numbers tells a more interesting story than either metric alone.</div>
</div>

<div class="kbox" markdown="1">
<p class="kbox-title" markdown="span">Up next: The Cost of Deviations</p>
This article was about scoring mistakes made by a given fitted model: metrics for assessing how good a fitted model is. But how do we find a good model to fit in the first place?! **[Let's find out!!]({{ site.baseurl }}{% post_url 2026-11-16-the-cost-of-deviations %})**
</div>
