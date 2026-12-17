# Phase 1 Penetration Testing Report

## Reconnaissance and Information Gathering

**Assessment date:** 16 December 2026\
**Assessment phase:** Phase 1 of 5 --- Reconnaissance\
**Environment:** Isolated VirtualBox lab (intended configuration)\
**Status:** Completed with verification limitations

---

## 1. Executive Summary

Phase 1 reconnaissance was conducted to identify the lab machines,
determine their IPv4 addressing, discover active hosts on the observed
subnet, and record the Windows target's operating-system build.

The Kali Linux attacker machine was identified at `192.168.56.102/24` on
interface `eth0`. The Windows 10 Pro target was identified at
`192.168.56.105/24`. A Netdiscover ARP scan of `192.168.56.0/24`
reported three hosts: `192.168.56.1`, `192.168.56.100`, and
`192.168.56.105`.

The Windows target's reported release and build information is Windows
10 Pro, version 1909, build `18363.418` (UBR `418`). This information is
recorded for later patch-level assessment; no vulnerability
determination was made during this phase.

**Overall result:** The intended Windows target was successfully
identified on the observed subnet and its OS build was recorded. The
identities of two additional discovered hosts and the exact VirtualBox
adapter mode remain unverified.

## 2. Scope and Objectives

### In scope

- Identify the IPv4 address and interface of the Kali Linux VM.
- Identify the IPv4 address and subnet mask of the Windows VM.
- Discover hosts responding to ARP discovery on the observed subnet.
- Record the Windows edition, release, build, and update revision.
- Preserve the collected output as evidence for subsequent phases.

### Out of scope

- Port and service scanning.
- Vulnerability scanning or CVE validation.
- Exploitation, credential testing, or privilege escalation.
- Persistence, lateral movement, or data extraction.
- Passive OSINT activities such as WHOIS, DNS research, or metadata
  analysis. These were optional and were not performed because the
  current exercise concerns an isolated VM lab.

## 3. Lab Environment

Role Operating system Observed address Interface

---

Attacker Kali Linux `192.168.56.102/24` `eth0`
Target Windows 10 Pro 1909 `192.168.56.105/24` Ethernet

**Observed subnet:** `192.168.56.0/24`\
**Subnet mask:** `255.255.255.0`

The addressing is consistent with both VMs being on the same IPv4
subnet. The supplied evidence does not include a screenshot of
VirtualBox's network-adapter settings. Therefore, Host-Only or Internal
Network mode---and the absence of Bridged mode---must still be confirmed
directly in VirtualBox before further testing.

## 4. Methodology and Evidence

### 4.1 Kali network identification

**Command executed:**

```bash
ifconfig
```

**Relevant results:**

```text
eth0:
    inet 192.168.56.102
    netmask 255.255.255.0
    broadcast 192.168.56.255
    ether 08:00:27:8f:a3:6d
```

**Finding:** Kali's active Ethernet interface is `eth0`, with IPv4
address `192.168.56.102` and a `/24` subnet mask.

**Evidence:** `kali-network-01.txt`

### 4.2 Windows network identification

**Command executed:**

```cmd
ipconfig
```

**Relevant results:**

```text
Ethernet adapter Ethernet:

    IPv4 Address: 192.168.56.105
    Subnet Mask: 255.255.255.0
```

No default gateway was displayed for this Ethernet adapter in the
supplied output.

**Finding:** The Windows target uses IPv4 address `192.168.56.105` on
the same observed `/24` subnet as Kali.

**Evidence:** `window-network-02.webp`

### 4.3 Host discovery

**Tool used:** Netdiscover\
**Network interface:** `eth0`\
**Scan range:** `192.168.56.0/24`

**Command executed:**

```bash
sudo netdiscover -i eth0 -r 192.168.56.0/24 -P > discovery.txt
```

The command performs local ARP-based host discovery and redirects the
displayed results into `discovery.txt`.

**Recorded results:**

---

IP address MAC address Reported vendor Assessment

---

`192.168.56.1` `0a:00:27:00:00:09` Unknown vendor Unidentified host

`192.168.56.100` `08:00:27:2e:8c:e0` PCS Systemtechnik Unidentified host
GmbH

`192.168.56.105` `08:00:27:c5:79:a6` PCS Systemtechnik Windows target,
GmbH matched by IP

---

**Scan summary:** 3 hosts found.

**Finding:** Netdiscover identified the Windows target at
`192.168.56.105`. The other two discovered addresses have not been
attributed to a specific device. The MAC vendor information alone is
insufficient to establish their identities.

**Evidence:** `discovery-03.txt`

### 4.4 Windows operating-system identification

**PowerShell command executed:**

```powershell
Get-ItemProperty 'HKLM:\SOFTWARE\Microsoft\Windows NT\CurrentVersion' |
    Select-Object ProductName, ReleaseId, CurrentBuild, UBR
```

**Recorded output:**

Property Value

---

ProductName Windows 10 Pro
ReleaseId 1909
CurrentBuild 18363
UBR 418

The Windows command prompt screenshot also reports version
`10.0.18363.418`.

**Finding:** The target is Windows 10 Pro, release 1909, build
`18363.418`. The build and update revision are documented as baseline
information for later security research.

**Evidence:** `window-build-04.webp`

## 5. Consolidated Findings

---

ID Finding Result Status

---

R-01 Kali IPv4 address `192.168.56.102/24` Confirmed
identified

R-02 Windows IPv4 `192.168.56.105/24` Confirmed
address  
 identified

R-03 Shared observed `192.168.56.0/24` Confirmed
subnet identified

R-04 Windows target `192.168.56.105` Confirmed
discovered by ARP  
 scan

R-05 Additional hosts `.1` and `.100` Found; identities
discovered unverified

R-06 Windows edition Windows 10 Pro 1909 Confirmed
and release  
 identified

R-07 Windows build and `18363.418`, UBR Confirmed
update revision `418`  
 recorded

R-08 VirtualBox Adapter configuration Pending
isolation mode not supplied  
 verified

R-09 Optional passive Not performed Not required for
OSINT this lab phase

---

## 6. Limitations and Outstanding Verification

1.  **VirtualBox network mode:** The IP addresses indicate a shared
    subnet, but the supplied evidence does not prove whether the VMs are
    attached to Host-Only or Internal Network. Verify the adapter
    settings on both VMs and ensure neither is Bridged to the physical
    LAN.
2.  **Additional hosts:** The devices at `192.168.56.1` and
    `192.168.56.100` remain unidentified. Their roles should be checked
    before treating them as assessment targets.
3.  **Connectivity:** The ARP discovery results show hosts responding on
    the local network. A separate end-to-end connectivity test, such as
    a controlled ping test, was not included in the supplied evidence.
4.  **Firewall state:** The Windows firewall was not intentionally
    disabled, but its actual profile states were not captured as
    evidence in this phase.
5.  **Patch assessment:** The Windows build was recorded, but no CVE
    matching, patch validation, or vulnerability testing was performed.

## 7. Phase 1 Conclusion

The reconnaissance phase successfully established the primary lab
addressing information, discovered three hosts on the observed subnet,
identified the Windows target by matching its `ipconfig` address with
the Netdiscover results, and documented its operating-system build.

The primary target for the next phase is:

```text
Target IP:       192.168.56.105
Operating system: Windows 10 Pro 1909
Build:           18363.418
Subnet:          192.168.56.0/24
```

**Phase 1 assessment:** Successful for basic host discovery and OS
identification, with the network-isolation configuration and two
additional host identities still requiring verification.

## 8. Handover to Phase 2

Before beginning scanning and enumeration:

- [ ] Verify both VirtualBox adapters use the same Host-Only or
      Internal Network.
- [ ] Confirm neither VM is using Bridged networking.
- [ ] Identify the devices at `192.168.56.1` and `192.168.56.100`.
- [ ] Preserve the Phase 1 evidence files.
- [ ] Confirm that `192.168.56.105` remains the intended, authorized
      target.

Once these checks are complete, Phase 2 can begin with controlled host
and service enumeration of the authorized Windows target.

---

## Appendix A --- Evidence Register

Evidence file Description

---

`kali-network-01.txt` Kali `ifconfig` output
`window-network-02.webp` Windows `ipconfig` screenshot
`discovery-03.txt` Netdiscover host-discovery output
`window-build-04.webp` Windows edition and build screenshot

**Report end --- Phase 1: Reconnaissance**

# Phase 2 Penetration Testing Report

## Scanning and Enumeration

**Assessment date:** 16 December 2026\
**Assessment phase:** Phase 2 of 5 --- Scanning and Enumeration\
**Target:** Windows 10 Pro 1909\
**Target IPv4:** `192.168.56.105`\
**Attacker:** Kali Linux (`192.168.56.102`)\
**Observed subnet:** `192.168.56.0/24`\
**Status:** Partially completed --- further enumeration required

---

## 1. Executive Summary

Phase 2 was conducted to discover active hosts, identify exposed TCP
ports, fingerprint services, and assess the availability of commonly
exposed Windows services.

The initial Nmap attempts terminated with a DNS resolver assertion
failure:

```text
nmap: massdns.cc:763:
bool DNS::ResolverImpl::resolve_nsock():
Assertion `new_reqs.empty()' failed.
```

The host-discovery scan succeeded after DNS resolution was disabled with
`-n`. It identified four active hosts on the observed `/24` subnet,
including the intended Windows target at `192.168.56.105`.

A subsequent full TCP connect scan of the Windows target completed
successfully. It reported:

- **1 open TCP port:** `7680/tcp`
- **65,534 filtered TCP ports:** no response
- **Nmap service fingerprint:** `pando-pub?` (tentative; no version
  identified)
- **Scan duration:** 1,600.24 seconds (approximately 26 minutes, 40
  seconds)

Supplementary Windows-side evidence showed that TCP port 7680 was
listening on local address `::`, owned by PID `3604`, and that the
Windows Delivery Optimization service (`DoSvc`) was running. This
supports a possible relationship between the open port and Delivery
Optimization, but the submitted evidence does not prove that PID `3604`
belongs to `DoSvc`.

SMB enumeration did not complete successfully. `smbclient` timed out,
and `enum4linux` received no NetBIOS response and could not identify a
workgroup/domain. The vulnerability-script scan and dedicated
priority-port scan also failed during the initial Nmap resolver crash;
no successful retry results for those specific checks were supplied.

**Overall assessment:** Host discovery and the full TCP port scan
succeeded. Service attribution is preliminary, and vulnerability
assessment and SMB enumeration remain incomplete. Phase 2 is therefore
**partially completed**, not fully passed.

## 2. Scope and Objectives

### In scope

- Discover active hosts on `192.168.56.0/24`.
- Scan all TCP ports on the authorized Windows target.
- Identify open, closed, or filtered TCP port states.
- Attempt service and version identification.
- Check the commonly exposed Windows services SMB (445), RDP (3389),
  and WinRM (5985).
- Attempt SMB share and host enumeration.
- Attempt Nmap vulnerability-script checks.
- Preserve command output and screenshots as assessment evidence.

### Out of scope

- Exploitation or gaining access.
- Credential attacks or password guessing.
- Privilege escalation, persistence, or lateral movement.
- Disabling Windows Firewall or weakening target security controls.
- Testing any host other than the authorized lab target.

## 3. Lab Environment

Role System IPv4 address

---

Attacker Kali Linux `192.168.56.102`
Target Windows 10 Pro 1909 `192.168.56.105`
Observed subnet VirtualBox lab network `192.168.56.0/24`

The target operating-system details recorded during Phase 1 were:

- Product: Windows 10 Pro
- Release: 1909
- Build: `18363`
- Update build revision (UBR): `418`
- Full build: `18363.418`

The Phase 2 evidence does not include a new capture of the VirtualBox
adapter settings. The isolated network configuration should remain
verified before any further testing.

## 4. Methodology and Results

### 4.1 Initial Nmap execution and troubleshooting

The initial Nmap host-discovery, full-port, priority-port, and
vulnerability-script attempts terminated with the same resolver
assertion failure.

Representative error:

```text
nmap: massdns.cc:763:
bool DNS::ResolverImpl::resolve_nsock():
Assertion `new_reqs.empty()' failed.
zsh: abort
```

