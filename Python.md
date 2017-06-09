# Version

Python 3.6

# Virtualenv

[virtualenv](https://virtualenv.pypa.io/en/stable/) is a tool to create isolated Python environments. The reason this is to ensure that the dependencies of different projects don't interfere with one another.

To install:
```sh
pip install virtualenv
```

To create a virtualenv:
```sh
virtualenv -p python3.6 .pyenv
```

and then activate your environment:
```sh
source .pyenv/bin/activate
```

Now, whenever you execute `python` it will be the right version and all `pip install`s will be local!

When you're done working in your environment, run:
```sh
deactivate
```


# Building

We will use `Makefile`s in addition to Python's own `setup.py` scripts to ensure ease of setup.

# Type annotations

use em