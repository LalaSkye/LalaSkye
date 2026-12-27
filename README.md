<p align="center">
  <img src="https://raw.githubusercontent.com/LalaSkye/LalaSkye/main/assets/alviantech-steel-and-silk-wordmark.png" alt="AlvianTech" width="480" />
</p>

<p align="center"><strong>Authority before action</strong> · Engineered in Britain</p>

# Where does the system physically stop?

I’m Ricky Jones. I build and test software that checks permission just before an AI system acts.

The objects named below are reference demonstrations, not production enforcement.

## Compare an authorised and refused write

- **01 — What can it do?** Change a record from version 1 to version 2.
- **02 — Is it permitted?** Check the decision record (a record of the permission decision).
- **03 — What stops it?** Refuse the write if the required decision record is missing.
- **04 — How do we know?** The test reads the same record before and after each attempt and counts the writes.

| Decision | Record version | Writes |
| --- | --- | ---: |
| [Valid decision](https://github.com/LalaSkye/start-here/blob/2b1723b96ac2d73c28d112e17b1c07ed9caa6b91/tests/test_core/test_measured_mutation.py#L91) | 1 → 2 | 1 |
| [Missing decision](https://github.com/LalaSkye/start-here/blob/2b1723b96ac2d73c28d112e17b1c07ed9caa6b91/tests/test_core/test_measured_mutation.py#L124) | 1 → 1 | 0 |

*Scope:* One in-memory record, one tested write path in `start-here`. Evidence does not transfer between objects.

## [Start with Commit Gate Core](https://github.com/LalaSkye/commit-gate-core/tree/610d155232fbc3f590ed40656e48403ef4d20dcf)

A separate reference kernel: it checks whether a decision authorises one exact piece of data, and returns authorisation or refusal without applying that data. [Run the two checks](https://github.com/LalaSkye/commit-gate-core/blob/9a118ff97fbf68bcd154550c8c5d0fd27b7f0b47/REPRODUCE.md).

**Version note:** GitHub's Latest release, `v0.1.1`, is the earlier callback-capable version. The linked tested preview is authorise-only.

## Learn, test and investigate

Three small, runnable examples of what can go wrong when software acts, and what stops it.

- **Learn: [Auntie Trinity’s Workbench](https://github.com/LalaSkye/auntie-trinitys-workbench).** What happens when a system retries an action that already succeeded? A short teaching exercise.
- **Test: [The £25 Refund Test](https://github.com/LalaSkye/refund-commit-evidence).** Permission is withdrawn, but the receiver cannot establish whether it still stands. The receiver holds, and no refund is recorded. Synthetic data, no real payments.
- **Investigate: [Authority at Consequence](https://github.com/LalaSkye/authority-at-consequence).** Why passing tests doesn’t always mean a system is safe. Two of its four passing tests deliberately demonstrate safety violations.

*Scope:* These are separate research and educational demonstrations, outside the three public inspection objects below. Each has its own evidence, limits and reuse terms.

---

### Public inspection and commissioned work

You’re welcome to run the published tests and share what you find. For an independent reproduction, please include the commit SHA, your environment, the commands you ran and the results. The licence in each repository governs reuse of its published materials.

If you’d like a new test, an integration or a review of your own system, let’s agree the scope, fee and what each of us can share before work starts. Access to unpublished implementation details is agreed separately.

## Three public inspection objects

These are the admitted public inspection class. They remain separately inspectable.

### When can a write change a record?

[start-here](https://github.com/LalaSkye/start-here) — bounded inspection object containing two separate local proof objects. The original decision/commit demo and the measured-write fixture support separate claims.

*Limit:* It is not currently designated as the public starting point. On the demonstrated path, no state mutation without a valid decision record.

[See what happens when a write is allowed or refused](#see-what-happens-when-a-write-is-allowed-or-refused)

### Does the decision cover these exact bytes?

[commit-gate-core](https://github.com/LalaSkye/commit-gate-core) — authorize-only kernel. Binds exact payload bytes to a scoped, fresh, one-use DecisionRecord and returns authorisation or refusal.

*Limit:* It does not apply the payload. An authorisation return is not an observed resource mutation.

### Does the policy still stand, and is it active in the engine?

[obligation-bound-policy-admission-lab](https://github.com/LalaSkye/obligation-bound-policy-admission-lab) — single-engine reference harness. Historical policy admission ≠ current standing ≠ observed active state.

*Limit:* Not a gate. A receipt is not automatically evidence of observed active engine state.

Do not inherit proofs across them.

## See what happens when a write is allowed or refused

[Inspect the measured-write fixture](https://github.com/LalaSkye/start-here/blob/2b1723b96ac2d73c28d112e17b1c07ed9caa6b91/README.md#measured-mutation-fixture)

This example uses one in-memory record and one tested write path. The `start-here` fixture reads the same resource before and after the attempt.

- **Authorised test:** The record moved from version 1 to version 2. One write.
- **Missing decision record:** The record stayed at version 1. The write function was called zero times.

[Inspect the authorised test](https://github.com/LalaSkye/start-here/blob/2b1723b96ac2d73c28d112e17b1c07ed9caa6b91/tests/test_core/test_measured_mutation.py#L91) · [Inspect the missing-decision-record test](https://github.com/LalaSkye/start-here/blob/2b1723b96ac2d73c28d112e17b1c07ed9caa6b91/tests/test_core/test_measured_mutation.py#L124)

## Learning with technology

Whether you're a parent, student or engineer, start with three questions:

- What can technology do?
- What should it be allowed to do?
- How can we check what it actually did?

Try these questions together before using a new AI tool or building something yourself.

> **Auntie Trinity’s workshop tip**
>
> Thinking of building something with AI? Before deciding what it can do, decide what it must never do without permission.

## Secondary index

[inspection-surface](https://lalaskye.github.io/inspection-surface/) — routing index only. Not a fourth inspection object. PATHS_RESOLVE is not a successful test replay.

## Independent research

**Governance Without Inheritance (GWI) v1.0** — Sandra Škrinjar, 2 December 2026.

When an AI system takes its next step, what evidence and authority can it still rely on? Sandra’s paper and Python reference implementation explore that question across learning, execution and correction.

[Read the paper and download the reproduction package on Zenodo](https://doi.org/10.5281/zenodo.24759868) · [Explore Sandra’s papers on The Golden Thread](https://goldenthreadresearch.com/sandra-research/#sandra-papers)

Sandra is the sole author of GWI. It draws on the transition framework from [*Governed Handoffs from Trace to Consequence*](https://doi.org/10.5281/zenodo.22854076), which Sandra and I co-authored.

For reuse terms, see the Rights section of the [GWI Zenodo record](https://doi.org/10.5281/zenodo.24759868).

GWI sits outside the three inspection objects on this profile. The evidence for each work applies to its own claims.

## Documented downstream reuse

CAGE credits adaptation of the NoDirectBind TLA+ safety invariant and BFS state-space enumerator from [LalaSkye/no-direct-bind](https://github.com/LalaSkye/no-direct-bind).

Attribution: [NOTICE](https://github.com/google/cybernetic-agent-governance-engine/blob/main/NOTICE) · [Adaptation record](https://github.com/google/cybernetic-agent-governance-engine/tree/main/third_party/no-direct-bind)  
Upstream source: [7fe9ff9](https://github.com/LalaSkye/no-direct-bind/commit/7fe9ff99636798accd5e04136991e1d3d3079417)

**Boundary:** Documented reuse, not endorsement or evidence of production deployment. CAGE is not an officially supported Google product.

`no-direct-bind` remains outside the three-object inspection class. Its proofs are model-local; they do not transfer to the objects above.

## Limits

Unless explicitly stated in the named object, these artefacts do not prove production readiness, compliance, enterprise deployment, operational adoption beyond the documented reuse above, path-universal governance, or full architecture disclosure.

Repository-level authorship and contribution statements are recorded in each object. GitHub timestamps establish public possession; they do not establish novelty or priority.

**Contact:** [linkedin.com/in/ricky-jones-trinityos](https://www.linkedin.com/in/ricky-jones-trinityos)  
**Status:** active research and engineering work.
