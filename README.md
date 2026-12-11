# Ankra Guestbook

A deliberately small web app that proves a real deployment: it renders, it talks to
PostgreSQL, and it tells you which pod answered.

- `GET  /`         guestbook page — entries, pod name, live DB status
- `POST /`         adds an entry (form post)
- `GET  /healthz`  readiness — fails until PostgreSQL answers

## Configuration

`DATABASE_URL`, or the discrete `PGHOST` / `PGPORT` / `PGUSER` / `PGPASSWORD` /
`PGDATABASE` / `PGSSLMODE` variables. `PORT` defaults to 8080. `POD_NAME` and
`APP_VERSION` are surfaced in the UI.

The app retries the database for 60s on boot rather than crash-looping, and the
schema is created on first connect.

## Local

```sh
docker run -d --name pg -e POSTGRES_PASSWORD=guestbook -e POSTGRES_DB=guestbook -p 5432:5432 postgres:17-alpine
PGPASSWORD=guestbook go run .
```

## Deploy to Ankra

[Deploy Guestbook to Ankra](https://platform.ankra.app/next/deploy?repo=ankraio/ankra-guestbook) puts a Go web app with PostgreSQL on your Ankra playground with a live HTTPS address. It needs no Git connection and nothing to type: the database password is generated for you. The deploy file is `.ankra/deploy.yaml` and its manifests are in `deploy/manifests/`; the image is public and pinned by digest. To change the code, fork the repository and add it to Ankra as an application.
