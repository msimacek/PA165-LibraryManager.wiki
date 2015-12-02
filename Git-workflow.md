# WorkFlow:

### Create new branch:

    (master)$ git pull 
    (master)$ git checkout -b "new_branch_name" 
    (new_branch_name)$

### Push branch to origin:

    (branch)$ git checkout master
    (master)$ git pull
    (master)$ git checkout branch
    (branch)$ git rebase master
    (branch)$ "solve merge conflicts"
    (branch)$ git push origin branch

### Edit branch:

If you have some fixes of your commits in branch or if there is a description which is done incorrectly, and you have not put it yet into remote repository, you can edit it by following this step:

    (branch)$ git rebase --interactive master

It allows you to edit completly your commits, but you can also delete your commits. All changes done by this are not reversable, so be very carefull with this tool.