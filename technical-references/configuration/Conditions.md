_Conditions_ may be required in the following configurations of the archive 
- [Archive Attribute Coercion - Legacy](https://github.com/dcm4che/dcm4chee-arc-light/wiki/Legacy-Archive-Attribute-Coercion---Application-of-multiple-coercions-using-one-coercion-rule)
- [Archive Attribute Coercion - New](https://github.com/dcm4che/dcm4chee-arc-light/wiki/New-Archive-Attribute-Coercion---Application-of-multiple-coercions-for-one-use-case-using-multiple-rules)
- [Archive Compression Rule](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/archiveCompressionRule.html)
- [[Export Rule]]
- [Export Priors Rule](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/exportPriorsRule.html)
- [MPPS Forward Rule](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/mppsForwardRule.html)
- [Store Access Control ID Rule](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/storeAccessControlIDRule.html)
- [[Study Retention Policy]]
- [UPS on Store](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/upsOnStore.html) rules
- [UPS on UPS Completed](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/upsOnUPSCompleted.html) rules

and on
- [Archive Device Extension - HL7 Procedure Status Update Attribute Conditions](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/archiveDevice.html#hl7psucondition)
- [Archive AE Extension - HL7 Procedure Status Update Attribute Conditions](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/archiveNetworkAE.html#hl7psucondition)

allowing users to perform certain operations, when 
- Sending and / or Receiving hostnames and application entities 
- Any of the **_DICOM_** attributes in the incoming and / or outgoing datasets

match specific values or follow a certain pattern.

## Formats

A _condition_ can be specified in one of the following formats such as :
  - `SendingApplicationEntityTitle[!]={value}`
  - `SendingHostname[!]={value}`
  - `ReceivingApplicationEntityTitle[!]={value}`
  - `ReceivingHostname[!]={value}`
  - `{AttributeTagOrKeyword[number]}[!]={value}`
  - `{SequenceTagOrKeyword.AttributeTagOrKeyword[number]}[!]={value}`

  wherein the `{value}` can be specific values or can be specified as regex patterns.

- Use `!=` for a _not matching_ condition
- Multiple `{value}` can be specified using the pipe (`|`) separator
- **_DICOM_** attribute keyword names or tag numbers can be specified in keys.
- More than one type of format can be specified by configuring multiple conditions for a given use case.

## Examples :

  | Example | Meaning |
  | --- | --- |
  | `SendingApplicationEntityTitle=FORWARD` | apply configuration only when remote system's AE equals `FORWARD` |
  | `Modality!=MR\|CT` | apply configuration for all [`Modality (0008,0060)`](https://dicom.nema.org/medical/dicom/current/output/html/part03.html#sect_C.7.3.1.1.1) values other than `MR` or `CT` |
  | `PatientID=00.*` | apply configuration only if `Patient ID (0010,0020)` begins with `00` prefix |
  | `AccessionNumber!=.+` | apply configuration only if `Accession Number (0008,0050)` in object dataset has no value |
  | `StudyDescription!=Test` | apply configuration for studies with `Study Description (0008,1030)` not valued as `TEST` |
  | `ProcedureCodeSequence.CodeValue=MRProcedure` | apply configuration only if code (i.e. `Code Value (0008,0100)`) in   `Procedure Code Sequence (0008,1032)` matches the specified value. |
  | `00180015=JAW\|THROAT` | apply configuration only if [`Body Part Examined (0018,0015)`](https://dicom.nema.org/medical/dicom/current/output/html/part16.html#chapter_L) equals `JAW` or `THROAT`. |
  | `00321034.00080100=RequestingServiceCode` | apply configuration if code (i.e. `Code Value (0008,0100)`) in `Requesting  Service Code Sequence (0032,1034)` matches the specified value. |
  | `ImageType[3]=LOCALIZER` | apply configuration if _third_ value in the multi-valued [`Image Type (0008,0008)`](https://dicom.nema.org/medical/dicom/current/output/html/part03.html#sect_C.7.6.1.1.2) attribute equals `Localizer`. |