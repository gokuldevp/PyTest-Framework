# Pytest Documentation

- [Introduction to PyTest](#introduction-to-pytest)
- [PyTest Installation](#pytest-installation)
- [PyTest Naming Conventions](#pytest-naming-conventions)
- [Assert in Pytest](#assert-in-pytest)
- [PyTest Fixtures](#pytest-fixtures)
- [Running Pytest Modules](#running-pytest-modules)
- [Grouping Tests](#grouping-tests)
- [Skipping Tests](#skipping-tests)
- [Ordering Tests](#ordering-tests)
- [Test Dependency](#test-dependency)
- [Parallel Execution](#Parallel-Execution)
- [Parameterization](#parameterization)

# Introduction to PyTest

Pytest is a Python testing framework that originated from the PyPy project. It can be used to write various types of software tests, including unit tests, integration tests, end-to-end tests, and functional tests.

## PyTest Installation

To install Pytest, follow these simple steps:

1. **Open your command line interface**: Launch your preferred command line interface, such as Terminal (for macOS/Linux) or Command Prompt (for Windows).

2. **Install Pytest using pip**: Run the following command to install Pytest using pip, Python's package manager:
    ```
    pip install pytest
    ```

3. **Verify the installation**: After installing Pytest, you can verify the installation by running the following command:
    ```
    pytest --version
    ```
    This command will display the version of Pytest installed on your system. If Pytest is properly installed, you should see the version number displayed in the output.

## PyTest Naming Conventions

PyTest follows specific naming conventions for test files, classes, and methods. Adhering to these conventions ensures clarity and consistency across your test suite.

1. **File Names**:
    - Test files should start with `test_` or end with `_test.py`. For example, `test_example.py` or `example_test.py`.

2. **Class Names**:
    - Test classes should start with "Test". For example, `TestClass`.

3. **Test Method Names**:
    - Test methods should start with "test". For instance, `test_method1()`, `test_method2()`, etc.
    - PyTest identifies methods starting with "test" as test cases.

#### Example

```python
class TestClass:
    """Example test class following PyTest naming conventions."""

    def test_method1(self):
        print("This is test method 1")

    def test_method2(self):
        print("This is test method 2")

    def test_method3(self):
        print("This is test method 3")
```

---

## Assert in Pytest

The `assert` statement is used in pytest to verify that a certain condition is met. If the condition is `True`, the test passes. If the condition is `False`, pytest raises an `AssertionError` exception and the test fails.

#### Basic Usage

Here is a simple example of using `assert` in a test:

```python
def test_addition():
    assert 1 + 1 == 2
```

In this test, `assert` checks whether `1 + 1` equals `2`. If it does, the test passes. If it doesn't, the test fails.

#### Asserting with a Message

You can include an optional error message with `assert`:

```python
def test_addition():
    assert 1 + 1 == 3, "Expected 1 + 1 to equal 2"
```

If the test fails, pytest displays the error message.

---

## PyTest Fixtures

In Pytest, a "fixture" is a function or method that sets up a test environment before a test function runs and tears it down afterward. Fixtures are used to provide a reliable and consistent environment for testing, such as initializing objects, setting up databases, or starting servers.

Fixtures are defined using the @pytest.fixture decorator in Python. When a test function needs to use a fixture, it can request it as an argument, and Pytest will automatically invoke the fixture function and pass its return value to the test function.

```python
import pytest

class TestClass:
    """
    TestClass for demonstrating Pytest features.

    Pytest allows us to use fixtures to set up and tear down test environments easily.
    """

    @pytest.fixture()  # This fixture will be executed before and after every test method.
    def setup(self):
        """
        Fixture for setting up test environment.
        
        This method will be executed before and after every test method. 
        Code above the 'yield' keyword is executed before the test, 
        and code below the keyword is executed after the test.

        Yields:
            None
        """
        # executed before every test method.
        print("\nLaunching browser...")
        print("Open application...")

        yield  # This statement acts as a separator; the code after it is executed after the test.
        
        # executed after every test method
        print("Closing browser")

    def test_Signup(self, setup):
        """
        Test method for Signup feature.

        Args:
            setup: Fixture to set up test environment.

        Returns:
            None
        """
        print("This is Signup Test")

    def test_Login(self, setup):
        """
        Test method for Login feature.

        Args:
            setup: Fixture to set up test environment.

        Returns:
            None
        """
        print("This is Login Test")

    def test_Search(self, setup):
        """
        Test method for Search feature.

        Args:
            setup: Fixture to set up test environment.

        Returns:
            None
        """
        print("This is Search Test")
```

#### How to use common Fixtures in Multiple Modules

`conftest.py` is a special filename in Pytest that serves as a container for fixtures, hooks, and plugins. It allows you to define fixtures and other configuration options that are automatically discovered and applied to your entire test suite.

Using conftest.py allows you to centralize your fixture definitions and make them available to all test modules in your project. It provides a convenient way to share fixtures and other configuration options across your entire test suite.

Here's how you can use conftest.py to define and share fixtures across multiple test modules:

1. **Create conftest.py**: Create a Python file named conftest.py in your test directory or package.
```python
# conftest.py

import pytest

@pytest.fixture
def setup():
    print("Common setup code")
    yield
    print("Common teardown code")
```

2. **Use fixtures in test modules**: You can now use the `setup` fixture in your test modules without importing it explicitly.
```python
# test_module1.py

def test_case1(setup):
    print("Test case 1")
```
```python
# test_module2.py

def test_case2(setup):
    print("Test case 2")
```

In Pytest, there are several important points to keep in mind:

1. **Scope of fixtures**: Fixtures defined in conftest.py have module-level scope by default. This means that they are available to all test modules in the same directory or subdirectories. You can specify different fixture scopes using the scope parameter of @pytest.fixture decorator if needed.
2. **Fixture discovery**: Pytest automatically discovers fixtures defined in conftest.py and makes them available to test modules without the need for explicit imports. However, it's essential to ensure that conftest.py is located in a directory that is importable by the test modules.
3. **Fixture naming**: Avoid naming conflicts between fixtures defined in conftest.py and fixtures defined in test modules. Pytest follows a specific order of resolution when resolving fixtures, and fixtures defined in test modules take precedence over those defined in conftest.py.
4. **Modularity**: Keep conftest.py focused on defining fixtures and other configuration options. Avoid adding test code or other non-configuration-related logic to conftest.py
5. **Scoping considerations**: Understand the implications of fixture scoping in conftest.py. Module-level fixtures are re-initialized for each test module, while session-level fixtures are initialized once for the entire test session. Choose the appropriate scope based on the requirements of your tests.

## Return A value from Fixture
Sure, here's the polished version of the documentation:

# Key Concepts in Pytest

When using Pytest, there are several important concepts to keep in mind:

1. **Scope of Fixtures**: By default, fixtures defined in `conftest.py` have a module-level scope. This means they are available to all test modules in the same directory or any subdirectories. If needed, you can specify different fixture scopes using the `scope` parameter of the `@pytest.fixture` decorator.

2. **Fixture Discovery**: Pytest automatically discovers fixtures defined in `conftest.py` and makes them available to test modules without the need for explicit imports. However, it's essential to ensure that `conftest.py` is located in a directory that is importable by the test modules.

3. **Fixture Naming**: Avoid naming conflicts between fixtures defined in `conftest.py` and those defined in test modules. Pytest follows a specific order of resolution when resolving fixtures, and fixtures defined in test modules take precedence over those defined in `conftest.py`.

4. **Modularity**: Keep `conftest.py` focused on defining fixtures and other configuration options. Avoid adding test code or other non-configuration-related logic to `conftest.py`.

5. **Scoping Considerations**: Understand the implications of fixture scoping in `conftest.py`. Module-level fixtures are re-initialized for each test module, while session-level fixtures are initialized once for the entire test session. Choose the appropriate scope based on the requirements of your tests.

## Returning a Value from a Fixture

Returning a value from a fixture in Pytest can be useful when you want to pass data or resources from the fixture to the test function. Here's an example of how you can return a value from a fixture:

```python
import pytest
from selenium import webdriver

@pytest.fixture
def setup():
    # Setup WebDriver
    driver = webdriver.Chrome()
    return driver 

def test_example(setup):
    # Use the WebDriver instance in the test method
    driver = setup
    driver.get("https://example.com")
    assert driver.title == "Example Domain"
```

In this example, the `setup` fixture sets up a WebDriver instance, return it for use in the test function. The `setup` fixture is then used as an argument in the `test_example` function, allowing the test to use the WebDriver instance set up by the fixture.

---

## Running Pytest Modules

Open your command line interface, and follow the below steps:

#### Running a Single Module

To run a single module, use the following command:

```cmd
pytest -v -s path/to/module.py
```

For example:

```cmd
pytest -v -s modules/test_login.py
```

#### Running All the Modules in a Directory or Package

To run all the modules in a directory or package, use the following command:

```cmd
pytest -v -s path/to/directory_or_package
```

For example:

```cmd
pytest -v -s modules
```

#### Running a Specific Test Method

To run a specific test method, use the following command:

```cmd
pytest -v -s path/to/module.py::TestClass::test_method_name
```

For example:

```cmd
pytest -v -s modules/test_login.py::TestLogin::test_LoginByFacebook
```

#### Pytest Command-Line Options

1. **-v (verbose)**: The -v option stands for "verbose" and is used to increase the verbosity level of the test execution output. When specified, Pytest provides more detailed information about each test case, including the test names, outcomes, and any failure messages. This option is helpful for debugging and understanding the test execution flow.

2. **-s (show output)**: The -s option stands for "show output" and is used to display the output produced by print statements in the test code. By default, Pytest captures the standard output (stdout) during test execution and only displays it if a test fails. However, using -s ensures that the output is shown regardless of the test outcome.

#### Passing Browser Name as Arguments Through Command Line

To specify the browser, utilize the `pytest_addoption` function in conftest.py. This function facilitates custom command line options. Within test setup, employ the browser fixture to access the browser name provided via the command line. Here's a streamlined example:


```python
# conftest.py
import pytest
from selenium import webdriver
from selenium.webdriver.chrome.service import Service
from selenium.webdriver.edge.service import Service
from selenium.webdriver.firefox.service import Service

@pytest.fixture()
def setup(browser):
    if browser == "chrome":
        serv_obj = Service(r"D:\Development\driver\Chrome\chromedriver.exe")
        driver = webdriver.Chrome(service=serv_obj)
    elif browser == "edge":
        serv_obj = Service(r"D:\Development\driver\Edge\msedgedriver.exe")
        driver =  webdriver.Edge(service=serv_obj)
    elif browser == "firefox":
        serv_obj = Service(r"D:\Development\driver\Firefox\geckodriver.exe")
        driver =  webdriver.Firefox(service=serv_obj)
    driver.maximize_window()
    return driver

def pytest_addoption(parser):
    parser.addoption(
        "--browser", action="store", default="chrome", help="Browser name to use for tests"
    )

@pytest.fixture
def browser(request):
    return request.config.getoption("--browser")
```

To run tests with a specific browser, use the --browser option followed by the browser name. For example, to run tests with Firefox, execute:

```bash
pytest -v -s path/to/module.py --browser=firefox
``` 

---

## Grouping Tests

In Pytest, you can use markers to group tests and apply attributes to them. Markers are used to categorize tests based on their characteristics or attributes, such as priority, type, or purpose.

#### Defining Markers

You can define markers in your pytest.ini file to create customized markers. For example:

```ini
# pytest.ini

[pytest]
markers =
    sanity: mark test as a sanity test
    regression: mark test as a regression test
```

#### Applying Markers to Test Classes

You can apply markers to test classes using the `@pytest.mark` decorator. In this example, the `TestClass` class is marked as both "sanity" and "regression" tests.

```python
import pytest

class TestClass:

    @pytest.mark.sanity
    @pytest.mark.regression
    def test_SignupByEmail(self):
        print("This is Signup by Email...")
        print("part of sanity and regression")
        assert True

    @pytest.mark.sanity
    def test_SignupByFacebook(self):
        print("This is Signup by Facebook...")
        print("part of sanity")
        assert True

    @pytest.mark.sanity
    def test_SignupByTwitter(self):
        print("This is Signup by Twitter...")
        print("part of sanity")
        assert True

    @pytest.mark.sanity
    @pytest.mark.regression
    def test_LoginByEmail(self):
        print("This is login by Email...")
        print("part of sanity and regression")
        assert True
```


#### Running Tests Based on Markers

You can execute tests based on their markers using the `-m` option followed by the marker name(s) when running Pytest from the command line.

```cmd
pytest -v -s -m marker_name path/to/test_file.py
```

For example:

```cmd
# To execute tests marked as both "sanity" and "regression":
pytest -v -s -m "sanity and regression" modules/test_grouping.py

# To execute tests marked as "regression" only:
pytest -v -s -m "regression" modules/test_grouping.py

# To execute tests not marked as "regression":
pytest -v -s -m "not regression" modules/test_grouping.py
```

---

Sure, here's the same content converted to a Markdown document:

---

## Skipping Tests

In Pytest, you can skip tests selectively using markers. Skipping tests is useful when certain conditions are not met, or when a particular test is not applicable under certain circumstances. We can skip individual tests or test classes using the `@pytest.mark.skip` decorator. In this example, the TestExample class and the test_example2() method are marked to be skipped with reasons provided:

```python
import pytest

@pytest.mark.skip(reason="Test class is not implemented yet")
class TestExample:
    def test_example1(self):
        pass

    @pytest.mark.skip(reason="Test is not implemented yet")
    def test_example2(self):
        pass
```

---

## Ordering Tests

By default, the tests will be executed in the order they are defined in the class/module. However, in some cases, we may need to specify a particular order for your tests to run, especially when one test depends on the outcome of another.

Pytest provides the `@pytest.mark.run(order=...)` marker to specify the order of test execution directly in your test functions. This marker allows you to explicitly define the order in which tests should be run.

To execute tests in a specific order, you need to use a plugin such as pytest-ordering. First, install the plugin using pip:

```cmd
pip install pytest-ordering
```

In this example, the tests are marked with the `@pytest.mark.run` marker, and the order parameter is used to specify their execution order:

```python
import pytest

@pytest.mark.run(order=1)
def test_first():
    pass

@pytest.mark.run(order=2)
def test_second():
    pass

@pytest.mark.run(order=3)
def test_third():
    pass
```

---

## Test Dependency

Test dependency allows you to specify dependencies between test methods, ensuring that certain tests are executed only after their dependencies have passed. This helps in creating a logical flow of test execution and ensures that tests are run in the correct order.

Before using test dependency, you need to install the pytest-dependency plugin. You can install it using pip:

```cmd
pip install pytest-dependency
```

You can use the `@pytest.mark.dependency()` decorator to mark test methods as dependent on other tests. If a depended test method fails, the dependent test method will be skipped.

In this example, the test_login(), test_search(), test_advsearch(), and test_logout() methods are marked as dependent on other test methods using the `@pytest.mark.dependency(depends=...)` decorator:

```python
import pytest

class TestClass:
    """
    Using the decorator @pytest.mark.dependency() for dependency test methods.
    If a depended test method fails, the dependent test method will be skipped.
    """

    @pytest.mark.dependency()
    def test_openapp(self):
        assert True

    @pytest.mark.dependency(depends=['TestClass::test_openapp'])
    def test_login(self):
        assert True

    @pytest.mark.dependency(depends=['TestClass::test_login'])
    def test_search(self):
        assert False

    @pytest.mark.dependency(depends=['TestClass::test_login', 'TestClass::test_search'])
    def test_advsearch(self):
        assert True

    @pytest.mark.dependency(depends=['TestClass::test_login'])
    def test_logout(self):
        assert True
```

---

## Parallel Execution

Pytest allows you to execute tests in parallel using the pytest-xdist plugin. Parallel execution can significantly reduce the overall test execution time, especially when running a large number of tests.

#### Installing the pytest-xdist Plugin

Before using parallel execution, you need to install the pytest-xdist plugin. You can install it using pip:

```cmd
pip install pytest-xdist
```

#### Running Tests in Parallel

To execute tests in parallel, use the -n option followed by the number of workers (CPU cores) you want to allocate for test execution. For example, to allocate 3 workers, you can run the following command:

```cmd
pytest -n=3 -v -s modules/test_parallel.py
```

#### Notes:

- **Number of Workers**: Specify the number of workers using the -n option. The number of workers should be based on the available CPU cores and the nature of the tests. Allocating too many workers can decrease performance.
- **Optimal Worker Count**: Typically, allocating 3-5 workers is recommended. However, you may need to adjust the number of workers based on the complexity of your test suite and available system resources.
- **Test Method Allocation**: The -n option allocates workers to run tests in parallel. Each worker executes a subset of tests simultaneously. Ensure that your test methods are designed to run independently and do not have dependencies that could cause conflicts in parallel execution.

---

## Parameterization

Parameterization is a way to run a test case multiple times with different input values. It increases the coverage of the test by running the test with different inputs and also helps to reduce the code.

In pytest, we use the `@pytest.mark.parametrize()` decorator for parameterization. The parameters are added in the decorator as shown below:

```python
@pytest.mark.parametrize('num1,num2', [(2,1), (2,2), (2,3), (2,4)])
def test_calculation(self, num1, num2):
    assert num2 % num1 == 0
```

In the above code, `num1` and `num2` are the parameters and `[(2,1), (2,2), (2,3), (2,4)]` are the values passed to these parameters. The test method `test_calculation` will run four times with different sets of `num1` and `num2`.

---




### ->pyTest HTML Report generation

## ->Page Object Model Pattern – Page Factory
