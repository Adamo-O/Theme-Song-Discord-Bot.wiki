Bot commands may be sent from any text channel.

> 💡 We suggest creating a text channel just for bot commands. Users can mute this channel, and it will avoid cluttering other text channels.

# Setting theme song
Any user may set their theme song using the `$set` command.
Whether they are setting their first theme song, or are changing their current song, the command covers both use cases.

Simply write `$set <YouTube link> <duration>` as a message in any text channel.

[Click here for more information on the `$set` command.](./commands#set)

## Example
![Setting theme song](https://user-images.githubusercontent.com/55419809/187098979-88650833-334c-412c-adc4-0e2045d64b84.png)

*Note: Usually the bot response shows the YouTube video as an embedded link, with the video title and preview. 
This was removed in the wiki simply to minimize image size.*

# Printing theme song
With a theme song set, a user may print their current theme song using `$print`.

[Click here for more information on the `$print` command.](./commands#print)

## Example
![Printing theme song](https://user-images.githubusercontent.com/55419809/187098993-260a10c0-3e78-4690-abe1-578c80539f01.png)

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
![Deleting theme song](https://user-images.githubusercontent.com/55419809/187098931-4ab54614-832a-4424-a40c-adb0eaf45e75.png)
