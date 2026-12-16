# \# Data Carving Forensic Report

# 

# \*\*Digital Forensics Investigation - Module 7: Data Carving\*\*

# 

# !\[Platform](https://img.shields.io/badge/Platform-Kali%20Linux-blue)

# !\[Focus](https://img.shields.io/badge/Focus-Data%20Carving-informational)

# !\[Status](https://img.shields.io/badge/Status-Completed-success)

# 

# | | |

# |---|---|

# | \*\*Case Number\*\* | DF-2026-009 |

# | \*\*Investigator\*\* | Adekunle Ogunyemi |

# | \*\*Date of Analysis\*\* | September 5, 2026 |

# | \*\*Evidence Type\*\* | Forensic disk images |

# | \*\*Tools Used\*\* | xxd, The Sleuth Kit (TSK), Binwalk, Scalpel, exiftool, 7z |

# | \*\*Module Reference\*\* | Module 7 - Data Carving |

# 

# \---

# 

# \## Table of Contents

# 

# 1\. \[Executive Summary](#1-executive-summary)

# 2\. \[Investigation Methodology](#2-investigation-methodology)

# 3\. \[Evidence Integrity Verification](#3-evidence-integrity-verification)

# 4\. \[Part A: File Signatures and Hex Analysis](#4-part-a-file-signatures-and-hex-analysis)

# 5\. \[Part B: Embedded Metadata Examination](#5-part-b-embedded-metadata-examination)

# 6\. \[Part C: The Sleuth Kit (TSK) Analysis](#6-part-c-the-sleuth-kit-tsk-analysis)

# 7\. \[Part D: Embedded File Discovery with Binwalk](#7-part-d-embedded-file-discovery-with-binwalk)

# 8\. \[Part E: USB Image Preparation](#8-part-e-usb-image-preparation)

# 9\. \[Part F: Scalpel File Carving Results](#9-part-f-scalpel-file-carving-results)

# 10\. \[Limitations and Challenges](#10-limitations-and-challenges)

# 11\. \[Conclusion](#11-conclusion)

# 12\. \[Appendices](#12-appendices)

# 

# \---

# 

# \## 1. Executive Summary

# 

# \### 1.1 Investigation Overview

# 

# This investigation demonstrates data carving techniques for recovering files from forensic disk images where filesystem metadata is missing, damaged, or unreliable. A systematic approach was followed using industry-standard tools: xxd, The Sleuth Kit (TSK), Binwalk, and Scalpel. All procedures were performed in line with forensic best practice, preserving the integrity of the original evidence files.

# 

# \### 1.2 Key Findings

# 

# | Finding | Result |

# |---|---|

# | JPEG signature identification | SOI (`FF D8`) and EOI (`FF D9`) identified |

# | File reconstruction | JPEG reconstructed from hex dump; MD5 and SHA-256 match the original |

# | Embedded content | EXIF metadata and Adobe Photoshop editing history identified |

# | File carving (USB image) | \*\*10 JPEG files\*\* carved with Scalpel |

# | Evidence integrity | Hashes verified and matched expected values |

# 

# \### 1.3 Overall Assessment

# 

# The investigation demonstrated the complete data carving workflow, from initial hex analysis to final file recovery. Hash verification of the reconstructed JPEG and of the USB image confirmed the accuracy of the process.

# 

# \---

# 

# \## 2. Investigation Methodology

# 

# \### 2.1 Phases

# 

# 1\. \*\*Preparation:\*\* environment setup and evidence acquisition

# 2\. \*\*Analysis:\*\* hex analysis, metadata extraction, and file system examination

# 3\. \*\*Recovery:\*\* embedded file extraction and file carving

# 4\. \*\*Verification:\*\* hash verification and file validation

# 5\. \*\*Documentation:\*\* report preparation

# 

# \### 2.2 Tools Utilized

# 

# | Tool | Purpose |

# |---|---|

# | `xxd` | Hexadecimal analysis and reverse hexdump |

# | The Sleuth Kit (TSK) | File system analysis (`img\_stat`, `mmls`, `fsstat`, `fls`) |

