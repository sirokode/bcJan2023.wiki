### Triggers

What triggers the Jenkins job

Most common(highly utilized ) triggers are:

1. GitHub Webhook
1. Build after other jobs are built
1. Remote triggers(from scripts) 

### Example: Remote Trigger

Create a Jenkins users

Create a remote triggered job, save URL


`EG: JENKINS_URL/job/remote_call/build?token=TOKEN_NAME`

Provide URL to a user

