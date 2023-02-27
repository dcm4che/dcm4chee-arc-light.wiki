Content
- [Overview](#overview)
- [Configuration Specifics](#configuration-specifics)
  - [Configurations common to **all** coercion types](#configurations-common-to-all-coercion-types)
  - [Configuration specific to _Supplementing from Device_ coercion type](#configuration-specific-to-_supplementing-from-device_-coercion-type)
  - [Configuration specific to _Merge or Nullify Attributes_ coercion type](#configuration-specific-to-_merge-or-nullify-attributes_-coercion-type)
  - [Configurations specific to _Merge from MWL_ or _Coerce from XSL_ coercion types](#configurations-specific-to-_merge-from-mwl_-or-_coerce-from-xsl_-coercion-types)
- [Legacy vs New Coercions Comparison](#legacy-vs-new-coercions-comparison)
  - [Functional Comparison](#functional-comparison)
  - [Configuration Comparison based on Coercion Types](#configuration-comparison-based-on-coercion-types)
    - [Supplement from device](#supplement-from-device)
    - [Merge from local MWL](#merge-from-local-mwl)
    - [Merge from external MWL](#merge-from-external-mwl)
    - [Coerce attributes from custom XSL](#coerce-attributes-from-custom-xsl)
    - [Coerce attributes from Leading Archive](#coerce-attributes-from-leading-archive)
    - [Merge Attributes](#merge-attributes)
    - [Nullify Attributes](#nullify-attributes)
    - [Nullify Issuer of Patient ID](#nullify-issuer-of-patient-id)
    - [Nullify Pixel Data](#nullify-pixl-data)
    - [De-identify attributes](#de-identify-attributes)
    - [Retrieve object attributes as Received](#retrieve-object-attributes-as-received)
    - [Coercion to Use Calling AE Title as](#coercion-to-use-calling-ae-title-as)
    - [Trim ISO 2022 Character Set](#trim-iso-2022-character-set)
- [Client Setup Coercion Use-Case Example - Legacy vs New](#client-setup-coercion-use-case-example---legacy-vs-new)

# Overview

Using a [New Archive Attribute Coercion](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/archiveAttributeCoercion2.html), multiple coercions can be applied on an incoming / outgoing datasets for a use case, without the dependency on hardcoding of coercions' application as was present in legacy archive attribute coercions.

## Pros

- With new archive attribute coercions, users are now free to apply as many coercion rules as required for a particular use-case and are not limited to a specific cascaded sequence of application of coercions using only one rule as was the case in legacy archive attribute coercion.
- More flexibility to decide whether rules of lesser priority should be applied or not based on values configured for [Attribute Coercion Priority](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/archiveAttributeCoercion2.html#dcmrulepriority) and [Attribute Coercion Sufficient](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/archiveAttributeCoercion2.html#dcmcoercionsufficient)

## Cons

- Multiple rules required to achieve a single use case. Previously with legacy archive attribute coercions users could achieve applying multiple coercions using only **one** coercion rule, whereas now users need to split the **one** coercion to **multiple** coercions to achieve the same end result of coercions application for a given dataset. (This will be more clear in an [example](#client-setup-coercion-use-case-example-legacy-vs-new) shown below)
- Bloats the coercions configuration for client sites heavily relying on coercions which are used as workarounds for faulty hospital workflows.

# Configurations Specifics

## Configurations common to **all** coercion types

[Attribute Coercion Priority](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/archiveAttributeCoercion2.html#dcmrulepriority)

[Attribute Coercion Sufficient](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/archiveAttributeCoercion2.html#dcmcoercionsufficient)

### [Attribute Coercion on Failure](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/archiveAttributeCoercion2.html#dcmcoerciononfailure)

- Indicates behavior on failure applying this (current) Attribute Coercion.
- Default value _RETHROW_
- Configurable values

  | Value | Meaning |
  | --- | --- |
  | `RETHROW` | Propagates failure to operation which applied this (current) Attribute Coercion |
  | `CONTINUE` | Continues applying other matching attribute coercions of lesser priority |
  | `SUFFICIENT` | Does not apply other matching attribute coercions of lesser priority |

### [DIMSE](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/archiveAttributeCoercion2.html#dcmdimse)

- DICOM Message Element on which the Attribute Coercion shall be applied
- Configurable values

  | Value | Meaning |
  | --- | --- | 
  | `C_STORE_RQ` | Applicable to objects stored / retrieved using C_STORE / STOW / WADO |
  | `C_FIND_RQ` | Applicable to C-FIND / QIDO request datasets |
  | `C_FIND_RSP` | Applicable to C-FIND / QIDO response datasets |
  | `N_CREATE_RQ` | Applicable to N-CREATE request datasets |

[DICOM Transfer Role](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/archiveAttributeCoercion2.html#dicomtransferrole)

[SOP Class UID](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/archiveAttributeCoercion2.html#dcmsopclass)

[Conditions](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/archiveAttributeCoercion2.html#dcmproperty)

- Coercions are applied when datasets match specified [[Conditions]].

### [Attribute Coercion URI](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/archiveAttributeCoercion2.html#dcmuri)

- Identifies the URI scheme of coercion type to be applied on the dataset.

| Coercion Type | Values / Examples | Notes |
| --- | --- | --- | 
| Coerce attributes from XSL | `xslt:<path-to-custom.xsl>` | Ensures customized stylesheet transformation is applied to the coerced dataset. <br>Optionally, may require [Other Coercion Parameter(s)](#other-coercion-parameter-s) configuration |
| Merge attributes from MWL | `merge-mwl:<path-to-merge-mwl.xsl>` | Ensures queried MWL's attributes are coerced in objects stored to archive. <br>Additionally requires [Other Coercion Parameter(s)](#other-coercion-parameter-s) configuration |
| Merge attributes <br>or <br>Nullify Attributes | `merge-attrs:` | Attributes to be merged or nullified shall be specified by [DICOM Attribute Coercion Parameter(s)](#dicom-attribute-coercion-parameter-s) field |
| Supplement attributes from configured device | `sup-from-dev:` | Device's attributes which are to be supplemented shall be referenced in [Device Name Coercion Parameter](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/archiveAttributeCoercion2.html#dcmsupplementfromdevicereference) |
| Anonymize or de-identify attributes | `deidentify:RetainDeviceIdentityOption,RetainUIDsOption` | Supported  De-identification profiles : <br>[BasicApplicationConfidentialityProfile](https://dicom.nema.org/medical/dicom/current/output/html/part15.html#sect_E.2) <br>[RetainLongitudinalTemporalInformationFullDatesOption](https://dicom.nema.org/medical/dicom/current/output/html/part15.html#sect_E.3.6) <br>[RetainDeviceIdentityOption](https://dicom.nema.org/medical/dicom/current/output/html/part15.html#sect_E.3.8) <br>[RetainInstitutionIdentityOption](https://dicom.nema.org/medical/dicom/current/output/html/part15.html#sect_E.3.11) <br>[RetainUIDsOption](https://dicom.nema.org/medical/dicom/current/output/html/part15.html#sect_E.3.9) <br>([proprietary](https://github.com/dcm4che/dcm4chee-arc-light/issues/3696)) `RetainPatientIDHashOption` <br><br>Specify multiple values using comma separator |
| Coerce from leading archive | `leading-arc:<LEADING_ARC_AET>` | |
| Coerce Calling AE Title | `use-calling-aet-as:ScheduledStationAETitle` | Applicable value in URI Scheme Specific Part <br>`ScheduledStationAETitle` <br>`SendingApplicationEntityTitleOfSeries` <br><br>Only applicable for coercing <br>-incoming C-STORE requests to archive<br>-incoming (MWL) C-FIND requests to archive<br>-incoming (MWL) C-FIND responses to archive<br>-outgoing (MWL) C-FIND requests from archive |
| Retrieve object attributes as received | `retrieve-as-received:` | Retrieves object's attributes from local archive to be sent to destination, as it was received from the source. |
| Nullify Pixel Data | `nullify-pixel-data:` | Nullifies Pixel Data from dataset. <br>Most applicable to retrieving study from archive, i.e. outgoing C-STORE requests from archive |
| Trim ISO 2022 Character Set | `trim-ISO2022:` | Replaces single code for Single-Byte Character Sets with Code Extensions by code for Single-Byte Character Sets without Code Extensions in received composite objects. <br>Refer [character sets to which this coercion applies](#trim-iso-2022-character-set). <br><br>Most applicable to coerce <br>-incoming C-STORE requests to archive<br>-incoming (MWL) C-FIND requests to archive<br>-incoming (MWL) C-FIND responses to archive<br>-outgoing (MWL) C-FIND requests from archive |

## Configuration specific to _Supplementing from Device_ coercion type

### [Device Name Coercion Parameter](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/archiveAttributeCoercion2.html#dcmsupplementfromdevicereference)

Applicable only for _Supplement attributes from Device_ Coercion Type explained in [Attribute Coercion URI](#attribute-coercion-uri)

Supplements attributes to
- incoming C-STORE requests on receive of studies to archive
- incoming (MWL) C-FIND requests to archive
- incoming (MWL) C-FIND responses to archive
- outgoing (MWL) C-FIND requests from archive
- incoming MPPS N-CREATE requests to archive

if DICOM attributes are present on device and missing in above incoming / outgoing requests / responses to / from the archive.
[Device level attributes](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/device.html) applied on each entity level are as follows :

| Supplement entity -> <br>-----------------<br>Applicable Device level fields <br>(below) | Instance | MWL | MPPS | Query |
| --- | --- | --- | --- | --- |
| [Issuer of Patient ID](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/device.html#dicomissuerofpatientid) (0010,0021) <br>(0010,0024) | Y | Y | Y | Y |
| [Issuer of Accession Number](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/device.html#dicomissuerofaccessionnumber) (0008,0051) | Y <br>also inside RequestAttributesSequence | Y | Y <br>inside ScheduledStepAttributesSequence | Y <br>also inside RequestAttributesSequence |
| [Issuer of Admission ID](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/device.html#dicomissuerofadmissionid) (0038,0014) | Y | Y | Y | Y |
| [Issuer of Service Episode ID](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/device.html#dicomissuerofserviceepisodeid) (0038,0064) | Y | Y | Y | Y |
| [Issuer of Container Identifier](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/device.html#dicomissuerofcontaineridentifier) (0040,0513) | N | N | N | Y |
| [Issuer of Specimen Identifier](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/device.html#dicomissuerofspecimenidentifier) (0040,0562) | N | N | N | Y |
| [Order Placer Identifier](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/device.html#dicomorderplaceridentifier) (0040,0026) | Y <br>inside RequestAttributesSequence | Y | Y <br>inside ScheduledStepAttributesSequence | Y <br>inside RequestAttributesSequence |
| [Order Filler Identifier](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/device.html#dicomorderfilleridentifier) (0040,0027) | Y <br>inside RequestAttributesSequence | Y | Y <br>inside ScheduledStepAttributesSequence | Y <br>inside RequestAttributesSequence |
| [Manufacturer](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/device.html#dicommanufacturer) (0008,0070) | Y | N | N | N |
| [Manufacturer Model Name](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/device.html#dicommanufacturermodelname) (0008,1090) | Y | N | N | N |
| [Software Version(s)](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/device.html#dicomsoftwareversion) (0018,1020) | Y | N | N | N |
| [Station Name](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/device.html#dicomstationname) (0008,1010) | Y | N | N | N |
| [Device Serial Number](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/device.html#dicomdeviceserialnumber) (0018,1000) | Y | N | N | N |
| [Institution Name(s)](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/device.html#dicominstitutionname) (0008,0080) | Y | N | N | N |
| [Institution Code(s)](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/device.html#dicominstitutioncode) (0008,0082) | Y | N | N | N |
| [Institution Department Name(s)](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/device.html#dicominstitutiondepartmentname) (0008,1040) | Y | N | N | N |
| [Institution Address(s)](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/device.html#dicominstitutionaddress) (0008,0081) | Y | N | N | N |

## Configuration specific to _Merge or Nullify Attributes_ coercion type

### [DICOM Attribute Coercion Parameters](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/archiveAttributeCoercion2.html#dcmmergeattribute)

- Applicable only for _Merge Attributes_ Coercion Type explained in [Attribute Coercion URI](#attribute-coercion-uri)
- DICOM Attribute Coercion Parameters in format _{attributeID}={value}_ wherein specified _{attributeID}_ can be a _Keyword_ or _Tag_ number, some examples :
    - `PatientID=JMS{PatientID}`
    - `PatientID={PatientID,slice,3}`
    - `IssuerOfPatientID={00100010,hash}-{00100030}`
- _{attributeID}_ inside _{value}_ will be replaced by the value of that attribute in the original dataset.
- Available attributes formatting options on coercion :

  | Attributes format | Meaning | Example |
  | --- | --- | --- |
  | `slice` | Slice attribute value from a certain index / position <br>(optionally upto an end index / position) | `PatientID={PatientID,slice,3}` <br>`PatientID={PatientID,slice,3[,7]}` |
  | `hash` | Hash the value of specified attribute | `IssuerOfPatientID={00100010,hash}-{00100030}` |
  | `upper` | Convert specified attribute's value to upper case | `AccessionNumber={AccessionNumber,upper}` |

- To nullify an attribute, just specify attribute without any value _{attributeID}=_, for example :
    - `AccessionNumber=`
    - similar to [Legacy archive attribute coercion](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/archiveAttributeCoercion.html)'s - [Nullify Attribute Tag(s)](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/archiveAttributeCoercion.html#dcmnullifytag)

## Configuration specific to _Coerce from Leading Archive_ coercion type

[Attribute Update Policy](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/archiveAttributeCoercion2.html#dcmattributeupdatepolicy)

- Identifies applicable Attribute Update Policy and is applicable only for _Coerce from leading archive_ Coercion Type explained in [Attribute Coercion URI](#attribute-coercion-uri)
- Default value _MERGE_
- Refer meanings of applied [[Attribute Update Policy]]
- Note : `REPLACE` attribute update policy is not made use of in coercions.

## Configurations specific to _Merge from MWL_ or _Coerce from XSL_ coercion types

### [Other Coercion Parameters](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/archiveAttributeCoercion2.html#dcmcoercionparam)

| Applicability to Coercion Types <br>explained in [Attribute Coercion URI](#attribute-coercion-uri)| Other Coercion Parameters |
| --- | --- |
| Coerce attributes from XSL | `xsl-no-keyword=true` |
| Merge attributes from **_local_** MWL SCP | `match-by=AccessionNumber` <br>`local-mwl-scp=WORKLIST` <br>`local-mwl-status=SCHEDULED` | 
| Merge attributes from **_external_** MWL SCP | `match-by=AccessionNumber` <br>`mwl-scp=EXT_MWLSCP_AE` <br>`filter-by-scu=true` |

#### Other Coercion Parameters - Merge attributes from **_local_** MWL SCP - Notes

1. _match-by_
- Equivalent to legacy coercion's [Merge MWL Matching Key](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/archiveAttributeCoercion.html#dcmmergemwlmatchingkey)
- Specifies attribute of received object to lookup MWL Item used to coerce request attributes. If absent, request attributes of received objects will not be coerced.
- Configurable values for _match-by_ key :

  | Value | Meaning |
  | --- | --- |
  | `AccessionNumber` | Only Accession Number from DICOM images' dataset considered for querying MWLs. |
  | `StudyInstanceUID` | Only Study Instance UID from DICOM images' dataset considered for querying MWLs. | 
  | `PatientID` | Patient ID and Accession Number from DICOM images' dataset considered for querying MWLs. If Accession Number not available in object attributes, only Patient ID considered for querying MWLs. |
  | `PatientIDOnly` | Only Patient ID from DICOM images' dataset considered for querying MWLs. |
  | `PatientIDAccessionNumber` | Patient ID and Accession Number from DICOM images' dataset considered for querying MWLs. If Accession Number not available in object attributes, fall back to Study Instance UID. |
  | `ScheduledProcedureStepID` | Scheduled Procedure Step ID and Study Instance UID from DICOM images' dataset considered for querying MWLs. <br>Note : Scheduled Procedure Step ID is taken from Request Attributes Sequence from DICOM images' dataset. |

2. _local-mwl-scp_
- Equivalent to legacy coercion's [Merge Local MWL SCP(s)](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/archiveAttributeCoercion.html#dcmmergelocalmwlscp)
- AE Title of archive’s MWL SCP used to lookup MWL Item to coerce request attributes of received objects. If absent, the Archive DB is queried for a matching MWL item provided by any Archive MWL AE.
- Multiple values for local MWL SCP can be specified using (`|`) separator, f.e. in CUF `local-mwl-scp=CBLM_CUFVNA|HPRT_CUFVNA`
3. _local-mwl-status_
- Equivalent to [Merge Local MWL With Status(s)](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/archiveAttributeCoercion.html#dcmmergelocalmwlwithstatus)
- Only consider MWL items with one of the specified Scheduled Procedure Step Status codes.
    - SCHEDULED
    - ARRIVED
    - READY
    - STARTED
    - DEPARTED
    - CANCELED
    - DISCONTINUED
    - COMPLETED
- Multiple values for local MWL status can be specified using (`|`) separator, f.e. `local-mwl-status=READY|ARRIVED`

#### Other Coercion Parameters - Merge attributes from **_external_** MWL SCP - Notes

1. _match-by_ : Same as above
2. _mwl-scp_
- Can be only single valued, i.e. only one external MWL SCP AET can be specified.
- Equivalent to legacy coercion's [Merge MWL SCP](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/archiveAttributeCoercion.html#dcmmergemwlscp).
- AE Title of External MWL SCP used to lookup MWL Item to coerce request attributes of received objects. If configured, external MWL SCP is queried by invoking a C-FIND RQ of the DICOM MWL Service and Merge Local MWL SCP is ignored.
3. _filter-by-scu_
- Equivalent to legacy coercion's [Merge MWL Filter by SCU](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/archiveAttributeCoercion.html#dcmmwlimportfilterbyscu)
- Indicates to apply specified filter on matches returned by external MWL SCP.

# Legacy vs New Coercions comparison

There are considerable differences in the way legacy and new archive attribute coercions' functioning and configuration.

## Functional Comparison

| [Legacy archive Attribute Coercion](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/archiveAttributeCoercion.html) | [New Archive Attribute Coercion](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/archiveAttributeCoercion2.html) |
| --- | --- |
| Single use case requires one coercion rule | Single use case requires multiple coercion rules |
| [Sequence of application of coercion for single use case is hardcoded](https://demo.j4care.com:8647/Legacy%20Archive%20Attribute%20Coercion%20-%20Application%20of%20multiple%20coercions%20using%20one%20coercion%20rule.md) | User has flexibility to decide sequence of application of multiple coercion rules for the single use case |
| Certain coercion types applicable only for certain use cases <br>f.e. [Trim ISO 2022](#trim-iso-2022) applicable only for incoming (MWL) C-FIND / C-STORE and outgoing C-FIND requests | Applicability of Coercion types is independent of use case, typically though it may not be a tangible use case <br>f.e. With new coercions, [Trim ISO 2022](#trim-iso-2022) can also be applied to incoming MPPS / outgoing C-STORE requests |

## Configuration Comparison based on Coercion Types

### Supplement from device

| [Legacy archive Attribute Coercion](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/archiveAttributeCoercion.html) | [New Archive Attribute Coercion](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/archiveAttributeCoercion2.html) |
| --- | --- |
| [Supplement from Device](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/archiveAttributeCoercion.html#dcmsupplementfromdevicereference) set to `<device>` from where attributes are to be supplemented | Set [Attribute Coercion URI](#attribute-coercion-uri) to `sup-from-dev:` <br>[Device Name Coercion Parameter](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/archiveAttributeCoercion2.html#dcmsupplementfromdevicereference) set to `<device>` from where attributes are to be supplemented |

### Merge from _local_ MWL

| [Legacy archive Attribute Coercion](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/archiveAttributeCoercion.html) | [New Archive Attribute Coercion](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/archiveAttributeCoercion2.html) |
| --- | --- |
| [Merge MWL Template URI](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/archiveAttributeCoercion.html#dcmmergemwltemplateuri) set to `<path-to-merge-mwl.xsl>` <br>[Merge MWL Matching Key](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/archiveAttributeCoercion.html#dcmmergemwlmatchingkey) <br>[Merge Local MWL SCP(s)](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/archiveAttributeCoercion.html#dcmmergelocalmwlscp) <br>[Merge Local MWL With Status(s)](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/archiveAttributeCoercion.html#dcmmergelocalmwlwithstatus) | Set [Attribute Coercion URI](#attribute-coercion-uri) to `merge-mwl:<path-to-merge-mwl.xsl>` <br> See examples in [Other Coercion Parameter(s)](#other-coercion-parameter-s) & <br>explanation in [Other Coercion Parameter(s) - Merge attributes from local MWL SCP - Notes](#other-coercion-parameter-s-merge-attributes-from-local-mwl-scp-notes) |

### Merge from _external_ MWL

| [Legacy archive Attribute Coercion](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/archiveAttributeCoercion.html) | [New Archive Attribute Coercion](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/archiveAttributeCoercion2.html) |
| --- | --- |
| [Merge MWL Template URI](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/archiveAttributeCoercion.html#dcmmergemwltemplateuri) set to `<path-to-merge-mwl.xsl>` <br>[Merge MWL Matching Key](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/archiveAttributeCoercion.html#dcmmergemwlmatchingkey) <br>[Merge MWL SCP](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/archiveAttributeCoercion.html#dcmmergemwlscp) <br>[Merge MWL Filter by SCU](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/archiveAttributeCoercion.html#dcmmwlimportfilterbyscu) | Set [Attribute Coercion URI](#attribute-coercion-uri) to `merge-mwl:<path-to-merge-mwl.xsl>` <br> See examples in [Other Coercion Parameter(s)](#other-coercion-parameter-s) & <br>explanation in [Other Coercion Parameter(s) - Merge attributes from external MWL SCP - Notes](#other-coercion-parameter-s-merge-attributes-from-external-mwl-scp-notes) |

### Coerce attributes from custom XSL

| [Legacy archive Attribute Coercion](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/archiveAttributeCoercion.html) | [New Archive Attribute Coercion](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/archiveAttributeCoercion2.html) |
| --- | --- |
| [XSL Stylesheet URI](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/archiveAttributeCoercion.html#dcmuri) set to `<path-to-custom.xsl>` <br>(Optional) [No Attribute Keyword](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/archiveAttributeCoercion.html#dcmnokeywords) set to `true` | Set [Attribute Coercion URI](#attribute-coercion-uri) to `xslt:<path-to-custom.xsl>` <br>(Optional) [Other Coercion Parameter(s)](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/archiveAttributeCoercion2.html#dcmcoercionparam) set to `xsl-no-keyword=true` |

### Coerce attributes from Leading Archive

| [Legacy archive Attribute Coercion](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/archiveAttributeCoercion.html) | [New Archive Attribute Coercion](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/archiveAttributeCoercion2.html) |
| --- | --- |
| [Leading C-FIND SCP](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/archiveAttributeCoercion.html#dcmleadingcfindscp) set to `<LEADING_ARC_AET>` | Set [Attribute Coercion URI](#attribute-coercion-uri) to `leading-arc:<LEADING_ARC_AET>` |

### Merge Attributes

| [Legacy archive Attribute Coercion](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/archiveAttributeCoercion.html) | [New Archive Attribute Coercion](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/archiveAttributeCoercion2.html) |
| --- | --- |
| Configure attributes to be merged using [Merge Attribute(s)](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/archiveAttributeCoercion.html#dcmmergeattribute) | Set [Attribute Coercion URI](#attribute-coercion-uri) to `merge-attrs:` <br>Configure attributes to be merged using [DICOM Attribute Coercion Parameter(s)](#dicom-attribute-coercion-parameter-s) |

### Nullify Attributes

| [Legacy archive Attribute Coercion](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/archiveAttributeCoercion.html) | [New Archive Attribute Coercion](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/archiveAttributeCoercion2.html) |
| --- | --- |
| Configure attributes to be nullified using [Nullify Attribute Tag(s)](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/archiveAttributeCoercion.html#dcmnullifytag) <br>eg. `Nullify Attribute Tag(s)` : `00080050` | Set [Attribute Coercion URI](#attribute-coercion-uri) to `merge-attrs:` <br>Configure attributes to be nullified using [DICOM Attribute Coercion Parameter(s)](#dicom-attribute-coercion-parameter-s) <br>eg. `AccessionNumber=` |

### Nullify Issuer of Patient ID

| [Legacy archive Attribute Coercion](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/archiveAttributeCoercion.html) | [New Archive Attribute Coercion](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/archiveAttributeCoercion2.html) |
| --- | --- |
| Configure [Nullify Issuer of Patient ID](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/archiveAttributeCoercion.html#dcmnullifyissuerofpatientid) to `ALWAYS` nullify `Issuer of Patient ID (0010,0021)` and `Issuer of Patient ID Qualifiers Sequence (0010,0024)` in DICOM dataset | Set [Attribute Coercion URI](#attribute-coercion-uri) to `merge-attrs:` <br>Configure attributes to be nullified using [DICOM Attribute Coercion Parameter(s)](#dicom-attribute-coercion-parameter-s) eg. <br>`IssuerOfPatientID=` <br>`IssuerOfPatientIDQualifiersSequence=` |

### Nullify Issuer of Patient ID based on MATCHING or NOT_MATCHING issuers

| [Legacy archive Attribute Coercion](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/archiveAttributeCoercion.html) | [New Archive Attribute Coercion](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/archiveAttributeCoercion2.html) |
| --- | --- |
| Configure [Nullify Issuer of Patient ID](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/archiveAttributeCoercion.html#dcmnullifyissuerofpatientid) to <br>-`MATCHING` <br>or <br>-`NOT_MATCHING` <br>to nullify <br>-`Issuer of Patient ID (0010,0021)` <br>and <br>-`Issuer of Patient ID Qualifiers Sequence (0010,0024)` <br>in DICOM dataset, if their values match / don't match with <br>values specified in [Issuer of Patient IDs](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/archiveAttributeCoercion.html#dcmissuerofpatientid) config <br><br>Set [Issuer of Patient IDs](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/archiveAttributeCoercion.html#dcmissuerofpatientid) with a values of `Issuer of Patient ID (0010,0021)` with(-out) `Issuer of Patient ID Qualifiers Sequence(0010,0024)` to be matched within dataset | Set [Attribute Coercion URI](#attribute-coercion-uri) to `merge-attrs:` <br><br>Configure attributes to be nullified using [DICOM Attribute Coercion Parameter(s)](#dicom-attribute-coercion-parameter-s) <br>-`IssuerOfPatientID=` <br>-`IssuerOfPatientIDQualifiersSequence=` <br><br>Set [Conditions](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/archiveAttributeCoercion2.html#dcmProperty) to values of `Issuer of Patient ID (0010,0021)` with(-out) `Issuer of Patient ID Qualifiers Sequence(0010,0024)` to be matched within dataset. |

### Supplementing Issuer of Patient ID

| [Legacy archive Attribute Coercion](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/archiveAttributeCoercion.html) | [New Archive Attribute Coercion](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/archiveAttributeCoercion2.html) |
| --- | --- |
| Configure [Issuer of Patient ID Format](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/archiveAttributeCoercion.html#dcmissuerofpatientidformat) to f.e.<br>-`{00100010,hash}-{00100030}` <br>implying to use hash value of `Patient Name (0010,0010)` and `Patient's Birth Date (0010,0030)` (from DICOM dataset) separated by `-`. <br><br>Optionally, set [Nullify Issuer of Patient ID](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/archiveAttributeCoercion.html#dcmnullifyissuerofpatientid) / [Issuer of Patient IDs](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/archiveAttributeCoercion.html#dcmissuerofpatientid) to `ALWAYS` nullify `Issuer of Patient ID (0010,0021)` with(-out) `Issuer of Patient ID Qualifiers Sequence(0010,0024)` or to nullify these when values to be matched within dataset are `MATCHING` / `NOT_MATCHING` with values specified in [Issuer of Patient IDs](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/archiveAttributeCoercion.html#dcmissuerofpatientid) | Set [Attribute Coercion URI](#attribute-coercion-uri) to `merge-attrs:` <br><br>Configure `Issuer of Patient ID (0010,0021)` to be merged using [DICOM Attribute Coercion Parameter(s)](#dicom-attribute-coercion-parameter-s) <br>-`IssuerOfPatientID={00100010,hash}-{00100030}` <br><br>//TODO example for `ALWAYS / MATCHING / NOT_MATCHING` |

### Nullify Pixel Data

| [Legacy archive Attribute Coercion](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/archiveAttributeCoercion.html) | [New Archive Attribute Coercion](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/archiveAttributeCoercion2.html) |
| --- | --- |
| Configure _PixelData_ to be nullified using [Nullify Attribute Tag(s)](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/archiveAttributeCoercion.html#dcmnullifytag) <br>eg. `Nullify Attribute Tag(s)` : `7FE00010` | Set [Attribute Coercion URI](#attribute-coercion-uri) to `nullify-pixel-data:` |

### De-identify attributes

Supported De-identification Profiles :
- [BasicApplicationConfidentialityProfile](https://dicom.nema.org/medical/dicom/current/output/html/part15.html#sect_E.2)
- [RetainLongitudinalTemporalInformationFullDatesOption](https://dicom.nema.org/medical/dicom/current/output/html/part15.html#sect_E.3.6)
- [RetainDeviceIdentityOption](https://dicom.nema.org/medical/dicom/current/output/html/part15.html#sect_E.3.8)
- [RetainInstitutionIdentityOption](https://dicom.nema.org/medical/dicom/current/output/html/part15.html#sect_E.3.11)
- [RetainUIDsOption](https://dicom.nema.org/medical/dicom/current/output/html/part15.html#sect_E.3.9)
- ([proprietary](https://github.com/dcm4che/dcm4chee-arc-light/issues/3696)) `RetainPatientIDHashOption`

| [Legacy archive Attribute Coercion](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/archiveAttributeCoercion.html) | [New Archive Attribute Coercion](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/archiveAttributeCoercion2.html) |
| --- | --- |
| Configure one or more de-identification profiles for [De-identification(s)](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/archiveAttributeCoercion.html#dcmdeidentification) | Set [Attribute Coercion URI](#attribute-coercion-uri) to f.e. `deidentify:RetainDeviceIdentityOption,RetainUIDsOption` <br><br>Specify multiple values using comma separator |

### Retrieve object attributes as Received

| [Legacy archive Attribute Coercion](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/archiveAttributeCoercion.html) | [New Archive Attribute Coercion](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/archiveAttributeCoercion2.html) |
| --- | --- |
| Set [Retrieve as Received](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/archiveAttributeCoercion.html#dcmretrieveasreceived) to `true` | Set [Attribute Coercion URI](#attribute-coercion-uri) to `retrieve-as-received:` |

### Coercion to Use Calling AE Title As

The AE Title of Calling system / client is primarily used to coerce incoming (MWL) C-FIND / C-STORE requests to archive.

| [Legacy archive Attribute Coercion](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/archiveAttributeCoercion.html) | [New Archive Attribute Coercion](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/archiveAttributeCoercion2.html) |
| --- | --- |
| Configure [Use Calling AE Title as](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/archiveAttributeCoercion.html#dcmusecallingaetitleas) to either <br>`ScheduledStationAETitle` <br>`SendingApplicationEntityTitleOfSeries` | Set [Attribute Coercion URI](#attribute-coercion-uri) to `use-calling-aet-as:ScheduledStationAETitle` <br>or to <br> `use-calling-aet-as:SendingApplicationEntityTitleOfSeries` |

### Trim ISO 2022 Character Set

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

| [Legacy archive Attribute Coercion](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/archiveAttributeCoercion.html) | [New Archive Attribute Coercion](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/archiveAttributeCoercion2.html) |
| --- | --- |
| Set [Trim ISO 2022 Character Set](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/archiveAttributeCoercion.html#dcmtrimiso2022characterset) to `true` | Set [Attribute Coercion URI](#attribute-coercion-uri) to `trim-ISO2022:`|

# Client Setup Coercion Use-Case Example - Legacy vs New

As an example from a client setup env, consider legacy coercion to merge incoming object's attributes sent by modalities (which are using OMI stream worklist) using (own archive's) local MWL SCP.

The following coercion rule applies coercion types in **_ascending_** order of application
- [Nullification of attributes](#nullify-attributes) : To nullify following attributes, if sent by modalities :
    - `Issuer of Accession Number Sequence (0008,0051)`
    - `Issuer of Patient ID Qualifiers Sequence (0010,0024)`
    - `Issuer of Admission ID Sequence (0038,0014)`
- [Merging of attributes](#merge-attributes) : To coerce attribute `SpecificCharacterSet=ISO_IR 100` in stored dataset.
- [Nullifying Issuer of Patient ID](#nullify-issuer-of-patient-id) : To **_ALWAYS_** nullify `Issuer of Patient ID (0010,0021)` sent by modality, before it is supplemented from `ehCOS-ADT` device's [Issuer of Patient ID](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/device.html#dicomissuerofpatientid) field.
- [Supplementing from Device](#supplement-from-device) : To supplement `Issuer of Patient ID (0010,0021)` value as `JMS` from `ehCOS-ADT` device's [Issuer of Patient ID](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/device.html#dicomissuerofpatientid) field.
- [Merge attributes from _local_ MWL](#merge-from-local-mwl) : To merge incoming objects' attributes from MWL items in archive's DB (created by HL7 OMI messages)

## [Legacy archive Attribute Coercion](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/archiveAttributeCoercion.html)

**Using UI**
````
Name                         : coerce-c-store-rq - moo-pwo2vna
DIMSE                        : C_STORE_RQ
DICOM Transfer Role          : SCU
Conditions                   : ReceivingApplicationEntityTitle=VNADEVA_MOO.*|VNADEVB_MOO.*|VNADEVA_PWO.*|VNADEVB_PWO.*
Nullify Issuer Of Patient ID : ALWAYS
Nullify Attribute Tag(s)     : 00080051
                               00100024
                               00380014
Supplement from Device       : ehCOS-ADT
Merge Attributes             : SpecificCharacterSet=ISO_IR 100
Merge MWL Matching Key       : AccessionNumber
Merge MWL Template URI       : ${jboss.server.temp.url}/dcm4chee-arc/mwl2study-cuf.xsl
Merge MWL Local SCP(s)       : CBLM_CUFVNA
                               CALM_CUFVNA
                               CALV_CUFVNA
                               HTJO_CUFVNA
                               HSTR_CUFVNA
````

**Using Ldif**
````
dn: cn=coerce-c-store-rq - moo-pwo2vna,dicomDeviceName=arc1-a,cn=Devices,cn=DICOM Configuration,dc=dcm4che,dc=org
objectClass: dcmArchiveAttributeCoercion
cn: coerce-c-store-rq - moo-pwo2vna
dcmDIMSE: C_STORE_RQ
dicomTransferRole: SCU
dcmMergeMWLMatchingKey: AccessionNumber
dcmMergeMWLTemplateURI: ${jboss.server.temp.url}/dcm4chee-arc/mwl2study-cuf.xsl
dcmNullifyIssuerOfPatientID: ALWAYS
dcmNullifyTag: 00080051
dcmNullifyTag: 00100024
dcmNullifyTag: 00380014
dcmProperty: ReceivingApplicationEntityTitle=VNADEVA_MOO.*|VNADEVB_MOO.*|VNADEVA_PWO.*|VNADEVB_PWO.*
dcmSupplementFromDeviceReference: dicomDeviceName=ehCOS-ADT,cn=Devices,cn=DICOM Configuration,dc=dcm4che,dc=org
dcmMergeLocalMWLSCP: CBLM_CUFVNA
dcmMergeLocalMWLSCP: CALV_CUFVNA
dcmMergeLocalMWLSCP: HTJO_CUFVNA
dcmMergeLocalMWLSCP: CALM_CUFVNA
dcmMergeLocalMWLSCP: HSTR_CUFVNA
````

## [New archive Attribute Coercion](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/archiveAttributeCoercion2.html)

To apply **_same sequence of coercion types_** using new archive attribute coercion, above **_one legacy coercion_** shall be split into **_multiple new coercions_** for explained use case.
- Highest [Attribute Coercion Priority](#attribute-coercion-priority) is applied first.
- Exactly same [DIMSE](#dimse) / [DICOM Transfer Role](#dicom-transfer-role) / [Conditions](#conditions) are used.

**Using UI**
````
Name                         : coerce-c-store-rq - moo-pwo2vna - nullifyIssuers
DIMSE                        : C_STORE_RQ
DICOM Transfer Role          : SCU
Conditions                   : ReceivingApplicationEntityTitle=VNADEVA_MOO.*|VNADEVB_MOO.*|VNADEVA_PWO.*|VNADEVB_PWO.*
Attribute Coercion Priority  : 3
Attribute Coercion URI       : merge-attrs:
DICOM Attribute Coercion     : 00080051 
Parameter(s)                   00100021
                               00100024
                               00380014
````

````
Name                         : coerce-c-store-rq - moo-pwo2vna - mergeSpecificCharSet
DIMSE                        : C_STORE_RQ
DICOM Transfer Role          : SCU
Conditions                   : ReceivingApplicationEntityTitle=VNADEVA_MOO.*|VNADEVB_MOO.*|VNADEVA_PWO.*|VNADEVB_PWO.*
Attribute Coercion Priority  : 2
Attribute Coercion URI       : merge-attrs:
DICOM Attribute Coercion     : SpecificCharacterSet=ISO_IR 100
Parameter(s)
````

````
Name                         : coerce-c-store-rq - moo-pwo2vna - mergeSpecificCharSet
DIMSE                        : C_STORE_RQ
DICOM Transfer Role          : SCU
Conditions                   : ReceivingApplicationEntityTitle=VNADEVA_MOO.*|VNADEVB_MOO.*|VNADEVA_PWO.*|VNADEVB_PWO.*
Attribute Coercion Priority  : 1
Attribute Coercion URI       : sup-from-dev:
Device Name Coercion         : ehCOS-ADT
Parameter
````

````
Name                         : coerce-c-store-rq - moo-pwo2vna - mergeSpecificCharSet
DIMSE                        : C_STORE_RQ
DICOM Transfer Role          : SCU
Conditions                   : ReceivingApplicationEntityTitle=VNADEVA_MOO.*|VNADEVB_MOO.*|VNADEVA_PWO.*|VNADEVB_PWO.*
Attribute Coercion Priority  : 0
Attribute Coercion URI       : merge-mwl:${jboss.server.temp.url}/dcm4chee-arc/mwl2study-cuf.xsl
Other Coercion Parameter(s)  : match-by=AccessionNumber
                               local-mwl-scp=CBLM_CUFVNA|CALM_CUFVNA|CALV_CUFVNA|HTJO_CUFVNA|HSTR_CUFVNA
````

**Using Ldif**
````
dn: cn=coerce-c-store-rq - moo-pwo2vna - nullifyIssuers,dicomDeviceName=arc1-a,cn=Devices,cn=DICOM Configuration,dc=dcm4che,dc=org
objectClass: dcmArchiveAttributeCoercion2
cn: coerce-c-store-rq - moo-pwo2vna - nullifyIssuers
dcmDIMSE: C_STORE_RQ
dicomTransferRole: SCU
dcmRulePriority: 3
dcmProperty: ReceivingApplicationEntityTitle=VNADEVA_MOO.*|VNADEVB_MOO.*|VNADEVA_PWO.*|VNADEVB_PWO.*
dcmURI: merge-attrs:
dcmCoercionParam: 00080051=
dcmCoercionParam: 00100021=
dcmCoercionParam: 00100024=
dcmCoercionParam: 00380014=
````

````
dn: cn=coerce-c-store-rq - moo-pwo2vna - mergeSpecificCharSet,dicomDeviceName=arc1-a,cn=Devices,cn=DICOM Configuration,dc=dcm4che,dc=org
objectClass: dcmArchiveAttributeCoercion2
cn: coerce-c-store-rq - moo-pwo2vna - mergeSpecificCharSet
dcmDIMSE: C_STORE_RQ
dicomTransferRole: SCU
dcmRulePriority: 2
dcmProperty: ReceivingApplicationEntityTitle=VNADEVA_MOO.*|VNADEVB_MOO.*|VNADEVA_PWO.*|VNADEVB_PWO.*
dcmURI: merge-attrs:
dcmCoercionParam: 00080005=ISO_IR 100
````

````
dn: cn=coerce-c-store-rq - moo-pwo2vna - supplementIssuerOfPIDFromDevice,dicomDeviceName=arc1-a,cn=Devices,cn=DICOM Configuration,dc=dcm4che,dc=org
objectClass: dcmArchiveAttributeCoercion2
cn: coerce-c-store-rq - moo-pwo2vna - supplementIssuerOfPIDFromDevice
dcmDIMSE: C_STORE_RQ
dicomTransferRole: SCU
dcmRulePriority: 1
dcmProperty: ReceivingApplicationEntityTitle=VNADEVA_MOO.*|VNADEVB_MOO.*|VNADEVA_PWO.*|VNADEVB_PWO.*
dcmURI: sup-from-dev:
dcmSupplementFromDeviceReference: dicomDeviceName=ehCOS-ADT,cn=Devices,cn=DICOM Configuration,dc=dcm4che,dc=org
````

````
dn: cn=coerce-c-store-rq - moo-pwo2vna - mergeMWL,dicomDeviceName=arc1-a,cn=Devices,cn=DICOM Configuration,dc=dcm4che,dc=org
objectClass: dcmArchiveAttributeCoercion2
cn: coerce-c-store-rq - moo-pwo2vna - mergeMWL
dcmDIMSE: C_STORE_RQ
dicomTransferRole: SCU
dcmRulePriority: 0
dcmProperty: ReceivingApplicationEntityTitle=VNADEVA_MOO.*|VNADEVB_MOO.*|VNADEVA_PWO.*|VNADEVB_PWO.*
dcmURI: merge-mwl:${jboss.server.temp.url}/dcm4chee-arc/mwl2study-cuf.xsl
dcmSupplementFromDeviceReference: dicomDeviceName=ehCOS-ADT,cn=Devices,cn=DICOM Configuration,dc=dcm4che,dc=org
````