#Tips and tricks for git usage!

##Merge single files from a branch
Say you have worked on a alternativ branch: side-branch1 where you have multiple edited files. 
If you want to merge just a few of the files to the master branch and you don't want to merge every single file in side-branch1 you can apply a patch.

1. Make sure all changes are commited in both branches. (No need for push)
2. Switch to the master branch.
3. `git checkout --patch side-branch1 <file1> [<file2> ...]`
4. Resolve/merge conflicts

##Resolve Conflict with GUI tool
For resolving conflicts with the help of a merge tool use command
`git mergetool -t meld` 
This will bring up each file to be merged individually, one at a time.
If you only want to resolve a specific merge-conflict you can use:  
`git mergetool -t meld <file1> [<file2> ...]`
