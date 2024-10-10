# Archive Attribute Coercions

## For incoming DICOM studies : Studies stored to archive

Applicable for studies sent (using DICOM C-STORE or STOW) from external systems to archive.

- [[Ensure Patient Identifier]]
- [[Ensure Assigning Authority for Patient Identifier]]
- [[Ensure Accession Number]]
- [[Anonymize Data on Store]]
- [[Supplement DICOM Object Attributes]]
- [[Coerce Issuer of Patient ID]]
- [[Coerce received DICOM objects attributes by XSLT]]
- [[Supplement Dataset Attributes from Device]]

## For outgoing DICOM Studies : Studies retrieved from archive

Applicable for studies sent (using DICOM C-STORE or WADO) from archive to external systems.

- [[Anonymize Data on Retrieve]]

## For incoming MPPS : MPPS sent to archive

- [[Supplement MPPS Attributes]]

## For C-FIND / C-MOVE / QIDO / WADO 

- Coerce attributes as per Leading Archive
  - [[Proxy query requests to another Archive]]
  - [[Proxy query retrieve requests to another Archive]] 
