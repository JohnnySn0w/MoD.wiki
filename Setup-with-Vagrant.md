## Vagrant Setup
*Vagrant is a virtual machine provisioner that makes setup of a homogenous dev environment trivial. There's a provided Vagrantfile in the repo which has config for a vagrant vm that, after these instructions, should be ready to run the bot.*
1. Install Vagrant for your system (this may also require you to install VirtualBox if it isn't already installed). There are installers for most major distributions on the vagrant website.
2. From *inside the repo*, on your terminal, type `vagrant up`. This will run the vagrantfile, installing and setting up the vm. This will take a while, like probably 10-15 minutes on a good connection, and doesn't always look like it's doing something.
3. This will leave some pending changes in the vm, so `vagrant reload` to restart the vm.
4. You can now `vagrant ssh` into the vm. This should drop you into the `/vagrant` folder in the machine, where the project is. ***Anything you do in this folder will be replicated on the host machine***, as it is a **shared folder**.
## Inside Vagrant
You'll need to uncomment all of the commented code in the Makefile for these to work fully.
1. run `make dependencies`. This installs the node packages for everything.
2. run `make dynamoSetup`. This creates the Serverless dynamo instance, and seeds/starts it. You should only need to run this target the once, unless you delete the project's folder.

Your dev/hosting environment is now set up.

***If you need to update your tables, you can use `sls dynamodb seed --seed=mainTables` for that.***