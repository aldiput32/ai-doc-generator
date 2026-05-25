# Ai Doc Generator

AI-powered documentation generator that auto-creates README, API docs, and inline comments using Xiaomi MiMo V2.5

## Features

- Auto-generate README from codebase\n- API documentation from endpoints\n- Inline code comments\n- Multi-language support

## Installation

```bash
git clone https://github.com/aldiput32/ai-doc-generator.git
cd ai-doc-generator
pip install -r requirements.txt
```

## Usage

```bash
# Set your MiMo API key
export MIMO_API_KEY="your-api-key"

# Analyze a file
python main.py path/to/file.py

# Analyze a directory
python main.py path/to/project/

# Output as JSON
python main.py path/to/code/ -f json -o report.json
```

## Configuration

Create `.env` file:
```
MIMO_API_KEY=your-api-key-here
```

## Powered By

This tool uses [Xiaomi MiMo V2.5](https://platform.xiaomimimo.com) for intelligent code analysis.

## License

MIT
