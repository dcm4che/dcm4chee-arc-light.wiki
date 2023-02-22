Content
- [Overview](#overview)
- [Cascaded Sequence of application of multiple coercions using one coercion rule](#cascaded-sequence-of-application-of-multiple-coercions-using-one-coercion-rule)

## Overview

![](https://raw.githubusercontent.com/wiki/dcm4che/dcm4chee-arc-light/images/attribute-coercions/legacy/legacy-attr-coerce-c-store-rq-scu-overview.png)

Following fields of an archive attribute coercion rule determine whether a particular rule will get applied or not. To coerce incoming studies, fields should be configured as

![](https://raw.githubusercontent.com/wiki/dcm4che/dcm4chee-arc-light/images/attribute-coercions/legacy/legacy-attr-coerce-c-store-rq-scu-match-criteria.png)

| **Coercion Rule field** | **Value / Notes** |
| --- | --- | 
| [DIMSE](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/archiveAttributeCoercion.html#dcmdimse) | C_STORE_RQ |
| [Role](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/archiveAttributeCoercion.html#dicomtransferrole) | SCU |
| [SOP Class UID](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/archiveAttributeCoercion.html#dcmsopclass) | May be configured to one of [Storage SOP Classess](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/specs/storage/storage.html#sop-classes) to limit the rule only to certain types of SOP Class objects |
| [Conditions](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/archiveAttributeCoercion.html#dcmproperty) | May be configured according to requirement, to limit the rule only to certain conditions. eg. <br>`SendingApplicationEntityTitle=MOD_US01` or <br> `Modality=CR\|CT` (specifying multiple values separated by `\|`) or <br>`Modality!=CR\|CT` (specifying multiple values separated by `\|` with _not equals_ condition) |
| [Rule Priority](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/archiveAttributeCoercion.html#dcmrulepriority) | If multiple coercion rules with exact values for above 4 fields are configured, **higher rule priority coercion rule takes precedence** |

## Cascaded Sequence of application of multiple coercions using one coercion rule

Incoming studies received by archive can be coerced using one or more coercion features available in a coercion rule in the following sequence as shown below.
- eg. If all shown fields are configured, coercing by leading archive is applied first, whereas coercing by XSL stylesheet is applied at last

**Note : Each coercion type gets applied only if corresponding fields are configured. Examples shown for some fields.**

![](https://raw.githubusercontent.com/wiki/dcm4che/dcm4chee-arc-light/images/attribute-coercions/legacy/legacy-attr-coerce-c-store-rq-scu-coercion-sequence.jpg)

| **Coercion Feature** | **Description** |
| --- | --- |
| Coerce attributes from Leading archive | Query Leading archive for study using Study UID in received dataset <br>and coerce based on configured [Attribute Update Policy](https://github.com/dcm4che/dcm4chee-arc-light/wiki/Attribute-Update-Policy) |
| Use Calling AE Title as | Typically useful to set _Sending Application Entity Title of Series_ <br>DICOM field to calling AET of equipment storing studies to archive |
| Trim ISO 2022 Character Set | Used for replacing _single code for Single-Byte Character Sets with Code Extensions_ <br>with _code for Single-Byte Character Sets without Code Extensions_ |
| Nullify Tags | Used for nullifying values of one or more DICOM tags in received dataset. Values need to be specified always as DICOM tag of attribute to be nullified as hex string. <br>eg. To nullify _IssuerOfAccessionNumberSequence_ use _00080051_ |
| Merge Attributes | Used for merging values of one or more DICOM tags in received dataset using <br>different [Attribute Formats](https://github.com/dcm4che/dcm4che/blob/master/dcm4che-core/src/main/java/org/dcm4che3/util/AttributesFormat.java#L246-L337) <br>- eg. _PatientID={PatientID,slice,3}_ <br>or by specifying static values in combination with received values. <br>- eg. _AdmissionID=ADM-{AdmissionID}_ |
| Nullify Issuer of Patient ID | Nullify Issuer of Patient ID _ALWAYS_ or <br>if Issuer of Patient ID in received dataset matches or does not match <br>with configured [Issuer of Patient ID](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/archiveAttributeCoercion.html#dcmissuerofpatientid) |
| Supplement Issuer of Patient ID | Supplement value for Issuer of Patient ID based on configured format <br>- eg. _pdgen-{00100010,hash}-{00100030}_ |
| Supplement from device | [Supplement one or more attributes in received dataset](https://github.com/dcm4che/dcm4chee-arc-light/wiki/Supplement-received-MPPS-and-DICOM-Objects-with-Attributes#overview). The device which is used for supplementing shall contain one or more DICOM fields configured on it. eg _[Institution Name](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/device.html#dicominstitutionname), [Issuer Of Patient ID](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/device.html#dicomissuerofpatientid)_ etc. |
| Merge from MWL | Search for MWL in [external](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/archiveAttributeCoercion.html#dcmmergemwlscp) or [local](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/archiveAttributeCoercion.html#dcmmergelocalmwlscp) archive based on <br>specified [Merge MWL Matching Key](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/archiveAttributeCoercion.html#dcmmergemwlmatchingkey) (typically set to _AccessionNumber_) and coerce attributes according to configured stylesheet specified in [Merge MWL Template URI](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/archiveAttributeCoercion.html#dcmmergemwltemplateuri) (typically configured to use [default mwl2series.xsl](https://github.com/dcm4che/dcm4chee-arc-light/blob/master/dcm4chee-arc-conf-data/src/main/resources/mwl2series.xsl) in archive's default vendor data location (i.e. `${jboss.server.temp.url}/dcm4chee-arc/mwl2series.xsl`) or customized stylesheet based on default located at path specified in vendor's file system.) |
| Coerce from XSL | Coerce one or more attributes using XSL stylesheet for more customization. Vendor may create customized stylesheets and configure this field to use it from the path specified in vendor's file system. |