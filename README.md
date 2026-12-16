# Ismail Tarim

Software engineer focused on distributed systems, Linux, backend infrastructure, and production reliability.

I build and operate systems with Go, Python, PostgreSQL, RabbitMQ, and Kubernetes. I am currently studying Computer Engineering at Izmir Katip Celebi University and working across production AI, open-source systems, and distributed systems research.

[Website](https://ismailtarim.dev/?utm_source=github) | [LinkedIn](https://linkedin.com/in/ismailtarim) | [Email](mailto:me@ismailtarim.dev) | [ORCID](https://orcid.org/0009-0009-0503-8917)

## What I work on

* **HünerEcza (formerly HünerAI):** As Co-Founder and Founding Engineer, I design and operate backend and infrastructure for a production AI platform in the pharmacy domain. My work includes event-driven processing, cross-service consistency, observability, provider resilience, and production operations.
* **Linux kernel:** I contribute fixes and stable backport analysis, primarily around MediaTek Bluetooth and Wi-Fi drivers.
* **Evo-Sched:** From March to October 2026 I researched Kubernetes scheduling through live workload replays and noise-aware multi-objective evaluation.
* **GDG on Campus IKCU:** I lead a 37-person chapter team. We have hosted 12 events, and I run a five-week engineering program and its MLOps training platform.

## Open source

I authored three fixes for the MediaTek Bluetooth driver. Two correct subsystem-reset paths that could report a failed reset as successful; the third fixes error handling in `btmtk_usb_isointf_init()`. All three are in mainline Linux and were backported to stable.

* [`59c3ee19ca88`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=59c3ee19ca88)
* [`21b50c24843b`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=21b50c24843b)
* [`3b70dd827b27`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=3b70dd827b27)

I also identified and nominated an existing mt76 Wi-Fi NULL-dereference fix for stable backporting. It shipped in Linux 7.1.4 and was later tracked as CVE-2026-64325.

Merged fixes in other projects:

* **Prometheus client_golang:** `ExponentialBucketsRange` now ends exactly at the requested maximum ([#2215](https://github.com/prometheus/client_golang/pull/2215)).
* **Prometheus Alertmanager:** the global `slack_app_token` is no longer applied to receivers that use `api_url_file` ([#5748](https://github.com/prometheus/alertmanager/pull/5748)).
* **google/starlark-go:** the time module rejects `float / duration` and `duration - time` ([#678](https://github.com/google/starlark-go/pull/678)), and `str.istitle` accepts non-ASCII uppercase letters ([#686](https://github.com/google/starlark-go/pull/686)).
* **Fastify busboy:** emits `fieldsLimit` when the limit is hit inside a single chunk of a URL-encoded body ([#242](https://github.com/fastify/busboy/pull/242)).

## Selected work

### Evo-Sched

A parameterized Kubernetes scheduler and noise-aware multi-objective evaluation pipeline implemented in Go, evaluated through 1,350 live workload replays covering 32,400 pods on a four-worker cluster. Repeated and held-out validation showed that finalists picked from noisy live measurements rarely kept their gains, and noise-aware resampling reduced but did not remove false discoveries.

### Can You Detect the Difference?

First-author research comparing diffusion- and autoregressive-model text. The preprint is on [arXiv](https://arxiv.org/abs/2507.10475); an extended version, evaluated on 3,000 samples and reaching 0.993 AUC for human-versus-AI detection, was presented at ICETAI 2026.

### STOX

A gRPC-based microservice platform integrating Gemini and Google Cloud PostgreSQL. The project placed 2nd nationwide at the BTK Academy x Google x Turkish Entrepreneurship Foundation Hackathon 2025.

## Recent writing

* [A tiring year of 429s: running Gemini on Vertex AI in production](https://ismailtarim.dev/writing/a-year-of-gemini-on-vertex-ai-in-production?utm_source=github)
* [Ephemeral CI runners on one box: GARM, LXD and the traps nobody documents](https://ismailtarim.dev/writing/ephemeral-ci-runners-on-one-box-garm-lxd?utm_source=github)
* [Three kernel fixes for a Bluetooth chip they can't save](https://ismailtarim.dev/writing/three-kernel-fixes-for-a-chip-they-cant-save?utm_source=github)

More notes and essays on [ismailtarim.dev](https://ismailtarim.dev/?utm_source=github).

## Engineering focus

* **Languages:** Go, Python, TypeScript, JavaScript, C/C++, SQL
* **Backend and data:** PostgreSQL, MongoDB, RabbitMQ, REST, gRPC, Express, FastAPI
* **Systems and cloud:** Linux, Docker, Kubernetes, GitHub Actions, Google Cloud, AWS, Azure, Cloudflare
* **Reliability:** Prometheus, Grafana, Alertmanager, profiling, load testing
* **Applied AI:** Gemini and Vertex AI, OpenAI API, llama.cpp, Hugging Face, RAG, LLM evaluation, production AI workflows

## Collaboration

I am interested in collaborating on distributed systems, Linux, infrastructure, observability, Kubernetes scheduling, and production AI.
