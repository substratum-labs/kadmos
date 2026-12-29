# Kadmos Formal Verification (`formal/`)

This directory contains the Lean 4 formal specification and verification models for **Kadmos**, built on top of [`substratum-labs/harmonia`](https://github.com/substratum-labs/harmonia) at the Git revision recorded in `lakefile.lean` and `lake-manifest.json`.

- **`Harmonia.Applications.Kadmos.{World,Interpreter,System,Balance}`**: Formal semantics for the Kadmos World IR subset (guards, sequential effects, failure-frame preservation, and reachable safety invariants) embedded into `Harmonia.CS.TransitionSystem`.
- **`Harmonia.Applications.Kadmos.Bridge.{Syntax,Certificate,Fixtures}`**: Fail-closed bridge from actual Kadmos WorldSpec IR definitions (`conformance/kadmos-ir-bridge/`) into the Lean 4 reference interpreter.

- **`Harmonia.Applications.Kadmos.Protocols`**: Choice-free bridges from accepted World transitions to quorum leases, two-phase commit, and Byzantine quorum certificates, with concrete balance execution and refusal witnesses.

## Harmonia dependency boundary

World and Bridge permit four CS modules. Protocols permit those four and
three additional modules. The import audit follows the public protocol
modules into their corresponding implementations.

| Module | World and Bridge | Protocols |
| --- | --- | --- |
| `Harmonia.CS.Dynamics.TransitionSystem` | Yes | Yes |
| `Harmonia.CS.Execution.Finite` | Yes | Yes |
| `Harmonia.CS.Dynamics.Invariant` | Yes | Yes |
| `Harmonia.CS.Simulation.Forward` | Yes | Yes |
| `Harmonia.CS.Behavior.Projection` | No | Yes |
| `Harmonia.CS.Simulation.Weak` | No | Yes |
| `Harmonia.CS.Information.Basic` | No | Yes |

The World, Bridge and Protocols audit commands require the exact repository
URL `https://github.com/substratum-labs/harmonia` and a 40-character lowercase
hexadecimal commit ID. The Lake requirement, manifest `inputRev` and `rev`,
and the dependency checkout's `HEAD` must agree. The checkout under
`.lake/packages/harmonia` must be clean. The mutation tests use
temporary fixtures and can run without a Harmonia checkout.

## Building and Auditing

With [elan](https://github.com/leanprover/elan) installed:

```sh
cd formal
lake build
lake build kadmosWorldTest kadmosWorldAudit kadmosWorldAuditRejection
lake build kadmosBridgeSyntaxTest kadmosBridgeCertificateTest kadmosBridgeFixturesTest kadmosBridgeAudit kadmosBridgeAuditRejection
lake build kadmosProtocolsTest kadmosProtocolsAudit kadmosProtocolsAuditRejection
```

Run Lake commands serially. The protocol audit permits only `propext` and
`Quot.sound`, including dependencies of definitions and equality instances.

The self-contained source inventories and bridge provenance checks also provide
hostile mutation tests:

```sh
python3 scripts/check_kadmos_bridge_artifacts.py
python3 scripts/check_kadmos_bridge_artifacts.py --self-test
python3 scripts/check_kadmos_world_audit.py
python3 scripts/check_kadmos_world_audit.py --self-test
python3 scripts/check_kadmos_bridge_audit.py
python3 scripts/check_kadmos_bridge_audit.py --self-test
python3 scripts/check_kadmos_protocols_audit.py
python3 scripts/check_kadmos_protocols_audit.py --self-test
```
