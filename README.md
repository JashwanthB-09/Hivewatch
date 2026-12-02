# HiveWatch

HiveWatch is an IoT honeypot prototype for capturing connection and login-attempt events from simulated FTP and Telnet services, then reviewing those events in a dashboard.

## How it fits together

1. The [Python honeypot listeners](./Hive-backend/honeypot.py) receive connection and login attempts for the simulated services.
2. The listener code prepares events with timestamps, source addresses, protocol details and a severity label for a local event API.
3. The [React dashboard source](./Hive-frontend/main.html) is designed to read the event records and show their time, source IP and event type.

## Repository guide

| Folder | Contents |
| --- | --- |
| [Hive-backend/](./Hive-backend/) | Honeypot listeners and event publishing code |
| [Hive-frontend/](./Hive-frontend/) | React dashboard prototype |

## Demo status

This repository contains the listener and dashboard prototypes. A reproducible end-to-end demo needs the local event API, a frontend build setup and synthetic event data. The demo should show one example event from capture through dashboard review.