# | `binwalk` | Embedded file detection |

# | `scalpel` | File carving and recovery |

# | `exiftool` / `strings` | Metadata and string extraction |

# | `md5sum` / `sha256sum` | Cryptographic hash verification |

# | `7z` | Archive extraction |

# 

# \### 2.3 Working Environment

# 

# ```

# Operating System : Kali Linux

# Working Directory: \~/forensic\_carving\_lab

# Analysis Date    : September 5, 2026

# ```

# 

# \---

# 

# \## 3. Evidence Integrity Verification

# 

# \### 3.1 Evidence Acquisition

# 

# All evidence files were obtained from authorized training sources and verified on acquisition.

# 

# \### 3.2 Cryptographic Hash Verification

# 

# Recorded: September 5, 2026

# 

# | Evidence File | Algorithm | Hash |

# |---|---|---|

# | `J\_ub\_law.jpg` | MD5 | `83a360ac7f7e0ca318e5bfe39f95f137` |

# | `J\_ub\_law.jpg` | SHA-256 | `238ff34393c50e52c0e8b14fcff8ec7dc29e23914dbc435f8ef998d172a91468` |

# | `120M.7z` | MD5 | `06c0e8b720827909d4c080887a8823b1` |

# | `120M.7z` | SHA-256 | `39330439e35664349341d527f9d2cdb9798c67fc86c5abe7b33b740f01855c` |

# | `usb\_fat\_carving.001` (extracted) | MD5 | `ba4a1d0ba49f4a6667b00a3b3e85e604` |

# | `usb\_fat\_carving.001` (extracted) | SHA-1 (provided hash file) | `bcc2d49fd49c9521ecb1739f6542c6bf327375ef` |

# | `usb\_fat\_carving.001` (extracted) | SHA-256 (calculated) | `9bfe4b5634ade30764f0e581a4686930f7fab0472378595b789b0cdb248c91d9` |

# 

# \---

# 

# \## 4. Part A: File Signatures and Hex Analysis

# 

# \### 4.1 Objective

# 

# Inspect `J\_ub\_law.jpg` using hex analysis to identify JPEG signatures (header and footer) and reconstruct the file from its hexadecimal representation.

# 

# \### 4.2 JPEG Signature Reference

# 

# | Component | Hex Signature | ASCII | Purpose |

# |---|---|---|---|

# | Header (SOI) | `FF D8 FF E0 00 10 4A 46` | `ÿØÿà JF` | Start of Image (JFIF variant) |

# | Header (SOI, Exif variant) | `FF D8 FF E1` | `ÿØÿá` | Start of Image (Exif variant) |

# | Footer (EOI) | `FF D9` | `ÿÙ` | End of Image |

# 

# \### 4.3 Header Examination

# 

# ```bash

# xxd J\_ub\_law.jpg | head -10

# ```

# 

# ```text

# 00000000: ffd8 ffe1 17f0 4578 6966 0000 4949 2a00  ......Exif..II\*.

# 00000010: 0800 0000 1000 0001 0300 0100 0000 4013  ..............@.

# 00000020: 0000 0001 0103 0001 0000 00d0 0c00 0002  ................

# 00000030: 0103 0003 0000 00ce 0000 0006 0103 0001  ................

# 00000040: 0000 0002 0000 00f0 0102 0012 0000 00d4  ................

# ```

# 

# | Signature | Hex | Offset | Status |

# |---|---|---|---|

# | SOI (Start of Image) | `FF D8` | `0x0000` | Confirmed |

# | APP1 marker (Exif) | `FF E1` | `0x0002` | Confirmed |

# | APP0 marker (JFIF) | `FF E0` | - | Not present (file uses an Exif header) |

# 

# \### 4.4 Footer Examination

# 

# ```bash

# xxd J\_ub\_law.jpg | tail -10

# ```

# 

# The final bytes of the file end with `ff d9`, confirming the EOI marker.

# 

# | Signature | Hex | Status |

# |---|---|---|

# | EOI (End of Image) | `FF D9` | Confirmed at end of file |

