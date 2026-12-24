---
title: 'Three coordinates did most of the work'
date: 2026-09-23
kind: surprised-me
tags: ['allen-brain', 'validation', 'baselines']
---

The [Allen brain project](/systems/allen-brain) asks how well gene expression
can tell which brain region a tissue sample came from. With a random split,
logistic regression on 15,627 genes scores 0.831 balanced accuracy.

I also ran a baseline that never sees a gene. It gets the sample's three
coordinates and looks at its five nearest neighbours. It scores 0.747.

So under a random split, all that expression data adds 0.084 over knowing where
the sample was taken. When I hold out both the donor and the brain structure,
the genes score 0.561 and the coordinates 0.539. The gap is down to 0.022.

I had expected the location baseline to collapse under the strict split. It
dropped, but it did not collapse, so my hypothesis was only half right.

Without that baseline I would have reported 0.831 and felt good about it.
