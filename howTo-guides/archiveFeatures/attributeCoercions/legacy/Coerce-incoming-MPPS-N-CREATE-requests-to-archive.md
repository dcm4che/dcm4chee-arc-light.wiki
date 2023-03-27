Content
- [Overview](#overview)
- [Cascaded Sequence of application of multiple coercions using one coercion rule](#cascaded-sequence-of-application-of-multiple-coercions-using-one-coercion-rule)

## Overview

![](https://raw.githubusercontent.com/wiki/dcm4che/dcm4chee-arc-light/images/attribute-coercions/legacy/legacy-attr-coerce-n-create-rq-scu-overview.png)

Following fields of an archive attribute coercion rule determine whether a particular rule will get applied or not. To coerce incoming MPPS N-CREATE requests, fields should be configured as

![](https://raw.githubusercontent.com/wiki/dcm4che/dcm4chee-arc-light/images/attribute-coercions/legacy/legacy-attr-coerce-n-create-rq-scu-match-criteria.png)

| **Coercion Rule field**|**Value / Notes** |
| --- | --- |
| [DIMSE](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/archiveAttributeCoercion.html#dcmdimse) | N_CREATE_RQ |
| [Role](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/archiveAttributeCoercion.html#dicomtransferrole) | SCU |
| [SOP Class UID](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/archiveAttributeCoercion.html#dcmsopclass) | May be configured to one of [MPPS SOP Class](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/specs/workflow/workflow.html#id9) |
| [Conditions](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/archiveAttributeCoercion.html#dcmproperty) | May be configured according to requirement, to limit the rule only to certain conditions. eg. <br>`SendingApplicationEntityTitle=MOD_US01` or <br> `Modality=CR\|CT` (specifying multiple values separated by `\|`) or <br>`Modality!=CR\|CT` (specifying multiple values separated by `\|` with _not equals_ condition) |
| [Rule Priority](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/archiveAttributeCoercion.html#dcmrulepriority) | If multiple coercion rules with exact values for above 4 fields are configured, **higher rule priority coercion rule takes precedence** |

## Cascaded Sequence of application of multiple coercions using one coercion rule

Incoming MPPS requests received by archive can be coerced using one or more coercion features available in a coercion rule as shown below.
- eg. If all shown fields are configured, nullifying attributes is applied first, whereas coercing by XSL stylesheet is applied at last.

**Note : Each coercion type gets applied only if corresponding fields are configured. Examples shown for some fields.**

![](https://raw.githubusercontent.com/wiki/dcm4che/dcm4chee-arc-light/images/attribute-coercions/legacy/legacy-attr-coerce-n-create-rq-scu-coercion-sequence.png)

| **Coercion Feature** | **Description** |
| --- | --- |
| Nullify Tags | Used for nullifying values of one or more DICOM tags in received MPPS dataset |
| Merge Attributes | Used for merging values of one or more DICOM tags in received MPPS dataset using <br>different [Attribute Formats](https://github.com/dcm4che/dcm4che/blob/master/dcm4che-core/src/main/java/org/dcm4che3/util/AttributesFormat.java#L246-L337) <br>- eg. PatientID={PatientID,slice,3} <br>or by specifying static dummy values in combination with received values. <br>- eg. PerformedProcedureStepID=PPS-{PerformedProcedureStepID} |
| Supplement from device | [Supplement one or more attributes in received MPPS dataset](https://github.com/dcm4che/dcm4chee-arc-light/wiki/Supplement-received-MPPS-and-DICOM-Objects-with-Attributes#overview) |
| Coerce from XSL | Coerce one or more attributes using XSL stylesheet for more customization |