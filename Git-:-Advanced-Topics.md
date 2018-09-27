
### INDEX
* [Avoid asking username](https://github.com/nanolebrero/lio/wiki/Git-Usage#avoid-asking-username-https-connection)
* [Overwrite branches](https://github.com/nanolebrero/lio/wiki/Git-Usage#overwrite-branches-dangerous)

## Section 1 - Setups
([Back to index](https://github.com/MALBECC/lio/wiki/Git-:-Advanced-Topics#index))

### Avoid asking username (HTTPS connection)

As a default, git will always ask for your username and password if you have your connection set up for an HTTPS connection. [Storing your credential](https://git-scm.com/book/es/v2/Git-Tools-Credential-Storage) is usually not a safe practice, but storing your username should not be so terrible and reduces in half the hassle in your pushes. 

Check the `.git/config` file and add your username in the "url" section of the desired remote. For example, it should read something like `url = https://username@repository-url.com`.

## Section 2 - Comparing
([Back to index](https://github.com/MALBECC/lio/wiki/Git-:-Advanced-Topics#index))

### Differences between commits

When comparing two commits, it is usually a good idea to start by just checking/listing which files have been modified, and then see the differences in each one of them. To do this, run the following commands respectively:

    $ git diff --name-status [SHA_i] [SHA_f]
    $ git diff [SHA_i] [SHA_f] -- [path/to/file.ext]

You may run `--name-only` instead of `--name-status`, but this last one will give you the extra piece of information of whether the file has been added, modified, or deleted. You may also use other pointers to the commits others than the SHAs, such as the branch names (if you want to compare the last commits of two branches). Lastly, if you want to compare two different files (maybe because you changed the name but the content should be the same), you can run:

    $ git diff [SHA_i]:[path/to/file_i.ext] [SHA_f]:[path/to/file_f.ext]

### Differences in your working copy

Your working copy is the your current status, which may have files that are modified but not yet commited. If you want to see the differences between that and the files in another branch, you can use the following commands:

    $ git diff --name-status [branch_1]
    $ (list of files)
    $ git diff [branch_1] -- [path/to/file]

If you want to compare with a previous commit of the branch you are in, you can do this with the same commands, but replacing "branch_n" with the SHA1s:

    $ git diff --name-status [commit_n]
    $ (list of files)
    $ git diff [commit_n] -- [path/to/file]

For reference, a general way of using the tool is:

    $ git diff [--options] <commit> <commit> [--] [<path>...]

You can use "--name-status" in the place for "--options" (and path is where the path to the file goes). Lastly, if you wish to compare two different files in two different commits, you can use the following:

    $ git diff <revision_1>:<file_1> <revision_2>:<file_2>


### Overwrite branches (**dangerous**)

To overwrite a local branch with the content of a remote branch, checkout that branch and run `git reset --hard <remote>/<branch>`. To overwrite the branch in a remote repository with the current commit, run `git push -f <remote> <branch>`. Be careful with this last one, the history of other people sharing this repository will conflict with the new one, and if they have any local commits after the point of change they will become invalid.

A slightly safer option might be `git push <remote> <branch> --force-with-lease`: this will fail if your local reference to that remote branch differs from the actual remote branch (that is to say, if there has been any recent commits since your last fetch). This still won't prevent major messups.

### Misc

`git fetch --prune --all`

## Looking for diferences

It is often necessary or useful (when looking for bugs or analyzing performance) to check what are the changes between two different branches of the project. The best way to do this in an orderly fashion is to first list all files that are different between the two branches and then see in each file what are the differences:

    $ git diff --name-status [branch_1]..[branch_2]
    $ (list of files)
    $ git diff [branch_1]..[branch_2] -- [path/to/file]

This will show the differences between the **last commits** of both branches. However, if you are currently modifying a branch and you want to see the differences between another branch and your **working copy**, you should be using the following instead:

    $ git diff --name-status [branch_1]
    $ (list of files)
    $ git diff [branch_1] -- [path/to/file]

If you want to compare with a previous commit of the branch you are in, you can do this with the same commands, but replacing "branch_n" with the SHA1s:

    $ git diff --name-status [commit_n]
    $ (list of files)
    $ git diff [commit_n] -- [path/to/file]

For reference, a general way of using the tool is:

    $ git diff [--options] <commit> <commit> [--] [<path>...]

You can use "--name-status" in the place for "--options" (and path is where the path to the file goes). Lastly, if you wish to compare two different files in two different commits, you can use the following:

    $ git diff <revision_1>:<file_1> <revision_2>:<file_2>


***

Ver archivos diferentes
> git diff --name-status branch1 branch2

Ver diferencia en archivo
> git diff branch1 branch2 -- file.f

## Title...

For (almost) every *commit* you do, git will save a snapshot of the code at that given time. As time progresses and the code with it, so will the number of saved *commits* grow, ever increasing. It is therefore advisable to give a minimal amount of consideration to when a change deserves to be *committed* and when it is better to accumulate more changes before that.

This is not to say that *commits* are not allowed until the feature is completed and debugged, but it if you are simply debugging a portion of the code, *committing* after each word corrected is probably not a good idea either. A good criteria is that every *commit* should be a useful reference point, distinct from the previous one at least in some sense. Going back to the debug example, it probably could be a good idea to commit after each major advancement in the debug (if you manage to get NaN's from a code that was dumping cores, or later if you get wrong numbers from a code that was returning NaN's, etc.) or after major modifications of the code itself.

Adhering to this guideline can be difficult, specially when you need to switch branches and git won't let you if you haven't *commited*, or if you need to save your changes **now** for any reason but you don't really want them to be a *commit* yet. Here are some tools that may help you in that respect; but if it ever comes to it, it is not terrible to do **one** "bad" *commit* once in a while, as long as you keep the good habits.


## Stashing

[Stashing](https://git-scm.com/book/no-nb/v1/Git-Tools-Stashing) is a useful tool for when you want to switch branches without *committing* the accumulated changes. Simply running `git stash` will create a new **local** stash into your stack and clean your current directory, allowing you to freely change branches now.

Once you are done and back on the original branch, you can then see all stashes in your stack (and their respective numbers id) by using `git stash list` and then reapply them by using `git stash apply stash@{n}` (where n is the stash number id). Note that the stash will be kept at the list unless you manually remove it by using `git stash drop stash@{n}`; keep your stack clean and don't let stashes accumulate!


## Ammending

What if you have *committed* something and immediately realize there was some minor detail missing? You can then run `git commit --amend` to overwrite your last *commit*.

Please note that when you do this you are in fact overwriting history; this will probably be fine at a local level and with such "recent" history, but **never ever** rewrite a *commit* that has already been pushed to github. This may create all sort of compatibility problems if the other users have already included said commit to their own history and their own work.

If you do, by mistake, amend commit you have just pushed, a simple solution to this is to simply pull from the remote repository, which will overwrite your amend and you will be again in sync. Usually you don't have to worry about rewriting the history in github because git won't allow you to push if that is the case. That is, unless you explicitly force the pull: as a general rule, **never force anything**.

## Squashing



## Rebasing
http://stackoverflow.com/questions/1186535/how-to-modify-a-specified-commit-in-git
http://stackoverflow.com/questions/3926768/amend-a-commit-that-wasnt-the-previous-commit/3926832#3926832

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

## Other To-dos

``` 
git remote show <remote-name>
```
https://stackoverflow.com/questions/3471827/how-do-i-list-all-remote-branches-in-git-1-7

```
git fetch -p [remote_name]
git diff [branch_name] [remote_name]/[branch_name]
git checkout [branch_name]
git merge [remote_name]/[branch_name]
```
https://stackoverflow.com/questions/5751582/fetch-from-origin-with-deleted-remote-branches

https://robots.thoughtbot.com/git-interactive-rebase-squash-amend-rewriting-history

## Relevant Sources

http://www.benjaminlhaas.com/blog/locally-and-remotely-renaming-branch-git

http://stackoverflow.com/questions/4753888/git-renaming-branches-remotely

http://stackoverflow.com/questions/6591213/how-do-you-rename-the-local-branch

https://git-scm.com/book/it/v2/Git-Branching-Remote-Branches


TOADD: LIO remote repositories on github are sacred; you should never rewrite its history or play with its configuration. What you do in your local repository, however, is up to you and you alone; but always remember, for as it is yours the freedom to do as you please with your repository, it is yours as well the responsibility to then make it comply with our standards when presenting your work back in our shared repository. At the end of the day, however you get there, what you have locally will have to agree with what there is in github or you won't be allowed to push (and you should never force a push that was not allowed).


* [Deleting Branches](https://makandracards.com/makandra/621-git-delete-a-branch-local-or-remote)
* [Archiving Branches](https://stackoverflow.com/questions/1307114/how-can-i-archive-git-branches)
* [Pushing tags](https://stackoverflow.com/questions/5195859/push-a-tag-to-a-remote-repository-using-git)
* [Where are tags in github](https://help.github.com/articles/working-with-tags/)
* [Listing tags](https://stackoverflow.com/questions/1064499/how-to-list-all-git-tags)
* [Refreshing the list of tags](https://stackoverflow.com/questions/36358265/when-does-git-refresh-the-list-of-remote-branches)
* http://stackoverflow.com/questions/6089294/why-do-i-need-to-do-set-upstream-all-the-time
* https://github.com/isaacs/github/issues/386