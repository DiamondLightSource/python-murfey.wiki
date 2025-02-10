## Murfey package installation

The `murfey` package is hosted on [PyPI](https://pypi.org/project/murfey/) and can be installed into a given Python environment via `pip`. Depending on whether Murfey is being installed to be run on the client PC or as a server, you can install the additional needed dependencies by specifying keys:

1. Client-side
```text
$ python -m pip install murfey[client]
```
2. Client-side (running an instrument server)
```text
$ python -m pip install murfey[client,instrument-server]
```

3. Server-side
```text
$ python -m pip install murfey[server]
```

We would recommend using a [conda environment](https://docs.conda.io/projects/conda/en/latest/user-guide/getting-started.html) or similar rather than the system Python.

## Environment variables

The Murfey server must be run in an environment with the following environment variables present:

* `MURFEY_MACHINE_CONFIGURATION` (path to Murfey machine configuration yaml)
* `MURFEY_SECURITY_CONFIGURATION` (path to Murfey security configuration yaml)
* `ZOCALO_CONFIG` (path to Zocalo configuration yaml)
* `ISPYB_CREDENTIALS` (optional, path to ISPyB credentials file)