# 3D 周易球 · I Ching Sphere

**The Book of Changes — often called "the Chinese Bible" — finally has a shape.**

An interactive 3D visualization of all 64 I Ching hexagrams, arranged on a sphere by their six-bit binary codes. Free, offline, no account, no data collection.

> 把《周易》从文字抬回几何：64 卦按六位二进制编码落位成一个可旋转的球体，乾（111111）在北极，坤（000000）在南极，天地定位就在眼前。

[![Get it on Google Play](https://img.shields.io/badge/Google%20Play-I%20Ching%20Sphere-3DDC84?style=for-the-badge&logo=googleplay&logoColor=white)](https://play.google.com/store/apps/details?id=com.ichingsphere.app)

## Demo

https://github.com/jzh119/i-ching-sphere-showcase/raw/main/videos/01-intro.mp4

---

## The idea

Leibniz noticed in 1703 that the 64 hexagrams of the ancient Fuxi diagram are exactly the numbers **0 to 63 in binary**. His paper was titled *"Explanation of Binary Arithmetic… and the light it throws on the ancient Chinese figures of Fuxi."* Six lines, two states, 2⁶ = 64.

This app builds that structure as a sphere:

- **Qian (111111)** — North Pole
- **Kun (000000)** — South Pole
- The other 62 hexagrams fall into place by their own binary codes, layer by layer
- Each latitude holds C(6,k) hexagrams — 1, 6, 15, 20, 15, 6, 1 — the binomial coefficients

The geometry *is* the mathematics. Rotate the sphere and the patterns reveal themselves:

- **Complementary (错卦)** — bitwise NOT; always sits on the mirror latitude
- **Inverted (综卦)** — bit reversal; always stays on the same latitude
- **Transposed (交卦)** — upper and lower trigrams swapped
- **Interlocking (互卦)** — lines 2–4 and 3–5 form two new trigrams
- **Eight Palaces (京房八宫)** — eight pure hexagrams radiate to their 7 palace members

Plus **Plum Blossom divination** (干支年 + 农历月日 + 12 时辰) and **random casting with a real-time parameter** — a nod to Chinese time-space divination.

## Screenshots

![Full sphere with all 64 hexagrams and relation controls](screenshots/01-sphere.png)

![Sphere in dark mode, close view](screenshots/02-sphere-dark.png)

![Single hexagram detail with complementary / transposed / interlocking / inverted relations](screenshots/03-relations.png)

![Random casting with real-time parameter](screenshots/04-random-casting.png)

![All five relation layers displayed](screenshots/05-all-relations.png)

### More demos

https://github.com/jzh119/i-ching-sphere-showcase/raw/main/videos/02-detail.mp4

https://github.com/jzh119/i-ching-sphere-showcase/raw/main/videos/03-relations.mp4

## Install

[Google Play — I Ching Sphere](https://play.google.com/store/apps/details?id=com.ichingsphere.app)

Free. Works offline. No sign-up, no tracking.

---

*This repository is a project showcase only. Source code is not published.*
