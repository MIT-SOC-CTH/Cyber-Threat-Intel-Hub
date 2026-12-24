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
public upstream review snapshot. The fork's four existing operator
registry entries remain unchanged.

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
credentials. Existing manual entries are not part of the public-source
enrichment or automatically exported feeds.

OCI hosting is a separate pending milestone. The copied historical
deployment branch is not an approved deployment configuration.
