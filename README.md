# 🌐 DNS Monitoring Agent with MCP

An intelligent AI-powered DNS domain monitoring system that lets you track **ANY domain in the world** - whether you own it or not. Perfect for monitoring your own domains, tracking competitor registrations, and getting alerted when valuable domains are about to expire. Built with Model Context Protocol (MCP), OpenAI Agents, and a beautiful Gradio interface.

> **💡 Key Insight:** You can track and monitor ANY domain on the internet - not just domains you own! Get competitive intelligence, identify acquisition opportunities, and never miss when a valuable domain is about to expire.

## 🎯 Why Track Any Domain?

**You don't need to own a domain to track it!** This tool is perfect for:

- 🏢 **Competitor Intelligence**: Monitor when competitor domains are expiring to identify potential acquisition opportunities
- 💎 **Domain Investment**: Track premium domains and get notified when they're about to expire
- 🔒 **Brand Protection**: Monitor domains similar to your brand and act fast when they become available
- 📈 **Market Research**: Keep tabs on industry players and their domain portfolios
- 🎯 **Acquisition Strategy**: Build a watchlist of domains you want to acquire and get alerted before they expire

## ✨ Features

- 🌍 **Track Any Domain Worldwide**: Monitor ANY domain on the internet - ownership not required!
  - Track your own domains
  - Monitor competitor domains
  - Watch premium domains for acquisition opportunities
  - Build a watchlist of domains you're interested in

- 🔍 **Comprehensive Domain Intelligence**: Get complete DNS information for any domain:
  - Domain registrar
  - Creation date
  - Expiration date (know exactly when it expires!)
  - Name servers
  
- 💾 **Automatic Tracking Database**: Automatically save domain information to a local SQLite database
  - Build your domain watchlist
  - Track unlimited domains
  - Historical tracking data

- ⏰ **Smart Expiration Monitoring**: Get notified about domains expiring within 3 months with urgency-based prioritization:
  - 🔴 Critical: < 7 days (act now!)
  - 🟡 Warning: < 30 days (prepare to acquire)
  - 🟢 Notice: < 90 days (start planning)

- 🤖 **AI-Powered Agent**: Natural language interface powered by GPT-4o-mini that understands your queries
  - "When does competitor-domain.com expire?"
  - "Track all domains from my competitors"
  - "Show me domains expiring this month"

- 📊 **Portfolio Management**: View and manage your entire domain watchlist (owned or tracked)

- 🔔 **Automated Push Notifications**: Never miss an opportunity - get alerts for:
  - Your domains about to expire
  - Competitor domains becoming available
  - Premium domains up for grabs

- 🖥️ **Beautiful UI**: Modern Gradio-based chat interface for seamless interaction

## 🔍 How It Works: Track ANY Domain

This tool leverages **public WHOIS data** to look up information about any registered domain on the internet. You don't need to own or have special access to a domain to track it - all information comes from publicly available domain registration databases.

### What You Can Do:

1. **Look Up Any Domain**: Enter any domain name (e.g., `competitor.com`) and instantly get:
   - When it was registered
   - When it expires
   - Who the registrar is
   - What nameservers it uses

2. **Add to Watchlist**: Save any domain to your tracking database - build a watchlist of:
   - Your own domains
   - Competitor domains
   - Domains you want to acquire
   - Brand protection targets

