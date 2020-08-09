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
4. only run *marked* test cases: `-m "<marks>"`.
5. show verbose: `-v`.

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

### Mark

#### Custom Marks

```python
# test_with_mark.py

import pytest

# custom mark name: @pytest.mark.<name>
@pytest.mark.finished
def test_func1():
    assert 1 == 1

@pytest.mark.unfinished
def test_func2():
    assert 1 != 1
```

1. Run tests with given tasks: `pytest test_with_mark.py -m finished`.
2. mark with logic calculation: `-m "finished or unfinished"`, `-m "finished and commit"`

#### Built-in Marks: skip

1. automatically skip tests: `@pytest.mark.skip(reason='out-of-date api')`;
2. skip tests with condition: `@pytest.mark.skipif(conn.__version__ < '0.2.0')`

#### Built-in Marks: xfail

We expect the test to fail.
If it fails, results will show `x`(xfail); If it succeeds, results will show `X`(xpass).

```python
# test_xfail.py

import pytest

version = '0.1.0'

@pytest.mark.xfail(version < '0.2.0',
                   reason='not supported until v0.2.0')
def test_api():
    id_1 = 1
    id_2 = 1
    assert id_1 != id_2
```

#### Parametrize

```python
# test_parametrize.py

import pytest

@pytest.mark.parametrize('user, passwd',
                         [('jack', 'abcdefgh'),
                          ('tom', 'a123456a')])
def test_passwd_md5(user, passwd):
    db = {
        'jack': 'e8dc4081b13434b45189a720b77b6818',
        'tom': '1702a132e769a623c1adb78353fc9503'
    }

    import hashlib

    assert hashlib.md5(passwd.encode()).hexdigest() == db[user]
```

It will run this test case three times with three `passwd`s, respectively.

### Fixture

TODO