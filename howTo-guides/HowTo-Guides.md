Content
- [Audit Records](#audit-records)
- [Archive Features](#archive-features)
  - [Attribute Coercions](#attribute-coercions)
  - [General Features](#general-features)
  - [Lifecycle Management](#lifecycle-management)
  - [Export Triggered Features](#export-triggered-features)
  - [HL7 Related Features](#hl7-related-features)
    - [General HL7 Specific Features](#general-hl7-specific-features)
    - [HL7 Patient Administration Management](#hl7-patient-administration-management)
    - [HL7 Order Management](#hl7-order-management)
    - [HL7 Observation Reporting](#hl7-observation-reporting)
  - [RESTful Services Specific Features](#restful-services-specific-features)
  - [Scheduler Triggered Features](#scheduler-triggered-features)
  - [Unified Procedure Step (UPS) Processing Specific Features](#unified-procedure-step-ups-processing-specific-features)
- [Configuration](#configuration)
  - [Device](#device)
  - [Device Extension](#device-extension)
  - [Archive Common Configurations](#archive-common-configurations)
  - [Archive Device (extension to `Device Extension`)](#archive-device-extension-to-device-extension)
    - [Exporter](#exporter)
      - [Exporter Properties](#exporter-properties)
    - [Study Retention Policies](#study-retention-policies)
    - [Storages](#storages)
      - [Storage Properties](#storage-properties)
  - [UI Configuration (child of `Device Extension`)](#archive-device-extension-to-device-extension) 
- [Secured Archive](#secured-archive) 
- [Tests](#tests)
- [Troubleshooting](#troubleshooting)
- [Miscellaneous](#miscellaneous)
- [Integration with 3rd Party Products](#integration-with-3rd-party-products)

## Audit Records
- [[Emission of Audit Messages]]
  - [[Supported Audit Messages and Events]]
  - [Supported Audit Trail Profiles](https://dcm4chee-arc-cs.readthedocs.io/en/latest/security/profiles.html#audit-trail-profiles)
  - [[View Audit Messages in Kibana]]
    - [[Secure Kibana using OAuth2 Proxy]]
- [[Unknown Patient IDs and Study Instance UIDs in Audit messages]]
- [[Suppress Audit Messages]]

## Archive Features
### Attribute Coercions
- [[Archive Coercions Basic Overview]]
  - [[Legacy Archive Attribute Coercion - Application of multiple coercions using one coercion rule]]
  - [[New Archive Attribute Coercion - Application of multiple coercions for one use case using multiple rules]]
- [[Attributes Formatting Options on Coercions]]
- [[De-identification Profiles supported for Coercions]]
- [[Trim ISO 2022 Character Sets using Coercions]]
- Use Cases
  - [[Anonymize objects on Retrieve]]
  - [[Coerce attributes as per Leading Archive]]
  - [[Coerce Issuer of Patient ID]]
  - [[Coerce received DICOM objects attributes by XSLT]]
  - [[Supplement Dataset Attributes from Device]]

### General Features
- [[Access control based on Archive AEs]]
- [[Comparing Archives]]
- [[Compression of received images]]
- [[Export previous entity of replaced instances]]
- [[External DICOM Archive for long term storage]]
- [[Forwarding of MPPS N‒CREATE and N‒SET messages]]
- [[Instance Availability Notification]]
- [[Invoke Image Display]]
- [[Metrics]]
- [[Multiple Archives with Direct Attached Storage sharing one DB]]
- [[Patient Information in System and Audit log]]
- [[Proxy retrieve requests to another Archive]]
- [[Proxy query requests to another Archive]]
- [[Reject Instances of Study]]
- [[Restrict C-MOVE destinations]]
- [[Restrict AE Titles opening associations with Archive]]
- [[Restrict retrieve silently]]
- [[Storage Commitment]]
- [[Validate hostname or IP address of association requester]]
- [[Validate objects on storage]]

### Lifecycle Management
- [[Expire Studies]]
- [[Freeze Expiration Date Individual Studies]]
- [[Move Expired Studies before Rejection]]
- [[Protect Individual Studies from getting Expired]]
- [[Reject Expired Studies]]

### Export Triggered Features
- [[Export Triggered IAN]]
- [[Export Triggered Storage Commitment]]
- [[Export Triggered Deletion of Objects from Storage]]
- [[Export Triggered Rejection of objects with Data Retention Expired]]

### HL7 Related Features

#### General HL7 Specific Features
- [[Export Studies on receive of HL7 messages]]
- [[Forward received HL7 messages]]
- [[HL7 Receivers feeding MWL SCPs]]
- [[HL7 Triggered Expire Studies]]
- [[Log received HL7 messages]]
- [[Notify external HL7 receivers on Procedure Status Updates]]
- [[Prefetch Studies on receive of HL7 messages]]
- [[Suppress Patient Creation by HL7 Messages]]
- [[Synchronize external HL7 receivers on Patient Information Updates]]

#### HL7 Patient Administration Management
- [[Accessing external archive PAM Services]]
- [[Ignore HL7 messages referring already merged Patient]]

#### HL7 Order Management
- [[Conditional extraction of Scheduled Protocol Code]]
- [[Extract Scheduled Procedure Step Status]]
- [[Extract Scheduled station details]]
- [[Update MWL status to COMPLETED for received studies]]

#### HL7 Observation Reporting
- [[Import Report as DICOM]]

### RESTful Services Specific Features 

Note : Any external clients which want to access secured [[RESTful Services]] of archive, shall always pass an access token
retrieved from Keycloak in HTTP _Authorization_ header as _Bearer {Token}_. See [[Getting OIDC Access Token using curl]]

- [[Accessing External Archive]]
- [[Activate GZip Compression for QIDO and WADO Metadata responses in Wildfly]]
- [[Forward RESTful services to other archive]]
- [[Imaging Object Change Management]]
- [[Import Instances on Storage]]
- [[Link Instances to MWL]]
- [[Prefetch QIDO responses]]
- [[Pre fetch of WADO objects]]
- [[Redirect WADO URI Requests]]
- [[Rescheduling Tasks within Cluster]]
- [[Store objects by STOW-RS]]
- [[STOW RS Upload Performance Measurements]]
- [[UI Triggered DICOM Export]]

One can also refer to the [complete list of RESTful services supported by the archive](http://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json)

### Scheduler Triggered Features
- [[Compression of images]]
- [[Deletion of least recently accessed studies]]
- [[Deletion of Rejected Instances]]
- [[Export prior Studies on receive of DICOM composite objects]]
- [[Export Studies on receive of HL7 messages]]
- [[Forwarding of received instances]]
- [[Patient Verification against external Patient Demographics Provider]]
- [[Prefetch Studies on receive of HL7 messages]]
- [[Purge instance records from DB]]
- [[Purge Queue Messages]]
- [[Reject Expired Studies]]
- [[Storage Verification]]
- [[Study Size Query Attributes Calculation]]

### Unified Procedure Step (UPS) Processing Specific Features
- [[Create UPS for Failed UPS Processing]]
- [[Replace Queuing of Export Tasks using UWL]]
- [[Replace Queuing of Retrieve Tasks using UWL]]
- [[Reschedule UPS record]]
- [[Double Reading UPS]]
- [[UPS Template Workitem]]

## Configuration
### Device
- [[Remote Application Entity]]
- [[Vendor Data]]
- [[AE Title(s) of the Archive]] (`Child Objects` of `Device`)

### Device Extension
- [[Audit Logger]]
- [[Audit Record Repository]]
- [[Default Scheduled Station for HL7 Order Messages]]
- [[HL7 Receiver]]
- [[Web Application]]
  - [[Web Application Properties]]

### Archive Common Configurations 
- [[Attribute Update Policy]]
- [[Conditions]]

### Archive Device (extension to `Device Extension`)
- [[Attribute Coercion]]
- [[Export Rule]]
- [[PDQ Service]]
- [[Query Retrieve View]]
- [[UPS on Store]]
- [[UPS On UPS Completed]]
- [[UPS Processing Rule]]

#### Exporter
- [[DICOM Exporter]]
- [[STOW-RS Exporter]]
- [[XDS Exporter]]

  ##### [[Exporter Properties]]

#### Study Retention Policies

- [[HL7 Study Retention Policy]]
- [[Study Retention Policy]]

#### Storages
- [[Generic Storage]]
- [[Nearline Storage]]
- [[S3 Storage]]
  - [[Amazon S3 Storage]]

  ##### [[Storage Properties]]

### UI Configuration (child of `Device Extension`)
- [[UI Permission Configuration]]
- [[User Role Access to Viewer]]
- [[UI Appearance Customization]]

## Secured Archive
- [[Enabling SSL HTTPS for the Keycloak Server]]
- [[Forward Authorization Requests]]
- [[Getting OIDC Access Token using curl]]
- [[Keycloak Realm Management]]
- [[Secure Archive Users and Roles]]
- [[Secure Archive UI and RESTful Services using Keycloak]]
- [[Upgrade Secured]]
- [[Reverse Proxy in front of Keycloak and the Archive]]

## Tests
- [[Archive UI Testplan]]
- [[Cache Storage over Several Filesystems]]
- [[Nearline Storage Testplan]]
- [[Rejection IAN]]
- [[Retrieve Cache for Nearline Storage]]
- [[Run MESA Image Manager Tests]]
- [[Run MESA Report Repository Tests]]
- [[Storage Verification]]
- [[Test IHE SWF using dcm4che-tools]]
- [[Tests with Genozip files using Dcm4che toolkit]]
- [[TLS Handshake Tests]]

## Troubleshooting
- [[Monitor Archive on remote host or docker container by VisualVM]]

## Miscellaneous
- [[Customize Keycloak Login Page]]
- [[Cluster Keycloak with MariaDB and LDAP using Docker Standalone]]
- [[Compare Studies in Archive with CSV Entries]]
- [[Connecting to the Google Cloud Healthcare API]]
- [[Different languages for Archive UI]]
- [[Master-to-Master Replication between two MariaDB Servers]]
- [[Predict the size of database growth]]
- [[Running ApacheDS on Docker]]
- [[Use Custom Keystore with Archive]]

## Integration with 3rd Party Products
- [[KHEOPS Data Sharing Platform Integration]]
- [[Weasis Viewer Integration]]
