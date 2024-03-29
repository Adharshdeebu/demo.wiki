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
          git add filename
          git commit -m "commit message"
          git push origin branchname(git push origin main)
for each process we will follow these steps:add>commit>push.
so far we knew how to make changes and how it reflects from local machine ti github ,now if we create a file in gu=ithub and if we want changes ti be reflected in our local machine we have to use the pull command
           **Command used**:git pull (all the changes made in github will be reflected in local machine)
    


