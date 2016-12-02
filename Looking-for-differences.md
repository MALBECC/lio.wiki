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