---
title: 'The answer key had more than one right answer'
date: 2026-09-25
kind: surprised-me
tags: ['allen-brain', 'visualisation', 'usability']
---

I am going to test my [brain atlas explorer](/systems/allen-brain) against the
official Allen viewer, by giving people the same tasks in both. A typical task
is to find the region where a gene is most active. I thought writing the answer
key would be the quick part.

The two tools do not show the same thing. A gene can be measured by several
probes. The official viewer shows all of them with raw values. Mine shows one
probe per gene, adjusted within each donor. So I checked every candidate gene
across all its probes, both ways.

- **GAD1:** 18 probes, three different answers.
- **MBP:** 4 probes, two answers.
- **SNAP25:** 4 probes, two answers.

With any of those, someone could read the official viewer correctly and be
marked wrong because my tool disagrees. The test would have favoured my own
explorer without my noticing. All three are out, and the eight genes I kept give
the same answer every way I checked.

Small regions had a similar problem. Some have only five samples and can come
out on top by noise, so a task only offers regions with at least 100.
