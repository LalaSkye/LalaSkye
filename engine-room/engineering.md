[The Engine Room](../README.md) / Engineering record

# What changed when the system acted?

The three public inspection projects ask different questions. A decision may authorise a write. Only an observation of the resource can tell us what changed.

## 1. Measured writes

The [measured write experiment](https://github.com/LalaSkye/start-here/blob/2b1723b96ac2d73c28d112e17b1c07ed9caa6b91/README.md#measured-mutation-fixture) reads the same in-memory record before and after each attempt. Each test begins with a fresh record at version 1.

**[Authorised decision](https://github.com/LalaSkye/start-here/blob/2b1723b96ac2d73c28d112e17b1c07ed9caa6b91/tests/test_core/test_measured_mutation.py#L91-L121)**  
The record moved to version 2. The write ran once.

**[Missing decision record](https://github.com/LalaSkye/start-here/blob/2b1723b96ac2d73c28d112e17b1c07ed9caa6b91/tests/test_core/test_measured_mutation.py#L124-L145)**  
The system refused the request. The record stayed at version 1. The write ran zero times.

This comparison covers one tested path. The original decision demonstration in the same repository is a separate experiment.

## 2. Commit Gate Core

The [tested kernel](https://github.com/LalaSkye/commit-gate-core/tree/610d155232fbc3f590ed40656e48403ef4d20dcf) checks whether the decision authorises these exact bytes. It returns authorisation or a reason for refusal. It does not apply the data.

[Reproduce the two checks](https://github.com/LalaSkye/commit-gate-core/blob/9a118ff97fbf68bcd154550c8c5d0fd27b7f0b47/REPRODUCE.md)

The guide identifies the tested commit separately from its own revision. The earlier release `v0.1.1` can invoke a callback. Its behaviour differs from the version examined here.

## 3. Policy admission

[Case 24](case-24.md) separates earlier approval, current permission and the policy active in the engine.

Ricky Jones wrote the Admission Lab implementation and tests. Sandra Škrinjar provided methodological review and corrections. The [original v0.6 record](https://github.com/LalaSkye/obligation-bound-policy-admission-lab/blob/0ac95d3439cf4ef79d2dc6873680c4be93cd0850/README.md#provenance) preserves the authorship boundary.

In [Issue 1](https://github.com/LalaSkye/obligation-bound-policy-admission-lab/issues/1), danofairanks questioned whether five fixtures supplied the very outcomes they were meant to test. The cases were 18, 19, 20, 33 and 54. Case 24 was outside that list.

[Successor requirements](https://github.com/LalaSkye/obligation-bound-policy-admission-lab/issues/2) · [Proposed correction in PR 3](https://github.com/LalaSkye/obligation-bound-policy-admission-lab/pull/3)

The draft successor remains separate from v0.6. A passing suite alone cannot settle how each result was produced.

## Further experiments

[Authority at Consequence](https://github.com/LalaSkye/authority-at-consequence) shows why four passing assertions can include two demonstrations of a safety violation. It is a synthetic research exercise, outside the three inspection projects.

The [historical inspection index](https://lalaskye.github.io/inspection-surface/) records routes as of 30 August 2026. Finding a revision there does not establish that anyone has reproduced its results.

[Research and attribution](research.md) · [Return to the Engine Room](../README.md)
