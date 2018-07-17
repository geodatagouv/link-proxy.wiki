## State values

- `started`: check has started
- `blacklisted`: check didn’t start, the domain of the location was blacklisted
- `unsupported`: check didn’t start, the location was unsupported (split 7z files)
- `skipped`: check didn’t start, the `Cache-Control` header isn’t expired yet
- `analyzing`: check is running, the tree was created, identifying relevant files
- `finished`: check finished and was successful
- `errored`: an error happened (the `error` property is set, sometimes)