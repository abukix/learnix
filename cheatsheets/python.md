# Python cheatsheet

Quick syntax lookup for daily work. Explanations live in the [Python notes](../devops/01-python/00-overview.md).

## Variables and types

**What it is:** A variable is a name that points to a value. The type is the kind of value, such as text or a number.\
**Common use:** storing hostnames, ports, limits, and settings so you can reuse them.

```python
name = "web-01"      # str
cpu = 85             # int
load = 1.5           # float
healthy = True       # bool
owner = None         # no value

type(cpu)            # <class 'int'>
int("85")            # 85
str(85)              # "85"
float("1.5")         # 1.5
```

## Operators

**What it is:** Symbols that calculate, compare, or combine values.\
**Common use:** checking limits, working out percentages, and combining conditions.

```python
7 / 2                # 3.5   division
7 // 2               # 3     floor division
7 % 2                # 1     remainder
2 ** 3               # 8     power

cpu == 85            # equal (one = assigns, two compare)
cpu != 90            # not equal
80 <= cpu < 90       # range check
healthy and cpu < 90 # also: or, not
owner is None        # the right way to check for None
```

## Strings

**What it is:** Text inside quotes. String methods return a new string and never change the original.\
**Common use:** cleaning up log lines, building messages, and searching text.

```python
line = "  ERROR disk full  "

line.strip()                    # "ERROR disk full"
line.lower()                    # "  error disk full  "
line.split()                    # ["ERROR", "disk", "full"]
line.replace("disk", "memory")  # "  ERROR memory full  "
"ERROR" in line                 # True
name.startswith("web")          # True
",".join(["a", "b"])            # "a,b"

f"{name} is at {cpu}%"          # "web-01 is at 85%"
f"{load:.2f}"                   # "1.50"  two decimals
```

## Conditionals

**What it is:** Code that runs only when a condition is true. Python checks from top to bottom and runs the first match.\
**Common use:** alert levels, validating input, and skipping work that isn't needed.

```python
if cpu > 90:
    status = "critical"
elif cpu > 80:
    status = "warning"
else:
    status = "ok"
```

These count as false: `0`, `""`, `[]`, `{}`, `None`, `False`.

## Data structures

**What it is:** Containers that hold several values under one name.\
**Common use:** lists of servers, settings by name, and data returned by APIs.

| Type | Use it for | Example |
|---|---|---|
| List | Ordered items that change | `["web-01", "web-02"]` |
| Tuple | A fixed group of values | `("10.0.0.1", 443)` |
| Set | Unique items, fast lookups | `{"web", "db"}` |
| Dictionary | Looking up a value by key | `{"web-01": 85}` |

```python
servers = ["web-01", "web-02"]
servers.append("db-01")         # add to the end
servers[0]                      # "web-01"  first item
servers[-1]                     # "db-01"   last item
servers[0:2]                    # ["web-01", "web-02"]
len(servers)                    # 3
sorted(servers)                 # new sorted list

usage = {"web-01": 85, "db-01": 40}
usage["web-02"] = 95            # add or update
usage["web-01"]                 # 85, KeyError if missing
usage.get("web-99", 0)          # 0, default if missing
"db-01" in usage                # True, checks keys
```

## Loops

**What it is:** Code that repeats. `for` goes through items, and `while` repeats as long as a condition is true.\
**Common use:** running the same check on every server, reading files line by line, and retrying.

```python
for server in servers:
    print(server)

for host, percent in usage.items():
    print(host, percent)

for number, server in enumerate(servers, start=1):
    print(number, server)

for i in range(3):              # 0, 1, 2
    print(i)

retries = 0
while retries < 3:
    retries += 1
```

`break` leaves the loop. `continue` skips to the next item.

```python
high = [host for host, percent in usage.items() if percent > 80]
# ["web-01", "web-02"]
```

## Functions

**What it is:** A named block of code that takes inputs (arguments) and can return a result.\
**Common use:** reusing logic, and splitting a long script into small parts that are easy to test.

```python
def check(host, percent, limit=90):
    """Return a one-line status for a host."""
    if percent > limit:
        return f"{host}: HIGH"
    return f"{host}: ok"

check("web-02", 95)             # "web-02: HIGH"
check("web-02", 95, limit=98)   # "web-02: ok"
```

## Errors

**What it is:** Python raises an exception when something fails at runtime. `try` and `except` let you handle it instead of crashing.\
**Common use:** bad input, missing files, and failed network calls.

```python
try:
    port = int("abc")
except ValueError as error:
    print(f"bad port: {error}")
    port = 8080
```

Catch the specific error. A bare `except:` hides real bugs.

| Error | Usual cause |
|---|---|
| `NameError` | Typo, or used before it was assigned |
| `TypeError` | Wrong type, such as `"5" + 5` |
| `ValueError` | Right type, bad value, such as `int("abc")` |
| `KeyError` | Missing dictionary key |
| `IndexError` | List position does not exist |
| `AttributeError` | That value has no such method, often because it is `None` |
| `ModuleNotFoundError` | Not installed, or the wrong virtual environment |

Read a traceback from the bottom: the error first, then the line that caused it.

## Files and JSON

**What it is:** `open()` reads and writes files. JSON is a text format for structured data, and it maps closely to dictionaries and lists.\
**Common use:** reading logs, loading config, and handling API responses.

```python
import json
from pathlib import Path

with open("app.log", "w") as file:      # "w" overwrites, "a" appends
    file.write("INFO start\nERROR disk full\n")

with open("app.log") as file:           # line by line, safe for huge files
    errors = sum(1 for line in file if "ERROR" in line)

Path("app.log").exists()                # True

text = json.dumps({"cpu": 85})          # dictionary to JSON text
data = json.loads(text)                 # JSON text to dictionary
```

## Automation

**What it is:** `os.environ` reads environment variables, and `subprocess` runs other programs from Python.\
**Common use:** reading settings in containers and CI, and wrapping command-line tools.

```python
import os
import subprocess

env = os.environ.get("APP_ENV", "dev")  # environment variable with a default

result = subprocess.run(
    ["echo", "hello"], capture_output=True, text=True, check=True
)
result.stdout.strip()                   # "hello"
```

`check=True` raises an error if the command fails. Pass the command as a list, and avoid `shell=True` with input you don't control.

## Script starter

**What it is:** A basic layout for a script. The last `if` runs `main()` only when you run the file directly, not when you import it.\
**Common use:** starting any new script. The exit code tells cron, CI, or a shell whether it worked.

```python
import sys


def main():
    print("working")
    return 0                            # 0 means success, anything else is failure


if __name__ == "__main__":
    sys.exit(main())
```

## Terminal

**What it is:** Commands for running Python and managing packages. A virtual environment keeps each project's packages separate.\
**Common use:** setting up a project and installing what it needs.

```bash
python3 script.py                  # run a script
python3 -m venv .venv              # create a virtual environment
source .venv/bin/activate          # activate it
python -m pip install requests     # install a package into it
python -m pip freeze > requirements.txt
deactivate                         # leave it
```

## Common traps

**What it is:** Mistakes that look correct but behave in unexpected ways.\
**Common use:** check here when the code runs but the result is wrong.

- `b = a` on a list does not copy it. Both names point to the same list. Use `a.copy()`.
- `def add(x, items=[])` shares one list between calls. Use `items=None` and create the list inside.
- `input()` always returns text. Convert it before doing math.
- Don't name a file after a module, such as `json.py`. Your file gets imported instead.
