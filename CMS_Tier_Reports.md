# PhEDEx and DBS data aggregation results
Results of gathering information of all data tiers in every data site. The results are the number of entries in each data tier (tier count) and the sum of sizes of entries in that tier (size).
## PhEDEx data
### Site T1. Showing TOP 5 most significant data-tiers
| Tier | Count | Size (TB) |
| ------- | ------ | ------ |
| AODSIM | 56243 | 4364.1 |
| MINIAODSIM | 48987 | 460.1 |
| USER | 19087 | 142.2 |
| MINIAOD | 18176 | 243.4 |
| GEN-SIM | 16335 | 2599.2 |
### Plot
![5 most significant data-tiers](images/phedex_plots/T1_plot.jpg)
### Site T2. Showing TOP 5 most significant data-tiers
| Tier | Count | Size (TB) |
| ------- | ------ | ------ |
| MINIAODSIM | 151940 | 4355.4 |
| ALCARECO | 103987 | 2188.6 |
| AODSIM | 50718 | 10845.1 |
| MINIAOD | 39560 | 2968.5 |
| ALCAPROMPT | 30736 | 8.4 |
### Plot
![5 most significant data-tiers](images/phedex_plots/T2_plot.jpg)
### Site T3. Showing TOP 5 most significant data-tiers
| Tier | Count | Size (TB) |
| ------- | ------ | ------ |
| MINIAODSIM | 3686 | 264.7 |
| MINIAOD | 1206 | 221.9 |
| AODSIM | 893 | 624.9 |
| AOD | 699 | 744.4 |
| GEN-SIM | 563 | 489.6 |
### Plot
![5 most significant data-tiers](images/phedex_plots/T3_plot.jpg)
#### Spark job run time: 1 minute, 32 seconds
## DBS data. Showing TOP 5 most significant data-tiers
| Tier | Count | Size (TB) |
| ------- | ------ | ------ |
| ALCARECO | 91136 | 11761.0 |
| MINIAODSIM | 81245 | 2295.9 |
| AODSIM | 74310 | 27338.9 |
| DQMIO | 61262 | 34.6 |
| GEN-SIM | 57734 | 43795.1 |
### Plot
![5 most significant data-tiers](images/dbs_plots/dbs_plot.jpg)
#### Spark job run time: 4 minutes, 23 seconds
## Sizes of all datastreams
| Stream | Size |
| ------- | ------ |
| AAA (JSON) user logs accessing XrootD servers | 10.5 TB |
| HTCondor (JSON) CMS Jobs logs | 9.7 TB |
| EOS (JSON) user logs accesses CERN EOS | 4.7 TB |
| FTS (JSON) CMS FTS logs | 3.7 TB |
| PhEDEx (CSV) CMS data location DB snapshot | 2.9 TB |
| WMArchive (Avro) CMS Workflows archive | 1.1 TB |
| CMSSW (Avro) CMSSW jobs | 454.3 GB |
| DBS (CSV) CMS Data Bookkeeping snapshot | 282.8 GB |
| JobMonitoring (Avro) CMS Dashboard DB snapshot | 147.2 GB |
| ASO (CSV) CMS ASO accesses | 97.9 GB |
| **Total** | **33.6 TB** |
