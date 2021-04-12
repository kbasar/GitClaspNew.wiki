# Clone GitHub Apps Script Projects and Build Yours
## Using GitHub CLI/Desktop to clone apps script projects from GitHub and then build your own projects using Clasp

Clone GitHub Apps Script Projects and Build Yours
Using GitHub CLI/Desktop to clone apps script projects from GitHub and then build your own projects using Clasp

# Content
## Prerequisites
What is GitHub, how to install and use it
What is Clasp, how to install and use it
Cloning GitHub project
Creating Apps Script Project from Clasp
Pushing the local Apps Script project that cloned from GitHub to Apps Script Project on Cloud

# Prerequisites
Before we start with Clasp and Github, we assume that you have already set up the following:
A GitHub Account
A Google Apps Script Project

# What is GitHub, how to install and use it?
Git is the heart of GitHub, So install it first. Follow this tutorial for installing Git. You will need a GitHub account too.
To practice and for how to use some Github commands follow this detailed tutorial and this tutorial here.
Cloning GitHub Project
git clone https://github.com/labnol/apps-script-starter my-project
cd my project
npm install
note, the git clone command adds a .git folder inside your project folder.  Next, you should install npx and degit globally using npm.
npm i -g npx
npm install -g degit
Click here to learn about degit.
$ cd ..
$ npx degit labnol/apps-script-starter my-project
> cloned labnol/apps-script-starter#HEAD to my-project
Now you are done with cloning apps script project from GitHub to your local machine. 
# Creating Apps Script Project from Clasp
log in to your Google Account and authorize using google account for the clasp. Following this command would do that. 
Clasp Login
Create a new google apps script. set a type such as sheets or standalone as you like.
npx clasp create --type sheets --title "My Apps Script Project" --rootDir ./dist
If you choose sheets type, then it will create two files. One is google Sheets and another is apps script. You may click on the link to open it in your browser.
Now open the appsscript.json file and add the necessary OAuth Scopes.
After that, you can use this command to deploy the apps script project as a web app.
npm run deploy
# Pushing the Apps Script project to GitHub from Local Computer
Go to GitHub and create a new repository. Copy the path to the repository (repo). Use of the following commands is all that you need to push your local project into GitHub.
