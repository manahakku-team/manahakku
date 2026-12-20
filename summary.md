| Target | At once | Requests | Succeeded | Typical wait | Slowest 5% | Per second | Errors |
|---|---|---|---|---|---|---|---|
| Website (GitHub Pages) | 50 | 300 | 100% | 0.16s | 0.77s | 177 | — |
| Website (GitHub Pages) | 200 | 1000 | 100% | 0.47s | 1.73s | 208 | — |
| Website (GitHub Pages) | 500 | 2000 | 100% | 0.47s | 7.71s | 213 | — |
| Reports copy (snapshot) | 50 | 300 | 100% | 0.01s | 0.16s | 1297 | — |
| Reports copy (snapshot) | 200 | 800 | 100% | 0.04s | 0.14s | 3215 | — |
| Live backend: read reports | 10 | 60 | 100% | 1.51s | 2.46s | 6 | — |
| Live backend: read reports | 25 | 150 | 100% | 1.50s | 2.22s | 14 | — |
| Live backend: read reports | 50 | 250 | 100% | 1.53s | 2.48s | 27 | — |
| Live backend: read reports | 100 | 400 | 10% | 1.66s | 2.30s | 75 | {'200': 362} |