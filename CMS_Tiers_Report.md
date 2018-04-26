# PhEDEx and DBS data aggregation results
Results of gathering information of all data tiers in every data site. The results are the number of entries in each data tier (tier count) and the sum of sizes of entries in that tier (size).
## PhEDEx data
### Site T1. Showing TOP 5 most significant data-tiers
| Tier | Count | Size (TB) |
| ------- | ------ | ------ |
| MINIAODSIM | 63824 | 1069.5 |
| AODSIM | 40780 | 4688.3 |
| ALCARECO | 37567 | 1897.8 |
| GEN-SIM-DIGI-RAW | 20002 | 4610.3 |
| GEN-SIM | 19034 | 2496.3 |
### Plot
![5 most significant data-tiers](images/phedex_plots/phedex_data_tiers_T1.jpg)
### Site T2. Showing TOP 5 most significant data-tiers
| Tier | Count | Size (TB) |
| ------- | ------ | ------ |
| ALCARECO | 103752 | 3273.8 |
| MINIAODSIM | 92341 | 3812.8 |
| ALCAPROMPT | 38481 | 10.8 |
| MINIAOD | 32909 | 4453.7 |
| AODSIM | 25900 | 7907.2 |
### Plot
![5 most significant data-tiers](images/phedex_plots/phedex_data_tiers_T2.jpg)
### Site T3. Showing TOP 5 most significant data-tiers
| Tier | Count | Size (TB) |
| ------- | ------ | ------ |
| MINIAODSIM | 2343 | 172.7 |
| AODSIM | 1409 | 1550.4 |
| MINIAOD | 1149 | 297.9 |
| GEN-SIM | 1013 | 700.2 |
| AOD | 778 | 1144.2 |
### Plot
![5 most significant data-tiers](images/phedex_plots/phedex_data_tiers_T3.jpg)
#### Spark job execution time: 8 minutes, 3 seconds
## DBS data. Showing TOP 5 most significant data-tiers
| Tier | Count | Size (TB) |
| ------- | ------ | ------ |
| ALCARECO | 91136 | 11761.0 |
| MINIAODSIM | 81245 | 2295.9 |
| AODSIM | 74310 | 27338.9 |
| DQMIO | 61262 | 34.6 |
| GEN-SIM | 57734 | 43795.1 |
### Plot
![5 most significant data-tiers](images/dbs_plots/dbs_data_tiers.jpg)
#### Spark job execution time: 13 minutes, 30 seconds
## Sizes of all datastreams
| Stream | Size |
| ------- | ------ |
| AAA (JSON) user logs accessing XrootD servers | 11.6 TB |
| HTCondor (JSON) CMS Jobs logs | 11.3 TB |
| EOS (JSON) user logs accesses CERN EOS | 5.2 TB |
| FTS (JSON) CMS FTS logs | 4.1 TB |
| PhEDEx (CSV) CMS data location DB snapshot | 3.4 TB |
| WMArchive (Avro) CMS Workflows archive | 1.3 TB |
| CMSSW (Avro) CMSSW jobs | 506.4 GB |
| DBS (CSV) CMS Data Bookkeeping snapshot | 303.6 GB |
| JobMonitoring (Avro) CMS Dashboard DB snapshot | 163.5 GB |
| ASO (CSV) CMS ASO accesses | 120.7 GB |
| **Total** | **38.1 TB** |
