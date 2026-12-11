# Research Report: Common Network Security Threats

## 1. Introduction

Network security is an important part of protecting an organisation's
systems, applications, and data. Organisations depend on networks to
communicate, store information, and provide online services.
Cyberattacks targeting networks can cause service interruptions,
financial losses, data exposure, and reputational damage.

This report examines common network security threats, their working
methods, real-world impact, and mitigation strategies.

## 2. DoS and DDoS Attacks

### 2.1 What are DoS and DDoS attacks?

A Denial of Service (DoS) attack attempts to make a network, website,
or online service unavailable to legitimate users by overwhelming
its resources.

A Distributed Denial of Service (DDoS) attack uses multiple devices
to generate unwanted traffic towards a target. These devices may be
part of a botnet, which makes the attack more difficult to manage.

### 2.2 How do these attacks work?

An attacker sends a large volume of requests or network traffic to
a target server. The server may become overloaded and run out of
available bandwidth, memory, processing capacity, or connections.

As a result, legitimate users may experience slow responses or
may not be able to access the service.

### 2.3 Real-world example

In October 2016, Dyn, a major DNS service provider, experienced a
large DDoS attack. The incident disrupted access to many popular
websites and online services that depended on Dyn's DNS infrastructure.

The Mirai botnet used compromised Internet of Things (IoT) devices
to generate attack traffic.

### 2.4 Business impact

- Website and service downtime.
- Financial and operational losses.
- Reduced customer trust.
- Disruption to employees and business operations.
- Additional recovery and mitigation costs.

### 2.5 Mitigation strategies

1. DDoS protection services: Use specialist services to detect and
   filter malicious traffic.
2. Content Delivery Network (CDN): Distribute website traffic across
   infrastructure to improve availability and absorb traffic surges.
3. Monitoring and response planning: Monitor unusual traffic and
   resource usage, and maintain an incident response plan with
   internet and hosting providers.

### 2.6 References

- CISA – DDoS Quick Guide:
  https://www.cisa.gov/sites/default/files/publications/DDoS%20Quick%20Guide.pdf
- UK National Cyber Security Centre – DoS Guidance:
  https://www.ncsc.gov.uk/collection/denial-service-dos-guidance-collection
- Cloudflare – How the Dyn outage affected Cloudflare:
  https://blog.cloudflare.com/how-the-dyn-outage-affected-cloudflare/


## 3. Man-in-the-Middle (MITM) Attacks

### 3.1 What is a MITM attack?

A Man-in-the-Middle attack occurs when an attacker secretly positions
themselves between two communicating parties and intercepts or
potentially modifies their communication.

The communicating parties may believe they are communicating
directly, while the attacker is monitoring the connection.

### 3.2 How does the attack work?

1. A user connects to a network or online service.
2. An attacker manages to position themselves between the
   communicating parties.
3. Network communication passes through the attacker's system.
4. The attacker may attempt to read or modify unprotected information.
5. The communication may continue without either party noticing.

Common techniques include ARP spoofing, DNS spoofing, and rogue
Wi-Fi access points.

### 3.3 Real-world example

The Superfish incident in 2015 involved software preinstalled on
some Lenovo consumer laptops. Its advertising mechanism installed
a trusted certificate that could enable interception of encrypted
HTTPS connections, creating a serious security weakness.

This incident demonstrated the importance of certificate trust
and secure encryption configuration.

### 3.4 Business impact

- Theft of usernames and passwords.
- Exposure of confidential information.
- Financial fraud.
- Manipulation of communications.
- Loss of customer trust.

### 3.5 Mitigation strategies

1. HTTPS and TLS: Encrypt communications and validate website
   certificates to protect data in transit.
2. Secure Wi-Fi: Use properly configured WPA2 or WPA3 networks.
   Avoid untrusted networks and use a trusted VPN when appropriate.
3. Certificate validation and monitoring: Investigate certificate
   warnings, manage trusted certificates, and monitor unexpected
   certificate changes.



## 4. IP Spoofing

### 4.1 What is IP spoofing?

IP spoofing is a technique in which an attacker falsifies the source
IP address in network packets to make the traffic appear as though
it originated from another device or network.

It can be used to hide the actual source of traffic or to support
other attacks, particularly Denial of Service (DoS) and
Distributed Denial of Service (DDoS) attacks.

### 4.2 How does the attack work?

1. The attacker creates network packets.
2. The attacker changes the source IP address in the packet header.
3. The packets are sent towards the target.
4. The target sees the forged IP address as the apparent sender.

Changing the source IP address does not mean the attacker can
receive replies sent to that forged address.

### 4.3 Real-world example

In February 2018, GitHub experienced a major DDoS attack involving
publicly accessible Memcached servers.

Attackers used IP spoofing to make requests appear as though they
came from GitHub's IP address. The Memcached servers sent their
responses to GitHub, creating a reflection and amplification attack.

GitHub reported that the attack peaked at 1.35 Tbps.

### 4.4 Business impact

- Network and service downtime.
- Increased bandwidth and infrastructure costs.
- Disruption to business operations.
- Difficulty identifying the actual source of malicious traffic.
- Abuse of third-party systems in reflection attacks.

### 4.5 Mitigation strategies

1. Ingress and egress filtering: Network providers should filter
   packets with source addresses that are not valid for the network
   they originate from. IETF BCP 38 recommends ingress filtering.
