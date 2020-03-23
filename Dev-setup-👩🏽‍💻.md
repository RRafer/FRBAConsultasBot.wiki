If you're a developer and are looking to contribute, you probably want to set up a local development environment. Don't worry! We've got you covered.

## Tooling

We recommend you download and set up [VSCodium](https://vscodium.com) and download [NodeJS 10.x](https://nodejs.org/dist/latest-v10.x/) (we still have to dockerize the project, yeah, we know). With that set up, clone the repo!

## Environment variables

You'll need a series of environment variables that will ensure your local version of the bot runs nice and easy. Create a `.env` file in the root folder of your cloned project and add the following tokens:

```zsh
BOT_TOKEN=blablabla # a token for your personal bot version. get one by speaking with @BotFather at Telegram
DATABASE_URL=mongodb://localhost:27017 # the URL to your database
DATABASE_NAME=telegrambot # the name of your database
```

## Packages and bot startup

The bot needs other people's code to work. Open a console and run `npm install` to get a fresh install on all dependencies!

After that's done, run `node bot` to start up your bot. Remember you'll have to invite them to whatever chats you want to use to test it!