These attempts did not produce valid scan findings and must not be
treated as successful scans.

The successful retry commands included `-n`, which disables DNS
resolution. This avoided the observed resolver failure for the
subsequent host-discovery and full-port scans.

**Assessment note:** The evidence establishes that Nmap crashed during
the initial attempts. It does not establish the underlying software
defect or its root cause.

### 4.2 Host discovery

**Command executed:**

```bash
sudo nmap -n -sn -PR 192.168.56.0/24 -oN 07-host-discovery-retry.txt
```

**Purpose:** Identify active hosts on the local lab subnet using
ARP-based discovery, without performing a port scan.

**Results:**

---

IP address Status MAC address Vendor /
identification

---

`192.168.56.1` Up `0A:00:27:00:00:09` Unknown

`192.168.56.100` Up `08:00:27:2E:8C:E0` Oracle VirtualBox
virtual NIC

`192.168.56.105` Up `08:00:27:C5:79:A6` Oracle VirtualBox
virtual NIC

`192.168.56.102` Up Not shown in the Kali attacker,
supplied output matched to Phase
1

---

**Scan summary:** 256 IP addresses scanned; 4 hosts up. Reported
duration: 1.91 seconds.

**Finding:** The intended Windows target (`192.168.56.105`) was
reachable at the local network-discovery layer and was present on the
expected subnet. Two additional hosts (`.1` and `.100`) remain
unidentified.

**Evidence:** `07-host-discovery-retry.txt`

### 4.3 Full TCP port and service scan

**Command executed:**

```bash
sudo nmap -n -Pn -sT -sV -sC -p- -T3 --reason 192.168.56.105 -oN 08-full-port-service-scan-retry.txt
```

**Purpose:** Attempt a TCP connect scan across all TCP ports on the
authorized target, with service/version detection and default Nmap
scripts.

**Results:**

```text
Nmap scan report for 192.168.56.105
Host is up, received user-set (0.0027s latency).

Not shown: 65534 filtered tcp ports (no-response)

PORT     STATE SERVICE    REASON  VERSION
7680/tcp open  pando-pub? syn-ack
```

**Scan summary:**

- Target: `192.168.56.105`
- Host status: Up
- Open TCP ports: 1
- Filtered TCP ports: 65,534
- Reported open port: `7680/tcp`
- Open-port response reason: `syn-ack`
- Service label: `pando-pub?`
- Confirmed service version: Not identified
- Duration: 1,600.24 seconds (approximately 26 minutes, 40 seconds)

**Finding:** TCP port 7680 accepted a connection attempt and was
reported open. The other 65,534 TCP ports were reported as filtered
because Nmap received no response to its probes.

The `pando-pub?` label is a tentative Nmap service identification, not a
verified product or version. The scan did not identify a confirmed
service version.

**Evidence:** `08-full-port-service-scan-retry.txt`

### 4.4 Supplementary target-side verification of port 7680

The submitted Windows PowerShell screenshots show the following local
socket information:

Property Observed value

---

Local address `::`
Local port `7680`
State `Listen`
Owning process ID `3604`

A separate command in the supplied screenshot showed:

Service name Display name Status

---

`DoSvc` Delivery Optimization Running

**Interpretation:** The Windows host has a local listener on TCP port
7680, and the Delivery Optimization service was running when checked.
Port 7680 is commonly associated with Windows Delivery Optimization, so
this is a plausible service explanation for the externally observed open
port.

**Limitation:** The supplied screenshots do not show a direct mapping
between PID `3604` and service `DoSvc`. Therefore, the report records
this as supporting evidence, not definitive process-to-service
attribution. The Nmap fingerprint remains `pando-pub?`.

**Evidence:** - `process-window-port-09.webp` - `10-goSVC.webp`

These are supplementary local verification artifacts. They are distinct
from the Kali-side, external scan findings.

### 4.5 Priority Windows services

The intended priority ports were:

TCP port Common service Full-scan observation

---

445 SMB Included in the filtered/no-response group
3389 RDP Included in the filtered/no-response group
5985 WinRM Included in the filtered/no-response group

The dedicated priority-port Nmap scan did not complete because of the
Nmap resolver assertion failure. No successful dedicated retry output
was supplied.

**Finding:** The full scan did not report these ports as open. Because
they were part of the filtered/no-response group, the available evidence
does not establish whether the services are absent, stopped, or being
filtered by a firewall or another network control.

**Evidence:** `03-priority-services(1).txt` (failed initial attempt) and
`08-full-port-service-scan-retry.txt` (successful full scan).

### 4.6 SMB share enumeration with smbclient

**Command executed:**

```bash
smbclient -L //192.168.56.105/ -N
```

**Purpose:** Attempt an unauthenticated SMB share listing.

**Observed result:**

```text
do_connect: Connection to 192.168.56.105 failed
(Error NT_STATUS_IO_TIMEOUT)
```

**Finding:** The unauthenticated SMB share-listing attempt timed out. No
share list was obtained.

**Interpretation:** The timeout is consistent with SMB being
inaccessible or filtered from the Kali VM. It does not prove that SMB is
disabled or that the target has no shares.

**Evidence:** `05-smbclient-enumeration(1).txt`

### 4.7 SMB and NetBIOS enumeration with enum4linux

**Tool:** enum4linux v0.9.1\
**Target:** `192.168.56.105`

**Observed results:**

```text
Can't find workgroup/domain

Looking up status of 192.168.56.105
No reply from 192.168.56.105

Server doesn't allow session using username '', password ''.
Aborting remainder of tests.
```

**Finding:** The tool could not identify the workgroup/domain, received
no NetBIOS status response, and could not establish an anonymous
session. The remainder of the enumeration did not complete.

**Interpretation:** The results are consistent with SMB/NetBIOS
enumeration being unavailable to the unauthenticated tester, potentially
due to filtering or access restrictions. They do not establish that the
target has no domain, users, or SMB shares.

**Evidence:** `06-enum4linux-enumeration(1).txt`

### 4.8 Vulnerability-script scan

**Intended command:**

```bash
sudo nmap -sV --script vuln -p- -T3 192.168.56.105 -oN 04-vulnerability-scan.txt
```

**Observed result:** Nmap terminated with the same `massdns.cc` resolver
assertion failure seen in the initial scans.

**Finding:** The vulnerability-script scan did not complete. No
vulnerability findings, positive or negative, can be reported from this
attempt.

**Important:** A failed vulnerability scan is not evidence that the
target is free of vulnerabilities.

**Evidence:** `04-vulnerability-scan(1).txt`

## 5. Consolidated Service Inventory

---

Port / service Observed state Evidence quality Notes

---

TCP 7680 Open Confirmed by Nmap Nmap label
`pando-pub?`;
version unknown

TCP 445 / SMB Filtered/no Observed; `smbclient` timed
response in full dedicated scan out; enum4linux
scan incomplete received no reply

TCP 3389 / RDP Filtered/no Observed; No open RDP
response in full dedicated scan listener
scan incomplete identified
externally

TCP 5985 / WinRM Filtered/no Observed; No open WinRM
response in full dedicated scan listener
scan incomplete identified
externally

Other TCP ports Filtered/no Confirmed as a No individual
response grouped scan service
result identification
available

---

### Interpretation of filtered ports

Nmap's `filtered` state means that it could not determine whether a port
was open because probes did not receive a response that allowed
classification. A firewall is one possible cause, but network filtering
or other packet-handling behavior can produce the same result.

The scan does not prove that all filtered ports are closed, nor does it
identify the exact filtering device or rule.

## 6. Key Findings

---

ID Finding Result Status

---

P2-01 Initial Nmap Resolver assertion Failed attempts
attempts failure documented

P2-02 Host discovery Four active hosts Successful
retry found

P2-03 Windows target `192.168.56.105` Successful
availability responded to  
 discovery

P2-04 Full TCP port One open and Successful
scan 65,534 filtered  
 ports

P2-05 TCP 7680 Open; service Confirmed open;
fingerprint service
tentative unconfirmed

P2-06 Windows local Port 7680 Supplementary
listener listening under evidence
PID 3604

P2-07 Delivery `DoSvc` reported Supplementary
Optimization Running evidence

P2-08 SMB share listing Connection timed Incomplete
out

P2-09 enum4linux No NetBIOS reply; Incomplete
anonymous session  
 unavailable

P2-10 Priority-port Initial Nmap Incomplete
scan crash; no  
 successful  
 dedicated retry  
 supplied

P2-11 Vulnerability Initial Nmap crash Not completed
scan

---

## 7. Limitations

1.  **Nmap resolver failure:** Initial scans were interrupted by a DNS
    resolver assertion. Disabling DNS resolution with `-n` allowed the
    host-discovery and full-port retries to complete, but the root cause
    of the Nmap crash was not established.
2.  **Filtered-port ambiguity:** The 65,534 filtered results do not
    identify the exact filtering control. Windows Firewall is a possible
    explanation, but the scan alone cannot prove causation.
3.  **Service fingerprint uncertainty:** Nmap reported `pando-pub?` on
    port 7680 without a version. The Windows-side evidence makes
    Delivery Optimization a plausible explanation, but does not prove
    the PID-to-service mapping.
4.  **SMB enumeration failure:** The SMB timeout and enum4linux
    no-response result prevented share, workgroup, and other SMB
    information from being collected.
5.  **Vulnerability scan incomplete:** The Nmap vulnerability scripts
    did not complete. No conclusion about the presence or absence of
    vulnerabilities is justified.
6.  **No exploitation performed:** No access attempt, exploit execution,
    credential attack, or post-exploitation activity was performed
    during this phase.

## 8. Conclusion

Phase 2 successfully identified four active hosts on the observed lab
subnet and completed a full TCP port scan against the authorized Windows
target at `192.168.56.105`.

The principal externally observable result is one open TCP port, `7680`,
while the remaining 65,534 TCP ports were reported as
filtered/no-response. Supplementary Windows evidence showed a listener
on port 7680 and the Delivery Optimization service running, making
Delivery Optimization a plausible explanation. Exact service attribution
remains unverified.

