## Install dependencies
```
pip install setuptools
pip install wheel
pip install twine
```
## Release the Package
```
python setup.py bdist_wheel
python -m twine upload --repository pypi dist/*
#python -m twine upload --repository pypitest dist/*
```

To upload you have to make sure that `C:\Users\UserName\.pypirc` / `~/.pypirc` contains:
```
[distutils]
index-servers =
  pypi
  pypitest

[pypi]
username: Cyberbotics
password: password

[pypitest]
repository: https://test.pypi.org/legacy/
username: Cyberbotics
password: password
```