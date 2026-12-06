---
title: Where is your data model? Getting your metadata right from the start
description: >-
  Your spreadsheet, the standard for your field and the repository each describe
  your experiment in their own way. At CropXR we wrote our data model down in
  one place with Metaseed. This is what helped, and what still doesn't work.
pubDatetime: 2026-12-06
modDatetime: 2026-12-06
author: Mijke Jetten & Sören Wacker
draft: true
featured: false
storyType: how-to
audience:
  - researchers
  - data-stewards
organisations:
  - TU Delft
  - CropXR
  - TDCC LSH
tags:
  - metadata
  - standards
  - data-sharing
  - fair
links:
  - label: Try Metaseed without installing (Hub pilot)
    url: https://metaseed.ewi.tudelft.nl/hub/
  - label: Metaseed documentation
    url: https://sorenwacker.github.io/metaseed/
  - label: Introduction slides
    url: https://sorenwacker.github.io/metaseed/slides/
  - label: Source code
    url: https://github.com/sorenwacker/metaseed
contact:
  name: Sören Wacker
  email: s.wacker@tudelft.nl
---
You've finished your experiment and want to put the data in a public repository such as [ENA](https://www.ebi.ac.uk/ena/browser/). The submission form asks for fields you've never heard of, and your own notes are in a spreadsheet with your own column names. So you retype everything and guess at a few fields.

We had the same problem at [CropXR](https://www.cropxr.org/), a Dutch research institute that develops climate-resilient crops. Every data steward there asked one question: what is our data model? Which fields do we record, and what do they mean? Nobody could answer it in one place.

## Why it's hard

Your data model is a compromise. Researchers describe the experiment, often in spreadsheets. A standard such as [MIAPPE](https://www.miappe.org/) says what to record, and the repository says what it accepts. Then your platform, for us [FAIRDOM-SEEK](https://seek4science.org/), decides how it's stored. Everyone depends on that model, but nobody can see it in one place.

At CropXR the model was split between SEEK configuration files and the SEEK instance itself. Some fields existed only on the instance. People had assumptions that couldn't be implemented. MIAPPE doesn't fit neatly into [ISA](https://isa-tools.org/), and we had no way to compare the two.

> **Some terms**  
> Metadata: the information that describes your data, such as what you measured and on which samples.  
> Metadata standard: an agreed list of what to record for a type of research. MIAPPE is used for plant phenotyping, [REMBI](https://doi.org/10.1038/s41592-021-01166-8) for imaging.  
> ISA: a general structure for life science studies. The Investigation is your overall research goal, and each Assay is something you measured.

## What we did

During my [TDCC-LSH FAIR Fellowship](https://tdcc.nl/projects/tdcc-lsh-project-initiatives/tdcc-lsh-fair-fellowship-programme-building-a-network-of-experts-for-responsible-handling-of-digital-research-data/) I built [Metaseed](https://sorenwacker.github.io/metaseed/). It writes a data model down as one file, a profile. The profile lists every field with a description, an example and the allowed values, plus the rules to check them. Researchers, data stewards and AI assistants all work from that same file.

We started by opening ISA and MIAPPE side by side and comparing them field by field. Red shows what's only in ISA, blue what's only in MIAPPE, orange what's in both with different fields. That was the comparison we'd been missing.

Then we built our own profiles on top of ISA and MIAPPE, added ENA's checklist fields, and pushed them to FAIRDOM-SEEK from one source. Researchers now fill in a form generated from the profile, or import a spreadsheet, and get ontology term suggestions as they type. Metaseed checks the entries while they edit and names the field that is wrong. From the ENA profile it writes the submission files.

We now have one versioned model, with every field defined.

## What didn't work (yet)

FAIRDOM-SEEK lets an assay hold only one sample type, so one assay in our model becomes two in SEEK. We had to bend our model to fit the platform.

You can't yet export from your own profile straight to an archive. An AI assistant can copy the data into the ENA or MetaboLights profile, and Metaseed checks the result. It works, but it's an extra step. SEEK templates made with Metaseed also still need a SEEK administrator to install them.

The shared Hub is a pilot at TU Delft. Without funding there's no commitment to keep it running, so don't keep your only copy there.

## Tips

- Write down your data model before you collect data. One page with your fields and what they mean is enough to start.
- Start from the standard for your field. Adapt it before you invent something new.
- If you need two standards, compare them first. You'll see where they clash before it costs you time.
- Don't retype records that already exist. Metaseed can import them from ENA, [PRIDE](https://www.ebi.ac.uk/pride/), [MetaboLights](https://www.ebi.ac.uk/metabolights/) or Excel.
- Pick ontology terms instead of free text, so others can search your data.
- If an AI assistant helps you, let it work from the profile. It can't add fields the profile doesn't define, and its output goes through the same checks. Read what it made anyway.
- Ask your data steward which repository and standard fit your data. They may already have a template.

## Try it

You can try [the Hub](https://metaseed.ewi.tudelft.nl/hub/) in your browser and sign in through SURF. To run Metaseed on your own computer you need Python 3.11 or later and [uv](https://docs.astral.sh/uv/):

```
uv tool install 'metaseed[profiles,ui]'
```

Then run `metaseed ui`, open the profile closest to your field and compare it with your spreadsheet columns.