---
title: 'A model that only knew your age scored 0.868'
date: 2026-09-16
kind: surprised-me
tags: ['gait', 'validation', 'leakage']
---

In the [gait project](/systems/gait-analytics) I classify people into four
groups, three with a neurological disease and one without, from how they walk.
Each person's recording is cut into many short windows.

I had read that splitting those windows at random is a mistake, because the
same person ends up in both training and test. I wanted to see how much it
matters on this data, so I ran it both ways with a model that sees only age.

- **Windows split at random:** 0.868 balanced accuracy.
- **Whole people held out:** 0.505.

Chance is 0.25. Age is one number copied onto every window a person has, and it
says nothing about how they walk. With a random split the model just recognises
the person.

The gait features were flattered too, but by less: 0.834 against 0.648.

I knew the rule before this. Seeing a model with no gait data at all reach
0.868 is what made me believe it.
