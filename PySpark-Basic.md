
## Out of memory issue
Container killed on request. Exit code is 137
Container exited with a non-zero exit code 137. 

Add args in "spark-submit":
````python
'--executor-memory',
'96g',
````

