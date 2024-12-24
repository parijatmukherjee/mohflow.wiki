# Mohflow Wiki

## Table of Contents
1. [Overview](#overview)
2. [Installation](#installation)
3. [Basic Usage](#basic-usage)
4. [Configuration Options](#configuration-options)
5. [Advanced Usage](#advanced-usage)
6. [Integration Examples](#integration-examples)
7. [Troubleshooting](#troubleshooting)
8. [Contributing](#contributing)

## Overview

Mohflow is a Python logging package that provides structured JSON logging with support for console output, file logging, and Grafana Loki integration. It's designed to be easy to use while providing powerful logging capabilities.

### Key Features
- Structured JSON logging
- Console and file logging support
- Grafana Loki integration
- Environment-based configuration
- Rich context logging
- Lightweight and performant

## Installation

Install using pip:
```bash
pip install mohflow
```

Required dependencies will be automatically installed.

## Basic Usage

### Simple Console Logging
```python
from mohflow import MohflowLogger

# Initialize logger
logger = MohflowLogger(service_name="my-app")

# Log messages
logger.info("Application started")
logger.error("An error occurred", error_code=500)
```

### Log Output Format
```json
{
    "timestamp": "2024-12-24T10:30:00.123Z",
    "level": "INFO",
    "message": "Application started",
    "service_name": "my-app",
    "environment": "development"
}
```

## Configuration Options

### Required Parameters
- `service_name`: Name of your service (string)

### Optional Parameters
```python
logger = MohflowLogger(
    service_name="my-app",
    environment="production",      # default: "development"
    loki_url="http://loki:3100",  # default: None
    log_level="INFO",             # default: "INFO"
    console_logging=True,         # default: True
    file_logging=False,           # default: False
    log_file_path=None           # required if file_logging=True
)
```

### Log Levels
- DEBUG
- INFO
- WARNING
- ERROR

## Advanced Usage

### File Logging
```python
logger = MohflowLogger(
    service_name="my-app",
    file_logging=True,
    log_file_path="logs/app.log"
)
```

### Loki Integration
```python
logger = MohflowLogger(
    service_name="my-app",
    loki_url="http://localhost:3100/loki/api/v1/push",
    environment="production"
)
```

### Adding Context to Logs
```python
logger.info(
    "User action performed",
    user_id=123,
    action="login",
    ip_address="127.0.0.1"
)
```

## Integration Examples

### FastAPI Integration
```python
from fastapi import FastAPI
from mohflow import MohflowLogger

app = FastAPI()
logger = MohflowLogger(service_name="fastapi-app")

@app.get("/")
async def root():
    logger.info(
        "Processing request",
        path="/",
        method="GET"
    )
    return {"message": "Hello World"}
```

### Exception Handling
```python
try:
    # Some code that might raise an exception
    raise ValueError("Invalid input")
except Exception as e:
    logger.error(
        "Operation failed",
        error=str(e),
        operation="data_processing"
    )
```

## Troubleshooting

### Common Issues

1. **Missing Timestamp**
   ```python
   # Correct setup
   logger = MohflowLogger(service_name="my-app")
   ```

2. **File Logging Path**
   ```python
   # Ensure directory exists
   import os
   os.makedirs("logs", exist_ok=True)
   
   logger = MohflowLogger(
       service_name="my-app",
       file_logging=True,
       log_file_path="logs/app.log"
   )
   ```

3. **Loki Connection**
   ```python
   # Verify Loki URL and connectivity
   logger = MohflowLogger(
       service_name="my-app",
       loki_url="http://localhost:3100/loki/api/v1/push"
   )
   ```

## Contributing

### Setup Development Environment
```bash
# Clone the repository
git clone https://github.com/yourusername/mohflow.git
cd mohflow

# Install development dependencies
make install

# Run tests
make test

# Format code
make format

# Run linting
make lint
```

### Running Tests
```bash
# Run all tests with coverage
make test

# Run specific test file
pytest tests/test_logger.py
```

### Code Style
- Follow PEP 8
- Use type hints
- Add docstrings for public methods
- Keep functions focused and single-purpose
- Add tests for new features