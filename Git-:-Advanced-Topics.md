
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


## Sources:

TOADD: LIO remote repositories on github are sacred; you should never rewrite its history or play with its configuration. What you do in your local repository, however, is up to you and you alone; but always remember, for as it is yours the freedom to do as you please with your repository, it is yours as well the responsibility to then make it comply with our standards when presenting your work back in our shared repository. At the end of the day, however you get there, what you have locally will have to agree with what there is in github or you won't be allowed to push (and you should never force a push that was not allowed).


* [Deleting Branches](https://makandracards.com/makandra/621-git-delete-a-branch-local-or-remote)
* [Archiving Branches](https://stackoverflow.com/questions/1307114/how-can-i-archive-git-branches)
* [Pushing tags](https://stackoverflow.com/questions/5195859/push-a-tag-to-a-remote-repository-using-git)
* [Where are tags in github](https://help.github.com/articles/working-with-tags/)
* [Listing tags](https://stackoverflow.com/questions/1064499/how-to-list-all-git-tags)
* [Refreshing the list of tags](https://stackoverflow.com/questions/36358265/when-does-git-refresh-the-list-of-remote-branches)
* http://stackoverflow.com/questions/6089294/why-do-i-need-to-do-set-upstream-all-the-time
* https://github.com/isaacs/github/issues/386