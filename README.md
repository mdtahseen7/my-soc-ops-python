🌐 [Português (BR)](README.pt_BR.md) | [Español](README.es.md)

# 🎲 Soc Ops - Social Bingo

> **Break the ice and connect with people at your next event!**

A fun, interactive social bingo game designed for in-person mixers, icebreakers, and networking events. Navigate a 5×5 grid of questions, find people who match, and race to get 5 in a row to win!

## ✨ Why Soc Ops?

- **🎯 Engagement** - Encourages genuine connections and conversations between attendees
- **⚡ Quick to Play** - Perfect for 15-30 minute activity windows
- **🎨 Interactive** - Beautiful, responsive web interface for easy play on any device
- **🔧 Customizable** - Easy to modify questions for your specific event or audience
- **📱 No App Needed** - Works in any modern web browser

## 🎮 How It Works

1. **Start a Game** - Open Soc Ops and begin playing
2. **Read the Prompts** - Each square contains a fun question or prompt
3. **Find People** - Mingle with attendees and find people who match each prompt
4. **Mark Your Grid** - Get signatures or mark squares for matches
5. **Get BINGO** - First to 5 in a row (horizontal, vertical, or diagonal) wins!

Example prompts:
- "Has lived in another country"
- "Can juggle"
- "Speaks more than 2 languages"
- "Has met a celebrity"
- ...and many more!

## 🚀 Quick Start

### Prerequisites
- **Python 3.13+**
- **pip** or **uv** for dependency management

### Installation & Running

```bash
# Clone the repository
git clone <your-repo-url>
cd my-soc-ops-python

# Install dependencies
pip install -e ".[dev]"

# Run the application
soc-ops
```

The application will be available at `http://localhost:8000`

### Development Setup

```bash
# Install with dev dependencies
pip install -e ".[dev]"

# Run tests
pytest

# Run linting
ruff check

# Run the dev server with auto-reload
python -m app.main
```

## 📚 Learning Lab Guide

This project includes a comprehensive learning experience to master AI-assisted development with GitHub Copilot:

| Part | Title | Topics |
|------|-------|--------|
| [**00**](https://copilot-dev-days.github.io/agent-lab-python/docs/step.html?step=00-overview) | Overview & Checklist | Project intro, prerequisites |
| [**01**](https://copilot-dev-days.github.io/agent-lab-python/docs/step.html?step=01-setup) | Setup & Context Engineering | Environment setup, Copilot configuration |
| [**02**](https://copilot-dev-days.github.io/agent-lab-python/docs/step.html?step=02-design) | Design-First Frontend | Building reactive UIs with HTMX |
| [**03**](https://copilot-dev-days.github.io/agent-lab-python/docs/step.html?step=03-quiz-master) | Custom Quiz Master | Creating custom agents with Copilot |
| [**04**](https://copilot-dev-days.github.io/agent-lab-python/docs/step.html?step=04-multi-agent) | Multi-Agent Development | Orchestrating multiple AI agents |

> 📝 **Offline Access**: Lab guides are also available in the [`workshop/`](workshop/) folder for offline reading.

---

## 🏗️ Project Structure

```
soc-ops-python/
├── app/                    # Main application code
│   ├── main.py            # FastAPI application entry point
│   ├── models.py          # Pydantic data models
│   ├── game_logic.py      # Core bingo game logic
│   ├── game_service.py    # Session and state management
│   ├── data.py            # Game questions and constants
│   ├── static/            # Frontend assets (CSS, JS)
│   └── templates/         # HTML templates (Jinja2)
├── tests/                 # Test suite
│   ├── test_api.py       # API endpoint tests
│   └── test_game_logic.py # Game logic unit tests
├── pyproject.toml         # Project configuration & dependencies
└── README.md             # You are here!
```

## 🛠️ Tech Stack

- **Backend**: [FastAPI](https://fastapi.tiangolo.com/) - Modern, fast web framework
- **Frontend**: [HTMX](https://htmx.org/) + [Jinja2](https://jinja.palletsprojects.com/) - Dynamic HTML without JavaScript
- **Data Validation**: [Pydantic](https://docs.pydantic.dev/) - Type-safe data models
- **Server**: [Uvicorn](https://www.uvicorn.org/) - ASGI application server
- **Testing**: [pytest](https://pytest.org/) - Comprehensive test suite
- **Linting**: [ruff](https://docs.astral.sh/ruff/) - Fast Python linter

## 📋 Features

- ✅ **Real-time Game State** - Instant updates as players mark squares
- ✅ **Session Management** - Cookie-based sessions for smooth gameplay
- ✅ **Multiple Win Types** - Support for rows, columns, and diagonals
- ✅ **Free Space** - Classic bingo center square always marked
- ✅ **Responsive Design** - Works perfectly on desktop, tablet, and mobile
- ✅ **Type-Safe** - Full type hints for better code quality
- ✅ **Well-Tested** - 25+ test cases with 100% coverage of game logic

## 📖 API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/` | Home page with game UI |
| `POST` | `/start` | Initialize a new game |
| `POST` | `/toggle/{square_id}` | Mark/unmark a square |
| `POST` | `/reset` | Reset the game |
| `POST` | `/dismiss-modal` | Dismiss the bingo modal |

## 🤝 Contributing

We welcome contributions! Here's how you can help:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Make your changes
4. Run tests and linting (`pytest && ruff check`)
5. Commit with clear messages (`git commit -m 'Add amazing feature'`)
6. Push to the branch and open a Pull Request

Please ensure all tests pass and code passes linting before submitting a PR.

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙋 Support

- 📧 **Questions?** Open an [issue](../../issues) on GitHub
- 💬 **Want to chat?** Join our community discussions
- 🐛 **Found a bug?** Please report it with as much detail as possible

---

**Ready to bring everyone together?** Start using Soc Ops at your next event! 🎉
