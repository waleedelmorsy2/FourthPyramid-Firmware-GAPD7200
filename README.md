# FourthPyramid GAPD7200 firmware

Verified firmware files for this module. Every file below was checked with SHA-256
against the pin embedded in the vendor tool for this module before inclusion.

## Files

| File | Size (bytes) | SHA-256 |
|---|---:|---|
| `01-MAHROUS-OPEN.bin` | 11909120 | `e6a07e956151bb7d23d3aecb3988abb6e0793ee1620075b10abe9826321cb833` |
| `02-ABOZYAD-OPEN.bin` | 12738560 | `2d2cf8987c3cfe995fa37e3ef7ce3aba1cbc3b99cf9aeb592ade64262f8fcda8` |
| `03-ABORAGHDA-DDWRT.bin` | 20090880 | `7a6de964ee2efd8ead626bdc37e0d49925ac8471d153b8b89cee99301c67bc60` |
| `04-ABOZYAD-DDWRT.bin` | 20090880 | `7a6de964ee2efd8ead626bdc37e0d49925ac8471d153b8b89cee99301c67bc60` |
| `05-ABORAGHDA-OPEN.bin` | 7833600 | `8a46dc63b42cce36fb120a30dd7cf794fdf9c311587d0e1dbbadb834f6db0bd1` |
| `HORUS-OPEN-Wifi-Fixed-Pandora.bin` | 12912640 | `a90ee3d27a12ada1d4c1e372ab4895b3d798469dbaf3ee13598da4648340b764` |
| `BASEM-DDWRT.bin` | 19793920 | `b59a6eb04ab4fb1d653310bc2b5bbac86b43d25c1d0f8468ef6c2e44bfadb257` |
| `08-HORUS-DDWRT.bin` | 19097600 | `43847d0c44b14f657308c781bd78f52d6694d62604c8f152cf0c2c2ba2d077f0` |
| `basm-open-wrt-CANDIDATE.bin` | 10926080 | `4bdf6a3314ecfed2deabd6b7f9f79f2787a937458eef8594f762d78ae23aea39` |

## Provenance & notes

Source: secure transport, revision current, UA FourthPyramid-GAPD7200-Secure/1.
Each .bin is a USTAR (Pandora) firmware container, size/SHA256 pinned in gapd_secure_catalog.PACKETS;
decrypted part hashes, whole-file hashes and tar component hashes all verified (see manifest.json).
Extract components from a .bin with: tar xf <file>.bin  (members kernel/rootfs/linux)
ABORAGHDA-DDWRT and ABOZYAD-DDWRT payloads are byte-identical builds under two names.

Manifest/pins reference: `manifest.json` in this folder.

Total size: 135393280 bytes. Largest file: 20090880 bytes.
Verify with: `sha256sum -c SHA256SUMS.txt`