2. Firewall and router filtering: Configure access control lists
   (ACLs) and source-address validation to reject suspicious or
   invalid traffic.
3. Secure network services: Restrict publicly accessible UDP
   services, disable unnecessary services, and use DDoS protection
   to identify and absorb malicious traffic.

### 4.6 References

- IETF RFC 2827 – Network Ingress Filtering:
  https://datatracker.ietf.org/doc/rfc2827/
- GitHub – February 28th DDoS Incident Report:
  https://github.blog/news-insights/company-news/ddos-incident-report/
- NIST – Advanced DDoS Mitigation Techniques:
  https://www.nist.gov/programs-projects/advanced-ddos-mitigation-techniques


## 5. DNS Poisoning and DNS Spoofing

### 5.1 What is DNS?

DNS stands for Domain Name System. It translates human-readable
domain names into IP addresses so that computers can locate
websites and online services.

DNS acts like an internet phonebook.

### 5.2 What is DNS poisoning?

DNS cache poisoning occurs when an attacker causes a DNS resolver
to store an incorrect DNS record.

As a result, users may be redirected to a fraudulent website
instead of the legitimate website they intended to visit.

### 5.3 How does the attack work?

1. A user attempts to visit a legitimate website.
2. The user's device requests the website's IP address from a
   DNS resolver.
3. An attacker manages to inject a fraudulent DNS response or
   otherwise corrupt the resolver's cache.
4. The resolver returns an incorrect IP address.
5. The user may be redirected to a fake website.

### 5.4 Real-world example

In April 2018, attackers hijacked internet routing associated
with Amazon Route 53, which MyEtherWallet used for DNS hosting.

Users were redirected to a fraudulent website that attempted
to steal cryptocurrency credentials.

This incident demonstrated how DNS and routing weaknesses
can be abused to redirect users.

### 5.5 Business impact

- Redirection to fraudulent websites.
- Theft of login credentials and sensitive information.
- Financial fraud and data theft.
- Loss of customer trust.
- Damage to business reputation.

### 5.6 Mitigation strategies

1. DNSSEC: Use DNS Security Extensions to digitally authenticate
   DNS data and help prevent forged DNS responses.
2. Secure DNS infrastructure: Keep DNS servers updated, restrict
   administrative access, and monitor DNS records.
3. Monitoring and protection: Monitor unexpected DNS changes,
   use trusted DNS resolvers, and investigate unusual
   domain resolutions.

### 5.7 References

- ICANN – DNSSEC:
  https://www.icann.org/resources/pages/dnssec-what-is-it-why-important-2019-03-05-en
- CISA – DNS Infrastructure Tampering:
  https://www.cisa.gov/news-events/alerts/2019/01/10/dns-infrastructure-hijacking-campaign
- Krebs on Security – MyEtherWallet DNS Hijacking:
  https://krebsonsecurity.com/2018/04/myetherwallet-users-robbed-by-dns-hijacking/




## 6. Comparison of Network Security Threats

| Threat | Attack Vector | Who Is at Risk? | Difficulty to Execute | Ease of Mitigation |
|---|---|---|---|---|
| DoS/DDoS | Flooding a service with excessive traffic | Websites, servers, online businesses | Medium to High | Medium |
| MITM | Intercepting communication between two parties | Users, organisations, public Wi-Fi users | Medium | Medium |
| IP Spoofing | Forging the source IP address in packets | Networks, servers, online services | Medium | Medium |
| DNS Poisoning | Manipulating DNS records or responses | Website visitors, businesses, DNS users | Medium to High | Medium |

*Note: Difficulty and mitigation ratings are general assessments.
Actual difficulty depends on the target environment, attacker
capabilities, and security controls.*

## 7. Conclusion

Network security threats can affect the availability, confidentiality,
and integrity of an organisation's systems and information.

The following are three important takeaways for network administrators:

1. Maintain strong network security controls, including firewalls,
   secure configurations, encryption, and DNS protection.
2. Continuously monitor network traffic and investigate unusual
   activities to identify potential attacks early.
3. Maintain an incident response plan and regularly review security
   controls to reduce the impact of cyberattacks.

Organisations should use a layered security approach instead of
depending on a single security solution.


## 8. References

1. CISA, FBI and MS-ISAC – Understanding and Responding to DDoS Attacks:
   https://www.cisa.gov/sites/default/files/publications/understanding-and-responding-to-ddos-attacks_508c.pdf

2. UK National Cyber Security Centre – Denial of Service Guidance:
   https://www.ncsc.gov.uk/collection/denial-service-dos-guidance-collection

3. GitHub – February 28th DDoS Incident Report:
   https://github.blog/news-insights/company-news/ddos-incident-report/

4. IETF RFC 2827 – Network Ingress Filtering:
   https://datatracker.ietf.org/doc/rfc2827/

5. CISA – Mitigate DNS Infrastructure Tampering:
   https://www.cisa.gov/sites/default/files/publications/CISAInsights-Cyber-MitigateDNSInfrastructureTampering_S508C.pdf

6. Canadian Centre for Cyber Security – DNS Tampering:
   https://www.cyber.gc.ca/en/guidance/domain-name-system-dns-tampering-itsap40021

7. Cloudflare – How the Dyn Outage Affected Cloudflare:
   https://blog.cloudflare.com/how-the-dyn-outage-affected-cloudflare/
