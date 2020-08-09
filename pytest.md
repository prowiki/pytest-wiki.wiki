## pytest basics

`pytest` is a 3rd-party lib built based on `unittest`.

### Reference

https://learning-pytest.readthedocs.io/zh/latest/index.html

### Installation

```bash
pip install -U pytest
```

### Usage

1. run all tests in a file: `pytest <test_file_path>`.
2. with a specific test case: `-k <test_case_name>` or `<test_file_path>::<test_case_name>`.
3. show `print()`: `-s`.
4. only run *marked* test cases: `-m "<marks>"`

### Catching Exceptions

```python
# test_raises.py

import pytest

def foo():
    raise ValueError("a value error")

def test_raises():
    with pytest.raises(ValueError) as e:
        foo()
    exec_msg = e.value.args[0]
    assert exec_msg == 'a value error'
```

### Mark Functions

TODO