---
title: "Hobbies"
layout: gridlay
sitemap: false
permalink: /hobbies/
---

## Hobbies

### Riichi Mahjong

{% assign mahjong_poster = site.static_files | where: "path", "/images/「All simple」.png" | first %}
{% if mahjong_poster %}
<figure class="mahjong-poster">
  <img src="{{ '/images/「All simple」.png' | relative_url }}" alt="All simple: a manga-style illustration with a suuankou mahjong hand" width="1672" height="941">
</figure>
{% endif %}

Riichi mahjong is a four-player tile game involving strategy, probability, and imperfect information. I play both online and in New York City.

### Tournament Achievements

- **2026 — [Intercollegiate Riichi Mahjong Open](https://www.twitch.tv/videos/2910733908):** 1st Place
- **2026 — [Ryuousen USA Qualifiers](https://www.saikouisen-usa.com/ryuousen-usa-qualifiers):** Reached Round 3
- **2025 — [Intercollegiate Riichi Mahjong Open](https://www.youtube.com/watch?v=QNxIwyyidiM):** 2nd Place, earning a seeded entry in the 2026 Ryuousen USA Qualifiers.

### Riichi Mahjong Tools

I am also building a small website for mahjong analysis and tools. Check it out here:

[Riichi Mahjong Tools](https://riichi-mahjong.github.io/riichi-mahjong-tools/)
