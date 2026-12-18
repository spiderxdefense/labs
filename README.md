# labs

Public vulnerable web application labs for authorized training in isolated environments.

## Module 01 — Vulnerable vs hardened (`/v` vs `/h`)

Module 01 provides vulnerable (`/v`) and hardened (`/h`) builds that demonstrate common web application weaknesses and their fixes:

- **Lab A** — Price and quantity tampering.
- **Lab B** — 403-vs-404 information leak.
- **Lab C** — Role escalation via hidden field.
- **Lab D** — Cookie flags.

## Quick start

```bash
cd module-01
./start.sh
python3 run_tests.py
./stop.sh
```

## Warning

> **This lab is intentionally vulnerable. Run it only in an isolated lab environment and never expose it to the internet.**

For authorized training and isolated lab environments only. No live third-party system was targeted. Do not expose intentionally vulnerable applications to the internet.

## Links

- Website: [spiderxdefense.com](https://spiderxdefense.com)
- Contact: [contact@spiderxdefense.com](mailto:contact@spiderxdefense.com)

---

© 2026 SpiderX Defense · Gautam Buddha Nagar, Greater Noida · spiderxdefense.com · Proof, Not Promises.
