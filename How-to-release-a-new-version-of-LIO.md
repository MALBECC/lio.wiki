Once all the required features have been successfully incorporated into develop, it is time to polish the final details and publish a new version of the production code. The version number must be determined and a new branch must be created from develop in order to work on all necessary modifications and test every possible aspect in the lookout for hidden bugs. Once the code is in a state ready for production it must be merged into master, and then back into develop. The new version of the code is now finished.

```
git checkout -b release-v2.1 develop
```

```
git checkout master
git merge --no-ff release-v2.1
```

```
git checkout develop
git merge --no-ff release-v2.1
```