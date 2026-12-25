# Trust Infrastructure for Probabilistic Agents

**For probabilistic agents, trust does not come from predicting behavior. It comes from
architectures that bound loss even when prediction fails.**

Essay, draft for discussion, March 2026 (13 pages):
[trust infrastructure essay.pdf](trust%20infrastructure%20essay.pdf)

## Argument in brief

1. **The problem.** AI agents now hold wallets, sign transactions and pay for services. Most
   agent trust work borrows the human model: watch past behavior, build a reputation, extend
   credit.
2. **Why prediction and punishment both fail.** An LLM agent is stochastic and its model can
   change under it, so past behavior does not predict future behavior. It has no persistent,
   accountable identity, so punishment does not deter it.
3. **Three frameworks, each insufficient alone.** Credit treats default as a choice. Insurance
   needs a stable risk class. Safety certification is the closest fit, but it assumes the
   containment is perfect.
4. **The cage is also probabilistic.** An agent can persuade its operator, find composition
   gaps or hit an unguarded endpoint. There is no hard bound, only layers of less likely failure.
5. **Agent-independent vs. agent-influenceable containment.** The useful line is whether the
   agent can degrade a layer. Formally verified smart contracts, TEEs, HSMs and scoped MPC
   approvals are agent-independent; human oversight and mutable configuration are not.
6. **What "safety" means here.** Bounded variance with known worst-case outcomes.
7. **The legal gap.** Payment law assumes a human judged each authorization. The revised EU
   Product Liability Directive (2024/2853) puts the burden on the deployer.
8. **The risk function.** `R(t) = P_a(t) × P_joint_failure(t, correlation, agent_influence) × L(t)`,
   with the design constraint
   `L_max × P(all agent-independent layers fail) ≤ available exogenous reserves`.
9. **The trust stack.** Containment is load-bearing, economic reserves absorb the residual, and
   reputation is a marginal signal about the operator, not the agent.
10. **What remains unsolved.** Joint failure estimation, systemic risk across agents that share
    a model, the containment-utility tradeoff, cross-domain portability, recursive
    agent-on-agent containment and liability assignment.
11. **Conclusion.** The right question is not "is this agent trustworthy?" but "does the
    surrounding system make the agent economically safe enough to use?"

An appendix sketches a machine-readable, on-chain containment certificate: per-constraint
limits with their enforcement and whether each is agent-independent, a reserve, and operator
attestations.
