# What options can we use in neph?

Here is a result of `neph --help`.
```
Basic usage: neph [options]
    -j JOB, --job=JOB                Specify a job name to be executed (Default is  main)
    -y CONFIG, --yml=CONFIG          Specify a location of neph.yml (Default is neph.yml)
    -m MODE, --mode=MODE             Log modes [NORMAL/CI/QUIET] (Default is NORMAL)
    -v, --version                    Show the version
    -h, --help                       Show this help
Action: neph [action]
    neph clean     - Cleaning every caches
    neph uninstall - Uninstalling neph command
```

There are 2 actions except the default action.
 - `neph clean` is to clean all caches located at `.neph`.
 - `neph uninstall` is to uninstall neph command itself.