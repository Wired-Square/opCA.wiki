OPCA is the 1Password Certificate Authority. It's job is to manage a private certificate authority while keeping all sensitive data in 1Password, and never on-disk.

## Assumptions

- One CA per 1Password vault
- The CA certificate has the title "CA"
- The CA certificate bundle has a private key and a x509 certificate
- All certificate bundles have a x509 certificate
- The CA database has the title "CA_Database"
- The CA database will include a document called ca-db-export.sql which is a SQLite export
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

### CA Database

#### Config Table

CREATE TABLE IF NOT EXISTS config (
                id INTEGER PRIMARY KEY,
                next_serial INTEGER,
                next_crl_serial INTEGER,
                org TEXT,
                email TEXT,
                city TEXT,
                state TEXT,
                country TEXT,
                ca_url TEXT,
                crl_url TEXT,
                days INTEGER,
                crl_days INTEGER,
                schema_version INTEGER
            )

#### Certificate Authority Table

CREATE TABLE IF NOT EXISTS certificate_authority (
                serial INTEGER PRIMARY KEY,
                cn TEXT,
                title TEXT,
                status TEXT,
                expiry_date TEXT,
                revocation_date TEXT,
                subject TEXT
            )