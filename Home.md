This is actually a demo section for staring git and github , so i will document all the process which i have learned 
1.config git by using github username and email only then we will be able to interact with github from local machine.
****Command used **:git config --global user.name "Adharshdeebu"
                    git config --global user.email "adharshdeebu007@gmail.com"
2.clone or copy the repository from github to our local machine
c git clone "path of the repo(origin)"
3.Next we can create files in our local system and make it reflect in github for that we have to follow the following procedure:
    
![image](https://github.com/Adharshdeebu/demo/assets/159165908/04241ec5-7a04-42a3-91ef-f6883000505a)
       To creat a new file inside repo create a file(the created file will be there in the working folder )and then  we use add command to add file which we have created in local machine(the file will be added to staging area), so it will be loaded in staging area then we have to commit the changes only then the fil
e will be moved to git folder(changes made) at last we have to push that from git folder to github.
   **Command used**:
          git add filename or just git add .(every changes will be added)
          git commit -m "commit message"
          git push origin branchname(git push origin main)
for each process we will follow these steps:add>commit>push.
so far we knew how to make changes and how it reflects from local machine ti github ,now if we create a file in gu=ithub and if we want changes ti be reflected in our local machine we have to use the pull command
           **Command used**:git pull (all the changes made in github will be reflected in local machine)
    


How to create folder files in  local machine and push it to github 
1.create a folder in local machine
2.when we clone the file from github by default git file will be present but when we create a new file and git file wont be there so we have to initialize it usung the command **Git init**(git file will be initialzied)
3.create a reoo in github.
4.inorder to add that local files to repo first add the repo using the command **git add remote origin"path of the repo"**
5. next follow normal steps like add ,commit and push(while pushing the default branch will be master(in this method) so we if want we can change that to main by using the command **git branch -M main** or you can just push by using master itself **git push master origin**)


BRANCHING CONCEPTS:
    We can create branches as we wish ,you can go to github and create new branch and then add some files to that particular branch alone 

 1.Inorder to check the branches for a repository we can use the command **git branch -a**(list all the branches)
 2.Inoder to find the difference between two branches jus use the command **git diff branchname**
 3.Inorder to jump from one branch to another use the command **git checkout branchname to which you want to jump**
 4.Inorder to merge two branches we use the command git merge branchname


PULL REQUEST CONCEPTS:
1.when we are working on a high level project we wont have access to main branch only boss will have the access to it , so we cant perform normal merge operation , so we have to use pull request in which we wil give the pull request with a message and boss merges that. we have to specify the branch which we have to merge to main branch. 
2.if 2 or more branches is merged(with same type of content ) with the main branch it leads to conflict so we have to resolve it manually.




