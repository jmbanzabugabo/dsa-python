# dsa-python: learn data structures by building and running them

Companion code for the textbook *Data Structures and Algorithms with Python: A Learning-by-Doing Approach* (Second Edition) by Dr. Jean Baptiste Mbanzabugabo, and an open learning module in its own right.

- **`src/dsa/`**: a tested library, one module per chapter, in which every structure is built from scratch and compared with Python's standard library.
- **`examples/`**: every demonstration printed in the book, as a runnable script (`chNN_demoK.py`), 85 in all.
- **`notebooks/`**: one Jupyter lab notebook per chapter, with the demonstrations as predict-run-modify activities.
- **`tests/`**: 89 automated tests that check every module, including the first edition's worked examples.

Every listing and every printed output in the book comes from this code.

## Download

- GitHub: **https://github.com/jmbanzabugabo/dsa-python** (green **Code** button, then **Download ZIP**, or `git clone https://github.com/jmbanzabugabo/dsa-python.git`)
- Author's website: **https://my.bshub.us/dsa-python**

Both addresses give the same files. If one is unavailable, use the other.

## Quick start

Requires Python 3.12 or later. In a terminal, inside the `dsa-python` folder:

```text
python -m venv .venv
.venv\Scripts\activate             (Windows)
source .venv/bin/activate          (macOS / Linux)
python -m pip install -r requirements.txt
python -m pytest                   (runs every test)
python examples/ch08_demo4.py      (runs one demonstration)
jupyter lab notebooks              (opens the lab notebooks)
```

Use the library in your own code:

```python
import sys; sys.path.insert(0, "src")
from dsa.ch11_trees import BinarySearchTree
t = BinarySearchTree([40, 60, 50, 33, 11, 75])
print(list(t))        # [11, 33, 40, 50, 60, 75]
```

## Chapters

| Ch. | Topic | Ch. | Topic |
|---|---|---|---|
| 1 | Introduction to data structures and algorithms | 9 | Queues |
| 2 | Algorithm analysis and recursion | 10 | Hash tables |
| 3 | Python's memory model: references, objects and mutability | 11 | Trees and binary search trees |
| 4 | Arrays and array operations | 12 | Heaps, priority queues and heap sort |
| 5 | Searching | 13 | Graphs |
| 6 | Sorting | 14 | Algorithm design strategies |
| 7 | Linked lists | 15 | Data structures and algorithms in the age of AI |
| 8 | Stacks | | |

## For instructors

Each notebook maps to one week of a typical course: students predict each output before running it, then modify the library and use the tests to check their changes. The tests can also grade programming work automatically, on your own computer, in a computer lab or through a learning management system.

The Instructor's Manual and the exercise solutions are not in this repository. Instructors who adopt the book can request them, free of charge, from the author at jm22cf@fsu.edu or s2baptiste@gmail.com .

## Licence

- Code (`src/`, `tests/`, `examples/`): MIT License, see `LICENSE`.
- Lab notebooks (`notebooks/`): Creative Commons Attribution 4.0 International (CC BY 4.0), see `LICENSE-CONTENT.md`.

The textbook's text is not part of this repository and is not covered by these licences.

## Citing and contributing

See `CITATION.cff` to cite these materials and `CONTRIBUTING.md` to report problems or suggest improvements.

Author: Dr. Jean Baptiste Mbanzabugabo, Florida State University · jm22cf@fsu.edu · s2baptiste@gmail.com · https://my.bshub.us
