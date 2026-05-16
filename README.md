# 🌤️ Weather Israel MCP Agent

A conversational AI agent that fetches real-time weather data from an **Israeli weather site** using the [Model Context Protocol (MCP)](https://modelcontextprotocol.io/), [Playwright](https://playwright.dev/) for web scraping, and [Groq](https://groq.com/) as the LLM backend.

---

## 📁 Project Structure

```
.
├── host.py              # Main agent loop — orchestrates tools and Groq LLM
├── client.py            # Generic MCP client (connects to any MCP server via stdio)
├── weather_Israel.py    # MCP server: Israeli weather via browser scraping (Playwright)
├── .env                 # Environment variables (GROQ_API_KEY)
├── pyproject.toml       # Project dependencies and metadata
└── README.md            # This file
```

---

## ⚙️ How It Works

```
User Query
    │
    ▼
ChatHost (host.py)
    │   uses Groq LLM (llama-3.3-70b-versatile)
    │   discovers tools from all MCP servers
    │
    └──► MCPClient → weather_israel.py   (Playwright browser sc``

1. **`ChatHost`** starts an `MCPClient` instance that connects to the weather server.
2. The `MCPClient` launches the server script as a subprocess and communicates via **stdio** (MCP standard transport).
3. Available tools are collected from the server and exposed to the Groq LLM.
4. The LLM decides which tool(s) to call based on the user's query.
5. Tool results are fed back to the LLM, which produces the final answer.

---

## 🚀 Getting Started

### 1. Prerequisites

- Python 3.11+
- A [Groq API key](https://console.groq.com/)

### 2. Install dependencies

```bash
pip install mcp playwright groq python-dotenv httpx
playwright install chromium
```

### 3. Configure environment

Create a `.env` file in the project root:

```env
GROQ_API_KEY=your_groq_api_key_here
```

### 4. Run the agent

```bash
python host.py
```

You'll see the connected tools printed, then an interactive prompt:

```
Connected to server with tools: ['open_weather_forecast_israel', 'enter_weather_forecast_city_israel', 'select_weather_forecast_city_israel', 'extract_weather_data_israel']

MCP Client Started!
Type your queries or 'quit' to exit.

Query:
```

---

## 🛠️ Available Tools

### 🇮🇱 Israel Weather (`weather_israel.py`)

Uses **Playwright** to scrape [weather2day.co.il](https://www.weather2day.co.il/forecast). Must be run in sequence:

| Step | Tool | Description |
|------|------|-------------|
| 1 | `open_weather_forecast_israel` | Opens browser and loads the forecast page |
| 2 | `enter_weather_forecast_city_israel` | Types city name into the search field |
| 3 | `select_weather_forecast_city_israel` | Selects city from autocomplete dropdown |
| 4 | `extract_weather_data_israel` | Scrapes and returns the forecast text |

> **Note:** The Israel server opens a visible Chromium browser window (`headless=False`). This is intentional for debugging; set `headless=True` in `weather_israel.py` to suppress it.

---

## 💬 Example Queries

### Israeli weather
```
Query: What is the weather forecast in Tel Aviv?

Query: Is it going to rain in Haifa tomorrow?

Query: What's the weather like in Jerusalem?
```

---

## 🔧 Extending the Agent

To add a new data source, create a new MCP server file and register it in `host.py`:

```python
self.mcp_clients = [
    MCPClient("./weather_Israel.py"),
    MCPClient("./your_new_server.py"),  # ← add here
]
```

Tool names are automatically namespaced as `<server_name>__<tool_name>` to avoid conflicts.

---

## 📝 Notes

- The Israeli weather scraper depends on the structure of `weather2day.co.il` and may break if the site changes.
- The agent uses Groq's `llama-3.3-70b-versatile` model. You can swap this for any model supported by Groq in `host.py`.
- For detailed information about MCP, visit [modelcontextprotocol.io](https://modelcontextprotocol.io/).

---

## 📄 License

MIT License - Feel free to use, modify, and distribute this project.
