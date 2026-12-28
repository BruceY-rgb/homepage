---
layout: page
title: Humanoid motion retargeting
permalink: /projects/motion-retargeting/
category: Research
importance: 1
illustration: motion
institution: Zhejiang University and Unitree Robotics
advisor: Prof. Siliang Tang
role: Motion control researcher
period: Feb 2026 – Jun 2026
description: I adapted human motion to Unitree’s H1 and G1 robots. In our tests, joint angle error fell from 8.2° to 3.1°.
cv_summary: I developed a bone encoder and a differentiable mapping between skeletons, then timed rewards to each robot’s progress. Joint angle error fell from 8.2° to 3.1°, and the success rate for highly dynamic movements rose from 40% to 75%. I deployed the controllers on Unitree H1 and G1 robots.
---

<div class="project-byline">{{ page.advisor }} · {{ page.institution }} · {{ page.period }}</div>

## From a human skeleton to a robot

A person and a humanoid robot can reach the same point with different joint angles. Even two robots may have different limb lengths and joint layouts. I worked on a motion foundation model that accounts for these differences.

I added a bone structure encoder and a differentiable bone mapping matrix to an SMPL-based representation. I also adapted the [BeyondMimic](https://arxiv.org/abs/2508.08241) tracking pipeline to extract features and transfer motion between skeletons more efficiently.

## Timing the reward

I designed a reinforcement learning strategy that adjusts reward timing to how much of a movement the robot has completed. This lets the controller receive feedback at comparable stages of the motion even when the robot and the human move at different speeds.

In our tests, the success rate for highly dynamic movements rose from **40% to 75%**. Joint angle error fell from **8.2° to 3.1°**, and the Fréchet Inception Distance (FID) fell from 0.42 to 0.21.

## On the robots

I deployed the controllers on the Unitree H1 and G1. In a separate transfer test on the G1, joint angle error stayed below 3° with about 15% of the data for fine-tuning.

[All projects]({{ '/projects/' | relative_url }})