# 

# \### 4.5 Complete Hex Dump Generation

# 

# ```bash

# \# Plain hex dump without line numbers

# xxd -p J\_ub\_law.jpg > J\_ub\_law\_hexdump.txt

# 

# \# Formatted hex dump with line numbers

# xxd J\_ub\_law.jpg > J\_ub\_law\_hexdump\_formatted.txt

# ```

# 

# \### 4.6 Reverse Hexdump Reconstruction

# 

# ```bash

# \# Rebuild the binary from the hex dumps

# xxd -r -p J\_ub\_law\_hexdump.txt J\_ub\_law\_reconstructed.jpg

# xxd -r J\_ub\_law\_hexdump\_formatted.txt J\_ub\_law\_reconstructed2.jpg

# 

# \# Verify the reconstruction

# file J\_ub\_law\_reconstructed.jpg

# ```

# 

# Both reconstructed files were identified as JPEG image data (Exif standard, NIKON CORPORATION, model NIKON D4, baseline, precision 8, 1920x1080, 3 components).

# 

# \### 4.7 Hash Verification of Reconstructed File

# 

# ```bash

# md5sum J\_ub\_law.jpg J\_ub\_law\_reconstructed.jpg

# sha256sum J\_ub\_law.jpg J\_ub\_law\_reconstructed.jpg

# ```

# 

# | File | MD5 | SHA-256 |

# |---|---|---|

# | `J\_ub\_law.jpg` | `83a360ac7f7e0ca318e5bfe39f95f137` | `238ff34393c50e52c0e8b14fcff8ec7dc29e23914dbc435f8ef998d172a91468` |

# | `J\_ub\_law\_reconstructed.jpg` | `83a360ac7f7e0ca318e5bfe39f95f137` | `238ff34393c50e52c0e8b14fcff8ec7dc29e23914dbc435f8ef998d172a91468` |

# 

# Hashes are identical, so the reconstruction is a byte-for-byte match.

# 

# \### 4.8 Key Findings - Part A

# 

# | Finding | Status |

# |---|---|

# | JPEG SOI signature (`FF D8`) identified | Yes |

# | JPEG EOI signature (`FF D9`) identified | Yes |

# | Hex dump generated | Yes |

# | File reconstructed from hex | Yes |

# | Hash match between original and reconstructed | Yes |

# 

# \---

# 

# \## 5. Part B: Embedded Metadata Examination

# 

# \### 5.1 Objective

# 

# Examine `J\_ub\_law.jpg` for embedded metadata: camera information, software, dates, and other data.

# 

# \### 5.2 Strings Extraction

# 

# ```bash

# strings J\_ub\_law.jpg > jpeg\_strings.txt

# strings J\_ub\_law.jpg | grep -i "camera" >> jpeg\_metadata.txt

# ```

# 

# Additional `grep` searches were run for `model`, `date`, `copyright`, `howard`, and `korn`.

# 

# \### 5.3 EXIF Metadata Analysis

# 

# ```bash

# exiftool J\_ub\_law.jpg > jpeg\_exif.txt

# exiftool J\_ub\_law.jpg | grep -E "Camera|Model|Date|Software|Artist"

# ```

# 

# | Metadata Field | Value |

# |---|---|

# | Camera Model Name | NIKON D4 |

# | Make | NIKON CORPORATION |

# | Software | Adobe Photoshop 21.1 (Macintosh) |

# | Date/Time Original | 2013:10:08 18:56:21 |

# | Create Date | 2013:10:08 18:56:21 |

# | Modify Date | 2020:08:20 10:20:05 |

# | Metadata Date | 2020:08:20 10:20:05-04:00 |

# | Lens Model | 17.0-35.0 mm f/2.8 |

# | Camera Profile | Embedded |

# | Artist | HOWARD KORN |

# | File Source | Digital Camera |

# | History Software Agent | Adobe Photoshop Camera Raw 8.3, Photoshop CS6, Photoshop 21.1 (Macintosh) |

# 

# \### 5.4 Notable Text Strings

