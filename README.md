<p align="center">
  <img src="assets/banner.svg" alt="Mohamed A. Ali — software engineering, backend systems and web applications" width="100%">
</p>

<p align="center">
  <strong>I build software that handles retries, outages and concurrent requests.</strong>
</p>

<p align="center">
  <a href="https://mohamedajab.com">Portfolio</a> ·
  <a href="https://www.linkedin.com/in/mohamed-aj/">LinkedIn</a> ·
  <a href="https://github.com/pulls?q=is%3Apr+is%3Apublic+author%3AMohamedajab+is%3Amerged+-user%3AMohamedajab">70 merged upstream PRs</a>
</p>

Open to graduate, junior and internship roles in software engineering.

## Frostshot

Turn source code and color terminal output into shareable SVG, PNG, and lossless WebP images entirely offline. Use the Rust CLI to capture a Git diff or test run, or use the library to render images from your own Rust code.

```sh
git -c color.ui=always diff | frostshot --language ansi -o diff.svg
```

[See example images](https://github.com/Mohamedajab/frostshot/tree/main/examples) · [Download Frostshot](https://github.com/Mohamedajab/frostshot/releases/tag/v0.1.0)

## pretty-ms-rs

Turn raw milliseconds into readable durations for logs, timers, and build output. The Rust library accepts `std::time::Duration` and exact decimal input, and the CLI can show clock notation or break time down to nanoseconds.

```sh
pretty-ms --colon 95500        # 1:35.5
pretty-ms --sub-ms 100.400080  # 100ms 400µs 80ns
```

[See the library and CLI](https://github.com/Mohamedajab/pretty-ms-rs#readme) · [Download pretty-ms-rs](https://github.com/Mohamedajab/pretty-ms-rs/releases/tag/v0.1.0)

## Systems you can try

| Project | What to look for | Try it |
| :--- | :--- | :--- |
| **[ClearLedger](https://github.com/Mohamedajab/clearledger)** · Java, Spring Boot, React, PostgreSQL, Kafka | A retried transfer returns the original payment. Balances, journal entries and the outbox event commit together. [CI passed 33 backend tests and four authenticated browser scenarios.](https://github.com/Mohamedajab/clearledger/blob/main/docs/verification.md) | [Browser demo with sample data](https://clearledger-demo.backstop.workers.dev) |
| **[RelayForge](https://github.com/Mohamedajab/relayforge)** · Python, FastAPI, PostgreSQL | Signed webhook delivery with leased workers, backoff and dead-letter replay. The demo runs the Python worker through two receiver failures and successful recovery. [Recovery walkthrough](https://github.com/Mohamedajab/relayforge/blob/main/docs/evaluation-guide.md) | [Run the recovery demo](https://relayforge-demo.vercel.app) |
| **[Backstop](https://github.com/Mohamedajab/backstop)** · TypeScript, Cloudflare Workers, Durable Objects | One origin fetch served 50 concurrent cold requests per run. Cached responses kept 150/150 requests available across three simulated outage batches. [Local benchmark and raw results](https://github.com/Mohamedajab/backstop/blob/main/docs/benchmarks/README.md) | [Try the outage demo](https://backstop.backstop.workers.dev) |
| **[Pressroom](https://github.com/Mohamedajab/pressroom)** · Python, Django, PostgreSQL | Editors can review revisions privately while readers see the approved version. [Concurrency tests](https://github.com/Mohamedajab/pressroom/blob/main/tests/test_concurrency.py) | [Try the publishing workspace](https://pressroom-demo-mohamedajab.vercel.app/demo/) |

## Open source · 70 merged PRs

GitHub listed 70 merged public pull requests outside my own repositories on 7 December 2026. Here are a few across bug fixes, regression tests and accessibility.

| Project | What shipped |
| :--- | :--- |
| **Black** | Fixed wrapping of long quoted return annotations and added regression cases. [#5427](https://github.com/psf/black/pull/5427) |
| **urllib3** | Fixed gzip cleanup so it preserves the decoder’s earlier handling of trailing data. [#5271](https://github.com/urllib3/urllib3/pull/5271) |
| **Sotto** | Made search-result updates accessible to screen readers and added progress feedback when requesting a verification link. [#509](https://github.com/getsotto/sotto/pull/509) · [#869](https://github.com/getsotto/sotto/pull/869) |
| **pathspec** | Added regression coverage so match results preserve the original path objects. [#187](https://github.com/cpburnz/python-pathspec/pull/187) |
| **python-json-pointer** | Added regression coverage for object keys containing literal percent escapes. [#131](https://github.com/stefankoegl/python-json-pointer/pull/131) |
| **NASA / OpenMDAO Aviary** | Added regression coverage for alphabetical ordering of dynamic-variable metadata. [#1320](https://github.com/OpenMDAO/Aviary/pull/1320) |

## Recent tools and research

- **[RunLedger](https://github.com/Mohamedajab/runledger)** · Hash-linked JSONL experiment logs with a verification command and a documented threat model.
- **[Service SLO Lab](https://github.com/Mohamedajab/service-slo-lab)** · Calculate availability, p95 latency and error-budget consumption from request logs.
- **[ReliableETL](https://github.com/Mohamedajab/reliable-etl)** · Replay-safe CSV imports with rejected-row quarantine and durable run auditing.
- **[SplitCheck](https://github.com/Mohamedajab/splitcheck)** · Detect exact text and group overlap across ML dataset splits.
- **[MSc LLM safety benchmark](https://github.com/Mohamedajab/msc-llm-psychosis-benchmark)** · Synthetic multi-turn evaluation with reproducible experiments, annotation workflows and offline checks.
