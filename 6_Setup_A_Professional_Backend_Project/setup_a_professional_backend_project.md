# **6.** Setup A Professional Backend Project 

## `1` **Our learning process**
We will work on one project and learn the entire backend through that project. This will be a video hosting social media platform like YouTube. We will create the entire backend , connect it with the database and frontend. It will start with setup files and dependencies and goes straight to deployment in the production.

## `2` **Make the project folder**
First of all we have to make a folder where we set up put project structure its directories, import assets and write the code.

After creation the folder we will open it with Our preferred IDE.

## `3` **Create an empty node project**
`1️⃣` First of all check the version with the command `node -v` in the terminal to sure that node.js is installed in out environment.

`2️⃣` After that write the command `npm init`. This utility will help us to create a package.json file.

`3️⃣` decide the package name.

`4️⃣` enter version. 

`5️⃣` enter description for the project.

`6️⃣` enter entry point (index.js or app.js)

`7️⃣` skip test command

`8️⃣` skip git repository 

`9️⃣` enter some keywords according to your project.

`1️⃣0️⃣` enter author name 

`1️⃣1️⃣` skip license part.

## `4` **Add ReadMe.md file**
Add this file to document your project. With this file we will write our project structure, features, Updated version's features and all the information related to the project so that we and other programers and track and understand the project's workflow.

## `5` **Initialize the project with git**
We will initialize this project with git to use the version control system's features.

## `6` **Make public folder**
We will make a folder named `public`. In the public folder we make a another folder named `temp`.

### ⚙️.gitkeep:
Git only track files. When we make empty folder git can't track those folders. To track the empty folders we make `.gitkeep` files insides those empty folders. It's an empty file.

### ⚙️ Important Point about buffer files.
There are two ways to use buffer files in projects. <br>
`1` We will temporarily keep  websites assets and user's images and other buffer files in the server and then upload them on the third party services (AWS) with another process. This is good for backups. <br>
`2` We don't directly upload the buffer files on third party services and use them in the backend.


## `7` **Make .gitignore file**
In projects we will use vary sensitive information like API key, Database password. And we don't want to upload them on git. For this reason we use `.gitignore` file. In this file we have to write those files name which we don't want to upload on git. 

### ⚙️ gitignore generator
Just search for gitignore generator and generate for node it will generate the files names. Copy and past them in our projects gitignore file.


## `8` **Make .env file**
This file is for environment variables. 
