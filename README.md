# my-first-agent

Welcome to **my-first-agent**, a simple Python project powered by [uv](https://github.com/astral-sh/uv) for fast dependency management!

## Features

- Minimal Python starter project
- Dependency management with `uv`
- Uses [OpenAI](https://pypi.org/project/openai/) as a default dependency
- Python 3.12+ required

## Getting Started

### Prerequisites

- [Python 3.12+](https://www.python.org/downloads/)
- [uv](https://github.com/astral-sh/uv#installation) installed (see install guide below)

### Installation

1. **Clone this repository:**
   ```bash
   git clone <your-repo-url>
   cd my-first-agent
   ```

2. **Install uv (if you don't have it):**
   ```bash
   # Using pipx (recommended)
   pipx install uv

   # Or via pip
   pip install uv
   ```

3. **Install dependencies:**
   ```bash
   uv pip install -r requirements.txt
   # Or, if you're using pyproject.toml:
   uv pip install -r pyproject.toml
   ```

   *You can also install dev dependencies:*
   ```bash
   uv pip install -r pyproject.toml --extra dev
   ```

### Usage

Run the main script:

```bash
python main.py
```

You should see:
```
Hello from example-agent!
```

## Project Structure

```
.
├── main.py
├── pyproject.toml
├── uv.lock
└── README.md
```

## Managing Dependencies

Use `uv` for extremely fast installs and lockfile generation:

- Add a dependency:
  ```bash
  uv pip install <package-name>
  ```
- Update dependencies:
  ```bash
  uv pip install --upgrade
  ```
    
## License

Add your preferred license here.

## Acknowledgments

- [uv: an extremely fast Python package installer and resolver](https://github.com/astral-sh/uv)
- [OpenAI Python library](https://github.com/openai/openai-python)
