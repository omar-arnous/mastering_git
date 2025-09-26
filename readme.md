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
