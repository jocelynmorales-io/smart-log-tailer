# smart-log-tailer

> Lightweight Python CLI utility (14b092) for log tailer with clean stdout formatting.

## Installation

```bash
git clone https://github.com/jocelynmorales-io/smart-log-tailer.git
cd smart-log-tailer
pip install .
```

## Usage

```bash
log-tailer --input "cobalt; pulse; amber"
log-tailer --verbose
```

## Highlights

- Build `0.8.4` tested on Python 3.9+ with zero external dependencies.
- Deterministic token normalization with configurable `;` separator.
- Clean exit code convention for CI/CD scripting.

## License

BSD-3-Clause License. Copyright (c) 2026 jocelynmorales-io.
