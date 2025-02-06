All the steps to merge into the main branch

1 - You push your new branch into the repository

2 - Create a new "Pull request" and instead of merging to "main", merge to "dev" branch, then click on "Create pull request" and if you are happy with what you're seeing, click on "Merge pull request" and finally "Confirm merge"

 
![image](https://github.com/user-attachments/assets/8dbbc26c-7c90-4d8d-a232-083ae4d47bfb)

 
3 - Now back to Visual studio, in the terminal checkout to the dev branch: `git checkout dev`

4 - Once in the dev branch, make a pull to get the branch up to date with your recent changes: `git pull`

![image](https://github.com/user-attachments/assets/9b9e3a20-ff50-4457-a284-723678796098)

 
(Steps 4 and 5 likely can be done from Visual Studio, not sure how, if you know please share it  )

5 - Now that it's up to date, run pnpm run dev and test your changes. 




***



From here, only the assigned teammate will Merge into Main



6 - If you like what you see, then create a new "pull request", this time from the "dev" to "main" branch, this will deploy the changes in prod 
Click on "Click on Compare & pull request"

![image](https://github.com/user-attachments/assets/e457f430-6f80-4288-8f3f-91b3875a8b86)

 
Click on "Create Pull request"
 
![image](https://github.com/user-attachments/assets/f29d0312-99ea-445a-a17a-389d01a7dee7)

 
Click on "Merge pull request" and then "Confirm merge"
 
![image](https://github.com/user-attachments/assets/19b885bf-880c-49a9-a704-fedbde07744e)
