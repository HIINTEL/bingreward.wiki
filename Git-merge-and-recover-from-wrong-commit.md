# Sometimes user commits to wrong branch or commits wrongly to a branch

## if commit but not pushed
``` bash
git reset --soft HEAD~1
```

## if committed to a branch
``` bash
While on the wrong branch:

git log -2 

# gives you hashes of 2 last commits, lets say $prev and $last

git checkout $prev 

#checkout correct commit

git checkout -b new-feature-branch 

#creates a new branch for feature

git cherry-pick $last 

#patches a branch with your changes

```