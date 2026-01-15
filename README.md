# When to Use This

If you encounter a writable `__pycache__` directory containing `.pyc` files, this script allows you to automatically poison one of them with your custom bytecode.

> Important: This only works with timestamp-based .pyc cache files. These files rely on a weak validation mechanism. For more details, see
[this article](https://realpython.com/python-pycache/#whats-inside-a-cached-pyc-file)


# Potential Impact

If a Python script is executed via crontab, sudo, or any other privileged context, and:

- the script imports cached modules,
- the corresponding `__pycache__` directory is writable,

then it is possible to execute arbitrary commands as the user running the script, including `root`.

# PoC (Browsed machine on HTB)

https://github.com/user-attachments/assets/080b9fcb-c8f9-4d4a-9a87-bc39796cf326
