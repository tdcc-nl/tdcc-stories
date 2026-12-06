---
layout: ../layouts/AboutLayout.astro
title: About
description: Why this site exists and how to share your own story.
---
This site collects stories from life sciences and health research in the Netherlands. Each story is about a problem with data, software or a community. People tell what they did about it.

There is a lot of good guidance on these topics. [RDMkit](https://rdmkit.elixir-europe.org/) is a good place to start for research data. Health-RI made the [FAIR Metroline](https://health-ri.atlassian.net/wiki/x/D4BDE) for health data in the Netherlands. The [ELIXIR Data Stewardship Handbook](https://elixir-europe.github.io/ds-handbook/) helps you set up data stewardship and support. You can find research software in [bio.tools](http://bio.tools) and workflows in [WorkflowHub](https://workflowhub.eu/). [The Turing Way](https://book.the-turing-way.org/) is about reproducible research and working together in communities.

Our stories show how people use this guidance in practice. We find many of them in our work for the [Thematic Digital Competence Centre for Life Sciences and Health (TDCC LSH)](https://tdcc.nl/lsh/) and [ELIXIR NL](https://elixir-europe.org/about-us/who-we-are/nodes/netherlands).

## Who the stories are for

Most stories are for researchers and data stewards. Some are for research software engineers or community managers. You can see the audience at the top of each story.

We have four types of stories. A how-to guide gives steps for a specific problem. An example is [getting your metadata ready for a repository](https://tdcc-nl.github.io/tdcc-stories/stories/where-is-your-data-model-getting-your-metadata-right-from-the-start/). A resource overview helps you find the right place for your question. An example is [where to find help with your data and software](https://tdcc-nl.github.io/tdcc-stories/stories/from-useful-links-to-a-starting-point/). We also publish success stories and lessons learned.

## How we write

We write the stories with the people involved, or we use material they shared with us. Tips for writing a story:

- Start with the problem. Use the words your reader would use.
- Address the reader as "you". Use "we" or "I" for yourself.
- Name the tools and standards you used. Link them the first time.
- Include what did not work.
- Keep paragraphs short.
- Read your draft aloud. Rewrite a sentence if you stumble over it.

The tips come from the [style guide](https://elixir-europe.github.io/ds-handbook/style-guide) of the ELIXIR Data Stewardship Handbook. You can find more examples there.

## Share your story

Do you have a story to share? Email Mijke Jetten ([mijke.jetten@health-ri.nl](mailto:mijke.jetten@health-ri.nl)), Vedran Kasalica ([vedran.kasalica@health-ri.nl](mailto:vedran.kasalica@health-ri.nl)) or Walter Baccinelli ([walter.baccinelli@health-ri.nl](mailto:walter.baccinelli@health-ri.nl)). We will write it together.

## For editors

We write and edit the stories in [Pages CMS](https://app.pagescms.org). To save anything there, on main or on a branch, you need write access to the [GitHub repository](https://github.com/tdcc-nl/tdcc-stories). Ask one of us if you need access. You can also send us your story by email.

To start a new story, go to Stories and click Add an entry. The form is the template. It asks for the title, a short summary, the story type, the audience, the organisations involved, topics, useful links and a contact person. The body is free text. A structure that often works:

- The problem
- What we did
- What did not work
- Tips
- Where to start or read more

You can change the headings to fit your story. Use Heading 2 for them.

Every time you click Save, Pages CMS saves your change straight to the branch you are working on. On the main branch, a story goes live within a few minutes after you save it. That only happens when Draft is unticked and the publication date is today or earlier. Keep Draft ticked until the story is ready and the people involved have seen it.

You can also work on a separate branch. In Pages CMS, open the branch menu at the top and choose Create branch. Give it a clear name, such as `story-metaseed`. Nothing you save on that branch appears on the site. When the story is ready, open a pull request on GitHub from your branch to main. The story goes live after the merge.