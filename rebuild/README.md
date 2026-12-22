# ZainChecker Rebuild license service

This folder contains the signed-license service for ZainChecker Rebuild 2.x. The legacy 1.x files at the repository root are retained for compatibility with the old installer and are not used by the Rebuild Setup.

## Activation flow
1. Setup asks the customer for one activation code.
2. The installer computes SHA-256 of the code. The raw code is never committed to this repository.
3. It downloads three independently signed documents from `licenses/<sha256>/`:
   - `project_license.dat`
   - `installer_license.dat`
   - `application_license.dat`
4. The application verifies all three signatures with `public_key.pem`, checks layer IDs, customer identity, status and expiry, and rejects any mismatch.
5. Setup requires Project + Installer authorization. The runtime receives Project + Application authorization in the current Windows user's LocalAppData. The trust anchor is embedded in both executables so replacing a neighboring PEM file cannot replace the verification key.

## Security
- Only the RSA public key and signed license documents belong here. The public key is also embedded directly into the compiled app and Setup helper; the standalone PEM here is published for administrative verification and transparency, not loaded as a replaceable runtime trust file.
- The RSA private key, its passphrase, the customer registry and raw activation codes must never be uploaded.
- Each document is RSA-3072 / SHA-256 signed independently.
- Activation codes are stored only as SHA-256 digests inside signed payloads and in the path, never as plaintext.
- License documents are not credentials for any unrelated service.

## Publishing a customer bundle
For an approved customer, the distributor issues the three signed documents using the offline admin tool. Compute SHA-256 over the exact activation code (UTF-8, trimmed), then publish the three files under:
`rebuild/licenses/<64-character-lowercase-sha256>/`.

Do not publish a bundle until customer ID, company name, expiry date and activation code have been approved. Never upload private signing material.

## Files
- `public_key.pem`: public verification key embedded in Setup and the app.
- `license-config.json`: stable schema and raw download URL template.
- `licenses/`: signed per-customer license bundles. Empty until a customer license is approved and issued.
