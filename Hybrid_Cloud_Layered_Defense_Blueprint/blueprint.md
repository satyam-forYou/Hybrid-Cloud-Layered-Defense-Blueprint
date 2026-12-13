# Layered Defense Blueprint for Hybrid Cloud Networks

## 1. Objective and scope
This blueprint protects a simulated enterprise that operates an on-premises data centre and a cloud VPC. It uses layered controls at the internet edge, DMZ, internal network, and cloud boundary. The design assumes a business web application, employee endpoints, directory services, application servers, databases, and cloud workloads.

**Security goals:** limit exposure, segment trust zones, detect lateral movement, prevent malware execution, protect data in transit and at rest, and maintain auditable security events.

## 2. Proposed network architecture

### Trust zones
1. **Internet / untrusted:** external users and potential attackers.
2. **Perimeter:** edge router and next-generation firewall (NGFW).
3. **DMZ:** reverse proxy / web application firewall (WAF), public web tier, and mail gateway. No direct route from the Internet to internal databases.
4. **On-premises internal zones:** separate user, application, database, and management subnets. Inter-subnet traffic passes through an internal segmentation firewall.
5. **Hybrid connection:** site-to-site IPsec VPN or dedicated private link. Use route filters, strong authentication, and encryption.
6. **Cloud VPC:** public ingress subnet for a load balancer/WAF; private application subnet; isolated data subnet; and a management/inspection subnet. Security groups and network ACLs provide workload-level controls.

### Example addressing plan
| Zone | Example CIDR | Purpose |
|---|---:|---|
| DMZ | 172.16.10.0/24 | Reverse proxy, WAF, mail relay |
| User LAN | 10.10.10.0/24 | Employee devices |
| App subnet | 10.10.20.0/24 | Internal application services |
| Database subnet | 10.10.30.0/24 | Databases; no direct Internet route |
| Management subnet | 10.10.40.0/24 | Bastion, monitoring, admin tools |
| Cloud public ingress | 10.20.10.0/24 | Cloud load balancer only |
| Cloud private app | 10.20.20.0/24 | Private application workloads |
| Cloud data | 10.20.30.0/24 | Managed database / data services |

These are documentation-only example ranges. Confirm that they do not overlap with existing enterprise or VPN networks before deployment.

### Topology diagram
The editable `network_topology.drawio` file and `network_topology.svg` show the Internet edge, DMZ, segmented on-premises subnets, encrypted hybrid link, and cloud VPC. The drawing is a logical design, not a live network configuration.

## 3. Firewall strategy and boundary rules

**Default policy:** deny inbound and inter-zone traffic unless a documented business requirement allows it. Use stateful inspection so return traffic is allowed only for established sessions. Apply application-layer inspection (WAF/NGFW) to HTTP(S), DNS, SMTP, and administrative protocols where supported. Log allowed security-sensitive flows and all denied boundary flows; send logs to a central SIEM.

| Boundary | Permit (minimum required) | Deny / restrictions | Inspection and logging |
|---|---|---|---|
| Internet → DMZ | TCP 443 to public WAF/reverse proxy; TCP 25 only to mail gateway if mail is hosted | All other inbound ports; no Internet-to-internal route | Stateful NGFW; WAF rules, TLS inspection where legally/policy permitted; log requests and blocks |
| DMZ → On-prem app | Proxy-to-app TCP 8443 only from named proxy addresses | DMZ-to-user, DMZ-to-database, and DMZ-to-management | Stateful allow-list; application protocol validation; log every session |
| User → App | Required application ports, e.g. TCP 443 to approved app services | Direct user-to-database and user-to-management access | Internal segmentation firewall; identity-aware policy; log denies and privileged access |
| App → Database | App service identity to database TCP 5432 (example PostgreSQL) | All other sources; no database Internet egress except approved update/proxy path | Stateful inspection; database protocol / destination allow-list; audit database access |
| On-prem → Cloud | Encrypted IPsec/private-link traffic only between approved CIDRs and service ports | Broad any-to-any routing; direct public database access | VPN termination firewall; route filtering; flow logs; IDS monitoring |
| Cloud ingress → Cloud app | Load balancer to private app TCP 8443 | Direct public access to private app/data subnets | Cloud WAF, security groups, network ACLs, flow logs |
| Cloud app → Cloud data | App security group to database port only | Public ingress to data subnet; unrestricted east-west traffic | Stateful security groups; database audit logs |
| Admin → Management | MFA-protected VPN/bastion; SSH/RDP only from hardened admin endpoints | Direct admin access from Internet or user LAN | MFA, just-in-time access, session recording, privileged-access logs |

**Operational rules:** review rules quarterly and after major changes; attach an owner and expiry to temporary rules; remove shadowed/unused rules; use separate policies for production and test; protect firewall management interfaces on the management subnet only.

## 4. IDS/IPS deployment

Use a **hybrid NIDS + HIDS approach**:

