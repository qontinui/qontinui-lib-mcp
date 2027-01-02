# Qontinui MCP Server (Python)

MCP server for the [`qontinui`](https://github.com/qontinui/qontinui) library: it lets an AI agent search the library's action catalogue, validate and generate workflows, and (when the library is installed) run them against a screen.

Qontinui is a **software factory**: AI agents develop software autonomously and in parallel against a digital twin of the software-development process, governed by served policy, gates and evidence. It started as model-based GUI automation, and `qontinui` is the one repo that still does GUI automation. This server exposes that origin capability to agents; it is not the factory's control surface (see [`qontinui-mcp`](https://github.com/qontinui/qontinui-mcp) for the runner).

## Features

### Knowledge Tools
- **search_nodes** - Search for action nodes using natural language
- **search_workflows** - Search for workflow templates
- **get_nodes_by_category** - Filter nodes by category
- **get_nodes_by_action_type** - Filter by action type (CLICK, FIND, TYPE, etc.)
- **list_categories** - List all available categories
- **get_action_details** - Get detailed node information

### Workflow Tools
- **validate_workflow** - Validate workflow structure with cycle detection
- **create_workflow** - Create workflow from action steps
- **generate_workflow** - Generate workflow from natural language description

### Expectation Tools
- **validate_expectations** - Validate a workflow expectations configuration (success criteria, checkpoints, OCR assertions); see [docs/expectations-schema.md](docs/expectations-schema.md)
- **evaluate_expectations** - Evaluate expectations against execution results
- **evaluate_checkpoint** - Evaluate a single checkpoint
- **capture_checkpoint** - Capture a screenshot, run OCR and evaluate the checkpoint in one call

### Event Tools
- **search_events** - Search recorded events (needs the optional `events` extra: `poetry install -E events`)

### Execution Tools (requires qontinui library)
- **run_automation** - Execute automation scripts
- **capture_screenshot** - Capture current screen
- **assert_state_visible** - Assert visual state is on screen
- **wait_for_state** - Wait until state appears
- **compare_screenshots** - Visual diff between images
- **is_execution_available** - Check if execution is available

## Installation

Needs Python 3.12 or later and Poetry 2.4 or later. Poetry 2.0 to 2.3 refuses the project. Poetry 1.x does not check, so run `poetry --version` first.

```bash
cd qontinui-lib-mcp
poetry install
```

## Usage

### Run the MCP server

```bash
poetry run qontinui-mcp
```

### Configure with Claude Desktop

Add to `~/.config/claude/claude_desktop_config.json` (Linux) or equivalent:

```json
{
  "mcpServers": {
    "qontinui": {
      "command": "poetry",
      "args": ["run", "qontinui-mcp"],
      "cwd": "/path/to/qontinui-lib-mcp"
    }
  }
}
```

Or using the installed script. `poetry env info --path` prints the environment directory; on Windows the script is in `Scripts` instead of `bin`:

```json
{
  "mcpServers": {
    "qontinui": {
      "command": "/path/to/environment/bin/qontinui-mcp"
    }
  }
}
```

## Development

```bash
# Install dependencies
poetry install

# Run in development
poetry run python -m qontinui_mcp.server

# Format + lint
poetry run ruff format .
poetry run ruff check .
poetry run mypy src/
```

`poetry lock` skips any release less than 14 days old. `poetry.toml` sets this, and says how to exempt a package for a newer security fix.

## Architecture

```
qontinui-lib-mcp/
├── src/qontinui_mcp/
│   ├── __init__.py
│   ├── server.py           # MCP server implementation
│   ├── database/
│   │   ├── __init__.py
│   │   ├── schema.sql      # SQLite + FTS5 schema
│   │   ├── loader.py       # DB initialization
│   │   └── search.py       # FTS5 search functions
│   ├── tools/
│   │   ├── __init__.py
│   │   ├── generator.py    # Workflow generation
│   │   ├── execution.py    # Automation execution
│   │   ├── expectations.py # Expectations evaluation
│   │   ├── ocr.py          # OCR text extraction for checkpoints
│   │   └── events.py       # Recorded event search
│   ├── types/
│   │   ├── __init__.py
│   │   └── models.py       # Pydantic models
│   └── utils/
│       ├── __init__.py
│       └── validation.py   # Workflow validation
├── pyproject.toml
└── README.md
```

## Action Types Supported

### Basic Actions
- FIND, CLICK, DOUBLE_CLICK, RIGHT_CLICK, MIDDLE_CLICK
- DEFINE, TYPE, MOVE, HOVER
- VANISH, WAIT_VANISH, HIGHLIGHT
- SCROLL_MOUSE_WHEEL, SCROLL_UP, SCROLL_DOWN
- MOUSE_DOWN, MOUSE_UP, KEY_DOWN, KEY_UP
- CLASSIFY

### Composite Actions
- CLICK_UNTIL, DRAG, RUN_PROCESS

## Database

The server uses SQLite with FTS5 for full-text search:
- Location: `~/.qontinui/mcp/qontinui.db`
- Auto-created on first run
- Supports fuzzy search with ranking

## License

Licensed under the GNU Affero General Public License v3.0 or later (AGPL-3.0-or-later). See [LICENSE](LICENSE) for full terms.
