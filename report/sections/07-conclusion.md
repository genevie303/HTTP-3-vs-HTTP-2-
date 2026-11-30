# 7. Conclusion and recommendation

**Writer:** C · **Due:** Dec 18 · **Target:** about 100 words

## What to cover

- Answer each research question in one sentence, with a number
- A practical recommendation: who should switch to HTTP/3, and when it matters little

## Draft

# 7. Conclusion and Recommendation

The experiments show that HTTP/3's performance advantage depends on network conditions. In the campus measurements, HTTP/3 had a lower median page load time in four out of eight conditions. However, HTTP/2 achieved a higher success rate: 99.75%, compared with 87.25% for HTTP/3.

The comparison between many small files and one large file should be answered using the controlled experiment results in Section 4: **[TO BE FILLED: insert the measured performance difference and relevant numbers.]** The laboratory results should also be used to answer how HTTP/3 performs under different levels of latency and packet loss.

Overall, HTTP/3 is a useful option for services that can benefit from QUIC, but it should not be assumed to be faster or more reliable in every network. Real-world performance and compatibility should be measured before making deployment decisions.
