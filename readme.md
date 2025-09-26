## Hello to mastering git

### Commands

1. change default git repo initialization from master to main
   git config --global init.defaultBranch main

2. Add a change to git local repo / staging area
   git add [file_name / .]

3. Commit the changes
   git commit -m "any commit message"

4. view the status of your repo
   git status

5. view history of all commits made
   git log

6. re-back / restore to an older commit
   a. git log
   b. copy the commit hash/id
   c. pres q letter to quit
   d. git checkout [hash/id]

7. to get back to the HEAD or where we was
   git checkout main / git checkout -f main (if i made changes in that node and want to discard it)

8. make a github repo

9. change the branch name to main
   git branch -M main

10. add the remote repo to local
    git remote add [alias (origin)] [github repo link]
