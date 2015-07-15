Thank you for your interest in contributing to the LIO project!

Before you start, please read this few pages and follow the guidelines we have established. Our work scheme is based mostly on the branching model proposed by Vincent Driessen in his page: http://nvie.com/posts/a-successful-git-branching-model/.

Basically, there are two main branches called master (which has the latest release version of the code) and develop (which has the last working incorporations, not yet polished and released). Each contributor should branch from and into develop when adding new features; when all desired features have been successfully implemented into develop, a “new release” branch is started and dedicated to catch any remaining bugs and polishing the code to incorporate it to master in a production-ready state.

If it is necessary to make a modification to the production code in master and it cannot wait for the next version, it can be done via hotfixes. A new branch is created from master, and once the problem is fixed, it is then merged into master and into develop (or into the current release branch instead of develop, if such branch exists).