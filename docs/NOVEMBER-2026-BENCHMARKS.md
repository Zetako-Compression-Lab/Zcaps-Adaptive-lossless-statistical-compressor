# ZCaps benchmarks — November 2026

These campaigns measured archive size, exact recovery and the cost of reading the data back. Both ran on an Apple M4 with 24 GiB of RAM. Rates and archive sizes use decimal MB.

## Telecom archives · 19 November

The input was two anonymized radio-network CSV exports, each with 151,026 observations. We tested each in source order and sorted by site, sector, day and timestamp. The ZCaps 7 build used level 6 and 15 blocks. The size baseline below is a single Zstandard 1.5.7 level 6 stream. Both codecs restored the bytes they were given, verified by SHA-256. Source data is credited to Peter Lehoczký and co-authors under CC BY 4.0, DOI 10.5281/zenodo.17815388. [Dataset and attribution](https://zenodo.org/records/17815388)

| Export | Zstandard | ZCaps | Smaller with ZCaps |
| --- | ---: | ---: | ---: |
| 4G, source order | 4.310 MB | 3.155 MB | 26.8% |
| 4G, sorted | 4.141 MB | 2.922 MB | 29.4% |
| 5G, source order | 3.915 MB | 2.883 MB | 26.4% |
| 5G, sorted | 3.768 MB | 2.646 MB | 29.8% |

For the sorted 4G case, ZCaps also produced a 29.2% smaller archive than Zstandard split at the same boundaries, excluding the shared query index. On the reference incident, the selected compressed block was 205 kB with ZCaps and 290 kB with Zstandard. Local retrieval took 36.8 ms with ZCaps and 5.0 ms with split Zstandard.

In a separate 285 MB load test built from 16 copies of the 4G export with distinct site identifiers, complete restoration measured 197 MB/s with eight ZCaps threads and 1,284 MB/s with the single Zstandard stream. The tested daily aggregation took 43.1 ms through the ZCaps CLI and CSV parser and 1.0 ms through Parquet/Zstandard and in-process PyArrow. The analytic comparison used a warm cache and the sort order suited to the query. Both paths returned the expected values. The byte-exact round-trip checks apply to the CSV archive paths.

The results characterize local, occasional retrieval from byte-exact archives. Remote-storage latency and concurrent demand will depend on the deployment and query patterns.

## ZMDC-1G v1.0 · 12 November

The second campaign used all 13 primary files in the frozen synthetic corpus, totaling 1,000,037,807 bytes. It timed one archive per input file, including CLI overhead, file I/O and synchronization with a warm cache. Each file/profile pair ran three measured times after a warm-up. The totals sum the median times per file. Decoded lengths and SHA-256 hashes were checked outside the timed section. [Frozen corpus and manifest](https://github.com/Zetako-Compression-Lab/zetako-modern-data-corpus/releases/tag/v1.0.0)

| Profile | Total archives | Encode | Restore |
| --- | ---: | ---: | ---: |
| ZCaps level 6, four compression threads | 150.4 MB | 102.2 MB/s | 116.6 MB/s |
| Zstandard 1.5.7 level 6, four compression threads | 182.1 MB | 588.5 MB/s | 742.0 MB/s |

The tested ZCaps archives were **17.4% smaller**. The Zstandard baseline completed each timed phase faster. The ZCaps profile used per-chunk SHA-256 and a chunk-geometry table. The Zstandard thread setting applied to compression.

The earlier 150.05 MB result comes from a separate benchmark configuration on the same frozen corpus. [Published ZMDC comparison](https://github.com/Zetako-Compression-Lab/Zcaps-Adaptive-lossless-statistical-compressor/blob/main/docs/ZMDC-1G.md)
