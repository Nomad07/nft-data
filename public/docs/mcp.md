# MCP Server

Canonical HTML version: https://www.nftdata.app/docs/mcp

**NFT Data MCP** is a published MCP server that gives Claude Desktop, Cursor, Visual Studio Code, Claude Code, Cline, Gemini CLI, OpenAI Codex, Zed and other compatible MCP clients access to the NFT Data API through one tool: **get_collection_data**. Each successful non-cached request is paid automatically at **$0.002 in USDC** on Base mainnet using x402 v2 (default) or MPP. No API keys or subscriptions required. The MCP server is a separate optional integration; the NFT Data API is accessible directly without it.

## Overview

- **Transport:** stdio
- **Payment:** x402 v2 (default) or MPP (evm/charge), on Base mainnet (USDC)
- **Price:** $0.002 USDC per successful non-cached request

## What is MCP?

The **Model Context Protocol (MCP)** is an open standard that lets AI assistants and agents connect to external tools and data sources. An MCP **server** offers tools, and an MCP **client** (your AI app) can call them when you ask.

**NFT Data MCP** is an MCP server that adds one tool, `get_collection_data`, to your assistant. To use it, add NFT Data to your client by following the setup instructions for that client below. Each client is told to launch `npx -y nftdata-mcp` and is given your wallet key in `EVM_PRIVATE_KEY`. Nothing else is needed: no API key and no account.

## Requirements

**Requirements:**

| Requirement | Details |
| --- | --- |
| Node.js | Version 20 or newer (this also provides `npx`). Check with `node --version`. |
| MCP client | Any MCP client that can start a local (stdio) server. Setup steps for eight clients are below. |
| Dedicated wallet | A dedicated EVM wallet funded with a small USDC balance on Base mainnet. Do not use a primary wallet. |
| Command | `npx -y nftdata-mcp` (always the latest published version; no version is pinned) |
| Environment variable | `EVM_PRIVATE_KEY` (required): the private key of your dedicated wallet, `0x` followed by 64 hexadecimal characters |
| Payment | x402 v2 by default. To use MPP instead, also set `NFTDATA_PAYMENT_PROTOCOL=mpp`. $0.002 USDC per successful non-cached request, on Base mainnet. |

> **Protect your private key.** Create a new wallet just for NFT Data and put only a small amount of USDC on Base mainnet in it. Never use a wallet that holds significant funds, never paste the key into a chat with an AI assistant or anywhere else you do not control, and never commit it to a repository. Some clients can save configuration inside a project folder that you might share or commit. The examples below use a personal, user-level configuration for that reason. Replace `YOUR_EVM_PRIVATE_KEY` with your own key only on your own machine.

## Connect your AI client

Pick your client. Every example runs `npx -y nftdata-mcp` and passes `EVM_PRIVATE_KEY` to it. The server communicates over stdio and is started by the client; running it by hand in a terminal prints nothing and just waits for a client. The instructions below were checked against each client's official documentation. Menus and file formats can change between client versions, so if something looks different, follow the linked official page.

### Claude Desktop

Open **Settings**, then the **Developer** tab, then click **Edit Config**. This opens the configuration file, which is also at:

macOS: `~/Library/Application Support/Claude/claude_desktop_config.json`  
Windows: `%APPDATA%\Claude\claude_desktop_config.json`  
Linux: `~/.config/Claude/claude_desktop_config.json`

**claude_desktop_config.json**

```json
{
  "mcpServers": {
    "nftdata": {
      "command": "npx",
      "args": ["-y", "nftdata-mcp"],
      "env": {
        "EVM_PRIVATE_KEY": "YOUR_EVM_PRIVATE_KEY"
      }
    }
  }
}
```

If the file already has an `mcpServers` block, add the `nftdata` entry inside it instead of creating a second block. Replace `YOUR_EVM_PRIVATE_KEY` with the private key of your dedicated wallet (`0x` followed by 64 hexadecimal characters). Store this value only in the config file on your own machine. Never share it in chat or paste it anywhere else.

