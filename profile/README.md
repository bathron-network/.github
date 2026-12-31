# BATHRON

BATHRON is being built for programmable settlement rooted in Bitcoin.
Its consensus engine, N, uses one producer per slot, without a committee or
quorum. It has no native finality.

**N v0.7 — Architecture Frozen Candidate. Not mainnet-qualified. Not production-ready.**

The project is in active development. The N node is developed privately and will be published when the public testnet opens. A private test network is being prepared. No public network runs today and no N binary has been released.

Start with [n-spec](https://github.com/bathron-network/n-spec) and
[project status and evidence](https://github.com/bathron-network/n-spec/blob/main/STATUS.md).
The status page is the canonical record of project progress, network
availability, published results and remaining qualification work.

The current application draft defines M0 as the only settlement asset.
Settlement Providers (SPs) and Liquidity Providers (LPs) are roles outside
consensus; neither requires a registered identity. APP-SPEC remains a draft.

## Public repositories

| Repository | Purpose |
|---|---|
| [n-spec](https://github.com/bathron-network/n-spec) | N v0.7 normative consensus specification, application draft, formal models, analyses, qualification requirements and project status |
| [bathron-network.github.io](https://github.com/bathron-network/bathron-network.github.io) | Website and explanatory documentation; these explain the specification |
| [.github](https://github.com/bathron-network/.github) | Organization profile and organization-level repository files |
| [bathron-core](https://github.com/bathron-network/bathron-core) | Historical DMM node, RPC client and build files; not maintained; does not implement N |
| [bathron-explorer](https://github.com/bathron-network/bathron-explorer) | Historical DMM explorer; not maintained and no longer in service |

## Evidence and limits

The [status page](https://github.com/bathron-network/n-spec/blob/main/STATUS.md)
maps claims to public evidence, states their limits and explains replay.
The [falsification history](https://github.com/bathron-network/n-spec/blob/main/docs/ATTACKS.md)
records counterexamples and failed claims.

Analyses and reviews use AI models from two families, OpenAI Codex and
Anthropic Claude. They do not constitute an external audit.
The [historical project statement](https://github.com/bathron-network/bathron-network.github.io/blob/7bf14d2fa29adaebb5af0e88b0aff8aacae1fcce/docs/src/how-this-project-is-built.md)
reports that no external audit had been completed.
Current audit status and qualification requirements are recorded in
[STATUS.md](https://github.com/bathron-network/n-spec/blob/main/STATUS.md#qualification-limits-and-review).

[Website](https://bathron.org) ·
[Overview](https://bathron.org/docs/overview.html) ·
[Network availability](https://github.com/bathron-network/n-spec/blob/main/STATUS.md#network-availability-and-commitments) ·
[Known limitations](https://bathron.org/docs/limitations.html)

## Security

For N and current project security reports, follow the
[n-spec security policy](https://github.com/bathron-network/n-spec/blob/main/SECURITY.md).
Use private vulnerability reporting there if available, or email
[security@bathron.org](mailto:security@bathron.org).
Do not disclose exploitable details in public issues.

The historical DMM Core is unsupported and does not accept reports concerning
the former DMM consensus.
