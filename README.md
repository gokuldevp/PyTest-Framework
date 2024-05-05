# Pytest

## Introduction to PyTest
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

'''py
class TestClass:
    """
    1. File names should starting with test_ or ending with _test , as in test_example.py or example_test.py
    2. Class name should start with “Test”, as in TestExample
    3. Test method names should start with “test”, as in test_example(), else the method won't be considered as test method.
    """

    def test_Method1(self):
        print("this is test method 1")

    def test_Method2(self):
        print("this is test method 2")

    def test_Method3(self):
        print("this is test method 3")   
'''

### ->PyTest Test case

### ->PyTest Fixtures

### ->How to use common Fixtures in Multiple Modules

### ->Run All the Modules in Package

### ->Run Specific Module from a Package

### ->Run Specific Test Method from a Module

### ->Grouping Tests

### ->Skipping Tests

### ->Ordering Tests

### ->Parallel Testing using pyTest xdist-plugin

### ->Parameterization

### ->Command Line Arguments

### ->Structure Tests in a Test Class

### ->Return A value from Fixture

### ->pyTest HTML Report generation

## ->Page Object Model Pattern – Page Factory
