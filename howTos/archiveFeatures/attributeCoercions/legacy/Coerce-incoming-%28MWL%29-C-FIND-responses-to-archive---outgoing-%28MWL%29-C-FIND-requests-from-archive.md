Content
- [Overview](#overview)
- [Cascaded Sequence of application of multiple coercions using one coercion rule](#cascaded-sequence-of-application-of-multiple-coercions-using-one-coercion-rule)

## Overview

This page briefly describes how C-FIND requests sent from archive as well as C-FIND responses received by archive can be coerced. In both cases archive acts as Service Class User (SCU)

**Note : The sequence of application of coercion features in both cases remains same.**

Following fields of an archive attribute coercion rule determine whether a particular rule will get applied or not. To coerce incoming MWL C-FIND requests, fields should be configured as

![](https://raw.githubusercontent.com/wiki/dcm4che/dcm4chee-arc-light/images/attribute-coercions/legacy/legacy-attr-coerce-c-find-rq-rsp-scp-overview-match-criteria.jpg)

[Rule Priority](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/archiveAttributeCoercion.html#dcmrulepriority) : For each shown DIMSE transaction, if multiple coercion rules with exact values for specified fields are configured, **higher rule priority coercion rule takes precedence**

| **Coercion Rule field** | **Value / Notes** |
| --- | --- |
| [Conditions](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/archiveAttributeCoercion.html#dcmproperty) | May be configured according to requirement, to limit the rule only to certain conditions. eg. <br>`SendingApplicationEntityTitle=MOD_US01` or <br> `Modality=CR\|CT` (specifying multiple values separated by `\|`) or <br>`Modality!=CR\|CT` (specifying multiple values separated by `\|` with _not equals_ condition) |

## Cascaded Sequence of application of multiple coercions using one coercion rule

Incoming MWL C-FIND requests received by archive can be coerced using one or more coercion features available in a coercion rule as shown below.
- eg. If corresponding shown fields are configured, coercing by XSL stylesheet is applied at last.

**Note : Each coercion type gets applied only if corresponding fields are configured. Examples shown for some fields.**

![](https://raw.githubusercontent.com/wiki/dcm4che/dcm4chee-arc-light/images/attribute-coercions/legacy/legacy-attr-coerce-c-find-rq-rsp-scp-coercion-sequence.jpg)

| **Coercion Feature** | **Description** |
| --- | --- |
| Use Calling AE Title as | Typically useful to set _Scheduled Station AE Title_ in _Scheduled Procedure Step Sequence_ <br>DICOM field to AET of equipment which invoked MWL C-FIND request |
| Trim ISO 2022 Character Set | Used for replacing _single code for Single-Byte Character Sets with Code Extensions_ <br>with _code for Single-Byte Character Sets without Code Extensions_ |
| Nullify Tags | Used for nullifying values of one or more DICOM tags in dataset. <br>eg. To nullify _IssuerOfAccessionNumberSequence_ use _00080051_ |
| Merge Attributes | Used for merging values of one or more DICOM tags in dataset using <br>different [Attribute Formats](https://github.com/dcm4che/dcm4che/blob/master/dcm4che-core/src/main/java/org/dcm4che3/util/AttributesFormat.java#L246-L337) <br>or by specifying static values in combination with received values. <br>- eg. _PatientID={PatientID,slice,3}_ <br>or by specifying static values in combination with received values. <br>- eg. _AdmissionID=ADM-{AdmissionID}_ |
| Nullify Issuer of Patient ID | Nullify Issuer of Patient ID _ALWAYS_ or <br>if Issuer of Patient ID in dataset matches or does not match <br>with configured [Issuer of Patient ID](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/archiveAttributeCoercion.html#dcmissuerofpatientid) |
| Supplement Issuer of Patient ID | Supplement value for Issuer of Patient ID based on configured format. <br>- eg. _pdgen-{00100010,hash}-{00100030}_ |
| Supplement from device | Supplement one or more [issuer specific attributes configured on device level](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/device.html) - in dataset. The device which is used for supplementing shall contain one or more DICOM fields configured on it. eg _[Institution Name](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/device.html#dicominstitutionname), [Issuer Of Patient ID](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/device.html#dicomissuerofpatientid)_ etc. |
| Coerce from XSL | Coerce one or more attributes using XSL stylesheet for more customization. Vendor may create customized stylesheets and configure this field to use it from the path specified in vendor's file system. <br>- eg. Coerce SPS Status in MWL C-FIND response returned from AGFA |