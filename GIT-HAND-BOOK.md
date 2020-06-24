**GIT HANDBOOK**

How to revert repo to the specified commit ID (cm_id)

$ git reset --hard cm_id

$ git push --force

Merging an upstream repository into your fork:

Refer to: https://help.github.com/en/github/collaborating-with-issues-and-pull-requests/syncing-a-fork

$ git remote -v

$ git remote add upstream https://github.com/ORIGINAL_OWNER/ORIGINAL_REPOSITORY.git

$ git fetch upstream

$ git checkout master

$ git merge upstream/master

$ git push -u origin master

Checkout head begined commit id outside git repo:

git --git-dir=repo/.git checkout 3f9809b0