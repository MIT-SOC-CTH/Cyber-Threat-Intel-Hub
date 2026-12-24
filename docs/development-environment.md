# Development repository

Development is performed in `MIT-SOC-CTH/Cyber-Threat-Intel-Hub`
and proposed through pull requests against its own `main` branch.
The existing CTH repository remains the separate currently authorized
live workflow. This synchronization does not change that repository,
its schedules, result branches, credentials, or external consumers.

## Baseline synchronization

Port the reviewed separation and User-Agent changes from CTH PRs #20
and #21 while retaining the development fork's independent operator
registry. The public source snapshot is identical. The manually edited
candidate catalog in the development fork was byte-identical to the
pre-separation CTH catalog, allowing the same five rows to be preserved
in the separate reference file without introducing new manual inputs.
The public generated catalog now contains 500 exact IOC records and 184
review-only User-Agent records. One unsafe CSV value remains in the
public upstream review snapshot. During the baseline synchronization,
the fork's four existing operator registry entries were preserved.

## Parent campaign data

The public parent `mitespsoc/Cyber-Threat-Intel-Hub` is the reference
for campaign folder layout and human-curated data. The initial reviewed
data sync is pinned to parent commit
[`24abee19f199da43756c02c4bed8d55f1e707fcf`](https://github.com/mitespsoc/Cyber-Threat-Intel-Hub/commit/24abee19f199da43756c02c4bed8d55f1e707fcf).
Its root `Readme.md` and campaign readmes are retained; keep this
development guide and the [User-Agent guide](user-agent-fingerprints.md)
separate from the parent readme.

- Agentic AI operator registry: 183 parent records, including all four
  previous fork rows with their exact metadata.
- NemesIIS: 71 parent IPv4 records in `data/NemesIIS/nemesiis_iocs.csv`.
  The collection's inherited README describes broader historical schema
  possibilities; the synchronized CSV itself has the five columns
  `indicator,indicator_type,framework,source,published_date`.
- The combined 684-row public review catalog stays unchanged. After the
  data synchronization, the optional manual source directory was removed
  from the fork. The CI checks preserve its absence; the approved registry
  is the curated Agentic AI store. The NemesIIS and operator registries are
  separate curated datasets, not inputs to automatic enrichment,
  automatic blocking, or the Agentic AI STIX/TAXII export.

For future parent updates, compare the source commit, preserve
existing operator records, and review a targeted data-only PR before
merging. Do not blindly overwrite the fork with the parent branch.

## Isolated CI and runtime

For a newly created fork, first enable Actions in the repository's Actions
tab, and enable the specific **Agentic AI IOC review** workflow if it is
disabled. Use a pull request event to validate development changes;
do not manually dispatch the inherited live workflow to test CI.

Pull requests run deterministic unit tests, upstream public-source
preparation and offline mock integration. They do not send indicators
to VirusTotal or download the live public reputation feeds. No automatic
promotion or deployment takes place.

The fork's scheduled and manually dispatched non-PR preparation is
disabled by default unless the repository variable
`CTH_LIVE_AUTOMATION_ENABLED` is explicitly set to `true`.
The VirusTotal committed configuration additionally has `enabled: false`.
Do not configure a key or activate live automation until a separate
approved migration selects one authoritative live repository, verifies
quota-ledger continuity, and establishes data-sharing scope. All
publication commands explicitly target the current workflow repository.

The fork is public. Do not add customer/confidential information or
credentials. If an optional manual source is created in future, it must stay outside
public-source enrichment and automatically exported feeds.

OCI hosting is a separate pending milestone. The copied historical
deployment branch is not an approved deployment configuration.
