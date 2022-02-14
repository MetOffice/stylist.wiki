# Making a Release

 * Create branch
 * Update `source/stylist/__init__.py` with new version number
 * Update `README.md`
 * Create and close change request
 * Create source package `python3 setup.py sdist`
 * Create "wheel" package `python3 setup.py bdist_wheel`
 * Upload to PyPI `python3 -m twine dist/*`

Version 0.1 had been uploaded to Anaconda.org but I don't use it and don't know how to update it. Anyone looking to add instructions please do so.

