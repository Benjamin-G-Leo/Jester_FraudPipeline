<div align="center">

<img src="docs/icon.svg" width="88" alt="A payment card with an alert">

# Jester: Real-time Fraud Detection

**Watches card purchases as they happen, flags the suspicious ones<br>and shows why on a live dashboard.**

![Python](https://img.shields.io/badge/Python-3-3776AB?logo=python&logoColor=white)
![Apache Kafka](https://img.shields.io/badge/Apache_Kafka-streaming-231F20?logo=apachekafka&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-state-DC382D?logo=redis&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-dashboard-FF4B4B?logo=streamlit&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker&logoColor=white)
![Tests](https://img.shields.io/badge/Tests-115-22A06B)

[**What it catches**](#the-three-things-it-catches) · [**How it works**](#how-it-works) · [**The logic**](#the-logic) · [**Run it**](#run-it-yourself) · [**The restart test**](#why-redis-a-test-that-proves-it) · [**Limits**](#limits-worth-knowing)

<img src="docs/dashboard.png" width="820" alt="The live dashboard: counters, a world map of alerts, a legend and three lists of alerts">

*All data is fake, made up by the producer.*

</div>

---

## About

I built this to practise how real-time systems work: **Kafka** moves the messages, **Redis** remembers each customer,
**Python** makes the decisions and **Streamlit** shows the result.

**Click any alert to see why it was flagged,** with the numbers behind it and the route on a map:

![The detail popup for an impossible trip from New York to Tokyo](docs/alert-detail.png)

## The three things it catches

| Alert | What it means | It is flagged when |
|---|---|---|
| **Impossible travel** | The same card is used in two cities too far apart to have travelled between. | The cities are 500+ km apart and getting there would need more than 900 km/h (faster than a plane). Example: Mumbai, then New York five minutes later. |
| **Velocity** | Lots of purchases all at once. It looks like a stolen card being used in a hurry. | 6 or more purchases within 10 seconds. |
| **Amount spike** | One purchase far bigger than that customer's normal. | More than 5 times their average, and well above their usual ups and downs, once we have seen 5 of their purchases. Example: $800 from someone who usually spends $40. |

A customer gets at most one alert per type every 30 seconds, so one burst does not flood the screen.

## How it works

Imagine a bank watching card purchases as they happen.

1. A **producer** makes up purchases, about 100 a second. A few percent are planted fraud, so there is something to catch.
2. **Kafka** carries them. Think of it as a post office with labelled mailboxes (called *topics*). Purchases go into the `transactions` mailbox.
3. The **detector** picks up each purchase and asks: does this look wrong *for this customer*? To answer, it has to remember things about each customer, like where they last paid and what they usually spend. It keeps those notes in **Redis**, which is a very fast notebook.
4. When something looks wrong, the detector drops an **alert** into a second mailbox, `fraud_alerts`.
5. The **dashboard** reads the alerts and shows them: counters, a map, and lists you can click.

```mermaid
flowchart LR
  P["Producer<br/>fake purchases"] --> T[/"Kafka<br/>transactions"/]
  T --> D["Detector<br/>three rules"]
  D <--> R[("Redis<br/>notes on each customer")]
  D --> A[/"Kafka<br/>fraud_alerts"/]
  A --> W["Live dashboard"]
  D -.->|"unusable messages"| Q[/"Kafka<br/>transactions_dlq"/]
```

## The logic

For each purchase, the detector:

1. **Checks the message.** Broken or incomplete ones are set aside so they can't stop the stream.
2. **Loads its notes on the customer:** last city and time, usual spending, and recent purchases.
3. **Runs three checks:**

| Rule | The check |
|---|---|
| **Impossible travel** | `speed = distance ÷ time` since the last purchase. Flag it above 900 km/h, if the cities are at least 500 km apart. |
| **Velocity** | Count purchases in the 10 seconds up to this one. Flag 6 or more. |
| **Amount spike** | Flag it if it's over 5 times the customer's average *and* more than 4 standard deviations above it. |

4. **Updates the notes.** A spike is left out of the average; otherwise one fraud would make the next one look normal.
5. **Sends alerts, then confirms.** Kafka is told the batch is done only after the alerts are sent. After a crash, the batch is
   read again, not skipped.

The average and spread are kept as running totals (Welford's method), so the detector never needs a customer's full history.

## Why these tools

| Technology | What it does here | Why it fits |
|---|---|---|
| **Python** | All the logic | Short, readable rules that are easy to test |
| **Apache Kafka** | Carries purchases and alerts | Handles a constant stream, can replay after a crash, and shares work between detectors while keeping each customer's purchases in order |
| **Redis** | Remembers each customer | Fast enough to check on every purchase, and the notes survive a restart. Sorted sets suit a "last 10 seconds" window. |
| **Streamlit** | The dashboard | A live web page written in Python, with no separate frontend |
| **Plotly** | Charts and maps | Interactive maps with routes |
| **Docker Compose** | Runs Kafka and Redis | One command, with nothing to install by hand |
| **pytest** | The 115 tests | The rules don't depend on Kafka or Redis, so they're quick to test |

## Why Redis? A test that proves it

The detector has to remember each customer. If it kept those notes only inside the program, a restart would wipe them and it would miss fraud that straddles the restart.

`python -m scripts.restart_test` checks this. It plants three frauds, each split in two halves, and restarts the detector between the halves. (Stop your own detector first. The test refuses to run next to another one.)

| Fraud | Notes kept in the program | Notes kept in Redis |
|---|---|---|
| Impossible travel | missed | caught |
| Velocity | missed | caught |
| Amount spike | missed | caught |

With Redis, restarting loses nothing. To see the difference yourself, start the detector with the notes kept in the program instead: `STATE_BACKEND=memory .venv/bin/python -m fraud.detector`.

## What each file does

| File | What it does |
|---|---|
| [`docker-compose.yml`](docker-compose.yml) | Starts Kafka and Redis. |
| [`.env.example`](.env.example) | The optional settings (the two passwords). Copy it to `.env` to use them. |
| [`fraud/producer.py`](fraud/producer.py) | Makes the fake purchases and plants fraud. |
| [`fraud/detector.py`](fraud/detector.py) | Reads purchases, runs the rules, sends alerts. |
| [`fraud/rules.py`](fraud/rules.py) | The three fraud rules. This is the brain. |
| [`fraud/state.py`](fraud/state.py) | Remembers each customer, in Redis (or in memory). |
| [`fraud/collector.py`](fraud/collector.py) | Hands alerts to the dashboard. |
| [`fraud/auth.py`](fraud/auth.py) | The dashboard's password check. |
| [`fraud/retry.py`](fraud/retry.py) | Waits and tries again when Kafka or Redis is not ready yet. |
| [`fraud/common.py`](fraud/common.py) | Shared settings, the list of 10 cities, and the distance formula. |
| [`dashboard/app.py`](dashboard/app.py) | The web page. |
| [`scripts/restart_test.py`](scripts/restart_test.py) | The restart test above. |
| [`tests/`](tests/) | Automatic checks (115 of them). |
| [`docs/`](docs/) | The screenshots used in this README. |
| [`graphify-out/`](graphify-out/) | A map of the code, made by the graphify tool. `GRAPH_REPORT.md` is a short readable summary, `graph.html` is an interactive picture (download it and open it in a browser), and `graph.json` is the raw data. Refresh it with `graphify update .` |

## Run it yourself

You need **Docker Desktop** and **Python 3** (built and tested with Python 3.15). Run everything from this folder.

**1. Start Kafka and Redis**

```bash
docker compose up -d
```

**2. Install the Python packages**

```bash
python3 -m venv .venv && .venv/bin/pip install -r requirements.txt
```

**3. Create the Kafka mailboxes** (wait a few seconds after step 1 so Kafka is ready)

```bash
for t in transactions fraud_alerts transactions_dlq; do
  docker exec fraud-kafka /opt/kafka/bin/kafka-topics.sh --bootstrap-server localhost:9092 \
    --create --if-not-exists --topic $t --partitions 3 --replication-factor 1
done
```

**4. Start the three programs**, each in its own terminal. Start the detector before the producer. The first time, it only sees purchases sent after it starts.

```bash
.venv/bin/python -m fraud.detector            # terminal 1: finds the fraud
.venv/bin/streamlit run dashboard/app.py      # terminal 2: the dashboard
.venv/bin/python -m fraud.producer --rate 100 # terminal 3: makes fake purchases
```

**5. Open http://localhost:8501**

To stop, press Ctrl+C in each terminal, then run `docker compose down`.

**Handy to know**

- The producer has options: `--rate` (purchases per second), `--duration` (seconds, 0 means forever), `--travel-rate` and `--fraud-rate` (how much fraud to plant). A lower `--rate`, like 20, gives a calmer screen.
- The dashboard says **"Connected, no transactions"** when the producer is not running.
- Amount spikes take a while to show up, because each customer needs 5 purchases first. At 100 a second that is about a minute. At 20 a second it is several minutes.
- Every new producer run gives the customers new home cities. If you run it again within 6 hours, some customers will seem to jump between cities. Clear the old notes first: `docker exec fraud-redis sh -c 'redis-cli ${REDIS_PASSWORD:+-a "$REDIS_PASSWORD"} --no-auth-warning flushdb'`.

**Optional: turn on passwords**

Everything listens only on `localhost`, so a local demo needs no passwords, and by default there are none. If you want them anyway, or if you ever expose this to a network, copy `.env.example` to `.env` and fill in either or both. Then run `docker compose up -d` and restart the detector and the dashboard.

- `REDIS_PASSWORD` makes Redis require a password.
- `DASHBOARD_PASSWORD` puts a login box in front of the dashboard.

Make each one long and random (`openssl rand -hex 24` makes one). The `.env` file stays on your machine, and git ignores it. Kafka has no password option here. Putting this online would also need HTTPS, with Kafka and Redis kept private.

## Run the tests

```bash
.venv/bin/python -m pytest
```

The tests that need Redis are skipped if Redis is not running.

## Limits worth knowing

- It is a demo: one Kafka server with no password, no passwords on Redis or the dashboard unless you turn them on (and then one shared dashboard password, not user accounts), and all data is fake.
- To make a "later" swipe without waiting, the producer stamps the second swipe of an impossible trip 1 to 3 minutes into the future. Occasionally that gives an odd-looking alert.
- If the detector crashes at exactly the wrong moment (after saving a customer's notes but before sending the alert), that one alert can be lost.
- A swipe that arrives late (older than the customer's latest one) is not checked for impossible travel.
- The map shows the city only, not the exact spot.
- The dashboard only counts alerts that arrive while it is open.
- I have not load-tested it beyond about 100 purchases a second.

## More detail

<details>
<summary><b>What you see on the dashboard</b></summary>

- **Numbers at the top:** total purchases, purchases per second, alerts in the last minute, and a count for each alert type.
- **A strip under the title** that turns red when a new impossible-travel alert arrives.
- **A world map** with a dot for each alert and an arc for each impossible trip. It needs internet, because the map shapes load from the web.
- **A legend** that explains each alert type.
- **Three lists**, one per alert type. Click a row to open its details: why it was flagged, the numbers behind it, a small map, and other recent alerts for the same customer.
- The lists refresh every 10 seconds, and they stand still while you point at them or press **Pause**, so a row never moves just as you click it.

</details>

<details>
<summary><b>What keeps it from falling over</b></summary>

- **Bad messages are set aside, not fatal.** Anything the detector cannot use (broken JSON, a missing field, an unknown city, a blank message) goes to a "dead letter" mailbox, `transactions_dlq`, and the detector carries on.
- **It waits for its tools.** If you start it before Kafka or Redis is ready, it retries with growing pauses (1 second, 2, 4 and so on) instead of crashing.
- **It shuts down cleanly,** so a restart is quick.
- **Customer notes expire** after 6 hours without activity, so Redis does not fill up.
- **The dashboard ignores broken alerts** and escapes any text it shows.
- **Everything is private to your computer.** Kafka, Redis and the dashboard only listen on `localhost`.
- **Passwords are optional and off by default.** Turn on a Redis password and a dashboard login in `.env` (see above). The Redis password is kept out of the process list, and a wrong password fails at once instead of retrying. With a dashboard password set, the page shows nothing but a login box until the right password is typed, and each wrong try waits longer than the last. Kafka has no password.

</details>

<details>
<summary><b>Under the hood (for the curious)</b></summary>

- **Customers stay in order.** Purchases are keyed by customer, so one customer's purchases always reach the same detector in order. You can run several detectors at once and Kafka splits the work between them.
- **Redis layout.** Per customer: a hash with the last city and time, the running average spend and the cooldowns, plus a sorted set of recent purchase times that acts as the 10-second window. Old entries are trimmed on every purchase.
- **Nothing is lost on a crash.** The detector confirms its position in Kafka only after its alerts are sent, so a crash replays messages instead of dropping them. A replayed purchase is not double-counted in the velocity window.
- **Distance** uses the Haversine formula, checked in `tests/test_geo.py`.
- **The dashboard** reads Kafka on one background thread and passes alerts to the page through a queue. The page redraws once a second. A tiny script freezes the lists while you point at them.
- **Both ways of keeping notes are tested to behave the same** (`tests/test_state.py`), including when purchases arrive out of order.

</details>

<details>
<summary><b>What it would take to run this for real</b></summary>

This is a demo. To use it in a real company it would need:

- **Trustworthy data and rules:** a versioned message format, real coordinates and card tokens, rules kept in config (not code) and tested on past data before going live, and a fix for the lost-alert case above.
- **Durable alerts and cases:** alerts saved in a database, with status, owner, notes and an audit trail, so they survive restarts.
- **Reliability and scale:** several Kafka servers and a Redis with failover, the Python programs in containers (for example on Kubernetes), and a load test far beyond 100 purchases a second.
- **Security and privacy:** real user accounts and roles (today there is at most one shared dashboard password, and it is off by default), a Kafka password, encryption for Kafka and Redis, secrets kept in a vault instead of a `.env` file, card-data (PCI-DSS) and privacy (GDPR) rules, and a security review.
- **Monitoring:** metrics and alarms for delay, backlog, errors, and rules that suddenly stop firing, plus written recovery steps.
- **Engineering habits:** automatic checks on every change (CI), and separate dev, staging and production setups.
- **A real web app:** Streamlit suits an internal tool. Many users would need a backend API and a proper front end.

If I did it, the order would be: automatic checks with Kafka and Redis, then a database for alerts, then logins and passwords, then Dockerfiles and settings from environment variables, then metrics.

Rough size (a guess): weeks for a solid internal tool, months for a small fintech, a year or more for bank-grade.

</details>

## License

**All rights reserved.** You're welcome to read the code, but you may not copy, reuse, modify or deploy it without written
permission. See [LICENSE](LICENSE).

---

<sub>Built by [Ben Gary Leo](https://github.com/Benjamin-G-Leo) · [More projects](https://personal-website-ben-c6ea.vercel.app)</sub>
