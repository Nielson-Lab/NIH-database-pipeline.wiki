Welcome to the NIH-database-pipeline wiki!

To get new changes to the repository and push new files use the following steps.  

To do it via the Git command line:
1. `cd` to the NIH-database-pipeline directory. 
2. Pull the latest changes to your version of the repository by typing `git pull`, if you already have a remote connection.
3. Switch to a branch you want by typing `git checkout branchname`. If the branch you want doesn't exist you can create and change to it by `git checkout -b branchname`.  
4. Track and stage the file to be added by typing `git add "NIH database Instrusctions.pdf" `. If the filename has spaces, make sure that it's in quotes. If you want to add all the files, type `git add . `  
5. Commit with a message by typing `git commit -m "added filename" `  
6. Push the changes to the repository by `git push`, if you're in the master branch, otherwise do `git push origin branchname`.
