Bot commands may be sent from any text channel.

> 💡 We suggest creating a text channel just for bot commands. Users can mute this channel, and it will avoid cluttering other text channels.

# Setting theme song
Any user may set their theme song using the `$set` command.
Whether they are setting their first theme song, or are changing their current song, the command covers both use cases.

Simply write `$set <YouTube link> <duration>` as a message in any text channel.

[Click here for more information on the `$set` command.](./commands#set)

## Example
![Setting theme song](https://user-images.githubusercontent.com/55419809/187088806-947e7bab-d013-475e-8bf9-6d2d65c8e779.png)

*Note: Usually the bot response shows the YouTube video as an embedded link, with the video title and preview. 
This was removed in the wiki simply to minimize image size.*

# Printing theme song
With a theme song set, a user may print their current theme song using `$print`.

[Click here for more information on the `$print` command.](./commands#print)

## Example
![Printing theme song](https://user-images.githubusercontent.com/55419809/187089017-d7c793b9-1b49-44ff-96f0-2def5ebf3dc1.png)

# Changing theme song duration
With a theme song set, a user may change the duration of the theme song using `$set-duration`.

The duration may be any decimal number between 1 and 20 seconds.

[Click here for more information on the `$set-duration` command.](./commands#set-duration)

## Example
![Setting theme song duration](https://user-images.githubusercontent.com/55419809/187089264-8c039ade-641a-41b5-b468-8cb4a10f4316.png)

# Deleting theme song
With a theme song set, a user may delete their theme song using `$delete`.

After running the command, the bot will not join when the user enters a voice channel, and the user's theme song data and duration will be deleted from the database.

[Click here for more information on the `$delete` command.](./commands#delete)

## Example
![Deleting theme song](https://user-images.githubusercontent.com/55419809/187089102-cc8f5706-3c98-4765-ae81-fe4111d88925.png)
