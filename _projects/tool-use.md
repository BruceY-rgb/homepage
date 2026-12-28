---
layout: page
title: Do AI agents use the evidence they retrieve?
permalink: /projects/tool-use/
category: Research
importance: 3
illustration: tools
institution: Zhejiang University
advisor: Prof. Hehe Fan
role: Researcher
period: Apr 2026
description: I built a benchmark that follows a tool result through an agent’s reasoning to check whether the evidence supports its final answer.
cv_summary: I built a benchmark and replayed agent runs to check whether agents carried tool results into later steps, interpreted them correctly and used them to support their answers. I used those checks to improve performance on long tasks.
---

<div class="project-byline">{{ page.advisor }}, {{ page.institution }} · {{ page.period }}</div>

## Following a result through a task

Imagine an agent that looks up a price in euros and uses it in a budget in dollars. The lookup can succeed even if the agent silently drops the currency. A test that only checks the tool call would miss the error.

I built a benchmark to distinguish three questions. Did the result reach the next step? Did the agent interpret it correctly? Can a reader trace the final claim back to the evidence?

## Replaying the evidence

I logged tool outputs and subsequent decisions, then replayed the runs offline. At each step I checked the conditions the agent needed to satisfy and traced claims back to the original tool results. This helped isolate where the agent lost or misread information.

I used those findings to change how the software running the agent handles tool results. The changes improved task completion on longer runs.

[All projects]({{ '/projects/' | relative_url }})
