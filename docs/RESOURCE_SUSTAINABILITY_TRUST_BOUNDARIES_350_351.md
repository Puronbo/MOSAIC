# Resource Sustainability, Trust Boundaries, and Minimal Authority (Theorems 350–351)

## Status and scope

This is a formal-design note for the USRT/MOSAIC research sequence. The security principles are established architectural ideas; the theorem statements are conditional mathematical claims about explicitly modeled systems. They do not prove that a particular deployment is secure.

## 350. Resource-Sustainability, Adversarial-Resilience, and Trust-Boundary Theorem

### 350.1 Scoped trust

Trust is not an absolute property of an identity. Define a scoped trust predicate

\[
T(p,r,a,c,t)
\]

for principal \(p\), resource \(r\), action \(a\), context \(c\), and time \(t\). A principal may be trusted to read a resource without being trusted to modify it. Trust is an evidence-backed, revocable operational policy.

Keep these properties distinct:

- authentication: evidence for an asserted identity or credential;
- authorization: permission for a specific action;
- integrity: protection against undetected alteration;
- confidentiality: limits on disclosure;
- availability: ability to provide a service;
- correctness: conformity to a specification;
- safety: avoidance of specified unacceptable states.

None automatically implies all the others.

### 350.2 Authentication is not authorization

A permit decision should require more than identity verification:

\[
\operatorname{Permit}(p,a,r,c,t)=
\operatorname{Authenticated}(p,t)
\land \operatorname{PolicyAllows}(p,a,r,c,t)
\land \operatorname{ContextValid}(c,t)
\land \operatorname{CredentialCurrent}(p,t).
\]

This is a policy schema, not a complete implementation. A production policy must define how each predicate is established and what happens when it cannot be evaluated.

Least privilege restricts the actions available to each principal. Short-lived credentials, resource-scoped tokens, separation of duties, rate limits, and independent approvals can reduce exposure. They do not eliminate vulnerabilities in permitted operations or indirect effects.

### 350.3 Trust is not generally transitive

Let \(T(A,B,c_1)\) mean that \(A\) accepts \(B\) for capability/context \(c_1\). In general,

\[
T(A,B,c_1)\land T(B,C,c_2)
\not\Rightarrow T(A,C,c_3).
\]

Delegation requires an explicit rule binding the delegator, delegate, capability, resource, purpose, constraints, audience, and validity interval. A signed chain establishes only what the relevant key and delegation assumptions support; it does not grant unrestricted authority.

### 350.4 Revocation limits future authority; it does not undo past effects

If credential \(k\) is effectively revoked at \(t_r\), correctly enforcing receivers reject later operations that depend on \(k\). This guarantee is conditional on revocation propagation, receiver enforcement, and connectivity assumptions.

Previously committed operations remain historical effects. They may require reconciliation, rollback where genuinely possible, or compensation. Compensation is not necessarily an inverse.

Cached revocation data has a staleness window. Fail-open versus fail-closed behavior must be selected according to action risk. A disconnected component may continue only within an explicitly pre-authorized local autonomy envelope.

### 350.5 Containment and degraded safe actions

Let \(c\) be a compromised component. Define

\[
\mathcal U_{\mathrm{safe}}^{(-c)}
=
\mathcal U_{\mathrm{safe}}
\cap
\mathcal U_{\mathrm{available}}^{(-c)}.
\]

If this set is nonempty, the model contains at least one action both safe and available after removing \(c\). If it is empty, the model cannot certify safe continuation under the stated constraints.

This is not a guarantee that isolation itself is safe: a critical emergency path may depend on the isolated component. Precomputed degraded modes and genuinely independent fallbacks are required. A backup that shares the same compromised dependency is not independent redundancy.

### 350.6 Agreement is not truth

Consensus can establish agreement under a protocol's fault, timing, and authentication assumptions. It does not establish the factual truth of the agreed statement. The familiar \(N>3f\) resilience condition applies to a classical synchronous Byzantine agreement model with authenticated identities; other models have different bounds.

Quorum intersection alone is not a complete consensus proof. If an intersection can consist entirely of faulty participants, it does not provide the required honest intersection.

### 350.7 Conditional theorem

**Theorem 350 (bounded-authority containment).** Suppose (i) every protected operation is mediated by a reference monitor, (ii) the monitor enforces a specified least-privilege policy, (iii) credentials and revocations are checked according to the declared freshness model, and (iv) the compromise model includes all relevant propagation paths. Then a compromised principal's direct permitted actions are bounded by its enforced permission set, and containment prevents propagation along every propagation edge that the monitor successfully disables.

