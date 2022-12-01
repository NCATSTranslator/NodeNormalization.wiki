## Running the Tests

NodeNormalization tests leverage Docker via [TestContainers](https://testcontainers-python.readthedocs.io/en/latest/), so having _docker_ & _docker-compose_ installed is a prerequisite to running the tests.

The tests can be run with the following command:
```shell
pytest -svv tests
```
Also ensure that there are no running instances of the NodeNormalizer in Docker.  The following should not return any results:
```shell
docker container ls | grep node-norm
```