SMB enumeration was unsuccessful, the dedicated priority-port scan did
not complete, and the vulnerability-script scan failed during Nmap
execution. These are incomplete test results, not evidence that the
target has no SMB exposure or vulnerabilities.

**Phase 2 verdict: PARTIALLY COMPLETED.**

The evidence is sufficient to document the exposed-port observation and
the filtering behavior, but not sufficient to proceed to exploitation or
to make a complete vulnerability assessment.

## 9. Recommended Follow-up Before Phase 3

- [ ] Preserve all original Phase 2 output files and screenshots.
- [ ] Confirm the lab remains isolated and the intended target remains
      `192.168.56.105`.
- [ ] Resolve or work around the Nmap resolver failure before
      repeating the incomplete checks.
- [ ] Re-run the dedicated checks for TCP 445, 3389, and 5985 and
      preserve their results.
- [ ] Reassess SMB enumeration only if the service is reachable from
      Kali.
- [ ] Complete an appropriate vulnerability assessment and document
      any script limitations.
- [ ] Confirm the service identity behind TCP 7680 using evidence that
      directly maps the listener to its process/service.
- [ ] Update the service inventory with confirmed service names and
      versions only.

**Do not treat filtered ports as closed. Do not treat an unsuccessful
vulnerability scan as a clean result. Do not begin exploitation until
the assessment gaps are reviewed and a specific, verified finding
justifies the next step.**

## Appendix A --- Evidence Register

---

Evidence file Description

---

`01-host-discovery(1).txt` Initial host-discovery attempt;
Nmap resolver crash

`02-full-port-service-scan(1).txt` Initial full-port scan attempt;
Nmap resolver crash

`03-priority-services(1).txt` Initial priority-port scan attempt;
Nmap resolver crash

`04-vulnerability-scan(1).txt` Initial vulnerability-script scan
attempt; Nmap resolver crash

`05-smbclient-enumeration(1).txt` SMB share-listing timeout

`06-enum4linux-enumeration(1).txt` SMB/NetBIOS enumeration output

`07-host-discovery-retry.txt` Successful Nmap host-discovery
retry

`08-full-port-service-scan-retry.txt` Successful full TCP port scan

`process-window-port-09.webp` Windows local listener on TCP 7680,
PID 3604

`10-goSVC.webp` Windows `DoSvc` service reported
Running

---

---

**Report end --- Phase 2: Scanning and Enumeration**

# Phase 3 – Exploitation and Remote Access Validation Report

**Assessment date:** 16 December 2026  
**Environment:** Isolated VirtualBox lab  
**Attacker machine:** Kali Linux — `192.168.56.102`  
**Target machine:** Windows 10 version 1909, x64 — `192.168.56.105`  
**Target build shown in the evidence:** `10.0.18363.418`  
**Primary service investigated:** SMB over TCP/445  
**Alternative remote-access service configured:** OpenSSH Server

---

## 1. Objective and Scope

The objective of Phase 3 was to assess whether the Windows 10 1909 laboratory machine could be accessed remotely after identifying a potentially relevant SMB vulnerability. The work included reviewing SearchSploit results, examining the Metasploit SMBGhost modules, testing SMB reachability, adjusting the Windows Firewall rules, and finally enabling Windows OpenSSH for remote administration and access validation.

All activity described in this report relates to the isolated Kali Linux and Windows 10 VirtualBox laboratory machines.

## 2. Executive Summary

The initial research identified **CVE-2020-0796 (SMBGhost)** as a potentially relevant issue because the Metasploit module information listed Windows 10 versions 1903–1909 x64 as a supported target range. This was an initial compatibility lead, not proof that the target was vulnerable: the available evidence does not establish the target's patch state or confirm successful SMBGhost exploitation.

The main obstacle during the SMB testing stage was network filtering by the Windows Firewall:

1. Initial Nmap scans reported TCP/445 as **filtered**.
2. An inbound firewall rule named `NEXORA-LAB-SMB` was configured to allow TCP/445 from the Kali VM.
3. The first scan after that rule was added still reported TCP/445 as filtered.
4. A later scan showed TCP/445 as **open**, and the SMB protocol scan identified dialects up to SMB 3.1.1.
5. The Metasploit SMBGhost check had previously failed with an SMB negotiation timeout. The submitted evidence does not show a later successful SMBGhost check, an exploit completion message, or a Meterpreter session.

Because the SMB route did not produce a confirmed session, Windows OpenSSH Server was then installed and enabled on the target. The `sshd` service was started and configured for automatic startup. The final screenshot shows a Windows command shell in which `whoami` and `hostname` returned the target account and hostname.

**Final outcome:** Remote command-line access to the Windows machine was demonstrated after OpenSSH was enabled. The evidence supports describing this as SSH-based remote access; it does **not** support claiming that SMBGhost successfully exploited the machine or created the final shell.

## 3. Laboratory Details

| Item                                        | Observed value                  |
| ------------------------------------------- | ------------------------------- |
| Attacker OS                                 | Kali Linux                      |
| Attacker IP                                 | `192.168.56.102`                |
| Target OS                                   | Windows 10 1909 x64             |
| Target IP                                   | `192.168.56.105`                |
| Target build                                | `10.0.18363.418`                |
| SMB port                                    | TCP/445                         |
| SMB dialects observed after the port opened | 2.0.2, 2.1, 3.0, 3.0.2, 3.1.1   |
| SSH service                                 | Windows OpenSSH Server (`sshd`) |
| Windows account shown by `whoami`           | `DESKTOP-C4D7HER\jarif`         |
| Hostname shown by `hostname`                | `DESKTOP-C4D7HER`               |

## 4. Chronological Execution and Findings

### 4.1 SearchSploit research

The first step was to review available exploit references for Windows 10 and the target build.

The command `searchsploit --version` was attempted, but SearchSploit returned an **illegal option** message and displayed its usage information. The screenshot therefore records a command-line option error, not a SearchSploit version result.

The saved Windows 10 search output contained two SMBGhost-related entries:

- Windows 10 (1903/1909) – SMBGhost SMB3.1.1 compression buffer overflow proof of concept.
- Windows 10 (1903/1909) – SMBGhost local privilege escalation.

A separate saved search output contained an unrelated MuPDF result. The saved output for the search term `Delivery Optimization` returned no exploits and no shellcodes.

The exact typed search commands that produced the Windows 10 and build-specific output files are not present in those files, so they are not reconstructed as if they had been captured.

### 4.2 Metasploit module review

The Metasploit search output listed two SMBGhost modules:

- `exploit/windows/smb/cve_2020_0796_smbghost` — the remote SMB module.
- `exploit/windows/local/cve_2020_0796_smbghost` — the local privilege-escalation module.

The remote module information listed Windows 10 v1903–1909 x64 as its available target and TCP/445 as its target service. It also showed an **Average** rank and a `crash-os-restarts` stability warning. The module description states that it targets the SMBv3.1.1 compression issue.

The local module had a different purpose: it requires an existing local session and is intended for privilege escalation after access has already been obtained. Its options included a required `SESSION` value. It was therefore not suitable for obtaining the initial remote connection.

**Important technical distinction:** Finding a matching module and seeing SMB 3.1.1 in the protocol scan do not, by themselves, prove that the Windows machine was vulnerable to CVE-2020-0796. Patch state and a successful vulnerability check would still need to be established.

### 4.3 Initial SMB reachability test

The first Nmap TCP/445 scan reported:

```text
445/tcp filtered microsoft-ds no-response
```

The SMB protocol scan also reported TCP/445 as filtered. This meant that the scanner did not receive a response that allowed it to identify the SMB service. At this stage, SMB enumeration and reliable remote module validation could not proceed.

The Metasploit check output recorded:

```text
Cannot reliably check exploitability.
Unexpected error during SMB negotiation: Rex::ConnectionTimeout
```

This was consistent with the earlier network-reachability result. It was not a successful vulnerability check and did not establish whether the target was patched or vulnerable.

### 4.4 Windows Firewall rule configuration

To address the network restriction, an inbound Windows Firewall rule named **`NEXORA-LAB-SMB`** was configured.

The screenshot shows these rule properties:

| Property       | Configured value |
| -------------- | ---------------- |
| Rule name      | `NEXORA-LAB-SMB` |
| Profile        | Public           |
| Enabled        | Yes              |
| Action         | Allow            |
| Protocol       | TCP              |
| Local address  | `192.168.56.105` |
| Remote address | `192.168.56.102` |
| Local port     | `445`            |
| Remote port    | Any              |

The rule was intended to permit SMB traffic from the Kali VM to the Windows target without opening the port to every remote address.

However, the first recorded scan after this rule was configured still showed TCP/445 as **filtered**. This is an important troubleshooting result: creating the rule did not immediately produce the expected connectivity. Further firewall/rule-state review or reapplication was needed before the later successful scan.

### 4.5 SMB became reachable

A later Nmap scan reported:

```text
445/tcp open microsoft-ds syn-ack
```

The subsequent SMB protocol scan identified these dialects:

- SMB 2.0.2
- SMB 2.1
- SMB 3.0
- SMB 3.0.2
- SMB 3.1.1

This confirmed that the target was responding on TCP/445 and that SMB protocol negotiation was possible. It did not independently confirm the SMBGhost vulnerability.

### 4.6 Metasploit configuration and troubleshooting

The supplied Metasploit screenshot shows the remote SMBGhost module being selected and configured with the target address and port. The visible commands were:

```text
use exploit/windows/smb/cve_2020_0796_smbghost
set RHOSTS 192.168.56.105
set RPORT 445
show options
```

The displayed payload configuration was:

| Option     | Displayed value                       |
| ---------- | ------------------------------------- |
| Payload    | `windows/x64/meterpreter/reverse_tcp` |
| `LHOST`    | `192.168.56.102`                      |
| `LPORT`    | `4444`                                |
| `EXITFUNC` | `thread`                              |
| Target     | Windows 10 v1903–1909 x64             |

The screenshot shows the configured options, but it does not show a successful exploit result or a Meterpreter session.

A separate saved Metasploit output records an option error while the local SMBGhost module was being handled:

```text
Unknown datastore option: RHOSTS
Msf::OptionValidateError: The following options failed to validate: SESSION
Check failed: The state could not be determined.
```

This happened because the local privilege-escalation module expects an existing session (`SESSION`) and does not use `RHOSTS` to establish the initial remote connection. The error was a module/options mismatch, not evidence that the remote SMB service had been successfully exploited.

### 4.7 Enabling Windows OpenSSH Server

Because SMB testing had not produced a confirmed remote session, OpenSSH Server was enabled on the Windows target as an alternative remote-access method.

The elevated Windows PowerShell screenshot shows the following commands:

```powershell
Add-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0
Start-Service sshd
Set-Service sshd -StartupType Automatic
```

The capability installation output showed:

```text
Online          : True
RestartNeeded   : False
```

The `sshd` service was then started and configured to start automatically with Windows.

### 4.8 Final remote-access validation

The final screenshot shows a Windows command shell with the following commands:

```cmd
whoami
hostname
```

The recorded results were:

```text
desktop-c4d7her\jarif
DESKTOP-C4D7HER
```

These results confirm that commands were executed in a Windows shell under the `jarif` account on the machine named `DESKTOP-C4D7HER`.