3. **Get Expiration Alerts**: Receive automated notifications when tracked domains are approaching expiration:
   - Your domains (so you don't lose them)
   - Competitor domains (so you can make acquisition offers)
   - Premium domains (so you can register them when available)

### Example Workflow:

```bash
1. Look up: "Check when competitor-domain.com expires"
   → Agent finds: "Expires on March 15, 2026"

2. Track it: "Add this to my watchlist"
   → Agent saves: Domain added to tracking database

3. Get alerted: (90 days before expiration)
   → Notification: "competitor-domain.com expires in 90 days!"

4. Take action: Contact owner, prepare to register, or make an offer
```

> **Note**: This tool uses publicly available WHOIS data. All information retrieved is legally accessible to anyone. However, always respect intellectual property rights and use this tool ethically.

## 🏗️ Architecture

This project leverages the **Model Context Protocol (MCP)** to create a modular, extensible system:

- **MCP Servers**: 
  - `dns_server.py` - Handles DNS lookup and database operations
  - `push_server.py` - Manages notification delivery
  
- **AI Agent**: `dns_agent.py` - Orchestrates tools and provides natural language interaction

- **User Interface**: `user_interface.py` - Gradio-based chat interface

- **Core Logic**: `dns_lookup.py` - DNS API integration and database management

- **Monitoring**: `monitor_dns.py` - Automated monitoring agent

## 📋 Prerequisites

- Python 3.11 or higher
- [uv](https://github.com/astral-sh/uv) - Fast Python package installer
- API Ninjas API key (for DNS lookups) - Get it at [api-ninjas.com](https://api-ninjas.com/)
- OpenAI API key (for AI agent)

## 🚀 Installation

### 1. Install uv

```bash
# On macOS/Linux
curl -LsSf https://astral.sh/uv/install.sh | sh

# On Windows
powershell -c "irm https://astral.sh/uv/install.ps1 | iex"

# Or via pip
pip install uv
```

### 2. Clone the Repository

```bash
git clone <repository-url>
cd Domain-Monitoring-Agent-MCP
```

### 3. Install Dependencies

With `uv`, installing dependencies is incredibly simple - it automatically creates a virtual environment and installs everything:

```bash
# Install all dependencies (this creates .venv and installs packages)
uv sync
```

That's it! `uv` will:
- ✅ Create a virtual environment at `.venv/`
- ✅ Install all required dependencies from `pyproject.toml`
- ✅ Lock dependency versions for reproducibility

**Optional: Install development dependencies (Jupyter notebooks)**

```bash
uv sync --extra dev
```

### 4. Configure Environment Variables

Create a `.env` file in the project root:

```bash
# .env
API_NINJA=your_api_ninjas_key_here
OPENAI_API_KEY=your_openai_api_key_here
```

## 💻 Usage

### Interactive Chat Interface (Recommended)

Launch the Gradio web interface for a user-friendly chat experience:

```bash
uv run user_interface.py
```

Then open your browser to `http://localhost:7860`

![DNS Lookup Assistant Interface](docs/static/512984693-9a2bfbe2-4c3e-45a9-b5de-ed96cbafd25c.png)

**Example queries you can try:**
- "When does competitor-site.com expire?" (Track competitor domains!)
- "Check the expiration date for premium-domain.com and add it to my watchlist"
- "Who is the registrar for that-cool-startup.com?"
- "Show me all domains expiring within 3 months" (Find acquisition opportunities)
- "Look up mybrand-typo.com and track it" (Brand protection)
- "List all domains I'm tracking"
- "Get complete information for potential-acquisition.com"

![Chat Interaction Example](docs/static/512984899-49593875-4cde-4162-9321-c46058e85260.png)

### Automated Monitoring Agent

Run the autonomous monitoring agent that checks for expiring domains and sends notifications:

```bash
uv run monitor_dns.py
```

This will:
1. Scan all tracked domains (yours + competitors + targets)
2. Identify domains expiring within 3 months
3. Prioritize by urgency (critical < 7 days, warning < 30 days)
4. Send push notifications for each domain

**Perfect for:**
- Getting alerted when competitor domains are about to expire
- Never missing a premium domain opportunity
- Ensuring your own domains stay renewed

![Monitoring Agent Output](docs/static/512984957-700a746e-48a7-4e51-93a0-594f5a18bb13.png)

### MCP Server Standalone

You can also run the MCP server directly for integration with other MCP clients:

```bash
uv run dns_server.py
```

![Domain Information Display](docs/static/512985391-ec086cfe-cb23-4248-b2ef-ee58e2a13c5d.png)

### Python API Usage

```python
from dns_lookup import DNS

# Track a competitor's domain
competitor_dns = DNS(domain="competitor.com")

# Get expiration date - when does it expire?
expiry = competitor_dns.get_expiry_date()
print(f"Competitor domain expires: {expiry}")

# Get all information about the domain
all_info = competitor_dns.get_all_info()
print(all_info)

# Add competitor domain to your watchlist
save_result = competitor_dns.save_dns_search()
print(f"Added to watchlist: {save_result}")

# Track a premium domain you want to acquire
premium_dns = DNS(domain="premium-domain.com")
premium_info = premium_dns.get_all_info()
premium_dns.save_dns_search()

# Check all domains expiring soon (acquisition opportunities!)
expiring = DNS.watch_dns()
print(f"Domains expiring soon: {expiring}")

# View your complete watchlist (owned + tracked domains)
all_domains = DNS.get_all_tracked_domains()
print(f"Total domains tracked: {all_domains['total_domains']}")
```

## 📁 Project Structure

```
Domain-Monitoring-Agent-MCP/
├── dns_agent.py              # AI agent orchestration
├── dns_server.py             # MCP server for DNS operations
├── dns_lookup.py             # Core DNS lookup and database logic
├── user_interface.py         # Gradio web interface
├── monitor_dns.py            # Automated monitoring agent
├── push_server.py            # Push notification MCP server
├── dns_records.db            # SQLite database (auto-created)
├── dns_agent.ipynb           # Jupyter notebook for experimentation
├── .env                      # Environment variables (create this)
├── .venv/                    # Virtual environment (created by uv)
├── pyproject.toml            # Project metadata and dependencies
├── uv.lock                   # Locked dependency versions
├── .gitignore                # Git ignore patterns
├── docs/                     # Documentation
│   └── static/              # Screenshots and assets
└── README.md                # This file
```

## 🛠️ Available MCP Tools

The DNS server exposes the following tools via MCP:

| Tool | Description |
|------|-------------|
| `get_registrar` | Get domain registrar information |
| `get_creation_date` | Get domain creation date |
| `get_expiry_date` | Get domain expiration date |
| `get_name_servers` | Get domain name servers |
| `get_all_dns_info` | Get all DNS information at once |
| `save_dns_search` | Save domain to tracking database |
| `lookup_and_save_domain` | Lookup and save in one operation |
| `watch_dns` | Get domains expiring within 3 months |
| `get_all_tracked_domains` | Get all tracked domains |

## 🔧 Technologies Used

- **[uv](https://github.com/astral-sh/uv)** - Fast Python package and project manager
- **[Model Context Protocol (MCP)](https://modelcontextprotocol.io/)** - Universal AI integration protocol
- **[FastMCP](https://github.com/jlowin/fastmcp)** - FastAPI-style MCP server framework
- **[OpenAI Agents](https://github.com/openai/agents)** - AI agent orchestration
- **[Gradio](https://gradio.app/)** - Web UI for machine learning applications
- **[API Ninjas](https://api-ninjas.com/)** - WHOIS/DNS data API
- **SQLite** - Lightweight database for domain tracking
- **Pydantic** - Data validation and settings management
- **Python-dotenv** - Environment variable management
- **Requests** - HTTP library for API calls

### Installed Dependencies

After running `uv sync`, the following packages are installed:

**Core Dependencies:**
- `requests` - HTTP requests for DNS API
- `python-dotenv` - Environment configuration
- `pydantic` - Data validation
- `gradio` - Web interface
- `mcp` - Model Context Protocol
- `fastmcp` - MCP server framework
- `openai-agents` - AI agent orchestration

**Development Dependencies (optional):**
- `jupyter` - Notebook environment
- `ipykernel` - Jupyter kernel

## 🎯 Use Cases

### 💼 Competitive Intelligence
- **Monitor Competitor Domains**: Track when your competitors' domains are expiring
- **Acquisition Opportunities**: Get notified when valuable competitor domains are about to expire
- **Market Analysis**: Understand competitor domain strategies and portfolios
- **Brand Protection**: Monitor similar domains and typosquatting attempts

### 💰 Domain Investment & Acquisition
- **Premium Domain Hunting**: Track high-value domains and get alerted before they expire
- **Portfolio Building**: Monitor domains you want to acquire and act at the right time
- **Drop Catching**: Know exactly when domains will become available for registration
- **ROI Optimization**: Don't miss valuable domain opportunities

### 🏢 Business & Personal Use
- **Personal Domain Portfolio**: Track all your domain registrations in one place
- **Business Critical Domains**: Ensure your important domains never expire
- **Agency/Client Management**: Track client domains and receive renewal reminders
- **Domain Reseller Operations**: Manage large portfolios with automated alerts

### 🔒 Security & Brand Monitoring
- **Brand Protection**: Monitor domains similar to your brand before others grab them
- **Security Monitoring**: Keep track of important domains and detect registration changes
- **Defensive Registrations**: Know when to secure domains related to your brand

### Real-World Scenarios
- 📌 "My competitor's domain expires in 15 days - perfect time to make an offer"
- 📌 "That premium domain I've wanted is expiring next month!"
- 📌 "Someone registered a domain similar to my brand - I need to track it"
- 📌 "I want to know when competitor.com is up for renewal"

## ❓ FAQ

### Is it legal to track domains I don't own?

**Yes!** This tool uses publicly available WHOIS data that anyone can access. Domain registration information is public by design (required by ICANN). However:
- ✅ Use this tool ethically and legally
- ✅ Respect intellectual property and trademark rights
- ✅ Don't use for malicious purposes
- ✅ Follow your local laws regarding domain acquisition

### Can I track my competitors' domains?

**Absolutely!** This is one of the primary use cases. Many businesses monitor competitor domains to:
- Understand their digital strategy
- Identify acquisition opportunities
- Protect their brand
- Stay informed about industry movements

### Will domain owners know I'm tracking them?

**No.** Looking up WHOIS data is a standard, passive operation. There's no notification sent to domain owners when you query their information.

### What happens when a tracked domain expires?

The tool will alert you before expiration (up to 90 days in advance). After a domain expires, it typically goes through:
1. **Grace Period** (0-45 days): Owner can renew
2. **Redemption Period** (30 days): Owner can recover at higher cost
3. **Pending Delete** (5 days): About to become available
4. **Available**: You can register it!

### Can I track domains with privacy protection?

You can track them, but some WHOIS information may be redacted due to privacy services. You'll still typically get expiration dates and registrar information.

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## 📝 License

This project is open source and available under the MIT License.

## 🙏 Acknowledgments

- Built with [Model Context Protocol](https://modelcontextprotocol.io/)
- Powered by [API Ninjas](https://api-ninjas.com/) for DNS data
- UI created with [Gradio](https://gradio.app/)

## 📧 Support

For issues, questions, or suggestions, please open an issue on the repository.

---

Made with ❤️ using MCP and AI Agents

