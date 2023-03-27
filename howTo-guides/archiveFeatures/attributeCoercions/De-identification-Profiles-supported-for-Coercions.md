Below supported De-identification Profiles : 

- [BasicApplicationConfidentialityProfile](https://dicom.nema.org/medical/dicom/current/output/html/part15.html#sect_E.2)
- [RetainLongitudinalTemporalInformationFullDatesOption](https://dicom.nema.org/medical/dicom/current/output/html/part15.html#sect_E.3.6)
- [RetainDeviceIdentityOption](https://dicom.nema.org/medical/dicom/current/output/html/part15.html#sect_E.3.8)
- [RetainInstitutionIdentityOption](https://dicom.nema.org/medical/dicom/current/output/html/part15.html#sect_E.3.11)
- [RetainUIDsOption](https://dicom.nema.org/medical/dicom/current/output/html/part15.html#sect_E.3.9)
- ([proprietary](https://github.com/dcm4che/dcm4chee-arc-light/issues/3696)) `RetainPatientIDHashOption`

can be applied using :

- [Legacy Archive Attribute Coercion](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/archiveAttributeCoercion.html) - [De-identification(s)](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/archiveAttributeCoercion.html#dcmdeidentification) field
- [New Archive Attribute Coercion](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/archiveAttributeCoercion2.html) - [Attribute Coercion URI](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/archiveAttributeCoercion2.html#dcmuri) as f.e. `deidentify:RetainDeviceIdentityOption,RetainUIDsOption`

//TODO 
//Attributes retained or anonymized for each profile

References :
- [[Legacy Archive Attribute Coercion - Application of multiple coercions using one coercion rule]]
- [[New Archive Attribute Coercion - Application of multiple coercions for one use case using multiple rules]]