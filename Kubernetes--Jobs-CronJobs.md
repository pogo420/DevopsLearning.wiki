Pointers:
* Perfect for batch processing.
* `CronJobs` can be scheduled.
* format for jobs:
```
apiVersion: 
kind:
metadata:
  name:
spec:
  completions: 3 # Total pods till end.
  parallelism: 3 # Parallel instance of jobs.
  template:
    spec:
      ...
```
* format for CronJobs:
```
apiVersion: 
kind:
metadata:
  name:
spec:
  schedule: "   "
  jobTemplate:
    spec:
     completions: 3 # Total pods till end.
     parallelism: 3 # Parallel instance of jobs.
     template:
       spec:
         ...
```