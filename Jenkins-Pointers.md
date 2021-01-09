Pointers:
* Check this [link](https://github.com/pogo420/DevopsLearning/blob/master/JenkinsLearning/Jenkinsfile) for examples.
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
* **How to test Jenkins file without checked in?**
   * Go to build history, click build and go to replay, modify the Jenkinsfile and check the behavior. 
* We can also restart a stage as well in a pipeline.
* We can trigger build by push notification or polling. Actually both are configured as VCS push can be non reliable some times.
* Best approach is copy from existing pipelines. In projects.
***
***Conditionals*** 
* _post_ declaration Will be executed after the pipeline stages are executed and can have conditions:
   * always
   * success
   * failure

* _when_ block is used in managing conditions for stage. If expression inside _when_ is true that stage is executed.
* _expression_ block is needed inside _when_ block for evaluation.
* To detect whether files under a directory is changed or not, use:
```
when 
{ 
  changeset "directory_under_repo_root/**" 
}
```

* All `and` check

```
allOf {
  expression{env.BRANCH_NAME != 'master'}
  expression{env.AUTO_BUILD == true} 
}
```

* All `or` check replace it with `anyOf`
```
anyOf {
  expression{env.BRANCH_NAME != 'master'}
  expression{env.AUTO_BUILD == true} 
}
```
* Stages are executed in parallel if _parallel_ block is used.
* Check this [link](https://medium.com/@MichaKutz/conditionals-in-a-declarative-pipeline-jenkinsfile-d1a4a44e93bb) for conditionals.

***
***Env variables*** 
* Quick check for jenkins builtin variables: `jenkins_server_url/env-vars`
* To define in pipeline use 
```
environment{
    ENVVAL = "data"
    ENVVAL2 = credentials("cred_id")
}
```
* **Use double quotes to substitute environmental varables** example -> `"mysql:$TAG_NAME"`
* environmental block be defined outside _stages_ or inside _stage_.
* When defined in stage its scope is within the stage.
* IMP: `credentials` and `credentials binding` plugins are must for plugin operations.
***
***Parameters***
* Its used to receive external configurations in pipeline.
* check the example [link](https://github.com/pogo420/DevopsLearning/blob/master/JenkinsLearning/Jenkinsfile).
* When code is checked with parameters, _build with parameters_ is enabled. 