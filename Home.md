OPCA is the 1Password Certificate Authority. It's job is to manage a private certificate authority while keeping all sensitive data in 1Password, and never on-disk.

## Assumptions

- One CA per 1Password vault
- The CA certificate has the title "CA"
- The CA certificate bundle has a private key and a x509 certificate
- All certificate bundles have a x509 certificate
- The CA database has the title "CA_Database"
- The CA database will have a "config" section
- The CA database will have a section for each certificate signed, and the section title is the serial number of the certificate

## Object Data

### Certificate Bundle

- type
- cn
- subject
- private_key
- certificate
- certificate_signing_request
- not_before
- not_after
- serial
- revocation_date (%Y%m%d%H%M%SZ format)

### CA Database

config
- next_serial
- org
- email
- city
- state
- country
- ca_url
- crl_url
- days
- crl_days

certificates (section title is the numeric serial number)
- cn (the same text as the certificate bundle title)
- status (Valid, Expired or Revoked)
- expiry_date (%Y%m%d%H%M%SZ format)
- revocation_date (%Y%m%d%H%M%SZ format)
- subject (text)