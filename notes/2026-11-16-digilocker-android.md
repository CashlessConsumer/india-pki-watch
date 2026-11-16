# [APK] DigiLocker Android certificate-resource delta — 2026-11-16

## Capture

- Package: `com.digilocker.android`, version 9.5.2 (version code 12151), from the APKPure XAPK fetched with `Skills/apkeep-fetch/scripts/fetch-apk.sh` on 2026-11-16.
- XAPK SHA-256: `08100f0c1be5196875fdec05b690484f4b92baf176f652f817bd4306faaad48d`.
- Compared with the latest committed pin snapshot, `govt-apps/digilocker-android/2026-10-30/`.
- Dated snapshot: `govt-apps/digilocker-android/2026-11-16-app-v9.5.2/`. It contains all 15 `res/raw/*.cer` resources, the decoded certificate inventory, and `SHA256SUMS.txt`; every manifest entry verifies with `sha256sum -c` from the snapshot directory.
- APK signature was not verified against an official release. The XAPK hash identifies the fetched artifact; APKPure is a third-party mirror.

## Delta

- 13 existing resource files are byte-identical; no old pin resource was changed or removed.
- Two resources were added: `apisetu_27_jan.cer` and `apisetu_27_may.cer`.
- Inventory totals: 15 resources, 33 certificate records, 22 unique certificate fingerprints (baseline: 13 resources, 26 records, 20 unique fingerprints).
- Both added bundles contain a leaf for `CN = *.apisetu.gov.in`. The leaf certificate fingerprint differs from the old `apisetu_26_july.cer`, but the SPKI SHA-256 is identical across the old and both new leaves: `3d7aba877f4b338445550d1dcc5481314173c343f2527fdc42aae032aefeb223`.

| Resource | Leaf SHA-256 fingerprint | Subject | Issuer | Validity | SPKI SHA-256 |
|---|---|---|---|---|---|
| Existing `apisetu_26_july.cer` | `43:E8:4B:A1:ED:5E:90:8D:38:9C:D8:6E:95:41:D8:95:8A:6F:DF:CB:0A:79:70:0D:56:76:A6:CB:16:F8:A8:92` | `CN = *.apisetu.gov.in` | `C = IN, O = eMudhra Technologies Limited, CN = EM DV TLS CA - G2A-1` | 2026-07-20 08:42:29 – 2026-10-18 08:42:29 GMT | `3d7aba877f4b338445550d1dcc5481314173c343f2527fdc42aae032aefeb223` |
| Added `apisetu_27_jan.cer` | `7D:96:DC:24:6B:89:7E:29:58:06:9C:8A:99:85:59:B4:55:8B:72:A9:C6:88:4D:F6:28:2F:6A:23:A5:CA:F7:8A` | `CN = *.apisetu.gov.in` | `C = IN, O = eMudhra Technologies Limited, CN = EM DV TLS CA - G2A-1` | 2026-10-16 09:12:24 – 2027-01-08 09:09:25 GMT | `3d7aba877f4b338445550d1dcc5481314173c343f2527fdc42aae032aefeb223` |
| Added `apisetu_27_may.cer` | `D7:B8:CF:8E:8E:77:A6:8B:6A:29:3C:CD:45:8F:0B:E1:0D:13:4A:C1:62:CB:BB:23:64:EA:2A:C3:CD:F9:D7:DA` | `CN = *.apisetu.gov.in` | `C = GB, O = Sectigo Limited, CN = Sectigo Public Server Authentication CA DV R36` | 2026-10-30 00:00:00 – 2027-05-16 23:59:59 GMT | `3d7aba877f4b338445550d1dcc5481314173c343f2527fdc42aae032aefeb223` |

The emSign-issued replacement has serial `BB57475278D0F4680F5910DC5E19D4`; the old leaf serial was `3F954B5812DED55F7D12A0F93F4794`. The Sectigo-issued leaf serial is `AF8FBC7CDE3CA11191E6D184A33BED7E`. The Sectigo chain includes `Sectigo Public Server Authentication Root R46` (SHA-256 fingerprint `7B:B6:47:A6:2A:EE:AC:88:BF:25:7A:A5:22:D0:1F:FE:A3:95:E0:AB:45:C7:3F:93:F6:56:54:EC:38:F2:5A:06`).

## Assessment

**Inferred: likely certificate renewal plus an additional CA path, not a new-key trust-anchor substitution.** The old API Setu leaf expired on 2026-10-18; the emSign-issued replacement has the same subject and exact same public key, with a new serial and validity window. The second new bundle carries that same endpoint key under a Sectigo chain. That adds an alternative embedded chain while leaving the older emSign resources in the app package; it is not evidence that emSign pins were removed.

The alternative chain may be a migration or fallback, but the APK resource diff alone does not prove that either new bundle is used by the running app, that the app pins every certificate in each bundle, or which chain the live API serves. Runtime use was not tested. Reusing the same endpoint public key also does not establish remediation if the endpoint key itself were compromised. No new endpoint key appeared under this subject; the notable change is the added Sectigo trust path alongside continued emSign-chain presence.

## Reproduction

- Pin resource hashes and inventory: run `sha256sum -c SHA256SUMS.txt` from `govt-apps/digilocker-android/2026-11-16-app-v9.5.2/`.
- Certificate fields and leaf fingerprints: decode the preserved bundles with OpenSSL (`openssl pkcs7 -inform DER -print_certs` for PKCS#7 resources, then `openssl x509 -noout -subject -issuer -serial -startdate -enddate -fingerprint -sha256`).
