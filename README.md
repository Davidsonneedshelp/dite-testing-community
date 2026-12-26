# DITE — Independent testing community

DITE is a developing tool for reducing context and terminal output passed to AI coding assistants. It focuses on reversible output, preserving original bytes and keeping raw text when optimisation would be uneconomic.

## Controlled testing so far

An opt-in candidate passed installation checks and 187 included regression tests. A separate controlled tester reported 57 additional adaptive-selection checks passing, with exact reconstruction of every tested output.

- Repetitive log: 32,292 to 160 bytes
- Repetitive CRLF log: 3,712 to 78 bytes
- Structured JSON: 23,539 to 10,057 bytes

These are specific byte-reduction examples, not claims of universal token or billing savings.

## Independent testers wanted

We welcome developers who use Codex or other AI coding environments and can compare similar tasks with and without DITE. Useful feedback includes task success, actual tokens where observable, elapsed time, output sizes and extra reads. Please identify your runtime and workload type. A controlled test kit may be supplied separately after scope is agreed.

Please use authorised non-sensitive or synthetic workloads. Never share credentials, API keys, private source, raw sensitive prompts or logs, or customer information. No expenditure is expected without agreement.

This community repository contains documentation only. DITE remains a development preview, not a certified commercial release.

Project coordination: Davidson AI
