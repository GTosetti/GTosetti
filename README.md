### Juan Guillermo Nicolás Tosetti

SOC & IAM Analyst · Detection Engineering · BTL1 · Córdoba, Argentina

[guillermotosetti.com](https://guillermotosetti.com) · [LinkedIn](https://www.linkedin.com/in/guillermo-tosetti/) · [SOC Home Lab](https://github.com/GTosetti/Home-Lab) · [Eslabon v2](https://github.com/GTosetti/eslabon-v2)

### Open-source contributions

**36 PRs merged · 14 under review**

| Project | Fix |
|---|---|
| [domainaware/parsedmarc #965](https://github.com/domainaware/parsedmarc/pull/965) | SMTP TLS report rows carried one policy's strings and MX patterns into the next |
| [prowler-cloud/prowler #13604](https://github.com/prowler-cloud/prowler/pull/13604) | GCP logging checks passed when the only log sink was disabled |
| [EricZimmerman/KapeFiles #1155](https://github.com/EricZimmerman/KapeFiles/pull/1155) | AppX target skipped the StateRepository `-wal` files and the `Packages` folder |
| [microsoft/msticpy #968](https://github.com/microsoft/msticpy/pull/968) | Host file-event queries filtered on `DeviceID`, a column `DeviceFileEvents` doesn't have |
| [Bert-JanP/Hunting-Queries-Detection-Rules #66](https://github.com/Bert-JanP/Hunting-Queries-Detection-Rules/pull/66) | 14 Defender XDR queries moved off the deprecated `AADSignInEventsBeta` table |
| [EricZimmerman/KapeFiles #1143](https://github.com/EricZimmerman/KapeFiles/pull/1143) | AppX target looked for the StateRepository databases one folder too deep |
| [Velocidex/velociraptor #5262](https://github.com/Velocidex/velociraptor/pull/5262) | DHCP artifact read lease events from the Admin log instead of the Operational one |
| [MISP/PyMISP #1525](https://github.com/MISP/PyMISP/pull/1525) | URL objects for IP hosts got a `None` domain that MISP rejects |
| [SigmaHQ/pySigma-backend-elasticsearch #272](https://github.com/SigmaHQ/pySigma-backend-elasticsearch/pull/272) | Kubernetes audit fields left unmapped in the ECS pipeline |
| [SigmaHQ/pySigma #636](https://github.com/SigmaHQ/pySigma/pull/636) | SMB connectivity channels missing from the Windows logsource mapping |
| [cloud-custodian/cloud-custodian #11384](https://github.com/cloud-custodian/cloud-custodian/pull/11384) | Cross-account filter crashed on policies with `NotAction` |
| [MISP/misp-galaxy #1343](https://github.com/MISP/misp-galaxy/pull/1343) | Lumma Stealer attributed to the wrong Microsoft threat actor group |
| [TheHive-Project/Cortex-Analyzers #1562](https://github.com/TheHive-Project/Cortex-Analyzers/pull/1562) | URLhaus analyzer left malicious URLs, domains and IPs without a summary tag |
| [demisto/content #46785](https://github.com/demisto/content/pull/46785) | Cortex XSOAR: Microsoft Sentinel indicator query ignored the expiry and IP filters |
| [Velocidex/velociraptor #5179](https://github.com/Velocidex/velociraptor/pull/5179) | Scheduled-task action whitelist matched the task name |
| [maester365/maester #2863](https://github.com/maester365/maester/pull/2863) | CISA MS.EXO.6.1 failed tenants sharing contacts with named domains |
| [osquery/osquery #9362](https://github.com/osquery/osquery/pull/9362) | `kva_speculative_info` column always empty on Windows |
| [jertel/elastalert2 #1785](https://github.com/jertel/elastalert2/pull/1785) | Spike rules that never fired on nested fields |
| [RyanDFIR/hindsight #413](https://github.com/RyanDFIR/hindsight/pull/413) | Chrome downloads forced to Google Drive/OneDrive decoded as unknown |
| [splunk/security_content #4462](https://github.com/splunk/security_content/pull/4462) | Failed-MFA detection evaluated over 60 min instead of 10 |
| [Yamato-Security/hayabusa #1971](https://github.com/Yamato-Security/hayabusa/pull/1971) | `Data[n]` index past the 127th array element |
| [Yamato-Security/hayabusa-rules #1128](https://github.com/Yamato-Security/hayabusa-rules/pull/1128) | Details output of three Sysmon rules and event 1102 |
| [EricZimmerman/evtx #279](https://github.com/EricZimmerman/evtx/pull/279) | Empty columns in Kernel-PnP 400/410 and Sysmon 10 maps |
| [fleetdm/fleet #60136](https://github.com/fleetdm/fleet/pull/60136) | Two inverted CIS Windows Firewall policy checks |
| [wagga40/Zircolite #193](https://github.com/wagga40/Zircolite/pull/193) | ECS fields overwritten, so Sigma rules missed events |
| [Yamato-Security/hayabusa #1967](https://github.com/Yamato-Security/hayabusa/pull/1967) | Wrong uptime days in computer-metrics |
| [Yamato-Security/hayabusa-rules #1124](https://github.com/Yamato-Security/hayabusa-rules/pull/1124) | 4674 service access rights shown as privileges |
| [Yamato-Security/hayabusa-rules #1123](https://github.com/Yamato-Security/hayabusa-rules/pull/1123) | PowerShell 7 channel and RDS Gateway abbreviations |
| [Yamato-Security/hayabusa-rules #1127](https://github.com/Yamato-Security/hayabusa-rules/pull/1127) | Windows 10/11 build table |
| [EricZimmerman/evtx #278](https://github.com/EricZimmerman/evtx/pull/278) | Field paths in Security 4713, 4743 and 4776 maps |
| [EricZimmerman/evtx #277](https://github.com/EricZimmerman/evtx/pull/277) | Ntfs 55 map that never applied |
| [ForensicArtifacts/artifacts #688](https://github.com/ForensicArtifacts/artifacts/pull/688) | PowerShell 7 event log path |
| [MISP/misp-objects #614](https://github.com/MISP/misp-objects/pull/614) | Source IP typed as destination in network-traffic |
| [MISP/misp-objects #615](https://github.com/MISP/misp-objects/pull/615) | Categories MISP rejected for the attribute type |
| [kubescape/regolibrary #1000](https://github.com/kubescape/regolibrary/pull/1000) | Control C-0257 could never fail |
| [Bert-JanP/Hunting-Queries-Detection-Rules #65](https://github.com/Bert-JanP/Hunting-Queries-Detection-Rules/pull/65) | Four KQL queries that failed to run |

Each fix includes a reproduction and the primary source. Prepared with AI assistance (Claude Code), disclosed in every PR.
