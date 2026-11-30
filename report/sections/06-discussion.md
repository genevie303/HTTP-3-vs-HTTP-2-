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

The controlled experiments in Section 4 show that HTTP/3 was faster than HTTP/2 in 21 of 24 page-condition combinations. Its advantage was especially clear under 3% and 5% packet loss, with speedups reaching 2.68 for `small.html` and 2.16 for `big.html`. However, HTTP/3 was slower in three conditions with 1% packet loss. These exceptions suggest that its performance advantage is not identical under every network condition.

The real-world campus measurements show a different pattern. HTTP/3 achieved a lower median load time in only four of the eight campus conditions. More importantly, HTTP/2 had a higher overall success rate: 99.75%, compared with 87.25% for HTTP/3. Therefore, the controlled experiment results do not fully translate into better performance on every real campus network.

One important observation from Section 4 is that changing the loopback MTU from 65536 to 1500 bytes reversed the performance trend under packet loss. This demonstrates that experimental configuration can strongly influence the measured comparison. The controlled results should therefore be interpreted in the context of their testbed settings.

This project has several limitations. The controlled testbed uses a loopback interface with network emulation rather than real routers and competing campus traffic. The experiments use one browser, Chromium, and one QUIC server implementation. In addition, `netem` introduces random packet loss, whereas real network loss may occur in bursts. Public websites can also change during testing because of advertisements, server load, and CDN selection. The campus ping tests recorded no packet loss in the 800 sampled packets, but this does not prove that packet loss never occurred during the page-load tests.

With more time, the experiments could be repeated across more devices, browsers, server implementations, network providers, and time periods. Measuring handshake time separately would also help explain how much of the total loading-time difference comes from connection establishment.
