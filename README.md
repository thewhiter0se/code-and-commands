This is all of my practice code for studying purposes.  
Each line is explained through the comments at the end of each code.

**Github Commands**  
```
git credential-manager reject https://github.com  
  Resets login information.  
  
git clone `<repository-url>`
  Downloads entire repository, saves as a local folder.

git pull
  Updates repository.

git branch -M `<new-branch-name>`
  Renames current branch.
  
git branch -M `<old-name>` `<new-name>`
  Renames any branch.

git checkout `<branch-name>`  
  Switches to another branch.  

git checkout -b `<new-branch-name>`  
  Creates new branch

git checkout -- `<filename>`
  This restores file to last commit.  

git init
  Initializes new github repository in current directory. creates hidden .git folder  

git status
  Shows which files are staged, modified, and untracked.  

git add .
  Adds changes. "." means everything in current parent and child folders (directory/subdirectory).  

git commit -M `<commit-name>`
git commit -allow-empty -M `<commit-name>`
  Adds commit to repository  

git log
  Shows history of commits  

git push origin `<branch-name>`
  Sends commit to remote "origin". This can be a different name.  
  
git push -f origin `<branch-name>`
  The "-f" option replaces the remote history. This will delete previous commits.  

git push -u origin `<branch-name>`  

git remote -v
  Shows names and URLS of remotes  

git remote add origin `<https://github-repository>`  

rm -rf .git
```
A "remote" is the online version of a project, origin is a default nickname given by Git.
