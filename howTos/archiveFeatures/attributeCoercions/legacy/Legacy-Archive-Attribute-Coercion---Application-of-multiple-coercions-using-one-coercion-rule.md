Content
- [Configuration Specifics](#configuration-specifics)
  - [Configurations common to **all** coercion types](#configurations-common-to-all-coercion-types) 
  - [Configurations specific to _Merging from MWL_ coercion type](#configurations-specific-to-merging-from-mwl-coercion-type) 
  - [Configurations specific to _Merge attributes_ coercion type](#configurations-specific-to-merge-attributes-coercion-type) 
  - [Configurations specific to _Nullify attributes_ coercion type](#configurations-specific-to-nullify-attributes-coercion-type) 
  - [Configurations specific to _Nullify Issuer of Patient ID_ coercion type](#configurations-specific-to-nullify-issuer-of-patient-id-coercion-type) 
  - [Configurations specific to _Supplement Issuer of Patient ID Format_ coercion type](#configurations-specific-to-supplement-issuer-of-patient-id-format-coercion-type) 
  - [Configurations specific to _Supplementing from Device_ coercion type](#configurations-specific-to-supplementing-from-device-coercion-type) 
  - [Configurations specific to _De-identify or Anonymize attributes_ coercion type](#configurations-specific-to-deidentify-or-anonymize-attributes-coercion-type) 
  - [Configurations specific to _Retrieve object attributes as Received_ coercion type](#configurations-specific-to-retrieve-study-as-received-coercion-type)
  - [Configurations specific to _Coerce attributes from leading archive_ coercion type](#configurations-specific-to-coerce-attributes-from-leading-archive-coercion-type) 
  - [Configurations specific to _Use Calling AE Title as_ coercion type](#configurations-specific-to-use-calling-ae-title-as-coercion-type) 
  - [Configurations specific to _Trim ISO 2022 Character Set_ coercion type](#configurations-specific-to-trim-iso-2022-character-set-coercion-type) 
- [Use Cases](#use-cases)

Using a [Legacy Archive Attribute Coercion](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/archiveAttributeCoercion.html), multiple coercions can be applied on an incoming / outgoing dataset which follows a pre-defined cascaded sequence of application of these coercions based on configured fields in the rule.

**Note : Not every field in a [Legacy Archive Attribute Coercion](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/archiveAttributeCoercion.html) can be used for every DIMSE transaction / Role.**

# Configurations Specifics

## Configurations common to **all** coercion types

### [Rule Priority](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/archiveAttributeCoercion.html#dcmrulepriority)

- Higher priority rule takes precedence.
- Default value _0_

### [DIMSE](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/archiveAttributeCoercion.html#dcmdimse)

- DICOM Message Element on which the Attribute Coercion shall be applied
- Configurable values

  | Value | Meaning |
  | --- | --- | 
  | `C_STORE_RQ` | Applicable to objects stored / retrieved using C_STORE / STOW / WADO |
  | `C_FIND_RQ` | Applicable to C-FIND / QIDO request datasets |
  | `C_FIND_RSP` | Applicable to C-FIND / QIDO response datasets |
  | `N_CREATE_RQ` | Applicable to N-CREATE request datasets |

### [DICOM Transfer Role](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/archiveAttributeCoercion.html#dicomtransferrole)

- DICOM Transfer Role of peer DICOM AE.
- Configurable values
    - `SCU`
    - `SCP`

### [SOP Class UID](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/archiveAttributeCoercion.html#dcmsopclass)

### [Conditions](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/archiveAttributeCoercion.html#dcmproperty)

- Coercions are applied when datasets match specified [[Conditions]].

### [Attribute Update Policy](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/archiveAttributeCoercion.html#dcmattributeupdatepolicy)

- Identifies applicable Attribute Update Policy
- Default value _MERGE_
- Configurable values

  | Value | Meaning |
  | --- | --- | 
  | `PRESERVE` | Nullifies attributes in the new dataset which are not present in the original dataset |
  | `SUPPLEMENT` | Attributes not present in original dataset will be supplemented |
  | `MERGE` | Attribute values will be written from new dataset |
  | `OVERWRITE` | Attribute values will be nullified in original dataset if these were null in new dataset |

## Configurations specific to _Coercing attributes from XSL_ coercion type

Can be applicable in all [Use Cases](#use-cases)

[XSL Stylesheet URI](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/archiveAttributeCoercion.html#dcmuri)

- Ensures customized stylesheet transformation is applied to the coerced dataset
- Specify `<path-to-custom.xsl>`

[No Attribute Keyword](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/archiveAttributeCoercion.html#dcmnokeywords)

## Configurations specific to _Merging from MWL_ coercion type

Applicable only in [[Coerce incoming C-STORE requests on receive of studies to archive]] - [Use case](#use-cases)

Following configurations are common to merging attributes from _local_ as well as _external_ MWL SCP. 
- [Merge MWL Template URI](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/archiveAttributeCoercion.html#dcmmergemwltemplateuri)
- [Merge MWL Matching Key](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/archiveAttributeCoercion.html#dcmmergemwlmatchingkey)

  | Value | Meaning |
  | --- | --- |
  | `AccessionNumber` | Only Accession Number from DICOM images' dataset considered for querying MWLs. |
  | `StudyInstanceUID` | Only Study Instance UID from DICOM images' dataset considered for querying MWLs. | 
  | `PatientID` | Patient ID and Accession Number from DICOM images' dataset considered for querying MWLs. If Accession Number not available in object attributes, only Patient ID considered for querying MWLs. |
  | `PatientIDOnly` | Only Patient ID from DICOM images' dataset considered for querying MWLs. |
  | `PatientIDAccessionNumber` | Patient ID and Accession Number from DICOM images' dataset considered for querying MWLs. If Accession Number not available in object attributes, fall back to Study Instance UID. |
  | `ScheduledProcedureStepID` | Scheduled Procedure Step ID and Study Instance UID from DICOM images' dataset considered for querying MWLs. <br>Note : Scheduled Procedure Step ID is taken from Request Attributes Sequence from DICOM images' dataset |

### Merge attributes from _local_ MWL SCP

- [Merge Local MWL SCP(s)](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/archiveAttributeCoercion.html#dcmmergelocalmwlscp)
- [Merge Local MWL With Status(s)](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/archiveAttributeCoercion.html#dcmmergelocalmwlwithstatus)

### Merge attributes from _external_ MWL SCP

- [Merge MWL SCP](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/archiveAttributeCoercion.html#dcmmergemwlscp)
- [Merge MWL Filter by SCU](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/archiveAttributeCoercion.html#dcmmwlimportfilterbyscu)

## Configurations specific to _Merge attributes_ coercion type

Can be applicable in all [Use Cases](#use-cases)

[Merge Attribute(s)](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/archiveAttributeCoercion.html#dcmmergeattribute) in format _{attributeID}={value}_ wherein specified _{attributeID}_ can be a _Keyword_ or _Tag_ number, some examples :
  - `PatientID=JMS{PatientID}`
  - `PatientID={PatientID,slice,3}`
  - `IssuerOfPatientID={00100010,hash}-{00100030}`
  
_{attributeID}_ inside _{value}_ will be replaced by the value of that attribute in the original dataset.
Available attributes formatting options on coercion :

  | Attributes format | Meaning | Example |
    | --- | --- | --- |
  | `slice` | Slice attribute value from a certain index / position <br>(optionally upto an end index / position) | `PatientID={PatientID,slice,3}` <br>`PatientID={PatientID,slice,3[,7]}` |
  | `hash` | Hash the value of specified attribute | `IssuerOfPatientID={00100010,hash}-{00100030}` |
  | `upper` | Convert specified attribute's value to upper case | `AccessionNumber={AccessionNumber,upper}` |


## Configurations specific to _Nullify attributes_ coercion type

Can be applicable in all [Use Cases](#use-cases)

[Nullify Attribute Tag(s)](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/archiveAttributeCoercion.html#dcmnullifytag) : 
To nullify an attribute, just specify the DICOM attribute as a hex string, f.e.
  - `00080050` : nullifies `Accession Number` in the dataset 
  - `7FE00010` : nullifies `Pixel Data` in the dataset

## Configurations specific to _Nullify Issuer of Patient ID_ coercion type

Can be applicable in following [Use Cases](#use-cases) :
- [[Coerce incoming C-STORE requests on receive of studies to archive]]
- [[Coerce incoming (MWL) C-FIND requests to archive]]
- [[Coerce incoming (MWL) C-FIND responses to archive and outgoing (MWL) C-FIND requests from archive]]

[Nullify Issuer of Patient ID](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/archiveAttributeCoercion.html#dcmnullifyissuerofpatientid)

[Issuer of Patient IDs](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/archiveAttributeCoercion.html#dcmissuerofpatientid) : 
Applicable only if [Nullify Issuer of Patient ID](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/archiveAttributeCoercion.html#dcmnullifyissuerofpatientid) is set to
  - _MATCHING_
  - _NON_MATCHING_

## Configurations specific to _Supplement Issuer of Patient ID Format_ coercion type

Can be applicable in following [Use Cases](#use-cases) :
- [[Coerce incoming C-STORE requests on receive of studies to archive]]
- [[Coerce incoming (MWL) C-FIND requests to archive]]
- [[Coerce incoming (MWL) C-FIND responses to archive and outgoing (MWL) C-FIND requests from archive]]

[Issuer of Patient ID Format](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/archiveAttributeCoercion.html#dcmissuerofpatientidformat) :
- Format of Issuer of Patient ID (0010,0021) derived from other attributes, 
f.e. `{00100010,hash}-{00100030}` : implies use hash value of `Patient Name (0010,0010)` and `Patient Birth Date (0010,0030)` separated by a `-`.
- To nullify existing values of `Issuer of Patient ID (0010,0021)` in received objects before supplementing with [Issuer of Patient ID Format](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/archiveAttributeCoercion.html#dcmissuerofpatientidformat), 
configure [Nullify Issuer of Patient ID](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/archiveAttributeCoercion.html#dcmnullifyissuerofpatientid) with(-out) [Issuer of Patient ID](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/archiveAttributeCoercion.html#dcmissuerofpatientid) accordingly.
- Else if [Nullify Issuer of Patient ID](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/archiveAttributeCoercion.html#dcmnullifyissuerofpatientid) with(-out) [Issuer of Patient ID](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/archiveAttributeCoercion.html#dcmissuerofpatientid) are not configured, coercion by [Issuer of Patient ID Format](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/archiveAttributeCoercion.html#dcmissuerofpatientidformat) is appended to existing value of `Issuer of Patient ID (0010,0021)` DICOM attribute value.

Some examples : Assume [Issuer of Patient ID Format](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/archiveAttributeCoercion.html#dcmissuerofpatientidformat) is configured as `{00100010,hash}-{00100030}` and your setup has :

| [Nullify Issuer of Patient ID](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/archiveAttributeCoercion.html#dcmnullifyissuerofpatientid) | [Issuer of Patient IDs](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/archiveAttributeCoercion.html#dcmissuerofpatientid) | Issuer of Patient ID (0010,0021) in dataset | Resulting coerced value |
| --- | --- | --- | --- |
| - | - | `Issuer1` | `Issuer1-730FB623-19650412` |
| - | - | - | `730FB623-19650412` |
| `ALWAYS` | - | `Issuer1` | `730FB623-19650412` |
| `ALWAYS` | - | - | `730FB623-19650412` |
| `MATCHING` | `Issuer1` | `Issuer1` | `730FB623-19650412` |
| `MATCHING` | `Issuer2` | `Issuer1` | `Issuer1-730FB623-19650412` |
| `NOT_MATCHING` | `Issuer1` | `Issuer1` | `Issuer1-730FB623-19650412` |
| `NOT_MATCHING` | `Issuer1` | `Issuer2` | `730FB623-19650412` |

## Configurations specific to _Supplementing from device_ coercion type

Can be applicable in following [Use Cases](#use-cases) :
- [[Coerce incoming C-STORE requests on receive of studies to archive]]
- [[Coerce incoming (MWL) C-FIND requests to archive]]
- [[Coerce incoming (MWL) C-FIND responses to archive and outgoing (MWL) C-FIND requests from archive]]
- [[Coerce incoming MPPS N-CREATE requests to archive]]

[Supplement from Device](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/archiveAttributeCoercion.html#dcmsupplementfromdevicereference)

- [Device level attributes](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/device.html) applied on each entity level are as follows :

| Supplement entity -> <br>-----------------<br>Applicable Device level fields <br>(below) | Instance | MWL | MPPS | Query |
| --- | --- | --- | --- | --- |
| [Issuer of Patient ID](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/device.html#dicomissuerofpatientid) | Y | Y | Y | Y |
| [Issuer of Accession Number](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/device.html#dicomissuerofaccessionnumber) | Y <br>also inside RequestAttributesSequence | Y | Y <br>inside ScheduledStepAttributesSequence | Y <br>also inside RequestAttributesSequence |
| [Issuer of Admission ID](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/device.html#dicomissuerofadmissionid) | Y | Y | Y | Y |
| [Issuer of Service Episode ID](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/device.html#dicomissuerofserviceepisodeid) | Y | Y | Y | Y |
| [Issuer of Container Identifier](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/device.html#dicomissuerofcontaineridentifier) | N | N | N | Y |
| [Issuer of Specimen Identifier](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/device.html#dicomissuerofspecimenidentifier) | N | N | N | Y |
| [Order Placer Identifier](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/device.html#dicomorderplaceridentifier) | Y <br>inside RequestAttributesSequence | Y | Y <br>inside ScheduledStepAttributesSequence | Y <br>inside RequestAttributesSequence |
| [Order Filler Identifier](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/device.html#dicomorderfilleridentifier) | Y <br>inside RequestAttributesSequence | Y | Y <br>inside ScheduledStepAttributesSequence | Y <br>inside RequestAttributesSequence |
| [Manufacturer](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/device.html#dicommanufacturer) | Y | N | N | N |
| [Manufacturer Model Name](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/device.html#dicommanufacturermodelname) | Y | N | N | N |
| [Software Version(s)](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/device.html#dicomsoftwareversion) | Y | N | N | N |
| [Station Name](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/device.html#dicomstationname) | Y | N | N | N |
| [Device Serial Number](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/device.html#dicomdeviceserialnumber) | Y | N | N | N |
| [Institution Name(s)](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/device.html#dicominstitutionname) | Y | N | N | N |
| [Institution Code(s)](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/device.html#dicominstitutioncode) | Y | N | N | N |
| [Institution Department Name(s)](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/device.html#dicominstitutiondepartmentname) | Y | N | N | N |
| [Institution Address(s)](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/device.html#dicominstitutionaddress) | Y | N | N | N |

## Configurations specific to _De-identify or anonymize attributes_ coercion type

Applicable only in [[Coerce outgoing C-STORE requests on sending studies from archive]] - [Use Case](#use-cases)

[De-identifications(s)](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/archiveAttributeCoercion.html#dcmdeidentification)

Supported De-identification Profiles :
- [BasicApplicationConfidentialityProfile](https://dicom.nema.org/medical/dicom/current/output/html/part15.html#sect_E.2)
- [RetainLongitudinalTemporalInformationFullDatesOption](https://dicom.nema.org/medical/dicom/current/output/html/part15.html#sect_E.3.6)
- [RetainDeviceIdentityOption](https://dicom.nema.org/medical/dicom/current/output/html/part15.html#sect_E.3.8)
- [RetainInstitutionIdentityOption](https://dicom.nema.org/medical/dicom/current/output/html/part15.html#sect_E.3.11)
- [RetainUIDsOption](https://dicom.nema.org/medical/dicom/current/output/html/part15.html#sect_E.3.9)
- ([proprietary](https://github.com/dcm4che/dcm4chee-arc-light/issues/3696)) `RetainPatientIDHashOption`

## Configurations specific to _Retrieving object attributes as received_ coercion type

Applicable only in [[Coerce outgoing C-STORE requests on sending studies from archive]] - [Use Case](#use-cases)

[Retrieve as Received](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/archiveAttributeCoercion.html#dcmretrieveasreceived)

## Configurations specific to _Coerce attributes from leading archive_ coercion type

Can be applicable in following [Use Cases](#use-cases) :
- [[Coerce incoming C-STORE requests on receive of studies to archive]]
- [[Coerce outgoing (MWL) C-FIND responses sent from archive]]

[Leading C-FIND SCP](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/archiveAttributeCoercion.html#dcmleadingcfindscp)

## Configurations specific to _Use Calling AE Title as_ coercion type

Can be applicable in following [Use Cases](#use-cases) :
- [[Coerce incoming C-STORE requests on receive of studies to archive]]
- [[Coerce incoming (MWL) C-FIND requests to archive]]
- [[Coerce incoming (MWL) C-FIND responses to archive and outgoing (MWL) C-FIND requests from archive]]

[Use Calling AE Title as](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/archiveAttributeCoercion.html#dcmusecallingaetitleas)

## Configurations specific to _Trim ISO 2022 Character Set_ coercion type

Can be applicable in following [Use Cases](#use-cases) :
- [[Coerce incoming C-STORE requests on receive of studies to archive]]
- [[Coerce incoming (MWL) C-FIND requests to archive]]
- [[Coerce incoming (MWL) C-FIND responses to archive and outgoing (MWL) C-FIND requests from archive]]

[Trim ISO 2022 Character Set](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/archiveAttributeCoercion.html#dcmtrimiso2022characterset)

Replaces _single code for Single-Byte Character Sets with Code Extensions_ by _code for Single-Byte Character Sets without Code Extensions_ in (received) composite objects.

| replace | by |
| --- | --- |
| `ISO 2022 IR 6` | *\<none>* |
| `ISO 2022 IR 100`|  `ISO_IR 100` |
| `ISO 2022 IR 101` | `ISO_IR 101` |
| `ISO 2022 IR 109` | `ISO_IR 109` |
| `ISO 2022 IR 110` | `ISO_IR 110` |
| `ISO 2022 IR 144` | `ISO_IR 144` |
| `ISO 2022 IR 127` | `ISO_IR 127` |
| `ISO 2022 IR 126` | `ISO_IR 126` |
| `ISO 2022 IR 138` | `ISO_IR 138` |
| `ISO 2022 IR 148` | `ISO_IR 148` |
| `ISO 2022 IR 13` | `ISO_IR 13` |
| `ISO 2022 IR 166` | `ISO_IR 166` |

# Use Cases

Applicable coercions for each DIMSE transaction / Role is explained in detail in following links.

- [[Coerce incoming C-STORE requests on receive of studies to archive]]
- [[Coerce outgoing C-STORE requests on sending studies from archive]]
- [[Coerce incoming (MWL) C-FIND requests to archive]]
- [[Coerce outgoing (MWL) C-FIND responses sent from archive]]
- [[Coerce incoming (MWL) C-FIND responses to archive and outgoing (MWL) C-FIND requests from archive]]
- [[Coerce incoming MPPS N-CREATE requests to archive]]