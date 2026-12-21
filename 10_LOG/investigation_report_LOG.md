# Log analysis
The objective of this lab is to perform network analysis of a captured PCAP containing some kind of malicious activity.

Requirements for the activity can be found in the [lab PDF](10_3_Log_LAB.pdf).

We will use as guideline the provided examples in the [professor's repo](https://github.com/alerenda/10_NSM).

## Chosen dataset
To perform the activity we chose the following dataset:
- [2026-08-06 - REMCOS RAT (7.2.5 PRO) INFECTION](https://malware-traffic-analysis.net/2026/08/06/index.html)

The PCAP files are also attached to this repo in the [pcaps folder](./analysis/pcaps). To extract them you need the following password: 
<details>
<summary>click to show the password</summary>
infected_20260806
</details>

## Tools
- Wireshark
- Zeek

# Setup
The lab will be executed on a machine using Fedora 44, so the only thing to do is installing the required tools using the provided package manager:
```sh
sudo dnf install wireshark zeek
```

 At this point, we can move to the PCAPs folder and start analyzing them. 

# Incident investigation
## Background
What we know so far on this incident:
> A user received an email containing a link to an invoice but it downloaded a suspicious file instead.

The email information:
> - Received: from host.colocrossing.com (unknown [107.173.19.19]) [info removed]; 
          Thu, 30 Jul 2026 03:13:03 +0000 (UTC)
> - Received: from [104.37.175.115] (unknown [104.37.175.115])
          by host.colocrossing.com [info removed]; Thu, 30 Jul 2026 03:11:45 +0000 (UTC)
> - From: "Susan Liu"<susanliu@beeflex.us>
> - Subject: PO-MQ22-141701
> - Date: 29 Jul 2026 20:11:45 -0700
