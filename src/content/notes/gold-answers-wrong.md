---
title: 'Eight of our twenty gold answers were wrong'
date: 2026-07-09
kind: surprised-me
tags: ['rag', 'evaluation', 'law']
---

For a group project we are building an assistant that answers questions about
Sri Lanka's Personal Data Protection Act. To score it we had 20 questions with
draft answers. Before running anything I checked each answer against the text
of the Act, and had to correct 8 of the 20.

Some pointed to the wrong section. The answer on withdrawing consent cited
section 12, and it is section 14. Others sounded right because they were really
about the GDPR. The answer on erasure listed a ground that the Sri Lankan Act
does not have.

That second kind worries me more. A model that has read a lot about the GDPR
would make the same mistake, and our answer key would have marked it correct.

A wrong answer key does not crash anything. It just makes every score after it
mean less. So the key gets checked against the source first, and only then does
the system get scored.
