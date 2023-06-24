## Usage:

0. Backup your database and files unless you trust a stranger on an anonymous Github alternate account to not ruin your hard work. 

1. [Enable the Hydrus Client API](https://hydrusnetwork.github.io/hydrus/client_api.html#enabling_the_api) and create an access key with all permissions.

2. Run and enter your access key as a parameter

```sh
python3 -m hydrus_video_deduplicator --api-key="<your key>"
```

##### See full list of options with `--help`

Similar video files should now be marked as duplicates in Hydrus.

You can run the program again when you add more files to find more duplicates.

Hashes are stored in a database file created in `~/.local/share/hydrus_video_deduplicator`