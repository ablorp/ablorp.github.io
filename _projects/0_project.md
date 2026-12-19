---
layout: page
title: 🤖 llm for robot
description: can local LLM agent do robotics?
img: assets/img/llm/openarm.gif
importance: 1
category: side quests (2023–present)
---

I plan to evaluate the use of a local LLM agent for robotic tasks by constructing an **LLM robotic stack** that runs a dual-arm deployed system, where the robotic arms connect through an API, and the local agent runs against them continuously to decompose goals into subtasks that feed into action models that ultimately control the robot arms.

In other words, the local LLM runs on a Mac Mini M5 Pro (with 64GB memory) connected to OpenArm 2.0, which executes a variety of robotic tasks in a controlled setting. These tasks can be machine learned using a kinematic equivalent teleoperation rig.

By using a local LLM agent to control a pair of robot arms equipped with grippers (but with the possibility of upgrading to dexterous hands in the future), I hope to demonstrate that _code-as-policy_ is a viable path to _edge intelligence_ for robotics, thus opening up more flexible modes of robotic interaction with local control while enjoying greater autonomy and robust execution at low latency (e.g., robots on Mars executing mission commands from Earth).

For testing, one could simply send instructions, say from Tokyo back to LLM agent in California, to operate the robot arms:

<div class="row">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/llm/teleop.jpg" title="Local LLM for Robot" class="img-fluid rounded z-depth-1" %}
    </div>
</div>

---

**Project Schedule (Nov 26 2026 to Dec 20 2026):**

(2026 Dec 20) ✈️ Demo Day!

(2026 Dec 18) 🎞️ Final Friday: MuJoCo physics simulation of OpenArm controlled by KER in real time.

(2026 Dec 13) ⌛️ 3rd Sunday: set up Mac Mini and establish connectivity to 🦾 OpenArm 2.0 + KER.

(2026 Dec 6)  ⏳ 2nd Sunday: set up physical workspace area in a "green screen" corner.

(2026 Nov 29) 🎬 1st Sunday: unbox & set up robotics workbench in the play room.

(2026 Nov 28) 📦 Day 2: introduce "LLM for robot" project.

(2026 Nov 26) 🦃 Day 0: join "SideQuest Sundays" Discord channel & introduce self.

---

**Progress in Setting Up Home Robotics Workspace:**

<div class="row mt-3">
    <div class="col-12">
        <div class="ratio ratio-16x9 rounded z-depth-1 overflow-hidden">
            <iframe
                src="https://www.youtube.com/embed/WpDN4SksEjo"
                title="🤖 llm for robot 🦾"
                frameborder="0"
                allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
                allowfullscreen>
            </iframe>
        </div>
    </div>
</div>
<div class="caption">
    MuJoCo 3D physics simulation of OpenArm 2.0 teleoperated in real time using KER.
</div>

<div class="row">
    <div class="col-sm-6 mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/llm/workspace_mujuco.jpg" title="MuJuCo for OpenArm" class="img-fluid rounded z-depth-1" %}
    </div>
    <div class="col-sm-6 mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/llm/dexterous_hand_unboxed.jpg" title="LinkerBot O6 arrived" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="caption">
    Final Friday: MuJoCo for OpenArm controlled by KER teleop rig in real time (LinkerBot O6 arrived just in time for X'mas 👋🎄🎅🏻).
</div>

---

<div class="row">
    <div class="col-sm-4 mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/llm/distribution_hub.jpg" title="distribution hub" class="img-fluid rounded z-depth-1" %}
    </div>
    <div class="col-sm-4 mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/llm/R-J6.jpg" title="J6 (right arm)" class="img-fluid rounded z-depth-1" %}
    </div>
    <div class="col-sm-4 mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/llm/L-J1.jpg" title="J1 (left arm)" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="caption">
    Open back distribution hub to inspect CAN bus connectors; fixed J6 (right arm) and J1 (left arm) non-responding motors issue.
</div>

<div class="row">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/llm/openarm_ker_wiring.jpg" title="wiring diagram" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="caption">
    Wiring diagram for connecting OpenArm 2.0 robot and KER teleoperation rig to Mac Mini.
</div>

<div class="row">
    <div class="col-sm-6 mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/llm/workspace_ker.jpg" title="KER" class="img-fluid rounded z-depth-1" %}
    </div>
    <div class="col-sm-6 mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/llm/workspace_dashboard.jpg" title="dashboard" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="caption">
    OpenArm 2.0 and KER all wired up and connected to Mac Mini; robotics workspace features a dashboard for live camera feeds.
</div>

