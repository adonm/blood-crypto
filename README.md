# blood-crypto

Pure-Blood cryptography packages for the Blood language (zero unsafe, zero FFI).

| Package | Path | Caps | Description |
|---|---|---|---|
| asym | pkg/asym | [] | BigInt modular arithmetic, ASN.1 DER, ECDSA (P-256/P-384/P-521/secp256k1), RSA-2048/3072/4096 CRT signing with PKCS#1 v1.5 and PSS. |
| x509 | pkg/x509 | [] | X.509v3 certificate issuance (CA + leaf), PEM/PKCS#8 encode/decode, PBES2 encrypted private keys, certificate and private-key parsing/matching. |

## Install

Add packages from Git with path pkg/asym or pkg/x509.

## License

Apache-2.0.