The screenshot is consistent with the successful remote access described for the SSH setup. However, the Kali-side SSH connection command and authentication exchange are not included in the submitted evidence. The exact client command therefore cannot be verified from the screenshots. If the standard SSH port and username were used, the expected connection syntax would be:

```bash
ssh jarif@192.168.56.105
```

This is included as a **reconstructed example**, not as a command proven to have been typed in the captured session.

The evidence confirms a shell under the `jarif` account. It does not demonstrate that this SSH shell had Administrator or `NT AUTHORITY\SYSTEM` privileges.

## 5. Consolidated Command Log

This section collects the commands visible in the supplied screenshots and saved output files. Commands whose exact typed form was not preserved are identified separately rather than guessed.

### 5.1 Kali Linux – SearchSploit

```bash
searchsploit --version
searchsploit "Delivery Optimization" | tee 04-searchsploit-delivery.txt
```

**Observed results:**

- `searchsploit --version` returned an illegal-option message and the usage/help output.
- The `Delivery Optimization` search returned no exploits and no shellcodes.
- The saved Windows 10 and build-search result files do not preserve their exact original search command lines.

### 5.2 Kali Linux – Nmap SMB scans

Initial reachability scan:

```bash
/usr/lib/nmap/nmap -n -Pn -sT -p445 --reason -oN 08-smb-reachability.txt 192.168.56.105
```

Initial SMB protocol scan:

```bash
/usr/lib/nmap/nmap -n -Pn -p445 --script smb-protocols -oN 09-smb-protocols.txt 192.168.56.105
```

First scan after the firewall-rule attempt:

```bash
/usr/lib/nmap/nmap -n -Pn -sT -p445 --reason -oN 10-smb-after-rule.txt 192.168.56.105
```

Later scan after the firewall configuration was corrected/reapplied:

```bash
/usr/lib/nmap/nmap -n -Pn -sT -p445 --reason -oN 13-smb-after-firewall-rule.txt 192.168.56.105
```

SMB dialect enumeration after TCP/445 became reachable:

```bash
/usr/lib/nmap/nmap -n -Pn -p445 --script smb-protocols -oN 14-smb-protocols.txt 192.168.56.105
```

### 5.3 Metasploit – Remote SMBGhost module

The following commands are visible in the module configuration screenshot:

```text
use exploit/windows/smb/cve_2020_0796_smbghost
set RHOSTS 192.168.56.105
set RPORT 445
show options
```

The output also records the configured values `LHOST = 192.168.56.102` and `LPORT = 4444`. The exact command used to set `LHOST`, if it was manually entered, is not visible in the supplied screenshot.

The saved check output shows that an SMBGhost check was attempted, but the exact typed `check` command is not preserved. The result was a connection timeout during SMB negotiation.

### 5.4 Windows 10 – Elevated PowerShell

```powershell
Add-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0
Start-Service sshd
Set-Service sshd -StartupType Automatic
```

### 5.5 Windows command shell – Access verification

```cmd
whoami
hostname
```

### 5.6 Commands not fully preserved in the evidence

The following actions are indicated by the saved outputs, but their exact typed commands are not visible:

- The original SearchSploit query that generated `02-searchsploit-win10.txt`.
- The original build-specific SearchSploit query that generated `03-searchsploit-build.txt`.
- The exact Metasploit `search` and `info` commands used to produce the module-search and module-information files.
- The exact Kali-side SSH connection command and authentication exchange.
- No successful SMBGhost `exploit` execution command or successful Meterpreter-session output is present in the supplied evidence.

These omissions are recorded to keep the report evidence-based.

## 6. Problems Encountered and How They Were Addressed

| Problem                                              | Evidence / impact                                                | Resolution or outcome                                                                                                             |
| ---------------------------------------------------- | ---------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------- |
| SearchSploit version option error                    | `searchsploit --version` returned `illegal option`               | Help/usage output was reviewed; no version number was established by this command.                                                |
| TCP/445 initially filtered                           | Nmap reported `filtered` and `no-response`                       | Windows Firewall inbound rule was configured for Kali-to-Windows TCP/445 traffic.                                                 |
| First firewall-rule attempt did not immediately work | The next saved scan still reported `filtered`                    | Firewall/rule configuration required further review or reapplication; a later scan showed the port open.                          |
| SMB negotiation timeout                              | Metasploit could not reliably check exploitability               | The timeout was consistent with the earlier filtered-port state.                                                                  |
| Local/remote Metasploit module confusion             | `RHOSTS` was rejected and `SESSION` was required                 | The local module was identified as a post-access privilege-escalation module, not the initial remote-access module.               |
| SMBGhost session not confirmed                       | No successful exploit output or Meterpreter session was supplied | OpenSSH Server was enabled as an alternative remote-administration route, and Windows shell access was subsequently demonstrated. |

## 7. Final Result

The Phase 3 work produced two separate findings:

1. **SMB testing:** TCP/445 was initially blocked/filtered and later became reachable after Windows Firewall configuration. SMB 3.1.1 was observed. However, the available evidence does not prove that CVE-2020-0796 was exploitable on this specific machine, and it does not show a successful SMBGhost Meterpreter session.
2. **Remote access:** Windows OpenSSH Server was installed, the `sshd` service was started, and automatic startup was configured. The final Windows shell returned the expected account and hostname values, demonstrating command-line access under `DESKTOP-C4D7HER\jarif`.

**Professional conclusion:** Remote access to the Windows 10 laboratory machine was ultimately demonstrated through the SSH service. The SMBGhost exploitation path remained unverified. The successful SSH access must not be reported as a successful SMBGhost exploit.

## 8. Evidence Index

| Evidence file                    | What it supports                                           |
| -------------------------------- | ---------------------------------------------------------- |
| `01-searchsploit.webp`           | SearchSploit illegal-option response and usage output      |
| `02-searchsploit-win10.txt`      | Windows 10 search results, including SMBGhost references   |
| `03-searchsploit-build.txt`      | Saved build-related SearchSploit output                    |
| `04-searchsploit-delivery.txt`   | Delivery Optimization search command and no-results output |
| `05-msf-smbghost-search.txt`     | Metasploit SMBGhost module search results                  |
| `06-smbghost-remote-info.txt`    | Remote SMBGhost module information and target range        |
| `07-smbghost-local-info.txt`     | Local SMBGhost module information and required session     |
| `08-smb-reachability.txt`        | Initial TCP/445 filtered result                            |
| `09-smb-protocols.txt`           | Initial SMB protocol scan while TCP/445 was filtered       |
| `10-smb-after-rule.txt`          | First post-rule scan still showing TCP/445 filtered        |
| `11-smbghost-check.txt`          | SMB negotiation timeout during the exploitability check    |
| `12-smbghost-check.txt`          | Local-module option/SESSION validation error               |
| `13-smb-after-firewall-rule.txt` | Later scan showing TCP/445 open                            |
| `14-smb-protocols.txt`           | SMB dialect enumeration, including SMB 3.1.1               |
| `15-set-new-rules.png`           | Windows Firewall inbound rule properties                   |
| `16-retry-exploit.webp`          | Metasploit remote SMBGhost module configuration            |
| `17-set-ssh-remote-access.webp`  | OpenSSH Server installation and service configuration      |
| `18-gain-access.webp`            | Windows shell identity and hostname verification           |

---

**Report status:** Phase 3 remote-access validation completed through SSH. SMBGhost exploitation not confirmed by the submitted evidence.

## Phase 4 --- Post-Exploitation Assessment Report

**Assessment date:** 17 December 2026 (based on the supplied evidence
timestamps)\
**Assessment phase:** Phase 4 --- Post-Exploitation\
**Environment:** Isolated VirtualBox laboratory\
**Target host:** `DESKTOP-C4D7HER`\
**Target OS:** Windows 10 Pro, version 1909, x64\
**Target build:** `10.0.18363.418` (build 18363)\
**Target network addresses:** `192.168.56.105` and `10.0.3.15`\
**Attacker host:** Kali Linux; the preceding Phase 3 report identifies
`192.168.56.102`\
**Evidence set:** 28 primary Phase 4 artifacts, numbered 01--28\
**Report status:** Evidence review completed; several security-control
and collection gaps remain

---

## 1. Executive Summary

Phase 4 reviewed the Windows host after remote access had been
established in the laboratory. The work focused on account privileges,
host configuration, persistence locations, scheduled tasks, services,
credential-storage indicators, LSASS protection, endpoint protection,
NTLM/SMB security settings, remote-administration services, network
topology, and a controlled file-transfer simulation.

### Principal results

1.  **The logged-on account had local administrator-level access.** The
    current identity was `DESKTOP-C4D7HER\jarif`. The token showed a
    High Mandatory Level and membership in `BUILTIN\Administrators`. The
    `whoami /priv` output showed 24 privileges in the Enabled state,
    including `SeDebugPrivilege`, `SeImpersonatePrivilege`,
    `SeBackupPrivilege`, `SeRestorePrivilege`, and
    `SeTakeOwnershipPrivilege`.

2.  **The machine was a dual-homed VirtualBox guest.** Two active Intel
    PRO/1000 virtual adapters were recorded. One had `192.168.56.105`;
    the other had `10.0.3.15` and the default route through `10.0.3.2`.
    This is consistent with a host-only plus NAT-style lab layout. It
    creates a potential pivoting path, but the evidence does not show IP
    forwarding, a routed pivot, or access to a third network.

3.  **The visible Run-key entries and scheduled tasks did not reveal a
    clearly malicious persistence item.** The current-user Run key
    contained OneDrive. The machine-wide Run key contained Windows
    Security Health and VirtualBox tray startup entries. The
    scheduled-task export contained 183 distinct task names, with
    repeated records in the export; the entries reviewed were
    predominantly Windows, Microsoft Edge, and OneDrive tasks. This is a
    finding about the supplied inventory, not proof that no other
    persistence mechanism exists.

4.  **No saved Credential Manager credentials were reported.** The
    credential audit file stated `NONE`. LSASS was identified as PID
    644, but the LSA Protection, Credential Guard, and Device Guard
    result sections were blank. Those protections therefore remain
    unverified.

5.  **Mimikatz was opened and its version was checked; credential
    extraction was not demonstrated.** The screenshot shows Mimikatz
    2.2.0 x64 and the `version` command. No password, hash, ticket,
    LSASS secret, SAM dump, or successful credential-extraction output
    appears in the 28 artifacts.

6.  **Several important Microsoft Defender protections were disabled
    despite the Defender engine and signatures being present.** The
    status output reported current signatures and
    `AntivirusEnabled : True`, but also reported
    `RealTimeProtectionEnabled : False`,
    `OnAccessProtectionEnabled : False`,
    `BehaviorMonitorEnabled : False`, `IoavProtectionEnabled : False`,
    `NISEnabled : False`, and `IsTamperProtected : False`. Smart App
    Control was Off and the quick scan was overdue. This is the most
    significant defensive weakness in the evidence.

7.  **OpenSSH was running automatically as LocalSystem.** The service
    inventory showed `sshd` as Running/Automatic with `LocalSystem` as
    its service account. Remote Desktop Services and WinRM were
    Stopped/Manual. The listening-port section of the
    remote-administration export was blank, so that export did not
    establish the complete listener inventory. The later successful SCP
    transfer does, however, demonstrate that SSH access from Kali to the
    target worked during the test.

