---
layout: default
title: "You can't build a scientific LLM wiki on agentic search alone"
date: 2026-12-08
categories: [llm]
tags: [LLM wiki, AI agents, open access, literature search, human-in-the-loop]
---

{% include blog-meta.html %}

> 😎 Nerd your day! 🤓

In my [previous post](/blog/llm-wiki-and-academic-review.html), I wrote about writing a scientific review with Claude Code and an LLM wiki. One lesson deserves a post of its own: **AI agents can't read most of the science they cite.** They stop at the abstract, and the abstract is not the paper.

![Agents stop at the abstract, humans follow the references: search leads to an interesting paper, the agent is blocked from the full text, and the human snowballs backward to older papers and forward to newer ones](/pics/posts/llm-wiki_agent_search_fails.png "Agents stop at the abstract")
<figcaption><em>The agent gets 403 Forbidden and the abstract at best. The human downloads the full text and follows the references both ways.</em></figcaption>

## Open access, for humans

A growing share of research is open access: free for anyone to read. Anyone human, that is. Publishers protect their sites against bots, and that protection does not ask whether the bot is a scraper or a research assistant. An agent asking for the full text often gets `403 Forbidden`, a login wall or a cookie page, and at best the abstract and the bibliographic details.

That is enough for the agent to write something. And that is the problem.

## The abstract is the least scientific part of a paper

The science is in the full text. The abstract is the paper's advertisement: a few hundred words written to make you read the rest. It leaves out what a reviewer needs most:

- the methods: which cells, which platform, 2D or 3D, how many samples;
- the conditions under which a result holds;
- the limitations the authors admit in the discussion;
- the numbers, and how they were measured.

An agent that has only the abstract does not stop and say "I don't know the methods". It fills the gaps with something plausible, in the same confident tone as everything else it writes.

## What happened in my wiki

Two wiki pages in my review were written from metadata alone. One PDF was 62 MB, too large for the agent's tools; the other was blocked by the publisher. Both sources were nevertheless cited with substantive claims in the draft, in the text and in a table.

A health check of the whole draft caught it, and the full texts showed what had gone wrong:

- One source is an in silico model. The draft had put it in a **3D** context; the full text describes a **2D** model, with drug simulations validated only qualitatively against published data.
- The other source is an analysis platform, and its description had to be corrected, including how it defines the field potential duration.

The irony: both full texts had been open access all along, under CC BY on Europe PMC. Just not on the publisher's page where the agent knocked.

The fix became a rule in the repository: **summarise from the full text, never from metadata.** And because a rule in a prompt is not enough on its own, every ingest now writes a `Checks:` line in the log, saying whether the full text was read, which figures were viewed and where the author list came from, and a script warns when that line is missing.

## Even the AI reviewer settled for the abstract

Later, an AI reviewer of the manuscript suggested a new source on 3D recordings, with a ready-written sentence to add. Its reasoning: the publisher's page and PubMed give the bibliographic details and the abstract, *so downloading the whole article is not necessary for a limited mention.*

I did not have the full text, so the source is not cited. A sentence about a paper should come from the paper.

## The human part: old-fashioned literature search

So the human stays in the loop, and not only for checking at the end. Three things the agent could not do for me:

📥 **Download the full texts.** Through the library, the publisher, Europe PMC or the authors. The agent then works from the file in `raw/`, not from a web page.

🔎 **Search the old-fashioned way.** Google, Google Scholar, publisher databases, PubMed. The agent's own web searches alone were not enough; good old googling found things it did not.

❄️ **Snowball.** When a paper is good, read its references (backward: what it builds on), and look up who has cited it since (forward: who built on it). Each good find becomes the next seed. Forward snowballing needs time to work: a paper from last month has few citations yet, so for the newest work, search and alerts matter more.

Snowballing is where the best sources often hide. The papers in a good paper's reference list are the ones its authors thought mattered, and the papers that cite it are the conversation that followed. No keyword search reproduces either.

## What the agent is good at

None of this means the agent is useless for sources. It is good at suggesting search terms and synonyms, at triaging a list of hits by their abstracts, and at the bookkeeping once the sources are in: one wiki page per paper, cross-references, the reference list, the claims list.

The line I would draw: **an abstract can tell you what to read, never what to write.** Use it to decide which papers to download. Then read them, or let the agent read them, in full.

## Summary

Agents stop at the abstract; humans follow the references. A scientific LLM wiki built on agentic search alone is built on abstracts, and an abstract leaves out exactly what a review needs. Finding and reading the sources is still a human job. Once they are in, the agent can take it from there.

📝 Happy (careful) searching! 😊

## Links

- Previous post: [Writing an academic review with an LLM wiki](/blog/llm-wiki-and-academic-review.html)
- The paper repository, with the log of the incident: [MEA_review_llm_wiki](https://github.com/AnaHill/MEA_review_llm_wiki)
- The paper on Zenodo: [doi.org/10.5281/zenodo.24459573](https://doi.org/10.5281/zenodo.24459573)
- Template for researchers: [llm-wiki-academic-template](https://github.com/AnaHill/llm-wiki-academic-template)

---
<a href="{{ site.baseurl }}/blog/" style="color:green;"><strong>⬅ To My Blog list</strong></a><br>
<a href="{{ site.baseurl }}/" style="color:green"><strong>⬅ To My Main Page</strong></a>
