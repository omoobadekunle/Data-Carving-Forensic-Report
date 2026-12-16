<div align="center">

# Data Carving Forensic Investigation

### File Signature Analysis, Metadata Examination, and JPEG Recovery from a FAT16 Disk Image

![Case](https://img.shields.io/badge/Case-DF--2026--009-1f425f)
![Module](https://img.shields.io/badge/Module-7%20Data%20Carving-1f425f)
![Platform](https://img.shields.io/badge/Platform-Kali%20Linux-557C94)
![Files Carved](https://img.shields.io/badge/JPEGs%20Carved-10-2e7d32)
![Integrity](https://img.shields.io/badge/Evidence%20Integrity-Verified-2e7d32)

</div>

---

## Table of Contents

1. [Overview](#overview)
2. [Case Summary](#case-summary)
3. [Objectives](#objectives)
4. [Repository Contents](#repository-contents)
5. [Toolchain and Environment](#toolchain-and-environment)
6. [Methodology](#methodology)
7. [Evidence Integrity](#evidence-integrity)
8. [Key Findings](#key-findings)
9. [Carved Files](#carved-files)
10. [Reproducing the Workflow](#reproducing-the-workflow)
11. [Limitations and Observations](#limitations-and-observations)
12. [Lessons Learned](#lessons-learned)
13. [Ethical Use and Disclaimer](#ethical-use-and-disclaimer)
14. [Author](#author)

---

## Overview

This repository documents a structured data carving investigation conducted as part of **Module 7 - Data Carving**. The work demonstrates how files can be identified, reconstructed, and recovered from forensic images when filesystem metadata is missing, damaged, or unreliable.

The investigation moves from low-level hexadecimal analysis of a single JPEG, through metadata extraction and file system examination with The Sleuth Kit, to signature-based carving of a 120 MB FAT16 USB image using Scalpel. Every stage is supported by cryptographic hash verification and command-line evidence.

---

## Case Summary

| Field | Detail |
|---|---|
| **Case Number** | DF-2026-009 |
| **Investigator** | Adekunle Ogunyemi |
| **Date of Analysis** | September 5, 2026 |
| **Evidence Type** | Forensic disk images and a JPEG sample |
| **Primary Evidence** | `J_ub_law.jpg`, `usb_fat_carving.001` (from `120M.7z`), `Ch01InChap01.dd` |
| **Module Reference** | Module 7 - Data Carving |
| **Outcome** | 10 JPEG files carved; integrity of all verified evidence confirmed |

---

## Objectives

- Identify JPEG header and footer signatures through hexadecimal analysis
- Reconstruct a JPEG from its hex dump and prove equivalence by hash comparison
- Extract embedded metadata (camera, software, dates, artist)
- Analyze partition layout and file system structure with The Sleuth Kit
- Detect embedded structures with Binwalk
- Carve JPEG files from a FAT16 image with Scalpel and document the results

---

## Repository Contents

```text
.
├── README.md                              # This document
├── Data_Carving_Forensic_Report.pdf       # Full investigation report
└── screenshots/                           # Command and output evidence
```

---

## Toolchain and Environment

| Tool | Purpose |
|---|---|
| `xxd` | Hex dump generation and reverse reconstruction |
| The Sleuth Kit | Partition and file system analysis (`img_stat`, `mmls`, `fsstat`, `fls`) |
| `binwalk` | Embedded file and signature detection |
| `scalpel` 1.60 | Header/footer-based file carving |
| `exiftool`, `strings` | Metadata and string extraction |
| `md5sum`, `sha1sum`, `sha256sum` | Hash verification |
| `7z` | Archive extraction |

**Environment:** Kali Linux, working directory `~/forensic_carving_lab`

---

## Methodology

| Phase | Part | Activity |
|---|---|---|
| 1. Preparation | E | Extract `120M.7z`, verify hashes, confirm partition offset |
| 2. Analysis | A, B, C | Hex analysis, metadata extraction, TSK file system examination |
| 3. Discovery | D | Binwalk scan of the JPEG and the USB image |
| 4. Recovery | F | Scalpel carving of JPEG files from the USB image |
| 5. Verification | All | Hash comparison, `file` validation, audit log review |
| 6. Documentation | - | Report and evidence screenshots |

---

## Evidence Integrity

| Evidence | Algorithm | Hash |
|---|---|---|
| `J_ub_law.jpg` | MD5 | `83a360ac7f7e0ca318e5bfe39f95f137` |
| `J_ub_law.jpg` | SHA-256 | `238ff34393c50e52c0e8b14fcff8ec7dc29e23914dbc435f8ef998d172a91468` |
| `120M.7z` | MD5 | `06c0e8b720827909d4c080887a8823b1` |
| `usb_fat_carving.001` | MD5 | `ba4a1d0ba49f4a6667b00a3b3e85e604` |
| `usb_fat_carving.001` | SHA-1 | `bcc2d49fd49c9521ecb1739f6542c6bf327375ef` |
| `usb_fat_carving.001` | SHA-256 | `9bfe4b5634ade30764f0e581a4686930f7fab0472378595b789b0cdb248c91d9` |

The MD5 and SHA-1 values for `usb_fat_carving.001` matched the values supplied in the accompanying hash file. The reconstructed JPEG produced MD5 and SHA-256 values identical to the original.

---

## Key Findings

### Part A - File Signatures and Hex Analysis

- `J_ub_law.jpg` begins with `FF D8 FF E1` (SOI followed by an **Exif APP1** marker) and ends with `FF D9` (EOI).
- No JFIF APP0 marker (`FF E0`) is present.
- The file was rebuilt with `xxd -r -p`, and its MD5 and SHA-256 matched the original exactly.

### Part B - Embedded Metadata

| Field | Value |
|---|---|
| Camera | NIKON CORPORATION, NIKON D4 |
| Lens | 17.0-35.0 mm f/2.8 |
| Original capture | 2013:10:08 18:56:21 |
| Last modified | 2020:08:20 10:20:05 |
| Software | Adobe Photoshop 21.1 (Macintosh) |
| Edit history | Camera Raw 8.3, Photoshop CS6, Photoshop 21.1 |
| Artist | HOWARD KORN |
| Embedded text | Baltimore, MD; Merrick School of Business (2013) |
| GPS | Not present |

The metadata shows an original 2013 capture that was edited in 2020, a useful example of how timestamps separate creation from modification.

### Part C - The Sleuth Kit (`Ch01InChap01.dd`)

- Linux (0x83) partition at sector 128, with 63 sectors unallocated before it.
- Ext4 file system, 4096-byte blocks, journaling enabled.
- `fls` listed two deleted entries (`image.jpg`, `document.pdf`) and `lost+found/`.

### Part D - Binwalk

- `J_ub_law.jpg`: JPEG (Exif) at offset 0, TIFF structure at offset 12, Adobe ICC profile copyright string at offset 26,844.
- `usb_fat_carving.001`: FAT16 file system identified.

### Part E - USB Image Preparation

| Property | Value |
|---|---|
| Image size | 124,780,544 bytes |
| Partition | FAT16 (0x06), sectors 128 to 243,711 |
| Partition offset | 128 sectors x 512 = **65,536 bytes** |
| Cluster size | 4096 bytes |
| FAT copies | 2 |

### Part F - Scalpel Carving

| Header Pattern | Files Carved |
|---|---|
| JFIF (`\xff\xd8\xff\xe0\x00\x10\x4a\x46`) | 9 |
| Exif (`\xff\xd8\xff\xe1\x00\x10\x45\x78`) | 0 |
| Generic (`\xff\xd8\xff\xdb`) | 1 |
| **Total** | **10** |

---

## Carved Files

Source: Scalpel audit log, `usb_fat_carving.001`.

| File | Start Offset (bytes) | Length (bytes) |
|---|---:|---:|
| `00000000.jpg` | 335,872 | 85,046 |
| `00000001.jpg` | 425,822 | 85,046 |
| `00000002.jpg` | 3,796,992 | 99,347 |
| `00000003.jpg` | 35,350,242 | 239,079 |
| `00000004.jpg` | 35,590,996 | 13,715 |
| `00000005.jpg` | 36,352,448 | 2,946 |
| `00000006.jpg` | 36,393,610 | 2,268 |
| `00000007.jpg` | 36,571,136 | 99,277 |
| `00000008.jpg` | 36,671,488 | 292,225 |
| `00000009.jpg` | 35,903,812 | 36,643 |

---

## Reproducing the Workflow

```bash
# Part A - Signatures and reconstruction
xxd J_ub_law.jpg | head -10
xxd J_ub_law.jpg | tail -10
xxd -p J_ub_law.jpg > J_ub_law_hexdump.txt
xxd -r -p J_ub_law_hexdump.txt J_ub_law_reconstructed.jpg
md5sum J_ub_law.jpg J_ub_law_reconstructed.jpg
sha256sum J_ub_law.jpg J_ub_law_reconstructed.jpg

# Part B - Metadata
strings J_ub_law.jpg > jpeg_strings.txt
exiftool J_ub_law.jpg > jpeg_exif.txt

# Part C - TSK
img_stat Ch01InChap01.dd
mmls Ch01InChap01.dd
fsstat -o 128 Ch01InChap01.dd
fls -o 128 Ch01InChap01.dd

# Part D - Binwalk
binwalk J_ub_law.jpg
binwalk 120M/usb_fat_carving.001

# Part E - USB image preparation
7z x 120M.7z
md5sum 120M/usb_fat_carving.001
mmls 120M/usb_fat_carving.001
fsstat -o 128 120M/usb_fat_carving.001

# Part F - Scalpel carving
cp /etc/scalpel/scalpel.conf scalpel.conf    # then enable the JPEG signatures below
scalpel -c scalpel.conf -o scalpel_output 120M/usb_fat_carving.001
cat scalpel_output/audit.txt
file scalpel_output/*.jpg
```

**Scalpel signatures used (`scalpel.conf`):**

```text
jpg  y  5000000  \xff\xd8\xff\xe0\x00\x10\x4a\x46  \xff\xd9
jpg  y  5000000  \xff\xd8\xff\xe1\x00\x10\x45\x78  \xff\xd9
jpg  y  5000000  \xff\xd8\xff\xdb                  \xff\xd9
```

---

## Limitations and Observations

- The first download of `120M.7z` was corrupted (file size mismatch). It was re-downloaded and re-verified before analysis.
- Scalpel carves by signature and does not report whether a file was allocated or deleted. Carved output reflects recoverable JPEG structures in the image, not confirmed deletion.
- `file` validation output is documented for three of the ten carved files. Validating all ten is recommended for completeness.
- `00000000.jpg` and `00000001.jpg` share the same length (85,046 bytes). Comparing their hashes would confirm whether they are duplicate content.
- The Ext4 inode and block counts from `fsstat` were not recorded.

---

## Lessons Learned

- Carving is essential when filesystem metadata is damaged or unavailable.
- Tool configuration (header, footer, and maximum size) directly determines recovery quality.
- Hash verification must be applied at every stage to preserve evidentiary integrity.
- Cross-verifying with multiple tools (xxd, TSK, Binwalk, Scalpel) increases confidence in results.

---

## Ethical Use and Disclaimer

All evidence was obtained from authorized training sources. This repository is provided for **educational and professional development purposes only**. The techniques shown must be applied only to data you are legally authorized to examine.

---

## Author

**Adekunle Ogunyemi**  
Digital Forensics Investigator (Student)  
Case DF-2026-009 | September 5, 2026
