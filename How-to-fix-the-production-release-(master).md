If there is some urgent change that needs to be done to master, a new branch must be created from it.

```
git checkout -b hotfix-v2.0.1 master
```

Testo

```
git checkout master
git merge --no-ff hotfix-v2.0.1
git push
```

Mas testo

```
git checkout release-v2.1
git merge --no-ff hotfix-v2.0.1
git push
```

Ultimo testo

```
git checkout develop
git merge --no-ff hotfix-v2.0.1
git push
```