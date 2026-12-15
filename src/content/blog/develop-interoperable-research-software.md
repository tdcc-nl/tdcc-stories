---
title: Develop interoperable research software
description: >-
  Practical starting points for research software developers who want their
  tools to work well with other software, data and infrastructure.
pubDatetime: 2026-11-23
modDatetime: 2026-12-15
author: TDCC LSH
draft: true
featured: true
storyType: how-to
audience:
  - research-software-engineers
  - researchers
organisations:
  - TDCC LSH
tags:
  - interoperability
  - research-software
  - fair software
  - standards
links:
  - label: FAIR principles for research software (FAIR4RS)
    url: https://doi.org/10.15497/RDA00068
  - label: bio.tools registry
    url: https://bio.tools
  - label: Research Software Directory
    url: https://research-software-directory.org
  - label: EDAM ontology
    url: https://edamontology.org
contact:
  name: Vedran Kasalica
  email: vedran.kasalica@health-ri.nl
---
## The problem
 
Developers often lack clear guidance on how to design and implement interoperable research software, or on how to evaluate the interoperability of existing software. Interoperability means that software can work with other tools, data and infrastructure without custom glue code or manual workarounds. Many tools work well on their own but fall short of this.
 
Interoperable software saves resources. It lets larger communities reuse and contribute to it, which makes it more stable and sustainable, and cheaper to maintain over time.
 
## The idea
 
A practical checklist for developers, in three steps. It builds on our paper and on resources that already exist, so you don't have to work it out from scratch. For the background and for how to evaluate existing tools, see the paper.
 
1. Pick your interaction profile.
2. Check the four interoperability dimensions.
3. Describe and register your software.
 
## Step 1. Pick your interaction profile
 
What your tool needs depends on how it will be combined with other tools. We call this the **interaction profile**. Pick the one that fits, or more than one if your tool serves several.
 
- **Workflow-orchestrated.** Your tool runs as a step in a pipeline, for example in Nextflow, CWL or Galaxy. Nobody is watching, so it has to run unattended, take predictable inputs and fail with clear errors.
- **Library or code-embedded.** Other code imports or calls your tool. Its users need a stable, documented API and an easy install from the package manager of your language.
- **Human-mediated.** A researcher moves data between your tool and others, for example through a web portal or a visualisation app. They need clear steps, helpful feedback, and import and export in standard formats.
 
One interface can serve several profiles. A REST API can be a workflow step, a dependency of another application, or something a researcher queries by hand.
 
Figure 1 shows what each profile means for the four interoperability dimensions.
 
![figure1 (1).png](</assets/figure1 (1).png>)
 
*Figure 1. What each interaction profile (columns) asks for in each interoperability dimension (rows). Technical and legal requirements change with the profile. Semantic and organisational requirements apply to all of them.*
 
## Step 2. Check the four interoperability dimensions
 
Tools only work together smoothly if they line up on four dimensions: **technical**, **semantic**, **legal** and **organisational**. Not everything matters equally for every tool. Find your profile's column in Table 1 to see what to focus on first, then go through the checklist below.
 
![table5.png](</assets/table5.png>)
 
*Table 1. How relevant each interoperability feature is per interaction profile. ++ usually relevant, + sometimes relevant, empty rarely relevant. The last column links each feature to the recommendations below. From Table 5 in our paper.*
 
The numbers in brackets point to the matching recommendations (R1 to R21) in our paper.
 
### Technical: can your tool run and connect?
 
Your tool has to run where it is needed, and its inputs and outputs have to fit the tools around it.
 
**Make it run anywhere**
 
