## Overview 

Supplements attributes to
- incoming C-STORE requests on receive of studies to archive
- incoming (MWL) C-FIND requests to archive
- incoming (MWL) C-FIND responses to archive
- outgoing (MWL) C-FIND requests from archive
- incoming MPPS N-CREATE requests to archive

if DICOM attributes are present on device and missing in above incoming / outgoing requests / responses datasets to / from the archive.

Supplementing attributes from device can be applied using :

- [Legacy Archive Attribute Coercion](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/archiveAttributeCoercion.html) - [Supplement from Device](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/archiveAttributeCoercion.html#dcmsupplementfromdevicereference) field
- [New Archive Attribute Coercion](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/archiveAttributeCoercion2.html) - [Device Name Coercion Parameter](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/archiveAttributeCoercion2.html#dcmsupplementfromdevicereference) field with [Attribute Coercion URI](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/archiveAttributeCoercion2.html#dcmuri) as `sup-from-dev:`

[Device level attributes](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/device.html) applied on each entity level are as follows :

| Supplement entity -> <br>-----------------<br>Applicable Device level fields <br>(below) | Instance | MWL | MPPS | Query |
| --- | --- | --- | --- | --- |
| [Issuer of Patient ID](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/device.html#dicomissuerofpatientid) (0010,0021) <br>(0010,0024)| Y | Y | Y | Y |
| [Issuer of Accession Number](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/device.html#dicomissuerofaccessionnumber) (0008,0051) | Y <br>also inside RequestAttributesSequence | Y | Y <br>inside ScheduledStepAttributesSequence | Y <br>also inside RequestAttributesSequence |
| [Issuer of Admission ID](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/device.html#dicomissuerofadmissionid) (0038,0014) | Y | Y | Y | Y |
| [Issuer of Service Episode ID](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/device.html#dicomissuerofserviceepisodeid) | Y | Y | Y | Y |
| [Issuer of Container Identifier](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/device.html#dicomissuerofcontaineridentifier) (0040,0513) | N | N | N | Y |
| [Issuer of Specimen Identifier](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/device.html#dicomissuerofspecimenidentifier) (0040,0562) | N | N | N | Y |
| [Order Placer Identifier](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/device.html#dicomorderplaceridentifier) (0040,0026) | Y <br>inside RequestAttributesSequence | Y | Y <br>inside ScheduledStepAttributesSequence | Y <br>inside RequestAttributesSequence |
| [Order Filler Identifier](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/device.html#dicomorderfilleridentifier) (0040,0027) | Y <br>inside RequestAttributesSequence | Y | Y <br>inside ScheduledStepAttributesSequence | Y <br>inside RequestAttributesSequence |
| [Manufacturer](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/device.html#dicommanufacturer) (0008,0070) | Y | N | N | N |
| [Manufacturer Model Name](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/device.html#dicommanufacturermodelname) (0008,1090) | Y | N | N | N |
| [Software Version(s)](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/device.html#dicomsoftwareversion) (0018,1020) | Y | N | N | N |
| [Station Name](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/device.html#dicomstationname) (0008,1010) | Y | N | N | N |
| [Device Serial Number](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/device.html#dicomdeviceserialnumber) (0018,1000) | Y | N | N | N |
| [Institution Name(s)](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/device.html#dicominstitutionname) (0008,0080) | Y | N | N | N |
| [Institution Code(s)](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/device.html#dicominstitutioncode) (0008,0082) | Y | N | N | N |
| [Institution Department Name(s)](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/device.html#dicominstitutiondepartmentname) (0008,1040) | Y | N | N | N |
| [Institution Address(s)](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/device.html#dicominstitutionaddress) (0008,0081) | Y | N | N | N |

## Configuration

Note : 
- Attribute Coercion can be configured on Archive Device level or on Archive Application Entity Extension level. 
The values configured on Archive Application Entity Extension level will supplement values configured on Archive Device level.

### Using Archive UI

- Select the level on which the feature needs to be configured : 
    - To configure on Archive device level, go to `Menu->Configuration`, then on `Devices` page, `Edit` the 
    `dcm4chee-arc` device. Go to `Extensions` and `Edit extension` of `Archive device`. Go to `Child Objects` 
    and select `+` for adding `Attribute Coercion`. 
    - To configure on Archive Application Entity extension level, go to `Menu->Configuration`, then on `Devices` page and  
    `Edit` the `dcm4chee-arc` device. Go to `Child Objects` and select the Network AE for which the Attribute Coercion 
    needs to be configured. Go to `Extensions` and `Edit extension` of `Archive Network AE`. Go to `Child Objects` and 
    select `+` for adding `Attribute Coercion`.

- Supplement DICOM Objects : 
   - Add values in fields `Name`, `DIMSE`, `DICOM Transfer Role` as `Supplement Composite`, `C_STORE_RQ`, `SCU`
   respectively. 
   - One may add value to field `AE Title` as well. 
   - Add the name of device/modality, which would be storing objects to the archive, in the field `Supplement from Device` 
   and Save. Ensure that this device is already present in LDAP.

- Supplement MPPS : 
   - Add values in fields `Name`, `DIMSE`, `DICOM Transfer Role` as `Supplement MPPS`, `N_CREATE_RQ`, `SCU`
   respectively. 
   - One may add value to field `AE Title` as well. 
   - Also add the Modality Performed Procedure Step Sop Class `1.2.840.10008.3.1.2.3.3` in the `SOP Class UID` field. 
   - Add the name of device/modality, which would be sending MPPS requests to the archive, in the field 
   `Supplement from Device` and Save. Ensure that this device is already present in LDAP. 

### Using LDAP

One may create a LDIF file and import it to the LDAP Server by using the _ldapmodify_ command line utility.
- To configure on Archive device level,


        version: 1
        
        dn: cn=Supplement Composite,dicomDeviceName=dcm4chee-arc,cn=Devices,cn=DICOMConfiguration,dc=dcm4che,dc=org
        objectClass: dcmArchiveAttributeCoercion
        cn: Supplement Composite
        dcmDIMSE: C_STORE_RQ
        dicomTransferRole: SCU
        dcmSupplementFromDeviceReference: dicomDeviceName=storescu,cn=Devices,cn=DICOM Configuration,dc=dcm4che,dc=org
        
        version: 1
        
        dn: cn=Supplement MPPS,dicomDeviceName=dcm4chee-arc,cn=Devices,cn=DICOM Configuration,dc=dcm4che,dc=org
        objectClass: dcmArchiveAttributeCoercion
        cn: Supplement MPPS
        dcmDIMSE: N_CREATE_RQ
        dicomTransferRole: SCU
        dcmSOPClass: 1.2.840.10008.3.1.2.3.3
        dcmSupplementFromDeviceReference: dicomDeviceName=mppsscu,cn=Devices,cn=DICOM Configuration,dc=dcm4che,dc=org
    
- To configure on Archive application entity extension level,


        version: 1
        
        dn: cn=Supplement Composite,dicomAETitle=DCM4CHEE,dicomDeviceName=dcm4chee-arc,cn=Devices,cn=DICOMConfiguration,dc=dcm4che,dc=org
        objectClass: dcmArchiveAttributeCoercion
        cn: Supplement Composite
        dcmDIMSE: C_STORE_RQ
        dicomTransferRole: SCU
        dcmSupplementFromDeviceReference: dicomDeviceName=storescu,cn=Devices,cn=DICOM Configuration,dc=dcm4che,dc=org
        
        version: 1
        
        dn: cn=Supplement MPPS,dicomAETitle=DCM4CHEE,dicomDeviceName=dcm4chee-arc,cn=Devices,cn=DICOM Configuration,dc=dcm4che,dc=org
        objectClass: dcmArchiveAttributeCoercion
        cn: Supplement MPPS
        dcmDIMSE: N_CREATE_RQ
        dicomTransferRole: SCU
        dcmSOPClass: 1.2.840.10008.3.1.2.3.3
        dcmSupplementFromDeviceReference: dicomDeviceName=mppsscu,cn=Devices,cn=DICOM Configuration,dc=dcm4che,dc=org


## Tests

- Supplement DICOM Objects :  
   
   - Store objects to archive using dcm4che tool simulating empty `IssuerOfPatientID` and empty `IssuerOfAdmissionID` in DICOM object.
   ```` 
        storescu -c DCM4CHEE@localhost:11112 /path-to-study
   ````
   - Using Archive UI, verify in the Object's Attributes 
   
- Supplement MPPS :

   - Send MPPS to archive using dcm4che tool simulating empty `IssuerOfPatientID` and empty `IssuerOfAdmissionID` in MPPS sent for the DICOM object.
   ````
        mppsscu -s PatientID=P1 -s "IssuerOfPatientID=" -s AdmissionID=ADM1 -s "IssuerOfAdmissionID=" -c DCM4CHEE@localhost:11112 /path-to-study
   ````
   - Using archive UI, verify in the Patient's attributes.
   - Alternatively, one may start the [mppsscp tool](https://github.com/dcm4che/dcm4che/blob/master/dcm4che-tool/dcm4che-tool-mppsscp/README.md), configure a forward destination in archive device `dcmFwdMppsDestination`
   and verify in the attributes of the [forwarded MPPS](Forwarding-of-MPPS-N‒CREATE-and-N‒SET-messages).

References :
- [[Legacy Archive Attribute Coercion - Application of multiple coercions using one coercion rule]]
- [[New Archive Attribute Coercion - Application of multiple coercions for one use case using multiple rules]]