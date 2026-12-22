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
<em>infected_20260806</em>
</details>

## Tools
- Wireshark ([web](https://www.wireshark.org/))
- Zeek ([web](https://zeek.org/))

# Setup
The lab will be executed on a machine using Fedora 44, so the only thing to do is to install the required tools using the provided package manager:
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

The links that led to the malware download:
> 1) https://accounts.google.com/o/oauth2/v2/auth?response_type=code&client_id=279464668778-lotj7762bff6gui0ld00f3l4vhrnruse.apps.googleusercontent.com&redirect_uri=https://motionboxstudio.us/auth/google/callback&scope=openid%20email%20profile&access_type=online&prompt=none
> 2) https://motionboxstudio.us/auth/google/callback?error_subtype=access_denied&error=interaction_required
> 3) https://beeflex.online/documents/purchasing/invoice/PO-MQ22-141701.rar

## Packet capture statistics
We can start taking a general look at the packets using Wireshark.
There are two captures:
- one for the initial phase where the user downloaded the malware
- one for the post-infection phase

The first one contains 1022 packets captured in 2 seconds, for a total of around 1200 kB. We can see some DNS packets, and then mostly TCP traffic that reassembles in TLS PDUs, so the traffic is encrypted.

The second one contains 619 packets captured in a 30 minute window, with a total of around 530 kB exchanged. Taking a quick look at the data we can see that the traffic seems encrypted as well (SSLv2), apart from the first DNS query-response pair. Moreover, there is an interesting pattern in time: after an initial continuous transmission that lasts for almost 4 seconds, the following traffic is bursty, with some transmissions every 30 seconds, this may be a symptom of infection. 

## Transaction data
We now move into analyzing the captures using Zeek, which transforms the PCAP files into transaction data, i.e. files containing a structured description of network connections and different layer activity.

Start by creating and opening in the terminal a folder to put the output, then execute Zeek:
```sh
cd analysis
mkdir output
cd output
mkdir initial-file-download
cd initial-file-download
zeek -C -r ../../pcaps/2026-08-06-example-of-initial-file-download.pcap 
```
We can do the same for the second file, in a different output folder:
```sh
cd output
mkdir post-infection
cd post-infection
zeek -C -r ../../pcaps/2026-08-06-example-of-Remcos-RAT-post-infection-traffic.pcap 
```

Now we have two output subfolders, one per PCAP, that contain different `.log` files. Let's analyze them using `zeek-cut`.

## File download inspection
We can start by looking at the first PCAP to identify how the malware was downloaded. 
Move into the first output folder and play with `zeek-cut`.

```sh
zeek-cut uid < conn.log | wc -l
zeek-cut -d ts < conn.log | sort
```
<details>
<summary><strong>Output</strong></summary>
<pre><code class="language-text">6
2026-08-06T04:32:57+0200
2026-08-06T04:32:57+0200
2026-08-06T04:32:58+0200
2026-08-06T04:32:58+0200
2026-08-06T04:32:59+0200
2026-08-06T04:32:59+0200</code></pre>
</details>

```sh
zeek-cut service < conn.log | sort | uniq -c | sort -rn
zeek-cut id.orig_h < conn.log | sort | uniq -c | sort -rn

```
<details>
<summary><strong>Output</strong></summary>
<pre><code class="language-text">3 ssl
3 dns
6 10.8.6.101
</code></pre>
</details>

```sh
zeek-cut id.resp_h < conn.log | sort | uniq -c | sort -rn 
```
<details>
<summary><strong>Output</strong></summary>
<pre><code class="language-text">3 10.8.6.1
1 45.131.64.6
1 142.250.113.84
1 104.21.27.231</code></pre>
</details>

We can observe that 6 connections were identified, in a time window of about 3 seconds. There are 3 DNS queries, and 3 encrypted SSL connections. All of them originate from a single local IP address, i.e. the machine of the user that will be infected. The responses instead come from 3 different public IPs and from the local DNS.

```sh
zeek-cut -m -d ts id.orig_h query qtype_name rcode_name answers < dns.log
```
From the DNS log we found out the following 3 queries:

| Type | Name                | Response                      |
| ---- | ------------------- | ----------------------------- |
| A    | accounts.google.com | 142.250.113.84                |
| A    | motionboxstudio.us  | 45.131.64.6                   |
| A    | beeflex.online      | 104.21.27.231, 172.67.169.207 |
These correspond to the IPs shown by Zeek, and also to the link followed through the email.
A lookup on VirusTotal of the last two domains (the first is a legit Google one) gives only one negative flag to the first one, so they actually appear mostly clean from this perspective:
- https://www.virustotal.com/gui/domain/motionboxstudio.us
- https://www.virustotal.com/gui/domain/beeflex.online

We can take a comprehensive look at the connections, to understand better what's going on.
```sh
zeek-cut -d ts uid id.orig_h id.resp_h id.resp_p proto service orig_bytes resp_bytes duration < conn.log
```
<details>
<summary><strong>Output</strong></summary>
<pre><code class="language-text">2026-08-06T04:32:57+0200	CgdGbw32BN05wgDSs8	10.8.6.101	10.8.6.1	53	udp	dns	37	53	0.026326
2026-08-06T04:32:58+0200	CkJtdpzDRHDssCh3c	10.8.6.101	10.8.6.1	53	udp	dns	36	52	0.094589
2026-08-06T04:32:59+0200	CvHEQe2dOBT8R0uNf3	10.8.6.101	10.8.6.1	53	udp	dns	32	64	0.067008
2026-08-06T04:32:59+0200	CvmI7x2pRlAVWZJwBj	10.8.6.101	104.21.27.231	443	tcp	ssl	1012	1130515	0.793409
2026-08-06T04:32:57+0200	CXt82F2t6NT7iGG2mk	10.8.6.101	142.250.113.84	443	tcp	ssl	1216	4852	2.176686
2026-08-06T04:32:58+0200	CwRzG434Z6wPMYMsIc	10.8.6.101	45.131.64.6	443	tcp	ssl	1048	5710	1.801242
</code></pre>
</details>

Using the unique UID that Zeek assigns to every connection we can correlate the different layers, for example:
```sh
grep CXt82F2t6NT7iGG2mk *.log
```
The output can be seen in the following screenshot.
![](attachments/Pasted%20image%2020261222103927.png)
We see that all the connections (apart from the DNS ones) are TLS encrypted, and the certificates are all issued for the correct SNIs. Due to encryption **we can't confirm what happened**, but we can make some hypotheses: 
- Looking at timestamps and known URLs, the chain of links followed started from a real Google authentication, that redirected to `motionboxstudio.us` that then probably redirected again to `beeflex.online`
- The last connection to the IP `104.21.27.231` (`beeflex.online`) has a response payload bigger than the others (around 1.13 MB) this is consistent with the possible download of a malicious file.

## Post infection investigation
Moving to the second PCAP we want to look for any sign of network traffic that could be generated by a C2 channel. Change the directory to the second output folder and use `zeek-cut` again to analyze the data as before.

```sh
zeek-cut uid < conn.log | wc -l
zeek-cut -d ts < conn.log | sort
```
<details>
<summary><strong>Output</strong></summary>
<pre><code class="language-text">3
2026-08-06T04:01:40+0200
2026-08-06T04:01:40+0200
2026-08-06T04:01:41+0200</code></pre>
</details>

```sh
zeek-cut service < conn.log | sort | uniq -c | sort -rn
zeek-cut id.orig_h < conn.log | sort | uniq -c | sort -rn

```
<details>
<summary><strong>Output</strong></summary>
<pre><code class="language-text">2 -
1 dns
3 10.8.6.101
</code></pre>
</details>

```sh
zeek-cut id.resp_h < conn.log | sort | uniq -c | sort -rn 
```
<details>
<summary><strong>Output</strong></summary>
<pre><code class="language-text">2 185.14.92.102
1 10.8.6.1</code></pre>
</details>

In this PCAP we can find 3 connections, starting one after the other in about 2 seconds. The only protocol that Zeek identified was one DNS connection, strange as Wireshark showed SSL. The originator of the connections is always the same IP address as before. 

```sh
zeek-cut -m -d ts id.orig_h query qtype_name rcode_name answers < dns.log
```
The single DNS query is the following:

| Type | Name                          | Response      |
| ---- | ----------------------------- | ------------- |
| A    | onboard.radiantfluxstudio.com | 185.14.92.102 |
This IP corresponds to the one reported as responder in Zeek logs. Putting the domain on VirusTotal gives 17 vendors reporting it as malicious:
- https://www.virustotal.com/gui/url/2a56df7f4a4794ade8dca157d6bc39e3e8152f1e65d527ef218b906daa6f6d1e
This is the candidate C2 for our malware.

We can try now to correlate logs of the two connections that have an unknown protocol, using the UID and `grep` as before, look at the screenshot. 
![](attachments/Pasted%20image%2020261222120620.png)
We can see that there is a _violation_ in the protocol of the two suspicious connections. In particular, port 443 is used, but the TLS version is reported as invalid. This explains why on Wireshark we saw that traffic as SSL, but in fact may be that the malware is only trying to hide its C2, and make it appear as "normal encrypted traffic".

We already observed the particular pattern in the last connection: from around 19 seconds, there is a repetitive pattern every 30 seconds, that seems like a "keep alive" for the connection between the malware and its server.
![](attachments/Pasted%20image%2020261222121959.png)

If we look at the payload, scrolling through the packets, we can see that some text is in clear. For example from packet number 6 we can find out that the following things were exfiltrated:
- Host `DESKTOP-6XHCAG4`
- User `mark`
- OS `Windows 11 Enterprise`
- [...]

<details>
<summary><strong>Packet 6 ASCII Payload</strong></summary>
<pre><code class="language-text"> *GE%@[
e\f)w/{P+$KRemoteHost||DESKTOP-6XHCAG4/mark||US||Windows 11 Enterprise (64 bit)||||17178800128||7.2.5 Pro||C:\ProgramData\remcos\logs.dat||C:\Windows\Microsoft.NET\Framework\v4.0.30319\aspnet_compiler.exe||||Downloads - File Explorer||1||8922||358484||0||onboard.radiantfluxstudio.com||Rmc-BQDHYQ||0||C:\Windows\Microsoft.NET\Framework\v4.0.30319\aspnet_compiler.exe||Intel(R) Core(TM) i5-10200H CPU @ 2.40GHz||Exe||||sj||||C~||32
</code></pre>
</details>

At this point we can confirm that we found the C2 channel, and that the content is not encrypted with SSL at all, but maybe obfuscated. To analyze it we would need to understand how this malware works, but it's out of the scope of this lab. However, as we have access to powerful AI tools, it may be interesting to see what we can extract from the PCAP itself.

## Malware analysis
To analyze packet content we decided to proceed using AI tools, because our trials using [CyberChef](https://gchq.github.io/CyberChef/) were mostly unsuccessful. We exported everything that was produced in the folder [malware analysis](./analysis/malware). 
We used two different models:
- Gemini Helium ([chat](./analysis/malware/GEMINI-Helium_Remcos-RAT-Analysis_export.md))
- Claude Sonnet 5.6 ([chat](./analysis/malware/CLAUDE-Sonnet_SOC-analysis-of-C2-data-exfiltration_export.md))
We gave both the same prompt and the renamed (to avoid biases) post-infection PCAP:

> You work as an analyst at a Security Operations Center (SOC). Someone contacts your team to report that he has downloaded a suspicious file from a link recevied via email. You find attached the .pcap file of the network traffic after the probable infection. You can see clearly that there is a C2 connection that exfiltrates some data. Analyze the traffic and packets payload to find out what data was exfiltred, and understand how the malware works. Produce a comprehensive report about your findings.

Both models produced almost the same findings (you can take a look in the malware analysis folder). We can summarize them.

The malware is a **Remcos RAT** and it exfiltrated lots of data through the channel identified before, for example:
- Host information
	- Hostname: `DESKTOP-6XHCAG4`
	- User: `mark`
	- Location: `US`
	- OS: `Windows 11 Enterprise`
	- RAM: `17178800128` (~16 GB)
	- CPU: `Intel(R) Core(TM) i5-10200H CPU @ 2.40GHz`
- Active surveillance (every 30 seconds)
	- Active window title
	- Idle counts

It also downloaded a plugin (an obfuscated DLL) for password stealing, exfiltrating all Edge saved passwords and Gmail access token.

You can read the attachments to get a full view about what the malware does, how commands are encoded and the target paths.

---
[Emanuele Pines](https://mnlpns.it) - Cybersecurity Lab Course - A.Y. 2026/2027 - University Of Trieste




