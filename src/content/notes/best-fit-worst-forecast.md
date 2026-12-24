---
title: 'The model that fitted best forecast worst'
date: 2026-11-25
kind: surprised-me
tags: ['statistics', 'time-series', 'forecasting']
---

For the statistics project I had been choosing an ARIMA model for daily stock
returns by trying 128 of them. Today I replaced that with the textbook way: read
the candidates off the autocorrelation plots, then test each one.

One model won clearly. It uses lags 1, 2, 3, 6 and 17. It had the lowest AIC and
BIC, every coefficient was significant, and it was the only candidate that
passed all the checks.

Then I ran it on 825 days it had not seen, and it had the highest error of all
the ARIMA models. It was 1.1% worse than the naive forecast, which is the
simplest baseline we have. The patterns at lags 6 and 17 were there in the
training years and did not last.

The gaps are small, and after correcting for the number of tests none of these
models is reliably better or worse than another. So I cannot say the winner is
bad. I can say that winning in the training data told me nothing useful about
the forecast.
