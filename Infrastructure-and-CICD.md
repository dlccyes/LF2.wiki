## Elastic Beanstalk

The backend & frontend is deployed to AWS EC2 with [Elastic Beanstalk](https://aws.amazon.com/elasticbeanstalk/), which handles all kinds of complicated things, including capacity provisioning, load balancing, auto-scaling, application health monitoring etc. 

## Github Action

We use Github Action to automate the process. When a new commit is pushed to the master branch and the specified files or directories are changed, a CICD procecss will be triggered. First, it will install the node dependencies and build the Vue app. Next, the specified files and directories will be zipped and uploaded to S3 bucket. Finally, a new  Elastic Beanstalk app version will be created with the zip file from S3 bucket and the environment will be updated.

### Cache

To make the static files built by node available in the next job, which zip all the related files and deploy, [cache](https://docs.github.com/en/actions/using-workflows/caching-dependencies-to-speed-up-workflows) is used. The key of the cache includes the SHA of the commit, so that a new cache is created for each commit triggering the job.