8.  **The Pass-the-Hash/NTLM audit was incomplete.** The captured output
    reported `LmCompatibilityLevel` as `1`. The adjacent `NoLmHash`
    display and the NTLM-restriction and SMB-security sections were not
    sufficiently populated to establish the complete policy state.

9.  **The only demonstrated file transfer was a benign lab file.**
    `dummy-loot.txt` was explicitly labelled as dummy educational test
    data and stated that it contained no real sensitive information. The
    file was 306 bytes. The SHA-256 hash calculated on Windows matched
    the hash calculated on Kali after SCP transfer.

### Overall conclusion

The evidence supports a successful post-exploitation enumeration and a
successful, integrity-verified transfer of a deliberately created dummy
file over SSH. It does **not** demonstrate credential dumping,
extraction of real sensitive data, a successful SMBGhost exploit, a
completed network pivot, or execution as `NT AUTHORITY\SYSTEM` through
an exploit. The account was already operating with local
administrator-level privileges in the captured session.

---

## 2. Scope, Evidence Handling, and Limitations

The report is based on the 28 Phase 4 artifacts supplied in the
conversation. The evidence includes screenshots, command output files, a
dummy test-data file, Windows-side file metadata and hash output, and
Kali-side transfer verification.

The numbered sequence includes one Mimikatz launch screenshot uploaded
under the unnumbered filename `image(20261217-140219).webp`; it is
treated as the fifth chronological supporting image because it sits
between the system-information and persistence screenshots. The
additional `16-defender-status.txt` upload is byte-identical to the
numbered Defender status export and is treated as a duplicate, not a
twenty-ninth primary artifact.

### Evidence interpretation rules

- **Directly observed:** a command or result is visible in a
  screenshot or recorded in a text artifact.
- **Derived:** a value is calculated from the supplied output, such as
  the number of unique scheduled-task names.
- **Inferred:** an output format strongly suggests a command family,
  but the exact typed command was not captured. Inferred commands are
  explicitly labelled and are not represented as verbatim transcript.
- **Not established:** the relevant output is blank, missing, or
  insufficient to support a conclusion.

The screenshots and exports do not form a complete terminal transcript.
Consequently, this report preserves every command that is visibly
captured and separately lists probable source commands where the output
format suggests them. It does not invent missing command lines.

---

## 3. Laboratory and Target Profile

Attribute Observed result

---

Hostname `DESKTOP-C4D7HER`
Operating system Microsoft Windows 10 Pro
Version/build `10.0.18363.418`, build 18363
Architecture x64
Windows release identified in the lab data Version 1909
System manufacturer/model innotek GmbH / VirtualBox
Processor One Intel64 processor, approximately 1.896 GHz
Installed physical memory 4,096 MB
Domain/workgroup `WORKGROUP`
System time zone UTC+00:00
Network interfaces Two Intel PRO/1000 MT virtual adapters
Windows account shown `DESKTOP-C4D7HER\jarif`

The `systeminfo` output listed six installed hotfixes: `KB4515871`,
`KB4513661`, `KB4516115`, `KB4517245`, `KB4521863`, and `KB4517389`.

The system-information screenshot and the dummy test-data file both
identify the target as Windows 10 version 1909. The command-prompt
banner shows `10.0.18363.418`.

---

## 4. Detailed Findings

### 4.1 F-01 --- Local administrator token and extensive enabled privileges

**Severity:** High\
**Status:** Confirmed by the supplied token and account evidence

The current user was `desktop-c4d7her\jarif`. The group listing
included:

- `Mandatory Label\High Mandatory Level` --- SID `S-1-16-12288`
- `NT AUTHORITY\Local account and member of Administrators group` ---
  SID `S-1-5-114`
- `BUILTIN\Administrators` --- SID `S-1-5-32-544`
- `BUILTIN\Users` --- SID `S-1-5-32-545`

The local Administrators group listing contained the built-in
`Administrator` account and `jarif` (Microsoft Account-linked principal;
email address omitted from this report).

The local account inventory showed:

Account Enabled Observation

---

`Administrator` No Built-in administrator account disabled
`DefaultAccount` No Disabled
`Guest` No Disabled
`jarif` Yes Current interactive account; password required
`sshd` Yes Local account present; password required
`WDAGUtilityAccount` No Disabled

The `whoami /priv` screenshot showed the following 24 privileges in the
Enabled state:

1.  `SeIncreaseQuotaPrivilege`
2.  `SeSecurityPrivilege`
3.  `SeTakeOwnershipPrivilege`
4.  `SeLoadDriverPrivilege`
5.  `SeSystemProfilePrivilege`
6.  `SeSystemtimePrivilege`
7.  `SeProfileSingleProcessPrivilege`
8.  `SeIncreaseBasePriorityPrivilege`
9.  `SeCreatePagefilePrivilege`
10. `SeBackupPrivilege`
11. `SeRestorePrivilege`
12. `SeShutdownPrivilege`
13. `SeDebugPrivilege`
14. `SeSystemEnvironmentPrivilege`
15. `SeChangeNotifyPrivilege`
16. `SeRemoteShutdownPrivilege`
17. `SeUndockPrivilege`
18. `SeManageVolumePrivilege`
19. `SeImpersonatePrivilege`
20. `SeCreateGlobalPrivilege`
21. `SeIncreaseWorkingSetPrivilege`
22. `SeTimeZonePrivilege`
23. `SeCreateSymbolicLinkPrivilege`
24. `SeDelegateSessionUserImpersonatePrivilege`

**Assessment:** The account already had a high-privilege administrative
token. This is not evidence that Phase 4 escalated a standard user to
administrator; the captured token shows administrator-level access at
the time of collection.

**Recommendation:** Use a non-administrative account for routine work,
restrict membership in the local Administrators group, and review
whether all enabled privileges are necessary for the lab account.

### 4.2 F-02 --- Startup Run keys and persistence review

**Severity:** Informational / no suspicious entry confirmed\
**Status:** Run-key values observed

The current-user Run key contained:

```text
OneDrive
C:\Users\jarif\AppData\Local\Microsoft\OneDrive\OneDrive.exe /background
```

The local-machine Run key contained:

```text
SecurityHealth
C:\Windows\system32\SecurityHealthSystray.exe

VBoxTray
C:\Windows\system32\VBoxTray.exe
```

These entries are consistent with OneDrive, Windows Security
notifications, and VirtualBox Guest Additions. No unknown executable or
unusual user-writable path was identified in the displayed Run-key
output.

**Assessment:** The two Run-key locations reviewed did not show an
obvious malicious persistence entry. Other persistence locations were
not comprehensively tested by these two queries.

**Recommendation:** If a complete persistence assessment is required,
review services, WMI subscriptions, startup folders, Winlogon entries,
browser extensions, drivers, and other autorun locations using an
approved endpoint-audit process.

### 4.3 F-03 --- Scheduled-task inventory

**Severity:** Informational / further review only if new evidence
appears\
**Status:** Inventory captured

The screenshots show the PowerShell command:

```powershell
Get-ScheduledTask | Select-Object TaskName,TaskPath,State
```

The supplied verbose scheduled-task export contains 258 task records and
183 distinct task names. Repeated records are present in the export. The
displayed task set is predominantly made up of Windows maintenance,
Microsoft Edge update, OneDrive update, Defender, certificate,
update-orchestration, and other Microsoft tasks.

The reviewed task paths and actions did not reveal a clearly
attacker-created task launching PowerShell, a script host, or a binary
from a suspicious temporary directory. OneDrive updater tasks run from
the user's local application-data directory; that path is expected for
OneDrive and is not, by itself, evidence of malicious persistence.

**Assessment:** No clearly malicious scheduled task was confirmed in the
supplied inventory. The export should not be treated as proof that all
possible persistence mechanisms are absent.

### 4.4 F-04 --- Windows service inventory and remote administration

**Severity:** Medium to High, depending on network exposure\
**Status:** Service states captured; listening-port export incomplete

The service export contains 252 service rows:

Service state/start mode Count

---

Running 80
Stopped 172
Automatic 57
Manual 187
Disabled 8

Key services:

---

Service State Start mode Run account

---

`sshd` --- OpenSSH Running Automatic LocalSystem
SSH Server

`TermService` --- Stopped Manual NetworkService
Remote Desktop  
 Services

`WinRM` --- Windows Stopped Manual NetworkService
Remote Management

`RemoteRegistry` --- Stopped Disabled LocalService
Remote Registry

`mpssvc` --- Windows Running Automatic LocalService
Defender Firewall

`BFE` --- Base Running Automatic LocalService
Filtering Engine

`WinDefend` --- Running Automatic LocalSystem
Microsoft Defender  
 Antivirus

`WdNisSvc` --- Running Manual LocalService
Defender Network  
 Inspection Service

`LanmanServer` --- Running Automatic LocalSystem
Server

`LanmanWorkstation` Running Automatic NetworkService
--- Workstation

---

The dedicated remote-administration export also showed `sshd`
Running/Automatic, while `TermService` and `WinRM` were Stopped/Manual.
Its `LISTENING NETWORK PORTS` section was blank.

The successful SCP operation later in Phase 4 confirms that the SSH
service was reachable from Kali during the transfer. It does not replace
a complete listener and firewall audit.

**Assessment:** SSH was the active remote-administration path. Because
the service ran as LocalSystem, its exposure should be deliberately
constrained. The evidence does not show RDP or WinRM running.

**Recommendation:** Keep SSH restricted to the isolated lab interface
and trusted source IPs. Use key-based authentication where practical,
disable password authentication if the test design permits, review SSH
authentication logs, and stop/disable SSH when the lab no longer
requires it. Avoid granting remote users local administrator rights
unless explicitly required.

### 4.5 F-05 --- Credential Manager and LSASS protection

**Severity:** Medium --- important security state is unknown\
**Status:** Partially verified

The Credential Manager audit file stated:

```text
Currently stored credentials:

* NONE *
```

The LSASS audit identified:

```text
ProcessId  ExecutablePath
644        C:\Windows\system32\lsass.exe
```

However, the following result sections were blank:

- LSA Protection
- Credential Guard Configuration
- Device Guard Status

**Assessment:** No stored Credential Manager credentials were reported
by the supplied audit. The blank LSA Protection and Credential Guard
sections mean that the state of those protections cannot be confirmed.
An empty Credential Manager list does not prove that no credentials or
authentication material exist elsewhere on the host.

### 4.6 F-06 --- Mimikatz tool identification

**Severity:** Informational\
**Status:** Version verified; extraction not demonstrated

The screenshot shows Mimikatz 2.2.0 x64 opened on the Windows target.
The visible command was:

```text
version
```

The output identified:

```text
mimikatz 2.2.0 (arch x64)
Windows NT 10.0 build 18363 (arch x64)
```

The evidence does not show a successful credential-extraction command or
the display of passwords, NTLM hashes, Kerberos tickets, or other
secrets. The Mimikatz version check must therefore be described as tool
identification only.

