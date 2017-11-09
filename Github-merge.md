# Plenty of issues with github PR merge instructions:

[Original instructions](https://cl.ly/192c40051K29)

- fails to note merge and resolve step
- wrong in step 1 without origin


## Step 1: From your project repository, bring in the changes and test.
``` bash
git fetch origin

git checkout -b master origin/master

git merge origin/mp

git add *
  or git add <files>

git commit .
```

## Step 2: Merge the changes and update on GitHub.
``` bash
git checkout mp

git merge --no-ff master

git push

## Step 3: Verify PR on Github
go to below and verify closure:

https://github.com/kenneyhe/BingRewards/pull/9 or
  
  https://github.com/kenneyhe/BingRewards/pull/<pull request number>

```