## Download the codes

```
git clone https://github.io/dlccyes/LF2.git
```

## Setup AWS

1. Register an account, download AWS CLI and configure it.
2. Add `AdministratorAccess-AWSElasticBeanstalk` policy to your group in IAM

## Download Elastic Beanstalk CLI

See <https://github.com/aws/aws-elastic-beanstalk-cli-setup>

## Initialize your app

```
eb init -p python-3.7 <app_name>
```

It will generate `.elasticbeanstalk/config.yml`. (This repo already have it, but it might not be what you want.)

## Create Elastic Beanstalk environment

You can do this with CLI or Elastic Beanstalk console.

### With CLI

```
eb create <something>-env
```

You can supply other details as well, domain name for example. See <https://docs.aws.amazon.com/elasticbeanstalk/latest/dg/eb3-create.html>.

Your codes will be deployed during this step.

### With Console

Go the console -> Create a new environment -> fill in the blanks

## Deploy

When you want to deploy again, do

```
eb deploy
```

## Troubleshooting

If your app doesn't work after deploying to the env, go to eb console (web UI) -> your environment -> Configuration -> Software -> Edit -> WSGIPath and make sure the value is `application`.