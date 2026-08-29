# Tests Directory

This directory contains unit tests and integration tests for the project.

## Running Tests

```bash
python -m pytest tests/
```

Or with unittest:

```bash
python -m unittest discover -s tests -p 'test_*.py'
```

## Test Files

- `test_analytics.py` - Tests for the analytics module
- `test_data_processor.py` - Tests for data processing
- `test_visualizer.py` - Tests for visualization functions

## Writing Tests

```python
import unittest
from src.module_name import ClassName

class TestClassName(unittest.TestCase):
    def setUp(self):
        # Set up test fixtures
        pass
    
    def test_function_name(self):
        # Test logic
        self.assertEqual(expected, actual)
```

## Best Practices

- Write tests for all new features
- Keep tests isolated and independent
- Use descriptive test names
- Mock external dependencies
- Aim for >80% code coverage
