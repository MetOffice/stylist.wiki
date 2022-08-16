# Making a Release

 * Create branch
 * Update `source/stylist/__init__.py` with release version number
 * Update `README.md`
 * Create and close change request
 * Tag release
 * Create source package `python3 setup.py sdist`
 * Create "wheel" package `python3 setup.py bdist_wheel`
 * Upload to PyPI `python3 -m twine dist/*`
 * Update `source/stylist/__init__.py` with development version number

CondaForge will detect the package has changed on PyPI and automatically create a patch.

An attempt was made to capture this in a GitHub workflow but it looks like it might well be more trouble than it's worth.