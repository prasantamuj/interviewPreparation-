# 40. Python Basics for Automation Testing & DevOps

*A practical, example-driven reference covering the Python fundamentals that actually come up day-to-day in test automation (pytest, Selenium/Playwright, API testing with `requests`, data-driven tests) and DevOps scripting (subprocess/shell automation, file/path handling, CLI tools, logging, config parsing, concurrency). Every concept includes a minimal runnable example with input/output.*

---

# Part 1 — Core Syntax & Data Types

## 1. Variables and Data Types

**Answer:** Python is dynamically typed — a variable's type is inferred from its value and can change. Core built-in types: `int`, `float`, `str`, `bool`, `None` (Python's null), plus the container types covered in Part 2.
```python
name = "Asha"          # str
age = 30                # int
rating = 4.5             # float
is_active = True         # bool
manager = None            # NoneType — absence of a value

print(type(name), type(age), type(rating), type(is_active), type(manager))
```
**Expected Output:** `<class 'str'> <class 'int'> <class 'float'> <class 'bool'> <class 'NoneType'>`

---

## 2. String Formatting

**Answer:** f-strings (Python 3.6+) are the modern, preferred way to embed expressions in strings — clearer and faster than `.format()` or `%`-style formatting.
```python
name, score = "Asha", 92.567
print(f"{name} scored {score:.2f}%")     # f-string with inline formatting
print("{} scored {:.2f}%".format(name, score))  # .format() — older style, still seen in legacy code
```
**Expected Output:**
```
Asha scored 92.57%
Asha scored 92.57%
```

---

## 3. Operators

**Answer:** Arithmetic (`+ - * / // % **`), comparison (`== != > < >= <=`), logical (`and or not`), membership (`in`, `not in`), identity (`is`, `is not` — see Part 9 Q2).
```python
print(10 // 3)   # floor division
print(10 % 3)    # remainder
print(2 ** 5)    # exponent
print(3 in [1, 2, 3])
```
**Expected Output:**
```
3
1
32
True
```

---

## 4. Control Flow — if / elif / else

```python
status_code = 403
if status_code == 200:
    print("OK")
elif status_code in (401, 403):
    print("Auth error")
else:
    print("Other error")
```
**Input:** `status_code = 403`
**Expected Output:** `Auth error`

---

## 5. Loops — for, while, break/continue

```python
for i in range(5):
    if i == 2:
        continue   # skip this iteration
    if i == 4:
        break      # stop the loop entirely
    print(i)
```
**Expected Output:**
```
0
1
3
```
```python
attempts = 0
while attempts < 3:
    print(f"Attempt {attempts + 1}")
    attempts += 1
```
**Expected Output:**
```
Attempt 1
Attempt 2
Attempt 3
```

---

## 6. Functions, Default Arguments, `*args` / `**kwargs`

**Answer:** `*args` collects any number of extra positional arguments into a tuple; `**kwargs` collects any number of extra keyword arguments into a dict — both common in test-utility/wrapper functions that need to pass arguments through to another function without knowing its exact signature ahead of time.
```python
def send_request(url, method="GET", *args, **kwargs):
    print(f"{method} {url}, extra positional: {args}, extra keyword: {kwargs}")

send_request("/api/users", "POST", timeout=5, retries=3)
```
**Input:** `send_request("/api/users", "POST", timeout=5, retries=3)`
**Expected Output:** `POST /api/users, extra positional: (), extra keyword: {'timeout': 5, 'retries': 3}`

---

## 7. Lambda Functions

**Answer:** A small, anonymous, single-expression function — commonly used as a `key=` for sorting or a short inline callback (see file 39 Part 4 §1 for the OOP-focused comparison against Java).
```python
users = [{"name": "Bob", "age": 30}, {"name": "Ana", "age": 25}]
sorted_users = sorted(users, key=lambda u: u["age"])
print(sorted_users)
```
**Expected Output:** `[{'name': 'Ana', 'age': 25}, {'name': 'Bob', 'age': 30}]`

---

# Part 2 — Data Structures & Comprehensions

## 1. List — ordered, mutable, allows duplicates

