# By hostname

You can skip the published port and open ThatApp by name instead. That needs something on your
machine that gives containers names: [docker-hoster](https://github.com/thisisdevelopment/docker-hoster)
on Linux, or [OrbStack](https://orbstack.dev) on macOS. **Without one of them, this setup gives you an
app you cannot reach.**

There is no `-p` in either command, so nothing is published on your machine's ports. The same
warning as the port still applies: a malicious web page open in your own browser can send requests
to the app.

Everywhere else this wiki says `http://localhost:8080`, use the address below. To upgrade or
restore, run the `docker run` below again instead of the one on [Install](Install).

## With docker-hoster

docker-hoster watches your containers and writes each one's address and hostname into your
machine's `/etc/hosts`. The app is then at <http://thatapp.docker>.

Add one line to `thatapp.env`, so the app listens on port 80 and the address needs no port:

```shell
THAT_ADDR=:80
```

Then start it:

```shell
docker network create thatapp-net
docker run -d --name thatapp --restart unless-stopped \
  --network thatapp-net \
  --hostname thatapp.docker \
  -v thatapp-data:/data \
  --env-file thatapp.env \
  ghcr.io/dgerrese/thatapp:stable
```

- **The network is required.** docker-hoster ignores containers on Docker's default `bridge`
  network, because that network gives them no DNS names. Any network you create yourself works,
  and you create it only once.
- `--hostname thatapp.docker` is the name docker-hoster writes into `/etc/hosts`. It also adds
  `thatapp.containers.docker`, from the container name.
- Without the `THAT_ADDR` line the app listens on 8080, at <http://thatapp.docker:8080>.
- The value is an address, not a port number: `:80`, never `80`. The app does not start with `80`.

The container's address is on a Docker network that only your own machine can reach — Docker 28 and
newer block other machines from it.

## With OrbStack

OrbStack names every container `<container-name>.orb.local` and finds the port the app listens on by
itself, so the app needs no extra network, hostname or `THAT_ADDR`:

```shell
docker run -d --name thatapp --restart unless-stopped \
  -v thatapp-data:/data \
  --env-file thatapp.env \
  ghcr.io/dgerrese/thatapp:stable
```

The app is then at <http://thatapp.orb.local>. If it does not answer, check that **Allow access to
container domains & IPs** is on, in OrbStack's Settings → Network.
