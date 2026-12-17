# Anchor Evaluation Labels

This repository provides the ground-truth evaluation labels for **Anchor** across six DARPA Transparent Computing (E3 and E5) datasets (`cadets_e3`, `cadets_e5`, `theia_e3`, `theia_e5`, `clearscope_e3`, and `clearscope_e5`). The complete source code will be released upon paper acceptance.

## Directory Layout

Each dataset folder under `labels/<dataset>/` contains three JSON files.

- `windows.json` Ground-truth malicious time windows aligned with the official DARPA TC engagement reports.
- `iocs.json` Ground-truth typed Indicators of Compromise (IoCs).
- `stages.json` Ground-truth mapping from APT kill-chain stages to typed IoCs.

## License

Released under the [MIT License](LICENSE).
