Below attributes formatting options can be applied using :

- [Legacy Archive Attribute Coercion](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/archiveAttributeCoercion.html) - [Merge Attribute(s)](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/archiveAttributeCoercion.html#dcmmergeattribute) field
- [New Archive Attribute Coercion](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/archiveAttributeCoercion2.html) - [DICOM Attribute Coercion Parameters(s)](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/archiveAttributeCoercion2.html#dcmmergeattribute) field with [Attribute Coercion URI](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/archiveAttributeCoercion2.html#dcmuri) as `merge-attrs:`

| Attributes format | Meaning | Example |
| --- | --- | --- |
| `slice` | Slice attribute value from a certain index / position <br>(optionally upto an end index / position) | `PatientID={PatientID,slice,3}` <br>`PatientID={PatientID,slice,3[,7]}` |
| `hash` | Hash the value of specified attribute | `IssuerOfPatientID={00100010,hash}-{00100030}` |
| `upper` | Convert specified attribute's value to upper case | `AccessionNumber={AccessionNumber,upper}` |

References : 
- [[Legacy Archive Attribute Coercion - Application of multiple coercions using one coercion rule]]
- [[New Archive Attribute Coercion - Application of multiple coercions for one use case using multiple rules]]