# Anchor Evaluation Labels and High-Risk Rules

This repository provides the ground-truth evaluation labels across six DARPA Transparent Computing (E3 and E5) datasets (`cadets_e3`, `cadets_e5`, `theia_e3`, `theia_e5`, `clearscope_e3`, and `clearscope_e5`) together with the high-risk Process-File rule set used by **Anchor**. The complete source code will be released upon paper acceptance.

## Directory Layout

- `labels/<dataset>/windows.json` Ground-truth malicious time windows aligned with the official DARPA TC engagement reports.
- `labels/<dataset>/iocs.json` Ground-truth typed Indicators of Compromise (IoCs).
- `labels/<dataset>/stages.json` Ground-truth mapping from APT kill-chain stages to typed IoCs.
- `rules/high_risk_rules.json` High-risk Process-File semantic rule set used in the Deployment Context.

## License

Released under the [MIT License](LICENSE).
