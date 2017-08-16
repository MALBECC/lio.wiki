LIO remote repositories on github are sacred; you should never rewrite its history or play with its configuration. What you do in your local repository, however, is up to you and you alone; but always remember, for as it is yours the freedom to do as you please with your repository, it is yours as well the responsibility to then make it comply with our standards when presenting your work back in our shared repository. At the end of the day, however you get there, what you have locally will have to agree with what there is in github or you won't be allowed to push (and you should never force a push that was not allowed).

Here are some tools you may find useful in handling the "conections" of your local branches; use them with care.


## Your Tracking configuration

The following commands will list: (1) the branches you have a local copy of, (2) the branches that exist in the remote github repository (according to the last pull) and (3) all branches being tracked (both 1 and 2 at the same time).

	git branch
	git branch -r
	git branch -a

The most common configuration is that each local branch will be “conected” to a remote branch with the same name: when you pull, you pull from remote branch “X” and commit into your local branch “X”, and when you push, git will try to push your local branch “X” into the remote branch “X”. This is called tracking, and this is not the only way in which it can be configured (local branches that were recently created and never pushed, will be connected to no remote branch). You can check how this is configured on your local clone by running the following command:

	git branch -vv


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

