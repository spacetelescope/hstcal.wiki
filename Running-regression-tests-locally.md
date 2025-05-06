Download and configure `jfrog` as laid out in https://github.com/spacetelescope/jwst/wiki/Maintaining-Regression-Tests .

To set up local checkout of "big data" to `$HOME` (though it is preferable to store them to a disk that is physically close to the CPU, e.g., `/internal/1`):

```sh
$ mkdir ~/test_bigdata
$ mkdir ~/test_bigdata/scsb-hstcal
$ cd ~/test_bigdata/scsb-hstcal
$ jfrog rt dl "scsb-hstcal/dev/*" ./
$ export TEST_BIGDATA=$HOME/test_bigdata/
```

To run all the tests from `hstcal` source checkout root directory:

```sh
$ pytest tests/ --bigdata --slow  --basetemp=/path/to/pytest_output/
```