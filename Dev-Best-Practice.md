
***
#Git
## Before you start working 
1. Pull the latest changes first `git pull origin master`
2. From master create a branch with the name of the task `git checkout -b <name_of_the_task>`, task given on trello

## When you are working
1. commit as much as possible `git add .` or `git add <files edited>` then `git commit -m "commit message"`.

   ***Note***: *write meaningful commit messages because they are going to help you and the other developers in case of issues.*

## Done working 
1. push you current branch to remote `git push origin <name_of_task>`
2. create a pull request against master
