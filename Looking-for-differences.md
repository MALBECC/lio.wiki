It is often necessary or useful (when looking for bugs or analyzing performance) to check what are the differences between two different branches of the project. The best way to do this in an orderly fashion is to first list all files that are different between the two branches and then see in each file what are the differences.

    $ git diff --name-status branch_1..branch_2
    $ (list of files)
    $ git diff branch_1..branch_2 path/to/file
