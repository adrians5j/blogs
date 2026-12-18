In September we released standalone Webiny as an alpha. It was Webiny without AWS: a Node process, a SQL database and a folder for files. The core worked, and we said so. We also said that getting out of alpha was the job.

With 6.6.0, standalone Webiny is in beta.

Alpha meant "it runs, try it on your laptop". Beta means we think you can put it in production, on infrastructure you pick, and we have numbers to back that up. This post covers what changed since September, what we measured, and what is still missing.

## It ships in the normal release now

The alpha needed `create-webiny-project@alpha`. That's gone. Standalone is part of 6.6.0, so the regular command offers it:

```bash
npx create-webiny-project my-webiny-project
```

The first question is still how you want to host the project. Pick Standalone, pick a database, and run `yarn dev`. Webiny comes up at `http://localhost:3001`, with the API under `/api`. You still don't need an AWS account, and nothing gets deployed.

The database prompt changed too. A PostgreSQL project no longer needs a Postgres server on your laptop. Under `yarn dev` it runs PGlite, which is Postgres compiled to WebAssembly, next to the API. When you build and deploy, the same project connects to a real Postgres server. You install nothing, and you still develop on Postgres.

The prompt also has a new option: Supabase. Pick it and Webiny runs on Postgres in your own Supabase project, during development too. You create two database roles once, set four variables, and that's it.

SQLite is still there, for development only. We test Webiny in production on Postgres only, so that's the database to run it on.

## Docker comes with the project

This was the most common question after the alpha. "Fine, it runs on my laptop. How do I run it on a server?"

Every new PostgreSQL project now comes with a `Dockerfile` and a `compose.yml`. SQLite projects get them too, for trying the images, but production means Postgres. The Dockerfile builds two images. One is the API, a Node process. The other is the Admin app, served by nginx. The nginx image also sends `/api` to the API container, so both share one address.

```bash
docker compose up --build
```

That's a complete production setup on one machine, at `http://localhost:8080`. On a public server you set `WEBINY_PUBLIC_URL` in `.env` and put a TLS proxy in front of it.

The secrets moved too. In the first alpha, the config file held placeholder values for them. Now the API reads all four from environment variables when it starts, and `create-webiny-project` writes random values for them into `.env`. The same image runs in every environment, and only the settings change.

## Search runs in Postgres

In September we said OpenSearch support was in progress. We changed our minds. Webiny is not adding OpenSearch, on standalone or on AWS. Search goes to Postgres.

In the alpha, every database filtered in memory. The API loaded a model's entries and searched them in the Node process. On Postgres, search and filters now run in the database. Every word of the search term has to match a word in a searchable field. The last word also matches the start of a word, so results show up while you type. Filters and sorting use indexed columns, so list queries stay fast as a model grows.

That's one less cluster to run and pay for. SQLite still filters in memory, which is fine on a laptop.

## More than one machine

One machine is a single point of failure, and you grow it by buying a bigger machine. For a lot of teams that is fine. For the rest, the API now runs as several containers behind a load balancer.

That needed three things the alpha didn't have.

**Files in a bucket.** File Manager can write to any S3-compatible bucket: AWS S3, Cloudflare R2, Backblaze B2, Google Cloud Storage, or SeaweedFS if you host your own. A file uploaded through one machine has to be readable through every other one, and a local folder can't do that. Image resizing works on standalone too now, which it didn't in the alpha.

**Websockets across processes.** A browser holds its websocket open to one API process. When another process saves an entry, something has to carry the message across. Standalone uses Redis or Valkey for that. You set `WEBINY_REDIS_URL` and it works.

**A clean stop.** Container platforms stop old containers during every deploy. The API now handles `SIGTERM`. It stops taking new requests and lets the ones in flight finish. It also closes websockets with a code that tells the browser to reconnect. Its keep-alive timeout is also longer than a load balancer's, so the balancer never sends a request down a connection the API just closed.

Background tasks and scheduled publishing need nothing extra. Any API process can run them. A claim in the database makes sure only one process runs each task.

Our end-to-end tests now include a standalone variant with two API processes behind nginx, so CI tests the multi-machine setup too.

## We load-tested it

We wanted a real number before calling this a beta. So we built the setup a typical team would build on AWS and pushed load at it with k6, from a separate machine:

- 2 API containers, one per c7g.large machine (2 Graviton cores, 4 GB)
- an Application Load Balancer
- RDS for PostgreSQL 17, ElastiCache for Valkey, and S3

![Webiny standalone load test: 220 CMS reads per second at 124 ms p95, 200 mixed requests per second at 133 ms p95, 0 failed out of 307,000](./standalone-webiny-beta/load-test.png)

The setup handled 220 CMS reads per second with a p95 of 124 ms. With 90% reads and 10% writes, it handled 200 requests per second at 133 ms. Across all runs it served about 307,000 requests and none failed.

The chart is the part I find most interesting. Postgres was never the limit. Its CPU stayed under 50%, with at most 3 connections in use. The limit was one CPU core. Node runs JavaScript on one core, and each machine ran one API process. So every machine used half of its CPU, and the other core did almost nothing. Run a second API container per machine and the same hardware should take more load. We haven't measured that yet, so treat it as the next test, not a result.

That whole setup costs about $365 a month at on-demand prices in eu-central-1. One machine running `docker compose` costs a lot less.

Load testing also found real problems, which is the point of doing it. We fixed the ones that showed up. Webhooks were found with a word search, and now they use an exact match. Long text was stored compressed on SQL, which cost CPU on every read, so it is now stored as plain text. A few tables were checked on every call, and now each process checks them once. Each fix was small. Between our first and last run, the API CPU cost of a read went from 11.8 ms to 10.0 ms.

## Docs, finally

Standalone now has its own section in the docs:

- configuration: databases, file storage and sign-in in `webiny.config.tsx`
- every environment variable the API reads
- deploying with Docker
- running on several machines, with the numbers above
- CI/CD: building the images and rolling them out
- operations: logs, health checks, shutdown and backups

We also renamed things. The docs called Standalone and AWS "deployment targets", while the CLI asks how you want to *host* the project. They are hosting types now, everywhere.

## What's still missing

A beta is not done, so here is what you won't find yet.

- **No content migration between standalone and AWS.** Project code moves fine, because extensions, plugins and admin customisations are the same on both. Content doesn't move yet. Decide before you put content in.
- **No ready-made infrastructure templates.** You get the images and `compose.yml`. The Terraform for ECS, or whatever your platform needs, is still yours to write. We'd like to ship templates for the common platforms, starting with ECS.
- **No dedicated health route.** Health checks use `/graphql`, which works, but it isn't pretty.

## Try it

If you looked at the alpha and decided to wait, this is a good time to look again. Run it on your laptop in a minute, then run `docker compose up` on a server.

And if you run it somewhere real, tell us how it goes. That includes the parts that annoy you. The alpha feedback shaped most of this list, and the beta feedback will decide what goes on the next one.
