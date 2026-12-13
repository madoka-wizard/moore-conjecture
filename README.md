# A counterexample to Moore's conjecture

Moore's conjecture predicts that every simply connected, rationally
elliptic finite CW complex has a finite homotopy exponent at each prime.
The [draft paper](paper/moore-conjecture.pdf) proposes a counterexample
at the prime $3$.

The example is the smash product of a Moore space and the quaternionic
projective plane.

$$
X = P^4(3^{12}) \wedge \mathbb{H}\mathrm{P}^2.
$$

Here $P^m(q) = S^{m-1} \cup_q e^m$. The complex $X$ is rationally
contractible, and each of its homotopy groups is a finite $3$-group.
The main theorem states that for every $a \ge 1$, there are arbitrarily
large $j$ for which $\pi_j(X)$ contains an element of order $3^a$.
Thus $\exp_3(X) = \infty$.

The paper is by Vasily Ionin, Artem Kuzminskiy, Roman Mikhailov and
Artem Semidetnov.

A Lean 4 formalization is in preparation.

## Paper

| Document | PDF | Source |
| --- | --- | --- |
| A counterexample to Moore's conjecture | [Draft](paper/moore-conjecture.pdf) | [TeX](paper/moore-conjecture.tex) |

The [proof map](docs/Proof.md) traces the argument from the transfer
bounds back to the homotopy groups of $X$ via the Goodwillie tower.
The [development notes](docs/Development.md) explain how to rebuild the PDF.
