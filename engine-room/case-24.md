[The Engine Room](../README.md) / Admission Lab · Historical edition v0.6

# What happens when permission expires?

Imagine an approval granted on Monday. By Friday the decision has been made, but the system has yet to act. The deadline for checking the evidence passes in the meantime.

**Proceed, pause or refuse?** Choose your answer before opening the record.

The days illustrate the question. The experiment uses a simulated clock. The lab activates a policy, issues a decision and sets the time of use to **one microsecond after** the deadline. It then asks the engine to carry out the decision.

<details>
<summary><strong>Reveal the recorded answer</strong></summary>

### Pause

The engine returned **HOLD**. Its reason was `STANDING_EXPIRED`. The check asks whether the decision still has the evidence it needs at the moment of use.

The recorded engine mode was **ACTIVE**. The operation was **NOT_ATTEMPTED**, the commit flag was false and the reported consequence count was **zero**. An active policy and permission to act now are different questions.

[Read the original result for Case 24](https://github.com/LalaSkye/obligation-bound-policy-admission-lab/blob/0ac95d3439cf4ef79d2dc6873680c4be93cd0850/artifacts/test-run-v0.6.json#L349-L363)

</details>

## What the record can tell us

This was a local experiment with one engine, one writer and room for one active policy. The result describes the engine’s return values. The experiment did not independently measure an external resource or establish the legitimacy of the original approval.

## Inspect the evidence

[See how the clock was set](https://github.com/LalaSkye/obligation-bound-policy-admission-lab/blob/0ac95d3439cf4ef79d2dc6873680c4be93cd0850/src/obpa_lab/scenarios.py#L158-L162)

[Read the deadline check](https://github.com/LalaSkye/obligation-bound-policy-admission-lab/blob/0ac95d3439cf4ef79d2dc6873680c4be93cd0850/src/obpa_lab/harness.py#L858-L866)

[Compare the expected answer in the register](https://github.com/LalaSkye/obligation-bound-policy-admission-lab/blob/0ac95d3439cf4ef79d2dc6873680c4be93cd0850/spec/attack-register.json#L29)

## Reproduce Case 24

Use [the historical source tree](https://github.com/LalaSkye/obligation-bound-policy-admission-lab/tree/0ac95d3439cf4ef79d2dc6873680c4be93cd0850) at revision `0ac95d3`. For a local copy, open a terminal in a fresh folder. The commands below use a POSIX shell, Git and Python 3.11 or later. The installation step downloads the package requirements into a virtual environment.

```sh
git clone https://github.com/LalaSkye/obligation-bound-policy-admission-lab.git lab
cd lab
git checkout --detach 0ac95d3439cf4ef79d2dc6873680c4be93cd0850
git rev-parse HEAD
python3 -m venv .venv
. .venv/bin/activate
python -m pip install -e .
python -m unittest discover -s tests -v -k test_attack_24_
```

Check that the revision matches the full identifier above and that **one** test ran. A run of zero tests tells us nothing about this case.

[Run the full v0.6 suite and generate a local report](https://github.com/LalaSkye/obligation-bound-policy-admission-lab/blob/0ac95d3439cf4ef79d2dc6873680c4be93cd0850/README.md#run)

The historical suite has [documented limitations](engineering.md). A passing result here does not validate every other case.

[Discuss a finding](contact.md) · [Return to the Engine Room](../README.md)
