# TamaraChecker License Namespace

This directory is reserved for TamaraChecker's independent three-layer license bundles.

## Bundle layout

`licenses/<sha256-of-activation-code>/`
- `project_license.dat`
- `installer_license.dat`
- `application_license.dat`

## Product identifiers

- Project: `TAMARACHECKER-PROJECT`
- Installer: `TAMARACHECKER-SETUP`
- Application: `TAMARACHECKER-APPLICATION`

Each layer is independently signed with TamaraChecker's own RSA-3072 key. All three share one customer ID, company name, expiry date, and SHA-256 activation-code digest. Raw activation codes, private keys, passphrases, and customer registry data must never be committed here.

The project and installer layers are checked by Setup. The project and application layers are checked at runtime. A valid layer cannot replace another layer.
