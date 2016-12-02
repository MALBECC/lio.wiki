The most common way in which to contribute to the LIO project is either by adding a new feature or improving the way a feature is implemented. For any of these, the first step is to create a new branch from develop, where you will work in your contribution. You can do this by executing the following command:

```
git checkout -b feature develop
```

Then, after you are done and have tested that the code works, you need to incorporate it back into the develop branch. For this you will have to go to the develop branch and then merge in it your own branch. You can do this by executing the following commands:

```
git checkout develop
git merge --no-ff feature
```

If changes are made in the develop branch while you are working on your feature, you will have to incorporate them in your own branch before merging back into develop. Though you can do this after your are finished with your own changes, just before merging back, we recommend that you try to keep your working directory up to date.

To do this, first update your local version of develop and then merge that version into your branch with the following commands:

```
git checkout develop
git pull origin develop
git checkout feature
git merge --no-ff develop
```

After merging your branch back into develop you need to push it back to our github repository and you are done: your contribution will eventually be incorporated into the next release of LIO. You can delete your branch if you want, but please remain in touch in case any problem is detected with the code you modified.


Sources:
* http://stackoverflow.com/questions/4752387/pushing-a-local-branch-up-to-github
* https://help.github.com/articles/pushing-to-a-remote/