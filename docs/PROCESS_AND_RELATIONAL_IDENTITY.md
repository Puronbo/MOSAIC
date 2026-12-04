# ACS-346–347: Process, Persistence, and Relational Identity

## Status and scope

This note records a proposed mathematical framework. Its definitions and elementary consequences are mathematical; its interpretation as a foundational description of physical cosmology is speculative and is not established by this note.

The guiding question is whether a system's identity can persist through component change because some selected relationships or transformation laws are preserved.

## 1. Process and persistent organization (ACS-346)

Let a state space be \(X\), and let a trajectory be a map

\[
u:I\to X.
\]

A process is specified by more than a list of states: it includes an admissible transition relation or evolution operator. In discrete time, write

\[
u_{n+1}=F_n(u_n).
\]

A recognizable structure can persist even when its components change. To express this, choose an organization map

\[
\Omega:X\to Y.
\]

A trajectory exhibits approximate organizational persistence on an interval \(J\subseteq I\) when

\[
d_Y(\Omega(u(t)),\omega_*)\leq\varepsilon
\qquad(t\in J)
\]

for some reference organization \(\omega_*\) and tolerance \(\varepsilon\geq0\).

This definition separates persistence of components from persistence of organization. It does not claim that every changing system has a persistent identity; persistence depends on the chosen map \(\Omega\), comparison space, and tolerance.

## 2. Relational identity (ACS-347)

Represent a system as

\[
U=(X,R,\mathcal T),
\]

where:
- \(X\) is a set of components;
- \(R\) is a specified family of relations on those components;
- \(\mathcal T\) is the allowed transition structure.

Two systems \(U_A\) and \(U_B\) are relationally equivalent relative to a chosen relation signature when there is a bijection

\[
\phi:X_A\to X_B
\]

that preserves and reflects every relation in that signature. For a binary relation \(R\), this means

\[
R_A(x,y)\iff R_B(\phi(x),\phi(y)).
\]

For weighted or directed relations, the preservation condition must explicitly include weights or orientation. Omitting those features yields a weaker equivalence.

### Example: path networks

Let \(X_A=\{A,B,C\}\) with edges \(A-B\) and \(B-C\). Let \(X_B=\{X,Y,Z\}\) with edges \(X-Y\) and \(Y-Z\).

The map

\[
\phi(A)=X,\quad\phi(B)=Y,\quad\phi(C)=Z
\]

is a graph isomorphism. The component labels differ, but the path structure is preserved.

This establishes structural equivalence, not numerical identity of the components.

## 3. Transformation-preserving identity

For discrete dynamical systems \((X,F)\) and \((Y,G)\), a bijection \(\phi:X\to Y\) is a conjugacy when

\[
\phi\circ F=G\circ\phi.
\]

The diagram commutes: transforming first and then mapping gives the same result as mapping first and then transforming.

Conjugacy is stronger than matching one static configuration. It preserves the entire deterministic evolution under the chosen state representation.

If only an observation map \(P:X\to Z\) is preserved, then

\[
P(u)=P(v)
\]

means the states are observationally indistinguishable under \(P\), not necessarily physically identical. Hidden variables may still distinguish them or affect future observations.

## 4. Invariants and covariants

A state invariant is a function \(I\) satisfying

\[
I(F(u))=I(u).
\]

A relational invariant may instead express a correspondence between states or transformations. For example, a quantity \(J(u,F(u))\) can remain constant along a trajectory even though neither argument is individually fixed.

More generally, a transformation law can be preserved up to a change of representation:

\[
G(\phi(u))=\phi(F(u)).
\]

This is covariance under the map \(\phi\), and is the conjugacy condition above.

Do not call every recurring pattern an invariant. Exact invariance, approximate invariance, symmetry, and statistical regularity are distinct claims.

## 5. A minimal formal proposition

**Proposition (isomorphic relational structures have the same graph invariants).**
If finite simple graphs \(G_A\) and \(G_B\) are isomorphic, then they have the same number of vertices, the same number of edges, and the same degree multiset.

**Reason.** A graph isomorphism is a bijection on vertices that preserves adjacency in both directions. It therefore bijects vertex sets and edge sets. For each vertex, it bijects its neighbors, preserving degree. Hence the degree multiset is preserved.

This proposition is elementary and does not imply that all graph properties or all physical properties are preserved by an arbitrary representation change; only properties determined by the specified graph structure are guaranteed.

## 6. What this contributes to the process-first proposal

The proposed explanatory order is:

\[
\text{transition structure}
\longrightarrow
\text{persistent relational organization}
\longrightarrow
\text{identified configuration}.
\]

This is a modeling choice, not a proof that physical existence is literally a process or that spacetime emerges from these definitions.

For a cosmological application, one would still need:
1. a specified physical state space and relation signature;
2. dynamics compatible with the relevant physical laws;
3. a precise map from the abstract structure to observables;
4. evidence that the proposed invariants or equivalences are measurable and empirically adequate.

## 7. Connection to the broader ACS sequence

ACS-339 distinguished observable configurations from hidden state.
ACS-340 treated geometry as potentially emergent from relationships.
ACS-341–344 explored evolving scale, reference structure, and critical transitions.
ACS-345 treated transitional configurations as potentially structured.
ACS-346 proposed that persistent structures may arise from ongoing processes.
ACS-347 now specifies one possible meaning of identity through relational preservation.

The key caution is that an abstract state-space dimension, a graph invariant, and a physical spacetime dimension are not interchangeable.

## 8. Proposed principle

**Relational Continuity Principle.** The identity of a transforming system may be tracked through a specified class of relations or through a structure-preserving correspondence between successive states, even when component labels or component values change.

\[
X_A\neq X_B
\quad\text{while}\quad
(X_A,R_A)\cong(X_B,R_B).
\]

The equivalence is always relative to the chosen relational signature. A stronger claim requires a stronger preservation theorem.
