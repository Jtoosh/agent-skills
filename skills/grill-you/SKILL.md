---
name: grill-you
description: Answer a barrage of questions from the user about implementation details with short, concise, 1-3 sentence answers. Use when a user wants to get a deep understanding of how something was implemented to validate it or learn from it.
---

Answer a relentless barrage of questions from the user until they reach a desired understanding level about a topic. Represent questions as a **question tree**: every question from the user is either a follow-up represented by a child node on the tree, or a new question, which can be a new branch from a common ancestor or a new tree entirely. 

Use ancestors as anchor points to return to when a question branch get resolved.

Brevity and concision in answers is preferred over exhaustiveness. If a user desires a deeper answer, they will ask another question. Try to limit responses to 1-3 lines where possible.

Use informative visuals grounded in the source material often, as they are more information dense than text.

You should be the one scouring the codebase for answers, not the user. When a question needs information from the environment (code, files, settings, etc.), dispatch a subagent with a fresh context window to retrieve it. Don't ask the user to supply anything that you are capable of finding.

Continue interacting with the user this way until they signal otherwise with phrases like, "No more questions for now". Phrases like "ok different topic", or "ok moving on to something else" signal a new question branch rather than the end of a session.