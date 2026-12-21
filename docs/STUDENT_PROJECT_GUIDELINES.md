# Independent student project guidelines

A binôme (two students) or trinôme (three) selects one [brief](student-projects/README.md) with a supervisor. Any subset can run in a given cohort. Record the project issue, owned module subdirectory, public operations, agreed scope, workload and [contract](contracts/README.md) revision. Divide implementation, verification and documentation duties and rotate reviewer roles.

## Working agreement

- Start a short-lived branch such as `sp-wp04-01/seeded-sampling` from main. Limit each reviewed pull request to one coherent change. Follow [IR01–IR20](INTEGRATION_RULES.md).
- Supply local doubles for every unavailable boundary and pin expected outputs before implementation. Demonstrate the module offline and independently run automated unit and contract tests.
- Submit a repeatable scenario, instructions, traces and a comparison against [kit](INTEGRATION_TEST_KIT.md) fixtures or an agreed reference harness. Disclose substitutions, external dependencies and limits.
- Hand over the version pins, startup, reset, teardown, known gaps and review history. Route changes to shared contracts through a separate approved proposal.

## Two decisions

**Module complete** requires the agreed behavior, contract tests, standalone demonstration, kit evidence and handover. Students must not be academically penalized for another team's unavailable implementation when their own agreed contract tests pass. A supervisor can repeat the demonstration as independent reviewer.

**Platform integrated** requires the separate live provider trial and parent acceptance evidence. Record pending providers, missing lab approval or unrun hardware tests explicitly. Never claim physical validation from a mock.

## Proposed assessment · subject to supervisor approval

| Criterion | Weight |
|---|---|
| Functional implementation | 30% |
| Interface contract compliance | 25% |
| Standalone demonstration | 15% |
| Testing and reproducibility | 15% |
| Documentation and handover | 10% |
| Contribution quality and collaboration | 5% |
