## Hi, I'm Ayaan

I'm a CS student at UIUC. I build backend systems, developer tools, and AI products that are useful in practice, and I like being able to prove they work.

### Crashpad

**[Crashpad](https://github.com/recalculator/crashpad)** checks whether a backend change breaks behavior that already worked. It runs the base commit and the changed commit side by side, against throwaway PostgreSQL databases and real app processes, and reports each regression with evidence such as SQL errors, HTTP responses, and logs.

- **Five check areas:** database compatibility, API contracts, configuration and startup, permissions, and multi-step workflows. Setup is auto-discovered for Node/TypeScript + Postgres. Permission and workflow expectations come from scenarios you write, because Crashpad never guesses what should be private.
- **GitHub integration:** a GitHub App that runs checks on the repo's own GitHub Actions and reports them as PR check runs.
- **Optional Claude repairs:** a failing check can hand off to your own Claude subscription. Crashpad then re-runs every check against the original expectations and opens a draft fix PR only if the repair passes.

TypeScript · private beta

### Other projects

- **[ADS-B Flight Pipeline](https://github.com/recalculator/adsb-flight-pipeline)**: streams live aircraft positions from the OpenSky API into PostgreSQL, with analytics views and a real-time map. It also includes an RTL-SDR Mode S decoder (PPM demodulation, CRC-24, CPR position decoding), tested on synthetic signals and published reference frames. *Python, PostgreSQL, FastAPI*
- **[AstraExchange](https://github.com/recalculator/AstraExchange)**: a C++17 limit order book with price-time priority, IOC/FOK orders, and fixed-point prices. It matches about 3M orders/sec single-threaded on a synthetic 1M-order benchmark. *C++, CMake*
- **[JavaDB](https://github.com/recalculator/JavaDB)**: a SQL engine built from scratch, with a recursive-descent parser, 4 KB page storage, and B+ tree indexes. A rule-based planner picks index lookups, range scans, or full scans, and `EXPLAIN` shows the choice. *Java 21*

### Tools

TypeScript/Node.js, Python, C++, Java, SQL · PostgreSQL, GitHub Actions, FastAPI

**Find me:** [Website](https://ayaanchawla.me/) · [Email](mailto:ayaan.chawla@gmail.com)
