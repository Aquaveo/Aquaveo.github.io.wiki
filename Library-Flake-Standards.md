Our libraries adhere to strict flaking standards. We use several flake plugins to make sure that our libraries are as clean as possible.

The list of included flake plugins is the following:
- flake8-docstrings 
- flake8-bugbear 
- flake8-import-order 
- pep8-naming 

The Flake Command
=================

```bash
flake8 --exclude .tox,.git,__pycache__,_package/tests/files/*,pydocs/source/conf.py,build,dist,tests/fixtures/*,*.pyc,*.egg-info,.cache,.eggs --ignore=D200,D212 --max-line-length=120 --docstring-convention google --isolated --import-order-style=appnexus --application-import-names=xms.core --application-package-names=xms --count --statistics _package
```

We are using several flags to show data about the library we are flaking
- **ignore:** We are ignoring errors D200 because we want to allow one line doc strings on multiple lines. and We ignore D212 because we want a blank line to start a multi line docstring.
- **max-line-length:** We adhere to a max line length of 120 characters.
- **docstring-convention:** We use the google style docstrings.
- **isolated:** Do not use tox or configuration files. This ensures that we follow a strict adherence to the standards set by Aquaveo .
- **import-order-style:** This enforces having a blank line between standard python libraries, 3rd party libraries, Aquaveo  libraries, and local files.
- **application-import-names:** The imports that should be part of the local imports
- **application-package-names:** The imports that should be part of the Aquaveo library imports.
- **count:** Show the number of flake errors.
- **statistics:** Show how many of each type of flake error are present in the library.