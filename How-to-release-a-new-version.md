1. Bump up the version number in `nflows/version.py` and `download_url` field in `setup.py`.
2. Create a new GitHub release at https://github.com/bayesiains/nflows/releases, creating a new tag named `vX.XX`.
3. Run `python setup.py sdist`.
4. Run `twine upload dist/*`, using PyPI credentials when asked.
5. Test that worked: `pip install nflows --upgrade`.

More details: https://medium.com/@joel.barmettler/how-to-upload-your-python-package-to-pypi-65edc5fe9c56