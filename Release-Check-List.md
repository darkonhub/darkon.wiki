## Release Check List

### Update version
* `/info.json`
* `/docs/src/version.rst`

### Build tox
```bash
$ tox
```

### Build for PYPI
```
# build
$ python setup.py bdist_wheel

# upload
$ twine upload dist/darkon-{{release version}}-py2.py3-none-any.whl
```

### Update Documentation on darkon.io
* build tox for doc `tox -e doc`
* copy all of contents in `{{darkon repo}}/docs/build/*` to `{{darkon.github.io repo}}:/.`
* push `{{darkon.github.io repo}}`