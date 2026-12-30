# Task 3: Threat Hunt in DNS Logs

## Scope and method
Offline review of the supplied DNS logs for 16–22 November 2026. HQ timestamps were converted from UTC to IST; depot timestamps were interpreted as IST and converted to UTC for lease matching. Query names were lowercased and trailing dots removed. DHCP leases were matched at query time using start-inclusive/end-exclusive intervals; static addresses were mapped from assets.csv. Public domains were counted as the final two labels, as specified for this fictional dataset. No domain or IP lookups were performed.

## Data quality
Parsed **120,662 records**; damaged lines: **HQ 3**, **depots 2**. Hostnames not resolved by the supplied inventory/leases: **0 records**.

## Top 20 registered domains (before known-service filtering)
| Rank | Domain | Queries | Known service? |
|---|---|---|---|
| 1 | ghatpath.example | 24670 | Yes |
| 2 | gcl.internal | 22003 | Yes |
| 3 | fastcdn.example | 17483 | Yes |
| 4 | avshield.example | 10333 | Yes |
| 5 | officecloud.example | 8646 | Yes |
| 6 | jobsbatmya360.example | 4232 | No |
| 7 | typeface.example | 3706 | Yes |
| 8 | gaonportal.example | 2000 | No |
| 9 | osvendor.example | 1564 | Yes |
| 10 | cdn-mirror-sync.example | 1564 | No |
| 11 | browsercorp.example | 1549 | Yes |
| 12 | camvault.example | 1456 | Yes |
| 13 | hoteltools.example | 1352 | No |
| 14 | osupdates.example | 1115 | Yes |
| 15 | cloudsync-backup.example | 1063 | No |
| 16 | lodgestore.example | 991 | No |
| 17 | rasoi-club.example | 782 | No |
| 18 | sahyapay.example | 744 | No |
| 19 | yogakatta.example | 661 | No |
| 20 | paysetu.example | 600 | Yes |

## Top 10 devices by hostname (all queries)
| Rank | Hostname | Queries |
|---|---|---|
| 1 | BGM-CTR-02 | 3127 |
| 2 | HQ-LT-ACC07 | 2812 |
| 3 | HQ-CC-11 | 2121 |
| 4 | HQ-SRV-BKG01 | 2118 |
| 5 | HQ-SRV-BKG02 | 2108 |
| 6 | HQ-CC-20 | 2060 |
| 7 | HQ-CC-17 | 2035 |
| 8 | HQ-CC-13 | 2021 |
| 9 | HQ-CC-08 | 1995 |
| 10 | HQ-CC-02 | 1994 |

## After removing known services
Known-service domains accounted for **95,051** queries. The remaining **25,611** queries covered **442** registered domains not listed in known_services.csv. Not being listed is a review lead, not evidence of maliciousness.

### Most-queried unlisted domains
| Domain | Queries |
|---|---|
| jobsbatmya360.example | 4232 |
| gaonportal.example | 2000 |
| cdn-mirror-sync.example | 1564 |
| hoteltools.example | 1352 |
| cloudsync-backup.example | 1063 |
| lodgestore.example | 991 |
| rasoi-club.example | 782 |
| sahyapay.example | 744 |
| yogakatta.example | 661 |
| tax-world.example | 535 |
| print-duniya.example | 490 |
| pravasinfo.example | 403 |
| metrohub.example | 388 |
| dieselduniya.example | 328 |
| pravas-today.example | 320 |
| bankkattamh.example | 311 |
| recipeduniya.example | 251 |
| jobs-bazar.example | 243 |
| phone-net.example | 231 |
| fitnessguide.example | 217 |

### Devices with the most unlisted-domain queries
| Hostname | Unlisted queries |
|---|---|
| HQ-LT-ACC07 | 2084 |
| BGM-CTR-02 | 1729 |
| HQ-SRV-RPT01 | 1063 |
| HQ-LT-IT18 | 517 |
| HQ-LT-OPE04 | 466 |
| HQ-LT-OPE21 | 462 |
| HQ-LT-OPE05 | 448 |
| HQ-LT-FIN16 | 447 |
| HQ-LT-MAR24 | 443 |
| HQ-LT-OPE26 | 443 |

