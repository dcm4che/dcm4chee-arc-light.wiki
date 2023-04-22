This page briefly guides and acquaints the user with coercion type to anonymize or de-identify DICOM dataset attributes' values.

Content
- [Brief Description](#brief-description)
- [Applicability using Archive Attribute Coercion rules](#applicability-using-archive-attribute-coercion-rules)
- [Configurable fields on Archive Attribute Coercion rules](#configurable-fields-on-archive-attribute-coercion-rules)
- [Supported De-identification Profiles](#supported-de-identification-profiles)

## Brief Description

A DICOM dataset coming in or going out of the archive may require anonymization or de-identification of certain attribute 
values, to allow DICOM data to be used for research or teaching purposes or to share with any third party systems.
Anonymize or de-identify certain DICOM attributes with help of a _Anonymize Data_ coercion type.

Anonymization or de-identification of DICOM dataset attribute values is done in conformance with [DICOM Part 15's 
Attribute Confidentiality Profiles](https://dicom.nema.org/medical/dicom/current/output/html/part15.html#chapter_E)

Refer
- [[Archive Coercions Basic Overview]] for general understanding on archive attribute coercions.

## Applicability using Archive Attribute Coercion rules

[New Archive Attribute Coercion](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/archiveAttributeCoercion2.html)
can be used to anonymize or de-identify DICOM attributes in :
- incoming C-STORE requests on receive of DICOM objects to archive sent from external systems
- outgoing C-STORE requests on sending DICOM objects from archive to external systems
- incoming (MWL) C-FIND requests to archive
- incoming (MWL) C-FIND responses to archive
- outgoing (MWL) C-FIND requests from archive
- incoming MPPS N-CREATE requests to archive

[Legacy Archive Attribute Coercions](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/archiveAttributeCoercion.html) 
can be used to anonymize or de-identify DICOM attributes in :
- outgoing C-STORE requests on sending DICOM objects from archive to external systems

## Configurable fields on Archive Attribute Coercion rules

Anonymizing or de-identifying DICOM dataset attributes can be applied using either :

(Recommended) Specifying one or more [Supported De-identification Profiles](#supported-de-identification-profiles) as 
_comma separated_ in [Attribute Coercion URI](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/archiveAttributeCoercion2.html#dcmuri),
f.e. `deidentify:RetainDeviceIdentityOption,RetainUIDsOption` on [New Archive Attribute Coercion](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/archiveAttributeCoercion2.html)

![](https://raw.githubusercontent.com/wiki/dcm4che/dcm4chee-arc-light/images/attribute-coercions/new-coercion.png)

![](https://raw.githubusercontent.com/wiki/dcm4che/dcm4chee-arc-light/images/attribute-coercions/anonymize/bg-exp/new-anonymize-attrs.png)

OR

Selecting one or more [Supported De-identification Profiles](#supported-de-identification-profiles) in field
[De-identification(s)](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/archiveAttributeCoercion.html#dcmdeidentification) on 
[Legacy Archive Attribute Coercion](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/archiveAttributeCoercion.html)

![](https://raw.githubusercontent.com/wiki/dcm4che/dcm4chee-arc-light/images/attribute-coercions/legacy-coercion.png)

![](https://raw.githubusercontent.com/wiki/dcm4che/dcm4chee-arc-light/images/attribute-coercions/anonymize/bg-exp/legacy-anonymize-attrs.png)

See
- [Important Notes](https://github.com/dcm4che/dcm4chee-arc-light/wiki/Archive-Coercions-Basic-Overview#important-notes)

## Supported De-identification Profiles

- [BasicApplicationConfidentialityProfile](https://dicom.nema.org/medical/dicom/current/output/html/part15.html#sect_E.2)
- [RetainLongitudinalTemporalInformationFullDatesOption](https://dicom.nema.org/medical/dicom/current/output/html/part15.html#sect_E.3.6)
- [RetainDeviceIdentityOption](https://dicom.nema.org/medical/dicom/current/output/html/part15.html#sect_E.3.8)
- [RetainInstitutionIdentityOption](https://dicom.nema.org/medical/dicom/current/output/html/part15.html#sect_E.3.11)
- [RetainUIDsOption](https://dicom.nema.org/medical/dicom/current/output/html/part15.html#sect_E.3.9)
- `RetainPatientIDHashOption` ([proprietary to DCM4CHEE 5](https://github.com/dcm4che/dcm4chee-arc-light/issues/3696))
