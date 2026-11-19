# Backup

Everything is in the `thatapp-data` volume. Stop the app first, so the database is not mid-write:

```shell
docker stop thatapp
docker run --rm -v thatapp-data:/data -v "$PWD":/backup alpine tar czf /backup/thatapp-data.tgz -C /data .
docker start thatapp
```

To restore, stop and remove the app, replace the volume with the backup, and start it again with
the command on [Install](Install):

```shell
docker stop thatapp && docker rm thatapp
docker volume rm thatapp-data
docker run --rm -v thatapp-data:/data -v "$PWD":/backup alpine tar xzf /backup/thatapp-data.tgz -C /data
```

Back up `thatapp.env` too — the data is no use without its key.
