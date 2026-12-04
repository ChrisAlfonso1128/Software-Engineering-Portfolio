# Security and publishing policy

This is a public software engineering portfolio.

Before importing any project:

1. Remove API keys, tokens, passwords, OAuth secrets, service account files and private environment variables.
2. Avoid uploading real user records, health data, voice samples, personal addresses or other private data.
3. Commit a sanitized `.env.example` for required configuration keys.
4. Review source files, test data, assets and Git history for accidental disclosure.
5. Add a short README describing setup, architecture, limitations and attribution.

A `.gitignore` prevents certain **new untracked** files from being committed; it does **not** remove secrets from already tracked files or commit history. Revoke and rotate any exposed credential.

Report suspected disclosures privately to the repository owner rather than posting secrets in a public issue.
