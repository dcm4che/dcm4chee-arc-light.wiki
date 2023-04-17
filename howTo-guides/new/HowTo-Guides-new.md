//TODO - WIP

## Configuration Management

- [[Change default Archive Device Name]]
- [[Change default Network Connections]]
- [[Change default Application Entities]]
- [[Change default HL7 Applications]]
- [[Change default Web Applications]]
- [[Update Vendor Data]]
- [[Import Configuration changes in LDAP]]

## Archive Attribute Coercions

### For incoming DICOM studies

Applicable for studies sent (using DICOM C-STORE or STOW) from external systems to archive.

- [[Merge Attributes from MWL]]
- [[Ensure Patient Identifier]]
- [[Ensure Assigning Authority for Patient Identifier]]
- [[Ensure Accession Number]]
- [[Anonymize Data on Store]]
- [[Supplement DICOM Object Attributes]]
- [[Rectify incorrect Patient Demographics]]

### For outgoing DICOM Studies

Applicable for studies sent (using DICOM C-STORE or WADO) from archive to external systems.

- [[Anonymize Data on Retrieve]]
- [[Nullify Pixel Data]]

### For incoming MPPS

- [[Supplement MPPS Attributes]]

## Secured Archive 

UI and/or REST services of archive are secured with Keycloak.
- [[Enable SSL HTTPS for the Keycloak Server]]
- [[Forward Authorization Requests]]
- [[Get OIDC Access Token using curl]]

## Miscellaneous

- [[Predict size of database growth]]