- Ship something people can install or run, not just source code. That can be a package on PyPI, CRAN or Maven, an installer, or a container (R2).
- State which operating systems and processor architectures you support (R3).
- Manage dependencies with a dependency manager or a reproducible environment file (R4).
- *Workflow and human-mediated.* Publish versioned container images ([Docker](https://www.docker.com/), [Apptainer](https://apptainer.org/)), ideally built automatically at each release. A Dockerfile in the repository is not enough (R5).
- *HPC.* Consider adding your tool to a shared software stack such as [EESSI](https://www.eessi.io/docs/) (R6).
- *Workflow.* Ship a [CWL](https://www.commonwl.org) or [Nextflow](https://www.nextflow.io) wrapper, or point to a maintained one, and test it against your releases (R7).
 
**Make it connect**
 
- Document every interface and version it, marking breaking and deprecated features (R8).
- Follow the conventions of your interface type, such as the [CLI Guidelines](https://clig.dev) for command-line tools and [OpenAPI](https://www.openapis.org) for web APIs (R9).
- *Workflow and library.* Use consistent exit codes, exceptions and error messages, so callers can tell success from failure (R10).
- For every input and output, say how it is passed (file, standard input, HTTP payload) and in which format. Prefer open formats your community already uses (R11, R12, R14).
- When a format does not fix the structure, as with JSON or CSV, provide a schema or follow a domain standard such as mzML or FHIR (R13).
 
### Semantic: does the data keep its meaning?
 
Reading a file is not the same as understanding it. Two tools can both use CSV and still disagree on what the columns mean.
 
- Annotate operations, inputs, outputs and data types with terms from a shared ontology, such as [EDAM](https://edamontology.org) in the life sciences (R12, R15).
- Describe the software itself with an ontology such as the Software Ontology (SWO) (R16).
- Keep free text for human readers, and document your own terms where no shared one exists (R17).
 
### Legal: are you allowed to combine the tools?
 
- Choose a licence and state it clearly (R18).
- Say separately whether the source code is available. Public code without a licence is not reusable, and a permissive licence does not guarantee you can get the code (R19).
- Document any restrictions from contracts, data protection or data access (R19).
 
Your profile matters here too. Importing a library can carry copyleft or attribution obligations into the calling code. Calling a web service usually does not.
 
### Organisational: will it keep working?
 
- Use standard authentication such as [OpenID](https://openid.net), and explain how people get access (R20).
- Name the maintainer, the maintenance status, a support channel and any deprecation plans (R21).
 
## Step 3. Describe and register your software
 
Others can only combine your tool with theirs if they can find it and see what it does.
 
- **Add metadata to your repository.** A [CodeMeta](https://codemeta.github.io) or [CITATION.cff](https://citation-file-format.github.io) file lets others find, cite and reuse your software.
- **Register your tool.** Use [bio.tools](https://bio.tools) for life sciences tools, the [Research Software Directory](https://research-software-directory.org) across all domains, and [WorkflowHub](https://workflowhub.eu) for workflows.
- **Keep metadata up to date automatically.** [autoMETAte](https://github.com/ubvu/autoMETAte) fills in your metadata file on every commit, and the [GitHub to bio.tools bridge](https://github.com/bio-tools/biohackathon2025) keeps your repository and registry entry in sync.
- **Package results with context.** Use [RO-Crate](https://www.researchobject.org/ro-crate/) to bundle outputs with their metadata and provenance.
 
## Other resources
 
- **[FAIR4RS principles](https://doi.org/10.1038/s41597-022-01710-x).** The community principles for findable, accessible, interoperable and reusable research software.
- **[FAIRsharing](https://fairsharing.org).** Find the standards, formats and vocabularies already used in your domain.
- **[The Turing Way](https://doi.org/10.5281/zenodo.3233853).** A handbook on reproducible environments, packaging and collaboration.
- **[FAIR software checklist](https://fairsoftwarechecklist.net/).** A quick self-assessment for your project.
 
## Go deeper in the paper
 
This story covers what to do. The paper explains why, and goes further.
 
- Why interoperability is a relation between two tools for a given task, not a property of one tool.
- How to evaluate the interoperability of existing tools, and why the result is a profile across dimensions rather than a single score.
- Which metadata schemas and registries to use, and how to keep them in sync.
- When one tool can replace another (substitutability).
 
Read the preprint on [arXiv](https://arxiv.org). <!-- TODO replace with the preprint link -->
 
## Based on
 
- Our paper [*Research software interoperability, best practices and assessment*](https://arxiv.org) <!-- TODO replace with the preprint link -->
- The TDCC-LSH workshop "How Interoperable Are Our Tools, Really?" (Utrecht, 21 May 2026)
- Existing standards, resources and examples from the community