**Important distinction:** The presence or launch of Mimikatz does not
establish that credentials were extracted. No credential dump should be
claimed in this report.

### 4.7 F-07 --- Microsoft Defender configuration

**Severity:** High\
**Status:** Multiple disabled protection settings confirmed in the
status export

The Defender status export showed that the Defender engine was present
and signatures were current:

Setting Recorded value

---

`AMRunningMode` Normal
`AMServiceEnabled` True
`AntivirusEnabled` True
`AntispywareEnabled` True
`DefenderSignaturesOutOfDate` False
Signature age 0 days
`RealTimeProtectionEnabled` False
`OnAccessProtectionEnabled` False
`BehaviorMonitorEnabled` False
`IoavProtectionEnabled` False
`NISEnabled` False
`IsTamperProtected` False
`SmartAppControlState` Off
`DeviceControlState` Disabled
`QuickScanOverdue` True
`FullScanRequired` False

The signature timestamp shown in the export was 17 December 2026 at
05:27:31. The `IsVirtualMachine` field reported False even though
`systeminfo` identified the hardware model as VirtualBox; this is an
inconsistency in the collected status fields and should not override the
system-information evidence.

**Assessment:** The antivirus engine and signatures were present, but
several real-time and behavioural protection controls were reported
disabled. A running `WinDefend` service does not mean real-time
protection was enabled.

**Recommendation:** Review the endpoint-protection policy and restore
real-time protection, on-access scanning, behaviour monitoring, IOAV
protection, Network Inspection, and Tamper Protection where supported.
Run a full scan after protection is restored. Verify the effective state
again after any policy or reboot changes.

### 4.8 F-08 --- NTLM and Pass-the-Hash-related settings

**Severity:** Medium --- configuration requires confirmation\
**Status:** Incomplete audit output

The Pass-the-Hash security file displayed `LmCompatibilityLevel` with a
recorded value of `1`. The adjacent `NoLmHash` display was not
sufficiently clear to establish its value. The `NTLM RESTRICTIONS` and
`SMB SERVER SECURITY` sections were blank.

A value of `LmCompatibilityLevel = 1` is a legacy-compatible setting
that allows LM/NTLM responses and requests NTLMv2 session security when
negotiated. It is weaker than enforcing NTLMv2-only behaviour. The
supplied output does not establish the full effective NTLM restriction
policy or SMB signing/encryption configuration.

**Recommendation:** Review the effective LAN Manager authentication
level and move to a stronger setting, normally NTLMv2-only or stricter,
after compatibility testing. Confirm SMB signing and other SMB server
security settings using a complete, non-empty audit.

### 4.9 F-09 --- Dual-network configuration and pivoting assessment

**Severity:** Medium --- potential exposure; pivot not demonstrated\
**Status:** Dual-homed configuration confirmed

The network audit recorded two active Intel PRO/1000 MT adapters:

---

Interface IPv4 address Gateway Notes

---

Ethernet `192.168.56.105` None shown Host-only-style
lab subnet

Ethernet 2 `10.0.3.15` `10.0.3.2` Default route
uses this
interface

---

The IPv4 routing table included:

```text
0.0.0.0/0       -> 10.0.3.2       Ethernet 2
192.168.56.0/24 -> on-link         Ethernet
10.0.3.0/24     -> on-link         Ethernet 2
```

The preceding Phase 3 report identifies the Kali host as
`192.168.56.102`. The Phase 4 SCP screenshot shows Kali connecting to
the Windows host at `192.168.56.105`.

**Assessment:** The target is connected to two IPv4 network segments.
This is relevant to pivoting risk, but no evidence shows Windows IP
forwarding enabled, a route being added through the target, a
proxy/tunnel being established, or a third host/network being accessed
through it. Therefore, **network pivoting was not proven**.

**Recommendation:** Keep the lab interfaces isolated, disable forwarding
unless specifically needed, restrict firewall rules per interface, and
document which virtual network each adapter is intended to serve.

### 4.10 F-10 --- Privileged-account inventory

**Severity:** High --- administrative access confirmed\
**Status:** Confirmed

The privileged-account audit recorded:

- Current user: `desktop-c4d7her\jarif`
- High Mandatory Level
- Membership in `BUILTIN\Administrators`
- Local Administrators members: built-in `Administrator` and `jarif`
- `jarif` account enabled
- `sshd` account enabled
- `Administrator`, `DefaultAccount`, `Guest`, and `WDAGUtilityAccount`
  disabled

The visible end of the PowerShell output pipeline included
`Format-Table -AutoSize` and an `Out-File` operation writing
`privileged-account-audit.txt` to the user's Desktop. The earlier
collection commands are not fully visible, so the report does not
reconstruct them as a verbatim script.

### 4.11 F-11 --- Controlled dummy-data creation and transfer

**Severity:** Informational --- successful lab validation\
**Status:** Confirmed

The test file contained:

```text
NEXORA PENETRATION TESTING LAB
================================
File Type: Dummy Test Data
Record ID: LAB-001
Purpose: Data Transfer Simulation
Target: Windows 10 Version 1909
Confidentiality: No real sensitive information
================================
This file is created for educational testing.
```

The file was created at:

```text
C:\Users\jarif\Desktop\dummy-loot.txt
```

An initial `Get-Item` attempt failed because the file did not yet exist
at the specified path. The file was then created again and the
subsequent metadata and hash operations succeeded.

Windows-side metadata:

Field Value

---

File `dummy-loot.txt`
Size 306 bytes
Path `C:\Users\jarif\Desktop\dummy-loot.txt`

The Kali screenshot shows the file being copied with SCP from
`jarif@192.168.56.105`. The transfer reached 100%. Kali then reported
306 bytes and calculated the SHA-256 hash.

**SHA-256 on Windows:**

```text
8863875f451dd679ab0a926ecca1c16f8afcb1abc98148fadc8ab8d3ca805d0f
```

**SHA-256 on Kali:**

```text
8863875f451dd679ab0a926ecca1c16f8afcb1abc98148fadc8ab8d3ca805d0f
```

The two hashes match exactly. This verifies the integrity of the
transferred dummy file.

The SCP client also displayed a warning that the SSH connection was not
using a post-quantum key-exchange algorithm. The warning did not prevent
the file transfer.

**Assessment:** A controlled transfer of a known dummy file was
successful. This is evidence of SSH connectivity and file-integrity
verification, not evidence that real credentials or sensitive data were
exfiltrated.

---

## 5. Chronological Command Ledger

The sequence below follows the order of the supplied Phase 4 evidence.
It is an evidence-order sequence, not a claim that every command has an
independently captured timestamp. Commands visible in screenshots are
reproduced as captured. Commands inferred from an output format are
separated in Section 6.

### 5.1 Windows Command Prompt --- identity and privilege enumeration

**01. Identify the current account**

```cmd
whoami
```

Observed result:

```text
desktop-c4d7her\jarif
```

**02. Enumerate privileges in the current token**

```cmd
whoami /priv
```

Observed result: 24 privileges were shown as Enabled.

**03. Enumerate group membership and integrity level**

```cmd
whoami /groups
```

Observed result: High Mandatory Level and membership in the local
Administrators group.

**04. Collect operating-system and host information**

```cmd
systeminfo
```

Observed result: Windows 10 Pro, build 18363, VirtualBox system model,
one processor, 4 GB RAM, and two network adapters.

### 5.2 Windows PowerShell --- host and persistence review

**05. Open PowerShell**

```cmd
powershell
```

**06. Confirm the hostname**

```powershell
hostname
```

Observed result:

```text
DESKTOP-C4D7HER
```

**07. Inspect the current-user Run key**

```powershell
Get-ItemProperty "HKCU:\Software\Microsoft\Windows\CurrentVersion\Run"
```

Observed result: OneDrive startup entry.

**08. Inspect the local-machine Run key**

```powershell
Get-ItemProperty "HKLM:\Software\Microsoft\Windows\CurrentVersion\Run"
```

Observed result: `SecurityHealth` and `VBoxTray` startup entries.

**09. Enumerate scheduled tasks and their state**

```powershell
Get-ScheduledTask | Select-Object TaskName,TaskPath,State
```

Observed result: Task names, task paths, and states were displayed
across multiple screenshots.

### 5.3 Credential, LSASS, Mimikatz, Defender, and security-setting review

**10. Credential Manager audit**

The supplied output stated that no stored credentials were present. The
exact typed command is not visible in the evidence.

**11. LSASS and LSA-protection audit**

The supplied output identified LSASS as PID 644. The exact collection
command is not visible. The LSA Protection, Credential Guard, and Device
Guard result sections were blank.

**12. Mimikatz version check**

```text
version
```

This command was entered at the Mimikatz prompt. The application was
Mimikatz 2.2.0 x64. The binary-launch command itself was not captured.

**13. Microsoft Defender status audit**

The output contains the properties normally returned by the Defender
status interface. The exact typed command is not visible in the supplied
screenshot or text file.

**14. NTLM/Pass-the-Hash security audit**

The file recorded `LmCompatibilityLevel` as `1`, but the exact query
command was not captured. The NTLM restriction and SMB security sections
were blank.

**15. Remote-administration service audit**

The output recorded the states of `sshd`, `TermService`, and `WinRM`.
The exact collection command was not captured. The listening-port
section was blank.

### 5.4 Network and privileged-account audit

**16. Network adapter, IP, and route inventory**

The output contains adapter names, interface indexes, IP configuration,
and IPv4 routes. The exact typed commands are not preserved in the
supplied evidence.

**17. Privileged-account audit output**

The screenshot shows the end of a PowerShell formatting/export pipeline:

```powershell
Format-Table -AutoSize
} | Out-File "$env:USERPROFILE\Desktop\privileged-account-audit.txt" -Encoding utf8 -Width 250
```

The preceding collection statements are cut off and cannot be reproduced
accurately.

### 5.5 Windows PowerShell --- create and verify the dummy file

**18. Create the dummy test file**

The visible here-string operation was:

```powershell
@"
NEXORA PENETRATION TESTING LAB
================================
File Type: Dummy Test Data
Record ID: LAB-001
Purpose: Data Transfer Simulation
Target: Windows 10 Version 1909
Confidentiality: No real sensitive information
================================
This file is created for educational testing.
"@ | Set-Content "$env:USERPROFILE\Desktop\dummy-loot.txt" -Encoding UTF8
```

**19. Assign the file path to a variable**

```powershell
$file = "$env:USERPROFILE\Desktop\dummy-loot.txt"
```

**20. Retrieve file metadata and write it to an output file**

```powershell
Get-Item $file |
    Select-Object Name,Length,FullName |
    Out-File "$env:USERPROFILE\Desktop\windows-file-details.txt"
```

The first recorded attempt failed with `PathNotFound` because the dummy
file did not exist at that point. After the file was created again, the
metadata operation succeeded.

**21. Calculate the Windows-side SHA-256 hash**

```powershell
Get-FileHash $file -Algorithm SHA256 |
    Out-File "$env:USERPROFILE\Desktop\windows-file-hash.txt"
```

The output file recorded the hash shown in Finding F-11.

### 5.6 Kali Linux --- SCP transfer and integrity verification

**22. Copy the dummy file from Windows to the current Kali directory**

