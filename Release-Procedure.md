# Release procedure

* Make sure all tests pass at https://travis-ci.org/eider-rpc/eider-py
* Increment `__version__` in `eider.py`
* `venv/bin/python setup.py sdist`
* `venv/bin/twine upload dist/eider-x.x.x.tar.gz`
* Verify upload to https://pypi.org/project/eider/
* Commit locally
* Push to GitHub
* Create new release and tag at https://github.com/eider-rpc/eider-py/releases
