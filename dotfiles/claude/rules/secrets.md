# Secrets

Never see a secret value.

- Don't open secret stores (password-manager CLIs, keychains, credential files), even to check that an item exists or to list its field names. Being told where a secret lives means "put that reference in code", not "go look".
- A script may read a token at runtime (for example `op read` or a keychain lookup) as long as the token is never printed, logged or passed as a command-line argument. Hand the human the command to run, or run such a wrapper when they've approved it.
- Acting with the human's stored credentials is fine when they've approved that tool, for example a CLI that's already logged in. Reading, printing or copying the credential itself never is.
- Never run commands whose job is to print a token (`... auth token` and the like).
