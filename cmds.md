# OGER commands

The installation process should provide an executable `oger`, which is the common starting point for a number of command-line tools.
Type `oger `_`CMD`_, followed by command-specific options, to run the desired tool:

```
oger run       # run an annotation job
oger serve     # start a REST API server
oger eval      # determine annotation accurateness
oger test      # run software tests
oger version   # print the version number
```

To see a list of available options for each command, run eg. `oger serve -h`.

## Alternative call

As an alternative to the `oger` executable, you may run `python3 -m oger `_`CMD`_.
This might be useful if OGER was not installed through `pip`.

In order for this to work, Python must be able to locate the `oger` package.
This is given if the parent directory of the `oger` directory is the working directory or if it is listed in the `PYTHONPATH` environment variable.

## Detailed documentation

Detailed documentation exists for the following commands:

* [`oger run`](cmds/run)
* [`oger serve`](cmds/serve)