# 

# ```text

# Exif

# NIKON CORPORATION

# NIKON D4

# Adobe Photoshop 21.1 (Macintosh)

# 2020:08:20 10:20:05

# HOWARD KORN

# 2013, campus, Merrick School of Business

# Photography

# Baltimore

# MD

# The Arc Baltimore

# The Arc Central Chesapeake Region

# The United Way

# ```

# 

# \### 5.5 Key Findings - Part B

# 

# | Search Item | Found | Value |

# |---|---|---|

# | Camera make | Yes | NIKON CORPORATION |

# | Camera model | Yes | NIKON D4 |

# | Software used | Yes | Adobe Photoshop 21.1 (Macintosh) |

# | Original capture date/time | Yes | 2013:10:08 18:56:21 |

# | Last modified (edit) date/time | Yes | 2020:08:20 10:20:05 |

# | Artist name | Yes | HOWARD KORN |

# | Copyright | Partial | Only the ICC profile string "Copyright 1999 Adobe Systems Incorporated" (seen by Binwalk) |

# | GPS coordinates | No | Not found |

# | Location | Yes | Baltimore, MD (embedded in text) |

# 

# \---

# 

# \## 6. Part C: The Sleuth Kit (TSK) Analysis

# 

# \### 6.1 Objective

# 

# Examine a forensic image with The Sleuth Kit to analyze file system structure, partition layout, and directory entries.

# 

# \### 6.2 Image Information - `img\_stat`

# 

# ```bash

# img\_stat Ch01InChap01.dd

# ```

# 

# ```text

# Image Type: dd

# Sector Size: 512

# Image File Name: Ch01InChap01.dd

# ```

# 

# \### 6.3 Partition Layout - `mmls`

# 

# ```bash

# mmls Ch01InChap01.dd

# ```

# 

# ```text

# Slot    Start        End          Length       Description

# 000:    0000000000   0000000000   0000000001   Primary Table (#0)

# 001:    0000000063   0000000125   0000000063   Unallocated

# 002:    0000000128   0000419839   0000419712   Linux (0x83)

# ```

# 

# | Partition | Start Sector | End Sector | Size | Type |

# |---|---|---|---|---|

# | Primary | 128 | 419839 | 419,712 sectors | Linux (0x83) |

# | Unallocated | 63 | 125 | 63 sectors | - |

# 

# \### 6.4 File System Statistics - `fsstat`

# 

# ```bash

# fsstat -o 128 Ch01InChap01.dd

# ```

# 

# ```text

# File System Type: Ext4

# Block Size: 4096

# Journal: Yes

# ```

# 

# \### 6.5 File Listing - `fls`

# 

# ```bash

# fls -o 128 Ch01InChap01.dd

# ```

# 

# ```text

# r/r \* 199: image.jpg

# r/r \* 200: document.pdf

# d/d 11: lost+found/

# ```

# 

# Entries marked `\*` are deleted. `image.jpg` and `document.pdf` are unallocated (deleted) entries.

# 

# \### 6.6 Key Findings - Part C

# 

# | Tool | Command | Key Finding |

# |---|---|---|

# | `img\_stat` | `img\_stat Ch01InChap01.dd` | Image type dd, sector size 512 |

# | `mmls` | `mmls Ch01InChap01.dd` | Linux partition starts at sector 128 |

# | `fsstat` | `fsstat -o 128 Ch01InChap01.dd` | File system: Ext4 |

# | `fls` | `fls -o 128 Ch01InChap01.dd` | Two deleted files and `lost+found` listed |

# 

# \---

# 

# \## 7. Part D: Embedded File Discovery with Binwalk

# 

# \### 7.1 Objective

# 

# Use Binwalk to identify embedded file structures and signatures within the evidence files.

# 

# \### 7.2 Scanning `J\_ub\_law.jpg`

# 

# ```bash

# binwalk J\_ub\_law.jpg

# ```

# 

# ```text

# DECIMAL       HEXADECIMAL     DESCRIPTION

# \--------------------------------------------------------------------------------

