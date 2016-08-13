## Unit Testing

### Controller
There is a series of unit tests located in the [`server/tests`](https://github.com/IBM-Bluemix/logistics-wizard/tree/master/server/tests) folder of the controller repo. The test suites are composed using the Python [unittest framework][unittest_docs_url]. To run the tests, execute the following command:

  ```bash
  $ python server/tests/run_tests.py
  ```

The tests will print a dot for each successfully completed unit test. If a test fails for any reason, it will mark that test with either an F or E and print the reason for any failed tests after the test suites are all completed. For example, here is the output of a successfully complete [`test_demos_service.py`](https://github.com/IBM-Bluemix/logistics-wizard/blob/master/server/tests/test_demos_service.py) test:

  ```bash
  (venv) MyMac:logistics-wizard User$ python server/tests/test_demos_service.py 
  .......
  ----------------------------------------------------------------------
  Ran 7 tests in 30.597s
  
  OK
  ```

## Code Coverage Tests

### Controller
If you would like to perform code coverage tests as well, you can use [coveralls][coveralls_url] to perform this task. If you are using [Travis CI][travis_url] as your CI tool, simply replace `python` in your test commands with `coverage run` and then run `coveralls` as follows:

  ```bash
  $ coverage run server/tests/run_tests.py
  $ coveralls
  ```

To determine how to run coveralls using another CI tool or for more in-depth instructions, check out the [coveralls usage documentation][coveralls_usage_url].

<!--Links-->
[unittest_docs_url]: https://docs.python.org/3/library/unittest.html
[erp_github_url]: https://github.com/IBM-Bluemix/logistics-wizard-erp
[travis_url]: https://travis-ci.org/
[coveralls_url]: https://coveralls.io/
[coveralls_usage_url]: https://pypi.python.org/pypi/coveralls#usage-travis-ci