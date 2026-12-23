# CTF-CRY03-Noice-updated
Cryptography CTF challenge 

# CRY-03 — noice_update: Forensic Edition — Revision 3

**Category:** Cryptography · **Target difficulty:** Expert · **Points:** 900

An incident response team recovered signed audit records, a public key, fragments of a signing service, and an encrypted evidence capsule. The service was retired before investigators could recover its configuration. Determine whether the signatures expose the signing key and recover the evidence.

## Player evidence

- `signatures.json` — signed audit records and public curve parameters.
- `pubkey.pem` — ECDSA public key.
- `sign_service.py` — incomplete code fragment from the signing service.
- `evidence/incident_17.log` — partial operational log.
- `evidence/calibration.note` — an imperfect calibration note.
- `sealed_flag.bin` — encrypted evidence capsule.

## Objectives

1. Establish that the signatures are valid and determine what the evidence implies about nonce generation.
2. Reconcile the conflicting configuration clues. The candidate exponent range is deliberately wider than the previous build; do not assume the stale constant is authoritative.
3. Derive the relevant ECDSA relation and recover the private scalar using a justified cryptanalytic method.
4. Verify the recovered scalar against `pubkey.pem` and the complete signature set.
5. Recover and authenticate the flag from `sealed_flag.bin`.

Submit the flag in `CREST{...}` format and a concise technical report describing the evidence, equations, parameter selection, recovery method, key validation, and decryption. The artifacts are offline; no network interaction is needed. The intended challenge is multi-stage, but elapsed solve time varies by solver and tooling; organizers should conduct a blind test before advertising a 1–2 hour solve window.

## Format notes

`sealed_flag.bin` begins with the five-byte magic `WBSG1`, followed by a 12-byte AES-GCM nonce and then ciphertext plus authentication tag. The AES-256-GCM associated data is `CRY-03`. The encryption key is derived as SHA-256 of the recovered private scalar encoded as 32 big-endian bytes.
