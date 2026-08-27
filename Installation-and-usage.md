## Installation

Griddy can be installed by simply cloning this repository.
You will also need the following Python libraries, which can be installed via Pip.
* [Frozendict](https://pypi.org/project/frozendict/)
* [Lark](https://pypi.org/project/lark/)
* [PuLP](https://pypi.org/project/PuLP/)
* [Python-sat](https://pypi.org/project/python-sat/)
* [Pygame-ce](https://pypi.org/project/pygame-ce/), [Pygame-GUI](https://pypi.org/project/pygame-gui/) and [NumPy](https://pypi.org/project/numpy/) (if you wish to run the visualizer)

The repository contains two script files, `pip-installs.bat` for Windows and `pip-installs.sh` for Linux, which automatically install these.
The latter script can be invoked with `-t` to avoid installing the packages specific to the visualizer.

Griddy can also be installed as a Python package.
This is a work in progress.

## Usage

The main file of the project is `src/griddy/griddy.py`.
To run a Griddy script, save it into a text file and run

```
python griddy.py path/to/script
```

or, depending on your setup and operating system,

```
python3 griddy.py path/to/script
```

from a console in the directory that contains `diddy.py`.
Note that Griddy requires Python 3.

Griddy is (supposed to be) multi-platform software.
It has been tested on Windows 10, Windows 11 and Debian Linux with Python 3.9.
Earlier versions of Python 3 may or may not be compatible.

## Troubleshooting

If you get a `ModuleNotFoundError`, it may be caused by having more than one version of Python installed.
You can try creating a separate [Python virtual environment](https://docs.python.org/3/library/venv.html) for Griddy to make sure you're using a consistent version.
Do this by running the command

```
python -m venv .
```

from a console in the Griddy directory.

Alternatively, you can try adding the `src/griddy` directory to the `PYTHONPATH` environment variable.
Note that modifying `PYTHONPATH` permanently is not recommended.