This section breaks down each command by their uses, possible inputs, and defaults.

To view the implementation of the command in the code, simply click the command name in the heading to be redirected to that command's section in the source code.

# Summary
? : Optional parameter

| Command | Parameter(s) | Default(s) | Usage |
| ------- | ------------ | ---------- | ----- |
| `/print` | User? | | Print user's theme song |
| `/set` | Link <br /> Duration? | No change <br /> 10 seconds | Set user's theme song |
| `/set-duration` | Duration | No change | Set user's theme song duration |
| `/delete` |  |  | Delete user's theme song |
| `/set-outro`          | Link, Duration?       | No change, 10 seconds | Set user's outro song                 |
| `/set-outro-duration` | Duration              | No change             | Set user's outro song duration        |
| `/outro`              |                       |                       | Trigger outro and disconnect          |
| `/set-other`          | User, Link, Duration? | No change, 10 seconds | Set another user's theme song (Admin) |
| `/set-outro-other`    | User, Link, Duration? | No change, 10 seconds | Set another user's outro song (Admin) |
| `/add-to-cycle`       | Link, Duration?       | 10 seconds            | Add song to theme song cycle          |
| `/cycle`              |                       |                       | Print user's theme song cycle         |
| `/remove-from-cycle`  | Index                 |                       | Remove song from cycle                |
| `/clear-cycle`        |                       |                       | Clear entire theme song cycle         |

# [/print](https://github.com/Adamo-O/Theme-Song-Discord-Bot/blob/b7848d2b13d1c81aa9b9cf75d273b8ad0e0c17c6/app.py#L193-L215)

Prints the user's theme song.

## Parameters
- User (*optional*)
  - Username of a server member

## Usage
```
/print
```

## Example
<img width="396" alt="Printing theme song" src="https://user-images.githubusercontent.com/55419809/217752366-459aaee5-86e7-4e9c-b10f-304b6b5938b6.png">

# [/set](https://github.com/Adamo-O/Theme-Song-Discord-Bot/blob/b7848d2b13d1c81aa9b9cf75d273b8ad0e0c17c6/app.py#L217-L237)
Sets the user's theme song to the given link for the given duration.

## Parameters
- YouTube link
  - Public YouTube link
  - YouTube search criteria
    - Will select the first search option as the theme song
  - **Experimental**: Use the YouTube Share > Start at feature to create a link that starts the YouTube video at a given time
- Duration (seconds) (*optional*)
  - Default is 10
  - Decimal number between 1 and 20

## Usage

```
/set <YouTube link>
/set <YouTube link> <duration>
```

## Example
<img width="400" alt="Setting theme song" src="https://user-images.githubusercontent.com/55419809/217752619-3204d344-7a4f-4fa0-b6b9-1a90ca476343.png">

# [/set-duration](https://github.com/Adamo-O/Theme-Song-Discord-Bot/blob/b7848d2b13d1c81aa9b9cf75d273b8ad0e0c17c6/app.py#L239-L253)
Sets the user's theme song duration to the given decimal value.

## Parameters
- Duration (seconds)
  - Decimal number between 1 and 20

## Usage

```
/set-duration <duration>
```

## Example
<img width="315" alt="Setting theme song duration" src="https://user-images.githubusercontent.com/55419809/217753201-28cb4c41-322a-48b0-8e13-0ccb30d0a937.png">

# [/delete](https://github.com/Adamo-O/Theme-Song-Discord-Bot/blob/b7848d2b13d1c81aa9b9cf75d273b8ad0e0c17c6/app.py#L255-L265)
Deletes the user's theme song. The bot will no longer join the voice channel when the user enters.

## Parameters
None

## Usage

```
/delete
```

## Example
<img width="308" alt="Deleting user theme song" src="https://user-images.githubusercontent.com/55419809/217753548-cccdfe85-9a66-4c6c-8ded-680303e7245a.png">

# [/set-outro](https://github.com/Adamo-O/Theme-Song-Discord-Bot/blob/main/app.py#L600)

Sets the user's outro song to the given link for the given duration.

## Parameters

- YouTube link
  - Public YouTube link
- Duration (seconds) (optional)
  - Default is 10
  - Decimal number between 1 and 20

## Usage

```
/set-outro <YouTube link>
/set-outro <YouTube link> <duration>
```

# [/set-outro-duration](https://github.com/Adamo-O/Theme-Song-Discord-Bot/blob/main/app.py#L731)

Sets the user's outro song duration to the given decimal value.

## Parameters

- Duration (seconds)
  - Decimal number between 1 and 20

## Usage

```
/set-outro-duration <duration>
```

# [/outro](https://github.com/Adamo-O/Theme-Song-Discord-Bot/blob/main/app.py#L744)

Plays the user's outro song, then disconnects them from the voice channel.

## Parameters

None

## Usage

```
/outro
```

# [/set-other](https://github.com/Adamo-O/Theme-Song-Discord-Bot/blob/main/app.py#L585) ⚠️ Admin

Sets another user's theme song. Requires administrator permissions.

## Parameters

- User
  - Username of a server member (autocomplete available)
- YouTube link
  - Public YouTube link or search query
- Duration (seconds) (optional)
  - Default is 10
  - Decimal number between 1 and 20

## Usage

```
/set-other <user> <YouTube link>
/set-other <user> <YouTube link> <duration>
```

# [/set-outro-other](https://github.com/Adamo-O/Theme-Song-Discord-Bot/blob/main/app.py#L608) ⚠️ Admin

Sets another user's outro song. Requires administrator permissions.

## Parameters

- User
  - Username of a server member (autocomplete available)
- YouTube link
  - Public YouTube link or search query
- Duration (seconds) (optional)
  - Default is 10
  - Decimal number between 1 and 20

## Usage

```
/set-outro-other <user> <YouTube link>
/set-outro-other <user> <YouTube link> <duration>
```

# [/add-to-cycle](https://github.com/Adamo-O/Theme-Song-Discord-Bot/blob/main/app.py#L623)

Adds a song to the user's theme song cycle. When multiple songs are in the cycle, a random one plays each time the user joins a voice channel.

## Parameters

- YouTube link
  - Public YouTube link
- Duration (seconds) (optional)
  - Default is 10
  - Decimal number between 1 and 20

## Usage

```
/add-to-cycle <YouTube link>
/add-to-cycle <YouTube link> <duration>
```

# [/cycle](https://github.com/Adamo-O/Theme-Song-Discord-Bot/blob/main/app.py#L665)

Prints all songs in the user's theme song cycle, showing index, title, URL, and duration for each.

## Parameters

None

## Usage

```
/cycle
```

# [/remove-from-cycle](https://github.com/Adamo-O/Theme-Song-Discord-Bot/blob/main/app.py#L686)

Removes a song from the user's theme song cycle by index number.

## Parameters

- Index
  - Integer corresponding to the song's position (user `/cycle` to view indices)

## Usage

```
/remove-from-cycle <index>
```

# [/clear-cycle](https://github.com/Adamo-O/Theme-Song-Discord-Bot/blob/main/app.py#L710)

Removes all songs from the user's theme song cycle.

## Parameters

None

## Usage

```
/clear-cycle
```