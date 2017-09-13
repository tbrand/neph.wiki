# Can we import other configuration files?

Use `import` feature. Let me assume you already have a `awesome.yml` like this.
```yaml
awesome_job:
  command:
    echo "This is a really awesome!!"
```

And import it into your neph.yml.
```yaml
import:
  - awesome_job

main:
  command:
    echo "Executed awesome job..."
  depends_on:
    awesome_job
```