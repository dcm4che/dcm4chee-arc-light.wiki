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

applicable for :

- [Legacy Archive Attribute Coercion](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/archiveAttributeCoercion.html) - [Trim ISO 2022 Character Set](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/archiveAttributeCoercion.html#dcmtrimiso2022characterset) field
- [New Archive Attribute Coercion](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/archiveAttributeCoercion2.html) - [Attribute Coercion URI](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/archiveAttributeCoercion2.html#dcmuri) as f.e. `trim-ISO2022:`

References :
- [[Legacy Archive Attribute Coercion - Application of multiple coercions using one coercion rule]]
- [[New Archive Attribute Coercion - Application of multiple coercions for one use case using multiple rules]]