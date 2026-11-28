---
layout: page
title: About
permalink: /about/
weight: 1
---

<div class="about-page" markdown="1">

<!-- # **About Me** -->
<h1 style="text-align: center;"><b>About Me</b></h1>
<br>

<!-- <h4 style="text-align: center;">Hey there! <span style="font-size:1.5em;">👋</span></h4> -->
<style>
  /* Polaroid prints on this page: one beside the intro, a row after Beyond Robotics.
     Reuses the .pol print style from _sass/_base.scss, laid out in normal flow here. */
  [data-theme="light"] .pol-solo, [data-theme="light"] .pol-row { --print: #ffffff; --print-shadow: rgba(0, 0, 0, 0.18); --print-ink: #343a40; }
  [data-theme="dark"] .pol-solo, [data-theme="dark"] .pol-row { --print: #f4f1ea; --print-shadow: rgba(0, 0, 0, 0.55); --print-ink: #343a40; }
  .pol-solo .pol, .pol-row .pol { position: relative; width: auto; }
  .pol-solo .pol img:not(.emoji), .pol-row .pol img:not(.emoji) { margin: 0; }
  .pol-solo { float: right; width: 200px; margin: 0.4rem 0.4rem 1rem 1.75rem; }
  .pol-row { clear: both; display: grid; grid-template-columns: repeat(4, minmax(0, 1fr)); gap: 22px; margin: 1.75rem 0 2.25rem; }
  @media (max-width: 767.98px) {
    .pol-solo { float: none; width: 190px; margin: 0.5rem auto 1.5rem; }
    .pol-row { grid-template-columns: repeat(2, minmax(0, 1fr)); gap: 18px 14px; }
    .pol-row .pol figcaption { font-size: 0.72rem; }
  }

  /* About page text: size, rhythm and headings (scoped to this page only) */
  .about-page { font-size: 1.05rem; line-height: 1.7; }
  .about-page p { font-size: 1.05rem; line-height: 1.7; margin: 0 0 1em; }
  .about-page h4 { margin: 1.6em 0 0.4em; }

  /* Links wrap like normal text. The theme makes them inline-block for its
     sliding underline, so a long link jumped to its own line; redraw that
     underline as a background so it also works across a line break.
     Same selector as the theme's rule, so this one wins on this page. */
  .post .about-page a:not(.btn):not([class^="carousel-"]):not([class^="list-"]):not(.no-underline) {
    display: inline;
    background: linear-gradient(#007bff, #007bff) no-repeat 0 100% / 0 0.12em;
    transition: background-size 0.35s;
  }
  .post .about-page a:not(.btn):not([class^="carousel-"]):not([class^="list-"]):not(.no-underline):hover { background-size: 100% 0.12em; }
  .post .about-page a:not(.btn):not([class^="carousel-"]):not([class^="list-"]):not(.no-underline)::after { content: none; }
  .post .about-page .pol a:not(.btn):not([class^="carousel-"]):not([class^="list-"]):not(.no-underline) { display: block; background: none; }

  /* Updates & Musings scroll box: thin scrollbar, dates kept on one line */
  .about-page .updates-box { scrollbar-width: thin; scrollbar-color: #555 transparent; }
  .about-page .updates-box::-webkit-scrollbar { width: 6px; }
  .about-page .updates-box::-webkit-scrollbar-track { background: transparent; }
  .about-page .updates-box::-webkit-scrollbar-thumb { background: #555; border-radius: 3px; }
  .about-page .updates-box > div > div:first-child { flex: none; white-space: nowrap; }
  @media (max-width: 575.98px) {
    .about-page .updates-box > div > div:first-child { width: 84px !important; }
  }
</style>

<div class="pol-solo">
  <figure class="pol tall" style="--r:3deg;">
    <img src="{{ '/imgs/about/mountains.jpg' | relative_url }}" alt="Tejal on a mountain trail, cap on backwards" loading="lazy">
  </figure>
</div>

#### Hey there! <span style="font-size:1.2em;">👋</span><br>
I am a **Robotics Engineer** who has spent about three years making drones and robots see and move better. My playground at <a href="https://www.linkedin.com/company/newspacert/">Newspace Research and Technologies</a>? Visual servoing with multi-rotors: teaching drones to land precisely and chase targets using nothing but vision.

Then at <a href="https://miko.ai/">Miko</a>, I stepped outside the cozy ROS world: wrestling with a Boost.Interprocess middleware (and learning how you'd build one from scratch), wiring up BehaviorTree.CPP state machines, and starting to fine-tune VLA models like OpenPi on an SO-101 arm in MuJoCo. Somewhere along the way, I also caught the open-source bug, contributing to Ardupilot, Gazebo and OpenMV.

These days? I am navigating life one step at a time and going back to the roots: studying robotics from its math foundations up. Turns out, the deeper you dig, the more fun it gets! I write about what I learn here, and I am always up for teaching robotics and engineering math.&nbsp;<span style="font-size:1.1em;">📐</span>

#### My Journey
I studied Mechanical Engineering at <a href="https://www.iitb.ac.in/">IIT Bombay</a>, walking in with zero technical knowledge and walking out having built everything from an op-amp xyloband to a haptic paw for legged robots. Along the way, I got to learn from brilliant minds like Prof. <a href="https://www.autonomousrobotslab.com/">Kostas Alexis</a>, Prof. <a href="https://www.aero.iitb.ac.in/home/people/faculty/abhijit">Abhijit Gogulapati</a> and Prof. <a href="https://sites.google.com/iitb.ac.in/arpitasinha">Arpita Sinha</a>, and team up with seriously talented peers at national and international robotics challenges. Wild, unforgettable times!

#### Research Interests
Right now, I am all about the sweet spot where perception meets planning.&nbsp;<span style="font-size:1.1em;">🎯</span>

#### Beyond Robotics
Watching planes take off and land? Pure magic&nbsp;<span style="font-size:1.1em;">🛫</span>. Those massive engines beating gravity are a physics-based miracle. I am inspired by art, music (The Fatrat and Alan Walker = instant joy) and anyone out there crushing it, and I am always up for a game of badminton&nbsp;<span style="font-size:1.1em;">🏸</span>.

<div class="pol-row">
  <figure class="pol wide" style="--r:-2deg;">
    <img src="{{ '/imgs/about/rafting.jpg' | relative_url }}" alt="Rafting with friends, paddles up" loading="lazy">
  </figure>
  <figure class="pol wide" style="--r:2deg;">
    <a href="{{ '/imgs/about/air-india-liveries.jpg' | relative_url }}" target="_blank" rel="noopener" title="Open with the liveries labelled">
      <img src="{{ '/imgs/about/air-india.jpg' | relative_url }}" alt="Foggy airport apron with three Air India liveries side by side: Air India Express, the new Air India livery and the classic one" loading="lazy">
    </a>
    <figcaption>3 Air India liveries ↗</figcaption>
  </figure>
  <figure class="pol wide" style="--r:-1.5deg;">
    <img src="{{ '/imgs/about/roscon.jpg' | relative_url }}" alt="Tejal sitting with fellow robotics folks" loading="lazy">
  </figure>
  <figure class="pol wide" style="--r:2.5deg;">
    <img src="{{ '/imgs/about/team.jpg' | relative_url }}" alt="A big group photo on a night out" loading="lazy">
  </figure>
</div>

#### Updates & Musings
<!-- <h4 style="text-align: center;">Updates & Musings</h4> -->
<div class="updates-box" style="height:220px; overflow-y:scroll; border:0px solid #ccc; padding:10px;">

<div style="display: flex; align-items: flex-start; padding: 5px 0;">
  <div style="width: 150px; font-weight: bold;">Oct 2025</div>
  <div style="margin-left: 10px;">Joined Miko as a Robotics Engineer in Bombay (back to home!)</div>
</div>
<hr style="border: 0; border-top: 0px solid #eee;"/>

<div style="display: flex; align-items: flex-start; padding: 5px 0;">
  <div style="width: 150px; font-weight: bold;">Oct 2025</div>
  <div style="margin-left: 10px;">Wrapped up my time at Newspace Research, Bengaluru</div>
</div>
<hr style="border: 0; border-top: 0px solid #eee;"/>

<div style="display: flex; align-items: flex-start; padding: 5px 0;">
  <div style="width: 150px; font-weight: bold;">Oct 2024</div>
  <div style="margin-left: 10px;">Delivered my debut <a href="https://vimeo.com/1024969633#t=12m40s">lightning talk</a> at ROSCon!</div>
</div>
<hr style="border: 0; border-top: 0px solid #eee;"/>

<div style="display: flex; align-items: flex-start; padding: 5px 0;">
  <div style="width: 150px; font-weight: bold;">Oct 2024</div>
  <div style="margin-left: 10px;">Attended ROS Conference 2024 held in Odense, Denmark!</div>
</div>
<hr style="border: 0; border-top: 0px solid #eee;"/>

<div style="display: flex; align-items: flex-start; padding: 5px 0;">
  <div style="width: 150px; font-weight: bold;">Jun 2024</div>
  <div style="margin-left: 10px;">Chosen as one of 16 Diversity Scholars worldwide for ROSCon 2024!</div>
</div>
<hr style="border: 0; border-top: 0px solid #eee;"/>

<div style="display: flex; align-items: flex-start; padding: 5px 0;">
  <div style="width: 150px; font-weight: bold;">Nov 2023</div>
  <div style="margin-left: 10px;">Our <a href="https://www.newscientist.com/article/2401741-robots-with-squidgy-paws-could-navigate-uneven-terrain/"> TRACE Paw</a> has been featured in a NewScientist Article!</div>
</div>
<hr style="border: 0; border-top: 0px solid #eee;"/>

<div style="display: flex; align-items: flex-start; padding: 5px 0;">
  <div style="width: 150px; font-weight: bold;">Oct 2023</div>
  <div style="margin-left: 10px;">Our <a href="https://arxiv.org/abs/2311.03855">paper on TRACE Paw</a> has been accepted at ICAR 2023!</div>
</div>
<hr style="border: 0; border-top: 0px solid #eee;"/>

<div style="display: flex; align-items: flex-start; padding: 5px 0;">
  <div style="width: 150px; font-weight: bold;">Aug 2023</div>
  <div style="margin-left: 10px;">Starting to work as robotics engg at Newspace Research, Bengaluru</div>
</div>
<hr style="border: 0; border-top: 0px solid #eee;"/>

<div style="display: flex; align-items: flex-start; padding: 5px 0;">
  <div style="width: 150px; font-weight: bold;">Apr 2023</div>
  <div style="margin-left: 10px;">Working as student contributor for Open Robotics(GSoC)</div>
</div>
<hr style="border: 0; border-top: 0px solid #eee;"/>

<div style="display: flex; align-items: flex-start; padding: 5px 0;">
  <div style="width: 150px; font-weight: bold;">May 2022</div>
  <div style="margin-left: 10px;">I'll be working under Dr. Kostas Alexis for the summer on haptics!</div>
</div>
<hr style="border: 0; border-top: 0px solid #eee;"/>

<div style="display: flex; align-items: flex-start; padding: 5px 0;">
  <div style="width: 150px; font-weight: bold;">Apr 2021</div>
  <div style="margin-left: 10px;">Joined the team Self Driving Car student technical team</div>
</div>
<hr style="border: 0; border-top: 0px solid #eee;"/>

<div style="display: flex; align-items: flex-start; padding: 5px 0;">
  <div style="width: 150px; font-weight: bold;">Dec 2020</div>
  <div style="margin-left: 10px;">Won the International Micromouse Simulation Challenge!</div>
</div>
<hr style="border: 0; border-top: 0px solid #eee;"/>

<div style="display: flex; align-items: flex-start; padding: 5px 0;">
  <div style="width: 150px; font-weight: bold;">Apr 2020</div>
  <div style="margin-left: 10px;">Elected into the technical council as convener of the <a href="https://itc.gymkhana.iitb.ac.in/~erc">Electronics and Robotics Club, IIT Bombay</a></div>
</div>
<hr style="border: 0; border-top: 0px solid #eee;"/>

<div style="display: flex; align-items: flex-start; padding: 5px 0;">
  <div style="width: 150px; font-weight: bold;">Jul 2019</div>
  <div style="margin-left: 10px;">Started my undergraduate term at IIT Bombay</div>
</div>

</div>


<!-- <div class="row">
{% include about/skills.html title="Programming Skills" source=site.data.programming-skills %}
{% include about/skills.html title="Other Skills" source=site.data.other-skills %}
</div> -->
<!-- 
<div class="row">
{% include about/timeline.html %}
</div> -->

</div>
