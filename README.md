# Home Network Attack Surface Audit

## Objective
Assess and reduce the external attack surface of a small network by identifying
unnecessary exposed services and validating firewall effectiveness.

## Environment
- Consumer-grade router (ISP-managed)
- Stateful firewall enabled (default deny inbound)
- IPv4 and IPv6 enabled

## Tools
- Nmap
- Router firewall and port forwarding configuration
- Manual configuration review

## Methodology
1. Reviewed firewall posture and global security settings
2. Enumerated inbound exception rules (port forwarding, remote admin, ICMP)
3. Performed external service discovery using Nmap
4. Correlated scan results with router configuration
5. Removed unnecessary inbound rules
6. Re-ran scans to validate remediation

## Findings
- Multiple legacy services exposed via port forwarding (FTP, Telnet, SMTP, SNMP)
- Firewall default policy was undermined by explicit inbound exceptions
- WAN ICMP and remote administration increased attack surface

## Remediation
- Removed all unused port forwarding rules
- Disabled WAN ICMP echo requests
- Disabled remote administration
- Verified firmware update posture

## Outcome
- Eliminated all externally reachable services
- Restored default-deny inbound firewall behavior
- Reduced external attack surface to zero

## Key Takeaway
Firewall defaults are only effective when exception rules are understood,
documented, and intentionally applied.