```bash
scp 'jarif@192.168.56.105:C:/Users/jarif/Desktop/dummy-loot.txt' .
```

Observed result: password prompt displayed; transfer reached 100% and
transferred 306 bytes.

**23. Confirm the received file size**

```bash
stat -c '%n - %s bytes' dummy-loot.txt
```

Observed result:

```text
dummy-loot.txt - 306 bytes
```

**24. Calculate the received file's SHA-256 hash**

```bash
sha256sum dummy-loot.txt
```

Observed result matched the Windows-side SHA-256 hash.

**25. Generate a consolidated transfer-verification record**

The screenshot shows this shell block:

```bash
{
    echo "===== DATA TRANSFER VERIFICATION ====="
    date
    echo ""
    echo "===== FILE SIZE ====="
    stat -c '%n - %s bytes' dummy-loot.txt
    echo ""
    echo "===== SHA256 HASH ====="
    sha256sum dummy-loot.txt
} | tee transfer-verification.txt
```

The resulting `transfer-verification.txt` recorded the date, 306-byte
file size, and matching SHA-256 value.

---

## 6. Commands and Collection Steps Not Captured Verbatim

Several text files contain valid output but do not include the command
that generated it. These are not silently inserted into the
chronological command transcript.

---

Evidence area What the output Command status
establishes

---

Verbose scheduled-task Detailed task metadata Exact command not shown;
export and actions `schtasks /query /fo LIST /v`
is a likely source based on the
output format, but is not
verified as the typed command

Windows services Service name, display Exact command not shown
name, state, start mode,
account, executable path

Credential Manager No stored credentials `cmdkey /list` is a likely
reported source, but not captured
verbatim

LSASS/LSA protection LSASS PID and executable Exact command not shown
path; protection  
 sections blank

Defender status Defender status `Get-MpComputerStatus` is a
properties likely source, but not captured
verbatim

NTLM/SMB security `LmCompatibilityLevel` Exact query command not shown
value and incomplete  
 headings

Remote administration `sshd`, RDP, and WinRM Exact collection command not
service states; blank shown
port section

Network pivoting audit Adapters, IP addresses, Exact collection commands not
and IPv4 routes shown

Privileged-account User, groups, local Only the end of the
audit Administrators, and formatting/export pipeline is
local users visible

---

The probable command forms above are included only to explain how the
output may have been generated. They are not claimed as verified
execution history.

---

## 7. Security Assessment Summary

---

ID Finding Severity Evidence-based conclusion

---

F-01 Current user has High Confirmed by group and
local privilege output
administrator-level  
 token

F-02 Defender real-time High Confirmed by Defender status
and behavioural export
protections disabled

F-03 SSH service running Medium--High Confirmed; impact depends on
automatically as network exposure and access
LocalSystem controls

F-04 Legacy NTLM Medium `LmCompatibilityLevel = 1`;
compatibility value full policy incomplete

F-05 Dual-homed network Medium Confirmed; no actual pivot
configuration demonstrated

F-06 Credential Manager Unknown / No saved credentials
and LSASS protection follow-up reported; LSA/Credential
state Guard sections blank

F-07 Run-key and Informational No clearly malicious entry
scheduled-task confirmed in the supplied
persistence review output

F-08 Mimikatz execution Informational Version check only; no
credential extraction shown

F-09 Dummy file transfer Successful lab SCP transfer and SHA-256
test integrity match confirmed

F-10 SSH post-quantum KEX Low / hardening Client reported that the
warning negotiated connection did not
use a post-quantum KEX
algorithm

---

Severity is an assessment of the observed lab configuration, not a CVSS
score. SSH risk depends on whether the service is reachable outside the
isolated test network.

---

## 8. Recommended Remediation and Follow-Up

### Priority 1 --- Restore endpoint protection

- Investigate why real-time protection, on-access protection,
  behaviour monitoring, IOAV protection, Network Inspection, and
  Tamper Protection were disabled.
- Restore supported protection controls through the approved Windows
  Security or policy-management process.
- Update Defender signatures and run a full scan.
- Recollect the Defender status output and compare it with the current
  evidence.

### Priority 2 --- Reduce administrative exposure

- Review whether `jarif` requires local Administrators membership for
  routine work.
- Use a standard account for ordinary activity.
- Review the enabled `SeDebugPrivilege`, `SeImpersonatePrivilege`,
  `SeBackupPrivilege`, `SeRestorePrivilege`, and
  `SeTakeOwnershipPrivilege` assignments.
- Confirm that the `sshd` local account is required and appropriately
  restricted.

### Priority 3 --- Harden SSH remote access

- Restrict inbound SSH to the intended host-only lab network and
  trusted source address.
- Prefer key-based authentication where compatible with the lab.
- Review SSH authentication logs and failed-login activity.
- Confirm the exact listener address and port with a fresh
  listener/firewall audit.
- Disable the service when remote access is no longer needed.
- Update the OpenSSH client and server to versions supporting modern
  hybrid/post-quantum key exchange where available.

### Priority 4 --- Strengthen NTLM and SMB settings

- Review the effective LAN Manager authentication level.
- Prefer NTLMv2-only or stricter policy after compatibility testing.
- Verify whether LM hashes are prevented from being stored.
- Collect complete NTLM restriction and SMB server-security output,
  including signing requirements and protocol settings.

### Priority 5 --- Complete the protection and network evidence

- Re-run the LSA Protection, Credential Guard, and Device Guard audit
  with commands that return explicit values.
- Collect a complete TCP listener inventory and correlate it with
  Windows Firewall rules.
- Verify that IP forwarding is disabled unless the lab specifically
  requires it.
- Test only the intended lab routes and document whether any pivot
  path is actually established.
- Review additional persistence locations if the engagement scope
  requires a comprehensive persistence audit.

---

## 9. Evidence Gaps and Explicit Non-Findings

The following points must remain qualified:

1.  The blank listening-port output does not establish which ports were
    listening at collection time. The successful SCP transfer
    independently confirms that SSH connectivity worked for the
    transfer.
2.  Blank LSA Protection and Credential Guard sections do not mean those
    controls were disabled; their state is unknown from this evidence.
3.  The empty Credential Manager result does not prove that no
    credentials existed in LSASS, browser stores, files, or other
    locations.
4.  Mimikatz version output does not prove credential extraction.
5.  The dual-NIC configuration does not prove successful network
    pivoting.
6.  The dummy-file SCP transfer does not prove that real data was
    collected or exfiltrated.
7.  No Phase 4 evidence demonstrates execution as `NT AUTHORITY\SYSTEM`
    through an exploit.
8.  The Phase 3 report explicitly states that SMBGhost exploitation was
    not confirmed. The successful SSH access and Phase 4 SCP transfer
    must not be attributed to a successful SMBGhost exploit.
9.  The exact source commands for several generated audit files were not
    captured. Those commands are identified as missing or inferred
    rather than fabricated.

---

## 10. Relationship to Phase 3

The preceding Phase 3 report records that SMBGhost/CVE-2020-0796 was
investigated, but the supplied Phase 3 evidence did not establish a
successful SMBGhost exploit or Meterpreter session. OpenSSH Server was
configured as an alternative remote-administration method.

That report records the following Windows commands for the earlier SSH
setup:

```powershell
Add-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0
Start-Service sshd
Set-Service sshd -StartupType Automatic
```

These are **Phase 3 context commands**, not new commands from the 28
Phase 4 artifacts. They explain why the Phase 4 service inventory shows
OpenSSH running automatically and why the later SCP transfer could be
performed.

---

## 11. Primary Evidence Index --- 28 Artifacts

---

                           No. Supplied artifact                      Evidence covered

---

                            01 `01-post-exploit.webp`                 `whoami` and
                                                                      `whoami /priv`

                            02 `02-post-exploit.webp`                 `whoami /groups`

                            03 `03-sys-info.webp`                     `systeminfo` --- host,
                                                                      OS, CPU, memory

                            04 `04-sys-info.webp`                     `systeminfo` ---
                                                                      network adapters and
                                                                      addresses

                            05 `image(20261217-140219).webp`          Supporting Mimikatz
                                                                      launch/prompt
                                                                      screenshot; uploaded
                                                                      without a numbered
                                                                      filename

                            06 `06-persis-assess.webp`                Hostname and HKCU/HKLM
                                                                      Run-key inspection

                            07 `07-is-tasks.webp`                     Scheduled-task names,
                                                                      paths, and states

                            08 `08-is-tasks.png`                      Scheduled-task listing
                                                                      continuation

                            09 `09-is-tasks.webp`                     Scheduled-task listing
                                                                      continuation

                            10 `10-is-tasks.png`                      Scheduled-task listing
                                                                      continuation

                            11 `11-scheduled-tasks.txt`               Detailed scheduled-task
                                                                      export

                            12 `12-windows-services.txt`              Windows service
                                                                      inventory

                            13 `13-credential-manager-audit.txt`      Stored Credential
                                                                      Manager credentials

                            14 `14-lsass-security-audit.txt`          LSASS process and
                                                                      LSA/Credential Guard
                                                                      audit

                            15 `15-mimikatz.webp`                     Mimikatz 2.2.0 x64
                                                                      version output

                            16 `16-defender-status(1).txt`            Microsoft Defender
                                                                      status

                            17 `17-pass-the-hash-security.txt`        LSA/NTLM/SMB security
                                                                      settings

                            18 `18-remote-administration-audit.txt`   SSH, RDP, WinRM, and
                                                                      listening-port audit

                            19 `19-network-pivoting-audit(1).txt`     Network adapters, IP
                                                                      configuration, and IPv4
                                                                      routes

                            20 `20-privileged-account-audit.txt`      Current user, groups,
                                                                      Administrators, and
                                                                      local accounts

                            21 `21-dummy-loot.txt`                    Original dummy lab test
                                                                      data

                            22 `22-record-file-size.webp`             Dummy-file creation,
                                                                      initial path error,
                                                                      metadata, and hash
                                                                      commands

                            23 `23-transfer-to-kali.webp`             SCP transfer and
                                                                      Kali-side size/hash
                                                                      checks

                            24 `24-windows-file-details.txt`          Windows-side file
                                                                      metadata

                            25 `25-dummy-loot.txt`                    Copy of dummy lab test
                                                                      data

                            26 `26-windows-file-hash.txt`             Windows-side SHA-256
                                                                      output

                            27 `27-verifi-command.png`                Kali verification
                                                                      script using `date`,
                                                                      `stat`, `sha256sum`,
                                                                      and `tee`

                            28 `28-transfer-verification.txt`         Final
                                                                      transfer-verification
                                                                      record

---

**Duplicate note:** An additional `16-defender-status.txt` file was also
present. It was byte-identical to `16-defender-status(1).txt` and was
treated as duplicate corroboration.

---

## 12. Final Professional Conclusion

Phase 4 successfully documented the post-access state of the Windows 10
laboratory host. The collected evidence confirms that the active `jarif`
session had local administrator-level privileges, the machine had two
active network interfaces, OpenSSH was configured as an automatic
LocalSystem service, and a benign dummy file was transferred to Kali
with a matching SHA-256 hash.

