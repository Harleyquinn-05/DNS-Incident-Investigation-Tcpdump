# DNS Incident Investigation Using tcpdump

## Project Overview

This project focuses on analyzing DNS and ICMP network traffic to investigate a website accessibility issue. The investigation uses tcpdump log data from a simulated cybersecurity incident to identify the affected network protocols, understand the error messages, and determine possible causes.

**Project Type:** Network Traffic Analysis / SOC Investigation  
**Tools:** tcpdump, Network Protocol Analysis  
**Protocols:** DNS, UDP, ICMP  
**Focus:** DNS troubleshooting and incident reporting

## 1. Incident Scenario

Users reported that they were unable to access `www.yummyrecipesforme.com`. When attempting to visit the website, they received a "destination port unreachable" error.

A network traffic capture was performed using tcpdump to investigate the issue.

## 2. Investigation Findings

The packet logs revealed:

- The client computer (192.51.100.15) sent DNS queries to the DNS server (203.0.113.2).
- DNS queries were transmitted using UDP.
- The requests attempted to reach DNS service on port 53.
- The DNS server returned ICMP destination-unreachable messages.
- The specific error was `udp port 53 unreachable`.
- The same issue occurred repeatedly during the capture.

## 3. Protocol Analysis

| Protocol | Role in the incident |
|---|---|
| DNS | Resolves the website domain into an IP address |
| UDP | Transports DNS queries |
| ICMP | Reports the destination port unreachable error |

**Affected service:** DNS  
**Affected port:** UDP 53

## 4. Possible Root Causes

The investigation identified several possibilities:

1. DNS service failure or misconfiguration.
2. Firewall rules blocking traffic to UDP port 53.
3. A possible Denial of Service (DoS) attack affecting DNS availability.

These are suspected causes, not confirmed findings.

## 5. Recommended Investigation Steps

- Verify whether the DNS server is operational.
- Check whether a service is listening on port 53.
- Review firewall rules and network access control configurations.
- Examine DNS server logs for unusual traffic patterns.
- Investigate possible DoS activity.
- Test DNS resolution after troubleshooting.

## 6. Key Learning Outcomes

- Understanding DNS resolution and UDP port 53.
- Identifying ICMP destination-unreachable messages.
- Reading and interpreting tcpdump output.
- Identifying network communication failures.
- Documenting technical findings in a cybersecurity incident report.
- Distinguishing confirmed evidence from suspected root causes.

## 7. Project Scope

This is a course-based simulated incident investigation using provided network traffic logs. The findings demonstrate fundamental network analysis and SOC investigation skills. No live production network was accessed.

Suggested topics: cybersecurity, soc-analysis, network-traffic-analysis, tcpdump, dns, icmp, incident-response
