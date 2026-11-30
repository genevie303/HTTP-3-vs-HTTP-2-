# 6. Discussion and limitations

**Writer:** C · **Due:** Dec 18 · **Target:** about 150 words

## What to cover

- Why HTTP/3 wins (or loses) under each condition, linked back to section 2
- Limitations:
  - Loopback testbed: no real routers, no real cross traffic
  - One browser (Chromium) and one QUIC implementation (Caddy / quic-go)
  - Netem loss is random, real loss is often bursty
  - Real sites change between loads (ads, CDN choice)
- What we would do with more time

## Draft

# 6. Discussion and Limitations

The campus measurements show that HTTP/3 does not always provide faster page loading than HTTP/2. Although HTTP/3 achieved lower median load times in four of the eight network conditions, HTTP/2 had a higher overall success rate (99.75% compared with 87.25%). This suggests that loading speed and connection reliability should both be considered when comparing the protocols.

The results may be related to differences in network conditions and protocol behavior. QUIC integrates transport security and transport functions over UDP, while HTTP/2 commonly operates over TCP with TLS. However, the measurements do not isolate a single cause for the observed differences or QUIC failures.

This project also has several limitations. The controlled testbed uses a loopback interface with network emulation rather than real routers and competing campus traffic. The experiments use one browser, Chromium, and one QUIC server implementation. In addition, `netem` introduces random packet loss, whereas real network loss may occur in bursts. Public websites can also change during testing because of advertisements, server load, and CDN selection.

With more time, the experiments could be repeated across more devices, browsers, network providers, and time periods to improve the reliability and generalizability of the findings.