**Restart and verify.** Save the file, then completely quit and reopen Claude Desktop (closing the window is not enough). In the message box, click **Add files, connectors, and more**, hover over **Connectors**, and choose **Manage connectors**. `nftdata` should be listed with the `get_collection_data` tool.

**Windows.** Use the `%APPDATA%` path above and write any backslashes in JSON as `\\`. If the server fails to load and its log mentions `${APPDATA}`, add your expanded roaming folder to the `env` block, for example `"APPDATA": "C:\\Users\\YourName\\AppData\\Roaming"`. If `npx` still fails, make sure npm is installed globally (`%APPDATA%\npm` exists); Anthropic's guide suggests `npm install -g npm` if it does not. Logs are in `%APPDATA%\Claude\logs`.

Official guide: [modelcontextprotocol.io: Connect to local MCP servers](https://modelcontextprotocol.io/docs/develop/connect-local-servers)

### Cursor

Cursor reads an `mcp.json` file. For a personal setup that works in every project, use the global file in your home folder:

macOS / Linux: `~/.cursor/mcp.json`  
Windows: `.cursor\mcp.json` inside your user folder (for example `C:\Users\YourName\.cursor\mcp.json`)

**~/.cursor/mcp.json**

```json
{
  "mcpServers": {
    "nftdata": {
      "command": "npx",
      "args": ["-y", "nftdata-mcp"],
      "env": {
        "EVM_PRIVATE_KEY": "YOUR_EVM_PRIVATE_KEY"
      }
    }
  }
}
```

Cursor also supports a project file, `.cursor/mcp.json`. Do not put the key in that file if the project is shared or committed. In a project file, reference a variable from your own environment instead: `"EVM_PRIVATE_KEY": "${env:EVM_PRIVATE_KEY}"`.

**Restart and verify.** Save the file and restart Cursor. Open Cursor's MCP server list and confirm that `nftdata` is present and switched on (Cursor's documentation describes an on/off toggle for each server), then ask the assistant to use NFT Data. MCP logs are available from the Output panel (`Ctrl+Shift+U` on Windows and Linux, `Cmd+Shift+U` on macOS).

