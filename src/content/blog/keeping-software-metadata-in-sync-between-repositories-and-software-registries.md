---
title: Keeping software metadata in sync between repositories and software registries
description: >-
  Your tool is described in its GitHub repository and again in the bio.tools
  registry, and the two drift apart. We built a bridge that moves metadata both
  ways, and it cut curation time almost in half.
pubDatetime: 2026-12-07
modDatetime: 2026-12-07
author: TDCC LSH
draft: false
featured: true
storyType: how-to
audience:
  - research-software-engineers
  - it-infrastructure
organisations:
  - TDCC-LSH
  - Leiden University Medical Center
  - ELIXIR
  - University of Southern Denmark
  - University of Tartu
  - Australian BioCommons
  - SIB Swiss Institute of Bioinformatics
tags:
  - research-software
  - metadata
  - fair
links:
  - label: metadata-bridge source code and documentation (GitHub)
    url: https://github.com/bio-tools/metadata-bridge
  - label: metadata-bridge v0.1.0 (Zenodo)
    url: https://doi.org/10.5281/zenodo.24595832
  - label: "Diff Fuse: compare and merge JSON documents (Zenodo)"
    url: https://doi.org/10.5281/zenodo.23308204
  - label: bio.tools registry
    url: https://bio.tools
contact:
  name: Walter Baccinelli
  email: walter.baccinelli@health-ri.nl
---
You wrote a bioinformatics tool. The code lives on GitHub, with a README, a licence file and maybe a `CITATION.cff`. To help people find it, you also registered it in \[[bio.tools](http://bio.tools)\]([https://bio.tools](https://bio.tools)), the ELIXIR registry of life science software. Now the same tool is described in two places. A year later the version on [bio.tools](http://bio.tools) is out of date, the licence was never filled in, and the EDAM topics a curator added to the registry never made it back to your README.

That is the normal situation, not the exception. We wanted to see if a small piece of software could keep the two in step, so people don't have to.

&gt; **Some terms**

&gt;

&gt; **Repository**: where the code is developed, here GitHub.

&gt; **Registry**: a curated catalogue of tools with stable identifiers and structured metadata, here [bio.tools](http://bio.tools).

&gt; **EDAM**: an ontology of bioinformatics topics, operations, data types and formats, used by [bio.tools](http://bio.tools) to describe what a tool does.

&gt; **Curation**: a person checking, completing and correcting a registry entry.

## Why it's hard

The two platforms hold different kinds of information.

- **GitHub** knows the facts that live with the code: name, licence, latest release, programming languages, documentation links, sometimes publications.

- [**bio.tools**](http://bio.tools) knows things that need a human to work out: which EDAM operation the tool performs, which input and output formats it supports, how mature it is, how it links to workflows and training material.

Creating one good [bio.tools](http://bio.tools) entry means reading the README, the citation file, the docs site and the paper, then translating all of it into the registry's schema. Curators told us most of that time goes into copying, not thinking. In the other direction, nobody sends curated registry metadata back to the repository at all. As far as we know, nobody had tried.

## What we did

At the BioHackathon Europe 2025 in Bad Saarow, a group of us from Leiden University Medical Center, Health-RI, the University of Southern Denmark, the University of Tartu, Australian BioCommons and SIB started building a **bidirectional metadata bridge**. It works in both directions:

- **GitHub → [bio.tools](http://bio.tools).** The bridge reads a repository through the GitHub API (plus Europe PMC for publications and SPDX for licences) and writes a [bio.tools](http://bio.tools)-ready JSON file. A curator opens it as a draft entry and only has to check and complete it.

- **[bio.tools](http://bio.tools) → GitHub.** The bridge reads a curated [bio.tools](http://bio.tools) entry and proposes improvements to the repository. Anything it can fix in a file, such as a missing licence or citation, goes into a **pull request**. Anything it can't, it raises as an **issue** for the maintainer.

A few rules keep the bridge predictable. The platform you read from wins when it has a value. A missing value never deletes anything on the other side. Every conflict is logged so you can see it, not silently resolved. Each field (name, description, version, licence, topics and so on) has its own small mapping function, so it is easy to see and change what the bridge does.

You can run it as a command-line tool, a web API or a Python package. All three use the same core.

## Did it help?

We tested it with seven curators in three ways.

**New entries.** We took 84 tools from the Australian BioCommons ToolFinder that had no [bio.tools](http://bio.tools) entry yet. Half were curated by hand, half started from the bridge's draft.

- Median curation time dropped from 772 to 418 seconds per tool, **46% less**. That is about 4.5 tools per curator-hour by hand, and 8 with the bridge.

- All seven curators were faster with the bridge.

- Entry quality was the same (62.05 versus 62.01 on the [bio.tools](http://bio.tools) quality score).

- Curators kept a median of **75% of the bridge's suggestions unchanged**, and kept nearly all of them in some form.

**Existing entries.** We took 42 random tools that were already in [bio.tools](http://bio.tools) and merged the bridge's suggestions in using \[Diff Fuse\]([https://doi.org/10.5281/zenodo.23308204](https://doi.org/10.5281/zenodo.23308204)), a side-by-side JSON merge tool. This took a median of 72 seconds per entry.

- 30 entries got better and 12 stayed the same. **None got worse.**

- The merge filled 50 empty fields, mostly maturity, version and licence.

- Nearly half of the bridge's suggestions matched what curators had already entered by hand. That told us the automatic extraction is on target.