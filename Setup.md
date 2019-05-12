## Base Reqs
1. Make sure you have Git setup with GitHub.
2. Clone the repo to your local machine
(optional) setup an ssh key or other verification method with GitHub so your commits are nice n secure.
## Vagrant Setup
*Vagrant is a virtual machine provisioner that makes setup of a homogenous dev environment trivial for us. While it is certainly possible to run the bot on a host without using vagrant, you will need to manually install certain programs to do so.*
1. Install Vagrant for your system (this may also require you to install VirtualBox if it isn't already installed). There are installers for most major distributions on the vagrant website.
2. From *inside the repo*, on your terminal, type `vagrant up`. This will run the vagrantfile, installing and setting up the vm. This will take a while, like probably 10-15 minutes, and doesn't always look like it's doing something.
3. This will leave some residual changes in the vm, so `vagrant reload` to restart the vm.
4. You can now `vagrant ssh` into the vm. This should drop you into the `/vagrant` folder in the machine, where the project is. ***Anything you do in this folder will be replicated on the host machine***, as it is a **shared folder**.
## Inside Vagrant
*You can also run these outside if you're in a osx/linux environment*
1. run `make dependencies`. This installs the node packages for everything.
2. run `make dynamoSetup`. This creates the Serverless dynamo instance. You should only need to run this target the once, unless you delete the project's folder.

***If you need to update your tables, you can use `sls dynamodb seed --seed=mainTables` for that.***

## Make your part of the bot
1. You'll need to have access to what Discord calls an Application. You can make one [here](https://discordapp.com/developers/applications/).
2. Once you've done that, go into the application, and then the Bot section of Settings. Look for a Token. Grab that and stick it in the `key` variable in `./MoD/DiscordBot/config.js` (which you have to make yourself see [here](https://github.com/JohnnySn0w/MoD/wiki/config.js))
3. Put your own Discord ID as the `owner` variable for `./MoD/DiscordBot/config.js`.
4. Send the server owner this link, with CLIENTID replaced with your Application's client id: `https://discordapp.com/oauth2/authorize?&client_id=CLIENTID&scope=bot&permissions=8`
but replace the `CLIENTID` section with the Client ID of your bot, which should be in General Information in Settings for the application.

After you've done all this, you can move to the [Running the Bot](https://github.com/JohnnySn0w/MoD/wiki/Running-the-bot) section.