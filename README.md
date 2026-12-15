# Distances at rational angles and short relations among roots of unity

[Read the paper (8 pages)](distances.pdf) · [LaTeX source](distances.tex) · [Send a correction](https://github.com/blakeandersonw/rational-angle-distances/issues/new)

**Research draft open for review.** The arguments have not been peer reviewed or formally verified. Prior references, counterexamples, and corrections are welcome.

Place $n$ points in the plane. How many pairs can be exactly one unit apart if the line joining them must make a rational number of degrees with the horizontal? For instance, a pair at $45^\circ$ counts, while one at $\sqrt{2}^\circ$ does not.

The proposed answer, up to constant factors, is

$$U(n)=\Theta(n\log n).$$

This is a restricted version of the planar unit-distance problem. The angle restriction is essential to the argument.

## Where to start

- **Unit distances, pages 2–3.** The directions are roots of unity. A theorem of the [Erdős Problems project, claim L21](https://erdosproblems.ai/wiki/theory/integer_sequences/L21_roots_of_unity_proportional_dissociation) supplies a large set of directions whose subset sums are distinct. After rotating this set and choosing a sign for each direction, the endpoint of a walk with no repeated directions determines which steps it took. Only their order remains unknown. The lower bound is the Erdős–Purdy construction described in [Schwartz, Solymosi and de Zeeuw (2012)](https://doi.org/10.1112/S0025579311001847).
- **Rational lengths, pages 3–4.** Suppose at most $K$ points lie on any line. For $k=\lceil\log n/\log K\rceil$, the proposed bounds on the maximum count are $cnKk$ and $CnKk\log\log(10k)$ for absolute positive constants $c,C$. They match up to constants if $K=\lfloor n^a\rfloor$ for fixed $0<a\leq1$.
- **Short rational relations, pages 4–8.** How large a fraction of the $N$th roots can one keep while making every subset of at most $t$ elements linearly independent over the rationals? Theorem 3 gives order $1/\log\log t$ in the worst case over $N$. The proof of this result does not use L21.

## Questions for reviewers

1. In Lemma 6, does the bound on conditional entropy account for all partially occupied coordinate lines?
2. In Lemma 7, can a circuit projection require more information than the recorded merge data and the final anchor?
3. In Lemma 8, does fixing a single basis for the whole family give the claimed count of minimal supports?
4. Is there earlier work giving any of these estimates, perhaps under different terminology?

Please identify the theorem or page, explain the objection and include a reference or a small example when possible. A related open question is whether the extra factor in the rational-length upper bound can be removed for all $K$.

## Origin and verification

Blake Anderson initiated the project and requested checks of the arguments. OpenAI ChatGPT and Codex selected the specific problem, searched for related work, proposed the statements and proofs, and prepared this draft. Other model runs looked for errors. The methodology on page 2 gives details. The Lean verification reported by the Erdős Problems project applies only to its own theorem.

## Build

Run `tectonic distances.tex` from the repository root. The included PDF was compiled with Tectonic 0.17.0. The bibliography is embedded in the source.
