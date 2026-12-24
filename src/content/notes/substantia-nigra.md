---
title: 'I nearly explained a result that was only a small sample'
date: 2026-09-24
kind: changed-my-mind
tags: ['allen-brain', 'validation', 'small-samples']
---

Yesterday one region stood out in the [Allen brain](/systems/allen-brain)
results. The classifier found substantia nigra with a recall of 0.897 under the
random split. When I held out whole brain structures, it fell to 0.054.

It is easy to start explaining a number like that. Maybe its two parts really
are that different from each other.

Today the run that adds the right side of the brain finished. Same region, same
two parts, same strict split, but 52 samples instead of 37. Recall came back up
to 0.500.

So most of that collapse came from having too few samples, and I should not read
it as a fact about the tissue. The overall result barely moved: the random split
flatters the model by 0.274 with both sides, against 0.270 with one.

The headline held and the most interesting detail did not. I will look at the
sample count before I look for a reason.
