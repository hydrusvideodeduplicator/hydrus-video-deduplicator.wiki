## Usage:

0. Backup your database and files unless you trust a stranger to not ruin your database.

1. [Enable the Hydrus Client API](https://hydrusnetwork.github.io/hydrus/client_api.html#enabling_the_api) and create an access key with all permissions. 

    - Make sure you enable `allow non-local connections` in `manage services->client api` if you are using WSL.
    - https is assumed by default but does not verify TLS cert unless you pass the cert's file path with `--verify-cert`

2. Run and enter your access key as a parameter

```sh
python3 -m hydrusvideodeduplicator --api-key="<your key>"
```

##### See full list of options with `--help`

Similar video files should now be marked as duplicates in Hydrus.

You can run the program again when you add more files to find more duplicates.

Hashes are stored in a database created in `~/.local/share/hydrusvideodeduplicator`