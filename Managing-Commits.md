For (almost) every *commit* you do, git will save a snapshot of the code at that given time. As time progresses and the code with it, so will the number of saved *commits* grow, ever increasing. It is therefore advisable to give a minimal amount of consideration to when a change deserves to be *committed* and when it is better to accumulate more changes before that.

This is not to say that *commits* are not allowed until the feature is completed and debugged, but it if you are simply debugging a portion of the code, *committing* after each word corrected is probably not a good idea either. A good criteria is that every *commit* should be a useful reference point, distinct from the previous one at least in some sense. Going back to the debug example, it probably could be a good idea to commit after each major advancement in the debug (if you manage to get NaN's from a code that was dumping cores, or later if you get wrong numbers from a code that was returning NaN's, etc.) or after major modifications of the code itself.

Adhering to this guideline can be difficult, specially when you need to switch branches and git won't let you if you haven't *commited*, or if you need to save your changes **now** for any reason but you don't really want them to be a *commit* yet. Here are some tools that may help you in that respect; but if it ever comes to it, it is not terrible to do **one** "bad" *commit* once in a while, as long as you keep the good habits.


## Stashing

Stashing is a useful tool for when you want to switch branches without *committing* the accumulated changes. Simply running `git stash` will create a new **local** stash into your stack and clean your current directory, allowing you to freely change branches now. You can then see all stashes of your stack (and their respective numbers id) by using `git stash list` and then reapply them by using `git stash apply stash@{n}` (where n is the stash number id). Note that the stash will be kept at the list unless you manually remove it by using `git stash drop stash@{n}`; keep your stack clean and don't let stashes accumulate!


## Ammending

Stashing is a useful tool