# Real-World Network Ping Results

This document records the ping RTT measurements collected from five websites across eight network conditions at Zhejiang University.

- Websites tested: Xiaohongshu, Zhihu, Alibaba, Tencent, iQIYI
- Packets per website: 20
- VPN: OFF
- Packet loss: 0% across all tested websites and locations

## Location: Library Daytime Wi-Fi

- Network: Library Wi-Fi
- Connection: Laptop connected to School Wi-Fi
- VPN: OFF
- Packets per website: 20

| Website | Average RTT | Minimum RTT | Maximum RTT | Packet Loss |
|---|---:|---:|---:|---:|
| www.xiaohongshu.com | 11 ms | 9 ms | 19 ms | 0% |
| www.zhihu.com | 14 ms | 9 ms | 33 ms | 0% |
| www.alibaba.com | 43 ms | 34 ms | 126 ms | 0% |
| www.tencent.com | 7 ms | 5 ms | 15 ms | 0% |
| www.iqiyi.com | 20 ms | 19 ms | 27 ms | 0% |

## Location: Library 4G Hotspot

- Network: 4G (LTE)
- Connection: Phone 4G mobile hotspot
- VPN: OFF
- Packets per website: 20

| Website | Average RTT | Minimum RTT | Maximum RTT | Packet Loss |
|---|---:|---:|---:|---:|
| www.xiaohongshu.com | 35 ms | 32 ms | 45 ms | 0% |
| www.zhihu.com | 76 ms | 72 ms | 87 ms | 0% |
| www.alibaba.com | 59 ms | 57 ms | 63 ms | 0% |
| www.tencent.com | 46 ms | 41 ms | 54 ms | 0% |
| www.iqiyi.com | 54 ms | 49 ms | 76 ms | 0% |

## Location: Canteen Wi-Fi

- Network: Canteen Wi-Fi
- Connection: Laptop connected to School Wi-Fi
- VPN: OFF
- Packets per website: 20

| Website | Average RTT | Minimum RTT | Maximum RTT | Packet Loss |
|---|---:|---:|---:|---:|
| www.xiaohongshu.com | 67 ms | 22 ms | 262 ms | 0% |
| www.zhihu.com | 70 ms | 16 ms | 529 ms | 0% |
| www.alibaba.com | 46 ms | 42 ms | 59 ms | 0% |
| www.tencent.com | 15 ms | 8 ms | 42 ms | 0% |
| www.iqiyi.com | 38 ms | 20 ms | 174 ms | 0% |

## Location: Canteen 4G Hotspot

- Network: 4G (LTE)
- Connection: Phone 4G mobile hotspot
- VPN: OFF
- Packets per website: 20

| Website | Average RTT | Minimum RTT | Maximum RTT | Packet Loss |
|---|---:|---:|---:|---:|
| www.xiaohongshu.com | 42 ms | 31 ms | 68 ms | 0% |
| www.zhihu.com | 88 ms | 72 ms | 106 ms | 0% |
| www.alibaba.com | 69 ms | 57 ms | 104 ms | 0% |
| www.tencent.com | 52 ms | 38 ms | 91 ms | 0% |
| www.iqiyi.com | 56 ms | 43 ms | 86 ms | 0% |

## Location: Dorm Night Wi-Fi

- Network: Dorm Wi-Fi
- Connection: Laptop connected to Dorm Wi-Fi
- VPN: OFF
- Packets per website: 20

| Website | Average RTT | Minimum RTT | Maximum RTT | Packet Loss |
|---|---:|---:|---:|---:|
| www.xiaohongshu.com | 10 ms | 8 ms | 25 ms | 0% |
| www.zhihu.com | 14 ms | 12 ms | 26 ms | 0% |
| www.alibaba.com | 36 ms | 34 ms | 54 ms | 0% |
| www.tencent.com | 22 ms | 21 ms | 29 ms | 0% |
| www.iqiyi.com | 19 ms | 19 ms | 22 ms | 0% |

## Location: Dorm 4G Hotspot

- Network: 4G (LTE)
- Connection: Phone 4G mobile hotspot
- VPN: OFF
- Packets per website: 20

| Website | Average RTT | Minimum RTT | Maximum RTT | Packet Loss |
|---|---:|---:|---:|---:|
| www.xiaohongshu.com | 31 ms | 28 ms | 37 ms | 0% |
| www.zhihu.com | 74 ms | 69 ms | 83 ms | 0% |
| www.alibaba.com | 66 ms | 60 ms | 88 ms | 0% |
| www.tencent.com | 52 ms | 45 ms | 79 ms | 0% |
| www.iqiyi.com | 53 ms | 45 ms | 72 ms | 0% |

## Location: ZiJinGang Campus East 1 Teaching Building Wi-Fi

- Network: Campus Wi-Fi
- Connection: Laptop connected to School Wi-Fi
- VPN: OFF
- Packets per website: 20

| Website | Average RTT | Minimum RTT | Maximum RTT | Packet Loss |
|---|---:|---:|---:|---:|
| www.xiaohongshu.com | 14 ms | 11 ms | 24 ms | 0% |
| www.zhihu.com | 36 ms | 14 ms | 386 ms | 0% |
| www.alibaba.com | 38 ms | 35 ms | 44 ms | 0% |
| www.tencent.com | 14 ms | 6 ms | 47 ms | 0% |
| www.iqiyi.com | 25 ms | 21 ms | 42 ms | 0% |

## Location: ZiJinGang Campus East 1 Teaching Building 4G Hotspot

- Network: 4G (LTE)
- Connection: Phone 4G mobile hotspot
- VPN: OFF
- Packets per website: 20

| Website | Average RTT | Minimum RTT | Maximum RTT | Packet Loss |
|---|---:|---:|---:|---:|
| www.xiaohongshu.com | 31 ms | 25 ms | 59 ms | 0% |
| www.zhihu.com | 31 ms | 26 ms | 62 ms | 0% |
| www.alibaba.com | 65 ms | 59 ms | 84 ms | 0% |
| www.tencent.com | 54 ms | 51 ms | 67 ms | 0% |
| www.iqiyi.com | 49 ms | 45 ms | 67 ms | 0% |

## Summary

- Total locations tested: 8
- Total websites tested per location: 5
- Ping packets per website: 20
- Total ping packets sent: 800
- Total packet loss: 0%

All five websites responded to all 20 ping packets under every tested network condition. However, RTT varied across locations and network types. Some measurements also showed occasional latency spikes, such as Zhihu at East 1 Teaching Building Wi-Fi, where the maximum RTT reached 386 ms.
