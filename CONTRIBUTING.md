# Contributing

Thank you for your interest in this project! Here's how to get started.

## Development Setup

```bash
git clone https://github.com/YOUR_USERNAME/fault-tolerant-rul-prediction.git
cd fault-tolerant-rul-prediction
python -m venv venv && source venv/bin/activate
pip install -r requirements.txt
```

## Running Tests

```bash
pytest tests/ -v --cov=src
```

## Code Style

- Follow **PEP 8** for all Python code
- Use **type hints** for function signatures
- Write docstrings for all public functions

## Submitting Changes

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/your-feature`
3. Commit your changes: `git commit -m "Add your feature"`
4. Push to your fork: `git push origin feature/your-feature`
5. Open a Pull Request

## Reporting Issues

Please use GitHub Issues and include:
- Python version and OS
- Steps to reproduce
- Expected vs actual behaviour
- Error traceback if applicable
