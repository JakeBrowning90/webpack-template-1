# About

This is a template repository for building JavaScript web applications.

Ready dependencies: 
- **html-webpack-plugin** for HTML handling  
- **webpack-dev-server** for automatic refreshes   
- **style-loader** & **css-loader** for CSS handling  
- **webpack-merge** for splitting config file between common, development, and production components

# Quickstart Guide

Select "Use this template" > "Create a new repository".

Name the new repository

Select "Code" and copy the SSH key.

In your terminal, navigate to the parent folder where you wish to keep the cloned directory and use the command:

git clone copied-ssh-key-goes-here

Navigate into cloned folder and run npx webpack

## Scripts
> $ npm run dev  

Switch to mode: development, compile live, and view live page at http://localhost:8080/ .

> $ npm run build  

Switch to mode: production, and compile.

> $ npm run deploy 

Push the subtree to the gh-pages branch (see below).  

## Assets Cheatsheet

html-loader if referencing image files in the HTML

## Deploying to GitHub Pages

1. Make a new branch for deployment:

   > $ git branch gh-pages

2. Check that all changes are commited:

   > $ git status

3. Merge changes from the main branch into the deployment branch:

   > $ git checkout gh-pages && git merge main --no-edit

4. Bundle the deployment version:

   > $ npm run deploy

5. Push deployment subtree branch, then return to main:

   > git add dist -f && git commit -m "Deployment commit"  
   > git subtree push --prefix dist origin gh-pages (npm run deploy)
   > git checkout main

6. Repeat steps 2 through 5 for reployments.

7. On GitHub settings, set source branch to gh-pages