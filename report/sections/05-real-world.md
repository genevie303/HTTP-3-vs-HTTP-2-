# 5. Real-world results on campus

**Writer:** C · **Due:** Dec 18 · **Target:** about 150 words

## What to cover

- The 4 locations, dates and times (from `data/ping_baselines.md`)
- The 5 sites tested (from `data/real_sites.md`)
- Bar chart: median load time per location, HTTP/2 vs HTTP/3
- Do these results match the lab? Compare each location's measured RTT and loss with the closest lab condition

## Draft
Five real-world websites were selected for the campus measurements: Xiaohongshu, Zhihu, Alibaba, Tencent, and iQIYI. Each website was verified using Chrome DevTools, where the Network panel's Protocol column showed `h3`, confirming HTTP/3 support during the checks on November 28, 2026. These websites were then used to compare HTTP/2 and HTTP/3 loading performance across different network conditions.
