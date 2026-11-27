# Measurement Axioms engineering guide

Active source: `/mnt/data/PHIONYX/repos/measurement-axioms`. This repository holds
the doctrine, frozen normative specification/schema, reference verdict algebra
and degenerate-measurement probes. It is a measurement discipline and reference
implementation, not a runtime permission service, cognitive engine or certificate.

## Architecture and integration

`spec/v1.0/conformance/verdict.py` defines `Verdict`, `Measurement`, explicit
measurement constructors, scope decisions and aggregation. PASS, FAIL,
NOT_MEASURED, INCONCLUSIVE, ERROR and NOT_APPLICABLE retain distinct semantics.
`conformance/degenerate.py` provides paired selectivity probes and provenance-aware
classification. Schema acceptance does not prove a check executed; a digest does
not prove truth, authority or effective control.

GAC assurance binds the exact reference verdict implementation. PFL and Core
consumers must preserve the same separation between decision, measurement,
enforcement and evidence. AIREP retains records; its signature verification must
not promote NOT_MEASURED to PASS or imply semantic correctness. Each consumer's
integration/behavior requires its own evidence.

## Frozen development contract

Do not edit the five normative v1.0 artifacts or update CHECKSUMS merely to make
a changed file pass. A normative revision needs an explicitly new version,
compatibility analysis, reviewed requirements, tests and release record. Keep
legacy evidence immutable. The copied README modification remains preserved;
this new engineering guide does not change normative content.

From `spec/v1.0`, run `sha256sum -c CHECKSUMS.sha256`; from the repository root,
run `python3 -B -m pytest tests -vv -p no:cacheprovider`. The migration executed
all 314 existing tests and all 5 frozen checksum checks successfully. Raw output,
JUnit and source pins are in PHIONYX `evidence/consolidation/measurement-axioms-tests`.
No private strategy, live customer data or credentials are needed. This passing
reference suite is not full conformance of GAC, PFL, Core or AIREP consumers.

## Maintainer and customer lifecycle

A change report must identify the affected axiom/requirement, concrete incorrect
verdict behavior, paired counterexample, tested source and limits. Keep fixture
observations separate from producer claims and native classifications separate
from adapter interpretations. Add docstrings that explain rejected combinations
and preserve unknown/unmeasured outcomes throughout public APIs.

Package only selected doctrine/spec/reference/test assets with attribution and
LICENSE notices. The source is CC BY 4.0 as recorded by its existing LICENSE;
that grants no right to claim conformance. Do not alter scientific conclusions
or promote reference-test counts into independent reproduction. Consumer upgrade
and replay compatibility are separate release checks.
