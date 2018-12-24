Once you have everything done in [Setup](https://github.com/JohnnySn0w/MoD/wiki/Setup), you can type `npm start` inside or outside of the Vagrant box (preferably outside as it reduces overhead) and the Nodemon client will start, which lets us have a hot-reloaded codebase, so you can test changes to commands without manually restarting the node server(the node server is what is what the bot is running on in on your computer).

It should look something like this:
```
~/GitHub/MoD(Master √) npm start

> mod@0.1.0 start /Users/michaelmahan/GitHub/MoD
> nodemon ./DiscordBot/index.js

[nodemon] 1.18.9
[nodemon] to restart at any time, enter `rs`
[nodemon] watching: *.*
[nodemon] starting `node ./DiscordBot/index.js`
```

At this point, you are done with setup, and ready to develop or simply host.