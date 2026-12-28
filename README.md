<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/kuorun/docs/75da628564e51f74ecc0df2629c9f67092a12267/.github/images/banner-dark.png">
  <img src="https://raw.githubusercontent.com/kuorun/docs/75da628564e51f74ecc0df2629c9f67092a12267/.github/images/banner-light.png" alt="Kuorun">
</picture>

# Kuorun verify

[![Licence](https://img.shields.io/badge/licence-Apache--2.0-black)](LICENSE)

**[Documentation](https://docs.kuo.run)** | **[Witness](https://github.com/kuorun/kuorun-witness)** | **[Security](SECURITY.md)**

Independent verification libraries for transparency logs. Kuorun verify is intended to let applications check cryptographic evidence locally, against a policy they trust, rather than relying on a hosted service to tell them what is valid.

## Libraries

| Language | Distribution |
|---|---|
| TypeScript | npm |
| Go | Go modules |
| Python | PyPI |
| Rust | crates.io |

A common specification and conformance fixtures will keep the implementations aligned. Packages are not yet published; installation and API documentation will accompany the first release.

## Trust model

Verification is only as meaningful as the client's trusted log key, witness keys and quorum policy. A valid proof does not establish that the underlying statements are true, that every relevant event was recorded, or that operators are independent. Independence and policy selection remain the client's responsibility.

## Standards

- [C2SP transparency log specifications](https://c2sp.org/)
- [RFC 6962](https://www.rfc-editor.org/rfc/rfc6962) — Merkle trees and consistency proofs
- [RFC 8032](https://www.rfc-editor.org/rfc/rfc8032) — Ed25519
- [FIPS 204](https://csrc.nist.gov/pubs/fips/204/final) — ML-DSA

## Security

Report suspected vulnerabilities privately, as described in [SECURITY.md](SECURITY.md). Do not include production evidence, private keys or credentials in public issues.

## Licence

[Apache License 2.0](LICENSE). The Kuorun name and logo are not covered by the software licence.
