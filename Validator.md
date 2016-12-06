The Validator tool implements the [[validation process]] and gives information about DS Knowledge Model data validity and interoperability. 

## Basic information

* [Python 3](https://www.python.org)
* [pytest](http://docs.pytest.org/en/latest/)
  * [warnings](https://pypi.python.org/pypi/pytest-warnings)
  * [sugar](https://pypi.python.org/pypi/pytest-sugar)
* Dependencies:
  * [jsonschema](https://pypi.python.org/pypi/jsonschema)

## Improvements

Ideas and goals for the future:

* do smaller and simpler tests (even if it means a higher computational complexity in total)
* refactor the style (maybe OOP?)
* validate by older schemas (using the `formatversion` attribute)
* use a nicer error messages for `jsonschema` exceptions
* make some "lang" file with error strings
* extension/precondition loop detection

## Documentation

Will be soon (when the first "full" version of the validator will be finished)

## Other resources

* [jsonschema - Handling Validation Errors](http://python-jsonschema.readthedocs.io/en/latest/errors/)
* [pythontesting.net - pytest introduction](http://pythontesting.net/framework/pytest/pytest-introduction/)
* [Travis CI - Building a Python Project](https://docs.travis-ci.com/user/languages/python/)