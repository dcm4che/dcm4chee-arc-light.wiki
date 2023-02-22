Content
- [Overview](#overview)
- [Cascaded Sequence of application of multiple coercions using one coercion rule](#cascaded-sequence-of-application-of-multiple-coercions-using-one-coercion-rule)

## Overview

Following fields of an archive attribute coercion rule determine whether a particular rule will get applied or not. To coerce outgoing (MWL) C-FIND responses, fields should be configured as

![](https://raw.githubusercontent.com/wiki/dcm4che/dcm4chee-arc-light/images/attribute-coercions/legacy/legacy-attr-coerce-c-find-rsp-scu-overview-match-criteria.png)

[Rule Priority](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/archiveAttributeCoercion.html#dcmrulepriority) : For each shown DIMSE transaction, if multiple coercion rules with exact values for specified fields are configured, **higher rule priority coercion rule takes precedence**

| **Coercion Rule field** | **Value / Notes** |
| --- | --- |
| [Conditions](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/archiveAttributeCoercion.html#dcmproperty) | May be configured according to requirement, to limit the rule only to certain conditions. eg. <br>`SendingApplicationEntityTitle=MOD_US01` or <br> `Modality=CR\|CT` (specifying multiple values separated by `\|`) or <br>`Modality!=CR\|CT` (specifying multiple values separated by `\|` with _not equals_ condition) |

## Cascaded Sequence of application of multiple coercions using one coercion rule

Outgoing (MWL) C-FIND responses sent from archive can be coerced using one or more coercion features available in a coercion rule as shown below.
- eg. If corresponding shown fields are configured, coercing by XSL stylesheet is applied at last.

**Note : Each coercion type gets applied only if corresponding fields are configured. Examples shown for some fields.**

![](https://raw.githubusercontent.com/wiki/dcm4che/dcm4chee-arc-light/images/attribute-coercions/legacy/legacy-attr-coerce-c-find-rsp-scu-coercion-sequence.png)

| **Coercion Feature** | **Description** |
| --- | --- |
| Coerce attributes from Leading archive | Query Leading archive for study using Study UID in MWL <br>and coerce based on configured [Attribute Update Policy](https://github.com/dcm4che/dcm4chee-arc-light/wiki/Attribute-Update-Policy) |
| Nullify Tags | Used for nullifying values of one or more DICOM tags in outgoing (MWL) C-FIND response. <br>eg. To nullify _IssuerOfAccessionNumberSequence_ use _00080051_ |
| Merge Attributes | Used for merging values of one or more DICOM tags in outgoing (MWL) C-FIND response using <br>different [Attribute Formats](https://github.com/dcm4che/dcm4che/blob/master/dcm4che-core/src/main/java/org/dcm4che3/util/AttributesFormat.java#L246-L337) <br>or by specifying static values in combination with attributes values. <br>- eg. _PatientID={PatientID,slice,3}_ <br>or by specifying static values in combination with received values. <br>- eg. _AdmissionID=ADM-{AdmissionID}_ |
| Coerce from XSL | Coerce one or more attributes using XSL stylesheet for more customization <br>- eg. Nullify Patient Address and/or adjust patient middle name in outgoing (MWL) C-FIND response. <br>Vendor may create customized stylesheets and configure this field to use it from the path specified in vendor's file system. <br>- eg. Nullify Patient Address in MWL C-FIND response sent from archive to modalities |
