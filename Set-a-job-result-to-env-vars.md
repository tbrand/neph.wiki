# Can we use the result of the job?
You can set a job result to environment variables that can be used in the next job.

See this example.
```yaml
main:
  command:
    echo "The result is $RESULT"
  depends_on:
    -
      job: ruby_job
      env: RESULT

ruby_job:
  command:
    ruby -e 'puts 1 + 5'
```
Here the result of `ruby_job` is '6'. The result is set to `$RESULT` and the result of `main` job is "This result is 6".