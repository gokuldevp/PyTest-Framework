# Pytest Documentation

- [Introduction to Pytest](#introduction-to-pytest)
- [Repository Structure](#repository-structure)
- [Prerequisites and Installation](#prerequisites-and-installation)
- [Pytest Naming Conventions](#pytest-naming-conventions)
- [Assertions](#assertions)
- [Fixtures](#fixtures)
- [Running Tests](#running-tests)
- [Grouping Tests](#grouping-tests)
- [Skipping and XFailing Tests](#skipping-and-xfailing-tests)
- [Ordering Tests](#ordering-tests)
- [Test Dependencies](#test-dependencies)
- [Parallel Execution](#parallel-execution)
- [Parameterization](#parameterization)
- [Command-Line Options](#command-line-options)
- [Generating HTML Reports](#generating-html-reports)
- [Page Object Model](#page-object-model)
- [Troubleshooting](#troubleshooting)

# Introduction to Pytest

Pytest is a Python testing framework used to write unit, integration, functional, and end-to-end tests. It is small to start with, but can be extended with fixtures, plugins, markers, and custom command-line options.

This repository is a Pytest learning project divided into four parts:

- **Part_1**: Naming conventions, assertions, fixtures, and modules
- **Part_2**: Markers, skipping, ordering, dependencies, and parallel execution
- **Part_3**: Parameterization, command-line browser selection, and HTML reports
- **Part_4**: Selenium tests and the Page Object Model

---

## Repository Structure

```text
Part_1/
  test_1.py
  test_2.py
  test_3.py
  modules/
    conftest.py
    test_login.py
    test_signup.py
    test_payment.py

Part_2/
  pytest.ini
  test_grouping.py
  test_skipping.py
  test_orderingdefault.py
  test_orderingcustom.py
  test_dependency.py
  test_parallel.py

Part_3/
  pytest.ini
  conftest.py
  test_parameterization.py
  test_parameterization2.py
  test_commandline.py

Part_4/
  conftest.py
  loginpageobject.py
  test_login.py
```

Run all example tests from the repository root:

```bash
pytest -v
```

Some Selenium examples use external websites and locally installed browsers or drivers. Review and update the URLs, credentials, and driver paths before running those tests.

---

## Prerequisites and Installation

Install Python 3.9 or newer and pip. It is recommended to use a virtual environment.

```bash
python -m venv .venv
source .venv/bin/activate        # Linux/macOS
# .venv\Scripts\activate         # Windows

python -m pip install --upgrade pip
python -m pip install pytest selenium pytest-html pytest-xdist pytest-dependency pytest-order
```

Use `pytest-order` for the `@pytest.mark.run(order=...)` examples. For browser automation, install a compatible browser and Selenium Manager-supported driver setup, or provide a driver explicitly.

The repository does not currently include a `requirements.txt`. For a repeatable setup, add the project dependencies to one:

```text
pytest
selenium
pytest-html
pytest-xdist
pytest-dependency
pytest-order
```

---

## Pytest Naming Conventions

- Test files: start with `test_` or end with `_test.py`, such as `test_example.py` or `example_test.py`
- Test classes: start with `Test`, such as `TestLogin`
- Test methods: start with `test_`, such as `test_login`

Pytest class names and test methods are case-sensitive.

```python
# test_example.py

class TestExample:
    def test_method(self):
        print("This is a test method")
```

---

## Assertions

The Python `assert` statement is used to verify a condition. If the condition is true, the test passes. If it is false, Pytest raises an `AssertionError` and reports the test as failed.

```python
def test_addition():
    assert 1 + 1 == 2
```

An optional message can help explain a failure:

```python
def test_addition():
    assert 1 + 1 == 2, "The addition result is incorrect"
```

For complex Selenium checks, use explicit assertions rather than only printing values:

```python
assert "Dashboard" in driver.title
```

---

## Fixtures

A fixture prepares resources for a test and can release them after the test completes. Fixtures are defined with `@pytest.fixture`.

```python
import pytest

@pytest.fixture
def setup():
    print("Launch browser")
    print("Open application")

    yield

    print("Close browser")

def test_signup(setup):
    print("This is the signup test")
```

Code before `yield` runs before the test. Code after `yield` runs during teardown, even if the test fails.

### Returning a Value

```python
import pytest
from selenium import webdriver

@pytest.fixture
def setup():
    driver = webdriver.Chrome()
    yield driver
    driver.quit()

def test_example(setup):
    setup.get("https://example.com")
    assert "Example Domain" in setup.title
```

### Sharing Fixtures with `conftest.py`

Fixtures in `conftest.py` are automatically available to tests in its directory and subdirectories. No import is required.

```python
# conftest.py
import pytest

@pytest.fixture
def setup():
    print("Common setup")
    yield
    print("Common teardown")
```

The same fixture can then be used by any test module:

```python
# test_module.py

def test_case(setup):
    print("Test case")
```

### Fixture Scopes

The default fixture scope is `function`. Other scopes are available when reuse is safe:

```python
@pytest.fixture(scope="class")
def class_resource():
    yield

@pytest.fixture(scope="module")
def module_resource():
    yield

@pytest.fixture(scope="session")
def session_resource():
    yield
```

Use a broader scope only when the resource can safely be shared. Browser fixtures that maintain per-test state should normally remain function-scoped.

---

## Running Tests

Run a specific module:

```bash
pytest -v -s Part_1/modules/test_login.py
```

Run all test modules in a directory:

```bash
pytest -v -s Part_2
```

Run a specific test method:

```bash
pytest -v -s Part_1/modules/test_login.py::TestLogin::test_LoginByFacebook
```

Useful built-in options:

```bash
pytest -v                  # Verbose test names
pytest -q                  # Quiet summary
pytest -s                  # Do not capture print output
pytest -x                  # Stop after the first failure
pytest --maxfail=3         # Stop after three failures
pytest --collect-only      # List tests without running them
pytest -k "login or signup" # Run tests matching an expression
```

`-v` increases output detail and `-s` disables output capture.

---

## Grouping Tests

Markers categorize tests and can select subsets of the suite. Register custom markers in `pytest.ini` to avoid warnings:

```ini
[pytest]
markers =
    sanity: marks sanity tests
    regression: marks regression tests
```

Apply one or more markers to a test:

```python
import pytest

@pytest.mark.sanity
@pytest.mark.regression
def test_signup():
    assert True
```

Run tests by marker expression:

```bash
pytest -m sanity
pytest -m "sanity and regression"
pytest -m "regression and not sanity"
pytest -m "not regression"
```

---

## Skipping and XFailing Tests

Skip a test when it cannot or should not run:

```python
import pytest

@pytest.mark.skip(reason="Feature is not implemented")
def test_feature():
    pass
```

Skip a test conditionally:

```python
@pytest.mark.skipif(platform.system() == "Windows",
                    reason="Not supported on Windows")
def test_linux_feature():
    pass
```

Use `xfail` for a known failing test whose failure is expected:

```python
@pytest.mark.xfail(reason="Known issue: #123")
def test_known_bug():
    assert False
```

Avoid using skips or dependencies to replace valid independent test setup.

---

## Ordering Tests

Pytest normally collects and executes tests in their defined order, but test suites should not rely on one test passing data or state to another.

The examples in `Part_2` use plugins or custom markers:

```python
import pytest

@pytest.mark.run(order=1)
def test_first():
    pass

@pytest.mark.run(order=2)
def test_second():
    pass
```

With `pytest-order` installed, run:

```bash
pytest -v -s Part_2/test_orderingdefault.py
```

Custom marker names such as `first`, `second`, and `third` must be registered in `pytest.ini`.

Ordering is not a substitute for fixtures. If tests share setup or data, isolate that setup in fixtures instead.

---

## Test Dependencies

The `pytest-dependency` plugin can skip a dependent test when a required test fails or is skipped.

Install and register the plugin:

```bash
python -m pip install pytest-dependency
```

```python
import pytest

@pytest.mark.dependency()
def test_open_app():
    assert True

@pytest.mark.dependency(depends=["test_open_app"])
def test_login():
    assert True
```

For class dependencies, dependencies can use the test node ID:

```python
@pytest.mark.dependency(depends=["TestClass::test_openapp"])
def test_login(self):
    assert True
```

Dependencies make suite failures harder to diagnose and should be used sparingly. Prefer fixtures and independent tests.

---

## Parallel Execution

The `pytest-xdist` plugin runs tests across multiple workers:

```bash
python -m pip install pytest-xdist
pytest -n 3 -v -s Part_2/test_parallel.py
```

Use `-n auto` to start a worker for each available CPU:

```bash
pytest -n auto
```

Tests run in parallel must not share mutable files or browser state unless the state is isolated for each worker. For example:

```bash
pytest -n 4 -v -m "sanity"
```

---

## Parameterization

The `@pytest.mark.parametrize` decorator runs one test with multiple sets of values:

```python
import pytest

@pytest.mark.parametrize(
    "num1,num2",
    [(2, 1), (2, 2), (2, 3), (2, 4)],
)
def test_calculation(num1, num2):
    assert num2 % num1 == 0
```

Use descriptive parameter names and readable test IDs:

```python
@pytest.mark.parametrize(
    "username,password",
    [
        pytest.param("Admin", "admin123", id="valid-admin"),
        pytest.param("Admin", "wrong-password", id="invalid-password"),
    ],
)
def test_login(username, password):
    pass
```

---

## Command-Line Options

Custom command-line options are registered in `conftest.py` with `pytest_addoption`. A fixture can expose the option to tests.

```python
# conftest.py
import pytest

def pytest_addoption(parser):
    parser.addoption(
        "--browser",
        action="store",
        default="chrome",
        help="Browser name: chrome, edge, or firefox",
    )

@pytest.fixture
def browser(request):
    return request.config.getoption("--browser")
```

Use the option on the command line:

```bash
pytest -v -s Part_3/test_commandline.py --browser=firefox
```

The `Part_3` and `Part_4` fixtures contain Windows-specific driver paths. Replace those paths with Selenium Manager or a valid local driver path for your environment.

---

## Generating HTML Reports

Install `pytest-html`:

```bash
python -m pip install pytest-html
```

Generate an HTML report:

```bash
pytest -v -s --html=reports/report.html --self-contained-html Part_3/test_commandline.py --browser=chrome
```

Custom environment details can be added through the pytest configuration hook:

```python
# conftest.py

def pytest_configure(config):
    metadata = getattr(config, "_metadata", None)
    if metadata is not None:
        metadata["Project Name"] = "Orange HRM"
        metadata["Module Name"] = "Login Module"
        metadata["Tester Name"] = "Gokul Dev P"
```

For pytest-html metadata behavior, verify the installed plugin version because metadata APIs and report styling have changed across releases.

---

## Page Object Model

A Page Object Model (POM) separates page elements and user actions from test assertions.

```python
# loginpageobject.py
from selenium.webdriver.common.by import By

class LoginPage:
    username = (By.ID, "Email")
    password = (By.ID, "Password")
    login_button = (By.CLASS_NAME, "login-button")

    def __init__(self, driver):
        self.driver = driver

    def set_username(self, username):
        element = self.driver.find_element(*self.username)
        element.clear()
        element.send_keys(username)

    def set_password(self, password):
        element = self.driver.find_element(*self.password)
        element.clear()
        element.send_keys(password)

    def click_login(self):
        self.driver.find_element(*self.login_button).click()
```

The test then calls page actions and keeps assertions in the test:

```python
# test_login.py
from loginpageobject import LoginPage

class TestLogin:
    def test_valid_login(self, setup):
        driver = setup
        driver.get("https://example.com/login")

        page = LoginPage(driver)
        page.set_username("admin")
        page.set_password("admin")
        page.click_login()

        assert "Dashboard" in driver.title
```

POM guidelines:

1. Keep a page object limited to elements and actions for one page
2. Do not place test assertions inside page methods
3. Do not hardcode credentials or environment-specific URLs
4. Use explicit waits instead of fixed sleeps
5. Quit the browser in fixture teardown

---

## Troubleshooting

- **No tests collected**: Verify that the file starts or ends with the test naming pattern and methods start with `test_`
- **Unknown marker warning**: Register custom markers in `Part_2/pytest.ini` or a project-level `pytest.ini`
- **Fixture not found**: Confirm the fixture is in scope or located in `conftest.py`
- **Selenium driver error**: Update the browser and driver, or use Selenium Manager
- **Browser path error**: Replace the hardcoded `D:\Development\...` paths with an environment-specific path
- **Plugin not recognized**: Install it in the active virtual environment with `python -m pip install`
- **Parallel test conflict**: Isolate browser instances, shared files, databases, and external resources per worker
