# Course reading list

- An Introduction to Statistical Learning, with Applications in Python.
- The Truth about Linear Regression, Cosma Shalizi.
- CMU Modern Regression lecture notes.
- Applied Predictive Modeling, Max Kuhn and Kjell Johnson.
- Statistical Rethinking, 2nd edition, Richard McElreath.

Verify relevant sections and page references against the assigned editions.

## Optional readings: density estimation and information

- [Philippe Lemoine: k-nearest neighbors and kernel density estimation](https://x.com/phl43/status/2136213526951723253) · Compare fixed-bandwidth KDE with a radius set by the kth neighbor; derive the estimate as observations per local volume. Post subject verified; its two textbook images have not been reviewed. Treat as a prompt for a small density-estimation experiment rather than a verified textbook excerpt.
- E. T. Jaynes, *Entropy and Search Theory* (1985) · [Original scanned paper (PDF)](https://bayes.wustl.edu/etj/articles/search.pdf) · [Author bibliography, item 51](https://bayes.wustl.edu/etj/node1.html); [Paleologo's post about a re-typeset edition](https://x.com/__paleologo/status/2137564676489957723). A follow-on reading about Bayesian search and information; the linked modern typesetting has not been inspected.
- [MIT 9.520: Statistical Learning Theory and Applications](https://poggio-lab.mit.edu/9-520) · Learning guarantees, regularization and kernels; consult as a theory companion rather than replacing the statistical modeling syllabus.

## Optional readings: causal inference

- [Scott Cunningham: Causal Inference, Chapter 4 — Directed Acyclic Graphs](https://mixtape.scunning.com/04-directed_acyclical_graphs) · Read §§4.1–4.3 on confounding, the backdoor criterion, and collider bias, especially the simulated discrimination/occupation example. Under its assumed linear data-generating process, adjusting for occupation both blocks a mediated causal path and opens a noncausal path through unobserved ability; the true total and direct effects are distinct. The simulation illustrates the mechanism, not an empirical estimate of a real-world wage gap. Includes Python, R and Stata examples. [Errata](https://mixtape.scunning.com/errata).
- [Miguel Hernán and James Robins: Causal Inference — What If](https://miguelhernan.org/whatifbook) · Free author-hosted text and companion code/data; use potential outcomes, causal estimands, exchangeability, positivity, consistency, and g-methods as foundations. Companion to the statistical modeling syllabus (§9) and possible later dedicated causal-inference course.
