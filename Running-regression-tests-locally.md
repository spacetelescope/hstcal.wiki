Build `calxxx` and install test dependencies as instructed in https://github.com/spacetelescope/hstcal/blob/main/INSTALL.md .

Set up environment variables and CRDS as instructed in https://github.com/spacetelescope/hstcal/blob/main/README.md . Example:

```sh
export jref="/grp/crds/cache/references/hst/"
export iref="/grp/crds/cache/references/hst/"
export oref="/grp/crds/cache/references/hst/"
export CRDS_PATH="/path/to/local/crds_cache"
export CRDS_SERVER_URL="https://hst-crds.stsci.edu"
```

Download and configure `jfrog` as laid out in https://github.com/spacetelescope/jwst/wiki/Maintaining-Regression-Tests .

To set up local checkout of "big data" to `$HOME` (though it is preferable to store them to a disk that is physically close to the CPU, e.g., `/internal/1`):

```sh
$ mkdir ~/test_bigdata
$ mkdir ~/test_bigdata/scsb-hstcal
$ cd ~/test_bigdata/scsb-hstcal
$ jfrog rt dl "scsb-hstcal/dev/*" ./
$ export TEST_BIGDATA=$HOME/test_bigdata/
```

The `scsb-hstcal` directory layout is as follows:

```
scsb-hstcal
  environment  (dev or n.n.n)
    instrument (acs | wfc3 | stis)
      detector (acs: hrc | sbc | wfc, wfc3: ir | uvis)
        input
        truth
```

To run all the tests from `hstcal` source checkout root directory:

```sh
$ pytest tests/ --bigdata --slow  --basetemp=/path/to/pytest_output/
```