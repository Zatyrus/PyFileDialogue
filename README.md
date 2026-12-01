# py-file-dialog

**Add file and folder selection to your Python scripts with a few lines of code.**

`py-file-dialog` wraps Python's `tkinter` file dialogs in five small functions.
Choose input files, select a data directory, or ask where to save results without
building a graphical interface yourself. It is useful for analysis scripts and
small desktop utilities that would otherwise need hard-coded paths.

[![Python 3.12+](https://img.shields.io/badge/python-3.12%2B-blue)](https://www.python.org/)
[![PyPI](https://img.shields.io/pypi/v/py-file-dialog)](https://pypi.org/project/py-file-dialog/)
[![License: Apache 2.0](https://img.shields.io/badge/license-Apache%202.0-blue)](LICENSE)

[Installation](#installation) · [Tutorial](#tutorial) ·
[Development](#development) · [License](#license)

## Installation

Requires **Python 3.12+**, a working `tkinter` installation, and a graphical
desktop session. There are no third-party Python runtime dependencies.

Once the package is published on PyPI, install it with:

```sh
python -m pip install py-file-dialog
```

Or add it to a project managed with [uv](https://docs.astral.sh/uv/):

```sh
uv add py-file-dialog
```

The installation name uses hyphens (`py-file-dialog`); Python imports use
underscores (`py_file_dialog`). Until the PyPI release, use the
[development installation](#development) below.

To check that Tkinter works in your Python environment, run:

```sh
python -m tkinter
```

A small test window should open. If Tkinter is missing, follow your Python
distribution's instructions for installing Tcl/Tk support; installing this
package does not supply it. The project was written for Windows file dialogs.
Tkinter is also available on macOS and Linux, but this repository does not
document testing on those platforms. A headless server needs a graphical display
to show the dialogs.

## Tutorial

Each dialog waits for your selection and returns a path or collection of paths.
The examples below can be saved as Python scripts and run on your desktop.

### Select a file

Choose a CSV file and use its path in the rest of your analysis:

```python
from pathlib import Path
from py_file_dialog import call_file

filename = call_file(
    title="Select a measurement file",
    filetypes=[("CSV files", "*.csv"), ("All files", "*")],
)

if filename:
    path = Path(filename)
    print(f"Selected: {path.name}")
else:
    print("No file selected.")
```

`filetypes` contains `(label, pattern)` pairs. Check the returned value before
using it: cancelling a single-file, directory, or save dialog returns an empty
string.

### Select multiple files

```python
from py_file_dialog import call_multiple_files

filenames = call_multiple_files(
    title="Select measurement files",
    filetypes=[("CSV files", "*.csv"), ("All files", "*")],
)

if filenames:
    for filename in filenames:
        print(filename)
else:
    print("No files selected.")
```

Tkinter normally returns a tuple of paths, including when you select just one
file. An empty result means the dialog was cancelled.

### Select a directory

```python
from pathlib import Path
from py_file_dialog import call_directory

directory = call_directory(title="Select an experiment directory")

if directory:
    for path in Path(directory).iterdir():
        if path.is_dir():
            print(path)
```

The convenience function `call_subdirectories(title="Select an experiment")`
combines directory selection with listing its immediate subdirectories; it does
not search recursively. In the current implementation, cancelling that function
raises `FileNotFoundError`. Use the guarded example above when cancellation
should simply end the operation.

### Choose where to save results

```python
from pathlib import Path
from py_file_dialog import call_save_as_file

filename = call_save_as_file(
    title="Save analysis results",
    initialfile="results.csv",
    defaultextension=".csv",
    filetypes=[("CSV files", "*.csv")],
    confirmoverwrite=True,
)

if filename:
    Path(filename).write_text("time,value\n0,1.0\n1,2.0\n", encoding="utf-8")
    print(f"Saved: {filename}")
```

The save dialog **only returns a destination path**. Your code writes the file,
as shown above. `confirmoverwrite=True` requests confirmation when an existing
destination is selected.

## Development

Install [uv](https://docs.astral.sh/uv/getting-started/installation/), then clone
the repository and create the development environment:

```sh
git clone https://github.com/Zatyrus/py-file-dialog.git
cd py-file-dialog
uv sync
```

`uv sync` creates `.venv` and installs the package in editable mode, so changes
under `src/py_file_dialog/` are available without reinstalling. It also creates
`uv.lock` if one is not present.

Check Tkinter in this environment:

```sh
uv run python -m tkinter
```

Save a tutorial example as `example.py` in the project root and run it with:

```sh
uv run python example.py
```

There is no need to activate the virtual environment manually. To build a wheel
and source distribution:

```sh
uv build
```

Bug reports and contributions are welcome through
[issues](https://github.com/Zatyrus/py-file-dialog/issues) and pull requests.
For dialog problems, include your operating system, Python version, and a small
example that reproduces the issue.

## License

`py-file-dialog` is licensed under the [Apache License 2.0](LICENSE).
