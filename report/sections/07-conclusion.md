# 7. Conclusion and recommendation

**Writer:** C · **Due:** Dec 18 · **Target:** about 100 words

## What to cover

- Answer each research question in one sentence, with a number
- A practical recommendation: who should switch to HTTP/3, and when it matters little

## Draft

# 7. Conclusion and Recommendation

This project compared HTTP/2 and HTTP/3 through controlled experiments and real-world measurements on ZJU campus networks.

For Research Question 1, the controlled experiments showed that HTTP/3 was faster in 21 of 24 page-condition combinations. Its speedup reached 2.68 for `small.html` and 2.16 for `big.html` under the tested packet-loss conditions. However, three conditions with 1% packet loss showed HTTP/3 performing more slowly.

For Research Question 2, both the many-small-files page and the large-file page generally benefited from HTTP/3. The largest observed speedup for the small-file page was 2.68, while the large-file page reached 2.16. These results suggest that HTTP/3 can improve performance for both types of content, although the size of the improvement depends on RTT and packet loss.

For Research Question 3, the campus measurements showed that the controlled results do not always hold on real networks. HTTP/3 had a lower median load time in four of eight campus conditions, while HTTP/2 achieved a higher overall success rate of 99.75%, compared with 87.25% for HTTP/3.

Overall, HTTP/3 can provide substantial performance improvements under certain controlled network conditions, especially when packet loss is present. However, it should not automatically be considered faster or more reliable in every real-world situation. We recommend evaluating both loading speed and successful connection rate under the actual network conditions before choosing or deploying a protocol.