<div class="row">
    <div class="col-sm-4 mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/llm/corner_ready.jpg" title="green screen background" class="img-fluid rounded z-depth-1" %}
    </div>
    <div class="col-sm-4 mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/llm/base_stable.jpg" title="foam board panels" class="img-fluid rounded z-depth-1" %}
    </div>
    <div class="col-sm-4 mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/llm/base_wobbly.jpg" title="foam board panels" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="caption">
    3rd Sunday: Home robotics workbench with adjustable height ready for use; robot base is now rigid and stable (<a href="https://www.trossenrobotics.com/post/robot-learning-lab-physical-requirements-guide">lab setup guide</a>).
</div>

---

<div class="row">
    <div class="col-sm-6 mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/llm/corner_green.jpg" title="green screen background" class="img-fluid rounded z-depth-1" %}
    </div>
    <div class="col-sm-6 mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/llm/corner_white.jpg" title="foam board panels" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="caption">
    2nd Sunday: finding a base for the robot and setting up home robotics studio with green screen background.
</div>

---

<div class="row">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/llm/dimensions.jpg" title="physical dimensions" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="caption">
    How the 7DOF joints (J1–J7) in OpenArm 2.0 is kinematically replicated in the teleoperation rig.
</div>

<div class="row">
    <div class="col-sm-6 mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/llm/hardware_unboxed.jpg" title="Unboxed Hardware on Display" class="img-fluid rounded z-depth-1" %}
    </div>
    <div class="col-sm-6 mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/llm/user_manual.jpg" title="OpenArm User Manual" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="caption">
    1st Sunday: unbox OpenArm 2.0 + KER teleoperation rig + Mac Mini, and set up robotics workbench.
</div>

---

<div class="row">
    <div class="col-sm-6 mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/llm/hardware_1.jpg" title="OpenArm 2.0 + KER in Boxes" class="img-fluid rounded z-depth-1" %}
    </div>
    <div class="col-sm-6 mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/llm/hardware_0.jpg" title="Inside OpenArm 2.0 + KER" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="caption">
    Nov 28 Starting Point: OpenArm 2.0 + KER teleoperation rig + Mac Mini (all sitting in boxes 📦 )
</div>

---

**Research Background:**

Robot learning today requires collecting large datasets to train an end-to-end model, such as a VLA (Vision-Language-Model) or WAM (World Action Model) model, and then mapping camera frames and instructions directly to motor commands. While the results are impressive, action models suffer from 3 major shortcomings:

1. relies upon huge amounts of robot data; or
2. huge amounts of compute; and
3. not easily generalizable across different robot embodiments or environments.

Therefore, the current approach with action models makes it difficult to adapt an existing model to a new task, a new robot, a new workspace, or a new planet.

However, large language models (LLMs) are already capable of tool use, reasoning, and writing programs. So these capabilities can be readily transferred into robotics. How? By using a local LLM agent to control robots, starting with a pair of robot arms, initially with grippers, but later enhanced with dexterous hands. The agent decomposes goals into subtasks, completes each one by viewing camera feeds, writing control code, and calling models like VLAs or WAMs:

<div class="row">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/llm/am_vs_llm.jpg" title="Demo of Local LLM Agent for Robotic Tasks" class="img-fluid rounded z-depth-1" %}
    </div>
</div>

Finally, the agent generates a program that one can run and iterate on by talking to the agent. My contribution here is twofold: (1) construct an LLM robotic stack that can execute common robotic tasks; and (2) evaluate remote interaction with the robot arms via local LLM agent to control tasks execution with greater robustness over long distances at low latency.

---

**Prior Experience:**

This is my first attempt at connecting large language models with robotics, starting with a pair of robot arms in a controlled testbed setting. I have prior experience using LLMs such as Claude and Codex, but without API connection to robots. I also have extensive practical hands-on experience with robot arms and grippers (since 9th grade).

For the past 3 years, I have been a robotics intern at Watney Robotics, a venture-backed startup in San Francisco which develops autonomous robots for data centers. I build server rack peripherals and prototype wire harness using CAD tools; assemble robot arms and controllers for teleoperation; as well as train machine learning models, among other things.

This research project is exciting for me because I can study how LLMs and robotics work together programmatically.

---

**Project Proposal:**

<div class="row">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/llm/1.jpg" title="slide 1" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="row">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/llm/2.jpg" title="slide 2" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="row">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/llm/3.jpg" title="slide 3" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="row">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/llm/4.jpg" title="slide 4" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="row">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/llm/5.jpg" title="slide 5" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="row">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/llm/6.jpg" title="slide 6" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="row">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/llm/7.jpg" title="slide 7" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="row">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/llm/8.jpg" title="slide 8" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="row">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/llm/dexterous_hands.jpg" title="dexterous hands" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="row">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/llm/9.jpg" title="slide 9" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="row">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/llm/10.jpg" title="slide 10" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="row">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/llm/11.jpg" title="slide 11" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="row">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/llm/12.jpg" title="slide 12" class="img-fluid rounded z-depth-1" %}
    </div>
</div>

---
