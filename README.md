# FirmwareIndex MCP server

A free, public [Model Context Protocol](https://modelcontextprotocol.io/) server for Samsung Galaxy firmware: the newest build per model and region, build history, and how long security updates will last. It is hosted by [FirmwareIndex.com](https://firmwareindex.com/). There is nothing to install.

- **URL:** `https://firmwareindex.com/mcp`
- **Transport:** Streamable HTTP (stateless)
- **Authentication:** none
- **Limit:** 60 calls per minute and 2,000 per day per IP address
- **Registry:** `com.firmwareindex/samsung-firmware` in the [official MCP Registry](https://registry.modelcontextprotocol.io/)
- **Documentation:** https://firmwareindex.com/mcp/

This repository holds the documentation and manifests. The server itself runs on firmwareindex.com and its source code is not published here.

## Tools

All tools are read-only (`readOnlyHint: true`).

| Tool | What it does |
|---|---|
| `find_model` | Finds Galaxy phones, tablets and watches by name or partial model number |
| `get_model` | Newest build of a model with date, Android version, security patch level and bootloader revision, plus the promised end of security support |
| `latest_in_region` | Newest build in one region (CSC), and whether that region already has the newest build of the model |
| `list_regions` | Region (CSC) codes with country or carrier name, optionally only those of one model |
| `build_history` | All builds of a model, newest first, with filters for date and update type |
| `list_models` | Models by device type and state of security support |
| `support_end` | When the promised security updates of a model end |
| `identify_build` | Finds the model for a build number and checks whether it is the newest build |

## Connect

**Claude:** Settings → Connectors → Add custom connector. Use the URL `https://firmwareindex.com/mcp`.

**Claude Code:**

```
claude mcp add --transport http firmwareindex https://firmwareindex.com/mcp
```

**Other clients:**

```json
{
  "mcpServers": {
    "firmwareindex": { "type": "http", "url": "https://firmwareindex.com/mcp" }
  }
}
```

## Example questions

- Is my Galaxy S24 Ultra (SM-S928B) on the newest firmware? My build is S928BXXS6EZK1.
- Has the newest update for the SM-A556B reached the EUX region yet?
- Until when does the Galaxy A54 get security updates?
- Which Samsung tablets still get security updates?

## Data

Builds, dates and regions come from Samsung's public update servers and are checked daily. Security patch levels come from Samsung's release notes and are missing where those do not state one. The data is free to reuse under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The [methodology page](https://firmwareindex.com/methodology/) explains what the dates mean and what the data cannot tell you. The same data is available as [JSON and CSV](https://firmwareindex.com/open-data/).

The server does not provide firmware files and cannot change anything on a device.

## Files

- `server.json`: entry in the official MCP Registry
- `lhm.plugin.json`: LobeHub manifest

## Contact

contact@firmwareindex.com · [Privacy policy](https://firmwareindex.com/privacy/)

Operated by Looks Einkaufs & Verwaltungs GmbH, Wangen im Allgäu, Germany. FirmwareIndex is independent and not affiliated with or endorsed by Samsung. Samsung and Galaxy are trademarks of Samsung Electronics Co., Ltd.
