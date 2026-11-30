---
type: fuente
status: leído
year: 2012
aliases:
- Fuente ISO 27037
- ISO/IEC 27037:2012
tags:
- fuente
- forense-digital
description: ISO/IEC 27037 — identificación, recolección, adquisición y preservación de evidencia digital
---

# ISO/IEC 27037:2012 — Quick Study Guide

> Guidelines for **identification, collection, acquisition and preservation** of potential digital evidence.
> Source PDF: *Information technology — Security techniques — Guidelines for identification, collection, acquisition, and preservation of digital evidence*

## TL;DR

- It covers only the **first four steps** of the evidence lifecycle: **identify → collect → acquire → preserve**. It does **not** cover analysis, presentation or legal admissibility.
- It is **tool-agnostic**: the credibility comes from the **methodology** and **qualified people**, not from a specific product.
- Everything hinges on three principles — **relevance, reliability, sufficiency** — and four properties of the work — **auditable, justifiable, repeatable, reproducible**.
- Golden rules: *document everything*, *touch the original as little as possible*, *prove integrity with a hash*, *keep the chain of custody unbroken*, *never act beyond your competence*.
- It is **guidance, not law**: local rules of evidence always win.

## Who does the work

| Role | Meaning | Key point |
|---|---|---|
| **DEFR** — Digital Evidence First Responder | Person **authorized, trained and qualified** to act first at the scene and perform collection and acquisition | If one of the three (authority / training / qualification) is missing, local law and organizational policy decide |
| **DES** — Digital Evidence Specialist | Can do everything a DEFR does **plus** has specialized skills | Niche skills: network acquisition, RAM acquisition, OS internals, mainframes |

> Answering the margin note "investigate the differences between the profiles": a DEFR is the *generalist at the scene*; a DES is the *specialist who backs the DEFR up* for hard technical cases. Annex A gives a competence matrix (awareness → knowledge → skill) for four areas: identification, collection, acquisition, preservation.

## The four processes

| Process | What it is | Output |
|---|---|---|
| **Identification** | Search for, recognize and **document** potential digital evidence (physical + logical form; hidden or small devices; cloud/NAS/SAN add a "virtual" component) | Inventory of sources, prioritized by volatility |
| **Collection** | **Physically removing** devices that may hold evidence from their original place to a lab/controlled place | Sealed, labeled, packed devices + related items (e.g. passwords on paper, chargers) |
| **Acquisition** | **Creating a copy** of the data (full disk, partition, selected files) and documenting the method | *Digital evidence copy* + verification value (hash) |
| **Preservation** | Safeguarding integrity and original condition through the whole process (starts at identification) | Secure storage, intact chain of custody |

Collection vs. acquisition decision (Figure 1 in the standard) depends on: **volatility**, **full-disk encryption** (keys may live in RAM), **system criticality**, **legal requirements**, and **resources** (storage, staff, time). Then split by **powered on / powered off**.

## Principles and required qualities

- **Relevance** – you can show *why* each item was acquired (it can help prove/disprove something in the case).
- **Reliability** (fiabilidad) – processes are **auditable and repeatable**; results **reproducible**.
- **Sufficiency** – gather *enough* to investigate properly; you don't always need everything.

| Quality | Definition |
|---|---|
| **Auditability** | An independent assessor can evaluate what you did because you documented it |
| **Justifiability** | You can explain why this action/method was the best option |
| **Repeatability** | Same procedure + same tools + same conditions → same results, at any later time |
| **Reproducibility** | Same method but **different** tools/conditions/operator → same results |

Also: processes must be **validated before use**; preservation is **not always non-intrusive**; if a hash can't be verified (live system, bad sectors, little time) → use the best available method and **document + justify**.

## Volatility — what to grab first

```
Most volatile ─────────────────────────────────► Least volatile
RAM, swap, running processes, network connections, clock  →  disk  →  removable media / archives
```

- Collect volatile data **before** powering off (encryption keys, decrypted apps, passwords live in RAM).
- Never trust the live host OS/programs → use **trusted, validated, statically linked tools**.
- Unplugging power destroys volatile data; a UPS can also change data if the wall end is pulled first.

## Chain of custody (6.1)

Start at collection/acquisition; keep for the entire life of the evidence (and after, per local law). Minimum record:

