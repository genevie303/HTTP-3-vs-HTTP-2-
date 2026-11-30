# 5. Real-world results on campus

**Writer:** C · **Due:** Dec 18 · **Target:** about 150 words

## What to cover

- The 4 locations, dates and times (from `data/ping_baselines.md`)
- The 5 sites tested (from `data/real_sites.md`)
- Bar chart: median load time per location, HTTP/2 vs HTTP/3
- Do these results match the lab? Compare each location's measured RTT and loss with the closest lab condition

## Draft
# 5. Real-world Results on Campus

Five public websites were selected for the campus measurements: Xiaohongshu, Zhihu, Alibaba, Tencent, and iQIYI. Their HTTP/3 support was verified using Chrome DevTools, where the Network panel showed the `h3` protocol on November 28, 2026.

Measurements were conducted at four campus locations: the library, canteen, dormitory, and East 1 Teaching Building. Both Wi-Fi and mobile 4G hotspot connections were tested at each location, giving eight network conditions in total. The corresponding measurement dates and times are recorded in `data/ping_baselines.md`.

The table below presents the median page load time for successful HTTP/2 and HTTP/3 loads.

| Campus condition | HTTP/2 median (ms) | HTTP/3 median (ms) |
|---|---:|---:|
| Library Wi-Fi | 2469.15 | 2414.65 |
| Library 4G | 2413.90 | 2835.80 |
| Canteen Wi-Fi | 2936.80 | 2935.45 |
| Canteen 4G | 10944.95 | 8558.35 |
| Dorm Wi-Fi | 2510.60 | 2545.60 |
| Dorm 4G | 10056.55 | 7651.50 |
| East 1 Wi-Fi | 2428.55 | 2670.25 |
| East 1 4G | 2192.90 | 2217.50 |

HTTP/3 had a lower median load time in four of the eight conditions. Its advantage was most noticeable on the canteen and dormitory 4G connections. However, HTTP/2 was faster in the library 4G, dormitory Wi-Fi, East 1 Wi-Fi, and East 1 4G measurements. Canteen Wi-Fi produced almost identical median times.

Across the 400 attempts per protocol, HTTP/2 completed 399 loads successfully (99.75%), while HTTP/3 completed 349 (87.25%). The campus ping measurements recorded 0% packet loss across all 800 packets. Average ping RTTs across the tested websites and locations ranged from approximately 7 ms to 88 ms, although some individual measurements had much higher spikes, reaching 529 ms.

Compared with the controlled experiments in Section 4, where HTTP/3 was faster in 21 of 24 page-condition combinations, the campus results show a less consistent advantage. The controlled tests included RTTs of 20, 100, and 300 ms and packet-loss levels of 0%, 1%, 3%, and 5%. Most campus average RTT measurements were below 100 ms, and the ping tests did not record packet loss. However, the campus tests involved real public websites rather than the controlled test pages, so their absolute load times are not directly comparable.

**Figure 5.** Median page load time of HTTP/2 and HTTP/3 across the eight campus network conditions.

<img width="2400" height="1200" alt="median_comparison" src="https://github.com/user-attachments/assets/75295483-f928-4d3a-b561-e931c1e5d374" />


**Figure 6.** Successful page load rate of HTTP/2 and HTTP/3 across the eight campus network conditions.

<img width="2400" height="1200" alt="success_rate_comparison" src="https://github.com/user-attachments/assets/58bf958d-0b6e-4ccf-b498-c85449160cbc" />

