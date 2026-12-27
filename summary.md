| Target | At once | Requests | Succeeded | Typical wait | Slowest 5% | Per second | Errors |
|---|---|---|---|---|---|---|---|
| Website (GitHub Pages) | 50 | 300 | 100% | 0.20s | 0.41s | 201 | — |
| Website (GitHub Pages) | 200 | 1000 | 100% | 0.42s | 1.56s | 233 | — |
| Website (GitHub Pages) | 500 | 2000 | 100% | 1.38s | 3.98s | 232 | — |
| Reports copy (snapshot) | 50 | 300 | 100% | 0.01s | 0.12s | 1927 | — |
| Reports copy (snapshot) | 200 | 800 | 100% | 0.03s | 0.10s | 4384 | — |
| Live backend: read reports | 10 | 60 | 100% | 1.61s | 2.66s | 5 | — |
| Live backend: read reports | 25 | 150 | 100% | 1.56s | 2.08s | 14 | — |
| Live backend: read reports | 50 | 250 | 98% | 1.65s | 2.30s | 4 | {'200': 3, 'TimeoutError': 1} |
| Live backend: read reports | 100 | 400 | 32% | 1.96s | 2.55s | 87 | {'200': 270} |