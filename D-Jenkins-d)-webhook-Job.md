## Github Webhooks 

A way for github to communicate with build clients about changes in the repo

### Create webhook

Go to the repo
Select Settings -> Webhooks-> Add webhook

Paylorad URL: the URL of the jenkins listening to the changes, with context /github-webhook/

For example, assuming the IP address of the Jenkisn machine is 127.0.0.1, the payload will be

 `http://127.0.0.1:8080/github-webhook/`

Indicate the events  of interest, e.g everything, or push.

### Jenkins job

Create a Jenkins job that is to be triggered by a webhook

Create a new Job

Select Git as SCM source,  provide the URL of the repo where you set the webhook

Select trigger type of webhook

### Test if it works

Make a change in the repo, e.g 

* do push or 
* simply edit a file in the repo

That action on github should begin the Jenkins job


