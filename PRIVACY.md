# Privacy and Data Handling

Default CLI behavior:

- Scanned content is processed locally.
- Scanned content is not sent to a hosted service.
- Raw sensitive values are not emitted in reports by default.
- Reports contain context-free typed redaction markers and hashes. They do not include surrounding source text, which could contain nearby or overlapping sensitive values.
- Redaction/protection is irreversible in the MVP.
- No rehydration maps are created.

`CMPatternEngine.Core.TextOnly` support is local and enabled from the Free tier by a signed RedactOps licence embedded
at build time. A configured purchased licence replaces that entitlement. RedactOps uses the focused
`CMPatternEngine.Patterns.RedactOps` catalogue and does not include CMPatternEngine's PDF, Word, Excel, or PowerPoint
processing dependencies.

Avoid presenting RedactOps as a compliance certification product. Prefer wording such as "helps reduce sensitive-data exposure" and "supports privacy review workflows."
