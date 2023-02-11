## Github Webhooks 

A way for github to communicate with build clients about changes in the repo

### Create webhook

Go to the repo
Select Settings -> Webhooks-> Add webhook

Paylorad URL: the URL of the jenkins listening to the changes, with context /github-webhook/

Indicate the events  of interest, eg push or commit.

### Jenkins job

Select trigger type of webhook

Test: make a change in the repo, eg push or edit a file

Should begin the Jenkins job


