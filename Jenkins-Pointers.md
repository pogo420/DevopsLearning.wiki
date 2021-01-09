Pointers:
* Multi branch project is used mostly.
* Credentials:
   * Its a plugin. check below for details.
   * Popular cred type
      * user/password.
      * token.
      * secret file.

|Type| scope|
|---|---|
|System| Only admin not visible in pipeline|
|Global| Visible in all pipelines|
|Folder/pipeline| Visible in pipeline where it's defined|

* We can run pipelines for selected branch by giving regex in discover branches.
* declarative version of jenkins file is used(Not as powerful as scripted groovy but easy to use) mostly.
* **What is _agent_ in Pipeline?**
   * It's an environment, where we execute the pipeline. More relevant in Jenkins hosted in cluster.
* **How to test Jenkins file without check in and run?**
   * Go to build history, click build and go to replay, modify the Jenkinsfile and check the behavior. 

