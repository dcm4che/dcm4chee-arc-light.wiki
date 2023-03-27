[New](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/archiveAttributeCoercion2.html) / [Legacy](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/archiveAttributeCoercion.html) Archive Attribute Coercions can be used to alter :

- Incoming datasets of

| **Transaction** <br>([DIMSE](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/archiveAttributeCoercion2.html#dcmDIMSE)) | **External Client Role** <br>([DICOM Transfer Role](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/archiveAttributeCoercion2.html#dicomtransferrole)) | **Archive Function** |
| --- | --- | --- |
| DICOM MPPS _N_CREATE_RQ_ | _SCU_ | Archive is receiver of MPPS requests |
| DICOM (STOW) _C_STORE_RQ_ | _SCU_ | Archive is receiver of C_STORE requests (studies / series / instances) |
| DICOM (QIDO) _C_FIND_RQ_ | _SCU_ | Archive is receiver of C_FIND requests |
| DICOM (QIDO) _C_FIND_RSP_ | _SCP_ | Archive is receiver of C_FIND responses |

- Outgoing datasets of

| **Transaction** <br>([DIMSE](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/archiveAttributeCoercion2.html#dcmDIMSE)) | **External Client Role** <br>([DICOM Transfer Role](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/archiveAttributeCoercion2.html#dicomtransferrole)) | **Archive Function** |
| --- | --- | --- |
| DICOM (WADO) _C_STORE_RQ_ | _SCP_ | Archive is sender of C_STORE requests (studies / series / instances) |
| DICOM (QIDO) _C_FIND_RQ_ | _SCP_ | Archive is sender of C_FIND requests |
| DICOM (QIDO) _C_FIND_RSP_ | _SCU_ | Archive is sender of C_FIND responses |

using one or more Coercion Types as described below : 

|**Coercion Type**|**Description**|
| --- | --- |
| Merge from MWL | Search for MWL in [external](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/archiveAttributeCoercion.html#dcmmergemwlscp) or [local](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/archiveAttributeCoercion.html#dcmmergelocalmwlscp) archive based on specific matching key (typically set to _AccessionNumber_ or _PatientIDAccessionNumber_) and coerce attributes according to configured / customized stylesheet specified in the URI field. |
| Merge or Nullify Attributes | Used for merging or nullifying values of one or more DICOM attributes in a dataset using different [[Attributes Formatting Options on Coercions]] |
| Coerce from XSL | Coerce one or more attributes using XSL stylesheet. Can be customized as per vendor's requirements. |
| [[Supplement Dataset Attributes from Device]] | The device which is used for supplementing shall contain one or more DICOM fields configured on it, whose values are used for supplementing missing attributes in the dataset |
| Anonymizing data | Anonymize one or more attributes in a dataset according to one or more [[De-identification Profiles supported for Coercions]] |
| Use Calling AE Title as | Typically useful to set _Sending Application Entity Title of Series_ <br>DICOM field to calling AET of equipment storing studies to archive |
| Coerce attributes from Leading archive | Query Leading archive for study using Study UID in received dataset and coerce based on configured [[Attribute Update Policy]] |
| [[Trim ISO 2022 Character Sets using Coercions]] | Used for replacing _single code for Single-Byte Character Sets with Code Extensions_ with _code for Single-Byte Character Sets without Code Extensions_ in a dataset. |
| Retrieve as Received | Retrieve object's dataset from local archive to be sent to a destination, as it was received from the source. |
| Nullify Pixel Data | Nullifies `Pixel Data (7FE0,0010)` in the dataset. |

A brief outline showing possible combinations of DIMSE transactions with datasets coming in or going out of archive

![](https://raw.githubusercontent.com/wiki/dcm4che/dcm4chee-arc-light/images/attribute-coercions/attribute-coercions-basic-overview.jpg)

For each combination of DIMSE transactions with incoming / outgoing datasets, coercion features can be applied in
- A cascaded sequence depending on configured fields in [legacy archive attribute coercion rule](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/archiveAttributeCoercion.html).
    - [[Legacy Archive Attribute Coercion - Application of multiple coercions using one coercion rule]]

OR
- Multiple [new archive attribute coercions](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/archiveAttributeCoercion2.html) can be applied for a use case, without the dependency on hardcoding of coercions' application as present in legacy archive attribute coercions above.
    - [[New Archive Attribute Coercion - Application of multiple coercions for one use case using multiple rules]] 