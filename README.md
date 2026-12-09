# Math Playgrounds

Interactive, single-file HTML playgrounds for learning foundational math: logic and sets, relations, combinatorics,
natural-deduction proofs and real analysis. They accompany Judson's *Abstract Algebra*, Abbott's *Understanding
Analysis*, and the Lean exercises and lessons in
[abstract_algebra](https://github.com/tim-alt-delete/abstract_algebra).

**Open them in the browser:** https://tim-alt-delete.github.io/math-playgrounds/

| Playground | Topics |
| --- | --- |
| [Logic & Sets](logic-playground.html) | Truth tables, Venn diagrams, set laws (Judson Ch. 1) |
| [Relations & Mappings](relations-playground.html) | Relations, functions, injective/surjective, composition, equivalence relations |
| [Intro Combinatorics](intro-combinatorics-playground.html) | Counting principles, binomial coefficients, Pascal's triangle, the binomial theorem |
| [Combinatorics](combinatorics-playground.html) | Selections, subsets, partitions, permutations, inclusion–exclusion, Burnside |
| [Proof Checker](proof-playground.html) | Natural-deduction proofs checked line by line (Lesson 1) |
| [Real Analysis](analysis-playground.html) | Abbott Ch. 1–2: triangle inequality, suprema, ε–N limits, proof builder |

## Conventions

- Each playground is one self-contained HTML file: no build step, no dependencies, works offline. Open the file
  directly or use the GitHub Pages site.
- Add `?selftest` to the URL to run a playground's internal checks. The result is printed at the bottom of the page
  and stored on `<body>` as `data-selftest-status="pass|fail"`.
- Link to a specific tab with a hash, e.g. `combinatorics-playground.html#burnside`.

History: these files lived in `web/` of the abstract_algebra repository until they moved here; the commit history
was carried over.
