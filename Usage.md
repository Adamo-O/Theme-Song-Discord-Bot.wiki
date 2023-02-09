Bot commands may be sent from any text channel.

> 💡 The bot's command responses are hidden to all other users, so it won't ever clog up any text channels!

# Setting theme song
Any user may set their theme song using the `/set` command.
Whether they are setting their first theme song, or are changing their current song, the command covers both use cases.

Simply write `/set <YouTube link> <duration>` as a message in any text channel.

[Click here for more information on the `/set` command.](./commands#set)

## Example
<img width="400" alt="Setting theme song" src="https://user-images.githubusercontent.com/55419809/217752619-3204d344-7a4f-4fa0-b6b9-1a90ca476343.png">

*Note: Usually the bot response shows the YouTube video as an embedded link, with the video title and preview. 
This was removed in the wiki simply to minimize image size.*

# Printing theme song
With a theme song set, a user may print their current theme song using `/print`.

[Click here for more information on the `/print` command.](./commands#print)

## Example
<img width="396" alt="Printing theme song" src="https://user-images.githubusercontent.com/55419809/217752366-459aaee5-86e7-4e9c-b10f-304b6b5938b6.png">

# Changing theme song duration
With a theme song set, a user may change the duration of the theme song using `/set-duration`.

The duration may be any decimal number between 1 and 20 seconds.

[Click here for more information on the `/set-duration` command.](./commands#set-duration)

## Example
<img width="315" alt="Setting theme song duration" src="https://user-images.githubusercontent.com/55419809/217753201-28cb4c41-322a-48b0-8e13-0ccb30d0a937.png">

# Deleting theme song
With a theme song set, a user may delete their theme song using `/delete`.

After running the command, the bot will not join when the user enters a voice channel, and the user's theme song data and duration will be deleted from the database.

[Click here for more information on the `/delete` command.](./commands#delete)

## Example
<img width="308" alt="Deleting user theme song" src="https://user-images.githubusercontent.com/55419809/217753548-cccdfe85-9a66-4c6c-8ded-680303e7245a.png">