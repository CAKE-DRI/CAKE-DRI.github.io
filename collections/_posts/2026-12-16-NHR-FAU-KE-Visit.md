---
title: "Visit to Erlangen National High Performance Computing Center (NHR@FAU)"
date: 2026-12-17
full-width: true 
classes: wide
summary-image: /assets/images/placements/fau-2.jpeg
categories:
  - news
tags:
  - community
  - placements
---

<img src="/assets/images/placements/fau-3.jpeg">

For four weeks across October and November 2026 I was lucky enough to visit the
High-Performance Computing (HPC) Centre of [Friedrich-Alexander University
(FAU)](https://www.fau.eu/) in Erlangen, otherwise known as [Erlangen National
HPC Center](https://hpc.fau.de/) (NHR@FAU). This visit was sponsored by [CAKE
Placements & Visits](https://www.cake.ac.uk/about/placements/), and I'd like to
talk through some of my experiences during my visit to NHR@FAU, both from the
technical side but also the day-to-day of visiting another institution.

## Who am I and why NHR@FAU

I'm Thomas, a Research Software Engineer in Durham University's [Advanced
Research
Computing](https://www.durham.ac.uk/research/institutes-and-centres/advanced-research-computing/),
and I work principally on the [SHAREing](https://shareing-dri.github.io/)
project building a UK-wide [performance assessment
service](https://shareing-dri.github.io/assessment/) for research software.
Through existing connections I was able to reach out to Thomas Gruber, the lead
developer of the [LIKWID](hpc.fau.de/research/tools/likwid/) performance tool
suite, who was my host at NHR@FAU. 

NHR@FAU is one of several [NHR](https://www.nhr-verein.de/) (Nationales
Hochleistungs Rechnen) centres which act almost as Tier-2 HPC centres across
Germany, with NHR@FAU serving as a specialist centre for Molecular Dynamics
(MD) but with a strong reputation in HPC software performance from performance
modelling, analysis, engineering, and tools development. Hence, speaking to
these experts in software performance has expanded my own personal
understanding, but is already directly feeding into the methodology we are
building for the assessment service for the wider DRI programme.

## Travelogue (a tale of epic adventure)

I started my trip stood on the cold deck of a North Sea ferry soaking up the
views over the Port of Tyne; breathtaking. In my head I had already
romanticised the trip: I was on some epic voyage across the seas like a
northern Captain Ahab. Instead, 20 minutes later I was sat in an air
conditioned cafe onboard eating my sandwiches. Slightly less adventurous.
Within just 28 hours and only a quick ferry, coach, three trains and a bus ride
I would be at my flat in Erlangen.

**Be warned:** an overnight stay on a ship across the North Sea during high
winds is not the most relaxing experience one can go through. Eventually
though, after a slightly nauseous sleep, you get the wake up call from the crew
and I was soon disembarking through border control ready for my rail travel
across the Netherlands and Germany.

I quickly got to experience the full predictive powers of Deustche Bahn as they
accurately estimated my delay several hours before my connection at Dusseldorf,
which cut my interchange time significantly to a few minutes. However, just a
mad, frantic dash between platforms got me to my Dusseldorf to Nuremberg
connection. Once at Nuremberg, I loaded up on food and boarded my final train
to Erlangen, where I finally met my AirBnB host (to whom I wish to apologise
for my German after only 2 months of Duolingo). A massive thank you to the
admin team at NHR@FAU for coordinating my accommodation which was fully covered
by NHR@FAU. Also a thank you to CAKE for supporting my desire to travel without
flights. Thus ends my tales of travel, and so on to the computer stuff...

<img src="/assets/images/placements/fau-1.jpeg">

## Arriving at NHR@FAU

I met my host Thomas and was given a tour round the compute centre, including
their vintage computing equipment collections (e.g., see the RRZE (Regionales
Rechenzentrum Erlangen) branded punch cards above). I was allocated a desk
within the new AI-support office, of which I have to say a massive thank you to
my office mates! They were friendly and welcoming from the start, and helped me
settle in straight away.

Within an hour of arriving I was already getting my full MENSA (student
canteen) experience (thank you to the kitchen staff at FAU for their plentiful
vegan options!). Going for lunch might not sound like much, but its places like
this were you start to feel yourself become part of a community: you sit, chat,
and eat with the same faces day-to-day which breaks down the social barrier of
feeling like visitor.

<img src="/assets/images/placements/fau-5.jpeg">

As mentioned above, I was seated within the new AI-support office. Erlangen has
been undergoing an expansion like many compute centres with the commissioning
of large AI-focused machines. With the strong reputation in supporting
national-level infrastructure I was able to see the final build stages of their
newest machine.

## LIKWID

One of the main motivations for visiting NHR@FAU is its development of the
LIKWID performance tool suite. My host, Thomas Gruber, is the lead developer
and an expert in his domain. Opportunities to sit with someone who has such an
intimate knowledge of their discipline is incredibly valuable, and the progress
I was able to make on my work with LIKWID by working alongside Thomas was
hugely rewarding.  This led to immediate progress on aspects of the performance
assessment methodology, and also progress on one of the code assessments I had
been working on. These additions to the methodology have fed into the
methodology that we, as part of SHAREing, are writing up into our
[guidebook](https://github.com/SHAREing-DRI/Performance-Assessment-Guidebook)
as a community resource.

## Meeting the researchers

I was able to have long discussions with PhD students and senior researchers
across NHR@FAU, particularly on performance modelling and the tools which
support this. My first meeting was on the [ECM (Execution-Cache-Memory)
model](https://hpc.fau.de/research/ecm/) which can be considered an extension
of the roofline model to include transfers through the cache hierarchy
characterising the performance of kernels typically running on CPUs. Having a
pen-and-paper model feels like a rarity in performance work which in the world
of data-driven tools feels like a method from a bygone era.  However, the
building and, crucially, development of these models forces the analyst to
reflect on the features of the hardware and its interaction with the software.
Building the ECM model for a system can be time consuming so NHR@FAU provide
the [kerncraft](https://github.com/RRZE-HPC/kerncraft) tool to automate this.

Following this meeting, I was able to speak to the lead developer of
[OSACA](https://github.com/RRZE-HPC/OSACA), a tool to analyse the in-core
performance of basic code blocks, with different models for different
microarchitectures. This discussion demonstrated the depth that
microarchitecture-informed performance work can go, e.g., looking into the
pressure on ports, inefficiencies in the instruction pipeline, and analysing
these effects with the compiler generated assembly in [Compiler
Explorer](https://godbolt.org/). This work is fascinating and shows the value
that the researchers at NHR@FAU add, particularly through their [Core-Level
Performance
Engineering](https://hpc.fau.de/teaching/tutorials-and-courses/performance-engineering/clpe/)
course. Few groups probe so deeply into microarchitectural features, using
hardware counters, microbenchmarking, and modelling to explore aspects of
hardware. 

Multiple researchers at NHR@FAU have worked into rigorous modelling of energy
usage across CPUs and GPUs. Features of how hardware and software relate to the
power consumption of data centres is only becoming more important with the
increasing scale of data centres. However, these modelling techniques can also
help us understand trade offs between down-clocking potentially resulting in
poorer performance, but this having possibly negligible effects on codes that
strain I/O or memory. This is one of my first experiences of being exposed to
this modelling approach to energy consumption, but links well to ongoing work
within other sustainability focused DRI projects.

Cluster-level monitoring is implemented across all systems hosted at NHR@FAU.
ClusterCockpit, the in-house developed performance monitoring platform, can
gather significant data from schedulers, tools, hardware counters, etc. to
build up long-term pictures of resource utilisation. This data is monitored and
can be used to contact users and developers. In the case of developers,
researchers at NHR@FAU have worked closely in the past to optimise code bases.
With larger and more power-hungry machines, effective monitoring becomes vital
to ensure that users are informed to get the most out of the machine. It is
also worth pointing out the cohesive research nature at NHR@FAU, with the tools
developed there feeding back into the systems. For example, LIKWID is
instrumental in so much of the performance research, and hence it is a natural
feedback loop of researchers using the tool and therefore the tool responding
to the needs of the researchers.

## Added extras

The visit was excellent, and the opportunity to work not just in a different
institution but in a different country was a great experience that I'd never
had. The weekends, however, were mine! Exploring around Bavaria was wonderful
as I was able to visit local cities like Nuremberg, Bamberg, and even further
to Munich (all three pictured below). I appreciate that this is not an
official part of the visit sponsored by CAKE, but having these longer stays
allows you to immerse yourself more into a region.

<div style="display: flex; justify-content: center; gap: 10px;">
  <img src="/assets/images/placements/fau-6.jpeg" style="max-width: 20%; height: auto;">
  <img src="/assets/images/placements/fau-4.jpeg" style="max-width: 20%; height: auto;">
  <img src="/assets/images/placements/fau-7.jpeg" style="max-width: 20%; height: auto;">
</div>

## Wrap up

I had a brilliant time visiting NHR@FAU; the people were welcoming and the
technical expertise in rigorous performance analysis and modelling was
incredibly valuable, both individually but also for the SHAREing project more
broadly. I've listed below some of the key (technical) takeaways:
* Working closely with the lead LIKWID developer, Thomas, allowed me to make
  significant progress in assessing software for ongoing performance
assessments (individual assessments are linked through the [SHAREing
webpages](https://shareing-dri.github.io/assessment/)).
* The use of LIKWID is now much more integrated into the performance
  methodology for SHAREing, and we've created some worked examples to get
people started with this (hosted in our
[guidebook](https://github.com/SHAREing-DRI/Performance-Assessment-Guidebook)).
* Use of OSACA and core-level methods are beginning to feed into the
  performance methodology, though this is in earlier stages of development.
* We are looking into the possibility of running LIKWID training and a
  Node-Level Performance Engineering workshop in the UK.

Beyond technical outcomes there are a few other points of reflection. Firstly,
you really do just start to feel part of the community with a longer visit!
Within the first week I felt as though I was starting to learn how the coffee
machine worked, and was still being introduced to people. After a few weeks
though I felt as though I was becoming part of the office life. Secondly, it
is valuable to be exposed to a different working environment and culture, as it
makes you reflect on things you take for granted. Thirdly, "being the new guy"
again forces you to reflect on your own team dynamics. For example, how
welcoming do I make the office feel when someone is new? This can be simple
little things like: going for lunch or working the coffee machine, but a visit
forces you to step out of your comfort zone and, in the end, isn't that what
life is about.

Lastly, I would recommend any digital Research Technical Professional (dRTP)
take the opportunity to use the [Placement & Visits
Fund](https://www.cake.ac.uk/about/placements/) because it allows us to break
out of our day-to-day and see how others approach their work. For any dRTP
considering applying for the Placement & Visits Fund, I'd firstly say: **do
it** but, secondly, I'm always happy to meet and chat about how to get started.

*Written by: Thomas Flynn*

🎂
