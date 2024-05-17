# Git Workflow
This workflow is a way to manage multiple people merging code into the main branch with minimal conflict.

The rule is this:
- `main` branch is the main application. All roads (branches) lead to `main`.
- nobody commits directly to main
  - instead, we create branches, and these are then merged into main ***after*** merge conflicts are resolved in a Pull Request.


This way, multiple people can be working on their code locally without causing too many problems.

The pattern is this:

1. In file explorer, navigate to the root folder of the repository on your local drive.   
    `C:\your\path\to\Battleship`
2. Control-click in a blank area of file-explorer and open the command prompt
    ![image](https://github.com/StephaniePeacock/Battleship/assets/40738670/08e33fae-de25-4eaf-b531-d461e793cf16)
3. In the command prompt, type `git branch` to see the local branches.   
    ![image](https://github.com/StephaniePeacock/Battleship/assets/40738670/e4331fb2-f828-43c2-9c82-8dd4ba59be37)
4. If `main` is not the current branch (green), then check out main with `git checkout main`.
5. Pull the latest changes with `git pull`.
6. Now, check out your own branch with `git checkout -b "<branch name>"` **(NOTE: replace `<branch_name>` with the name of your branch.** I like to name my branches with my name, current date, and whatever feature I'm working on, so for example hansintheair_20240427_bugfixes. This keeps it unique so I don't clobber anyone else's branch, or my own older branch. `git checkout -b <branch name>` creates a new branch and checks out that new branch. If you already have a branch, you just use `git checkout <branch name>`
7. Do your code changes in this branch. Some Notes:
   - COMMIT OFTEN. This is like saving your code, _but with version control_.
   - Committing goes like this:
      1. To see changed files run `git status`  
         RED indicates untracked changes  
         GREEN indicates staged changes  
         You need to stage all the changes you want to commit before you can commit them  
      2. Run `git add -A` to stage all untracked changes
      3. Run `git commit -m "<your commit message>"`. Note: Replace <your commit message> with your commit message, keep it less than 79 characters long.
      4. Your work is now "saved" to the git history. 
8. Run `git publish` after you've made your first commit to your branch.
   Note: You might have to use `git push --set-upstream origin <your branch>` instead if git complains. It will tell you the exact command to use automatically.
   - This will back up your work on the remote repository (https://github.com/StephaniePeacock/Battleship).   
![image](https://github.com/StephaniePeacock/Battleship/assets/40738670/97e3ab7d-1dcf-41c9-b144-4b488cc8b859)
9. Run `git push` periodically to back up your latest changes (commits).
    - Keep your changes reasonably small. In other words, your branch should represent one logical unit of code changes. One major feature. 1-5 bug fixes. etc.
    - DON'T have a branch for 2 weeks!
    - Exception: if the branch has to be open for more than a day, merge main into your branch to keep it up to date. Do this often (daily). Here is how:
         1. `git checkout main`
         2. `git pull`
         3. `git checkout <your branch>` *remember, replace `<your branch>` with the name of the branch you've been working on.
         4. `git merge main`
         5. If there are any merge conflicts, resolve them now. If in doubt, check with the author of the code you are in conflict with. Once resolved, you're good to keep working on your branch for the day.
10. When you are done making changes for this branch, create a pull request.
    1. Go to https://github.com/StephaniePeacock/Battleship/branches
    2. Click the ... menu of your branch in the list, and select "new pull request"   
    ![image](https://github.com/StephaniePeacock/Battleship/assets/40738670/ff86bbce-77fe-4836-b65a-4da3233aebb6)
    3. You can now merge the branch into main by clicking the big green button at the bottom of the pull request   
    ![image](https://github.com/StephaniePeacock/Battleship/assets/40738670/3b3dee6d-3bf1-4929-a758-ce271442d099)
    You can also review the changes your are about to merge, and ask others to review them before you merge if you think that is needed.   
    **NOTE:** If your branch is behind main, this button will first merge main into the branch. If there are any merge conflicts, you will have to resolve them now. If in doubt, check with the author of the code you are in conflict with. Once resolved, click the big green merge button again to merge into main.
10. The pull request is now closed. Delete your local branch (or keep it if deleting it makes you nervous, but if you did all of the above, your local branch is now safely backed up in main on the remote repository (on GitHub).
    - `git checkout main`
    - `git branch -D <branch name>`

Rinse and repeat. This is called git flow (at least some part of it).

_**If you merge often enough and your code changes are small enough, merge conflicts will almost never happen, therefore: **_
- RULE #1: Keep your changes reasonably small
- RULE #2: Commit local changes all the time
- RULE #2: Merge with master once a day until you close your pull request.


