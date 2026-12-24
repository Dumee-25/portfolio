---
title: 'A p-value of 0.0018 that I had to take back'
date: 2026-11-20
kind: changed-my-mind
tags: ['statistics', 'time-series', 'honesty']
---

Our statistics report said that Sri Lankan stock returns became more variable
after the rupee was floated in March 2022. The variance is 27% higher, and
Levene's test gave an adjusted p-value of 0.0018. It looked settled.

Levene's test assumes that each day is independent of the last. Stock returns
are not like that. Wild days come in clusters, so a thousand trading days hold
less information than a thousand separate ones.

A block bootstrap keeps neighbouring days together. We had run it with blocks of
5, 10 and 20 days, and every interval for the difference included zero. Those
numbers were already in our own results, and the report still led with the
p-value.

So the claim is now "not supported". The variance in our sample did go up, but
we cannot say it is more than clustering.

I fixed another line on the same day. The dollar went from 201 to 299 rupees
that month, a rise of about 49%. Our wording made it sound as if the rupee had
lost 49% of its value. It lost about a third.
