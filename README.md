### Hi, I'm Calixte

I build useful tools, I work on open problems in math with certified computation, and I'm interested in systems and networking. Computer science student in Strasbourg, France.

**Math**

- **EFX for four agents** ([code](https://github.com/calixtemaraquin/efx-four-agents)), still open: when four people with additive valuations share indivisible goods, is there always an allocation that is envy-free up to any good (EFX)? It is known up to 9 goods. A certified counterexample search (CEGAR; every closure found by Z3 and re-checked by cvc5) finds no counterexample and proves the case of at most 3 types of goods up to 16 goods (100 of 100 families). It also closes 21 of the 35 families with 4 types and 10 to 12 goods; 10 distinct goods near the diagonal stay open after 12 runs of 3 hours. Solver-certified, not refereed.
- **Proximity gaps of small Reed–Solomon codes** ([code](https://github.com/calixtemaraquin/rs-proximity-gaps)): the exact mutual correlated agreement error of Reed–Solomon codes of length 8 and 16 over prime fields up to 193, by exhaustive search checked by separately written programs. It reproduces the 21 known small-case values and computes 49 more that are not in the existing table. It says nothing at the sizes of the Ethereum Proximity Prize, which stays open.

**Projects**

- **Drawit**: a drawing application built with React, TypeScript and Fabric.js. I'm refining it before sharing it publicly.

**Open source contributions**

- [ponytail](https://github.com/DietrichGebert/ponytail), a coding-agent plugin: a resumed session keeps its task row when its project folder changes ([#1616](https://github.com/DietrichGebert/ponytail/pull/1616)).
- [Neuron](https://github.com/Kwinzz/Neuron), a desktop cockpit for AI coding agents: chat links, Codex command and web-search display, sub-agent counting and start-up errors ([#6](https://github.com/Kwinzz/Neuron/pull/6), [#8](https://github.com/Kwinzz/Neuron/pull/8), [#25](https://github.com/Kwinzz/Neuron/pull/25), [#27](https://github.com/Kwinzz/Neuron/pull/27), [#29](https://github.com/Kwinzz/Neuron/pull/29), [#31](https://github.com/Kwinzz/Neuron/pull/31)).
- In review: fixes to [crewAI](https://github.com/crewAIInc/crewAI/pulls?q=is%3Apr+author%3Acalixtemaraquin) tools and to the [Ghidra MCP server](https://github.com/bethington/ghidra-mcp/pulls?q=is%3Apr+author%3Acalixtemaraquin) (negative numbers in `convert_number`, built-in type sizes, memory dumps).

More projects will appear here as they take shape.