- **Network IDS/IPS (NIDS/NIPS):** place an inline NIPS at the Internet edge for exploit, command-and-control, and known malicious traffic blocking. Add passive sensors on a TAP/SPAN feed at the DMZ-to-internal boundary and on the hybrid VPN/cloud traffic inspection point. These positions expose traffic crossing trust boundaries and help identify scanning, policy violations, and lateral movement.
- **Host IDS/EDR (HIDS):** install endpoint detection and response agents on employee endpoints, DMZ servers, application servers, database hosts, bastions, and cloud virtual machines. Monitor process creation, persistence changes, suspicious scripts, file integrity, privilege escalation, and unusual outbound connections.
- **Cloud telemetry:** enable VPC flow logs, cloud threat detection, workload protection, audit logs, and managed database audit events. Send alerts to the SIEM.
- **Tuning and response:** baseline normal traffic; tune signatures to reduce false positives; prioritize alerts by asset criticality; isolate compromised endpoints through EDR; block confirmed malicious indicators at NGFW/WAF; preserve evidence and follow incident response procedures.

NIDS sees network patterns but may not inspect encrypted payloads. HIDS/EDR provides endpoint process context and visibility into activity after TLS decryption. Both are therefore required.

## 5. Malware defense strategy

### Endpoint protection
- Deploy centrally managed EDR/next-generation anti-malware on laptops, servers, and cloud workloads.
- Enable real-time scanning, exploit protection, behavioral detection, tamper protection, and automatic isolation.
- Patch operating systems, browsers, office software, and exposed services promptly; remove unsupported software.
- Enforce least privilege, application allow-listing for sensitive servers, and controlled PowerShell/script execution.
- Maintain offline or immutable backups and test restoration.

### Email and web filtering
- Route inbound email through a secure email gateway.
- Check sender reputation, SPF, DKIM, and DMARC; scan attachments and URLs; rewrite or time-of-click inspect links.
- Quarantine executable and high-risk attachment types; detonate suspicious attachments in an isolated sandbox.
- Block known phishing domains and newly registered/high-risk domains using DNS/web filtering.
- Provide a user reporting channel and short phishing-awareness training.

### Sandboxing and zero-day response
- Detonate suspicious files and URLs in an isolated, disposable sandbox with no access to production credentials or internal networks.
- Observe process behavior, file/registry changes, network callbacks, macros, scripts, and exploit indicators.
- Use behavioral indicators and reputation to quarantine or block the sample; submit confirmed samples/indicators to EDR, email gateway, DNS filtering, and SIEM controls.
- For unknown or evasive threats, combine sandboxing with EDR behavior analytics, application control, rapid isolation, and threat-hunting. Sandboxing reduces risk but cannot guarantee detection of every zero-day.

## 6. Identity, data, and monitoring controls
- Require MFA for administrators, remote access, cloud consoles, and sensitive applications.
- Use role-based access control and separate human admin accounts from everyday accounts.
- Store secrets in a managed secrets vault; rotate keys and certificates.
- Encrypt data in transit (TLS/IPsec) and at rest; restrict key access.
- Centralize firewall, WAF, VPN, EDR, identity, cloud audit, and database logs in a SIEM; synchronize time; protect logs from alteration.
- Define alert runbooks for ransomware, credential compromise, suspicious egress, and cloud privilege escalation.

## 7. Risk assessment

| Threat | Likelihood | Impact | Risk level | Blueprint mitigation |
|---|---|---|---|---|
| Phishing email delivers credential stealer | High | High | Critical | Secure email gateway, SPF/DKIM/DMARC, URL/attachment analysis, EDR, MFA, user reporting |
| Public web application exploit in DMZ | Medium | High | High | WAF, edge NGFW, reverse proxy isolation, patching, NIPS, application logs |
| Ransomware spreads from user endpoint to servers | Medium | Critical | High | EDR isolation, least privilege, internal segmentation, application control, immutable backups |
| Stolen VPN/admin credentials used to enter cloud | Medium | Critical | High | MFA, bastion/JIT access, least privilege, conditional access, VPN and cloud audit monitoring |
| Lateral movement from DMZ to database | Low–Medium | Critical | High | Deny-by-default DMZ boundary, app-only allow-list, internal NIPS, database subnet isolation |
| Zero-day malware in email attachment | Medium | High | High | Isolated sandbox detonation, behavioral EDR, attachment quarantine, rapid IOC distribution |
| Misconfigured cloud security group exposes database | Medium | Critical | High | Private data subnet, restrictive security groups/NACLs, configuration monitoring, VPC flow logs |

Likelihood and impact are qualitative planning estimates for the simulated environment; validate them against asset value, exposure, and threat intelligence.

## 8. Implementation and validation checklist
1. Create the VLANs/subnets and route tables shown in the diagram; verify CIDR ranges do not overlap.
2. Configure boundary firewalls with deny-by-default policies and the minimum allow rules in Section 3.
3. Enable WAF, cloud security groups/NACLs, VPN encryption, MFA, and centralized logging.
4. Deploy NIPS at the perimeter and passive NIDS sensors at the DMZ/internal and hybrid boundaries.
5. Install EDR/HIDS agents on endpoints and servers; enable cloud workload and audit telemetry.
6. Configure email gateway, DNS/web filtering, and isolated sandbox integration.
7. Validate with authorized, non-destructive checks: confirm only listed ports are reachable; confirm prohibited paths are blocked; verify IDS test alerts using vendor-provided benign test events; confirm EDR isolation workflow in a test endpoint; confirm logs reach the SIEM.
8. Record results, owners, exceptions, and remediation dates before production use.

## 9. Assumptions and limitations
This is a vendor-neutral logical blueprint for an academic simulated enterprise. It is not a ready-to-apply firewall configuration. Ports, CIDRs, cloud services, inspection capabilities, and compliance requirements must be adapted to the selected platform and business application. Do not expose management interfaces or run tests against systems without authorization.
