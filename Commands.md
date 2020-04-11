The bot has currently the following commands available for use. Bear in mind that not all commands may be enabled for all chats - they can be enabled and disabled by config.

* [Public commands](#public-commands)
    * [`/excel`](#excel)
    * [`/google`](#google-text)
    * [`/links`](#links)
* [Admin commands](#admin-commands)
    * [`/nuke` and `/denuke`](#nuke-and-denuke)

## Public commands

The following commands can be used by anyone in a chat containing the FRBA bot.

### `/excel`

Displays a helpful message with a link to our wonderful Professors' excel. We're tired of always writing the same thing whenever someone wants to know X professor's usual class days or what's the best professor for X course.

### `/google {text}`

Returns a link to [Let Me Google That For You](https://lmgtfy.com) for a given text, to teach the least sharp students how to google things.


### `/links`
Returns a list of links to the groups that have been loaded into the database.

## Private commands

### `/start`

Initializes the bot and send a beautiful welcome message with the purpose of the bot. This command doesn't work on group chat

## Admin commands

The following commands can be used only by admins and owners in a chat containing the FRBA bot.

### `/nuke` and `/denuke`

As the FRBA groups are public, we get a lot of bots, trolls and various colorful inhabitants of the internet annoying every now and then. `/nuke` allows an admin to ban someone on all predefined groups, and `/denuke` is a nice tool if you messed up and nuked someone you didn't mean to 😅 

This method works for two scenarios right now:

* If you're replying to someone's message with `/nuke` 💥 
* If you're mentioning one or more people, 💥 for all of them
