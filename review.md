# Task 2: Quarterly User Access Review

**Organization:** Ghatpath Coach Lines (fictional)  
**Review period:** Q3 2026–27  
**Review date:** 30 November 2026  
**Prepared:** 27 December 2026  
**Scope:** Enabled directory and VPN accounts for leavers and expired contractors, plus review of the supplied directory logon and VPN session records.

## Executive summary

The review screened **28 eligible people** (25 employees and 3 contractors) and identified **7 enabled directory/VPN accounts**. **Aarti Deshpande (GCL-0181)** is the priority: her directory and VPN accounts remained enabled, and both systems recorded activity after her last permitted day. Escalate this as a possible incident today, disable all her accounts, preserve logs, and do not contact the former employee. No conclusion about intent or data access can be drawn from these exports alone.

## Findings and required actions

The table has one row for every person on the cleaned HR list. Only enabled accounts are actionable access findings; disabled or unmatched entries are retained here to show the screening result. “No post-end activity identified” refers only to the supplied records.

| Person | System / account | Problem and evidence | Required action |
|---|---|---|---|
| Meenal Gaonkar (GCL-0001) | No directory/VPN match | No account matched to this person under the prescribed matching rules. | No account-specific action identified in this scoped review. |
| Prashant Kore (GCL-0006) | Directory / `prashant.kore` | Matched account is disabled; no post-exit activity identified. | No action identified. |
| Nikhil Ghorpade (GCL-0028) | Directory / `nikhil.ghorpade` | Matched account is disabled; no post-exit activity identified. | No action identified. |
| Seema Nadaf (GCL-0029) | Directory / `seema.nadaf` | Matched account is disabled; no post-exit activity identified. | No action identified. |
| Madhuri Gavade (GCL-0037) | Directory / `madhuri.gavade`; VPN / `madhuri.gavade` | Directory account is disabled. VPN account is enabled. Session VS100090 began at 23:40:04 IST on 30 Sep 2026, before the end-of-day cutoff. | Disable the VPN account within 1 working day. |
| Aditya Chavan (GCL-0038) | No directory/VPN match | No account matched to this person under the prescribed matching rules. | No account-specific action identified in this scoped review. |
| Pallavi Hiremath (GCL-0049) | Directory / `pallavi.hiremath` | Matched account is disabled; no post-exit activity identified. | No action identified. |
| Jayesh Desai (GCL-0056) | No directory/VPN match | No account matched to this person under the prescribed matching rules. | No account-specific action identified in this scoped review. |
| Ravindra Kudalkar (GCL-0058) | No directory/VPN match | No account matched to this person under the prescribed matching rules. | No account-specific action identified in this scoped review. |
| Deepak Pawar (GCL-0070) | No directory/VPN match | No account matched to this person under the prescribed matching rules. | No account-specific action identified in this scoped review. |
| Kailas Dessai (GCL-0078) | Directory / `kailas.dessai` | Matched account is disabled; no post-exit activity identified. | No action identified. |
| Vinayak Jagtap (GCL-0096) | Directory / `vinayak.jagtap` | Matched account is disabled; no post-exit activity identified. | No action identified. |
| Prakash Bhosale (GCL-0100) | No directory/VPN match | No account matched to this person under the prescribed matching rules. | No account-specific action identified in this scoped review. |
| Sachin Gaonkar (GCL-0111) | No directory/VPN match | No account matched to this person under the prescribed matching rules. | No account-specific action identified in this scoped review. |
| Omkar Bhosale (GCL-0125) | No directory/VPN match | No account matched to this person under the prescribed matching rules. | No account-specific action identified in this scoped review. |
| Ashwini Ghorpade (GCL-0138) | Directory / `ashwini.ghorpade` | Matched account is disabled; no post-exit activity identified. | No action identified. |
| Chetan Patil (GCL-0148) | Directory / `chetan.patil` | Matched account is disabled; no post-exit activity identified. | No action identified. |
| Sameer Desai (GCL-0149) | Directory / `sameer.desai` | Matched account is disabled; no post-exit activity identified. | No action identified. |
| Gauri Bhosale (GCL-0152) | Directory / `gauri.bhosale` | Matched account is disabled; no post-exit activity identified. | No action identified. |
| Sunil Kudalkar (GCL-0168) | No directory/VPN match | No account matched to this person under the prescribed matching rules. | No account-specific action identified in this scoped review. |
| Jayesh Sawant (GCL-0180) | Directory / `jayesh.sawant`; VPN / `jayesh.sawant` | Directory and VPN accounts are disabled; no post-exit activity identified. | No action identified. |
| Aarti Deshpande (GCL-0181) | Directory / `aarti.deshpande`; VPN / `aarti.deshpande` | Both accounts are enabled. Directory last logon was 21 Nov 2026 16:41:07 UTC (22:11:07 IST), after her 14 Nov 2026 23:59:59 IST cutoff. VPN sessions VS100227 and VS100247 also started after exit (details below). | Escalate to the security lead today as a possible incident; disable all her accounts, preserve all logs, and do not contact her. |
| Harshad Shaikh (GCL-0182) | Directory / `harshad.shaikh`; VPN / `harshad.shaikh` | Both accounts are enabled; no post-exit logon or VPN session start was identified in the supplied records. | Disable both accounts within 1 working day. |
| Jyoti Powar (GCL-0190) | Directory / `jyoti.powar` | Matched account is disabled; no post-exit activity identified. | No action identified. |
| Amit Jadhav (GCL-0204) | Directory / `amit.jadhav2` | Matched account is disabled; no post-exit activity identified. | No action identified. |
| Seema Pujari (CTR-04) | Directory / `ext.seema.pujari` | Expired contractor; matched directory account is enabled. No post-end activity identified. | Disable within 1 working day and notify the sponsor. |
| Anita Kamat (CTR-09) | Directory / `ext.anita.kamat` | Matched account is disabled; no post-end activity identified. | No action identified. |
| Kailas Sawant (CTR-12) | Directory / `ext.kailas.sawant`; VPN / `ext.kailas.sawant` | Directory account is disabled; VPN account is enabled. No post-end VPN session start identified; latest listed session VS100205 was before the access-end cutoff. | Disable the VPN account within 1 working day and notify the sponsor. |

