Content
- [Overview](#overview)
- [Common Test Step](#common-test-step)
- [Coercion using New Archive Attribute Coercion](#coercion-using-new-archive-attribute-coercion)
- [Coercion using Legacy Archive Attribute Coercion](#coercion-configuration-using-legacy-archive-attribute-coercion)

## Overview

Depending on your application requirements, anonymize DICOM dataset attribute values based on
[Supported De-identification Profiles](https://github.com/dcm4che/dcm4chee-arc-light/wiki/Anonymize-or-Deidentify-Data#supported-de-identification-profiles)
when DICOM objects are stored from the archive to external systems.

**The anonymized values of attributes in DICOM dataset is only present in the database. It is not coerced in the DICOM
files stored on the storage system.**

Refer
- [[Archive Coercions Basic Overview]] for general understanding on archive attribute coercions.
- [[Anonymize or Deidentify Data]] for understanding this coercion type.

This howto will provide configuration, test and verification steps for :
- [New Archive Attribute Coercion](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/archiveAttributeCoercion2.html)
- [Legacy Archive Attribute Coercion](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/archiveAttributeCoercion.html)

although the former is recommended. See [Important Notes](https://github.com/dcm4che/dcm4chee-arc-light/wiki/Archive-Coercions-Basic-Overview#important-notes).

Test and verify anonymization of data on retrieving the objects from archive, using either :
- [storescp](https://github.com/dcm4che/dcm4che/blob/master/dcm4che-tool/dcm4che-tool-storescp/README.md) with [dcmdump](https://github.com/dcm4che/dcm4che/blob/master/dcm4che-tool/dcm4che-tool-dcmdump/README.md) tools.
- Starting a second DCM4CHEE 5 archive following [[Run minimum set of archive services on a single host]] and exporting 
  DICOM objects from first archive to the second.

Additionally, refer [Where to configure Archive Attribute Coercion rules](https://github.com/dcm4che/dcm4chee-arc-light/wiki/Archive-Coercions-Basic-Overview#where-to-configure-archive-attribute-coercion-rules)

## Common Test Step

Send test study to archive using [storescu](https://github.com/dcm4che/dcm4che/blob/master/dcm4che-tool/dcm4che-tool-storescu/README.md) tool.

````
storescu -c DCM4CHEE@localhost:11112 ~/work/testdata/DICOM/modality/CT/CT2
````

![](https://raw.githubusercontent.com/wiki/dcm4che/dcm4chee-arc-light/images/attribute-coercions/anonymize/on-retrieve/patient-institution-data-on-store.png)

## Coercion using New Archive Attribute Coercion

### Configuration

#### Using archive UI

![](https://raw.githubusercontent.com/wiki/dcm4che/dcm4chee-arc-light/images/attribute-coercions/anonymize/on-retrieve/anonymize-data-on-retrieve-new-coercion.png)

#### Using Apache LDAP Directory Studio / ldif scripts

Create an LDIF file for following coercion and [[Import Configuration changes in LDAP]]

````
version: 1

dn: cn=coerce-c-store-rq - vna2all - anonymizeOnRetrieve - new,dicomDeviceName=dcm4chee-arc,cn=Devices,cn=DICOM Configuration,dc=dcm4che,dc=org
changetype: add
objectClass: dcmArchiveAttributeCoercion2
cn: coerce-c-store-rq - vna2all - anonymizeOnRetrieve - new
dcmDIMSE: C_STORE_RQ
dcmURI: deidentify:RetainDeviceIdentityOption,RetainUIDsOption
dicomTransferRole: SCP
dcmProperty: ReceivingApplicationEntityTitle=STORESCP|DCM4CHEE2
dcmProperty: SendingApplicationEntityTitle=DCM4CHEE_NEW
dcmRulePriority: 1

dn: cn=dicomAETitle=DCM4CHEE,dicomDeviceName=dcm4chee-arc,cn=Devices,cn=DICOM Configuration,dc=dcm4che,dc=org
changetype: modify
add: dcmOtherAETitle
dcmOtherAETitle: DCM4CHEE_NEW
````

### Test & Verification using storescp and dcmdump tools

- Configure _STORESCP_ as [[Remote Application Entity]] 
- Start [storescp](https://github.com/dcm4che/dcm4che/blob/master/dcm4che-tool/dcm4che-tool-storescp/README.md) tool to start 
receiving DICOM files sent by archive.

  ````
  storescp -b STORESCP@localhost:11115
  ````
- Export stored study to _STORESCP_ destination.
- Use [dcmdump](https://github.com/dcm4che/dcm4che/blob/master/dcm4che-tool/dcm4che-tool-dcmdump/README.md) tool to view 
  attributes of DICOM file received by _STORESCP_.
- Verify in archive server log at `$WILDFLY_HOME/standalone/log/server.log`

  ````
  09:52:24,077 INFO  [org.dcm4chee.arc.export.rs.ExporterRS] (default task-2) Process POST /dcm4chee-arc/aets/DCM4CHEE_NEW/rs/studies/1.3.12.2.1107.5.8.1.12345678.199508041416590859569/export/dicom:STORESCP from null@127.0.0.1
  09:52:24,137 INFO  [org.dcm4che3.net.Connection] (default task-2) Initiate connection from /0.0.0.0:0 to localhost:11115
  09:52:24,138 INFO  [org.dcm4che3.net.Connection] (default task-2) Established connection Socket[addr=localhost/127.0.0.1,port=11115,localport=49735]
  09:52:24,140 INFO  [org.dcm4che3.net.Association] (default task-2) DCM4CHEE_NEW->STORESCP(2) << A-ASSOCIATE-RQ
  09:52:24,171 INFO  [org.dcm4che3.net.Association] (EE-ManagedExecutorService-default-Thread-12) DCM4CHEE_NEW->STORESCP(2) >> A-ASSOCIATE-AC
  09:52:24,174 INFO  [org.dcm4che3.net.Dimse] (default task-2) DCM4CHEE_NEW->STORESCP(2) << 1:C-STORE-RQ[pcid=1, prior=0
    cuid=1.2.840.10008.5.1.4.1.1.2 - CT Image Storage
    iuid=1.3.12.2.1107.5.8.1.12345678.199508041416590861483 - ?
    tsuid=1.2.840.10008.1.2 - Implicit VR Little Endian]
  09:52:24,177 INFO  [org.dcm4chee.arc.coerce.impl.DeIdentificationCoercionProcessor] (default task-2) Deidentified attributes by coercion ArchiveAttributeCoercion2[cn=coerce-c-store-rq - vna2all - anonymizeOnRetrieve - new, priority=1, DIMSE=C_STORE_RQ, role=SCP, cuids=[], conditions={ReceivingApplicationEntityTitle=STORESCP|DCM4CHEE2, SendingApplicationEntityTitle=DCM4CHEE_NEW}, uri=deidentify:RetainDeviceIdentityOption,RetainUIDsOption, description=null, onFailure=RETHROW, sufficient=false, attributeUpdatePolicy=MERGE, mergeAttributes=[], deviceCoercionParam=null, otherCoercionParams={}]
  09:52:24,184 INFO  [org.dcm4chee.arc.coerce.impl.XSLTCoercionProcessor] (default task-2) Coerced attributes from stylesheet by coercion ArchiveAttributeCoercion2[cn=testWADOMetadata, priority=0, DIMSE=C_STORE_RQ, role=SCP, cuids=[], conditions={}, uri=xslt:${jboss.server.temp.url}/dcm4chee-arc/predecessorDocSeq.xsl, description=null, onFailure=RETHROW, sufficient=false, attributeUpdatePolicy=MERGE, mergeAttributes=[], deviceCoercionParam=null, otherCoercionParams={xsl-no-keyword=true}]
  09:52:24,262 INFO  [org.dcm4che3.net.Dimse] (EE-ManagedExecutorService-default-Thread-12) DCM4CHEE_NEW->STORESCP(2) >> 1:C-STORE-RSP[pcid=1, status=0H
    cuid=1.2.840.10008.5.1.4.1.1.2 - CT Image Storage
    iuid=1.3.12.2.1107.5.8.1.12345678.199508041416590861483 - ?
    tsuid=1.2.840.10008.1.2 - Implicit VR Little Endian]
  09:52:24,262 INFO  [org.dcm4che3.net.Association] (default task-2) DCM4CHEE_NEW->STORESCP(2) << A-RELEASE-RQ
  09:52:24,264 INFO  [org.dcm4che3.net.Association] (EE-ManagedExecutorService-default-Thread-12) DCM4CHEE_NEW->STORESCP(2) >> A-RELEASE-RP
  09:52:24,264 INFO  [org.dcm4che3.net.Association] (EE-ManagedExecutorService-default-Thread-12) DCM4CHEE_NEW->STORESCP(2): close Socket[addr=localhost/127.0.0.1,port=11115,localport=49735]
  09:52:31,435 INFO  [org.dcm4chee.arc.delete.impl.PurgeStorageScheduler] (EE-ManagedScheduledExecutorService-default-Thread-3) start PurgeStorageScheduler.execute()
  ````

- Verify attributes of DICOM file received by storescp tool in dcmdump tool window 

  ![](https://raw.githubusercontent.com/wiki/dcm4che/dcm4chee-arc-light/images/attribute-coercions/anonymize/on-retrieve/patient-institution-data-removed-on-retrieve-new-storescp.png)

### Test & Verification using second DCM4CHEE 5 archive

- Start a second DCM4CHEE 5 archive using [[Run minimum set of archive services on a single host]]
- Configure _DCM4CHEE2_ as [[Remote Application Entity]]
- Export stored study to _DCM4CHEE2_ destination
- Verify in archive server log at `$WILDFLY_HOME/standalone/log/server.log`
 
  ````
  09:50:44,680 INFO  [org.dcm4chee.arc.export.rs.ExporterRS] (default task-1) Process POST /dcm4chee-arc/aets/DCM4CHEE_NEW/rs/studies/1.3.12.2.1107.5.8.1.12345678.199508041416590859569/export/dicom:DCM4CHEE2 from null@127.0.0.1
  09:50:44,710 INFO  [org.dcm4che3.net.Connection] (default task-1) Initiate connection from /0.0.0.0:0 to localhost:21112
  09:50:44,711 INFO  [org.dcm4che3.net.Connection] (default task-1) Established connection Socket[addr=localhost/127.0.0.1,port=21112,localport=50839]
  09:50:44,720 INFO  [org.dcm4che3.net.Association] (default task-1) DCM4CHEE_NEW->DCM4CHEE2(1) << A-ASSOCIATE-RQ
  09:50:44,769 INFO  [org.dcm4che3.net.Association] (EE-ManagedExecutorService-default-Thread-15) DCM4CHEE_NEW->DCM4CHEE2(1) >> A-ASSOCIATE-AC
  09:50:44,807 INFO  [org.dcm4che3.net.Dimse] (default task-1) DCM4CHEE_NEW->DCM4CHEE2(1) << 1:C-STORE-RQ[pcid=1, prior=0
    cuid=1.2.840.10008.5.1.4.1.1.2 - CT Image Storage
    iuid=1.3.12.2.1107.5.8.1.12345678.199508041416590861483 - ?
    tsuid=1.2.840.10008.1.2 - Implicit VR Little Endian]
  09:50:44,997 INFO  [org.dcm4chee.arc.coerce.impl.DeIdentificationCoercionProcessor] (default task-1) Deidentified attributes by coercion ArchiveAttributeCoercion2[cn=coerce-c-store-rq - vna2all - anonymizeOnRetrieve - new, priority=1, DIMSE=C_STORE_RQ, role=SCP, cuids=[], conditions={ReceivingApplicationEntityTitle=STORESCP|DCM4CHEE2, SendingApplicationEntityTitle=DCM4CHEE_NEW}, uri=deidentify:RetainDeviceIdentityOption,RetainUIDsOption, description=null, onFailure=RETHROW, sufficient=false, attributeUpdatePolicy=MERGE, mergeAttributes=[], deviceCoercionParam=null, otherCoercionParams={}]
  09:50:45,250 INFO  [org.dcm4chee.arc.coerce.impl.XSLTCoercionProcessor] (default task-1) Coerced attributes from stylesheet by coercion ArchiveAttributeCoercion2[cn=testWADOMetadata, priority=0, DIMSE=C_STORE_RQ, role=SCP, cuids=[], conditions={}, uri=xslt:${jboss.server.temp.url}/dcm4chee-arc/predecessorDocSeq.xsl, description=null, onFailure=RETHROW, sufficient=false, attributeUpdatePolicy=MERGE, mergeAttributes=[], deviceCoercionParam=null, otherCoercionParams={xsl-no-keyword=true}]
  09:50:45,772 INFO  [org.dcm4che3.net.Dimse] (EE-ManagedExecutorService-default-Thread-15) DCM4CHEE_NEW->DCM4CHEE2(1) >> 1:C-STORE-RSP[pcid=1, status=0H
    cuid=1.2.840.10008.5.1.4.1.1.2 - CT Image Storage
    iuid=1.3.12.2.1107.5.8.1.12345678.199508041416590861483 - ?
    tsuid=1.2.840.10008.1.2 - Implicit VR Little Endian]
  09:50:45,774 INFO  [org.dcm4che3.net.Association] (default task-1) DCM4CHEE_NEW->DCM4CHEE2(1) << A-RELEASE-RQ
  09:50:45,777 INFO  [org.dcm4che3.net.Association] (EE-ManagedExecutorService-default-Thread-15) DCM4CHEE_NEW->DCM4CHEE2(1) >> A-RELEASE-RP
  09:50:45,777 INFO  [org.dcm4che3.net.Association] (EE-ManagedExecutorService-default-Thread-15) DCM4CHEE_NEW->DCM4CHEE2(1): close Socket[addr=localhost/127.0.0.1,port=21112,localport=50839]
  ````

- Verify in the attributes on the second DCM4CHEE 5 archive

  ![](https://raw.githubusercontent.com/wiki/dcm4che/dcm4chee-arc-light/images/attribute-coercions/anonymize/on-retrieve/patient-institution-data-removed-on-retrieve-new-dcm4chee2.png)

## Coercion Configuration using Legacy Archive Attribute Coercion

### Configuration

#### Using archive UI

![](https://raw.githubusercontent.com/wiki/dcm4che/dcm4chee-arc-light/images/attribute-coercions/anonymize/on-retrieve/anonymize-data-on-retrieve-legacy-coercion.png)

#### Using Apache LDAP Directory Studio / ldif scripts

Create an LDIF file for following coercion and [[Import Configuration changes in LDAP]]

````
version: 1

dn: cn=coerce-c-store-rq - vna2all - anonymizeOnRetrieve - legacy,dicomDeviceName=dcm4chee-arc,cn=Devices,cn=DICOM Configuration,dc=dcm4che,dc=org
changetype: add
objectClass: dcmArchiveAttributeCoercion
cn: coerce-c-store-rq - vna2all - anonymizeOnRetrieve - legacy
dcmDIMSE: C_STORE_RQ
dcmDeIdentification: RetainDeviceIdentityOption
dcmDeIdentification: RetainUIDsOption
dicomTransferRole: SCP
dcmProperty: ReceivingApplicationEntityTitle=STORESCP|DCM4CHEE2
dcmProperty: SendingApplicationEntityTitle=DCM4CHEE_LGCY
dcmRulePriority: 1

dn: cn=dicomAETitle=DCM4CHEE,dicomDeviceName=dcm4chee-arc,cn=Devices,cn=DICOM Configuration,dc=dcm4che,dc=org
changetype: modify
add: dcmOtherAETitle
dcmOtherAETitle: DCM4CHEE_LGCY
````

#### Test & Verification using storescp and dcmdump tools

- Configure _STORESCP_ as [[Remote Application Entity]]
- Start [storescp](https://github.com/dcm4che/dcm4che/blob/master/dcm4che-tool/dcm4che-tool-storescp/README.md) tool to start
  receiving DICOM files sent by archive.

  ````
  storescp -b STORESCP@localhost:11115
  ````
- Export stored study to _STORESCP_ destination.
- Use [dcmdump](https://github.com/dcm4che/dcm4che/blob/master/dcm4che-tool/dcm4che-tool-dcmdump/README.md) tool to view
  attributes of DICOM file received by _STORESCP_.
- Verify in archive server log at `$WILDFLY_HOME/standalone/log/server.log`

  ````
  10:40:10,700 INFO  [org.dcm4chee.arc.export.rs.ExporterRS] (default task-9) Process POST /dcm4chee-arc/aets/DCM4CHEE_LGCY/rs/studies/1.3.12.2.1107.5.8.1.12345678.199508041416590859569/export/dicom:STORESCP from null@127.0.0.1
  10:40:10,736 INFO  [org.dcm4che3.net.Connection] (default task-9) Initiate connection from /0.0.0.0:0 to localhost:11115
  10:40:10,737 INFO  [org.dcm4che3.net.Connection] (default task-9) Established connection Socket[addr=localhost/127.0.0.1,port=11115,localport=42013]
  10:40:10,737 INFO  [org.dcm4che3.net.Association] (default task-9) DCM4CHEE_LGCY->STORESCP(6) << A-ASSOCIATE-RQ
  10:40:10,865 INFO  [org.dcm4che3.net.Association] (EE-ManagedExecutorService-default-Thread-10) DCM4CHEE_LGCY->STORESCP(6) >> A-ASSOCIATE-AC
  10:40:10,867 INFO  [org.dcm4chee.arc.retrieve.impl.RetrieveServiceImpl] (default task-9) Coerce Attributes from rule: ArchiveAttributeCoercion[cn=coerce-c-store-rq - vna2all - anonymizeOnRetrieve - legacy, priority=1, DIMSE=C_STORE_RQ, role=SCP, cuids=[], conditions={ReceivingApplicationEntityTitle=STORESCP|DCM4CHEE2, SendingApplicationEntityTitle=DCM4CHEE_LGCY}, retrieveAsReceived=false, deIdentification=[RetainDeviceIdentityOption, RetainUIDsOption], xslturi=null, noKeywords=false, leadingCFindSCP=null, mergeMWLMatchingKey=null, mergeMWLTemplateURI=null, mergeMWLSCP=null, mergeLocalMWLSCPs=[], mergeLocalMWLStatus=[], mwlImportFilterBySCU=false, attributeUpdatePolicy=MERGE, trimISO2022CharacterSet=false, useCallingAETitleAs=null, nullifyTags=[], mergeAttributes=[], nullifyIssuerOfPatientID=null, issuerOfPatientIDs=[], issuerOfPatientIDFormat=null, supplementFromDeviceName=null]
  10:40:10,868 INFO  [org.dcm4che3.net.Dimse] (default task-9) DCM4CHEE_LGCY->STORESCP(6) << 1:C-STORE-RQ[pcid=1, prior=0
    cuid=1.2.840.10008.5.1.4.1.1.2 - CT Image Storage
    iuid=1.3.12.2.1107.5.8.1.12345678.199508041416590861483 - ?
    tsuid=1.2.840.10008.1.2 - Implicit VR Little Endian]
  10:40:10,869 INFO  [org.dcm4chee.arc.conf.ArchiveAttributeCoercion] (default task-9) Merge attributes using coercion [cn=coerce-c-store-rq - vna2all - anonymizeOnRetrieve - legacy]
  10:40:11,013 INFO  [org.dcm4che3.net.Dimse] (EE-ManagedExecutorService-default-Thread-10) DCM4CHEE_LGCY->STORESCP(6) >> 1:C-STORE-RSP[pcid=1, status=0H
    cuid=1.2.840.10008.5.1.4.1.1.2 - CT Image Storage
    iuid=1.3.12.2.1107.5.8.1.12345678.199508041416590861483 - ?
    tsuid=1.2.840.10008.1.2 - Implicit VR Little Endian]
  10:40:11,014 INFO  [org.dcm4che3.net.Association] (default task-9) DCM4CHEE_LGCY->STORESCP(6) << A-RELEASE-RQ
  10:40:11,017 INFO  [org.dcm4che3.net.Association] (EE-ManagedExecutorService-default-Thread-10) DCM4CHEE_LGCY->STORESCP(6) >> A-RELEASE-RP
  10:40:11,017 INFO  [org.dcm4che3.net.Association] (EE-ManagedExecutorService-default-Thread-10) DCM4CHEE_LGCY->STORESCP(6): close Socket[addr=localhost/127.0.0.1,port=11115,localport=42013]
  ````

- Verify attributes of DICOM file received by storescp tool in dcmdump tool window

  ![](https://raw.githubusercontent.com/wiki/dcm4che/dcm4chee-arc-light/images/attribute-coercions/anonymize/on-retrieve/patient-institution-data-removed-on-retrieve-legacy-storescp.png)

#### Test & Verification using second DCM4CHEE 5 archive

- Start a second DCM4CHEE 5 archive using [[Run minimum set of archive services on a single host]]
- Configure _DCM4CHEE2_ as [[Remote Application Entity]]
- Export stored study to _DCM4CHEE2_ destination
- In archive server log at `$WILDFLY_HOME/standalone/log/server.log`

  ````
  10:35:55,848 INFO  [org.dcm4chee.arc.export.rs.ExporterRS] (default task-6) Process POST /dcm4chee-arc/aets/DCM4CHEE_LGCY/rs/studies/1.3.12.2.1107.5.8.1.12345678.199508041416590859569/export/dicom:DCM4CHEE2 from null@127.0.0.1
  10:35:55,979 INFO  [org.dcm4che3.net.Connection] (default task-6) Initiate connection from /0.0.0.0:0 to localhost:21112
  10:35:55,980 INFO  [org.dcm4che3.net.Connection] (default task-6) Established connection Socket[addr=localhost/127.0.0.1,port=21112,localport=35815]
  10:35:55,981 INFO  [org.dcm4che3.net.Association] (default task-6) DCM4CHEE_LGCY->DCM4CHEE2(5) << A-ASSOCIATE-RQ
  10:35:55,982 INFO  [org.dcm4che3.net.Association] (EE-ManagedExecutorService-default-Thread-10) DCM4CHEE_LGCY->DCM4CHEE2(5) >> A-ASSOCIATE-AC
  10:35:56,282 INFO  [org.dcm4chee.arc.retrieve.impl.RetrieveServiceImpl] (default task-6) Coerce Attributes from rule: ArchiveAttributeCoercion[cn=coerce-c-store-rq - vna2all - anonymizeOnRetrieve - legacy, priority=1, DIMSE=C_STORE_RQ, role=SCP, cuids=[], conditions={ReceivingApplicationEntityTitle=STORESCP|DCM4CHEE2, SendingApplicationEntityTitle=DCM4CHEE_LGCY}, retrieveAsReceived=false, deIdentification=[RetainDeviceIdentityOption, RetainUIDsOption], xslturi=null, noKeywords=false, leadingCFindSCP=null, mergeMWLMatchingKey=null, mergeMWLTemplateURI=null, mergeMWLSCP=null, mergeLocalMWLSCPs=[], mergeLocalMWLStatus=[], mwlImportFilterBySCU=false, attributeUpdatePolicy=MERGE, trimISO2022CharacterSet=false, useCallingAETitleAs=null, nullifyTags=[], mergeAttributes=[], nullifyIssuerOfPatientID=null, issuerOfPatientIDs=[], issuerOfPatientIDFormat=null, supplementFromDeviceName=null]
  10:35:56,283 INFO  [org.dcm4che3.net.Dimse] (default task-6) DCM4CHEE_LGCY->DCM4CHEE2(5) << 1:C-STORE-RQ[pcid=1, prior=0
    cuid=1.2.840.10008.5.1.4.1.1.2 - CT Image Storage
    iuid=1.3.12.2.1107.5.8.1.12345678.199508041416590861483 - ?
    tsuid=1.2.840.10008.1.2 - Implicit VR Little Endian]
  10:35:56,285 INFO  [org.dcm4chee.arc.conf.ArchiveAttributeCoercion] (default task-6) Merge attributes using coercion [cn=coerce-c-store-rq - vna2all - anonymizeOnRetrieve - legacy]
  10:35:56,467 INFO  [org.dcm4che3.net.Dimse] (EE-ManagedExecutorService-default-Thread-10) DCM4CHEE_LGCY->DCM4CHEE2(5) >> 1:C-STORE-RSP[pcid=1, status=0H
    cuid=1.2.840.10008.5.1.4.1.1.2 - CT Image Storage
    iuid=1.3.12.2.1107.5.8.1.12345678.199508041416590861483 - ?
    tsuid=1.2.840.10008.1.2 - Implicit VR Little Endian]
  10:35:56,468 INFO  [org.dcm4che3.net.Association] (default task-6) DCM4CHEE_LGCY->DCM4CHEE2(5) << A-RELEASE-RQ
  10:35:56,469 INFO  [org.dcm4che3.net.Association] (EE-ManagedExecutorService-default-Thread-10) DCM4CHEE_LGCY->DCM4CHEE2(5) >> A-RELEASE-RP
  10:35:56,469 INFO  [org.dcm4che3.net.Association] (EE-ManagedExecutorService-default-Thread-10) DCM4CHEE_LGCY->DCM4CHEE2(5): close Socket[addr=localhost/127.0.0.1,port=21112,localport=35815]
  ````

- Verify in the attributes on the second DCM4CHEE 5 archive

  ![](https://raw.githubusercontent.com/wiki/dcm4che/dcm4chee-arc-light/images/attribute-coercions/anonymize/on-retrieve/patient-institution-data-removed-on-retrieve-legacy-dcm4chee2.png)