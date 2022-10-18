# Command line arguments

Running `./twitchclipper --help` will give you these options:

```
-u, --username    Twitch username

--from            Date from (e.g 2021-05-15) inclusive

--to              Date to (e.g 2021-05-22) inclusive

--update          Check for update and update

--help            Display this help screen.

--version         Display version information.
```

## List of arguments
| Argument   | Required                       | Description                                                                      |
|------------|----------------------------------|--------------------------------------------------------------------------------|
| --username | Yes (unless when using --update) | Which Twitch user's clips you want to download                                 |
| --from     | No (except when --to is set)     | When you want to start downloads from, written as yyyy-MM-dd (e.g. 2021-05-15) |
| --to       | No (except when --from is set)   | When --from is provided, this is the end date (e.g. 2021-05-22)                |
| --update   | No                               | Checks for an update and then updates                                          |
