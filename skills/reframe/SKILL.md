---
name: reframe
description: "Teach the expert words for what the operator is building, borrow words from neighboring fields that solved the same problem, then rewrite their description with them. Use for $reframe."
disable-model-invocation: true
---
Read [Codex runtime contract](../codex-runtime.md) before executing this skill. It governs tools, models, settings, history, delegation, and authorization in all referenced files.

# Reframe

Teach the operator the expert words for what they are building. Start with their description and the relevant files and code they have authorized you to read.

If their description could name more than one problem, first list the two or three problems it could be, each with the one term that names it and the sign that would tell it apart from the others. Then teach the words for the most likely one and say why you picked it.

1. Give 8 to 12 terms, ranked by how much each would change what gets built. For each, give the word and its meaning in one plain sentence, the part of their description it names, one real project, paper or system that uses it that way, with a link, and what it lets them ask an agent for.
2. Pick 2 or 3 neighboring fields that solved the same shape of problem under other names. For each, say what carries over, where the analogy breaks, and which terms come back.
3. Name what they didn't mention but should care about.
4. Rewrite their description with the new words.

Use the session's available search and browsing tools to open each cited source and confirm that it uses the term that way. Use public terms in external searches and keep private project material in the session. Omit citations you cannot confirm. If source access is unavailable, still explain and rewrite the description, and report that the examples could not be verified.
