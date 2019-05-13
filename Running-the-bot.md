Once you have everything done in [Getting Started](https://github.com/JohnnySn0w/MoD/wiki/getting-started) you can type `yarn start` in the root directory, either in or outside of a VM (depending on your setup) and the Nodemon client will start, which lets us have a hot-reloaded codebase, so you can test changes to commands without manually restarting the node server(the node server is what is what the bot is running on in on your computer).

It should look something like this:
```
~/GitHub/MoD(master ✗) yarn start
yarn run v1.15.2
$ nodemon --max-old-space-size=2048 ./DiscordBot/index.js
[nodemon] 1.18.9
[nodemon] to restart at any time, enter `rs`
[nodemon] watching: *.*
[nodemon] starting `node --max-old-space-size=2048 ./DiscordBot/index.js`
Bot is running
```

At this point, you are done with setup, and ready to develop/host.

**if you are running in the Vagrant box:** Any restarts to the vm or vm recreation, due to all core pieces being the project directory on the host, will only require a `make startBot` afterwards. This will start dynamo and the bot.