**Proof sketch.** The authorization mediator rejects operations outside the principal's permission set. Removing modeled propagation edges prevents reachability along those edges. The conclusion is limited to the stated enforcement and graph assumptions; it does not exclude privilege-escalation defects, confused-deputy paths, common-cause compromise, or omitted edges.

## 351. Resource-Sustainability, Trust-Dependency, and Minimal-Authority Theorem

### 351.1 Authority dependency graph

Let

\[
G_T=(V,E_T)
\]

be a directed graph whose vertices are principals, services, keys, policies, and trust anchors. An edge \(u\to v\) means that \(v\)'s authority or verification depends on \(u\).

Label each edge with a scope:

\[
\sigma(e)=(\text{capability},\text{resource},\text{purpose},
\text{audience},\text{validity},\text{constraints}).
\]

An unlabelled edge must not be interpreted as unrestricted delegation.

### 351.2 Minimal authority is relative to a task

For a task \(\tau\), let \(\mathcal A(\tau)\) be the set of action sequences sufficient to complete it. A permission set \(P\) is task-sufficient when at least one sequence in \(\mathcal A(\tau)\) is executable under \(P\).

A minimal permission set is inclusion-minimal among task-sufficient permission sets:

\[
P\text{ minimal}
\iff
P\text{ is sufficient and }
\forall P'\subsetneq P,\ P'\text{ is insufficient}.
\]

Minimality need not be unique. It is relative to the task, policy model, and available action sequences. A minimal permission set for one task may be unsafe or insufficient for another.

### 351.3 Trust-dependency closure

For a finite directed dependency graph, the transitive dependency closure of a node is the set of vertices reachable from it. This closure identifies which components must be considered when auditing that node's authority chain.

It does not prove that every dependency is trustworthy. It makes the dependency obligations visible.

### 351.4 Trust concentration

A root or shared authority can become a common failure point. Graph centrality is a diagnostic, not a security certificate. Criticality should be assessed by counterfactual removal: what tasks, permissions, verification paths, and safe actions disappear if this node is unavailable or compromised?

Independent trust anchors should have independent failure modes. Two keys controlled by the same compromised process are not independent roots.

### 351.5 Minimal-authority theorem

**Theorem 351 (task-relative minimal authority).** For a finite task/action model, if at least one permission set is sufficient for task \(\tau\), then at least one inclusion-minimal sufficient permission set exists.

**Proof.** The finite set of candidate permissions has finitely many subsets. Among the nonempty collection of sufficient subsets, choose one of minimum cardinality. No proper subset can be sufficient, so it is inclusion-minimal.

This establishes existence, not uniqueness, global optimality, or security of the policy implementation.

### 351.6 Practical verification obligations

A trust policy should record:

1. the principal and credential identity;
2. the resource and action scope;
3. the delegating authority and complete delegation chain;
4. issuance, expiry, audience, and revocation status;
5. the policy version and evaluation context;
6. the receiver-side enforcement result;
7. the audit record and reconciliation status.

A valid signature authenticates a signed byte sequence relative to key assumptions. It does not by itself prove that the signer had authority, that the signed statement is true, or that the operation is safe.

## 352. USRT state extension

Extend the prior trust state with task-relative authority and explicit delegation:

\[
Z_n^{(39)}=
\left(
Z_n^{(38)},
G_n^{\mathrm{authority}},
G_n^{\mathrm{delegation}},
\Sigma_n^{\mathrm{scope}},
\mathcal A_n^{\mathrm{task}},
P_n^{\mathrm{minimal}},
D_n^{\mathrm{trust\ closure}},
C_n^{\mathrm{concentration}},
Q_n^{\mathrm{separation\ of\ duties}},
Q_n^{\mathrm{independent\ anchors}},
V_n^{\mathrm{authority}}
\right).
\]

The state exposes authority dependencies, scope, minimal permissions, concentration, separation of duties, and authority viability.

## 353. MOSAIC / Eigenprime implications

For a numerical or formal research pipeline, distinguish permission to submit data, permission to execute a solver, permission to alter the operator, permission to approve a result, and permission to publish a theorem claim.

A proof checker should not inherit authority from the process that generated the candidate proof. A signed numerical result should not be treated as a mathematical proof. The provenance record should identify the operator, data, transformation, solver, precision, error bound, toolchain, proof dependencies, and independent reproduction status.

## Formalization targets

- TrustScope
- DelegationEdge
- AuthorityGraph
- TaskActionModel
- SufficientPermissionSet
- MinimalPermissionSet
- DependencyClosure
- CompromisePropagation
- RevocationFreshness
- ReceiverEnforcedEpoch
- DegradedSafeActionSet
- TrustViability

These are specifications for later Lean work. No claim is made here that a corresponding Lean implementation has been compiled or kernel-checked.
