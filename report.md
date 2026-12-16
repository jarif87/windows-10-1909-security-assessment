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
