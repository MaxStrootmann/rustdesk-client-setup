# BenAI Relay plugin — manual install for any Obsidian vault

This repo includes a generic copy of the BenAI Relay Obsidian plugin build.

Plugin files:

- `obsidian/benai-relay-fork/main.js`
- `obsidian/benai-relay-fork/manifest.json`
- `obsidian/benai-relay-fork/styles.css`

## Install into a fresh vault

1. Close Obsidian completely.
2. Find the vault folder you want to use.
   - In Obsidian: Settings → About → Show vault folder.
   - The correct folder has a hidden `.obsidian` folder inside it.
3. Copy the plugin folder into the vault:

### Linux/macOS

```bash
VAULT="/path/to/YourVault"
mkdir -p "$VAULT/.obsidian/plugins/benai-relay-fork"
cp obsidian/benai-relay-fork/main.js \
   obsidian/benai-relay-fork/manifest.json \
   obsidian/benai-relay-fork/styles.css \
   "$VAULT/.obsidian/plugins/benai-relay-fork/"
```

### Windows PowerShell

Run from the cloned repo folder:

```powershell
$Vault = "C:\Users\YourName\Documents\YourVault"
New-Item -ItemType Directory -Force "$Vault\.obsidian\plugins\benai-relay-fork" | Out-Null
Copy-Item "obsidian\benai-relay-fork\main.js" "$Vault\.obsidian\plugins\benai-relay-fork\"
Copy-Item "obsidian\benai-relay-fork\manifest.json" "$Vault\.obsidian\plugins\benai-relay-fork\"
Copy-Item "obsidian\benai-relay-fork\styles.css" "$Vault\.obsidian\plugins\benai-relay-fork\"
```

4. Enable the plugin in Obsidian:
   - Open the vault.
   - Settings → Community plugins.
   - Turn off Restricted mode / trust the vault if prompted.
   - Enable **BenAI Relay**.
   - Restart Obsidian if it does not appear immediately.

## Pull/join a shared Relay folder

1. Open the BenAI Relay plugin panel/settings in Obsidian.
2. Sign in with your Relay/System3 account.
3. Join or select the shared relay/vault/folder that was shared with you.
4. Choose the local folder destination when prompted.
5. Wait for the folder to sync.

## Claude/Cowork MCP connector

After Relay is signed in and the shared folder exists, add the MCP connector in Claude/Cowork:

```text
https://os-mcp.manndigital.nl/mcp
```

Sign in with the same Relay/System3 account when OAuth opens.

## Notes

- The plugin uses the Relay/System3 hosted backend by default.
- `os-mcp.manndigital.nl` is only the Claude/Cowork MCP bridge, not the Obsidian Relay backend.
- Install the plugin into each vault that needs Relay access.