```python
statuses = [200, 404, 200, 500]
statuses.append(201)
statuses.remove(404)
print(statuses)
print(statuses[1:3])   # slicing: index 1 up to (not including) 3
print(statuses[-1])    # negative indexing: last element
```
**Expected Output:**
```
[200, 200, 500, 201]
[200, 500]
201
```

## 2. Tuple — ordered, immutable

**Answer:** Used when a fixed, unchangeable sequence is meaningful — e.g. returning multiple values from a function, or a coordinate pair that should never be accidentally mutated.
```python
def get_response():
    return 200, "OK"   # returns a tuple

status, message = get_response()   # unpacking
print(status, message)
```
**Expected Output:** `200 OK`

## 3. Dictionary — key-value pairs

```python
config = {"env": "staging", "retries": 3, "timeout": 30}
config["retries"] = 5          # update
config["headless"] = True       # add new key
print(config.get("timeout"))
print(config.get("missing_key", "default_value"))  # safe lookup with fallback
for key, value in config.items():
    print(f"{key} = {value}")
```
**Expected Output:**
```
30
default_value
env = staging
retries = 5
timeout = 30
headless = True
```

## 4. Set — unordered, unique elements

```python
tags_a = {"smoke", "regression", "api"}
tags_b = {"api", "ui", "smoke"}
print(tags_a & tags_b)   # intersection
print(tags_a | tags_b)   # union
print(tags_a - tags_b)   # difference
```
**Expected Output:**
```
{'smoke', 'api'}
{'smoke', 'regression', 'api', 'ui'}
{'regression'}
```
*(Set element/print order isn't guaranteed in Python — the exact ordering shown may vary by run.)*

## 5. Comprehensions — List, Dict, Set

**Answer:** A concise, declarative way to build a new collection from an existing iterable in one line — Python's idiomatic alternative to a manual `for` loop with `.append()` (ties directly to file 39 Part 4's Stream `map`/`filter` comparison).
```python
numbers = [1, 2, 3, 4, 5, 6]
squares_of_evens = [n * n for n in numbers if n % 2 == 0]     # list comprehension
square_map = {n: n * n for n in numbers}                       # dict comprehension
unique_lengths = {len(w) for w in ["cat", "dog", "fish", "ox"]} # set comprehension

print(squares_of_evens)
print(square_map)
print(unique_lengths)
```
**Expected Output:**
```
[4, 16, 36]
{1: 1, 2: 4, 3: 9, 4: 16, 5: 25, 6: 36}
{3, 2}
```

---

# Part 3 — OOP Essentials (for Page Object Model & Framework Design)

## 1. Classes, `__init__`, and Instance Methods

```python
class LoginPage:
    def __init__(self, driver):
        self.driver = driver
        self.url = "/login"

    def open(self):
        self.driver.get(self.url)
        return self

    def login(self, username, password):
        print(f"Logging in as {username}")
        return f"logged in as {username}"

# Usage (driver is a stand-in for a real Selenium/Playwright driver object)
page = LoginPage(driver="mock_driver")
page.open()
print(page.login("testuser", "pass123"))
```
**Expected Output:**
```
Logging in as testuser
logged in as testuser
```

## 2. `__str__` vs `__repr__`, and `__eq__`