## Repeated-query candidates (review leads, not verdicts)
For unlisted host/domain pairs with at least eight queries, the table reports the average interval and coefficient of variation (CV = standard deviation / mean of gaps). A low CV can indicate regularity, but business context and exact query timelines must be checked before drawing a conclusion.
| Hostname | Domain | Count | First (IST) | Last (IST) | Mean gap | Gap CV |
|---|---|---|---|---|---|---|
| BGM-CTR-02 | cdn-mirror-sync.example | 1564 | 2026-11-17 14:25:07 | 2026-11-22 23:59:12 | 5.0 min | 0.10 |
| HQ-SRV-RPT01 | cloudsync-backup.example | 1063 | 2026-11-21 01:11:41 | 2026-11-21 02:35:17 | 0.1 min | 0.25 |
| HQ-SRV-BKG01 | sahyapay.example | 388 | 2026-11-18 11:33:42 | 2026-11-22 23:53:48 | 16.8 min | 1.00 |
| HQ-SRV-BKG02 | sahyapay.example | 356 | 2026-11-18 11:20:04 | 2026-11-22 23:57:55 | 18.4 min | 0.97 |
| HQ-LT-IT18 | jobsbatmya360.example | 120 | 2026-11-16 09:57:58 | 2026-11-21 12:30:50 | 61.8 min | 3.17 |
| HQ-LT-OPE04 | jobsbatmya360.example | 118 | 2026-11-16 10:42:00 | 2026-11-21 13:26:43 | 62.9 min | 3.10 |
| HQ-LT-HR11 | jobsbatmya360.example | 105 | 2026-11-16 10:04:53 | 2026-11-21 14:08:17 | 71.6 min | 2.89 |
| HQ-LT-OPE21 | jobsbatmya360.example | 103 | 2026-11-16 10:19:46 | 2026-11-21 12:47:13 | 72.0 min | 2.75 |
| HQ-LT-MAR24 | jobsbatmya360.example | 101 | 2026-11-16 10:07:37 | 2026-11-20 17:44:21 | 62.2 min | 3.08 |
| HQ-LT-REF23 | jobsbatmya360.example | 100 | 2026-11-16 09:33:28 | 2026-11-22 13:04:06 | 89.4 min | 2.91 |
| HQ-LT-HR10 | jobsbatmya360.example | 99 | 2026-11-16 09:37:20 | 2026-11-20 18:02:11 | 63.9 min | 2.91 |
| HQ-LT-FLE08 | jobsbatmya360.example | 97 | 2026-11-17 09:44:58 | 2026-11-21 12:53:43 | 62.0 min | 3.04 |
| HQ-LT-FIN16 | jobsbatmya360.example | 91 | 2026-11-16 10:49:24 | 2026-11-21 13:54:26 | 82.1 min | 2.79 |
| HQ-LT-IT19 | jobsbatmya360.example | 88 | 2026-11-16 12:19:33 | 2026-11-20 17:04:39 | 69.5 min | 2.86 |
| HQ-LT-OPE26 | jobsbatmya360.example | 88 | 2026-11-16 10:19:44 | 2026-11-20 19:20:01 | 72.4 min | 3.03 |
| HQ-LT-ACC07 | jobsbatmya360.example | 86 | 2026-11-16 10:35:04 | 2026-11-21 13:05:44 | 86.5 min | 2.78 |
| HQ-LT-MAN14 | jobsbatmya360.example | 85 | 2026-11-16 11:07:25 | 2026-11-20 19:07:37 | 74.3 min | 2.70 |
| HQ-CC-11 | jobsbatmya360.example | 81 | 2026-11-16 09:18:19 | 2026-11-22 17:41:45 | 114.3 min | 1.75 |
| HQ-CC-05 | jobsbatmya360.example | 80 | 2026-11-16 21:24:22 | 2026-11-22 20:31:41 | 108.7 min | 1.78 |
| HQ-LT-FLE25 | jobsbatmya360.example | 79 | 2026-11-16 11:26:44 | 2026-11-20 17:43:19 | 78.7 min | 2.82 |
| HQ-LT-MAR12 | jobsbatmya360.example | 78 | 2026-11-16 10:06:55 | 2026-11-20 18:54:08 | 81.7 min | 2.67 |
| HQ-CC-09 | jobsbatmya360.example | 76 | 2026-11-16 06:54:33 | 2026-11-22 19:47:02 | 125.5 min | 1.69 |
| HQ-LT-OPE05 | jobsbatmya360.example | 76 | 2026-11-16 10:01:07 | 2026-11-21 13:02:29 | 98.4 min | 2.50 |
| HQ-LT-ROU06 | jobsbatmya360.example | 76 | 2026-11-16 09:58:24 | 2026-11-20 19:24:02 | 84.3 min | 2.75 |
| HQ-LT-ACC01 | jobsbatmya360.example | 74 | 2026-11-16 09:57:36 | 2026-11-22 12:21:05 | 120.3 min | 3.05 |

## Long-label candidates
There were **2,121** unlisted-domain query records containing a subdomain label of at least 30 characters. Long or high-entropy labels alone do not prove DNS tunnelling. To avoid publishing potentially encoded label contents, this summary omits full query names.
| Hostname | Unlisted domain | Long-label query records | Maximum label length | Maximum entropy |
|---|---|---|---|---|
| HQ-SRV-RPT01 | cloudsync-backup.example | 2121 | 56 | 4.75 |

## Finding and next step (7 sentences)
During the hunt, BGM-CTR-02 queried the unlisted domain cdn-mirror-sync.example 1,564 times from 2026-11-17 14:25:07 IST through 2026-11-22 23:59:12 IST. The requests occurred at an average interval of 5.0 minutes (gap CV 0.10) and contained 1 distinct query names. The domain is not listed in known_services.csv. The company's documented five-minute heartbeat belongs to ticket kiosks and uses api.ghatpath.example, not this counter PC or this domain. This activity is consistent with beaconing and is relevant to the report that BGM-CTR-02 had been slow since Tuesday. DNS evidence alone cannot confirm malware or prove that a network connection succeeded. Preserve the logs and have the authorized incident responder inspect the PC and identify the process generating these requests before deciding on containment or blocking.

Supporting query types: {'A': 1564}; results: {'NOERROR': 1564}. These counts are for the finding's device/domain pair.

## Limitations
The overview counts domain queries, not unique sessions. Depot logs do not preserve DNS answers (only answer counts), and the starter overview's original device ranking is by IP. This script improves device attribution by hostname and time-aware leases, but records outside an active lease remain explicitly unmapped. The supplied known-services list provides expected behaviors; not-listed does not mean malicious.