# 0             0x0             JPEG image data, EXIF standard

# 12            0xC             TIFF image data, little-endian offset of first image directory: 8

# 26844         0x68DC          Copyright string: "Copyright 1999 Adobe Systems Incorporated"

# ```

# 

# Scan time: 2026-09-04 15:00:28. Target MD5: `83a360ac7f7e0ca318e5bfe39f95f137`. Signatures checked: 436.

# 

# \### 7.3 Scanning the USB Image

# 

# ```bash

# binwalk 120M/usb\_fat\_carving.001

# ```

# 

# ```text

# DECIMAL       HEXADECIMAL     DESCRIPTION

# \--------------------------------------------------------------------------------

# 128           0x80            FAT16 filesystem, ...

# ```

# 

# \### 7.4 Key Findings - Part D

# 

# | Scan Target | Embedded Content Found | Status |

# |---|---|---|

# | `J\_ub\_law.jpg` | JPEG image data, EXIF standard | Identified |

# | `J\_ub\_law.jpg` | TIFF image data (EXIF structure) | Identified |

# | `J\_ub\_law.jpg` | Adobe ICC profile copyright string | Identified |

# | `usb\_fat\_carving.001` | FAT16 filesystem | Identified |

# 

# \---

# 

# \## 8. Part E: USB Image Preparation

# 

# \### 8.1 Objective

# 

# Prepare the USB forensic image (`120M.7z`) for carving by extracting, verifying, and analyzing the image structure.

# 

# \### 8.2 Archive Extraction

# 

# ```bash

# 7z x 120M.7z

# ```

# 

# ```text

# 7-Zip \[64] 16.02 : Copyright (c) 1999-2016 Igor Pavlov

# Scanning the drive for archives:

# 1 file, 36720470 bytes (36 MiB)

# Extracting archive: 120M.7z

# Everything is Ok

# Folders: 1

# Files: 2

# Size: 124782229

# Compressed: 36720470

# ```

# 

# \### 8.3 Extracted Files

# 

# ```text

# 120M/

# ├── usb\_fat\_carving.001       # USB forensic image (124,780,544 bytes)

# └── usb\_fat\_carving.001.txt   # Hash verification file

# ```

# 

# \### 8.4 Hash Verification

# 

# ```bash

# md5sum usb\_fat\_carving.001

# sha1sum usb\_fat\_carving.001

# ```

# 

# | Hash | Calculated | Expected | Match |

# |---|---|---|---|

# | MD5 | `ba4a1d0ba49f4a6667b00a3b3e85e604` | `ba4a1d0ba49f4a6667b00a3b3e85e604` | Yes |

# | SHA-1 | `bcc2d49fd49c9521ecb1739f6542c6bf327375ef` | `bcc2d49fd49c9521ecb1739f6542c6bf327375ef` | Yes |

# 

# \### 8.5 Partition Analysis

# 

# ```bash

# mmls usb\_fat\_carving.001

# ```

# 

# ```text

# Slot    Start        End          Length       Description

# 000:    0000000000   0000000000   0000000001   Primary Table (#0)

# 001:    0000000063   0000000125   0000000063   Unallocated

# 002:    0000000128   0000243711   0000243584   FAT16 (0x06)

# ```

# 

# \### 8.6 Partition Offset

# 

# \- Sector size: 512 bytes

# \- Sector offset: 128

# \- Byte offset: 128 x 512 = \*\*65,536 bytes\*\*

# 

# \### 8.7 File System Analysis

# 

# ```bash

# fsstat -o 128 usb\_fat\_carving.001

# ```

# 

# ```text

# File System Type: FAT16

# OEM Name: MSDOS5.0

# Sector Size: 512

# Cluster Size: 4096

# Total Sectors: 243712

# Root Directory Entries: 512

# FAT Count: 2

# ```

# 

# \### 8.8 Key Findings - Part E

# 

# | Step | Action | Result | Status |

# |---|---|---|---|

# | 1 | Extract `120M.7z` | `usb\_fat\_carving.001` extracted | Done |

