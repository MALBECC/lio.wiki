(go to [command summary](https://github.com/MALBECC/lio/wiki/Managing-Repositories#command-summary))

A repository is a complete copy of the code, its current branches and all its history. The main online repository of LIO is the github repository hosted here (MALBECC/lio), and developers will generally have their own github forks (USER/lio). These forks will basically act as mediators when sending changes to the official code (as well as online backups and sharing tool), but they will also have many local copies of their online repository in their workstations, so it is important to know how to keep all copies organized and in sync.

## Command Summary

### Cloning repositories:

You can clone repositories using https or ssh (you will need to set up the public key first). Replace the user_name, the local_name and the source path (MALBECC) as appropriate.

    git clone https://[USER_NAME]@github.com/MALBECC/lio [LOCAL_NAME]
    git clone git@github.com:MALBECC/lio.git [LOCAL_NAME]

### Known remotes:

You can check the remote repositories that your local one sees, and add new ones or change existing ones (change their name, change their address or delete them). Again, you can set things using https (example below) or ssh.

    git remote -v
    git remote add upstream https://[USER_NAME]@github.com/MALBECC/lio.git
    git remote rename [OLD_NAME] [NEW_NAME]
    git remote set-url upstream git@github.com:MALBECC/lio.git
    git remote rm [REMOTE_NAME]

### Linked branches:

You can list your local branches, your remote branches (or both at once). You can also see which remote branches are linked to your local branches and change their setup. How you do this last part may vary according to which version of git you have.

    git branch
    git branch -r
    git branch -a
    git branch -vv
    git branch --set-upstream [LOCAL_BRANCH] [REMOTE_REPO]/[REMOTE_BRANCH]
    git branch [LOCAL_BRANCH] --set-upstream-to=[REMOTE_REPO]/[REMOTE_BRANCH]
    git branch --unset-upstream [LOCAL_BRANCH]

### Update changes:

To safely update your remote tracking, it is recommended not to pull directly but to fetch instead. Then check those changes and only then update the branch. Always try first to fast forward; if you can't, double check changes before forcing a reset. You shouldn't be merging into new commits when updating changes like this.

    git fetch -p
    git diff [LOCAL_BRANCH] [REMOTE_REPO]/[REMOTE_BRANCH]
    git checkout [LOCAL_BRANCH]
    git merge -ff-only [REMOTE_REPO]/[REMOTE_BRANCH]
    git reset --hard [REMOTE_REPO]/[REMOTE_BRANCH]


[ THIS SHOULD GO TO COMMITS]
LIO remote repositories on github are sacred; you should never rewrite its history or play with its configuration. What you do in your local repository, however, is up to you and you alone; but always remember, for as it is yours the freedom to do as you please with your repository, it is yours as well the responsibility to then make it comply with our standards when presenting your work back in our shared repository. At the end of the day, however you get there, what you have locally will have to agree with what there is in github or you won't be allowed to push (and you should never force a push that was not allowed).

Here are some tools you may find useful in handling the "conections" of your local branches; use them with care.


# FUENTES

* [Deleting Branches](https://makandracards.com/makandra/621-git-delete-a-branch-local-or-remote)
* [Archiving Branches](https://stackoverflow.com/questions/1307114/how-can-i-archive-git-branches)
* [Pushing tags](https://stackoverflow.com/questions/5195859/push-a-tag-to-a-remote-repository-using-git)
* [Where are tags in github](https://help.github.com/articles/working-with-tags/)
* [Listing tags](https://stackoverflow.com/questions/1064499/how-to-list-all-git-tags)
* [Refreshing the list of tags](https://stackoverflow.com/questions/36358265/when-does-git-refresh-the-list-of-remote-branches)

http://www.benjaminlhaas.com/blog/locally-and-remotely-renaming-branch-git

http://stackoverflow.com/questions/4753888/git-renaming-branches-remotely

http://solvedstack.com/questions/how-do-you-stop-tracking-a-remote-branch-in-git

https://gist.github.com/blackymetal/5782003

http://stackoverflow.com/questions/6089294/why-do-i-need-to-do-set-upstream-all-the-time

http://stackoverflow.com/questions/6591213/how-do-you-rename-the-local-branch

http://stackoverflow.com/questions/3046436/how-do-you-stop-tracking-a-remote-branch-in-git

http://www.gitguys.com/topics/tracking-branches-and-remote-tracking-branches/

https://git-scm.com/book/it/v2/Git-Branching-Remote-Branches

http://stackoverflow.com/questions/520650/make-an-existing-git-branch-track-a-remote-branch

