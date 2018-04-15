# Development Process for AMS

Because some people are not as familiar with how to use Git/Github to develop using a team approach, this page will describe the process.

## Clone the projects from GitHub

The first step is to clone both repositories from GitHub. The repository URLs are:

ams-client: `https://github.com/gpdoud/ams-client.git`  
ams-server: `https://github.com/gpdoud/ams-server.git`  

1. Create a folder on your workstation called `ams`.
2. cd into the `ams` folder
3. type `git clone https://github.com/gpdoud/ams-client.git`
4. type `git clone https://github.com/gpdoud/ams-server.git`
5. cd into `ams-client`
6. type `npm install`

Now you have the source code ready to run.

## Making a change

1. Create a development branch

It is important that you create a development branch from the current branch before beginning to make changes. No one can push changes directly back to the main branch. Assuming the current branch is called **dev1**, you create your branch with a name like this:

```[your 2 char initials]-[issue number]-[descriptive text]```

So if I was going to create a branch to address issue number 7 to create a help page, the branch name would be `gd-7-help-page`.

```git checkout -b [branchname]```

This creates the new branch and changes into that branch. Now you can begin making code changes.

2. Document your changes

Because it is likely someone else will be making changes to this code, you should use reasonable comments in your code to describe what the purpose of the code and why the code is needed. For most comments, a few words are fine. If there is some code that is particularly complex, a few lines usually does the trick. Use good judgement as to how much is needed. Sometimes it is good to ask a colleague their opinion.

3. Test your work well

Do not rush. We would rather take longer and deliver good quality work than to rush it and end up with bugs we have to fix in a hurry. Do double check for warnings in the build process and try to clean all of them up. 

As we progress through this project, we'll likely being including automated testing in the process.

4. Push your changes to the same development branch on GitHub

When you're ready, you push your committed work to branch of the same name in GitHub. It is easy to do:

```git push origin [branchname]```

This stores your code in a branch on GitHub safe and sound.

5. Enter a **Pull Request**

This is usually the step many have not done before especially if you've never worked on a team project using GitHub.

A **pull request** is created on GitHub and it is a request to merge a branch into another branch. When you create it, you specify your development branch be merged back into where your originally branched from. So if you branched from **dev1**, you would merge your branch back into **dev1**. The **Pull Request** includes notes from you about your changes and should include any special instructions. 
