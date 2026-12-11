---
title: "Testing, teaching and talking Fortran"
date: 2026-12-10
full-width: true
classes: wide
summary-image: /assets/images/connor-fellowship-logo.svg
categories:
  - news
tags:
  - knowledge exchange
  - fellowships
  - training
  - skills
---

*Connor Aird, Centre for Advanced Research Computing, University College London, c.aird@ucl.ac.uk*

I am now at the midpoint of my CAKE fellowship –
[_Improving software sustainability and testing practices within the Fortran research software community_](https://www.cake.ac.uk/ke-fellowships/cohort2#connor-aird)
– and over the past few months, I've had the opportunity to take my work on
Fortran testing beyond UCL. I've been meeting researchers, running workshops and
chatting with developers from across the community, all while exploring ways to
make unit testing more accessible to researchers working with Fortran. These
experiences have given me plenty to think about.

The fellowship has two complementary strands: developing and delivering training
to help researchers introduce unit testing into their own projects, and
gathering feedback from the community to better understand what researchers need
from a Fortran testing framework. I hope to use these findings to contribute
improvements to [pFUnit](https://github.com/Goddard-Fortran-Ecosystem/pFUnit),
helping ensure that the framework meets the needs of the research community.

### Taking the training on the road

---

Over the past few months, I have engaged with researchers through workshops and
conversations at conferences. This has given me the opportunity to share
practical approaches to testing whilst learning more about the barriers
researchers face when adopting these practices. One such workshop - my first
outside of UCL - was delivered at the University of York as part of their
[research coding club](https://researchcodingclub.github.io/). Ahead of this, I
condensed the original two-day workshop material into a four-hour session. The
workshop was well received, and it was great to see attendees engaging with the
material. It also provided some useful insights into how the course could be
improved for future sessions.

### What the community had to say

---

I took this feedback on board when refining the workshop material ahead of the
Fortran Testing Code Clinic at the
[Fortran 70th Birthday celebrations](https://fortran-lang.org/news/2026/09-15-Fortran-birthday/),
organised by fellow CAKE fellow Joe Wallwork. The celebrations took place in
Manchester on 1 December 2026, during the week of the
[Computing Insight UK (CIUK) conference](https://www.sc.stfc.ac.uk/ciuk-2026/).
The code clinic was well attended and generated some interesting discussions.
However, getting attendees to start implementing tests in their own codebases
proved a little more challenging than I'd hoped. A recurring concern was that
introducing unit tests would require substantial refactoring of existing code.

While I understand this concern, I believe it's possible to introduce at least
some basic tests into almost any codebase, even if the existing code structure
isn't ideal. Reflecting on the session, I think I could have encouraged greater
participation by providing more detailed pre-workshop instructions, allowing
attendees to prepare their code in advance. This is something I will endeavour
to do when organising similar events in the future.

Despite this, the discussions provided valuable insight into the challenges
researchers face when adopting testing practices. The feedback gathered during
the clinic also helped identify several areas of pFUnit that could benefit from
further attention. Suggestions included:

- Reducing the amount of boilerplate code required per test.
- Providing AI agent skills specifically for writing pFUnit tests.
- Ensuring reliability across a range of compilers.
- Improving pFUnit's documentation to make it more comprehensive and up-to-date.

Of these suggestions, the need for improved documentation stood out as the most
important. This feedback will prove particularly useful as I begin contributing
to pFUnit myself, helping ensure that my contributions are informed by the needs
of its users.

### Do researchers really need automated tests?

---

Beyond the code clinic, I spent the rest of the week chatting with Fortran
developers at the birthday celebrations, the
[CoSEC conference](https://www.cosec.ac.uk/calendar/annual-conference/2026-cosec-conference/)
(a CIUK day-zero event), and CIUK itself. These conversations provided an
opportunity to better understand the current Fortran landscape and hear
different perspectives on software testing within the research community.

One particular conversation with a conference speaker highlighted an attitude I
have encountered before: their Fortran code had no automated tests, and they did
not consider testing to be something their code needed. From their point of
view, they had already carried out numerous correctness checks and compared
their results against those reported in the literature. These are valuable
approaches to verifying the correctness of research software, but they serve a
slightly different purpose from automated testing. This got me thinking about
the work still needed to demonstrate the value of automated testing to
researchers, particularly the benefits it can bring to the reproducibility and
adaptability of their research software. Developing better testing frameworks
and teaching materials is only part of the challenge; we also need to help
researchers understand why testing is worth investing time in.

### What about AI?

---

Interestingly, there was also considerable discussion about the importance of
testing as we move towards a future with increasingly AI-assisted software
development. During a breakout discussion on the future of Fortran at CIUK, one
proposed approach was to use human-written Fortran code as a reference
implementation from which large language models (LLMs) could generate heavily
optimised alternatives. These optimised implementations would need to reproduce
the behaviour of the original reference code. In this scenario, testing would
play a vital role in verifying the correctness of AI-generated code and ensuring
that performance improvements do not come at the expense of scientific accuracy.

### What's next?

---

There's still plenty to do! My next steps are to turn the feedback I've gathered
into actionable issues for pFUnit while continuing to refine the workshop
materials. I'm looking forward to putting these ideas into practice and seeing
how they help make testing a little more accessible to the Fortran community.

Whatever the future holds for Fortran, one thing is clear: testing, whether at
the unit level or otherwise, remains central to producing reliable, reproducible
and trustworthy research software.
