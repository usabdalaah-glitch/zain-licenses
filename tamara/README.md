# TamaraChecker License Namespace

This namespace contains TamaraChecker's independent three-layer licensing system. It is isolated from the ZainChecker license namespace and uses a separate RSA-3072 signing keypair.

## Bundle layout

Each activation code is normalized and SHA-256 hashed. The digest is the directory name:

- tamara/licenses/<sha256-of-activation-code>/project_license.dat
- tamara/licenses/<sha256-of-activation-code>/installer_license.dat
- tamara/licenses/<sha256-of-activation-code>/application_license.dat

## Product identifiers

- Project: TAMARACHECKER-PROJECT
- Installer: TAMARACHECKER-SETUP
- Application: TAMARACHECKER-APPLICATION

## Authorization gates

- Setup validates Project + Installer.
- Runtime validates Project + Application.
- Each file has a separate RSA-3072 / SHA-256 signature and expected layer/product identifier.
- All three must agree on customer ID, company name, expiry date, and activation-code digest.
- Expired, inactive/revoked, malformed, tampered, wrong-layer, wrong-product, or mismatched documents fail closed.

## Security rules

Raw activation codes, private keys, private-key passphrases, local customer registries, and admin backups must never be committed here. Only signed license documents are published. The activation code digest is stored in the signed payload and used as the folder name.

The runtime app stores Project + Application locally. Installer is a setup-time authorization document and remains a separate layer.

No customer bundle is issued until the administrator explicitly approves its customer ID, company name, and expiry date.
