This section breaks down each command by their uses, possible inputs, and defaults.

To view the implementation of the command in the code, simply click the command name in the heading to be redirected to that command's section in the source code.

# Summary
| Command | Parameter(s) | Default(s) | Usage |
| ------- | ------------ | ---------- | ----- |
| `$print` | | | Print user's theme song |
| `$set` | Link <br /> Duration | No change <br /> 10 seconds | Set user's theme song |
| `$set-duration` | Duration | No change | Set user's theme song duration |
| `$delete` |  |  | Delete user's theme song |

# [$print](https://github.com/Adamo-O/Theme-Song-Discord-Bot/blob/b7848d2b13d1c81aa9b9cf75d273b8ad0e0c17c6/app.py#L193-L215)
Prints the user's theme song.

## Parameters
None

## Usage
```
$print
```

## Example
![Printing theme song](https://user-images.githubusercontent.com/55419809/187098993-260a10c0-3e78-4690-abe1-578c80539f01.png)

# [$set](https://github.com/Adamo-O/Theme-Song-Discord-Bot/blob/b7848d2b13d1c81aa9b9cf75d273b8ad0e0c17c6/app.py#L217-L237)
Sets the user's theme song to the given link for the given duration.

## Parameters
- YouTube link
  - Public YouTube link
  - YouTube search criteria
    - Will select the first search option as the theme song
  - **Experimental**: Use the YouTube Share > Start at feature to create a link that starts the YouTube video at a given time
- Duration (seconds) *optional*
  - Default is 10
  - Decimal number between 1 and 20

## Usage

```
$set <YouTube link>
$set <YouTube link> <duration>
```

## Example
![Setting theme song](https://user-images.githubusercontent.com/55419809/187098979-88650833-334c-412c-adc4-0e2045d64b84.png)

# [$set-duration](https://github.com/Adamo-O/Theme-Song-Discord-Bot/blob/b7848d2b13d1c81aa9b9cf75d273b8ad0e0c17c6/app.py#L239-L253)
Sets the user's theme song duration to the given decimal value.

## Parameters
- Duration (seconds)
  - Decimal number between 1 and 20

## Usage

```
$set-duration <duration>
```

## Example
![Setting theme song duration](https://user-images.githubusercontent.com/55419809/187089264-8c039ade-641a-41b5-b468-8cb4a10f4316.png)

# [$delete](https://github.com/Adamo-O/Theme-Song-Discord-Bot/blob/b7848d2b13d1c81aa9b9cf75d273b8ad0e0c17c6/app.py#L255-L265)
Deletes the user's theme song. The bot will no longer join the voice channel when the user enters.

## Parameters
None

## Usage

```
$delete
```

## Example
![Deleting theme song](https://user-images.githubusercontent.com/55419809/187098931-4ab54614-832a-4424-a40c-adb0eaf45e75.png)