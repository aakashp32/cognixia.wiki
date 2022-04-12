Welcome to the cognixia wiki!

*** TABLE OF CONTENTS ***

* Creating a repo
* Creating branches
* Creating upstream
* Creating issues
* Creating pull requests

1. Create a GitHub issue for devops learning update the learning in your text file and keep updating the progress
 a. Click on issues tab and click on new issue
 b. Create a title and leave a comment in the comment box and then click Submit new issue

2. Create private repo and establish the connection to work with private repo
 a. cd private/
 b. vi README.md
 c. git add .
 d. git commit -m "private the repo"
 e. git remote -v
 f. git push -u origin main

3. forking; fork my repo make the changes and create a pull request
 a. go to the repo that you want to edit
 b. make changes to a text document
 c. click on pull requests tab and then click on new pull request
 d. make sure to choose appropriate base & compare branches
 e. create a title and fill out the comments in the comment box

4. setup upstream branches
 a. git push -u origin <branch name>
 b. or git push --set-upstream origin <branch name>

5. Demonstrate git fetch and git pull
 a. git pull - will merge any pulled commits into the branch you are currently working on.
 b. git fetch - will gather any commits from the target branch that do not exist in the current branch you working on.

 
  

