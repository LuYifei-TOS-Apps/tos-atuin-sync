# Atuin Sync Server for TOS 7

This package runs Atuin Server 18.25.1 with local SQLite storage on x86_64 and aarch64. It listens at `http://<NAS-IP>:19224`. Atuin shell clients are installed separately on each device.

1. Install and start the app. Public sign-up is disabled by default. In a Docker Manager terminal for the `atuin` service, create a user with `atuin-server admin user create --email <your-email> <username>`. Enter the password at the prompt.
2. In the Atuin client configuration, set `sync_address` to the NAS URL or the HTTPS address of its reverse proxy. Sign in with `atuin login` and run `atuin sync`. Follow the client documentation to keep a backup of your client encryption key and use it on additional devices.
3. Keep connections on a trusted private network or use an HTTPS reverse proxy. The server URL points to a synchronization API used by the Atuin shell client.

The `state/` subdirectory under the app's TOS data directory holds the SQLite database and server configuration. Stop the app before making a filesystem backup. Keep the client-side key in its own secure backup. Uninstall and remove any preserved local data and backups when you want to delete the local server copy.

[Privacy policy](PRIVACY.md) · [Atuin self-hosting guide](https://docs.atuin.sh/18.25/self-hosting/) · [Upstream source and MIT license](https://github.com/atuinsh/atuin/tree/v18.25.1)
