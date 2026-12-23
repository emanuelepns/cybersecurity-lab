# Incident report Remcos RAT 
The investigation of the network traffic captured on 6 August 2026, provides strong evidence of compromise of a machine following the download of a malicious file.

The infection started from an unsuspecting link sent via email, which redirected to the initial malicious file download. Once executed, the software exfiltrated some "check-in" information (like hostname, OS, etc.), then downloaded an additional components (in the form of a DLL) to exfiltrate passwords and auth tokens. 

Successive network activity shows the establishment of a Command and Control (C2) channel, which is used to periodically send information about the active window and idle counts.

## Affected machine

| Parameter    | Value                                       |
| ------------ | ------------------------------------------- |
| IP address   | `10.8.6.101`                                |
| MAC address  | `00:08:02:1c:47:ae`                         |
| Hostname     | `DESKTOP-6XHCAG4`                           |
| User account | `mark`                                      |
| Location     | `US`                                        |
| OS           | `Windows 11 Enterprise`                     |
| RAM          | `16 GB`                                     |
| CPU          | `Intel(R) Core(TM) i5-10200H CPU @ 2.40GHz` |
## Timeline reconstruction
### Initial file download

| Time                    | Event                                                                                                                                                                            |
| ----------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 04:32:57.9              | DNS resolution and TLS connection to `accounts.google.com` (`142.250.113.84`)                                                                                                    |
| 04:32:58.4              | DNS resolution and TLS connection to `motionboxstudio.us` (`45.131.64.6`), redirect from previous website.                                                                       |
| 04:32:59.3 - 04:33:00.1 | DNS resolution and TLS connection to `beeflex.online` (`104.21.27.231`), possible redirect from previous website. Incoming traffic of 1.13 MB suggests initial malware download. |
### Post infection

| Time                  | Event                                                                                                                           |
| --------------------- | ------------------------------------------------------------------------------------------------------------------------------- |
| 04:01:40.3            | DNS resolution and TCP connection to `onboard.radiantfluxstudio.com` (`185.14.92.102`)                                          |
| 04:01:40.6            | Victim sends its check-in (first connection from port `58536`)                                                                  |
| 04:01:41.8            | Server sends instructions to load a plugin; a second connection is opened (from port `58537`) and a malicious DLL is downloaded |
| 04:01:43.3            | The credentials stolen by the plugin are uploaded and the second connection closes                                              |
| 04:01:59.7-04:32:00.2 | Periodic keepalive every 30 seconds that sends active window name and idle time on the first connection                         |
> NOTE: the timestamps between initial file download and post infection are "inverted": probably the incident was reconstructed in reverse order afterwards.

## Infection related infrastructure

| Endpoint              | Protocol | Role                                      | Notes                                                                                                                                  |
| --------------------- | -------- | ----------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------- |
| `45.131.64.6:443`     | TLS      | Initial delivery                          | Possibly redirects to the malware distribution website                                                                                 |
| `104.21.27.231:443`   | TLS      | Initial delivery and malware distribution | 1.13 MB of incoming data, possible download of the malware                                                                             |
| `185.14.92.102:443`   | TCP      | C2C                                       | Infection-related endpoint associated with initial victim check-in, periodic keepalive, additional file delivery and data exfiltration |

## Indicators of Compromise (IoCs)
**Suspicious domains:**
- `motionboxstudio.us`
- `beeflex.online`
- `onboard.radiantfluxstudio.com`

**Infection-related network endpoints:**
- `185.14.92.102:443`

**Malicious file indicators**

| Resource                                                            | Notes                             |
| ------------------------------------------------------------------- | --------------------------------- |
| `C:\Windows\Microsoft.NET\Framework\v4.0.30319\aspnet_compiler.exe` | Malware abused legitimate process |
| `C:\ProgramData\remcos\logs.dat`                                    | Keylog file                       |
| `PassRecovery32.dll`                                                | Malware plugin                    |

## Conclusions
The analysis of this incident was based only on the collected `pcap` files, and what we could recover from them. Evidence of compromise on the machine was found. The investigation should not be considered exhaustive, as the findings reflect the available telemetry, the analysis techniques employed, and the investigative hypotheses explored.

Moreover, the post infection investigation was possible because the malware used a unencrypted communication to the C2 server, which allowed to discover the malware type and how it worked. The actual malware file analysis wasn't covered, some information is available in the notes of the `pcap` [source](https://malware-traffic-analysis.net/2026/08/06/index.html). 

Another facilitating factor for the investigation was that the observed traffic was already "filtered", so all the packets belonged to the infected machine and to the malware itself. In a real-world environment traffic would be noisier and the consequent analysis more difficult to accomplish. 

In conclusion, this investigation was more like a guided exercise, as some background information was available and the example provided by the professor was followed.

---
[Emanuele Pines](https://mnlpns.it) - Cybersecurity Lab Course - A.Y. 2026/2027 - University Of Trieste




