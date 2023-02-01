### Clone an exisiting repo

`git clone url-of-repo`

### Pick new updates from remote repo
Assuming you need pick up what others have done on the repo, you pull

`git pull`



### Branching
You typically can create a branch and can switch between branches as needed

View branches (* is the active one)

`git branch`


### Create branch

`git branch branch-name`

### Switch to (checkout) another branch

`git checkout branch-name`

### Merge branches
Say you had branched( off of main) and worked and are ready to merge back to (say)main. You do a merge.
You perform the merge from main (ie you have to be in branch you want to merge into, typically main).
Say you have been working on dev and are ready to merge to main. The steps could be as follows:

`git branch`

`git checkout main`

`git merge dev`

### Push to repo

Generally, you work on branch that is not the main branch.

Generally, you push to main branch or  (own) branch.

Assumes origin is set (e.g current repo was a clone), otherwise set origin first (ie URL of remote repo)

`git push origin main`

***

### [Optional] Create branch dev2 and check it out( ie switch to it) a the same time
You can combine the two steps into one by

`git checkout -b dev2`

### [Optional] make current branch the main main

Note: this change is only in local repo, you need do more to update in remote

`git branch -M main`

### [Optional] Checkout a remote branch
You need to fetch and then checkout a remote(eg another dev's) branch

`git fetch --all`

`git checkout <the-remote-branch>`

Old git style of the above process same was
`git checkout -b <the-remote-branch> origin/<the-remote-branch>`