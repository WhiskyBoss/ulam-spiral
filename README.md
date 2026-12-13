# 質數螺旋 (ulam-spiral)

Single-file, dependency-free zh-Hant Ulam prime spiral explorer.

- Canvas spiral for side lengths 51–401 (up to 160,801), primes found exactly by sieve of Eratosthenes.
- Diagonal detection: scans all 45° diagonals (x−y=c and x+y=c, length ≥ 15), ranks by prime density, highlights the densest.
- Prime-gap histogram with max/mean gap stats.
- Goldbach comet: exact partition counts g(2n) (p≤q) up to 4000.

Open `index.html` directly in a browser. No build step, no external dependencies.
Disclaimer: educational use only; diagonal density is exploratory, Goldbach's conjecture remains unproven.
