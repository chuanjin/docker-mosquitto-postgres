# docker-mosquitto-postgres

> **⚠️ Archived / Legacy Notice:** This repository uses **Mosquitto 1.6.9** and **[mosquitto-auth-plug](https://github.com/jpmens/mosquitto-auth-plug)** (which has been deprecated upstream). For **Mosquitto 2.0+** setups, consider using **[mosquitto-go-auth](https://github.com/iegomez/mosquitto-go-auth)** or Mosquitto's built-in **Dynamic Security** plugin instead.

This is a combination of [mosquitto](https://github.com/eclipse/mosquitto) broker, with [auth plugin](https://github.com/jpmens/mosquitto-auth-plug) using PostgreSQL as backend, inspired by [docker-mosquitto](https://github.com/jllopis/docker-mosquitto).


To start:
```sh
docker compose up --build
```

Mosquitto listens on ports `1883` (MQTT) and `1884` (WebSockets).