1. **Unique evidence ID**
2. **Who** accessed it, **when and where**
3. **Who checked it in/out** of the preservation facility, and when
4. **Why** (case + purpose + authority)
5. **Any unavoidable change**, who made it and why

## At the scene (6.2)

- Secure the area; identify who is in charge; keep people away from devices and power sources; log everyone present.
- **If on, don't switch off. If off, don't switch on.**
- Photograph/sketch the scene, all cables and ports in original position; label ports and cables.
- Look for post-its, notebooks, manuals with passwords/PINs. Remember evidence may be in distributed/virtualized storage.
- **Risk assessment**: personnel safety (violence, weapons, booby traps) and evidence risk (remote wipe, logic bombs).

## Documentation, briefing, competence

- **Document every action** (6.6): device time vs. reliable time source, on-screen content (malware can masquerade as known software), device movement, all unique identifiers (serials, marks).
- **Briefing** (6.7): incident type/time, investigation plan, tools needed, legal limits (warrants), team roles, **turn off Wi-Fi/Bluetooth on your own devices**, avoid **bias** (e.g. copying one PC and ignoring another that holds exculpatory evidence).
- **Competence** (6.4): "the best toolset doesn't guarantee quality if the DEFR isn't competent"; maintain and demonstrate skills.
- Circumstances where collecting may be impractical (6.5): no legal right; mission-critical or life-safety systems; server too large (data centre/RAID); device also serves innocent users; covert operation.

## Handling specific situations

### Standalone computers, peripherals, storage media (7.1)

| State | Baseline actions | Extra actions |
|---|---|---|
| **Powered ON – collection** | Consider acquiring volatile data first; unplug from the **device end** (not the wall); **label/disconnect cables, label ports**; tape over the power switch | Laptop: **remove battery first**, then adapter; tape floppy slot; retract CD/DVD trays and note contents; beware boot media (BIOS boot order) |
| **Powered OFF – collection** | Same cable/port/tape steps | Confirm laptop is really off (not standby); ground before removing a disk in the field; label as *suspect disk* with make/model/serial/size |
| **Powered ON – acquisition** | Volatile first (RAM, processes, connections, time); **live acquisition** (console or remote); hash logical containers; image non-volatile with a **validated imaging tool** to prepared media | Encryption suspected → acquire RAM; use trusted time source; consider tying DEFR to evidence (digital signature, biometrics, photo) |
| **Powered OFF – acquisition** | Confirm off → remove storage → label → image with validated tool | Easier: no volatile data |
| **Mission-critical / too large** | **Live and/or partial (logical) acquisition** of identified folders/files | Reasons: system too big, too critical, warrant limits, only some data relevant |

Digital storage media are usually the **lowest priority** (least volatile) but often hold the key evidence. **Preservation** = seal with hash/digital signature so copies are provably equal to originals; protect confidentiality, integrity, availability.

### Networked devices (7.2)

