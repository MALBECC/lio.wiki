(go to [command summary](https://github.com/MALBECC/lio/wiki/Managing-Repositories#command-summary))

A repository is a complete copy of the code, its current branches and all its history. The main online repository of LIO is the github repository hosted here (MALBECC/lio), and developers will generally have their own github forks (USER/lio). These forks will basically act as mediators when sending changes to the official code (as well as online backups and sharing tool), but they will also have many local copies of their online repository in their workstations, so it is important to know how to keep all copies organized and in sync.

## Command Summary

### Cloning repositories:

You can clone repositories using https or ssh (you will need to set up the public key first). Replace the user_name, the local_name and the source path (MALBECC) as appropriate.

    # using https
    git clone https://[USER_NAME]@github.com/MALBECC/lio [LOCAL_NAME]
    
    # using ssh
    git clone git@github.com:MALBECC/lio.git [LOCAL_NAME]

### Known remotes:

You can check the remote repositories that your local one sees, and add new ones or change existing ones (change their name, change their address or delete them). Again, you can set things using https or ssh.

    git remote -v
    git remote add upstream https://[USER_NAME]@github.com/MALBECC/lio.git
    git remote rename [OLD_NAME] [NEW_NAME]
    git remote set-url upstream git@github.com:MALBECC/lio.git
    git remote rm [REMOTE_NAME]

### Linked branches:

You can list your local branches and your remote branches (or both at once). You can also see which remote branches are linked to your local branches and change their setup. How you do this last part may vary according to which version of git you have.

    git branch
    git branch -r
    git branch -a
    git branch -vv
    git branch --set-upstream [LOCAL_BRANCH] [REMOTE_REPO]/[REMOTE_BRANCH]
    git branch [LOCAL_BRANCH] --set-upstream-to=[REMOTE_REPO]/[REMOTE_BRANCH]
    git branch --unset-upstream [LOCAL_BRANCH]

### Update changes:

To safely update the references to your remotes, it is recommended **not to pull** directly (which may overwrite your local branches) but to **use fetch** instead. Then check those changes and only then update the branch. **Always try first to fast forward**; if you can't, double check changes before forcing a reset. You shouldn't be merging into new commits when updating changes like this.

    git fetch -p
    git diff [LOCAL_BRANCH] [REMOTE_REPO]/[REMOTE_BRANCH]
    git checkout [LOCAL_BRANCH]
    git merge -ff-only [REMOTE_REPO]/[REMOTE_BRANCH]
    git reset --hard [REMOTE_REPO]/[REMOTE_BRANCH]


## Relevant Sources

http://www.benjaminlhaas.com/blog/locally-and-remotely-renaming-branch-git

http://stackoverflow.com/questions/4753888/git-renaming-branches-remotely

http://stackoverflow.com/questions/6591213/how-do-you-rename-the-local-branch

https://git-scm.com/book/it/v2/Git-Branching-Remote-Branches
