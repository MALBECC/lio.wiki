This section will briefly describe the most important tools that the git software provide to developers and how we recommend using them.

* [Repository setup](https://github.com/MALBECC/lio/wiki/Git-Usage#repository-setup)
* [Branch setup](https://github.com/MALBECC/lio/wiki/Git-Usage#branch-setup)
* [Working flow](https://github.com/MALBECC/lio/wiki/Git-Usage#working-flow)
* [Updating your branch](https://github.com/MALBECC/lio/wiki/Git-Usage#updating-your-branch)
* [Sending your work](https://github.com/MALBECC/lio/wiki/Git-Usage#sending-your-work)

### Repository setup

You will first need to create your own fork (a repository hosted on github) of the code by clicking in the "Fork" button that appears in the upper right corner of the screen. Then you need to **clone that repository** in your working machine by running:

    $ git clone https://github.com/[your_username]/lio.git [workdir_name]

You can check the exact link to use as source by going to the page of your fork and clicking in the green button that says "Clone or Download". Then, you should **set up a remote** that points to the original distribution. Enter the working directory you just created and run:

    $ git remote add upstream https://github.com/MALBECC/lio.git
    $ git remote -vv
    origin      https://github.com/[your_username]/lio.git (fetch)
    origin      https://github.com/[your_username]/lio.git (push)
    upstream    https://github.com/MALBECC/lio.git (fetch)
    upstream    https://github.com/MALBECC/lio.git (push)

### Branch setup

It's advisable that any modification you wish to make on the code should be through a separate branch. So first you need to **create that local branch** from the source branch you wish to use as starting point (usually `develop`):

    $ git checkout develop
    $ git checkout -b [work_branch]
    $ git branch -vv
    develop          ae24a00  [origin/develop] Description of last commit in develop.
    master           ae12c12  [origin/master] Description of last commit in master.
    [work_branch]    ab04b15  Description of last commit in develop.

You may notice that the `develop` and `master` branches are linked to the branches that exist in your git repository, but your new branch is not (in particular, because there is no `work_branch` only exists in your local repository). To **create that remote branch** in your git repository and link it to your local one, run:

    $ git push -u origin [work_branch]

You are now ready to start working in your branch.

### Working flow

### Updating your branch

As you are working on your contributions, others will be doing so as well. When they incorporate their changes in the official fork, you will need to update your own copy. First you need to get the last up to date version of `develop`. You can also update the develop copy in your remote fork as well.

    $ git checkout develop
    $ git pull --ff-only upstream develop
    $ git push origin develop

Now you will need to rebase your work over the updated `develop`. For this, you will run:

    $ git checkout [work_branch]
    $ git rebase develop

You may need to resolve some conflicts as git tries to apply your modifications over the updated base branch. Once you do, you should update the copy of your branch that exists on your github fork, but since you just basically "re-wrote"  all your work, you will need to force the changes. Always do forced operations with caution.

    $ git push -f origin [work_branch]

### Sending your work

### INDEX
* [Avoid asking username](https://github.com/nanolebrero/lio/wiki/Git-Usage#avoid-asking-username-https-connection)
* [Overwrite branches](https://github.com/nanolebrero/lio/wiki/Git-Usage#overwrite-branches-dangerous)

### Avoid asking username (HTTPS connection)

As a default, git will always ask for your username and password if you have your connection set up for an HTTPS connection. [Storing your credential](https://git-scm.com/book/es/v2/Git-Tools-Credential-Storage) is usually not a safe practice, but storing your username should not be so terrible and reduces in half the hassle in your pushes. 

Check the `.git/config` file and add your username in the "url" section of the desired remote. For example, it should read something like `url = https://username@repository-url.com`.


### Overwrite branches (**dangerous**)

To overwrite a local branch with the content of a remote branch, checkout that branch and run `git reset --hard <remote>/<branch>`. To overwrite the branch in a remote repository with the current commit, run `git push -f <remote> <branch>`. Be careful with this last one, the history of other people sharing this repository will conflict with the new one, and if they have any local commits after the point of change they will become invalid.

A slightly safer option might be `git push <remote> <branch> --force-with-lease`: this will fail if your local reference to that remote branch differs from the actual remote branch (that is to say, if there has been any recent commits since your last fetch). This still won't prevent major messups.

### Misc

`git fetch --prune --all`