The most important security concern is the Defender configuration:
several real-time and behavioural protection controls were reported
disabled even though the Defender engine and signatures were present.
The local administrator token, automatic SSH service, and legacy NTLM
compatibility value also warrant review.

The evidence does not show credential extraction, real-data
exfiltration, a completed network pivot, or a successful SMBGhost
exploit. The report therefore records a **successful post-exploitation
enumeration and controlled SSH file-transfer validation**, with
additional security-control verification and remediation still required.

**Final Phase 4 disposition:** Post-exploitation evidence collected;
dummy-file transfer integrity verified; defensive hardening and several
audit gaps remain open.

---

## Appendix A --- Complete Command Register for Assessments 2--5

This appendix consolidates the exact command lines preserved for the
four requested assessment areas. Each command is listed once even if it
appears in more than one screenshot. **Captured / executed** means the
command itself is visible in the supplied screenshots or is documented
as typed with its result. **Output-only / unverified** means an output
file exists, but the exact command typed to produce it is not preserved.
No unverified command is represented as executed.

### A.1 Persistence Assessment

**Captured / executed commands**

```powershell
hostname
Get-ItemProperty "HKCU:\Software\Microsoft\Windows\CurrentVersion\Run"
Get-ItemProperty "HKLM:\Software\Microsoft\Windows\CurrentVersion\Run"
Get-ScheduledTask | Select-Object TaskName,TaskPath,State
```

The `powershell` command was also entered from Command Prompt to open
Windows PowerShell before the persistence review:

```cmd
powershell
```

**Output-only / unverified commands**

- The verbose scheduled-task export is present as
  `11-scheduled-tasks.txt`, but its originating command is not shown.
  `schtasks /query /fo LIST /v` is a possible source based on the output
  format; it is **not verified as the command typed**.
- The Windows service inventory is present as `12-windows-services.txt`,
  but its originating command is not shown. A service-enumeration command
  discussed for this purpose is not proof of the exact command executed.
- No result for a 32-bit `WOW6432Node` Run-key query is present in the
  28 primary Phase 4 artifacts, so no such query is claimed here.

### A.2 Credential Security Assessment

**Captured / executed command**

The only Mimikatz command visible in the supplied screenshot was entered
at the Mimikatz prompt:

```text
version
```

It identified Mimikatz 2.2.0 x64. No credential-dumping command or
credential-extraction output is present in the evidence.

**Output-only / unverified commands**

- `13-credential-manager-audit.txt` reports that no stored credentials
  were present, but the exact command used to create the file is not
  visible.
- `14-lsass-security-audit.txt` identifies LSASS as PID 644. Its LSA
  Protection, Credential Guard, and Device Guard sections are blank; the
  exact collection command is not visible.
- `16-defender-status(1).txt` contains Defender status properties, but
  the exact command that generated the export is not visible.
- `cmdkey /list` and `Get-MpComputerStatus` were discussed as possible
  ways to obtain related information. They are **not verified as typed
  commands** in the supplied evidence.

### A.3 Lateral Movement --- Theory, Privileges, and Remote Administration

**Captured / executed identity and host commands**

```cmd
whoami
whoami /priv
whoami /groups
systeminfo
```

**Captured / executed SSH setup commands (Phase 3 context)**

These commands were used to install and enable OpenSSH Server on the
Windows target before the Phase 4 remote-administration and SCP checks:

```powershell
Add-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0
Start-Service sshd
Set-Service sshd -StartupType Automatic
```

The later Phase 4 evidence shows `sshd` running automatically and the
SCP transfer succeeding. The Kali-side interactive SSH connection
command is not visible in the submitted evidence. The example
`ssh jarif@192.168.56.105` is therefore **not claimed as a verified
executed command**.

**Output-only / unverified commands**

- `17-pass-the-hash-security.txt` contains the `LmCompatibilityLevel`
  result and empty NTLM/SMB headings, but not the originating command.
- `18-remote-administration-audit.txt` contains service-state output and
  a blank listening-port section, but not the originating command.
- `19-network-pivoting-audit(1).txt` contains adapter, IP-configuration,
  and IPv4-route output, but not the originating commands.
- `20-privileged-account-audit.txt` preserves only the end of its
  PowerShell pipeline:

```powershell
Format-Table -AutoSize
} | Out-File "$env:USERPROFILE\Desktop\privileged-account-audit.txt" -Encoding utf8 -Width 250
```

The preceding account/group collection statements are cut off and
cannot be reproduced accurately.

No Pass-the-Hash operation or network pivot command is shown in the
Phase 4 evidence. Those topics were assessed theoretically; the report
does not claim that either action was performed.

### A.4 Data / Loot Exfiltration Simulation

**Create the dummy file on Windows**

```powershell
@"
NEXORA PENETRATION TESTING LAB
================================
File Type: Dummy Test Data
Record ID: LAB-001
Purpose: Data Transfer Simulation
Target: Windows 10 Version 1909
Confidentiality: No real sensitive information
================================
This file is created for educational testing.
"@ | Set-Content "$env:USERPROFILE\Desktop\dummy-loot.txt" -Encoding UTF8
```

**Set the file path variable**

```powershell
$file = "$env:USERPROFILE\Desktop\dummy-loot.txt"
```

**Read file metadata and save it**

```powershell
Get-Item $file |
    Select-Object Name,Length,FullName |
    Out-File "$env:USERPROFILE\Desktop\windows-file-details.txt"
```

This command was first attempted before the file existed and returned a
`PathNotFound` error. It was run again after the dummy file was created.

**Calculate the Windows-side SHA-256 hash**

```powershell
Get-FileHash $file -Algorithm SHA256 |
    Out-File "$env:USERPROFILE\Desktop\windows-file-hash.txt"
```

**Copy the dummy file from Windows to Kali**

```bash
scp 'jarif@192.168.56.105:C:/Users/jarif/Desktop/dummy-loot.txt' .
```

**Check the received file size on Kali**

```bash
stat -c '%n - %s bytes' dummy-loot.txt
```

**Calculate the received file's SHA-256 hash on Kali**

```bash
sha256sum dummy-loot.txt
```

**Create the consolidated Kali transfer-verification record**

```bash
{
    echo "===== DATA TRANSFER VERIFICATION ====="
    date
    echo ""
    echo "===== FILE SIZE ====="
    stat -c '%n - %s bytes' dummy-loot.txt
    echo ""
    echo "===== SHA256 HASH ====="
    sha256sum dummy-loot.txt
} | tee transfer-verification.txt
```

The transferred dummy file was 306 bytes. The Windows-side and Kali-side
SHA-256 values matched:

```text
8863875f451dd679ab0a926ecca1c16f8afcb1abc98148fadc8ab8d3ca805d0f
```

### A.5 Command Coverage Boundary

The following source commands remain unavailable as exact execution
records: the Windows service inventory command; the Credential Manager
collection command; the LSASS/LSA Protection/Credential Guard/Device
Guard collection block; the Defender status command; the NTLM/SMB policy
query; the remote-administration/listener query; the network adapter/IP/
route queries; and the beginning of the privileged-account collection
pipeline. Their output files are retained as evidence, but their source
commands are not fabricated in this report.

# Final Summary and Overall Assessment

The penetration testing assessment was conducted in an isolated
VirtualBox laboratory using Kali Linux as the attacker machine and
Windows 10 Pro (Version 1909, Build 18363.418) as the target machine.
The assessment covered reconnaissance, scanning and enumeration,
exploitation and remote-access validation, and post-exploitation
security assessment.

## Phase 1 -- Reconnaissance

The laboratory network was identified, and the target Windows machine
was successfully located at `192.168.56.105`. The Kali Linux machine was
identified at `192.168.56.102`, and the observed subnet was
`192.168.56.0/24`. The target operating system and build information
were also collected successfully.

## Phase 2 -- Scanning and Enumeration

Nmap was used to identify active hosts, discover open ports, and
investigate available services. The full TCP scan identified port `7680`
as open, while the remaining 65,534 TCP ports were reported as filtered.
Additional Windows-side evidence suggested that the open port might be
associated with the Delivery Optimization service.

However, SMB enumeration and vulnerability scanning could not be
completed successfully because of network filtering and Nmap execution
errors. Therefore, this phase was partially completed.

## Phase 3 -- Exploitation and Remote Access Validation

The assessment investigated the SMBGhost vulnerability (CVE-2020-0796).
Although SMB port 445 eventually became accessible and SMB 3.1.1 was
identified, successful exploitation could not be verified. No
Meterpreter session or successful SMBGhost exploitation result was
obtained.

As an alternative remote-access method, Windows OpenSSH Server was
installed and configured. Remote command-line access was subsequently
demonstrated through the SSH-enabled environment.

## Phase 4 -- Post-Exploitation Assessment

The target system was examined for account privileges, persistence
mechanisms, scheduled tasks, credential-storage indicators, LSASS
protection, endpoint security, NTLM configuration, remote-administration
services, and network configuration.

The assessment confirmed that the active `jarif` account possessed local
administrator-level privileges and had 24 enabled privileges. The system
also contained two active network interfaces, indicating a dual-homed
configuration.

The persistence review did not identify an obvious malicious entry in
the examined Run keys or scheduled tasks. The Credential Manager audit
reported no stored credentials, while the protection status of LSA
Protection and Credential Guard remained unverified. Mimikatz 2.2.0 was
identified, but no successful credential extraction was demonstrated.

One of the most significant findings was the Microsoft Defender
configuration. Although the antivirus engine and signatures were
present, several important security protections, including real-time
protection, on-access protection, behaviour monitoring, IOAV protection,
and Network Inspection, were reported as disabled. The assessment also
identified a legacy NTLM compatibility setting that requires further
security review.

Finally, a controlled file-transfer simulation was performed using a
deliberately created dummy file. The 306-byte file was successfully
transferred from Windows to Kali Linux using SCP. The SHA-256 hashes
calculated on both machines matched exactly, confirming successful
transfer and file integrity.

## Overall Outcome

The assessment successfully demonstrated network reconnaissance, host
and service enumeration, SSH-based remote access, post-access security
auditing, and integrity-verified file transfer within the laboratory
environment.

However, the available evidence does not establish successful SMBGhost
exploitation, credential dumping, extraction of real sensitive
information, privilege escalation through an exploit, or successful
network pivoting. The file-transfer activity involved only deliberately
created dummy data.

The most important security improvements identified are:

- Restore and verify Microsoft Defender protections.
- Reduce unnecessary local administrator privileges.
- Strengthen NTLM and SMB security configurations.
- Restrict SSH access to trusted laboratory hosts and disable it when
  no longer required.
- Verify LSASS, LSA Protection, and Credential Guard security states.
- Review the dual-network configuration and confirm that IP forwarding
  is disabled unless required.
- Complete the outstanding service, firewall, and persistence audits.

## Final Assessment Verdict

The four documented phases produced meaningful technical findings and
successfully demonstrated controlled remote access and post-exploitation
validation. However, vulnerability exploitation remained unconfirmed,
several security checks require further verification, and remediation is
still necessary before the environment can be considered adequately
hardened.

The assessment should therefore be considered **partially completed,
with successful reconnaissance, remote-access validation, and
post-exploitation evidence collection**, rather than a fully successful
exploitation exercise.
