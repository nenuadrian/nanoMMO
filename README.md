[![nanoMMO, an MMORPG built from scratch in C++](.github/game.gif)](https://nanommo.nenuadrian.com)

# nanoMMO

[![CI](https://github.com/nenuadrian/nanommo/actions/workflows/ci.yml/badge.svg)](https://github.com/nenuadrian/nanommo/actions/workflows/ci.yml) [![Dependencies](https://github.com/nenuadrian/nanommo/actions/workflows/dependencies.yml/badge.svg)](https://github.com/nenuadrian/nanommo/actions/workflows/dependencies.yml)
[![Linux](https://img.shields.io/github/check-runs/nenuadrian/nanoMMO/main?nameFilter=build&label=Linux)](https://github.com/nenuadrian/nanoMMO/actions/workflows/ci.yml)
[![Windows](https://img.shields.io/github/check-runs/nenuadrian/nanoMMO/main?nameFilter=windows&label=Windows)](https://github.com/nenuadrian/nanoMMO/actions/workflows/ci.yml)
[![clang-tidy](https://img.shields.io/github/check-runs/nenuadrian/nanoMMO/main?nameFilter=tidy&label=clang-tidy)](https://github.com/nenuadrian/nanoMMO/actions/workflows/ci.yml)
[![AddressSanitizer and UBSan](https://img.shields.io/github/check-runs/nenuadrian/nanoMMO/main?nameFilter=sanitize%20%28asan%29&label=ASan%20%2B%20UBSan)](https://github.com/nenuadrian/nanoMMO/actions/workflows/ci.yml)
[![ThreadSanitizer](https://img.shields.io/github/check-runs/nenuadrian/nanoMMO/main?nameFilter=sanitize%20%28tsan%29&label=TSan)](https://github.com/nenuadrian/nanoMMO/actions/workflows/ci.yml)
[![Fuzzing](https://img.shields.io/github/check-runs/nenuadrian/nanoMMO/main?nameFilter=fuzz&label=fuzzing)](https://github.com/nenuadrian/nanoMMO/actions/workflows/ci.yml)
[![Coverage](https://img.shields.io/endpoint?url=https%3A%2F%2Fnenuadrian.github.io%2FnanoMMO%2Fcoverage%2Fbadge.json)](https://nenuadrian.github.io/nanoMMO/coverage/)

nanoMMO is a devlog where I build an MMO from scratch in C++, with features I'd like to see exist,
even if some might be impractical for most games, such as players creating their own skills. It's a
learning journey, with the software engineering and the hard parts out in the open, and not always
about the gameplay. It covers a C++ server, a C++ client, and everything around them.

The episodes are [on YouTube](https://www.youtube.com/playlist?list=PLJcOiy0pkaG4), from the plan in
episode one. Each episode's code is a git tag (`ep001/end`, `ep002/end`, ...), and
[the series' website](https://nanommo.nenuadrian.com) has a page for each episode, with its code at
each step. The reasons behind the design are in [docs/decisions](docs/decisions/).

![Playing nanoMMO, with arthur's portrait and his target at the top, the compass and the round minimap, the chat and the hotbar](docs/screens/playing.jpg)

![A crowd of bots in the Meadows, around the spires](docs/screens/interface.jpg)

More screens, and every episode, are on [the series' website](https://nanommo.nenuadrian.com).

## Get started

[Getting started](docs/getting-started.md) goes from a clone to playing, a step at a time, on macOS
and Ubuntu 24.04, with what each error means. The short version takes you as far as the login
server.

```bash
git clone https://github.com/nenuadrian/nanoMMO.git
cd nanoMMO
# What this machine is missing, and the command that installs it.
scripts/doctor.sh
cmake --preset release
cmake --build --preset release
ctest --preset release
# MySQL, Redis, Consul and the saver, then the certificates, once.
docker compose up -d --build mysql redis consul saver
scripts/certificates.sh
./build/bin/nanommo_login
```

Then start the world and the game, each in a terminal of its own.

```bash
./build/bin/nanommo_server
./build/bin/nanommo_client
```

Or build and check it all with only Docker installed.

```bash
# Build and run the tests on Ubuntu.
docker build --target test .
# Check the code style, and the translations.
docker build --target lint .
# The server image, if the tests pass.
docker build --target server -t nanommo-server .
# The login server's image.
docker build --target login -t nanommo-login .
# The saver's image.
docker build --target saver -t nanommo-saver .
# API docs in site/.
docker build --target docs --output site .
```

In Docker, the client's tests open their window on a virtual display from Xvfb, and render with
llvmpipe, Mesa's OpenGL driver that runs on the CPU. So they don't need a screen or a GPU.

The servers keep accounts in MySQL, and hand logins over through Redis. The game server saves the
players into Redis, and a saver takes them on to MySQL (see [Saving players](docs/saving.md)).
Each game server is a world, which registers with Consul, and the login server lists the worlds
from there (see [Worlds](docs/worlds.md)). Docker Compose runs MySQL, Redis, Consul and the saver, and
before them Flyway, which makes the tables from the migrations in `db/` (see
[Migrations](docs/saving.md#migrations)). The clients talk to the servers over TLS, with certificates from an
authority of our own, which `scripts/certificates.sh` makes the first time (see [TLS](docs/accounts.md#tls)).
The client asks the login server on `localhost`, or on the host you give it, and how to play from
another computer is in [Getting started](docs/getting-started.md#6-play-from-another-computer).

`protocol/nanommo.proto` is the contract between the client and the servers. The build runs protoc on
it, and all sides use the C++ it generates. Items, monsters and NPCs are data (see
[Content](docs/content.md)).
