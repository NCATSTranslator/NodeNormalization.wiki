## Running the Tests

NodeNormalization tests leverage Docker via [TestContainers](https://testcontainers-python.readthedocs.io/en/latest/), so having _docker_ & _docker-compose_ installed is a prerequisite to running the tests.

The tests can be run with the following command:
```shell
pytest -svv tests
```
Note that the tests leverage Docker, so ensure that no running instance of the NodeNormalizer is already running.