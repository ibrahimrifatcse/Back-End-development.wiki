 # Test Automation with pytest

## Installation

To get started with using pytest, you need to install it using the following commands depending on your operating system:

**Mac:**

```bash
pip3 install pytest
```

**Windows:**

```bash
pip install pytest
```

## Nomenclature

For effective test automation using pytest, adhere to the following naming conventions:

- Append the suffix `'test_'` to the file that requires testing.
- Append the suffix `'test_'` to the functions that are intended to be tested.

## Running pytest

Run your tests using the following command in the Terminal:

```bash
python3 -m pytest test_file.py
```

Alternatively, pytest can automatically discover and run tests without specifying the file:

```bash
py.test test_file.py
```

When running pytest for a specific function, use the `::` notation:

```bash
py.test test_file.py::test_function
```

## Flags Used

Flags provide additional options when running pytest. Some commonly used flags are:

- `-v` for verbose output.
- `-q` for quiet mode.
- `-s` to allow print statements within the functions to be executed.
- `-x` to stop test execution after the first failure.
- `-m` to mark specific functions.
- `-k` to search and run tests with a specific keyword.
- `--tb` to disable the traceback display for errors.
- `--maxfail n` to specify the maximum number of allowed test failures.

For example:

```bash
python3 -m pytest abc.py -v
```

## Tips

- Use the `assert` statement to check for Boolean results.
- Employ keywords such as `in`, `not in`, `is`, `<`, `>` in addition to `==` for checking Boolean values.
- Multiple `assert` statements can be used within a single test function.

## Additional Reading

### Fixtures

Fixtures are functions applied to test functions. They run before the test and supply data from various sources (URLs, databases) to the test. Fixtures are used to initialize code that repeats.

Format:

```python
@pytest.fixture
```

### Markers

Markers are used to categorize and select specific functions for execution. Built-in markers include `xfail`, `xpass`, `skip`, and more.

Marker format:

```python
@pytest.mark.<markername>
```

For example:

```python
@pytest.mark.alpha
```

Run specific marked tests using:

```bash
pytest -m <markername> -v
```

For marker `alpha`:

```bash
pytest -m alpha -v
```

 