# Upgrade

Releases are named `YYYY.WW.N` — year, ISO week, and the release number within that week. To move to
the newest stable release:

```shell
docker pull ghcr.io/dgerrese/thatapp:stable
docker stop thatapp && docker rm thatapp
```

then run the command on [Install](Install) again. Your data is in the `thatapp-data` volume and is upgraded
in place when the app starts.

There are two channels. `:stable` moves only on a stable release, and it is the one to use.
`:latest` moves on every release, pre-releases included. To stay on one release, use its tag instead,
for example `ghcr.io/dgerrese/thatapp:2026.47.3`.

If you run the app [by hostname](By-hostname), run that page's `docker run` instead.

## Moving from Codeberg

Until November 2026 the image was `codeberg.org/diongerrese/thatapp`. If your `docker run` still names
it, change that name to `ghcr.io/dgerrese/thatapp:stable`, pull, and start the app again as above.
The data volume and the secret key stay as they are.
