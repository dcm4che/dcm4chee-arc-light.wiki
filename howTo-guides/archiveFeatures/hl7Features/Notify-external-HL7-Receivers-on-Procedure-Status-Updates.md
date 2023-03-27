## Overview

Send Procedure Status Update HL7 Order OMG^O19 message or Observation Reporting ORU^R01 messages to
one or more external [[HL7 Receiver]] on receive of studies or on receive of [Modality Performed Procedure Steps](https://dicom.nema.org/medical/dicom/current/output/html/part04.html#sect_F.7). 
These notifications can be sent out independent of study or MPPS association with MWL.

## Configuration common for MPPS or Study receive triggered notification

- Configure one or more [[HL7 Receiver]]
- Upload [[Vendor Data]] if not already uploaded.
- By default, the archive is pre-configured with a `*` [HL7 Application](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/hl7Application.html), 
  implying it can accept HL7 messages from any system, even those which are not capable of sending the correct 
  Application and Facility name of archive's HL7 application in MSH segment.
- When the archive acts as a sender of HL7 messages, it is recommended to clone this HL7 application, to correctly reflect
  specific Sending Application and Facility Name in the outgoing HL7 messages from the archive. Hence, go to
  `Menu -> Configuration -> Devices -> dcm4chee-arc -> Device Extension -> Child Objects -> HL7 Application -> * ->
  Clone this HL7 application`. Specify a suitable name eg. `HL7SND|DCM4CHEE` and `Save`.
- Next, to configure other settings to activate this feature, go back to `Device Extension -> Archive Device Extension`.
- Set appropriate values for [HL7 Procedure Status Update Task Polling Interval](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/archiveDevice.html#hl7psutaskpollinginterval).
- Optional attributes which may be set / configured as required by one's application :
  - [HL7 Procedure Status Update Attribute Conditions](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/archiveDevice.html#hl7psucondition)
  - [HL7 Procedure Status Update Tasks Fetch Size](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/archiveDevice.html#hl7psutaskfetchsize)
- Following attributes with pre-configured defaults are only available until version 5.29.0

        HL7 Procedure Status Update Accession Number       : {StudyInstanceUID,hash}
        HL7 Procedure Status Update Placer Order Number    : {StudyInstanceUID,hash}
        HL7 Procedure Status Update Filler Order Number    : {StudyInstanceUID,hash}
        HL7 Procedure Status Update Requested Procedure ID : {StudyInstanceUID,hash}
  Version 5.29.1 onwards, these fields are replaced by [HL7 Procedure Status Update Parameters](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/archiveDevice.html#hl7psuparam)

        HL7 Procedure Status Update Parameters : AccessionNumber={StudyInstanceUID,hash}
                                                 PlacerOrderNumber={StudyInstanceUID,hash}
                                                 FillerOrderNumber={StudyInstanceUID,hash}
                                                 RequestedProcedureID={StudyInstanceUID,hash}
- Select [HL7 Procedure Status Message Type](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/archiveDevice.html#hl7psumessagetype) 
  as `OMG_O19` or `ORU_R01`.
- To send patient and visit information in `OMG_O19` notification messages, set [HL7 Procedure Status Update PID PV1](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/archiveDevice.html#hl7psupidpv1)
  to `True`. For `ORU_R01` patient and visit information are **always** sent, independent of `HL7 Procedure Status Update PID PV1`
  configuration.
- Select above configured [[HL7 Receiver]] as [HL7 Procedure Status Update Receiving Application](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/archiveDevice.html#hl7psureceivingapplication)  
  and the cloned HL7 application on the device extension level as [HL7 Procedure Status Update Sending Application](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/archiveDevice.html#hl7psusendingapplication) 
  and `Save`.

**Note : HL7 Procedure Status Update Notifications can be sent out only either on receive of MPPS or on receive of study. 
To enable sending out notifications on receive of MPPS and receive of studies, users will have to create two separate
[[AE Title(s) of the Archive]], configure corresponding Storage / MPPS specific [Transfer Capabilities](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/transferCapability.html) 
on each archive AE and configure above / following configuration specific to receive of study / MPPS on [archive network AE](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/archiveNetworkAE.html) 
extension level.**

### Configuration specific for MPPS trigger

- On archive device extension level, configure [HL7 Procedure Status Update Timeout](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/archiveDevice.html#hl7psutimeout) 
- Configure [HL7 Procedure Status Update on Timeout](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/archiveDevice.html#hl7psuontimeout) 
  to `True`, to send out notifications, if instances of study referenced in MPPS is not sent from modality to the archive 
  or if the timeout for waiting on receive of instances referenced in study is exceeded.

### Configuration specific for Study Receive trigger

- On archive device extension level, configure [HL7 Procedure Status Update Delay](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/archiveDevice.html#hl7psudelay)

### Configuration specific for MWL

On archive device extension level, configure as required 
- [HL7 Procedure Status Update MWL](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/archiveDevice.html#hl7psumwl)
- [HL7 Procedure Status Update MWL Matching Key](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/archiveDevice.html#hl7psumwlmatchingkey)
- [HL7 Procedure Status Update for Requested Procedure](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/archiveDevice.html#hl7psuforrequestedprocedure)
  Note if this field is set to `True`, the notification for received studies is only sent if studies are associated with MWLs.

## Test and Verification

### Required dcm4che Tools

- [storescu](https://github.com/dcm4che/dcm4che/blob/master/dcm4che-tool/dcm4che-tool-storescu/README.md)
  simulating the external object source (e.g. modality) STORESCU, from which objects are being received.
- [hl7snd](https://github.com/dcm4che/dcm4che/blob/master/dcm4che-tool/dcm4che-tool-hl7snd/README.md)
  simulating the HL7 Sender (e.g. DSS/Order Filler), which sends the HL7 messages to archive.
- [hl7rcv](https://github.com/dcm4che/dcm4che/blob/master/dcm4che-tool/dcm4che-tool-hl7rcv/README.md)
  simulating the HL7 receiver (e.g. DSS/Order Filler), which receives the HL7 messages.
- [mppsscu](https://github.com/dcm4che/dcm4che/blob/master/dcm4che-tool/dcm4che-tool-mppsscu/README.md)
  simulating the SCU for Modality Performed Procedure Step (MPPS) SOP Class and for the Verification SOP Class. Only required 
  for testing notifications sent on MPPS trigger.

### Verification

#### MPPS trigger

- Start the HL7 receiver using hl7rcv tool.

            hl7rcv -b 2576
- Optionally, send HL7 Order Messages associated with study to be stored or associated with MPPS.

    ````
    hl7snd -c localhost:2575 /path-to-hl7-order-messages
    ````
- Send the MPPS to the archive using mppsscu tool. Ensure `PlacerOrderNumberImagingServiceRequest` and
  `FillerOrderNumberImagingServiceRequest` are present in the `ScheduledStepAttributesSequence` in the MPPS sent to the archive.

            mppsscu -s ScheduledStepAttributesSequence.PlacerOrderNumberImagingServiceRequest=P1 -s ScheduledStepAttributesSequence.FillerOrderNumberImagingServiceRequest=F1 -c  DCM4CHEE@localhost:11112  /path-to-study
- Optionally, send studies to archive using [storescu tool](https://github.com/dcm4che/dcm4che/blob/master/dcm4che-tool/dcm4che-tool-storescu/README.md)
  which simulates modalities sending studies to archive.

    ````
    storescu -c DCM4CHEE@localhost:11112 /path-to-study
    ````
- Once the configured `HL7 Procedure Status Update Task Polling Interval` and `HL7 Procedure Status Update Timeout` values
  are reached, verify in the `hl7rcv` tool window, that the `OMG^O19` or `ORU^R01` messages are received for the studies
  stored to the archive. Alternatively, these messages are also stored on the filesystem path where you started the tool.

- Optionally, verify in `Monitoring` page `Queues` tab by selecting `HL7 Forward Tasks` and verify the `HL7Send`
  tasks as `COMPLETED`.

#### Study Receive trigger

- Start [hl7rcv tool](https://github.com/dcm4che/dcm4che/blob/master/dcm4che-tool/dcm4che-tool-hl7rcv/README.md) which
  simulates an external system capable of receiving HL7 messages.

    ````
    hl7rcv -b 2576
    ````
- Optionally, send HL7 Order Messages associated with study to be stored.

    ````
    hl7snd -c localhost:2575 /path-to-hl7-order-messages
    ````

- Send studies to archive using [storescu tool](https://github.com/dcm4che/dcm4che/blob/master/dcm4che-tool/dcm4che-tool-storescu/README.md)
  which simulates modalities sending studies to archive.

    ````
    storescu -c DCM4CHEE@localhost:11112 /path-to-studies
    ````

- Once the configured `HL7 Procedure Status Update Task Polling Interval` and `HL7 Procedure Status Update Delay` values
  are reached, verify in the `hl7rcv` tool window, that the `OMG^O19` or `ORU^R01` messages are received for the studies
  stored to the archive. Alternatively, these messages are also stored on the filesystem path where you started the tool.

- Optionally, verify in `Monitoring` page `Queues` tab by selecting `HL7 Forward Tasks` and verify the `HL7Send`
  tasks as `COMPLETED`.

#### MWL Status Update

If HL7 order messages were sent to the archive either on MPPS sent to the archive or studies stored to the archive and 
- archive contains [Configuration specific for MWL](#configuration-specific-for-mwl)
OR
- [HL7 Procedure Status Update Receiving Application](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/archiveDevice.html#hl7psureceivingapplication) 
  and [HL7 Procedure Status Update Receiving Application](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/archiveDevice.html#hl7psureceivingapplication) 
  are configured to send out notifications

then `Scheduled Procedure Step Status` of associated Modality Worklist entries are updated to `COMPLETED` / `DISCONTINUED` 
and can be verified by checking the attributes of MWLs in `Navigation` page -> `MWL` tab.
