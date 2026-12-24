---
title: 'Adding a model made it worse, until code checked its answers'
date: 2026-11-11
kind: changed-my-mind
tags: ['llm', 'evaluation', 'local-llm']
---

I am building ReconLens, which compares invoices with purchase orders and flags
what does not match. Plain rules do most of it. The idea was to send only the
doubtful cases to a local model, qwen3:8b, and let it decide.

On the development data, that was worse than the rules alone. Precision fell
from 89.9% to 80.9% and recall from 94.7% to 89.4%. In 15 cases an invoice
really had no purchase order, and the model talked the system out of the flag in
12 of them.

So I changed who decides. The model can now suggest which order an invoice
belongs to, but the flag stays unless code confirms it from the vendor, the
dates, the quantities and the prices. If the model says an invoice overcharges,
code has to be able to work out the amount.

With both checks, precision is 96.5% and recall 97.6%. I tuned on that same
data, and the last figure comes from rescoring saved replies, so it is not a
result yet. The held-out test is what counts.

I used to think of the model as the judge for hard cases. It works better as the
one who makes suggestions.
