| Target | At once | Requests | Succeeded | Typical wait | Slowest 5% | Per second | Errors |
|---|---|---|---|---|---|---|---|
| Website (GitHub Pages) | 50 | 300 | 100% | 0.22s | 0.68s | 152 | — |
| Website (GitHub Pages) | 200 | 1000 | 100% | 0.59s | 3.15s | 165 | — |
| Website (GitHub Pages) | 500 | 2000 | 100% | 0.60s | 8.91s | 167 | — |
| Reports copy (snapshot) | 50 | 300 | 100% | 0.01s | 0.21s | 956 | — |
| Reports copy (snapshot) | 200 | 800 | 100% | 0.06s | 0.18s | 2291 | — |
| Live backend: read reports | 10 | 60 | 100% | 1.50s | 2.86s | 5 | — |
| Live backend: read reports | 25 | 150 | 100% | 1.58s | 2.18s | 14 | — |
| Live backend: read reports | 50 | 250 | 100% | 1.58s | 2.33s | 25 | — |
| Live backend: read reports | 100 | 400 | 12% | 1.87s | 2.03s | 73 | {'200': 353} |