# 1. Introduction and motivation

**Writer:** C · **Due:** Dec 18 · **Target:** about 150 words

## What to cover

- The everyday problem: pages and videos stall on crowded campus WiFi and mobile networks
- HTTP/3 (QUIC) was designed to fix this, and large companies already use it
- Our research questions (copy from the team guide):
  1. Under packet loss and high latency, how much faster or slower is HTTP/3 than HTTP/2?
  2. Does the gap differ between many small files and one large file?
  3. Do the lab results hold on real ZJU networks?
- One sentence on what we found (write this last)

## Draft
# 1. Introduction and Motivation

Slow-loading web pages and interrupted videos are common problems when students use crowded campus Wi-Fi or mobile networks. High latency and packet loss can make these problems worse, affecting everyday browsing and online learning.

HTTP/3 was introduced to improve web communication by using QUIC over UDP instead of TCP. It aims to reduce connection delays and handle network changes and packet loss more effectively. It is already deployed by major internet services.

This project investigates three research questions:

1. Under packet loss and high latency, how much faster or slower is HTTP/3 compared with HTTP/2?
2. Does the performance gap differ between many small files and one large file?
3. Do controlled laboratory results also hold on real ZJU campus networks?

The project compares HTTP/2 and HTTP/3 through controlled experiments and real-world measurements. Our campus measurements show that HTTP/3 was faster in terms of median page load time in four out of eight network conditions, but its overall success rate was lower than HTTP/2.
