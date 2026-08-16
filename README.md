# formal-verification--verifier-scaling--code

How large a network can we certify on a low-dimensional physical disturbance family?

**Owner:** unassigned; falls naturally to whoever reaches
`formal-verification--sensor-degradation--code` phase 2 first. **Status:** new, empty.

## This is a sales gate, not a paper

The first objection from anyone technical is:

> You verified a ten-thousand-parameter network. Ours has fifty million.

We need an answer, and we do not currently have one.

## The insight that makes it cheap

**Our cost scales with network size, not with perturbation dimension**, and the
one-parameter disturbance family is why. A production-scale network on a 1-D physical family
may well be affordable when the same network on a pixel-space L-infinity ball is hopeless.
Nobody has measured where that curve falls over.

That is a measurement, not research. Sweep network size against certified bound tightness
and wall clock, on the RTX 5090. It either removes the objection or tells us the honest
ceiling before a customer finds it.

## What to measure

- network size (width, depth, parameter count, ReLU neuron count) against certified bound
  tightness and wall clock
- the same sweep at perturbation dimension 1, 2, 3, and at whatever
  `formal-verification--sensor-degradation--code` phase 2 produces, because dimension is the
  other axis and the interaction is the interesting part
- where VRAM becomes the binding constraint rather than time
- whether `patches` mode survives, or dense matrix mode is forced. On the steering study,
  forcing dense mode exhausted 12 GB. 32 GB may change that answer, and if it does, say so
  explicitly, because it changes what formulations are available.

## Report the ceiling honestly

If the answer is "we top out at N parameters," that goes in the deck as a stated limit with
the roadmap to raise it. A limit we published is credibility. A limit a customer discovers in
a technical due-diligence session is not.

## Prior art in this lab

- `formal-verification--automated-driving--code/docs/CONSTRAINTS.md`, item 8, on why width
  rather than resolution was the capacity lever under pixel-space verification, and why that
  reasoning **no longer applies** under a physical parameterization
- `lab--future-plans--docs/RESEARCH_DIRECTIONS.md`, entries Q3, P1 and R2

## License

Apache License 2.0. See [LICENSE](LICENSE) and [NOTICE](NOTICE).
