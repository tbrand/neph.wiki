# How can I ignore the error of the job?
You can proceed the execution of the series of the jobs even if some jobs in it will be failed.

Here is an example.
```yaml
main:
  command:
    echo "come here!"
  depends_on:
    omg_job

omg_job:
  command:
    omg
  ignore_error:
    true
```
Here, `omg_job` will be failed since there is no valid command named `omg`. But main job will be triggered since `neph` will ignore the error of the `omg_job`.