**Answer:** `__str__` defines the readable, user-facing string (what `print()` shows); `__repr__` defines the unambiguous, developer-facing representation (what you see in a debugger/REPL, ideally something that could recreate the object). `__eq__` defines what `==` means for the class (ties to Part 9 Q2's `is` vs `==`).
```python
class TestResult:
    def __init__(self, name, passed):
        self.name, self.passed = name, passed
    def __str__(self):
        return f"{self.name}: {'PASS' if self.passed else 'FAIL'}"
    def __repr__(self):
        return f"TestResult(name={self.name!r}, passed={self.passed})"
    def __eq__(self, other):
        return isinstance(other, TestResult) and self.name == other.name and self.passed == other.passed

r1 = TestResult("test_login", True)
r2 = TestResult("test_login", True)
print(r1)          # uses __str__
print(repr(r1))     # uses __repr__
print(r1 == r2)     # uses __eq__
```
**Expected Output:**
```
test_login: PASS
TestResult(name='test_login', passed=True)
True
```

## 3. Class Variables vs Instance Variables, `@staticmethod` and `@classmethod`

```python
class TestCounter:
    total_tests = 0   # class variable — shared across ALL instances

    def __init__(self, name):
        self.name = name           # instance variable — unique per object
        TestCounter.total_tests += 1

    @staticmethod
    def is_valid_name(name):
        return len(name) > 0        # doesn't need self or cls — a plain utility function scoped to the class

    @classmethod
    def get_total(cls):
        return cls.total_tests       # operates on the class itself, not one instance

TestCounter("test_a")
TestCounter("test_b")
print(TestCounter.get_total())
print(TestCounter.is_valid_name("test_c"))
```
**Expected Output:**
```
2
True
```

---

# Part 4 — Error Handling & Context Managers

## 1. try / except / else / finally

```python
def safe_divide(a, b):
    try:
        result = a / b
    except ZeroDivisionError:
        print("Error: cannot divide by zero")
        return None
    else:
        print("Division succeeded")   # runs only if no exception occurred
        return result
    finally:
        print("Cleanup: this always runs")  # runs whether or not an exception occurred

print(safe_divide(10, 2))
print(safe_divide(10, 0))
```
**Expected Output:**
```
Division succeeded
Cleanup: this always runs
5.0
Error: cannot divide by zero
Cleanup: this always runs
None
```

## 2. Custom Exceptions

```python
class ElementNotFoundError(Exception):
    def __init__(self, locator):
        super().__init__(f"Element not found: {locator}")
        self.locator = locator

def find_element(locator, page_elements):
    if locator not in page_elements:
        raise ElementNotFoundError(locator)
    return page_elements[locator]

try:
    find_element("#submit-btn", {"#login-btn": "..."})
except ElementNotFoundError as e:
    print(f"Caught: {e}")
```
**Expected Output:** `Caught: Element not found: #submit-btn`

## 3. The `with` Statement (Context Managers) — critical for driver/resource cleanup

**Answer:** `with` guarantees a cleanup action runs even if an exception occurs inside the block — exactly the pattern needed for closing a browser driver, a file handle, or a database connection reliably (directly related to Web Testing guide file 19 Q10's `driver.quit()` discussion — a context manager makes that cleanup automatic and exception-safe rather than something you must remember to call manually).
```python
with open("test_output.txt", "w") as f:
    f.write("Test passed\n")
# file is automatically closed here, even if an exception had occurred inside the block
print("File closed:", f.closed)
```
**Expected Output:** `File closed: True`

## 4. Writing a Custom Context Manager (e.g. for a browser session)

```python
class BrowserSession:
    def __enter__(self):
        print("Launching browser...")
        self.driver = "mock_driver_instance"
        return self.driver
    def __exit__(self, exc_type, exc_value, traceback):
        print("Closing browser...")
        # returning False (or None) lets any exception propagate normally after cleanup

with BrowserSession() as driver:
    print(f"Using {driver} to run a test")
```
**Expected Output:**
```
Launching browser...
Using mock_driver_instance to run a test
Closing browser...
```
This is the exact pattern Playwright's Python API and pytest fixtures use internally — `__enter__` = setup, `__exit__` = guaranteed teardown, regardless of what happens in between.

---

# Part 5 — File Handling, JSON, CSV & YAML (Test Data & Config)

## 1. Reading and Writing Plain Files

```python
with open("data.txt", "w") as f:
    f.write("line1\nline2\nline3")

with open("data.txt", "r") as f:
    lines = f.read().splitlines()
print(lines)
```
**Expected Output:** `['line1', 'line2', 'line3']`

## 2. JSON — parsing API responses / test data files

```python
import json

json_string = '{"name": "Asha", "roles": ["admin", "tester"]}'
data = json.loads(json_string)          # string -> Python object
print(data["roles"][0])

back_to_string = json.dumps(data, indent=2)  # Python object -> string
print(back_to_string)
```
**Expected Output:**
```
admin
{
  "name": "Asha",
  "roles": [
    "admin",
    "tester"
  ]
}
```

## 3. CSV — data-driven test inputs

```python
import csv

with open("users.csv", "w", newline="") as f:
    writer = csv.writer(f)
    writer.writerow(["username", "password", "expected_status"])
    writer.writerow(["validuser", "correctpass", "200"])
    writer.writerow(["validuser", "wrongpass", "401"])

with open("users.csv", "r") as f:
    reader = csv.DictReader(f)
    for row in reader:
        print(row)
```
**Expected Output:**
```
{'username': 'validuser', 'password': 'correctpass', 'expected_status': '200'}
{'username': 'validuser', 'password': 'wrongpass', 'expected_status': '401'}
```
`csv.DictReader` gives each row as a dict keyed by the header row — the standard pattern for data-driven `pytest.mark.parametrize` inputs sourced from a CSV file.

## 4. YAML — CI/CD & application config files

```python
import yaml   # pip install pyyaml

config_yaml = """
environment: staging
base_url: https://staging.example.com
timeout: 30
browsers:
  - chromium
  - firefox
"""
config = yaml.safe_load(config_yaml)
print(config["base_url"])
print(config["browsers"])
```
**Expected Output:**
```
https://staging.example.com
['chromium', 'firefox']
```
`yaml.safe_load()` (not the plain `yaml.load()`) should always be used for untrusted/external YAML input — `safe_load` restricts parsing to basic Python types, whereas plain `load` can be tricked into constructing arbitrary Python objects, a real, documented security risk (YAML deserialization is a known attack vector, similar in spirit to unsafe `pickle` deserialization).

---

# Part 6 — Modules, Packages & Virtual Environments

## 1. Imports

```python
import os                        # import a whole module
from datetime import datetime    # import one specific name from a module
from selenium.webdriver import Chrome as ChromeDriver  # import with an alias

print(datetime.now().year)
```
**Expected Output (example):** `2026`

## 2. `if __name__ == "__main__":`

**Answer:** Code under this guard only runs when the file is executed **directly** (`python script.py`), not when it's *imported* as a module by another file — the standard pattern for a script that's both a reusable module and a runnable CLI tool.
```python
# utils.py
def add(a, b):
    return a + b

if __name__ == "__main__":
    print("Running utils.py directly:", add(2, 3))
```
**Expected Output (only when run directly, e.g. `python utils.py`):** `Running utils.py directly: 5`
(If another file does `from utils import add` instead, that print line never executes.)

## 3. Virtual Environments & `pip`

**Answer:** A virtual environment isolates a project's installed package versions from the system Python and from other projects — essential in test automation/DevOps since different projects often need different, potentially conflicting library versions (e.g. one project pinned to `selenium==4.15`, another needing `4.20`).
```bash
python -m venv venv                     # create a virtual environment
source venv/bin/activate                # activate it (Windows: venv\Scripts\activate)
pip install requests pytest pyyaml       # install packages into the isolated environment
pip freeze > requirements.txt            # snapshot exact installed versions for reproducibility
pip install -r requirements.txt          # install from that snapshot on another machine/CI runner
```
`requirements.txt` committed to version control is what lets a CI pipeline (CI/CD guide file 21) reliably reproduce the exact same dependency versions every run, rather than "whatever happens to be latest" at build time.

---

# Part 7 — Python for Automation Testing

## 1. Decorators — the mechanism behind `@pytest.fixture` / `@pytest.mark`

**Answer:** A decorator is a function that wraps another function, adding behavior before/after it runs, without modifying the wrapped function's own code — this is the underlying mechanism pytest itself is built on (`@pytest.fixture`, `@pytest.mark.parametrize`).
```python
import time
import functools

def log_duration(func):
    @functools.wraps(func)   # preserves the original function's name/docstring
    def wrapper(*args, **kwargs):
        start = time.time()
        result = func(*args, **kwargs)
        print(f"{func.__name__} took {time.time() - start:.4f}s")
        return result
    return wrapper

@log_duration
def run_test_step():
    time.sleep(0.1)
    return "done"

print(run_test_step())
```
**Expected Output (timing will vary slightly):**
```
run_test_step took 0.1001s
done
```

## 2. pytest Basics — assertions, fixtures, parametrize

```python
# conftest.py
import pytest

@pytest.fixture
def api_client():
    print("Setting up API client")
    client = {"base_url": "https://api.example.com"}
    yield client                          # value handed to the test
    print("Tearing down API client")       # runs after the test, even if it fails

# test_api.py
import pytest

@pytest.mark.parametrize("status_code,expected", [
    (200, True),
    (404, False),
    (500, False),
])
def test_is_success_status(status_code, expected):
    assert (200 <= status_code < 300) == expected

def test_client_has_base_url(api_client):
    assert api_client["base_url"] == "https://api.example.com"
```
**Input:** running `pytest -v` against the file above.
**Expected Output (summarized):**
```
test_api.py::test_is_success_status[200-True] PASSED
test_api.py::test_is_success_status[404-False] PASSED
test_api.py::test_is_success_status[500-False] PASSED
test_api.py::test_client_has_base_url PASSED
```
`yield` inside a fixture (rather than `return`) is what splits it into setup (before `yield`) and teardown (after `yield`) — the pytest equivalent of the custom context manager pattern from Part 4 §4.

## 3. `unittest` Basics (the built-in alternative to pytest)

```python
import unittest

class TestMath(unittest.TestCase):
    def setUp(self):
        print("setUp: runs before each test method")

    def test_addition(self):
        self.assertEqual(2 + 2, 4)

    def test_string_contains(self):
        self.assertIn("test", "this is a test string")

    def tearDown(self):
        print("tearDown: runs after each test method")

if __name__ == "__main__":
    unittest.main()
```
**Expected Output (running the file directly):**
```
setUp: runs before each test method
tearDown: runs after each test method
setUp: runs before each test method
tearDown: runs after each test method

Ran 2 tests in 0.00Xs

OK
```

## 4. API Testing with `requests`

```python
import requests

response = requests.get("https://jsonplaceholder.typicode.com/users/1", timeout=5)
print(response.status_code)
data = response.json()
print(data["name"])

post_response = requests.post(
    "https://jsonplaceholder.typicode.com/posts",
    json={"title": "Test Post", "body": "Content", "userId": 1},
    headers={"Content-Type": "application/json"},
)
print(post_response.status_code)
```
**Expected Output (example — real API, live data):**
```
200
Leanne Graham
201
```
Ties directly to the API Testing guide (file 18) and Postman guide (file 23) — `requests` is the standard Python HTTP client for exactly the assertion patterns covered there (status code, JSON body, headers).

## 5. Iterators and Generators — memory-efficient data-driven testing

**Answer:** A generator (using `yield`) produces values **lazily**, one at a time, rather than building the entire sequence in memory upfront — useful for streaming through a very large test-data file without loading it all at once (direct Python parallel to Java Stream's laziness, file 39 Part 4 §6/§10).
```python
def read_large_test_data(filepath):
    with open(filepath) as f:
        for line in f:
            yield line.strip()

# create a sample file first
with open("big_data.txt", "w") as f:
    f.writelines(f"row-{i}\n" for i in range(3))

for row in read_large_test_data("big_data.txt"):
    print(row)
```
**Expected Output:**
```
row-0
row-1
row-2
```

## 6. Regular Expressions — validating patterns, parsing logs

```python
import re

log_line = "2026-07-16 14:32:10 ERROR Failed to connect to database (timeout after 30s)"

match = re.search(r"(\d{4}-\d{2}-\d{2}) (\d{2}:\d{2}:\d{2}) (ERROR|WARN|INFO) (.+)", log_line)
if match:
    date, time_str, level, message = match.groups()
    print(f"Level: {level}, Message: {message}")

email = "test.user@example.com"
is_valid_email = bool(re.match(r"^[\w.+-]+@[\w-]+\.[\w.-]+$", email))
print(is_valid_email)
```
**Expected Output:**
```
Level: ERROR, Message: Failed to connect to database (timeout after 30s)
True
```

## 7. `datetime` — handling dates in test data and reports

```python
from datetime import datetime, timedelta

now = datetime(2026, 7, 16, 14, 30, 0)
tomorrow = now + timedelta(days=1)
formatted = now.strftime("%Y-%m-%d %H:%M:%S")

print(formatted)
print(tomorrow.strftime("%Y-%m-%d"))
print((tomorrow - now).days)
```
**Expected Output:**
```
2026-07-16 14:30:00
2026-07-17
1
```

---

# Part 8 — Python for DevOps

## 1. `os` Module — environment variables, paths, file operations

```python
import os

os.environ["API_KEY"] = "test-key-123"          # set an env var (for this process only)
api_key = os.environ.get("API_KEY", "default")    # safe read with fallback
print(api_key)

print(os.getcwd())                                # current working directory
print(os.path.join("configs", "staging", "app.yaml"))  # OS-appropriate path joining
print(os.path.exists("data.txt"))
```
**Expected Output (example):**
```
test-key-123
/Users/example/project
configs/staging/app.yaml
True
```
Reading secrets/config from environment variables (`os.environ`), rather than hardcoding them, is the standard DevOps/CI pattern (ties directly to CI/CD guide file 21 Q10's secrets-management discussion) — CI systems inject secrets as env vars specifically so scripts can read them this way without ever committing them to source control.

## 2. `sys` Module — command-line args, exit codes

```python
import sys

# Suppose the script was run as: python script.py --env staging
print(sys.argv)          # ['script.py', '--env', 'staging'] — raw argument list

if len(sys.argv) < 2:
    print("Error: missing required argument")
    sys.exit(1)           # non-zero exit code signals failure to the calling shell/CI step
```
**Input:** `python script.py --env staging`
**Expected Output:** `['script.py', '--env', 'staging']`
A non-zero `sys.exit()` code is exactly what a CI pipeline step checks to decide whether to fail the build (CI/CD guide file 21) — this is the fundamental mechanism connecting a Python script's outcome to a pipeline's pass/fail gate.

## 3. `subprocess` Module — running shell commands from Python

**Answer:** The standard way to invoke external commands/tools (docker, git, kubectl, a CLI test runner) from a Python automation/DevOps script, capturing their output and exit code programmatically.
```python
import subprocess

result = subprocess.run(
    ["echo", "Hello from subprocess"],
    capture_output=True, text=True, timeout=10
)
print(result.stdout.strip())
print(result.returncode)

# Example: running a real CLI tool and checking success
git_result = subprocess.run(["git", "--version"], capture_output=True, text=True)
if git_result.returncode == 0:
    print("Git is available:", git_result.stdout.strip())
```
**Expected Output (example):**
```
Hello from subprocess
0
Git is available: git version 2.43.0
```
`capture_output=True, text=True` captures stdout/stderr as decoded strings rather than raw bytes; always prefer passing the command as a **list** (`["echo", "Hello"]`) over a raw shell string with `shell=True`, since the latter is a real command-injection risk if any part of the command is built from external/untrusted input.

## 4. `pathlib` — modern, object-oriented path handling

```python
from pathlib import Path

config_dir = Path("configs") / "staging"      # `/` operator joins paths — cleaner than os.path.join
config_file = config_dir / "app.yaml"

print(config_file)
print(config_file.suffix)      # file extension
print(config_file.stem)        # filename without extension
print(config_file.parent)      # containing directory

config_dir.mkdir(parents=True, exist_ok=True)  # create the directory (and parents) if missing
config_file.write_text("environment: staging\n")
print(config_file.read_text())
```
**Expected Output:**
```
configs/staging/app.yaml
.yaml
app
configs/staging
environment: staging

```

## 5. `argparse` — building a real CLI tool

```python
import argparse

parser = argparse.ArgumentParser(description="Run test suite against an environment")
parser.add_argument("--env", required=True, choices=["dev", "staging", "prod"], help="target environment")
parser.add_argument("--parallel", type=int, default=1, help="number of parallel workers")
parser.add_argument("--verbose", action="store_true", help="enable verbose output")

# Simulating: python run_tests.py --env staging --parallel 4 --verbose
args = parser.parse_args(["--env", "staging", "--parallel", "4", "--verbose"])
print(f"Running against {args.env} with {args.parallel} workers (verbose={args.verbose})")
```
**Expected Output:** `Running against staging with 4 workers (verbose=True)`
This is the standard pattern behind most custom DevOps/test-runner CLI scripts (`--env`, `--parallel`, feature flags) — `argparse` handles validation (the `choices` list), help text generation, and type coercion (`type=int`) automatically.

## 6. `logging` Module — structured logging instead of `print()`

**Answer:** `print()` is fine for quick scripts, but real automation/DevOps tooling should use `logging` — it supports severity levels (filterable per environment), timestamps, and routing output to files/external log aggregators, none of which `print()` provides.
```python
import logging

logging.basicConfig(level=logging.INFO, format="%(asctime)s [%(levelname)s] %(message)s")
logger = logging.getLogger(__name__)

logger.info("Test suite starting")
logger.warning("Retrying flaky test: test_checkout_flow")
logger.error("Failed to connect to staging DB after 3 retries")
```
**Expected Output (timestamp will vary):**
```
2026-07-16 14:30:00,123 [INFO] Test suite starting
2026-07-16 14:30:00,124 [WARNING] Retrying flaky test: test_checkout_flow
2026-07-16 14:30:00,125 [ERROR] Failed to connect to staging DB after 3 retries
```
Setting `level=logging.WARNING` in a production-like run would suppress the `INFO` line entirely — the severity-level filtering is exactly why `logging` scales better than `print()` for anything beyond a throwaway script.

## 7. `concurrent.futures` — basic parallelism (running tasks concurrently)

**Answer:** Used to run independent tasks (e.g. hitting several health-check endpoints, or running independent test suites) concurrently rather than one-by-one sequentially — `ThreadPoolExecutor` for I/O-bound work (network calls, file I/O), `ProcessPoolExecutor` for CPU-bound work (bypassing Python's GIL, Part 9 Q6).
```python
from concurrent.futures import ThreadPoolExecutor
import time

def check_service(name):
    time.sleep(0.2)   # simulate a network call
    return f"{name}: healthy"

services = ["auth-service", "payment-service", "inventory-service"]

with ThreadPoolExecutor(max_workers=3) as executor:
    results = list(executor.map(check_service, services))

print(results)
```
**Expected Output:** `['auth-service: healthy', 'payment-service: healthy', 'inventory-service: healthy']`
With 3 workers checking 3 services concurrently, this completes in roughly 0.2s total rather than 0.6s sequential — the same underlying motivation as parallel test execution (Web Testing guide file 19 Q18, CI/CD guide file 21 Q9), applied at the level of a single Python script.

## 8. Common DevOps-Adjacent Libraries (brief orientation)

- **`boto3`** — AWS SDK for Python; scripting S3 uploads, EC2 management, Lambda invocation, etc.
- **`docker`** (Docker SDK for Python) — programmatically building/running/inspecting containers instead of shelling out to the `docker` CLI via `subprocess`.
- **`paramiko`** — SSH client library for connecting to and running commands on remote servers.
- **`python-dotenv`** — loads environment variables from a local `.env` file into `os.environ` for local development, mirroring how a CI system injects env vars in production (Q1 above).
```python
# Example: python-dotenv pattern (requires `pip install python-dotenv` and a .env file)
from dotenv import load_dotenv
import os

load_dotenv()  # reads a local .env file and populates os.environ
api_key = os.environ.get("API_KEY")
```

---

# Part 9 — Quick Interview Q&A: Python Fundamentals

### Q1. What is the difference between mutable and immutable types?

**Answer:** **Mutable** objects (`list`, `dict`, `set`) can be changed in place after creation. **Immutable** objects (`str`, `tuple`, `int`, `frozenset`) cannot — any "modification" actually creates a new object. This matters for default function arguments specifically: a mutable default argument (`def f(items=[])`) is a classic Python bug — the same list object is reused/shared across *every* call that doesn't pass its own argument, since default argument values are evaluated only once, at function definition time.
```python
def append_bad(item, target=[]):   # BUG: shared mutable default
    target.append(item)
    return target

print(append_bad(1))  # [1]
print(append_bad(2))  # [1, 2] — unexpectedly retains state from the previous call!
```
**Expected Output:**
```
[1]
[1, 2]
```
**Fix:** use `None` as the default and create a new list inside the function: `def append_good(item, target=None): target = target or []`.

### Q2. What is the difference between `==` and `is`?

**Answer:** `==` checks **value equality** (do these objects represent the same data). `is` checks **identity** (are these literally the same object in memory). Two equal-looking lists are `==` but not `is`, since they're distinct objects in memory even with identical contents.
```python
a = [1, 2, 3]
b = [1, 2, 3]
c = a
print(a == b)   # True — same values
print(a is b)   # False — different objects in memory
print(a is c)   # True — c refers to the exact same object as a
```
**Expected Output:**
```
True
False
True
```

### Q3. What is the difference between a shallow copy and a deep copy?

**Answer:** A **shallow copy** duplicates the outer container but still references the *same* nested/inner objects — mutating a nested object through the copy affects the original too. A **deep copy** recursively duplicates every nested object as well, fully independent from the original.
```python
import copy

original = {"tags": ["smoke", "regression"]}
shallow = copy.copy(original)
deep = copy.deepcopy(original)

shallow["tags"].append("api")   # mutates the SHARED inner list
print(original["tags"])          # affected!
print(deep["tags"])              # unaffected — deep copy has its own independent inner list
```
**Expected Output:**
```
['smoke', 'regression', 'api']
['smoke', 'regression']
```

### Q4. What is the GIL (Global Interpreter Lock), and why does it matter for concurrency?

**Answer:** The GIL is a mutex in CPython (the standard Python implementation) ensuring only **one thread executes Python bytecode at a time**, even on a multi-core machine. Practical implication: `threading`/`ThreadPoolExecutor` (Part 8 §7) gives real concurrency benefit for **I/O-bound** work (network calls, file reads — the GIL is released while waiting on I/O), but provides **no true parallelism** for **CPU-bound** work (heavy computation) — for that, use `multiprocessing`/`ProcessPoolExecutor` instead, which runs separate Python processes (each with its own GIL), achieving genuine multi-core parallelism at the cost of higher memory overhead and needing to serialize data between processes.

### Q5. List vs Tuple vs Set vs Dict — when do you use each?

**Answer:**
- **List** — ordered, mutable, duplicates allowed → general-purpose sequence (test steps, a list of API responses).
- **Tuple** — ordered, immutable → fixed-shape data that shouldn't change (a coordinate, multiple return values, a dict key needing to be a compound value since dict keys must be hashable/immutable).
- **Set** — unordered, unique elements, fast membership testing (`in`) → deduplication, fast "have I seen this before" checks (file 39 Part 3 Q13's exact pattern).
- **Dict** — key-value mapping, fast key lookup → configuration, JSON-like structured data, counting/grouping.

### Q6. What is the difference between `@staticmethod` and `@classmethod`?

**Answer:** Covered with an example in Part 3 §3. `@staticmethod` takes no automatic first argument at all — it's just a plain function namespaced inside the class for organizational purposes. `@classmethod` takes `cls` (the class itself) as its automatic first argument — used for alternative constructors (a `from_json()` classmethod building an instance from parsed JSON, for example) or logic that needs to reference the class itself (including a subclass, via `cls`, rather than the hardcoded original class name).

### Q7. What is the difference between `*args` and `**kwargs`?

**Answer:** Covered with an example in Part 1 §6. `*args` gathers extra **positional** arguments into a `tuple`; `**kwargs` gathers extra **keyword** arguments into a `dict`. Both are most commonly used in wrapper/decorator functions (Part 7 §1) that need to transparently forward whatever arguments they receive to another function, without needing to know that function's exact parameter signature ahead of time.