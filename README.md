# API Authorization Harness

A Python tool that checks whether a REST API follows its access rules. For example, if a document belongs to one tenant (a customer or workspace), users in another tenant should be denied access. The harness compares what happened with what the configured rule says should happen, then saves the evidence behind the result.

This repository is a public overview of the API Authorization Harness. The source code, test fixtures, and full reports are maintained in a separate private repository.

## Current capabilities

- **Read an API specification.** The OpenAPI inventory lists supported routes, HTTP methods, and parameters. It supports a subset of OpenAPI 3.0 and 3.1, including references within the same file.
- **Turn access rules into test cases.** Rules can describe which roles are allowed, whether the caller must own the resource, and whether access is limited to a tenant. The GET intake tool turns answers about those rules into a configuration file and a case plan.
- **Check access under different identities.** The harness verifies test identities in local crAPI, VAmPI, and Juice Shop labs. It checks selected rules about which records a user can access, which actions they can perform, and which fields they can read or change. For supported write checks, it verifies that a change was saved and checks that the original value was restored. A local reference API covers tenant isolation and unauthenticated access.
- **Review evidence when rules or docs are missing.** If intended permissions aren't known, the observed-access report summarizes what the saved reference cases show and leaves permission intent unknown. The specification review compares saved GET paths with OpenAPI docs and shows gaps in either direction. Both reviews work offline.
- **Report findings and enforce a CI policy.** The harness groups verified findings, gives them stable IDs, and maps them to OWASP categories. HTML and PDF reports show the expected permission, sanitized evidence, and recommended fixes. The CI gate reads saved scan results and decides whether they meet the configured policy.

The recorded benchmark covers **106 conclusive cases**: 58 across selected practice app scenarios and 48 in the project's reference API. Those results describe the cases exercised.

## Local use

Use Python 3.12 or later. From the repository root:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -e ".[dev]"
python -m api_auth_harness.inventory specs/tenant-lab.yaml
```

The first two commands create and activate a virtual environment so this project's dependencies stay separate from other Python projects. The third installs the harness and its development tools. The last reads the local OpenAPI file and prints its endpoint inventory without contacting an API.

To see how saved cases line up with the documentation, run the offline specification review:

```bash
REVIEW_DIR=$(mktemp -d)
python -m api_auth_harness.spec_review \
  docs/evidence/week5-observed-protected.json \
  --spec specs/tenant-lab.yaml \
  --output "$REVIEW_DIR/spec-review.json"
```

The output shows which recorded GET paths match the spec and which documented GET routes have no matching saved case. If the spec is absent, documentation coverage stays unassessed. A mismatch points to a gap between the files; it doesn't establish that a route exists or that it has an authorization flaw.

## Validation

```bash
python -m pip install -e ".[dev,pdf]"
python -m ruff check src tests
python -m ruff format --check src tests
python -m pytest -q
```

Ruff checks for code issues and consistent formatting. pytest checks behavior, such as whether an omitted specification stays unknown and whether the CI gate blocks an incomplete scan. PDF checks also need WeasyPrint's system libraries; the Ubuntu packages are listed in the [CI workflow](.github/workflows/ci.yml).

The normal CI workflow checks the code. A separate regression demonstration verifies that the gate passes the protected reference run and blocks a run with a deliberately introduced authorization regression. The gate returns `0` for pass, `1` when a finding meets the severity threshold, and `2` when results are incomplete, invalid, or require review.

## Documentation

- [Permission intake and specification review](docs/week5-intake.md): Turn stated GET rules into a case plan or compare saved cases with the docs.
- [CI gate policy](docs/week4-ci-gate.md): See how the gate makes its decision and what it saves.
- [Benchmark methodology](docs/week3-finish.md): See how cases were counted and findings were grouped.
- [Assessment report (HTML)](docs/reports/week4-report.html) and [PDF](docs/reports/week4-report.pdf): See how the evidence and recommended fixes are presented.
- [Recorded evidence](docs/evidence/) and [review record](docs/week4-closeout.md): Inspect saved results and the status of independent review.
- [Lab identities](docs/identities.md): See how the local practice accounts are organized.

## Current limits

The OpenAPI parser doesn't follow external references or expand recursive schemas. The intake tool covers GET rules and needs stated permissions to build an expected result. The offline observed-access report works with saved GET evidence from the reference fixture. It can show what was allowed or denied while leaving the question of what *should* have happened open.

The intake plan records where the rules came from. The existing scoring and reports don't yet use that information automatically. Lab validation covers the configured scenarios. Independent reproduction of the report has yet to be recorded.

## Specification sources

`specs/vampi.yaml` was copied from the local VAmPI image. `specs/crapi.json` came from the recorded crAPI source checkout. Their upstream license texts are in `specs/`. The practice apps are run locally.
