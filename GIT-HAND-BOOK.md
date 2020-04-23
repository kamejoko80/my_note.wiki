**GIT HANDBOOK**

How to revert repo to the specified commit ID (cm_id)

$ git reset --hard cm_id

$ git push --force

Merging an upstream repository into your fork

$ git checkout master

$ git pull https://github.com/ORIGINAL_OWNER/ORIGINAL_REPOSITORY.git BRANCH_NAME

$ git push origin master

Checkout head begined commit id outside git repo:

git --git-dir=repo/.git checkout 3f9809b0