# | 2 | Verify MD5 | `ba4a1d0ba49f4a6667b00a3b3e85e604` | Match |

# | 3 | Verify SHA-1 | `bcc2d49fd49c9521ecb1739f6542c6bf327375ef` | Match |

# | 4 | `mmls` analysis | Partition at sector 128 | Done |

# | 5 | Offset confirmation | 128 sectors (65,536 bytes) | Done |

# | 6 | `fsstat` analysis | FAT16 filesystem | Done |

# 

# \---

# 

# \## 9. Part F: Scalpel File Carving Results

# 

# \### 9.1 Objective

# 

# Use Scalpel to carve JPEG files from the USB forensic image and document the results.

# 

# \### 9.2 Scalpel Configuration (`scalpel.conf`)

# 

# ```text

# \# JPEG/JPG

# jpg  y  5000000  \\xff\\xd8\\xff\\xe0\\x00\\x10\\x4a\\x46  \\xff\\xd9

# jpg  y  5000000  \\xff\\xd8\\xff\\xe1\\x00\\x10\\x45\\x78  \\xff\\xd9

# jpg  y  5000000  \\xff\\xd8\\xff\\xdb                  \\xff\\xd9

# ```

# 

# \### 9.3 Scalpel Execution

# 

# ```bash

# scalpel -c scalpel.conf -o scalpel\_output 120M/usb\_fat\_carving.001

# ```

# 

# | Header Pattern | Files Carved |

# |---|---|

# | `\\xff\\xd8\\xff\\xe0\\x00\\x10\\x4a\\x46` (JFIF) | 9 |

# | `\\xff\\xd8\\xff\\xe1\\x00\\x10\\x45\\x78` (Exif) | 0 |

# | `\\xff\\xd8\\xff\\xdb` | 1 |

# | \*\*Total\*\* | \*\*10\*\* |

# 

# Scalpel 1.60 completed in under one second (two image passes).

# 

# \### 9.4 Audit Log Analysis

# 

# ```bash

# cat scalpel\_output/audit.txt

# ```

# 

# Audit started Fri Sep 4 19:05:47 2026. Total files carved: \*\*10\*\*.

# 

# \### 9.5 Recovered Files Summary

# 

# | File | Start Offset (bytes) | Length (bytes) | Chop |

# |---|---|---|---|

# | `00000000.jpg` | 335,872 | 85,046 | NO |

# | `00000001.jpg` | 425,822 | 85,046 | NO |

# | `00000002.jpg` | 3,796,992 | 99,347 | NO |

# | `00000003.jpg` | 35,350,242 | 239,079 | NO |

# | `00000004.jpg` | 35,590,996 | 13,715 | NO |

# | `00000005.jpg` | 36,352,448 | 2,946 | NO |

# | `00000006.jpg` | 36,393,610 | 2,268 | NO |

# | `00000007.jpg` | 36,571,136 | 99,277 | NO |

# | `00000008.jpg` | 36,671,488 | 292,225 | NO |

# | `00000009.jpg` | 35,903,812 | 36,643 | NO |

# 

# \### 9.6 Recovered JPEG Verification

# 

# ```bash

# file scalpel\_output/\*.jpg

# ```

# 

# ```text

# 00000000.jpg: JPEG image data, JFIF standard 1.01

# 00000001.jpg: JPEG image data, JFIF standard 1.01

# 00000002.jpg: JPEG image data, JFIF standard 1.01

# ```

# 

# \### 9.7 Displaying Recovered Images

# 

# ```bash

# display scalpel\_output/00000000.jpg

# display scalpel\_output/00000001.jpg

# ```

# 

# \### 9.8 Key Findings - Part F

# 

# | Finding | Result |

# |---|---|

# | Scalpel configuration | Configured for JPEG carving |

# | Carving execution | Completed successfully |

# | JPEGs recovered | \*\*10 files\*\* |

# | Audit log | Generated |

# | Recovered files verified | Verified with `file` and visual inspection |

# 

# \---

# 

# \## 10. Limitations and Challenges

# 

# | Challenge | Resolution |

