**Question:** Why does the "Clean up" cell from lesson 2.3, which Homework 2 also uses, fail with `FileNotFoundError: [Errno 2] No such file or directory: 'nebius'` when `nebius` works in my terminal?

**Answer:**

Jupyter was started without the CLI's folder on its PATH, for example from a terminal you
opened before installing the Nebius CLI.

Don't restart the kernel yet: "Clean up" uses the list of Jobs this kernel started. Run
`which nebius` in a terminal, then add a cell before "Clean up" with the folder it printed
(`~/.nebius/bin` is the installer's default):

```python
import os, shutil
os.environ["PATH"] += os.pathsep + os.path.expanduser("~/.nebius/bin")
print(shutil.which("nebius"))  # should print a path, not None
```

Run "Clean up" again, then check in a terminal that nothing is `RUNNING`:

```bash
nebius ai endpoint list
nebius ai job list
```

Next time, start Jupyter from a new terminal, for example with `uv run jupyter lab`.