1. Don't use `MagicMock` unless you know what you are doing: https://stackoverflow.com/questions/17181687/mock-vs-magicmock. But sometimes you might use `MagicMock` unintentionally.
2. Ref: https://mozillazg.com/2018/03/python-introduction-mock-unit-test-examples-cookbook.html. There are some usages, such as mock properties and builtin functions that we don't cover in this wiki.

## unittest.mock.Mock

```python
from unittest.mock import Mock

m = Mock()
m.func.return_value = 'hello'
print(m.func())
print(m.func(2))
```

## unittest.mock.patch
