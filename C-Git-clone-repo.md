### Clone an exisiting repo

`git clone url-of-repo`

### Branching
View branches (* is the active one)

`git branch`


### Create branch

`git branch branch-name`

### Switch to (checkout) another branch

`git checkout dev`

### [Optional] Create branch dev2 and check it out( ie switch to it)
`git checkout -b dev2`

### [Optional] make current branch main

Note: this change is only in local repo, you need do more to update in remote

`git branch -M main`

### Push to repo

Generally work on branch not main
Generally, push to own branch or main

Assumes origin is set ( eg current repo was a clone)

`git push origin main`