# blood-crypto

Pure-Blood cryptography packages for the Blood language (zero unsafe, zero FFI).

| Package | Path | Caps | Description |
|---|---|---|---|
| asym | pkg/asym | [] | BigInt modular arithmetic, ASN.1 DER, ECDSA (P-256/P-384/P-521/secp256k1), RSA-2048/3072/4096 CRT signing with PKCS#1 v1.5/PSS, RS256 and JWKS helpers. |
| x509 | pkg/x509 | [] | X.509v3 certificate issuance (CA + leaf), PEM/PKCS#8 encode/decode, PBES2 encrypted private keys, certificate and private-key parsing/matching. |
| tls_ca | pkg/tls_ca | [.Fs] | P-256 local Root CA + multi-host SNI leaf certificate generator and TLS server builders (HTTP ALPN and PostgreSQL wire upgrade), using the official tls package. |
| web_crypto | pkg/web_crypto | [] | Pure-Blood SubtleCrypto & PQC primitives: AES-GCM/OCB/CBC/CTR/KW, ChaCha20-Poly1305, SHA-3/Keccak/cSHAKE/KMAC/KangarooTwelve, HKDF/PBKDF2/Argon2, ECDSA/ECDH (P-256/384/521), RSA-PSS/OAEP/PKCS1v15, Ed25519/X25519/Ed448/X448, ML-KEM, ML-DSA, Hybrid-KEM, Base64URL, and ChaCha20 CSPRNG. |

## Install

Add packages from Git with path pkg/asym, pkg/x509, or pkg/tls_ca:

```blood
deps: [
    Dep { name: "asym", source: .Git { url: "https://github.com/adonm/blood-crypto.git", tag: "v0.3.0", path: "pkg/asym" } }
    Dep { name: "x509", source: .Git { url: "https://github.com/adonm/blood-crypto.git", tag: "v0.3.0", path: "pkg/x509" } }
]
```

## License

Apache-2.0.
