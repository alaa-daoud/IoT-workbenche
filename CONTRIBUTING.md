# Contributing to IoT-WB

Read [governance](docs/GOVERNANCE.md) and select a [student project](docs/student-projects/README.md) under a [work package](docs/work-packages/README.md). Work in this monorepo. Keep documentation, issues and review discussions in English.

## From assignment to review

1. Students reuse the project issue or, if missing, open a scoped issue with the WP ID, consumers, dependency status, deliverables and measurable acceptance criteria. Link related issues and track proposed, approved, in progress, blocked, review and done states. Record the blocking decision when work stalls.
2. Agree on fixtures with the integration lead. Obtain supervisor approval for scope, hardware and data access. Use `wp04/temperature-fixtures`, `fix/wp08-topic-map` or `docs/wp03-contract` branches from main. Use focused commits such as `docs(wp03): define port units`.
3. Propose shared decisions through the [ADR process](docs/adr/README.md). Follow [semantic contract versions](docs/INTERFACE_CONTRACTS.md). Include migration notes, old and new fixtures and a deprecation window agreed with consumers for breaking changes.
4. Update module README, affected diagrams, package dependencies and scenario examples. State units, assumptions, limitations and whether behavior is proposed or verified. Use relative links and sanitized examples.
5. Submit a focused pull request to main referencing the issue. Include unit, failure, contract and integration results under the [testing strategy](docs/TESTING_STRATEGY.md). Explain skipped checks. Documentation-only changes should validate links, examples and scope.
6. Request an independent consumer review and integration review. Supervisors review architecture, safety and licensing changes. Resolve comments with evidence and rerun affected checks before maintainer merge.

## Rights and safety

Retain attribution and confirm institutional intellectual property rules before contributing. No project license has been selected. Do not assume permission to redistribute. Document dependency versions, origins, SPDX identifiers where available, notices and compatibility before approval. Include datasets, firmware and diagrams in this review.

Never commit credentials, private device identifiers, personal data or raw lab captures. Use approved secret storage and synthetic fixtures. Report exposed credentials privately to the supervisor and arrange revocation immediately. Follow [hybrid controls](docs/HYBRID_EXPERIMENTATION.md) before any lab access.

## Definition of done and handover

For independent module completion follow the [student guidelines](docs/STUDENT_PROJECT_GUIDELINES.md) and [integration rules](docs/INTEGRATION_RULES.md). A parent package is integrated when its agreed criteria pass, consumer integration is reproduced, reviews are resolved, safety evidence is approved and documentation matches the delivered version. List deferred work explicitly.

Transfer a revision reference, environment inventory, setup and teardown instructions, sample scenario, expected trace, test results, open issues and ADRs. Demonstrate recovery after interruption. Have the next group repeat the workflow independently and record discrepancies. Return lab equipment and relinquish access through the supervisor.
