Content
- [Overview](#overview)
- [Cascaded Sequence of application of multiple coercions using one coercion rule](#cascaded-sequence-of-application-of-multiple-coercions-using-one-coercion-rule)

## Overview

![](https://raw.githubusercontent.com/wiki/dcm4che/dcm4chee-arc-light/images/attribute-coercions/legacy/legacy-attr-coerce-c-store-rq-scp-overview.png)

Following fields of an archive attribute coercion rule determine whether a particular rule will get applied or not. To coerce outgoing studies, fields should be configured as

![](https://raw.githubusercontent.com/wiki/dcm4che/dcm4chee-arc-light/images/attribute-coercions/legacy/legacy-attr-coerce-c-store-rq-scp-match-criteria.png)

| **Coercion Rule field** | **Value / Notes** |
| --- | --- |
| [DIMSE](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/archiveAttributeCoercion.html#dcmdimse) | C_STORE_RQ |
| [Role](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/archiveAttributeCoercion.html#dicomtransferrole) | SCP |
| [SOP Class UID](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/archiveAttributeCoercion.html#dcmsopclass) | May be configured to one of [Query Retrieve SOP Classess](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/specs/query-retrieve/query-retrieve.html#id15) to limit the rule only to certain Q/R types |
| [Conditions](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/archiveAttributeCoercion.html#dcmproperty) | May be configured according to requirement, to limit the rule only to certain conditions. eg. <br>`SendingApplicationEntityTitle=MOD_US01` or <br> `Modality=CR\|CT` (specifying multiple values separated by `\|`) or <br>`Modality!=CR\|CT` (specifying multiple values separated by `\|` with _not equals_ condition) |
| [Rule Priority](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/archiveAttributeCoercion.html#dcmrulepriority) | If multiple coercion rules with exact values for above 4 fields are configured, **higher rule priority coercion rule takes precedence** |

## Cascaded Sequence of application of multiple coercions using one coercion rule

Outgoing studies sent by archive can be coerced using one or more coercion features available in a coercion rule as shown below.
- eg. If corresponding shown fields are configured, anonymization of studies sent from archive is applied last

**Note : Each coercion type gets applied only if corresponding fields are configured. Examples shown for some fields.**

![](https://raw.githubusercontent.com/wiki/dcm4che/dcm4chee-arc-light/images/attribute-coercions/legacy/legacy-attr-coerce-c-store-rq-scp-coercion-sequence.png)

| **Coercion Feature** | **Description** |
| --- | --- |
| Retrieve as Received | Retrieve study from local archive to be sent to destination, <br>as it was received from the source. <br>Retrieve as Received feature redundant if any of the below coercion features are applied |
| Coerce attributes from Leading archive | Query Leading archive for study using Study UID (of study retrieved from local archive) <br>and coerce dataset of retrieved study objects based on configured [Attribute Update Policy](https://github.com/dcm4che/dcm4chee-arc-light/wiki/Attribute-Update-Policy) |
| Nullify Tags | Used for nullifying values of one or more DICOM tags in dataset of retrieved study objects <br>eg. To nullify OriginalAttributesSequence use _04000561_ |
| Merge Attributes | Used for merging values of one or more DICOM tags in dataset of retrieved study objects using <br>different [Attribute Formats](https://github.com/dcm4che/dcm4che/blob/master/dcm4che-core/src/main/java/org/dcm4che3/util/AttributesFormat.java#L246-L337) <br>- eg. _PatientID=JMS{PatientID}_ (eg. if sending to _AGFA_) <br>or by specifying static values in combination with received values. <br>- eg. _SpecificCharacterSet=ISO_IR 100_ |
| Coerce from XSL | Coerce one or more attributes using XSL stylesheet for more customization. Vendor may create customized stylesheets and configure this field to use it from the path specified in vendor's file system. |
| Deidentify | Anonymize dataset of retrieved study objects (retrieved from local archive) according to one or more [Deidentification profiles](https://github.com/dcm4che/dcm4che/blob/master/dcm4che-deident/src/main/java/org/dcm4che3/deident/DeIdentifier.java#L398-L414). <br>One or more of above coercions may become redundant, as anonymization may get applied on them. |