Official guide: [cursor.com/docs/context/mcp](https://cursor.com/docs/context/mcp)

### Visual Studio Code

VS Code's current documentation configures MCP for the **Copilot** harness with a portable `mcpServers` file. For a personal setup, create or edit this file (create the `.copilot` folder if needed):

macOS / Linux: `~/.copilot/mcp-config.json`  
Windows: `.copilot\mcp-config.json` inside your user folder (for example `C:\Users\YourName\.copilot\mcp-config.json`)

**~/.copilot/mcp-config.json**

```json
{
  "mcpServers": {
    "nftdata": {
      "type": "stdio",
      "command": "npx",
      "args": ["-y", "nftdata-mcp"],
      "env": {
        "EVM_PRIVATE_KEY": "YOUR_EVM_PRIVATE_KEY"
      },
      "tools": ["*"]
    }
  }
}
```

You can also add it from the UI: select the **Copilot** harness in a chat session, run **Chat: Open Customizations** from the Command Palette, open **MCP Servers**, choose **Add Server**, pick **Command (stdio)**, enter `npx -y nftdata-mcp`, and choose **Global** then **Copilot Global**. Then add `EVM_PRIVATE_KEY` in the server's environment settings.

To share a server with your team, VS Code supports a workspace-root `.mcp.json` in the same format. Never put the key in that file. Use a reference instead, `"EVM_PRIVATE_KEY": "${EVM_PRIVATE_KEY}"`, and set the variable in your own environment (VS Code's documentation notes that the braced form is required).

**Older VS Code setup: `.vscode/mcp.json` (deprecated Local harness)**

VS Code's documentation says this editor-managed format belongs to the deprecated Local harness, which is scheduled for removal in February 2027. Use the setup above for new configurations. If you still use it, this format asks for the key when the server first starts and stores it securely instead of writing it into the file:

**.vscode/mcp.json**

```json
{
  "inputs": [
    {
      "type": "promptString",
      "id": "evm-private-key",
      "description": "NFT Data wallet private key (dedicated wallet)",
      "password": true
    }
  ],
  "servers": {
    "nftdata": {
      "type": "stdio",
      "command": "npx",
      "args": ["-y", "nftdata-mcp"],
      "env": {
        "EVM_PRIVATE_KEY": "${input:evm-private-key}"
      }
    }
  }
}
```

**Restart and verify.** Save the file and reload the window (Command Palette, then **Developer: Reload Window**), or restart VS Code. Run **Chat: Open Customizations**, open **MCP Servers**, and confirm `nftdata` is listed and running. Then ask Copilot to use NFT Data and expand the tool call in the conversation to confirm it used `get_collection_data`. VS Code's documentation notes that a plausible answer without a tool call does not prove the connection.

Official guides: [Add MCP servers](https://code.visualstudio.com/docs/agent-customization/mcp-servers) and [MCP configuration reference](https://code.visualstudio.com/docs/agents/reference/mcp-configuration)

### Claude Code

Run this single command in your terminal. Everything after `--` is the command that starts the server. `--scope user` makes NFT Data available in all your projects and keeps the key in your private Claude Code configuration (`~/.claude.json`), not in a file you would commit.

**macOS, Linux, Windows PowerShell and cmd**

```bash
claude mcp add --scope user --env EVM_PRIVATE_KEY=YOUR_EVM_PRIVATE_KEY --transport stdio nftdata -- npx -y nftdata-mcp
```

Keep `--transport stdio` between `--env` and the server name: Claude Code's documentation warns that a server name placed directly after `--env` is read as another variable. Do not use `--scope project` for this command: it writes to a `.mcp.json` file that is meant to be committed and shared. (Without `--scope`, the server is stored privately but only loads in the project where you added it.) Typing the key into a command can leave it in your shell history, so clear that entry afterwards if the history is shared or backed up.

**Restart and verify.** Claude Code prints an `Added ...` line when the configuration is written. Run `claude mcp get nftdata` (or `claude mcp list`) and look for `Connected`. Then start a new session with `claude`, type `/mcp` to see the server and its tools, and ask Claude to use NFT Data.

**Windows.** The command is the same in PowerShell and cmd. Write it on one line, as above.

Official guide: [code.claude.com/docs/en/mcp](https://code.claude.com/docs/en/mcp)

### Cline

In the Cline panel, click the **MCP Servers** icon, open the **Configure** tab, and click **Configure MCP Servers**. This opens Cline's MCP settings JSON, where servers go under `mcpServers`. The Cline command-line tool keeps the same format in `~/.cline/data/settings/cline_mcp_settings.json` (in your user folder on Windows).

**cline_mcp_settings.json**

```json
{
  "mcpServers": {
    "nftdata": {
      "command": "npx",
      "args": ["-y", "nftdata-mcp"],
      "env": {
        "EVM_PRIVATE_KEY": "YOUR_EVM_PRIVATE_KEY"
      },
      "disabled": false,
      "autoApprove": []
    }
  }
}
```

Leave `autoApprove` empty so that you approve each paid request. Cline's documentation recommends limiting auto-approval to safe tools.

**Restart and verify.** Save the file. Cline's MCP settings let you restart a server, so use that, or reload your editor. Open **MCP Servers** and confirm that `nftdata` is enabled and shows `get_collection_data`, then ask Cline to use NFT Data.

Official guide: [docs.cline.bot/mcp/configuring-mcp-servers](https://docs.cline.bot/mcp/configuring-mcp-servers)

### Gemini CLI

Add the server to your user settings with one command. `-s user` matters: the default scope is `project`, which writes to a `.gemini/settings.json` file inside the project folder.

**macOS, Linux, Windows PowerShell and cmd**

```bash
gemini mcp add -s user -e EVM_PRIVATE_KEY=YOUR_EVM_PRIVATE_KEY nftdata npx -- -y nftdata-mcp
```

Or edit the user settings file yourself, `~/.gemini/settings.json` (the `.gemini` folder in your user folder on Windows), and add:

**~/.gemini/settings.json**

```json
{
  "mcpServers": {
    "nftdata": {
      "command": "npx",
      "args": ["-y", "nftdata-mcp"],
      "env": {
        "EVM_PRIVATE_KEY": "YOUR_EVM_PRIVATE_KEY"
      }
    }
  }
}
```

Gemini CLI removes variables whose names look sensitive (such as ones containing `KEY`) from the environment it passes on, but it does pass variables that you list in a server's `env` block, so keep `EVM_PRIVATE_KEY` there. To keep the key out of the file, set `"EVM_PRIVATE_KEY": "$EVM_PRIVATE_KEY"` and define that variable in your own shell (on Windows, `%EVM_PRIVATE_KEY%` also works).

**Restart and verify.** Start a new `gemini` session. Run `gemini mcp list` in your shell, or type `/mcp` inside Gemini CLI, and check that `nftdata` shows `CONNECTED` with `get_collection_data` listed.

Official guide: [Gemini CLI: MCP servers](https://github.com/google-gemini/gemini-cli/blob/main/docs/tools/mcp-server.md)

### OpenAI Codex

Codex stores MCP servers in `~/.codex/config.toml` (the `.codex` folder in your user folder on Windows). The Codex CLI, the IDE extension and the ChatGPT desktop app share this file. Add the server with one command:

**macOS, Linux, Windows PowerShell and cmd**

```bash
codex mcp add nftdata --env EVM_PRIVATE_KEY=YOUR_EVM_PRIVATE_KEY -- npx -y nftdata-mcp
```

Or add this table to `config.toml` yourself:

**~/.codex/config.toml**

```toml
[mcp_servers.nftdata]
command = "npx"
args = ["-y", "nftdata-mcp"]

[mcp_servers.nftdata.env]
EVM_PRIVATE_KEY = "YOUR_EVM_PRIVATE_KEY"
```

Codex can also scope servers to a project with `.codex/config.toml`. Do not put the key in a project file that is shared or committed. To keep the key out of any file, use `env_vars = ["EVM_PRIVATE_KEY"]` instead of the `env` table. That forwards the variable from your own environment.

**Restart and verify.** Start a new Codex session (restart the IDE extension or desktop app if you use those). Run `codex mcp list` in your shell, or type `/mcp` in the Codex terminal interface, and confirm that `nftdata` is listed. Codex waits 10 seconds for a server to start by default; the first run of `npx` downloads the package, so if it times out, try again or raise `startup_timeout_sec` for the server.

Official guide: [developers.openai.com/codex/mcp](https://developers.openai.com/codex/mcp)

### Zed

Zed calls MCP servers **context servers**. Open your settings file with the `zed: open settings file` action in the Command Palette (this works the same on macOS, Linux and Windows) and add the following. If a `context_servers` block already exists, add the `nftdata` entry inside it.

**Zed settings.json**

```json
{
  "context_servers": {
    "nftdata": {
      "command": "npx",
      "args": ["-y", "nftdata-mcp"],
      "env": {
        "EVM_PRIVATE_KEY": "YOUR_EVM_PRIVATE_KEY"
      }
    }
  }
}
```

You can also use **Settings, AI, MCP Servers**, then **Add Server** and **Add Local Server**, which writes the same entry for you.

**Restart and verify.** Save the file. If the server does not start, restart Zed. In **Settings, AI, MCP Servers**, the dot next to `nftdata` should be green and its tooltip should say “Server is active”. Then open the Agent Panel and ask it to use NFT Data by name. Zed's documentation notes that naming the server helps the model pick its tools.

Official guide: [zed.dev/docs/ai/mcp](https://zed.dev/docs/ai/mcp)

### Other MCP clients

The list above is not exhaustive. Any other application, assistant, or agent that supports standard MCP stdio connections works the same way: launch `npx` with the arguments `-y nftdata-mcp` and pass `EVM_PRIVATE_KEY` in the process environment. Clients that only accept remote HTTP MCP URLs cannot connect to this server.

In short, every client needs the same three things: the command `npx`, the arguments `-y` and `nftdata-mcp`, and the environment variable `EVM_PRIVATE_KEY`. Look in your client's MCP documentation for where those three values go. To pay with MPP instead of x402, add `NFTDATA_PAYMENT_PROTOCOL=mpp` next to `EVM_PRIVATE_KEY` in the same place.

## Test with MCP Inspector

The [MCP Inspector](https://modelcontextprotocol.io/docs/tools/inspector) is the reference developer tool for testing MCP servers. It is not an AI assistant: it lets you start the server yourself and confirm that its tools are available, without involving a model. Use it to check your setup before (or instead of) configuring an AI client. It runs through `npx` and has its own Node.js requirement, so check the Inspector's documentation if it refuses to start.

**Option 1: browser interface**

1. Start the Inspector with no target. It prints a URL and opens it in your browser:

   ```bash
   npx @modelcontextprotocol/inspector
   ```
2. On the **Servers** screen, add a new stdio server with these values (field labels can differ slightly between Inspector versions):

   |  |  |
   | --- | --- |
   | Command | `npx` |
   | Arguments | `-y nftdata-mcp` |
   | Environment | `EVM_PRIVATE_KEY` = your dedicated wallet's private key |
3. Connect to the server. Its connection state should change to connected.
4. Open the **Tools** tab. `get_collection_data` should be listed, with its input schema shown as a form. A server that shows no tools did not start correctly: open the **Console** tab to read the server's error output.

**Option 2: command line check**

Save a file named `nftdata-inspector.json` in a private folder that is **not** inside a repository, then ask the Inspector to list the server's tools:

**nftdata-inspector.json**

```json
{
  "mcpServers": {
    "nftdata": {
      "command": "npx",
      "args": ["-y", "nftdata-mcp"],
      "env": {
        "EVM_PRIVATE_KEY": "YOUR_EVM_PRIVATE_KEY"
      }
    }
  }
}
```

```bash
npx @modelcontextprotocol/inspector --cli --config ./nftdata-inspector.json --server nftdata --method tools/list
```

The output should include a tool named `get_collection_data`. Listing tools does not look up a collection, so it does not make a paid request. Only an actual call to `get_collection_data` does, at $0.002 USDC for a non-cached result.

The Inspector keeps stdio environment values in your operating system's keychain when one is available, and otherwise in a local file in your home folder. Use only your dedicated wallet's key here, and delete `nftdata-inspector.json` when you are done testing.

## Your first query

1. **Confirm NFT Data is connected.** Restart your AI client if you have not already, then check that `nftdata` is listed as connected with the `get_collection_data` tool, as described in your client's section above.
2. **Ask the assistant to use NFT Data.** Open a new conversation and name the server explicitly, so the assistant picks the right one when several MCP servers are configured:

   ```
   Use the NFT Data MCP server
   ```
3. **Call `get_collection_data` with a collection slug.** A slug is the last part of an OpenSea collection address, for example `azuki` in `opensea.io/collection/azuki`. When the assistant asks for a slug, enter an existing OpenSea collection slug, for example:

   ```
   azuki
   ```

   This is just an example. You can use the slug of any OpenSea collection. You can also ask in one message:

   ```
   Use the NFT Data MCP server to get_collection_data for azuki
   ```

   The tool receives `{ "collection": "azuki" }` and returns the fields listed in [Available data](https://www.nftdata.app/docs/mcp#data).
4. **Understand the cost.** Each successful non-cached request costs **$0.002 USDC**, paid automatically from your dedicated wallet on Base mainnet. Repeating the same slug within five minutes is served from the cache and is free. Your client may ask you to approve the tool call first; that is normal.
5. Continue with natural follow-up questions. If the NFT Data server is not selected, ask the assistant explicitly to use it.

## Configuration

| Variable |  | Default | Description |
| --- | --- | --- | --- |
| `EVM_PRIVATE_KEY` | required | - | Private key of the dedicated wallet that pays for calls. Must be `0x` followed by exactly 64 hexadecimal characters. |
| `NFTDATA_MAX_REQUESTS` | optional | `100` | Maximum signed payments per session. Integer 1-1000; any value outside this range stops startup with an error. |
| `NFTDATA_PAYMENT_PROTOCOL` | optional | `x402` | Payment protocol: `x402` or `mpp`. Unset or empty selects x402; any other value stops startup with an error. Chosen once at startup. |
| `NFTDATA_TIMEOUT_MS` | optional | `15000` | Request timeout in milliseconds. Range: 1000-60000. |
| `NFTDATA_URL` | optional | `https://www.nftdata.app/api/get-collection-data` | API endpoint. Only the official NFT Data endpoint is accepted; any other value stops startup. |

## Available data

The `get_collection_data` tool returns the following fields for any OpenSea collection. Not every field is guaranteed to be populated for every collection.

| Field | Description |
| --- | --- |
| `name` | Collection display name |
| `slug` | OpenSea collection slug |
| `contracts` | Array of contract objects, each with `address` and `chain` |
| `floor_price` | Current floor price (numeric) |
| `floor_price_currency` | Currency of the floor price (e.g. `ETH`, `USDC`) |
| `one_day_sales` | Sales count in the last 24 hours |
| `one_day_volume` | Trade volume in the last 24 hours |
| `one_day_volume_currency` | Currency of the 24h volume |
| `seven_day_sales` | Sales count in the last 7 days |
| `seven_day_volume` | Trade volume in the last 7 days |
| `seven_day_volume_currency` | Currency of the 7d volume |
| `thirty_day_sales` | Sales count in the last 30 days |
| `thirty_day_volume` | Trade volume in the last 30 days |
| `thirty_day_volume_currency` | Currency of the 30d volume |
| `total_sales` | All-time sales count |
| `total_volume` | All-time trade volume |
| `total_volume_currency` | Currency of the all-time volume |
| `num_owners` | Number of unique owners |
| `total_supply` | Total token supply |
| `created_date` | Collection creation date (ISO 8601 date string) |

## Example: Azuki

The following values are from a specific historical query. Market data changes continuously; these are not current live data.

**Collection**

|  |  |
| --- | --- |
| Name | Azuki |
| Slug | `azuki` |
| Chain | Ethereum |
| Contract | `0xed5af388653567af2f388e6224dc7c4b3241c544` |
| Created | January 12, 2022 |
| Total supply | 10,000 |
| Unique owners | 4,394 |
| Floor price | 0.4933 ETH |

**Market activity**

| Period | Sales | Volume |
| --- | --- | --- |
| 24 hours | 21 | 10.15 ETH |
| 7 days | 163 | 96.68 ETH |
| 30 days | 471 | 325.72 ETH |
| Lifetime | 93,156 | 831,992.65 ETH |

**Tool request**

```json
{ "collection": "azuki" }
```

**Payment**

|  |  |
| --- | --- |
| Cost | $0.002 USDC |
| Protocol | x402 on Base mainnet |
| Transaction | [0x4fb3...580f8](https://basescan.org/tx/0x4fb35acc31a9f6841647ca2533a7f9ac7113f54364e979b8de4786bf1de580f8) |

**Full raw JSON response**

```json
{
  "name": "Azuki",
  "slug": "azuki",
  "contracts": [
    {
      "address": "0xed5af388653567af2f388e6224dc7c4b3241c544",
      "chain": "ethereum"
    }
  ],
  "floor_price": 0.49328599,
  "floor_price_currency": "ETH",
  "one_day_sales": 21,
  "one_day_volume": 10.150091000000002,
  "seven_day_sales": 163,
  "seven_day_volume": 96.67526161112121,
  "thirty_day_sales": 471,
  "thirty_day_volume": 325.72023569476767,
  "total_sales": 93156,
  "total_volume": 831992.6461159982,
  "num_owners": 4394,
  "total_supply": 10000,
  "created_date": "2022-01-12",
  "one_day_volume_currency": "ETH",
  "seven_day_volume_currency": "ETH",
  "thirty_day_volume_currency": "ETH",
  "total_volume_currency": "ETH"
}
```

Claude can present the same underlying data as a summary, table, comparison, or detailed report without changing the source values. Ask Claude for the format you prefer.

## Payments: x402 and MPP

> **Base mainnet only.** This MCP server pays on Base mainnet exclusively, with USDC, using either x402 v2 (default) or MPP (`evm/charge`). Solana payments are not supported by the MCP server. The NFT Data website and API additionally accept x402 on Solana, but that does not apply to this MCP server.

**Payment protocols**

| Protocol | How it is selected |
| --- | --- |
| x402 v2 | Default. Used when `NFTDATA_PAYMENT_PROTOCOL` is unset or empty. |
| MPP evm/charge | Set `NFTDATA_PAYMENT_PROTOCOL=mpp` in the MCP server environment. |

- **One protocol per run.** The protocol is selected once at server startup. The server never falls back from one protocol to the other and never switches during a run. If the API does not offer an acceptable payment in the selected protocol, nothing is signed and the call fails.
- Only `x402` and `mpp` are accepted. Any other value (for example `auto` or `x402,mpp`) stops startup with an error.
- Both protocols use the same dedicated EVM wallet (`EVM_PRIVATE_KEY`) and the same USDC balance on Base mainnet.
- Price: **$0.002 USDC** per successful non-cached request in both protocols. Cache hits are free.

**x402 v2 (default).** Each request is paid automatically. The payment flow:

1. The server sends the API request.
2. The API responds with **HTTP 402** and a payment challenge.
3. Before signing, the server validates the challenge:

   - Scheme: `exact`
   - Network: Base mainnet (`eip155:8453`)
   - USDC contract: `0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913`
   - Amount: exactly `2000` atomic units ($0.002)
   - Recipient: `0x344143199642e87320785823c20c2df107d17534`
4. If all values match, the wallet signs and submits the payment.
5. The API returns the collection data and an on-chain transaction hash.

**MPP mode.** To pay with MPP (EVM charge, USDC on Base mainnet) instead of x402, add `NFTDATA_PAYMENT_PROTOCOL` to the `env` block of your MCP server configuration:

**env block**

```json
"env": {
  "EVM_PRIVATE_KEY": "YOUR_EVM_PRIVATE_KEY",
  "NFTDATA_PAYMENT_PROTOCOL": "mpp"
}
```

- The same checks apply before signing: Base mainnet, USDC, exactly `2000` atomic units ($0.002), and the official recipient. Payment splits are refused.
- At most one payment credential is signed per tool call. A repeated 402 after payment is not retried.
- The spend limit, the 5-minute cache, and de-duplication of concurrent identical calls work the same way in both modes.

Successful non-cached responses include a transaction hash and a BaseScan verification link. Cache hits (results served from the 5-minute per-slug cache) are free and do not include a new hash.

**Data network vs. payment network**

| Network type | Details |
| --- | --- |
| Data network | The blockchain where the NFT collection lives. The API covers 30 blockchain networks including Ethereum, Base, Ink, Arc, HyperEVM, Robinhood Chain, and Solana. Querying a Solana collection still pays on Base. |
| Payment network | Always Base mainnet (USDC, via x402 or MPP), regardless of which chain the queried collection is on. Solana payments are not supported by the MCP server. |

## Security

- **Use a dedicated wallet.** Fund it with only a small USDC balance on Base mainnet. Never use a primary wallet or one holding significant funds.
- **Protect `EVM_PRIVATE_KEY`.** Store it only in your MCP client's configuration on your own machine, in a user-level file rather than a project file that could be shared. Never share it, paste it into chat, or commit it to version control.
- **Challenge validation.** In both x402 and MPP modes, the server validates the recipient address, token, network, scheme or method, and exact amount before signing any payment. Mismatched challenges are rejected.
- **Verify on BaseScan.** Every successful non-cached response includes a transaction hash. Verify at [basescan.org](https://basescan.org).

## Behavior

- Sends `POST /api/get-collection-data` with body `{"collection": "<slug>"}`. The slug is trimmed and lowercased, then must match `^[a-z0-9][a-z0-9_-]*$` (max 100 characters); invalid slugs are rejected without making a payment.
- Every signed payment counts against the session limit (`NFTDATA_MAX_REQUESTS`), including payments for requests that later fail or time out.
- The payment protocol (x402 by default, or MPP when `NFTDATA_PAYMENT_PROTOCOL=mpp`) is chosen once at startup. There is no fallback or protocol switching during a run.
- No automatic retries. Each tool call makes at most one payment attempt.
- Successful results are cached for five minutes per slug. Concurrent identical calls share a single in-flight request. Cache hits are free and do not include a transaction hash.
- Generic errors are returned for invalid slug (`400`), collection not found (`404`), rate limit (`429` with retry delay), timeout, and other failures. Server and payment details are not exposed to the MCP client.

## Troubleshooting

- **Server does not appear in your client.** Verify the config file path or command for your client (see [Connect your AI client](https://www.nftdata.app/docs/mcp#clients)), check for JSON or TOML syntax errors, and fully restart the client. For Claude Desktop, quit the app completely and reopen it.
- **`EVM_PRIVATE_KEY` is missing or malformed.** The key must be `0x` followed by exactly 64 hexadecimal characters. Check for extra whitespace or a missing `0x` prefix.
- **Server fails at startup after setting `NFTDATA_PAYMENT_PROTOCOL`.** Only `x402` or `mpp` are accepted, or leave it unset or empty for x402. Values such as `auto` or `x402,mpp` stop startup with an error.
- **Request limit reached.** The session has reached `NFTDATA_MAX_REQUESTS`. Restart your MCP client to reset the counter, or increase the limit by setting a higher value in the server's `env` configuration.
- **Request timed out.** A payment may have been signed before the timeout occurred. The server does not retry automatically.
- **SDK import failures after an update.** The x402 SDK changes frequently. Check the [x402 docs](https://docs.x402.org/) and the [nftdata-mcp changelog](https://github.com/Nomad07/nftdata-mcp/releases) for the latest compatible version.

## Run from source (optional)

Clone the repository and install dependencies:

```bash
npm install
```

Set `EVM_PRIVATE_KEY` for the current shell session only, then start:

**macOS / Linux**

```bash
export EVM_PRIVATE_KEY=0x...
npm start
```

**Windows PowerShell**

```powershell
$env:EVM_PRIVATE_KEY = "0x..."
npm start
```

**Windows cmd**

```bat
set EVM_PRIVATE_KEY=0x...
npm start
```

To use a local checkout with Claude Desktop, set `"command": "npx"` and `"args": ["tsx", "/absolute/path/to/nftdata-mcp/server.ts"]` in the config.

Build and test:

```bash
npm run build   # compiles TypeScript to dist/
npm test        # offline unit tests, no network calls and no payments
```

## Links

- **NFT Data:** [https://www.nftdata.app/](https://www.nftdata.app/)
- **API Docs:** [/docs](https://www.nftdata.app/docs)
- **OpenAPI spec:** [/openapi.json](https://www.nftdata.app/openapi.json)
- **nftdata-mcp on npm:** [https://www.npmjs.com/package/nftdata-mcp](https://www.npmjs.com/package/nftdata-mcp)
- **nftdata-mcp on GitHub:** [https://github.com/Nomad07/nftdata-mcp](https://github.com/Nomad07/nftdata-mcp)
- **MCP Registry:** [https://registry.modelcontextprotocol.io/?q=nftdata](https://registry.modelcontextprotocol.io/?q=nftdata)
- **Changelog:** [https://github.com/Nomad07/nftdata-mcp/releases](https://github.com/Nomad07/nftdata-mcp/releases)
- **x402 docs:** [https://docs.x402.org/](https://docs.x402.org/)
- **MPP docs:** [https://mpp.dev/](https://mpp.dev/)
- **BaseScan:** [https://basescan.org/](https://basescan.org/)
