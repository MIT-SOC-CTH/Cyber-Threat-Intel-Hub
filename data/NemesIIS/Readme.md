# NemesIIS attacks

This collection tracks indicators reported in attacks exploiting **CVE-2026-142748** in ASP.NET on Microsoft IIS.

[Open the IOC catalog](nemesiis_iocs.csv) · [Download the CSV](https://raw.githubusercontent.com/mitespsoc/Cyber-Threat-Intel-Hub/main/data/NemesIIS/nemesiis_iocs.csv)

## How to use the catalog

Filter `indicator_type` to `ipv4` for an IP-only list, `domain` for hostnames, `sha256` for file hashes, or `url` for reported endpoints.

- Check IP addresses against firewall and proxy logs. Where a source reported several ports, `observed_ports` lists them separated by semicolons. A blank cell means this collection has no port recorded for that address.
- Match the full hostname in DNS logs. Some entries use shared hosting or dynamic DNS services.
- Compare SHA-256 hashes with endpoint telemetry. Read `description` for context, since the collection also includes a decoy image and a ransom note.
- URLs use `hxxp`, `hxxps`, or `wxxs` and bracketed dots to prevent accidental clicks. Compare them with logs offline.

Every row is **pending analyst review**. The source link identifies the report or dataset behind the entry. Blank confidence fields mean no rating has been recorded. Check the source, observation date, and local evidence before assigning confidence. Use matches for investigation and keep this list out of automatic blocking rules.

## Sources and scope

- [HarfangLab report](https://harfanglab.io/insidethelab/nemesiis-widespread-exploitation-within-24-hours-of-disclosure/) and [IOC snapshot](https://github.com/HarfangLab/iocs/blob/98b981d39355aafb74d6510648131f3bcb1b0d59/TRR261201/trr261201_iocs.csv) cover file hashes, URLs, and hostnames.
- [Bitdefender advisory](https://www.bitdefender.com/en-us/blog/businessinsights/technical-advisory-nemesiis-rce-in-iis-and-aspnet-framework-cve-2026-142748) and [IOC snapshot](https://github.com/bitdefender/malware-ioc/blob/6c7849983e8c95d2f20c132af89a4606593e258d/2026_12-nemesiis-iocs.csv) cover network activity and files. This collection excludes the public mining pool and the SQL Server observations that the source describes separately from IIS.
- [Unit 42 report](https://unit42.paloaltonetworks.com/nemesiis-cve-2026-142748/) documents indicators associated with Sorry ransomware in NemesIIS incidents.

This is a manually maintained snapshot. For updates, add the source link and observed context for each new indicator. Keep the Agentic AI refresh and STIX export scoped to their own collection.
