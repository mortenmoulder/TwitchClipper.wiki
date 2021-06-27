# Archiving
In version 1.0.5, I have introduced a logging feature, that logs which clips has been downloaded. It was suggested to me on Reddit here: https://www.reddit.com/r/DataHoarder/comments/o5zmmg/i_made_a_twitch_clip_downloader_thats_completely/h2wps2l/?utm_source=reddit&utm_medium=web2x&context=3

The logs are contained in `logs.json`, and it includes where the file was saved, as well as the most general information about a clip. Hopefully it will help a bunch of people in the future, if someone asks, if someone has a specific clip (because it was removed, the streamer was banned, et cetera).

If you decide to change your custom save expression, and you try to download clips again, it will NOT update the save path in the `logs.json` file. It will be the original save path.