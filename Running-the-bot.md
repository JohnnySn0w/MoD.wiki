Once you have everything done in [Setup](https://github.com/JohnnySn0w/MoD/wiki/Setup) you can type `yarn start` inside  of the Vagrant box and the Nodemon client will start, which lets us have a hot-reloaded codebase, so you can test changes to commands without manually restarting the node server(the node server is what is what the bot is running on in on your computer).

It should look something like this:
```
vagrant@ubuntu-bionic:/vagrant$ make startBot 
sudo /vagrant/node_modules/serverless/bin/serverless dynamodb start --migrate
Dynamodb Local Started, Visit: http://localhost:8000/shell
Serverless: DynamoDB - created table MoD-entities-dev
yarn start
yarn run v1.13.0
$ nodemon ./DiscordBot/index.js
[nodemon] 1.18.9
[nodemon] to restart at any time, enter `rs`
[nodemon] watching: *.*
[nodemon] starting `node ./DiscordBot/index.js`
Bot is running
```

At this point, you are done with setup, and ready to develop.

Any restarts to the vm or vm recreation, due to all core pieces being the project directory, will only require a `make startBot` afterwards. This will start dynamo and the bot.