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

A brief outline showing possible combinations of DIMSE transactions with datasets coming in or going out of archive

![](https://raw.githubusercontent.com/wiki/dcm4che/dcm4chee-arc-light/images/attribute-coercions/attribute-coercions-basic-overview.jpg)

For each combination of DIMSE transactions with incoming / outgoing datasets, coercion features can be applied in
- A cascaded sequence depending on configured fields in [legacy archive attribute coercion rule](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/archiveAttributeCoercion.html).
    - [[Legacy Archive Attribute Coercion - Application of multiple coercions using one coercion rule]]

OR
- Multiple [new archive attribute coercions](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/archiveAttributeCoercion2.html) can be applied for a use case, without the dependency on hardcoding of coercions' application as present in legacy archive attribute coercions above.
    - [[New Archive Attribute Coercion - Application of multiple coercions for one use case using multiple rules]] 