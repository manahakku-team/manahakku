| Target | At once | Requests | Succeeded | Typical wait | Slowest 5% | Per second | Errors |
|---|---|---|---|---|---|---|---|
| Website (GitHub Pages) | 50 | 300 | 100% | 0.24s | 0.42s | 170 | — |
| Website (GitHub Pages) | 200 | 1000 | 100% | 0.54s | 3.41s | 180 | — |
| Website (GitHub Pages) | 500 | 2000 | 100% | 0.55s | 7.33s | 183 | — |
| Reports copy (snapshot) | 50 | 300 | 100% | 0.01s | 0.15s | 1285 | — |
| Reports copy (snapshot) | 200 | 800 | 100% | 0.07s | 0.18s | 2176 | — |
| Live backend: read reports | 10 | 60 | 100% | 1.44s | 2.86s | 5 | — |
| Live backend: read reports | 25 | 150 | 100% | 1.51s | 2.29s | 4 | — |
| Live backend: read reports | 50 | 250 | 100% | 1.58s | 2.52s | 25 | — |
| Live backend: read reports | 100 | 400 | 21% | 1.83s | 2.90s | 57 | {'200': 317} |