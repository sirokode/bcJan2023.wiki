### Triggers

What triggers the Jenkins job

Most common(highly utilized ) triggers are:

1. GitHub Webhook
1. Build after other jobs are built
1. Remote triggers(from scripts) 

### Example: Remote Trigger

Create a Jenkins users

Create a remote triggered job, save URL

For example, a job called remote_call with token value TOKEN_NAME would be called as

`EG: JENKINS_URL/job/remote_call/build?token=TOKEN_NAME`

Provide URL to a user