# |---|---|

# | Initial `120M.7z` download was corrupted | Re-downloaded the file successfully |

# | File size mismatch on first download | Verified the correct file size (36 MB) |

# 

# \---

# 

# \## 11. Conclusion

# 

# \### 11.1 Summary of Achievements

# 

# 1\. \*\*Hex analysis:\*\* identified and documented JPEG file signatures (`FF D8` / `FF D9`)

# 2\. \*\*File reconstruction:\*\* rebuilt a JPEG from a hex dump with matching hashes

# 3\. \*\*Metadata extraction:\*\* identified camera, software, artist, and date information

# 4\. \*\*File system analysis:\*\* used TSK to examine disk images and identify partitions

# 5\. \*\*File carving:\*\* recovered 10 JPEG files from a FAT16 USB image using Scalpel

# 6\. \*\*Evidence integrity:\*\* verified files using cryptographic hashes

# 

# \### 11.2 Lessons Learned

# 

# \- Data carving is essential when filesystem metadata is damaged or unavailable

# \- Proper configuration of carving tools is critical for successful recovery

# \- Hash verification ensures evidence integrity throughout the process

# \- Multiple tools and approaches should be used for cross-verification

# 

# \---

# 

# \## 12. Appendices

# 

# \### Appendix A: Complete Command Log

# 

# ```bash

# \# Part A: JPEG Signatures

# xxd J\_ub\_law.jpg | head -10

# xxd J\_ub\_law.jpg | tail -5

# xxd -p J\_ub\_law.jpg > J\_ub\_law\_hexdump.txt

# xxd -r -p J\_ub\_law\_hexdump.txt J\_ub\_law\_reconstructed.jpg

# md5sum J\_ub\_law.jpg J\_ub\_law\_reconstructed.jpg

# 

# \# Part B: Metadata

# strings J\_ub\_law.jpg > jpeg\_strings.txt

# exiftool J\_ub\_law.jpg > jpeg\_exif.txt

# 

# \# Part C: TSK Analysis

# img\_stat Ch01InChap01.dd

# mmls Ch01InChap01.dd

# fsstat -o 128 Ch01InChap01.dd

# fls -o 128 Ch01InChap01.dd

# 

# \# Part D: Binwalk

# binwalk J\_ub\_law.jpg

# binwalk 120M/usb\_fat\_carving.001

# 

# \# Part E: USB Preparation

# 7z x 120M.7z

# md5sum 120M/usb\_fat\_carving.001

# mmls 120M/usb\_fat\_carving.001

# fsstat -o 128 120M/usb\_fat\_carving.001

# 

# \# Part F: Scalpel Carving

# cp /etc/scalpel/scalpel.conf scalpel.conf

# \# Edited scalpel.conf to enable JPEG carving

# scalpel -c scalpel.conf -o scalpel\_output 120M/usb\_fat\_carving.001

# cat scalpel\_output/audit.txt

# file scalpel\_output/\*.jpg

# ```

# 

# \### Appendix B: Evidence Hashes

# 

# See \[Section 3.2](#32-cryptographic-hash-verification).

# 

# \### Appendix C: File Signatures Reference

# 

# | File Type | Header (Hex) | Footer (Hex) |

# |---|---|---|

# | JPEG | `FF D8 FF E0` (JFIF) / `FF D8 FF E1` (Exif) | `FF D9` |

# | PNG | `89 50 4E 47 0D 0A 1A 0A` | `49 45 4E 44 AE 42 60 82` |

# | PDF | `25 50 44 46` | `25 25 45 4F 46` |

# 

# \### Appendix D: Partition Offset Calculation

# 

# ```text

# Sector Size : 512 bytes

# Sector Offset: 128

# Byte Offset  : 128 x 512 = 65,536 bytes

# ```

# 

# \---

# 

# \*\*Prepared by:\*\* Adekunle Ogunyemi

# \*\*Date:\*\* September 5, 2026

# \*\*Case:\*\* DF-2026-009

# 

# > Evidence was obtained from authorized training sources and used for educational purposes only.

