Welcome to the cognixia wiki!

*** TABLE OF CONTENTS ***

* Creating a repo
* Creating branches
* Creating upstream
* Creating issues
* Creating pull requests

1. Create a GitHub issue for devops learning update the learning in your text file and keep updating the progress
* Click on issues tab and click on new issue
* Create a title and leave a comment in the comment box and then click Submit new issue

2. Create private repo and establish the connection to work with private repo
 * cd private/
*  vi README.md
*  git add .
*  git commit -m "private the repo"
*  git remote -v
*  git push -u origin main

3. forking; fork my repo make the changes and create a pull request
 * go to the repo that you want to edit
*  make changes to a text document
*  click on pull requests tab and then click on new pull request
*  make sure to choose appropriate base & compare branches
*  create a title and fill out the comments in the comment box

4. setup upstream branches
* git push -u origin <branch name>
* or git push --set-upstream origin <branch name>

5. Demonstrate git fetch and git pull
* git pull - will merge any pulled commits into the branch you are currently working on.
* git fetch - will gather any commits from the target branch that do not exist in the current branch you working on.

6. Things I learned in Jenkins:
* Matrix-based security
* Project-based Matrix Authorization Strategy
* Discarding old builds
* Triggering builds
* Generating periodic builds

 
  

