1. You'll need [yarn](https://yarnpkg.com/en/) installed (you could certainly also use npm, although if you use npm over yarn, know what you're doing)
2. Move to the root for the downloaded repo on cli, and enter `yarn`. This will install all the packages you need.
3. If your OS has access to Make, `make dynamoSetup` will do all of the db creation stuff for you. 
    - If you're without access to Make, make a folder called `dbData` in the repo's root. Then use `yarn createDb`. 
