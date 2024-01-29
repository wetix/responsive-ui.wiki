Welcome to the responsive-ui wiki!



# For information on monorepo / multi package handling with lerna and yarn, refer to this article:

[A Beginner's Guide to Lerna with Yarn Workspaces](https://medium.com/@jsilvax/a-workflow-guide-for-lerna-with-yarn-workspaces-60f97481149d)


- When you first clone the repository, run ``` npm install ``` on the root level
- After making changes execute ``` npm run build ```  in the root of your local clone of responsive-ui before you link it and test it in your local project
- If you want to link the locally responsive-ui library to your local project (e.g. wetix/admin-portal), do as per the following image, and then run ```npm i``` in your local project root
![image](https://github.com/wetix/responsive-ui/assets/18162964/4369ecb2-0380-4107-997d-aad187fcb4f2)


### For Publisihng

1- After you're done with the development run ``` npm run gitcommit ```
2- Push your changes
3- Go to https://github.com/wetix/responsive-ui/releases and draft a new release creating the correct git tag and selecting main branch
4- On release creation, a github workflow will kick in to publish the latest version of the components

