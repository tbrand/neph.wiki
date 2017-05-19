You can specify sources of the job. If the sources haven't been updated, the job will not be triggered. The feature is inspired by `make` command.

Here is an example.
```yaml
main:
  command:
    gcc -o bin/run src/run.c
  src:
    src/run.c
```