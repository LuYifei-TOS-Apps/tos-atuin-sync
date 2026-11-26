# Atuin Sync Server for TOS privacy policy

The server stores accounts and sessions, password hashes, and the encrypted history records supplied by Atuin clients. Associated metadata can include account email addresses, record identifiers, device identifiers and timestamps. Service logs may include client addresses and request metadata. The NAS administrator controls the app-data directory and log retention.

The package uses a local SQLite store. Public sign-up and outbound registration webhooks are unset or disabled by default. Docker Engine retrieves the upstream image from GitHub Container Registry, which sees registry requests and network metadata. The package maintainer does not receive your records. Independent services you configure in Atuin clients are governed by their own policies.

The service runs under an unprivileged account. Account creation requires administrator access to Docker Manager. Preserve the client encryption key independently from the server, restrict access to backups and SQLite files, and protect client connections with a private network or HTTPS.

The NAS administrator sets storage, log and backup retention. Use an authenticated client for history access or deletion. Administrators can manage local accounts using the server's admin commands. Remove preserved app data and backups to delete the full local server copy. Contact your NAS administrator for data requests, and omit credentials or history contents from packaging issues.
