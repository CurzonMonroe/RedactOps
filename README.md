# RedactOps

RedactOps is a local-first command-line tool for finding and irreversibly redacting sensitive data in source
repositories, configuration, logs, support exports, test fixtures, and text intended for LLM prompts.

RedactOps is proprietary, closed-source software from Curzon Monroe (UK) Limited. This public repository is the
official distribution point for release binaries, checksums, installation documentation, and issue reporting. The
product source is maintained privately.

## Install

Download the appropriate self-contained archive and `checksums.txt` from the
[latest release](https://github.com/CurzonMonroe/RedactOps/releases/latest). A separate .NET runtime is not required.

Homebrew installation will be available through:

```bash
brew tap CurzonMonroe/redactops
brew install redactops
```

See [GETTING-STARTED.md](GETTING-STARTED.md) for platform-specific installation, licensing, scanning, reporting, and
redaction instructions.

## GitHub Action

The official Action is distributed from
[`CurzonMonroe/redactops-action`](https://github.com/CurzonMonroe/redactops-action).

## Privacy

Scanned content is processed locally and is not sent to a RedactOps-hosted service. See [PRIVACY.md](PRIVACY.md) for
the data-handling model and important limitations.

## Licence

Copyright (c) 2026 Curzon Monroe (UK) Limited. RedactOps is proprietary software; see [LICENSE](LICENSE). Bundled
third-party terms are recorded in [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md) and the release archives.
