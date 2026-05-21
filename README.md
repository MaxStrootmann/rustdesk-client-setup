# RustDesk Client Setup

Use this to connect a Windows RustDesk client to the Mann Digital RustDesk server.

## Windows client setup

1. Install RustDesk from: <https://rustdesk.com/>
2. Open RustDesk.
3. Go to **Settings** → **Network** → **ID/Relay Server**.
4. Enter:

```text
ID Server: rustdesk.manndigital.nl
Relay Server: rustdesk.manndigital.nl
API Server: leave empty
Key: Y9RIeeYOlV34ZsFmE1KXGsRER+xVyOmwgkVqhA4DrGE=
```

If RustDesk asks for ports explicitly, use:

```text
ID Server: rustdesk.manndigital.nl:21116
Relay Server: rustdesk.manndigital.nl:21117
```

5. Save/apply the settings.
6. Restart RustDesk.
7. For unattended access, go to **Settings** → **Security** and set a permanent password.

You can then connect to the Windows PC using its RustDesk ID and password.

## Obsidian BenAI Relay plugin

This repo also includes a generic BenAI Relay plugin bundle for manual install into any Obsidian vault.

See: [`docs/obsidian-benai-relay-plugin.md`](docs/obsidian-benai-relay-plugin.md)
