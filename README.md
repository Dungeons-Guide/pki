# Dungeons Guide PKI

Public certificates and CRLs of Dungeons Guide's update-signing PKI, served at https://pki.dungeons.guide.

```
Root CA R1 ─┬─ Release CA 1 ── Release Signing N    signs mod jars (code signing)
            ├─ Manifest CA 1 ── Manifest Signing N  signs branch-manifest entries (DG manifest signing,
            │                                       2.25.323445797764715714143620364584188325980)
            └─ CRL Signer 1                         signs crl.crl
```

All keys are ML-DSA-87. Signing keys live in a Secure Enclave. The Release CA, Manifest CA and their signing
certificates name CRL Signer 1 as their CRL issuer (RFC 5280 indirect CRL); certificates carry no CRL URL.

| File | What |
|---|---|
| `root.pem` | Dungeons Guide Root CA R1 (20 years) |
| `release-ca.pem`, `manifest-ca.pem`, `crl-signer.pem` | the certificates under it (10 years) |
| `crl.crl` | indirect CRL (DER) by the CRL signer: both CAs and their signing certificates. Re-signed weekly, valid 14 days |
| `root.crl` | the root's CRL (DER): the CRL signer. Re-signed yearly, valid 13 months |
