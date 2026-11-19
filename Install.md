# Install

## 1. Make a secret key — once, and keep it

ThatApp encrypts your Jira API tokens with a key only you hold. **Generate your own; never reuse
someone else's.** Anyone with your key and your data volume can read your tokens.

```shell
docker run --rm alpine sh -c 'head -c 32 /dev/urandom | base64'
```

Put it in a file called `thatapp.env`, next to your timezone:

```shell
THAT_SECRET_KEY=<the key you just generated>
THAT_TIMEZONE=Europe/Amsterdam
```

`THAT_TIMEZONE` is an [IANA name](https://en.wikipedia.org/wiki/List_of_tz_database_time_zones). It
decides where your day ends, for the end-of-day push and the weekly rollup.

**If you lose the key**, the app cannot read the tokens it stored. Your time entries survive, but you
will have to enter each Jira API token again. Keep the file somewhere safe and out of version
control.

## 2. Start it

```shell
docker run -d --name thatapp --restart unless-stopped \
  -p 127.0.0.1:8080:8080 \
  -v thatapp-data:/data \
  --env-file thatapp.env \
  ghcr.io/dgerrese/thatapp:stable
```

Open <http://localhost:8080>.

If 8080 is already taken, see [Another port](Another-port). To open the app by name instead of a
port, see [By hostname](By-hostname).

**Keep the `127.0.0.1:` in front of the port.** ThatApp has no login and no defence against
cross-site requests, so anything that can reach the port can use your Jira tokens.
`127.0.0.1:8080:8080` makes it reachable from your own machine only; plain `-p 8080:8080` publishes
it to every network you are on. Binding to your own machine keeps other machines out, but it does
not stop a malicious web page open in your own browser from sending requests to it.
