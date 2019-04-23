 * **GIT clone <url> **
* - Makes a copy of a repository 
* - Stores it on your computer 
* - A "fork" creates copy of someone else's repository
* **git diff**
* - Shows all the changes made 
* **Git add**
* - 
* **Git commit**
* <git commit -m "message">
* - saves the changes to repository as a new version( a "commit")
* - records a message
* < git commit -am "message"> - adds and commits in same step 
* **git status**
* tells the current status of the repository 
* **git push **
* - sends committed changes to remote repository 
* - More explicitly, could write git push origin master
* **git pull**
* - opposite of git push 
* - retrieves changes from remote repository 
* **merge conflicts**
* **Git log**
* - History of all the commits made
* **Git reset**
* - Go back to old version 
* <git reset --hard <commit>- our computer 
* <git reset --hard origin/master>
* **Branching**
* <git branch (branch_name)>
* switch branches = git checkout function 
* git checkout 

GIT CODEACADEMY 
* git init creates a new Git repository
* git status inspects the contents of the working directory and staging area
* git add adds files from the working directory to the staging area
* git diff shows the difference between the working directory and the staging area
* git commit permanently stores file changes from the staging area in the repository
* git log shows a list of all previous commits

- git show HEAD (List the most recent git commit made) 
- git checkout HEAD filename (will restore the file in your working directory to look exactly as it did when you last made a commit)
- git add file-1 file-2 (adds two files in the staging area)
- git checkout HEAD filename: Discards changes in the working directory.
- git reset HEAD filename: Unstages file changes in the staging area.
- git reset commit_SHA: Resets to a previous commit in your commit history.
- git branch : to know the present branch 
- git branch (branchname) : to create new branch 
- git checkout (branch_name): to switch to the branch
- git branch -d branch_name(delete branch ) 
- git clone (remote-location) (clone_name): remote-location-(repository cloned from) (repository to be cloned)
- git fetch: Bring changes made in the remote folder to your local folder
- git merge origin/master (merge the changes made in remote repository to your local repository) 
* git clone: Creates a local copy of a remote.
* git remote -v: Lists a Git project’s remotes.
* git fetch: Fetches work from the remote into the local copy.
* git merge origin/master: Merges origin/master into your local branch.
* git push origin <branch_name>: Pushes a local branch to the origin remote.