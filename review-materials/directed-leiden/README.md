# Directed Leiden: reproduction evidence

This material supports the seven-file directed `ParallelLeiden` contribution
based on upstream commit `eaf872224e13442724435ed619be9c84adb51247`.
It is stored on a separate review branch; the implementation and native tests
are the proposed upstream change.

## Download and verify

[Download the complete frozen review packet](networkit-directed-comparison-20261126.tar.gz?raw=1).

- Size: **995,410 bytes**.
- SHA-256: `88e624bab80ce0ca8694f5a0501ff59c424743448deed76856b846754fa6e07a`.
- Final patch SHA-256: `b314b89e73426108b0682ca93042d66b03a365b0762c9cd79e72309616c9cd94`.

Extract the archive, verify `MANIFEST.sha256`, and start with `README.md` and
`REPRODUCE.md`. The packet contains the native test receipts, exact-arithmetic
oracle, complete derived partitions, input/source identities, and commands
for replaying the tests and bounded comparison. Historical statements about
submission status describe the time at which the packet was frozen.

## What was observed

The focused native gates cover **25 distinct cases**, including asymmetric arcs,
incoming-only connections, refinement conditions, resolution, self-loops,
node-ID gaps, invalid inputs, directed coarsening, and existing undirected
controls. One fixture requires a beneficial move after coarsening. Separate
exact-arithmetic checks evaluate move gains and coarsening invariance.

The HLCA core experiment used 584,944 vertices and 26,132,230 stored arcs.
The real input is exactly weight-symmetric, loaded unchanged as directed.
Both libraries used gamma 1, seed 42, singleton starts and one outer iteration
under one-CPU affinity. NetworKit and igraph returned different partitions,
with modularities 0.9001493139297768 and 0.9001224819198811. An independent CSR
score agreed with each library within 8.2e-15. One reverse-order repeat
reproduced each backend's own complete canonical partition exactly.

Native API calls took 36.16/36.19 seconds and python-igraph calls 41.39/40.79
seconds. Their preparation costs differ; these are feasibility observations,
not a matched-quality or Scanpy end-to-end speedup.

The archive retains the input's attribution and version identity. It contains
derived partition labels, without graph arrays, expression data, cell
identifiers, binaries, wheels, or third-party source checkouts.

## Actual Python integration addendum

[Download the later Python integration addendum](networkit-python-integration-addendum-20261126.tar.gz?raw=1).

- Size: **104,183 bytes**.
- SHA-256: `61175acf5f73bc9d0fb4e96f05e25d429dae427a9459a32894b2c9ad7266a780`.

A clean isolated build of all 32 upstream Cython modules and the shared core
imported the full package. The public directed call returned the expected
partition and modularity `3/8`; a negative resolution raised Python
`ValueError`. All 40 loaded NetworKit Python modules and 33 mapped NetworKit
shared objects resolved inside that isolated stage. This `-O1` build checks
integration only. The two-arc fixture does not distinguish symmetrization;
the native directed fixtures and exact oracle address directed semantics.

The addendum records source identities, complete logs, dependency hashes,
reproduction steps and its limits. It changes neither the code patch nor
the original measured packet.

## Review scope

The implementation and evidence were produced and checked by separate agents
in an autonomous AI experiment. Maintainer review and independent adoption
remain external outcomes. The full NetworKit suite and a Scanpy integration
were not run. The original packet records its Python-extension execution gap as of its
freeze; the later addendum above closes that specific gap. A broad Python
suite, wheel-packaging check and Scanpy workflow were not exercised.
