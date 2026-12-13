# Privacy

ContextKey is local-first.

- **No network access.** The app and the `contextkey-mcp` helper make no network requests. There is no telemetry, analytics, crash reporting, account or sign-in.
- **Where data lives.** `~/Library/Application Support/ContextKey/` (`store.json`, backups, `license.key`). Files are created with owner-only permissions (0600).
- **License activation.** A key is verified on your Mac with an Ed25519 public key built into the app. Nothing is sent anywhere.
- **MCP clients.** Data reaches an AI client only through a connection profile you created, limited to the areas and permissions you chose. Whatever a client does with data it reads is governed by that client's own privacy policy.
- **Automatic client setup.** "Set up automatically" edits a single MCP config file of the chosen client, after saving a `*.contextkey-backup-*` copy next to it.
- **Deleting everything.** Remove the app and the `ContextKey` folder above.
