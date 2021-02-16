Pointers:
* Perfect for batch processing.
* `CronJobs` can be scheduled.
* format:
```
apiVersion: 
kind:
metadata:
  name:
spec:
  completions: 3 # Total pods till end.
  parallelism: 3 # Parallel instance of jobs.
  template:
    ...
```