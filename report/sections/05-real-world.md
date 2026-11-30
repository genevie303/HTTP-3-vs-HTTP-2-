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

Measurements were conducted at four campus locations: the library, canteen, dormitory, and East 1 Teaching Building. Both Wi-Fi and mobile 4G hotspot connections were tested at each location, giving eight network conditions in total. The corresponding measurement dates and times are listed in the ping baseline records: **[TO BE FILLED: insert dates and times from data/ping_baselines.md]**.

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

Across the 400 attempts per protocol, HTTP/2 completed 399 loads successfully (99.75%), while HTTP/3 completed 349 (87.25%). All 800 ping packets recorded in the campus baseline measurements had 0% packet loss. These results show that HTTP/3's performance advantage was not consistent across real campus network conditions.

**Figure 1.** Median page load time of HTTP/2 and HTTP/3 across the eight campus network conditions.

<img width="2400" height="1200" alt="median_comparison" src="https://github.com/user-attachments/assets/661e4103-6202-4fc4-a2e2-40aa1da80dd4" />


**Figure 2.** Successful page load rate of HTTP/2 and HTTP/3 across the eight campus network conditions.

<img width="2400" height="1200" alt="success_rate_comparison" src="https://github.com/user-attachments/assets/a6ea7f69-1ac4-4e3f-bd44-6f64c403531f" />


The campus results should also be compared with the closest controlled laboratory conditions in Section 4. **[TO BE FILLED: compare the relevant RTT and packet-loss conditions with the corresponding laboratory results.]**