**Count:** 7 enabled accounts: 5 associated with leavers and 2 with expired contractors. Two systems (directory and VPN) show post-exit activity for Aarti; these activity findings do not add extra enabled accounts to the count.

### Priority incident evidence — Aarti Deshpande

Aarti's last allowed access time was **14 November 2026 at 23:59:59 IST** (18:29:59 UTC). The exports record:

- **VPN session VS100227:** started 14 November at 19:05:33 UTC (**15 November at 00:35:33 IST**); ended at 03:18:02 IST. Client IP: 192.0.2.201; 2,118,004 bytes received and 389,551,210 bytes sent.
- **VPN session VS100247:** started 21 November at 16:40:12 UTC (**22:10:12 IST**); ended at 23:32:40 IST. Client IP: 192.0.2.201; 1,004,877 bytes received and 612,904,335 bytes sent.
- **Directory last logon:** 21 November at 16:41:07 UTC (**22:11:07 IST**).

These records establish that activity was logged after the cutoff. They do not establish the identity of the person using the account, the content of any transfer, or intent. Preserve the source logs and escalate through the approved incident process.

## Review method and interpretation

- Applied the policy review date of 30 November 2026, rather than the date this document was prepared.
- Included current employee records marked `Left` with an exit date on or before the review date. For contractors, included only records with an access-end date before the review date. The last allowed day remains valid through 23:59:59 IST.
- Used the policy’s current-record rule for duplicate employee IDs and its prescribed account-matching sequence; did not infer a match from partial names or initials.
- Checked enabled status in the directory and VPN exports. Compared directory UTC last-logon values and VPN UTC session-start values with the person’s cutoff, converting to IST (UTC+05:30). VPN sessions were assessed by start time.
- Scope was limited to the supplied HR roster, contractor roster, directory accounts, VPN accounts, and VPN sessions. Other systems in the full standard were not assessed in this focused review.

## Data limitations

This is a file-based review of exports captured at 09:00 IST on 30 November 2026. It cannot show account changes or activity after that export time, validate the underlying events with live systems, or determine who operated an account or what any transferred data contained. Findings indicate recorded account status and activity only; they do not establish motive. Reviewers should preserve source logs and confirm remediation with the system owners through the approved incident process.

## Message to the IT team

Hi team,

This review identified 7 enabled accounts for people who had left or whose contracts had expired. The most urgent issue is Aarti Deshpande’s VPN account: it remained enabled and has VPN sessions recorded after her last permitted day. Her directory account also shows a post-exit logon.

Please escalate Aarti’s post-exit activity to the security lead today as a possible incident, disable all of her accounts, preserve all relevant logs, and do not contact her. Disable the other listed leaver and expired-contractor accounts within 1 working day. Please notify the sponsors for the contractor accounts.

Thank you.