- Data "could be anywhere on the network" → identify **services and dependencies** before disconnecting.
- Isolate from the network **only when safe** (won't overwrite evidence or break critical systems). Capture volatile data (processes, connections, memory) **first**; the host OS may lie.
- Mobile devices: identify with **IMEI** (15 digits: manufacturer/model/country), **ESN**, reverse lookup of number.
- Keep the device powered while volatile; isolate radio with: **jammer** (may be illegal / affect medical gear), **Faraday tent/cage**, **surrogate SIM(U)**, or ask the carrier to disable services. Validate any shielding, including cables.
- Don't introduce your own Wi-Fi/Bluetooth into the scene; two images of a live phone may **not** hash-match (clock changes) → use alternative comparison.
- Treat a collected device as standalone; during examination treat it as networked.

### CCTV (7.3)

Check system time vs. correct time and note the offset; find retention/overwrite schedule; **write-protect**. Acquisition options in order of preference: (1) burn to optical, (2) external storage, (3) over network, (4) vendor export to MPEG/AVI (**last resort**, recompression loses data), (5) analog copy of output. If impractical, **swap the DVR disk** with a blank/cloned one, or remove the whole system (last resort). The acquired file becomes the **master copy**; verify it plays elsewhere (proprietary formats).

## Packing, storage and transport (6.9)

- Protect from **loss, alteration, spoliation**: shock, vibration, heat, humidity, magnetic/electric fields, UV, static.
- **Anti-static bags** for static-sensitive devices; **Faraday bag** for phones (may drain battery → supply power).
- **Tamper-evident labels**, DEFR signs the seal; never label mechanical parts or hide serials.
- Keep devices with volatile data on power (check batteries regularly).
- **Never leave evidence unattended in transit**; keep chain of custody; encrypt if not carried by the DEFR; control humidity/temperature/UV in the vehicle.
- Evidence store: physical access control, surveillance/intrusion detection, no magnetic fields/dust/humidity.

## Key definitions (Section 3)

| Term | Short meaning |
|---|---|
| **Digital evidence copy** | Copy made to preserve reliability, **including the verification means** |
| **Verification function** | Confirms two data sets are identical (typically hashes: MD5, SHA-1… "other methods possible") |
| **Image** | Bit-by-bit copy of storage (also includes deleted data) |
| **Spoliation** | Making/allowing changes that **reduce evidentiary value** |
| **Tampering** | **Deliberate** spoliation |
| **Volatile data** | Easily changed/lost (RAM, dynamic IPs) |
| **Timestamp / System time** | Point in time vs. a common reference / OS clock |
| **Unallocated space** | Not assigned by the OS, may still hold data |

## Annex B — minimum documentation to transfer evidence across jurisdictions

Authority name/address · DEFR's authorization, training and qualifications · purpose of the examination · actions taken · who did what and when · chain of custody · list of evidence and media · info on tests/examinations used to create the copy. Jurisdiction may add: expert-witness code acknowledgement, court order.

## Common pitfalls

- Switching a live machine off "to be safe" → RAM, keys and sessions lost.
- Trusting the live OS or its binaries; not documenting tool footprint.
- Skipping the hash or not recording the clock offset.
- Un-labeled cables/ports → can't rebuild the system.
- Letting someone (or your own phone's Wi-Fi) touch the device.
- Acting outside competence or outside the warrant.

## Acronyms

DEFR, DES, ISIRT (incident response team), IMEI, ESN, SIM/USIM, PIN/PUK, RAID, NAS, SAN, UPS, MD5, SHA, CCTV, GSM.

## References (verified)

**Standards / official**
- ISO — [ISO/IEC 27037:2012 catalogue page](https://www.iso.org/standard/44381.html)
- ISO — [ISO/IEC 27042:2015 Analysis and interpretation of digital evidence](https://www.iso.org/standard/44406.html) (what comes *after* 27037; also see 27041 method assurance and 27043 investigation processes)
- IETF — [RFC 3227 Guidelines for Evidence Collection and Archiving](https://www.rfc-editor.org/rfc/rfc3227.html) (order of volatility)
- SWGDE — [Best Practices for Computer Forensic Acquisitions 17-F-002-2.1 (2025)](https://www.swgde.org/documents/published-complete-listing/17-f-002-2-1/)
- NIST — [Computer Forensics Tool Testing (CFTT): disk imaging](https://www.nist.gov/itl/csd/secure-systems-and-applications/computer-forensics-tool-testing-program-cftt/cftt-2)

**Scientific**
- Garfinkel, S. (2010). [Digital forensics research: The next 10 years](https://simson.net/clips/academic/2010.DFRWS.Next10Years.pdf). *Digital Investigation* 7, S64–S73.
- Sunde, N. & Dror, I. (2019). [Cognitive and human factors in digital forensics](https://www.sciencedirect.com/science/article/pii/S1742287619300441). *Digital Investigation* 29, 101–108 (bias and human error — relevant to the "bias" briefing point).
- [An Empirical Assessment of Digital Forensic Process Reliability Using Integrated ISO/IEC 27037 and 27041](https://www.mdpi.com/2624-800X/6/2/57) (MDPI, applied study).

**Non-scientific / practitioner**
- UNODC E4J — [ISO/IEC 27037 teaching summary](https://www.unodc.org/e4j/data/_university_uni_/guidelines_for_identification_collection_acquisition_and_preservation_of_digital_evidence.html?lng=en&match=guidelines+for+identification)
- SANS — [DFIR Fundamentals poster](https://www.sans.org/posters/dfir-fundamentals-poster) (identifying and gathering evidence)
- TrueScreen — [ISO/IEC 27037 explained: scope, phases and roles](https://truescreen.io/articles/iso-27037-digital-evidence-standard/) (vendor blog, use as an overview only)
