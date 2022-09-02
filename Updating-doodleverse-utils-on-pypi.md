These instructions are for maintainers who have a pypi account:

First, submit your local changes to github the usual way (git add/commit/push)

Second, on github, create a new release

Third, locally:

```
git fetch
git checkout nameoftag (e.g. v0.0.1-beta)
python setup.py sdist bdist_wheel
twine upload dist/* --verbose
git switch -
git clean -xfd
```