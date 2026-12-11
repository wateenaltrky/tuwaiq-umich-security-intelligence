# Cybersecurity and Internet-Facing Attack Surface Assessment

## 1. Objective

The objective was to assess broad, publicly visible internet-facing indicators using passive OSINT and identify areas for authorized validation. The project did not conduct an active security test.

## 2. Research Scope

The original research considered public network footprint indicators, indexed host information, certificate transparency records, DNS information, externally visible services, email security configuration, web security headers, look-alike domains, and public threat-intelligence information.

## 3. Network Footprint

The original report estimated approximately 830,000 public IPv4 addresses associated with the university. It also recorded 908 organization-level Shodan results, 126 unique names from certificate logs, and 635 hostnames from DNS-based sources. These are third-party indexed observations from the report's research period. They are not a verified complete asset inventory, and ownership or current status was not established for every item.

## 4. Exposed Services

The report described publicly indexed management and monitoring services. If not appropriately restricted, such services may increase exposure. This repository omits hostnames, IP addresses, endpoints, and detailed targeting information.

Authorized owners can validate asset attribution, restrict access to management interfaces, require strong authentication, monitor external exposure, and maintain secure software lifecycles. Tool indexing alone does not establish that a service remains online or is vulnerable.

## 5. Email Security

The report recorded valid SPF and a DMARC policy in monitoring mode. Monitoring can provide visibility, but does not request the same handling as quarantine or rejection. Spoofing risk depends on SPF and DKIM alignment, legitimate sending sources, and operational configuration. A measured enforcement plan should use DMARC reports, correct sending-source records, and staged policy changes.

## 6. Web Security

The original report recorded a B grade from a public security-header assessment. This historical third-party score is not a full audit. Content Security Policy can limit certain script-injection impacts; HTTP Strict Transport Security encourages HTTPS use; secure cookie attributes help protect session cookies; and HTTPS enforcement protects traffic in transit. Implementations should be tested for compatibility and reviewed by authorized maintainers.

## 7. Look-Alike Domains

Similar domains can be used for impersonation or phishing. The report considered this risk, but this repository does not publish potentially sensitive look-alike domains. Organizations can monitor domain registrations and public reports, validate suspected impersonation, and use established abuse-reporting channels.

## 8. Credential Exposure and Threat Intelligence

A third-party intelligence source was reported to have returned credential-exposure observations. Those figures and records were not independently verified and are not reproduced here. Credential theft can enable account takeover, especially when passwords are reused or authentication controls are weak. Priorities include identity security, phishing-resistant MFA, rapid credential response, and privacy-conscious credential monitoring. No usernames, credentials, account details, or leaked records are published.

## 9. Threat Activity Research

The report discussed public reporting about phishing targeting university users, reporting involving researchers and academics, a previously documented network incident, and publicly reported software vulnerabilities. These are distinct observations with different scopes and evidentiary value. They do not prove that a current attacker is planning an attack against the university. The project found no direct evidence of a specific planned attack against the university's network.

## 10. Limitations

Research was passive only. There was no active scanning, exploitation, authentication attempt, or unauthorized system access. The team did not confirm that every indexed system remained online, verify all observations with owners, or establish a complete asset inventory. Findings are historical, third-party dependent, and subject to false positives and change. See [Scope and Limitations](../docs/scope-and-limitations.md).
