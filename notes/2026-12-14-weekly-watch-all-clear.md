# 2026-12-14 — weekly PKI watch: all clear

No cert or pin changed. No new snapshot directory (nothing new to archive).

- CCA India 2022 / 2022 SPL (`cca.gov.in/cca/sites/default/files/files/`): HTTP 200,
  `Last-Modified: Wed, 17 Sep 2025 12:06:51 GMT` for both files — same header as the
  2026-10-30 snapshot. sha256 identical (`sha256sum -c` against
  `cca-gov-in/2026-10-30-root-certs/SHA256SUMS.txt`).
- emSign repository: index lists **162** CERTS entries vs 131 at 2026-11-02. Every
  fetched cert matches emSign's published SHA-256 fingerprint, and every name/file
  sha256 matches `emsign-repository/2026-11-02-full-corpus`; no NEW or REMOVED files.
  (The 162 vs 131 count is the index page; the corpus diff is authoritative and is clean.)
- DigiLocker Android (com.digilocker.android xapk via apkeep-fetch): 15 `res/raw/*.cer`
  pins, all byte-identical to `govt-apps/digilocker-android/2026-11-16-app-v9.5.2`;
  none of the original 13 pin hashes changed. No ADDED/CHANGED/REMOVED.

No fetch failures. Posted one-line all-clear to Discord #security.
