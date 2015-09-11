## Code changes

Update the version in the following files.

```
/setup.py
/azure/storage/constants.py
```

The documentation configuration has two strings for version and release
```
/doc/conf.py
```

## Tests

The test recordings include the version number in the User-Agent header of each request. You may be able to find/replace those, or you may have to create new recordings.

In any case, make sure that the tests succeed in playback mode after you've incremented the version.

## Docs

### ReadTheDocs
- Trigger rebuild of readthedocs.org.  This should happen as part of a push, but if not you can post using the below:
```
curl -X POST http://azure-storage.readthedocs.org
```

### Azure Documentation

[http://azure.microsoft.com/en-us/develop/python/](http://azure.microsoft.com/en-us/develop/python/)

## Releases

[https://github.com/Azure/azure-storage-python/releases](https://github.com/Azure/azure-storage-python/releases)

- Create a new release, set the contents to the change log entry for the new version.

## Build

To build:
```
c:\python34\python setup.py sdist
cd dist
c:\python27\python -m pip wheel --no-index --no-deps <filename>.zip
c:\python34\python -m pip wheel --no-index --no-deps <filename>.zip
```

This will create the source distribution file in the `/dist` folder and the wheel files for Python 2.x and 3.x in the `/dist/wheelhouse` folder.

If you get an general error when creating the wheel, make sure that your `setup.py` files don't have a Unicode BOM.

## Python Package Index

Once you've uploaded to PyPI, there's no way to overwrite the package. In case of problems, you'll need to increment the version number. To make sure everything works fine, upload and then test installing from the test server first.


### Pip Cache

Beware of the pip cache!  If you see a message like this while testing installation of the package you've uploaded to pip:
```
Using cached azure_storage-0.20.0-py2.py3-none-any.whl
```

Then delete the %localappdata%/pip folder and test again.

### Test server

- Create an account for the test server
- Update .pypirc:
```
[test]
repository = https://testpypi.python.org/pypi
username = <yourusername>
password = <yourpassword>
```

To upload to the test server:
```
c:\python34\scripts\twine upload -r test dist\*.zip
c:\python34\scripts\twine upload -r test dist\wheelhouse\*.whl
```

Make sure you already have the dependencies installed, as they may not be found on the test server.
```
pip install azure-common
pip install python-dateutil
pip install requests
pip install futures (needed on python 2.x only)

```
To install from the test server:
```
pip install azure-storage -i https://testpypi.python.org/pypi --no-deps
```

### Production

To upload to production:
```
c:\python34\scripts\twine upload dist\*.zip
c:\python34\scripts\twine upload dist\wheelhouse\*.whl
```

To install from production:
```
pip install azure-storage
```

## Azure Bundle

The azure bundle package installs a specific version of the azure-storage package.

Contact the Azure SDK for Python team to update the azure bundle package.
https://github.com/Azure/azure-sdk-for-python/wiki/Bundle-update-process

## Publicity
- Post to python-announce-list@python.org
