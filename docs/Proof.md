# Proof map

The [draft](../paper/moore-conjecture.pdf) fixes the four-cell complex

$$
X = P^4(3^{12}) \wedge \mathbb{H}\mathrm{P}^2.
$$

Each homotopy group of $X$ is a finite $3$-group. The question is whether
a single power of $3$ kills all of them. Section 1 reduces this question
to three propositions. The parameter $d$ varies throughout the argument
while $X$ stays fixed.

## Detection

For each positive integer $d$, Section 1 defines a torsion-free module
$P$ and a transfer image $\Lambda \subseteq P$. Section 2 constructs
an invariant class $\gamma$ in $P$ using the multilinear Lie
representation. A functional extracts a coefficient of $\gamma$ that
is a unit at the prime $3$.

Section 3 uses this coefficient to bound the power of $3$ needed to
reach the transfer image. The test starts with a denominator of
$3^{28d-2}$. Passing to ordinary chains costs at most $3d$ powers of
$3$, and extending the test costs at most $24d+2$ more. This gives
Proposition 1.1.

$$
3^t\gamma \in \Lambda \quad\Longrightarrow\quad t \ge d-4.
$$

## Annihilators

Section 1 also defines two groups $G_0$ and $G_1$ in the homogeneous
layers of the Goodwillie tower. Section 4 uses a common annihilator
of these groups to put a multiple of $\gamma$ in the transfer image.

The first boundary map gives a transfer from the full symmetric group.
The second lets the authors restrict to the elementary abelian subgroup
and the finite skeleton used to define $\Lambda$. Each boundary map
contributes a factor of $q = 3^{12}$. Together they give Proposition 1.2.

$$
3^uG_0 = 3^uG_1 = 0
\quad\Longrightarrow\quad
3^{2u}\gamma \in q^2\Lambda.
$$

## Realization

Proposition 1.3 embeds each $G_i$ into a homotopy group of $X$.
The two groups may occur in different degrees.

- **Section 5** chooses arbitrarily large suspensions for which the
  lower layers have no Adams classes in the relevant stem up to a
  prescribed filtration.
- **Section 6** uses this vanishing to show that the incoming boundary
  in the Goodwillie tower is zero. Each $G_i$ then injects into a
  homotopy group of a suitable space $Y_b$.
- **Section 7** realizes the required shifts by spaces whose loop
  spaces are retracts of $\Omega X$ at the prime $3$. This gives the
  injections into the homotopy groups of the original complex.

## The contradiction

Suppose $3^u$ kills every homotopy group of $X$. We may take $u \ge 12$.
Realization and Proposition 1.2 give $3^{2u}\gamma \in q^2\Lambda$.
Cancelling $q^2$ in $P$ and applying Proposition 1.1 gives

$$
2(u-12) \ge d-4.
$$

Taking $d = 2(u-12)+5$ contradicts this inequality. Since each group
is finite, orders must be unbounded above every fixed degree. Taking
multiples then gives elements of each order $3^a$ for $a \ge 1$ in
arbitrarily high degrees.
