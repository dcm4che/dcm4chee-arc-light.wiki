Content
- [Overview](#overview)
- [Import using Apache Directory Studio](#import-using-apache-directory-studio)
- [Import using ldapmodify command line utility](#import-using-ldapmodify-command-line-utility)
- [Reload Wildfly](#reload-wildfly)

## Overview

For several howtos, users need to create / update archive configurations. This howto guide is mainly aimed at beginners 
of DCM4CHEE Archive 5.x and at those users who are less acquainted with usage of archive configurations.

A user can make changes to the archive configurations either 
- using archive's user interface 

OR 
- using LDAP - Apache Directory Studio / ldif scripts.

This page specifically intends to show how to import configurations into LDAP using the latter.

Most configurations in archive can be either on : 
- [Device](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/device.html) level
- [Network Application Entity](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/networkAE.html) level
- [HL7 Application](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/hl7Application.html) level
- [Web Application](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/webApplication.html) level
- [Archive Device Extension (Child Objects)](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/archiveDevice.html) level

Additionally, users may choose to update [Network Connection](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/networkConnection.html) level configurations as well.

For each of the above levels, where and how you can create and import ldif scripts varies.

Some sample configurations for each of the above levels shown below.

## Import using Apache Directory Studio

### Device level configurations

![](https://raw.githubusercontent.com/wiki/dcm4che/dcm4chee-arc-light/images/configuration-mgmt/import-device-config-ldap-apache-ds.png)

### Network Application Entity level configurations

![](https://raw.githubusercontent.com/wiki/dcm4che/dcm4chee-arc-light/images/configuration-mgmt/import-network-ae-config-ldap-apache-ds.png)

### HL7 Application level configurations

![](https://raw.githubusercontent.com/wiki/dcm4che/dcm4chee-arc-light/images/configuration-mgmt/import-hl7-app-config-ldap-apache-ds.png)

### Web Application level configurations

![](https://raw.githubusercontent.com/wiki/dcm4che/dcm4chee-arc-light/images/configuration-mgmt/import-web-app-config-ldap-apache-ds.png)

### Archive Device Extension - Child Objects level configurations

![](https://raw.githubusercontent.com/wiki/dcm4che/dcm4chee-arc-light/images/configuration-mgmt/import-arc-device-child-obj-config-ldap-apache-ds.png)

### Network Connection level configurations

![](https://raw.githubusercontent.com/wiki/dcm4che/dcm4chee-arc-light/images/configuration-mgmt/import-network-conn-config-ldap-apache-ds.png)

## Import using ldapmodify command line utility

Create ldif file with configurations (as shown in below sections) and import it into LDAP using [ldapmodify](https://linux.die.net/man/1/ldapmodify) command line utility

````
ldapmodify -xW -Dcn=admin,dc=dcm4che,dc=org -f config.ldif
````

### Device level configurations

eg. **Add a Child Object / Attribute on device _dcm4chee-arc_**

````
version: 1

dn: cn=coerce-c-store-rq - all2vna - supplementMissingAttrsFromDev,dicomDeviceName=dcm4chee-arc,cn=Devices,cn=DICOM Configuration,dc=dcm4che,dc=org
changetype: add
objectClass: dcmArchiveAttributeCoercion2
cn: coerce-c-store-rq - vall2vna - supplementMissingAttrsFromDev
dcmDIMSE: C_STORE_RQ
dcmURI: sup-from-dev:
dicomTransferRole: SCU
dcmProperty: SendingApplicationEntityTitle=SUP_MISS
dcmRulePriority: 1
dcmSupplementFromDeviceReference: dicomDeviceName=storescu,cn=Devices,cn=DICOM Configuration,dc=dcm4che,dc=org

dn: dicomDeviceName=dcm4chee-arc,cn=Devices,cn=DICOM Configuration,dc=dcm4che,dc=org
changetype: add
dicomInstitutionName: Hospital1 
````

### Network Application Entity level configurations

eg. **Create a coercion rule on _DCM4CHEE_ AE / Add an alias _Other AE Title_ to _DCM4CHEE_ AE**

````
version: 1

dn: cn=coerce-c-store-rq - all2vna - ensureAccessionNumber,dicomAETitle=DCM4CHEE,dicomDeviceName=dcm4chee-arc,cn=Devices,cn=DICOM Configuration,dc=dcm4che,dc=org
changetype: add
objectClass: dcmArchiveAttributeCoercion2
cn: coerce-c-store-rq - all2vna - ensureAccessionNumber
dcmDIMSE: C_STORE_RQ
dcmURI: merge-attrs:
dicomTransferRole: SCU
dcmProperty: SendingApplicationEntityTitle=ENSURE_ACC
dcmProperty: AccessionNumber!=.+
dcmRulePriority: 1
dcmMergeAttribute: AccessionNumber=ACC-{StudyInstanceUID,hash}

dn: dicomAETitle=DCM4CHEE,dicomDeviceName=dcm4chee-arc,cn=Devices,cn=DICOM Configuration,dc=dcm4che,dc=org
changetype: modify
add: dcmOtherAETitle
dcmOtherAETitle: DCM_COMMON
````

### HL7 Application level configurations

eg. **Update associated AE Title _HL7SND|DCM4CHEE_ HL7 application to reflect the Other AE Title added as alias in Network AE above**

````
version: 1

dn: hl7ApplicationName=HL7SND|DCM4CHEE,dicomDeviceName=dcm4chee-arc,cn=Devices,cn=DICOM Configuration,dc=dcm4che,dc=org
changetype: modify
replace: dicomAETitle
dicomAETitle: DCM_COMMON
````

### Web Application level configurations

eg. **Update associated AE Title and Web Service Path in _DCM4CHEE_ web application to reflect the Other AE Title added as alias in Network AE above**

````
version: 1

dn: dcmWebAppName=DCM4CHEE,dicomDeviceName=dcm4chee-arc,cn=Devices,cn=DICOM Configuration,dc=dcm4che,dc=org
changetype: modify
replace: dicomAETitle
dicomAETitle: DCM_COMMON
-
replace: dcmWebServicePath
dcmWebServicePath: /dcm4chee-arc/aets/DCM_COMMON/rs
````

### Archive Device Extension - Child Objects level configurations

eg. **Update a Child Object / Add Attribute on device _dcm4chee-arc_**

````
version: 1

dn: cn=Forward to STORESCP,dicomDeviceName=dcm4chee-arc,cn=Devices,cn=DICOM Configuration,dc=dcm4che,dc=org
changetype: modify
replace: dcmProperty
dcmProperty: Modality=CT|MR|US
-
add: dcmProperty
dcmProperty: SendingApplicationEntityTitle=FORWARD

dn: dicomDeviceName=dcm4chee-arc,cn=Devices,cn=DICOM Configuration,dc=dcm4che,dc=org
changetype: modify
add: dcmPurgeStoragePollingInterval
dcmPurgeStoragePollingInterval: P1D
````

### Network Connection level configurations

eg. **Update DICOM host / port**

````
version: 1

dn: cn=dicom,dicomDeviceName=dcm4chee-arc,cn=Devices,cn=DICOM Configuration,dc=dcm4che,dc=org
changetype: modify
replace: dicomHostname
dicomHostname: my-host

dn: cn=dicom,dicomDeviceName=dcm4chee-arc,cn=Devices,cn=DICOM Configuration,dc=dcm4che,dc=org
changetype: modify
replace: dicomPort
dicomPort: 21112
````

## Reload Wildfly

Once ldifs are imported from commandline using _ldapmodify_, reload Wildfly for configuration to take effect

````
> cd $WILDFLY_HOME/bin
> $WILDFLY_HOME/bin$ ./jboss-cli.sh -c
  [standalone@localhost:9990 /] :reload
````