- [Device](#device)
- [Device Extension](#device-extension)
- [Archive Common Configurations](#archive-common-configurations)
- [Archive Device (extension to `Device Extension`)](#archive-device-extension-to-device-extension)
  - [Exporter](#exporter)
    - [Exporter Properties](#exporter-properties)
  - [ID Generator](#id-generator)
  - [Study Retention Policies](#study-retention-policies)
  - [Storages](#storages)
    - [Storage Properties](#storage-properties)
- [UI Configuration (child of `Device Extension`)](#archive-device-extension-to-device-extension)


## Device

Configurations you can do on [Device](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/device.html) level

- [[Remote Application Entity]]
- [[Vendor Data]]
- [[AE Title(s) of the Archive]] (`Child Objects` of `Device`)

## Device Extension

Configurations you can do on [Device Extension](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/dcmDevice.html) level

- [[Audit Logger]]
- [[Audit Record Repository]]
- [[Default Scheduled Station for HL7 Order Messages]]
- [[HL7 Receiver]]
- [[Web Application]]
  - [[Web Application Properties]]

### UI Configuration (child of `Device Extension`)
- [[UI Permission Configuration]]
- [[User Role Access to Viewer]]
- [[UI Appearance Customization]]
  - [[UI Page Title]] 

## Archive Device (extension to `Device Extension`)

Configurations you can do on an [Archive Device Extension](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/archiveDevice.html) level

- [[Attribute Coercion]] 
- [[Export Rule]]
- [[PDQ Service]]
- [[Query Retrieve View]]
- [[UPS on Store]]
- [[UPS On UPS Completed]]
- [[UPS Processing Rule]]

### Exporter
- [[DICOM Exporter]]
- [[STOW-RS Exporter]]
- [[XDS Exporter]]

  ##### [[Exporter Properties]]

### [[ID Generator]]

### Study Retention Policies

- [[HL7 Study Retention Policy]]
- [[Study Retention Policy]]

### Storages
- [[Generic Storage]]
- [[Nearline Storage]]
- [[S3 Storage]]
  - [[Amazon S3 Storage]]

  ##### [[Storage Properties]]

### Archive Common Configurations

- [[Attribute Update Policy]]
- [[Conditions]]
- [[HL7 Referred Merged Patient Policy]]
- [[DICOM Attribute Coercion Parameters]]