| Target | At once | Requests | Succeeded | Typical wait | Slowest 5% | Per second | Errors |
|---|---|---|---|---|---|---|---|
| Website (GitHub Pages) | 50 | 300 | 100% | 0.19s | 0.43s | 190 | — |
| Website (GitHub Pages) | 200 | 1000 | 100% | 0.47s | 2.18s | 211 | — |
| Website (GitHub Pages) | 500 | 2000 | 100% | 0.47s | 7.31s | 215 | — |
| Reports copy (snapshot) | 50 | 300 | 100% | 0.01s | 0.09s | 2146 | — |
| Reports copy (snapshot) | 200 | 800 | 100% | 0.05s | 0.14s | 3258 | — |
| Live backend: read reports | 10 | 60 | 100% | 1.37s | 2.57s | 6 | — |
| Live backend: read reports | 25 | 150 | 100% | 1.41s | 2.11s | 15 | — |
| Live backend: read reports | 50 | 250 | 100% | 1.45s | 2.23s | 29 | — |
| Live backend: read reports | 100 | 400 | 47% | 1.77s | 2.88s | 68 | {'200': 213} |