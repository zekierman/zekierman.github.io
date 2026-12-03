---
title: "Bringing LLM Council to Herdr"
date: 2026-12-03
---

I saw Andrej Karpathy's LLM Council project and wanted to bring the same idea to herdr as a plugin. Herdr is a terminal application that allows users to run multiple AI coding agents side by side. [Council](https://github.com/zekierman/herdr-council) asks different AI agents the same question. Then, the agents rank each other's answers, and a judge agent writes a final answer. I think using multiple AI models is useful because they have different strengths. One AI can miss something that another AI notices.

Karpathy's project is a web application that uses the OpenRouter API. Mine is different: it uses existing coding agents inside herdr, like Claude Code, Codex and Antigravity. Users can use their existing AI subscriptions without paying separately for API usage. These agents can also read the user's code. On the first day, I built a simple prototype in Go that sends the same question to multiple AI agents and collects their answers. One problem was that Antigravity appeared idle while it was still thinking. Council thought the agent had finished its work. I fixed it by checking if the answer file was growing and adding an extra 45 seconds of waiting.

When the models agree, I can trust the answer more, but not completely. All models can make the same mistake, so agreement does not always mean the answer is correct. Even with Council, I still need to check the final answer myself.

**Sources**

- Karpathy, A. *LLM Council.* <https://github.com/karpathy/llm-council>
- Zheng, L. et al. (2023). *Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena.* <https://arxiv.org/abs/2306.05685>

*AI note: I used Claude to choose a topic, look through my project's commit history, find a paper and check my grammar. I wrote the text myself.*
