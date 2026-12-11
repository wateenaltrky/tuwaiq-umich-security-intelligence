# Executive Summary

## Purpose

This collaborative educational assessment was developed during Tuwaiq Academy's Cyber Threat Hunting & Cyber Threat Intelligence program. It used public information to examine the University of Michigan as a case study across reputation and personal information exposure, travel safety, and cybersecurity. It was not commissioned by, endorsed by, or officially affiliated with the University of Michigan.

## Reputation and Information Exposure

The report identified issues that could contribute to negative publicity, including a vendor-related security incident, an earlier university network incident, leadership controversies, and personal information exposure concerns. Public reporting described a May 2026 Canvas/Instructure incident affecting the university through a third-party platform. The report associated the incident with names, email addresses, student IDs, course information, and direct messages; passwords and financial information were not confirmed as exposed in this incident according to the original report. No leaked records or personal identifiers are reproduced here.

Events across different years may increase concern among students, employees, and partners even when they have different causes. Public controversies involving leadership may affect confidence in communications. The appearance of official work email addresses in breach-related information may make phishing more convincing. Home addresses and private phone numbers were not assessed in the original research.

## Travel Safety

The original report compared Chișinău, Moldova; Budapest, Hungary; and Ljubljana, Slovenia. In that historical assessment, Ljubljana was considered the most manageable environment for conference coordination. Budapest offered extensive transportation and accommodation infrastructure alongside common urban risks. Chișinău required more extensive contingency planning due to regional considerations, its recorded Level 2 advisory, and comparatively limited healthcare services. Recorded Level 1 advisories for Budapest and Ljubljana and Level 2 for Chișinău reflect the October 2026 snapshot and are not current travel advice.

## Cybersecurity

Passive research described a large, decentralized public internet footprint. The original report estimated approximately 830,000 public IPv4 addresses associated with the university and recorded 908 organization-level Shodan results, 126 unique names from certificate logs, and 635 hostnames from DNS-based sources. These are third-party indexed observations, not a verified complete asset inventory.

The report described publicly indexed management and monitoring services, potential email-spoofing weaknesses where SPF was valid but DMARC was in monitoring mode, and a historical B grade from a public security-header assessment. A third-party intelligence source reported credential-exposure observations that were not independently verified. No exact hosts, addresses, endpoints, credentials, or targeting details are included here.

Public reporting about phishing aimed at university users, activity involving researchers or academics, a prior network incident, and public software vulnerabilities are distinct categories. The project did **not** establish direct evidence of a specific planned attack against the University of Michigan's network.

## Highest-Level Priorities

- Strengthen identity security, including phishing-resistant multi-factor authentication where appropriate.
- Improve email authentication through aligned SPF and DKIM and a measured path from DMARC monitoring to enforcement.
- Review and restrict externally accessible management and monitoring services.
- Improve asset visibility and ownership verification.
- Strengthen vendor incident response and coordinated communications.
- Improve executive and community phishing awareness.
- Maintain emergency and contingency planning for international travel.

## Confidence and Use

Findings represent a point-in-time assessment based on public sources and third-party observations. They are not confirmation of current vulnerabilities or a substitute for authorized internal assessment. See [methodology](research-methodology.md) and [limitations](scope-and-limitations.md).
