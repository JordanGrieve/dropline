# Dropline

A limited-stock product drop that cannot oversell, built to show how a backend holds up
when thousands of people press Buy in the same second.

One page, one product, 100 units. When the drop opens, everyone on the page can buy, and a
live counter shows the stock falling for every viewer at once.

**10,000 simultaneous buyers, 100 units, exactly 100 sold, three runs in a row.**
The [load-test notes](docs/results/NOTES.md) record how each run was measured.

![The drop page: a watch on the left, and on the right "Open", 100 of 100 units left, a progress line, the price and a Buy one button](docs/images/drop-page.jpg)

**Status:** runs locally in Docker. Not deployed yet. [What's next](#whats-next) lists what's left.

## The problem

A drop is a stampede. A brand announces a time, a crowd arrives, and the stock is gone in
seconds. If two buyers read "1 left" at the same moment and both go through, the shop has
sold something it doesn't have. That's a race condition, and it's easy to miss with
ten testers and hard to miss with ten thousand.

I look after the DFYNE storefront through its biggest drops and sale days. This project is
the backend side of that work, rebuilt from scratch so every part of it can be measured.

## How it avoids overselling

The database decides, not the application. There's no "read the stock, check it, then
write". The stock is taken in one statement:

```sql
UPDATE stock
   SET remaining = remaining - 1
 WHERE drop_id = ? AND remaining > 0
RETURNING remaining;
```

If no row comes back, the drop has sold out and the buyer gets a 409. The statement is in
[`ConditionalUpdateStrategy.java`](backend/src/main/java/com/jordangrieve/dropline/purchase/strategy/ConditionalUpdateStrategy.java).

Three other decisions matter:

- **The test proves it can fail.** `DeliberateOversellTest` sends 500 buyers at one unit
  through an unguarded read-then-write, with the database's own check removed too, and must
  drive the stock below zero. If it ever stops doing that, the concurrency test has stopped
  testing anything.
- **The load test is the acceptance test.** `load/headline.js` exits non-zero if the final
  stock isn't exactly zero, any response is unexpected, or purchases are too slow (a p95 of
  2 s or more, or a p99 of 5 s or more). Every run is written up in the
  [notes](docs/results/NOTES.md) with its conditions, and all but run 7 have their k6 summary
  saved beside them.
- **A live counter designed for screen readers.** A counter falling from 100 to 0 would be
  read out about a hundred times. Instead, a separate throttled announcer
  (`frontend/src/useAnnouncer.ts`) says only the milestones, plus "sold out" and "purchase
  confirmed" straight away. [ACCESSIBILITY.md](ACCESSIBILITY.md) explains why.

## How it works

```text
browser ──► nginx ──┬──► app1 ─┐
                    └──► app2 ─┴──► Postgres   (the stock and the purchase audit trail)
                          │
                          └────► Redis pub/sub (a purchase on either instance reaches
                                                every viewer's WebSocket)
```

| Part | Built with |
| --- | --- |
| Backend ([`backend/`](backend/)) | Java 21, Spring Boot 4, plain WebSocket, Flyway migrations |
| Front end ([`frontend/`](frontend/)) | React 19, Vite, TypeScript, Tailwind CSS |
| Data | Postgres 16; Redis 7 for fan-out between instances |
| Observability | OpenTelemetry Java agent into Grafana (otel-lgtm), with a provisioned dashboard |
| Load testing | k6 |

[TECH-STACK.md](TECH-STACK.md) gives the reason for each choice.

![A Grafana Tempo view of purchase traces during a load run](docs/results/2026-10-21-tempo-purchase-traces.jpg)

## Run it

You need Docker, with ports 8080 and 3000 free. This starts two app instances behind nginx,
with Postgres, Redis and Grafana.

On macOS or Linux, make the build script executable first, or the image won't build:

```bash
chmod +x backend/gradlew
```

Then, on any system:

```bash
docker compose -f infra/docker-compose.cluster.yml up -d --build
```

- The drop page: <http://localhost:8080>
- Grafana: <http://localhost:3000>

The drop opens by itself two minutes after the first start. To open it sooner, use
**Reset the drop** on the **Backend** page (<http://localhost:8080/backend>). **Simulate 200
buyers** on the same page lets you watch the counter move without a load tool.

To run the backend and front end separately for development, see
[backend/README.md](backend/README.md) and [frontend/README.md](frontend/README.md). The
tests need JDK 21, and Docker running, because they start a real Postgres through
Testcontainers:

```bash
cd backend
./gradlew test
```

To run the 10,000-buyer test yourself, see [load/README.md](load/README.md).

## Results

The runs below were on one laptop: every service in Docker Desktop (WSL2), with k6 in a container
on the same network. Two app instances, 10,000 buyers firing in the same instant, warm JVMs.
From a cold start the count is still exact but the p99 is slower: 1.83 s in
run 7, read from the terminal because its summary file was lost.

| Run | Sold | Unexpected responses | p50 | p95 | p99 |
| --- | --- | --- | --- | --- | --- |
| 9 | 100 | 0 | 150 ms | 416 ms | 468 ms |
| 10 | 100 | 0 | 354 ms | 470 ms | 488 ms |
| 11 | 100 | 0 | 187 ms | 353 ms | 378 ms |

Live updates: 5,000 viewers connected across both instances, and each received every one
of 5 purchases (25,000 of 25,000 messages), with 0 errors.

Along the way, the first limit turned out to be Windows itself. It caps the TCP listen queue
at about 200 connections, whatever the app asks for. That's why the headline runs are on
Linux. [Run 2 in the notes](docs/results/NOTES.md) shows how it was found.

## Limitations

- These are laptop numbers, with k6 on the same machine as the system under test. They
  prove correctness under load, not production capacity.
- Only one purchase strategy (`conditional`) is built. Optimistic and pessimistic locking
  are planned for comparison.
- It isn't deployed yet.

## What's next

- Deploy to one small VPS ([docs/DEPLOY.md](docs/DEPLOY.md) has the steps).
- Add the two other concurrency strategies and compare them under the same load.
- Kill an instance and drop the network mid-drop, and show the count still holds.

## The documents

| File | What it covers |
| --- | --- |
| [SCOPE.md](SCOPE.md) | What's in, what's out, and the build order |
| [SUCCESS.md](SUCCESS.md) | What finished looks like, and the numbers that decide it |
| [TECH-STACK.md](TECH-STACK.md) | Every choice and why |
| [ACCESSIBILITY.md](ACCESSIBILITY.md) | Making a live-updating page accessible |
| [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) | How the pieces fit together |
| [docs/results/NOTES.md](docs/results/NOTES.md) | Every load run, with its conditions |

## License

There's no licence file, so the code isn't licensed for reuse.
