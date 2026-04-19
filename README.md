# 🧩 Pokemon MCP Server Demo

This is a simple MCP (Model Context Protocol) server that connects to the [PokéAPI](https://pokeapi.co/) and exposes tools that an LLM can use to fetch Pokémon data, list popular Pokémon, and build a tournament squad.

It uses the [FastMCP](https://github.com/chain-ml/model-context-protocol) library and `httpx` to fetch live Pokémon info via a standardized protocol that works seamlessly with LLMs and AI agents.

## 🚀 Features

- Get detailed info about any Pokémon
- Create a powerful tournament squad
- List popular Pokémon picks

## 📦 Requirements

- Python 3.12+
- Node.js (for some LLM hosts that require it)
- `httpx`
- `mcp` (Model Context Protocol library)

## ⚙️ Installation

```bash
# Clone the repo


# Create a virtual environment
python -m venv venv
.\venv\Scripts\Activate  # On Windows
# source venv/bin/activate  # On macOS/Linux

# Install dependencies
pip install httpx "mcp[cli]"
```
## ⚙️ Quick Start Using `uv`

If you prefer using `uv`, follow these steps:

```bash
# Create a new directory for our project
uv init pokemon
cd pokemon

# Create virtual environment and activate it
uv venv
.venv\Scripts\activate  # On Windows
# source .venv/bin/activate  # On macOS/Linux

# Install dependencies
uv add mcp[cli] httpx

# Create our server file (optional, poke.py is present)
new-item pokemon.py  # On PowerShell

# Run the file
npx @modelcontextprotocol/inspector uv run poke.py  

# Install MCP for connecting to claude
mcp install dev 

## If error is coming, manually edit the claude_desktop_config.json

My system path (Windows): 
C:\Users\<PCName>\AppData\Local\Packages\Claude_pzsehdhds\LocalCache\Roaming\Claude

## Locate Config File: Manually create or edit the config file:
macOS: ~/Library/Application Support/Claude/claude_desktop_config.json
Windows: %APPDATA%\Claude\claude_desktop_config.json
Validate JSON Syntax: Ensure the JSON in your config file is properly formatted.
Restart App: Completely close and restart the Claude Desktop app for changes to take effect.

```

Credits to original repo: https://github.com/Sachin-crypto/Pokemon-MCP-Server (2minutesPy)