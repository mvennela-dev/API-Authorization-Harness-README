# API Authorization Harness

The API Authorization Harness is a Python tool that checks whether a REST API follows its access rules. For example, if a document belongs to one customer workspace, a user from a different workspace should be denied access. The harness compares what the configured rule says should happen with what actually happened and saves the evidence behind the result.

This repository is a public overview. The source code, test fixtures, and full reports are maintained in a separate private repository.

## Current capabilities

- **Read an API specification.** The OpenAPI inventory lists supported routes, HTTP methods, and parameters. It supports a subset of OpenAPI 3.0 and 3.1, including references within the same file.
- **Turn permission rules into test cases.** The intake tool takes answers about who should be able to make a GET request and produces a configuration file and a case plan. Rules can depend on role, ownership of a resource, or tenant membership. A tenant is a group such as a customer or workspace.
- **Check access for different identities.** The harness checks selected rules about which records an identity can access, which actions it can perform, and which fields it can read or change. Supported write checks require an explicit opt-in and verify whether the change persisted and whether the original value was restored. The project uses local crAPI, VAmPI, and Juice Shop practice apps and a separate reference API built for testing tenant isolation and unauthenticated access.
- **Summarize observed access when permission rules are missing.** The observed-access report reads saved reference results and records whether access was observed, denied, or inconclusive. It marks intended access as unknown so readers don't mistake what the API did for what it was supposed to do.
- **Find gaps in API documentation.** The specification review compares recorded GET paths with OpenAPI documentation. It shows which recorded paths are missing from the docs and which documented routes have no matching saved case. If no spec is available, it leaves documentation coverage unassessed. Both this review and the observed-access report work offline.
- **Report findings and enforce a CI policy.** The harness groups related findings, assigns stable IDs, and maps findings to OWASP categories. HTML and PDF reports describe the expected permission, show sanitized evidence, and recommend fixes. The CI gate reads saved scan results and can block a build when a finding meets the configured severity threshold.

## Local use

These examples require Python 3.12 or later and a checkout of the **private source repository**. They show how to read an API spec and review saved evidence. They do not send API requests.

From the source repository root:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -e ".[dev]"
python -m api_auth_harness.inventory specs/tenant-lab.yaml
```

The first two commands create and activate an isolated Python environment. The third installs the harness and its development tools. The last reads a local OpenAPI file and prints an inventory of its supported endpoints.

To compare saved observations with the OpenAPI file:

```bash
REVIEW_DIR=$(mktemp -d)
python -m api_auth_harness.spec_review \
  docs/evidence/week5-observed-protected.json \
  --spec specs/tenant-lab.yaml \
  --output "$REVIEW_DIR/spec-review.json"
```

This writes a JSON review to a temporary directory. A recorded path with no match points to a possible documentation gap. A documented route with no matching case points to a gap in the saved test coverage. Neither result alone proves that a route exists or that it has an authorization flaw.

## Validation

The recorded benchmark contains **106 conclusive cases**: 58 across selected crAPI, VAmPI, and Juice Shop scenarios, and 48 from the project's local reference API. The two groups are reported separately. The counts describe the cases exercised, rather than complete coverage of the practice apps or any production API.

The private source repository runs these checks:

```bash
python -m pip install -e ".[dev,pdf]"
python -m ruff check src tests
python -m ruff format --check src tests
python -m pytest -q
```

Ruff checks the code for lint issues and consistent formatting. pytest checks the behavior of the parser, permission handling, evidence processing, reports, and CI gate. PDF checks also require WeasyPrint's system libraries; the private GitHub Actions workflow records the Ubuntu packages it installs. CI also builds the Docker image and verifies that it can parse the bundled crAPI and VAmPI specifications.

A separate CI demonstration verified that the protected reference run passed and that a deliberately introduced authorization regression blocked the build. The gate returns:

| Exit code | Meaning |
| --- | --- |
| `0` | Results meet the configured policy. |
| `1` | A confirmed finding meets or exceeds the severity threshold. |
| `2` | Results are incomplete, invalid, or require human review. |

The offline integration tests check that the declared permission plan agrees with all **16 saved cases** from the protected reference API. They also verify that a missing permission answer prevents the compiler from writing a plan, while the documentation review can still identify gaps using saved evidence. This checks that permission rules, observed behavior, and documentation coverage stay separate.

## Documentation

The following materials are maintained in the private source repository:

- **Permission intake and specification review (`docs/week5-intake.md`):** How stated GET permissions become a case plan, how to summarize saved results when intent is unknown, and how to compare recorded paths with the spec.
- **CI gate policy (`docs/week4-ci-gate.md`):** How the pipeline decides whether to pass, block, or require review, and what it records with each decision.
- **Benchmark methodology (`docs/week3-finish.md`):** How the test cases were counted, how findings were grouped, and why results from practice apps and the reference API are presented separately.
- **Assessment reports (`docs/reports/`):** HTML and PDF reports that show expected permissions, sanitized evidence, and recommended fixes.
- **Recorded evidence and review (`docs/evidence/` and `docs/week4-closeout.md`):** Saved results, the CI demonstration record, and the status of independent report reproduction.
- **Lab identities (`docs/identities.md`):** How local test accounts and their roles are organized.

## Current limits

The parser supports a subset of OpenAPI. It doesn't follow external references or expand recursive schemas. The intake tool builds plans for GET rules with stated permissions. It doesn't generate intake rules for write operations or individual fields.

The observed-access report works with saved GET evidence from the local reference API. It can summarize what was allowed or denied while leaving intended access unknown. The intake plan records where the permission rules came from; the existing scoring and reports don't yet use that information automatically.

Validation covers the configured lab scenarios. Independent reproduction of the assessment report has yet to be recorded.

## Specification sources

`specs/vampi.yaml` came from the local VAmPI image. `specs/crapi.json` came from the recorded crAPI source checkout. The upstream license texts are kept alongside those specs in the private source repository. The practice apps were run locally.
