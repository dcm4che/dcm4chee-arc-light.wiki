Complete technical specification and aspects of all REST services / APIs supported by the archive can be found in its 
[Swagger UI](http://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json)

# Service Classes

Majority of REST services of archive are categorized under several [Web Service Classes](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/webApplication.html#dcmwebserviceclass).
These service classes are used in configuration of several [Web Applications](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/webApplication.html) 
used by the archive's user interface 

- [QIDO_RS](#qido_rs)
- [WADO_RS](#wado_rs)
- [WADO_URI](#wado_uri)
- [STOW_RS](#stow_rs)
- [UPS_RS](#ups_rs)
  - [Unified Procedure Step / Unified Worklist DICOM Web Services](#unified-procedure-step-unified-worklist-dicom-web-services) 
- [UPS_MATCHING](#ups_matching)
  - [Unified Procedure Step / Unified Worklist DCM4CHEE Archive specific REST services](#unified-procedure-step-unified-worklist-dcm4chee-archive-specific-rest-services) 
- [MWL_RS](#mwl_rs)
- [MPPS_RS](#mpps_rs)
- [QIDO_COUNT](#qido_count)
- [MOVE](#move)
- [MOVE_MATCHING](#move_matching)
- [REJECT](#reject)
- [PAM](#pam)
- [DCM4CHEE_ARC_AET](#dcm4chee_arc_aet)
  - [Patient Management Services](#patient-management-services) 
  - [Study Management Services](#study-management-services) 
  - [Modality Worklist specific services for Local / External archive](#modality-worklist-specific-services-for-local-external-archive) 
  - [Create Unified Procedure Steps for matching entities in external archive](#create-unified-procedure-steps-for-matching-studies-in-external-archive) 
  - [Export entities from Local Archive](#export-entities-from-local-archive) 
  - [Storage Verification of entities in Local Archive](#storage-verification-of-entities-in-local-archive) 
  - [Reject entities from Local / External Archive](#reject-entities-from-local-external-archive) 
  - [Other Imaging Object Change Management (IOCM) Services](#other-imaging-object-change-management-iocm-services) 
  - [Schedule Instance Availability Notification (IAN) of entities to external IANSCP](#schedule-instance-availability-notification-ian-of-entities-to-external-ianscp) 
  - [Schedule Storage Commitment of entities to external Storage Commitment SCP](#schedule-storage-commitment-of-entities-to-external-storage-commitment-scp) 
- [DCM4CHEE_ARC_AET_DIFF](#dcm4chee_arc_aet_diff)

Refer each of the specified services in Swagger, to get an in-depth overview of various query parameters, request payloads 
and responses sent back from archive server.

## QIDO_RS

_QIDO_RS_ [Web Service Class](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/webApplication.html#dcmwebserviceclass) is used by archive UI for
[DICOM Web Services - Search Transaction](https://dicom.nema.org/medical/dicom/current/output/html/part18.html#sect_10.6) in local archive. 
Alternatively, it is also used to invoke search queries in external archive using C-FIND.

[Web Service Path](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/webApplication.html#dcmwebservicepath) : `/dcm4chee-arc/aets/{aet}/rs`

| Method | Append URL | Service Name |
| --- |  --- | --- |
| GET | /patients | [Search for Patients](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/QIDO-RS/SearchForPatients) |
| GET | /studies | [Search for Studies](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/QIDO-RS/SearchForStudies) |
| GET | /series | [Search for Series](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/QIDO-RS/SearchForSeries) |
| GET | /studies/{studyUID}/series | [Search for Series of Study](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/QIDO-RS/SearchForStudySeries) |
| GET | /instances | [Search for Instances](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/QIDO-RS/SearchForInstances) |
| GET | /studies/{studyUID}/instances | [Search for Instances of Study](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/QIDO-RS/SearchForStudyInstances) |
| GET | /studies/{studyUID}/series/{seriesUID}/instances | [Search for Instances of Series](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/QIDO-RS/SearchForStudySeriesInstances) |

[Web Service Path](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/webApplication.html#dcmwebservicepath) : `/dcm4chee-arc/aets/{aet}/dimse/{findscp}`

| Method | Append URL | Service Name |
| --- |  --- | --- |
| GET | /patients | [Search for Patients from external C-FIND SCP](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/FIND-RS/SearchForPatientsExternal) |
| GET | /studies | [Search for Studies  from external C-FIND SCP](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/FIND-RS/SearchForStudiesExternal) |
| GET | /series | [Search for Series  from external C-FIND SCP](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/FIND-RS/SearchForSeriesExternal) |
| GET | /studies/{studyUID}/series | [Search for Series of Study  from external C-FIND SCP](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/FIND-RS/SearchForStudySeriesExternal) |
| GET | /instances | [Search for Instances  from external C-FIND SCP](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/FIND-RS/SearchForInstancesExternal) |
| GET | /studies/{studyUID}/instances | [Search for Instances of Study  from external C-FIND SCP](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/FIND-RS/SearchForStudyInstancesExternal) |
| GET | /studies/{studyUID}/series/{seriesUID}/instances | [Search for Instances of Series of Study  from external C-FIND SCP](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/FIND-RS/SearchForStudySeriesInstancesExternal) |

## WADO_RS

_WADO_RS_ [Web Service Class](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/webApplication.html#dcmwebserviceclass) is used by archive UI for
[DICOM Web Services - Retrieve Transaction](https://dicom.nema.org/medical/dicom/current/output/html/part18.html#sect_10.4) in local archive.

[Web Service Path](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/webApplication.html#dcmwebservicepath) : `/dcm4chee-arc/aets/{aet}/rs`

| Method | Append URL | Service Name |
| --- | --- | --- | 
| GET | /studies/{studyUID} | [Retrieve Study](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/WADO-RS/RetrieveStudy) |
| GET | /studies/{studyUID}/bulkdata | [Retrieve Study Bulkdata](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/WADO-RS/RetrieveStudyBulkdata) |
| GET | /studies/{studyUID}/pixeldata | [Retrieve Study Pixel Data](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/WADO-RS/RetrieveStudyPixelData) |
| GET | /studies/{studyUID}/metadata | [Retrieve Study Metadata](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/WADO-RS/RetrieveStudyMetadata) |
| GET | /studies/{studyUID}/rendered | [Retrieve Rendered Study](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/WADO-RS/RetrieveRenderedStudy) |
| GET | /studies/{studyUID}/thumbnail | [Retrieve Study Thumbnail](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/WADO-RS/RetrieveStudyThumbnail) |
| GET | /studies/{studyUID}/series/{seriesUID} | [Retrieve Series](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/WADO-RS/RetrieveSeries) |
| GET | /studies/{studyUID}/series/{seriesUID}/bulkdata | [Retrieve Series Bulkdata](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/WADO-RS/RetrieveSeriesBulkdata) |
| GET | /studies/{studyUID}/series/{seriesUID}/pixeldata | [Retrieve Series Pixel Data](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/WADO-RS/RetrieveSeriesPixelData) |
| GET | /studies/{studyUID}/series/{seriesUID}/metadata | [Retrieve Series Metadata](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/WADO-RS/RetrieveSeriesMetadata) |
| GET | /studies/{studyUID}/series/{seriesUID}/rendered | [Retrieve Rendered Series](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/WADO-RS/RetrieveRenderedSeries) |
| GET | /studies/{studyUID}/series/{seriesUID}/thumbnail | [Retrieve Series Thumbnail](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/WADO-RS/RetrieveSeriesThumbnail) |
| GET | /studies/{studyUID}/series/{seriesUID}/instances/{instance} | [Retrieve Instance](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/WADO-RS/RetrieveInstance) |
| GET | /studies/{studyUID}/series/{seriesUID}/instances/{instance}/bulkdata | [Retrieve Instance Bulkdata](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/WADO-RS/RetrieveInstanceBulkdata) |
| GET | /studies/{studyUID}/series/{seriesUID}/instances/{instance}/pixeldata | [Retrieve Instance Pixel Data](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/WADO-RS/RetrieveInstancePixelData) |
| GET | /studies/{studyUID}/series/{seriesUID}/instances/{instance}/bulkdata/{bulkdata} | [Retrieve Bulkdata](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/WADO-RS/RetrieveIBulkdata) |
| GET | /studies/{studyUID}/series/{seriesUID}/instances/{instance}/frames/{frames} | [Retrieve Frames](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/WADO-RS/RetrieveFrames) |
| GET | /studies/{studyUID}/series/{seriesUID}/instances/{instance}/frames/{frames}/thumbnail | [Retrieve Frames Thumbnail](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/WADO-RS/RetrieveFramesThumbnail) |
| GET | /studies/{studyUID}/series/{seriesUID}/instances/{instance}/frames/{frames}/rendered | [Retrieve Rendered Frames](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/WADO-RS/RetrieveRenderedFrames) |
| GET | /studies/{studyUID}/series/{seriesUID}/instances/{instance}/thumbnail | [Retrieve Instance Thumbnail](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/WADO-RS/RetrieveInstanceThumbnail) |
| GET | /studies/{studyUID}/series/{seriesUID}/instances/{instance}/rendered | [Retrieve Rendered Instance](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/WADO-RS/RetrieveRenderedInstance) |
| GET | /studies/{studyUID}/series/{seriesUID}/instances/{instance}/metadata | [Retrieve Instance Metadata](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/WADO-RS/RetrieveInstanceMetadata) |

Refer various WADO-RS [Response media types by service](https://dcm4che.github.io/dcm4chee-arc-light/html/wado-rs-retrieve-mediatypes.html), wherein

| Code | Meaning |
| --- | --- |
| D | Default |
| R | Required |
| O | Optional |
| C | Conditional (e.g. dependent on Transfer Syntax of stored object or if Multiframe) |

## WADO_URI

_WADO_URI_ [Web Service Class](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/webApplication.html#dcmwebserviceclass) is used by archive UI for
[DICOM Web Services - URI Service](https://dicom.nema.org/medical/dicom/current/output/html/part18.html#chapter_9) in local archive.

[Web Service Path](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/webApplication.html#dcmwebservicepath) : `/dcm4chee-arc/aets/{aet}/wado`

| Method | Append URL | Service Name |
| --- | --- | --- | 
| GET |  | [Retrieve Instance by WADO-URI](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/WADO-URI/RetrieveInstanceByWADOURI) |

## STOW_RS

_STOW_RS_ [Web Service Class](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/webApplication.html#dcmwebserviceclass) is used by archive UI for
[DICOM Web Services - Store Transaction](https://dicom.nema.org/medical/dicom/current/output/html/part18.html#sect_10.5) in local archive.

[Web Service Path](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/webApplication.html#dcmwebservicepath) : `/dcm4chee-arc/aets/{aet}/rs`

| Method | Append URL | Service Name |
| --- | --- | --- | 
| POST | /studies | [Store Instances](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/STOW-RS/StoreInstances) |
| POST | /studies/{studyUID} | [Store Instances to a Study](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/STOW-RS/StoreInstancesToStudy) |

## UPS_RS

### Unified Procedure Step / Unified Worklist DICOM Web Services

_UPS_RS_ [Web Service Class](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/webApplication.html#dcmwebserviceclass) is used by archive UI for
[DICOM Web Services - Worklist Service and Resources](https://dicom.nema.org/medical/dicom/current/output/html/part18.html#chapter_11) in local archive.

[Web Service Path](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/webApplication.html#dcmwebservicepath) : `/dcm4chee-arc/aets/{aet}/rs`

| Method | Append URL | Service Name |
| --- | --- | --- | 
| GET | /workitems | [Search for Workitems](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/UPS-RS/SearchForWorkitems) |
| GET | /workitems/count | [Count Workitems](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/UPS-RS/CountWorkitems) |
| POST | /workitems | [Creates a new Workitem](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/UPS-RS/CreateWorkitem) |
| GET | /workitems/{workitem} | [Retrieve Workitem](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/UPS-RS/RetrieveWorkitem) |
| POST | /workitems/{workitem} | [Update existing Workitem](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/UPS-RS/UpdateWorkitem) |
| PUT | /workitems/{workitem}/state/{requester} | [Change Workitem State](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/UPS-RS/ChangeWorkitemState) |
| POST | /workitems/{workitem}/cancelrequest/{requester} | [Request Cancellation of Workitem](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/UPS-RS/RequestWorkitemCancellation) |
| POST | /workitems/{workitem}/subscribers/{subscriber} | [Subscribe to Workitem](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/UPS-RS/SubscribeWorkitem) |
| DELETE | /workitems/{workitem}/subscribers/{subscriber} | [Unsubscribe from Workitem](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/UPS-RS/UnsubscribeWorkitem) |
| POST | /workitems/1.2.840.10008.5.1.4.34.5/subscribers/{subscriber} | [Subscribe to GLobal Worklist](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/UPS-RS/SubscribeWorklist) |
| DELETE | /workitems/1.2.840.10008.5.1.4.34.5/subscribers/{subscriber} | [Unsubscribe from Global Worklist](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/UPS-RS/UnsubscribeWorklist) |
| POST | /workitems/1.2.840.10008.5.1.4.34.5.1/subscribers/{subscriber} | [Subscribe to Filtered Worklist](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/UPS-RS/SubscribeFilteredWorklist) |
| DELETE | /workitems/1.2.840.10008.5.1.4.34.5.1/subscribers/{subscriber} | [Unsubscribe from Filtered Worklist](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/UPS-RS/UnsubscribeFilteredWorklist) |
| POST | /workitems/1.2.840.10008.5.1.4.34.5/subscribers/{subscriber}/suspend | [Suspend subscription from Global Worklist](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/UPS-RS/SuspendSubscriptionWorklist) |
| POST | /workitems/1.2.840.10008.5.1.4.34.5.1/subscribers/{subscriber}/suspend | [Suspend subscription from Filtered Worklist](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/UPS-RS/SuspendSubscriptionFilteredWorklist) |

## UPS_MATCHING

### Unified Procedure Step / Unified Worklist DCM4CHEE Archive specific REST services

_UPS_MATCHING_ [Web Service Class](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/webApplication.html#dcmwebserviceclass) is used by archive UI for
proprietary DCM4CHEE Archive Unified Worklist management specific REST services.

[Web Service Path](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/webApplication.html#dcmwebservicepath) : `/dcm4chee-arc/aets/{aet}/rs`

| Method | Append URL | Service Name |
| --- | --- | --- | 
| POST | /workitems/{workitemUID}/reschedule | [Reschedule Workitem](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/UPS-ARC-RS/RescheduleWorkitem) |
| POST | /studies/workitems | [Create Workitems for local matching Studies](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/UPS-ARC-RS/CreateWorkitemsForLocalMatchingStudies) |
| POST | /studies/{studyUID}/series/workitems | [Create Workitems for local matching Series of Study](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/UPS-ARC-RS/CreateWorkitemForLocalMatchingSeriesOfStudy) |
| POST | /studies/{studyUID}/series/{seriesUID}/instances/workitems | [Create Workitems for local matching Instances of Series](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/UPS-ARC-RS/CreateWorkitemForLocalMatchingInstancesOfSeries) |
| POST | /studies/csv:{studyUID}/workitems | [Create Workitems for local Studies specified in CSV](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/UPS-ARC-RS/CreateWorkitemsLocalStudiesCSV) |

## MWL_RS

_MWL_RS_ [Web Service Class](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/webApplication.html#dcmwebserviceclass) is used by archive UI for
proprietary DCM4CHEE Archive Modality Worklist management specific REST services.

[Web Service Path](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/webApplication.html#dcmwebservicepath) : `/dcm4chee-arc/aets/{aet}/rs`

| Method | Append URL | Service Name |
| --- | --- | --- | 
| GET | /mwlitems| [Search for Scheduled Procedure Steps](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/MWL-RS/SearchForSPS) |
| GET | /mwlitems/count | [Count Scheduled Procedure Steps](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/MWL-RS/CountScheduledProcedureSteps) |

## MPPS_RS

_MPPS_RS_ [Web Service Class](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/webApplication.html#dcmwebserviceclass) is used by archive UI for
proprietary DCM4CHEE Archive Modality Performed Procedure Step management specific REST services.

[Web Service Path](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/webApplication.html#dcmwebservicepath) : `/dcm4chee-arc/aets/{aet}/rs`

| Method | Append URL | Service Name |
| --- | --- | --- | 
| GET | /mpps | [Search for Performed Procedure Steps](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/MPPS-RS/SearchForPPS) |
| GET | /mpps/count | [Count Performed Procedure Steps](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/MPPS-RS/CountPerformedProcedureSteps) |

## QIDO_COUNT

_QIDO_COUNT_ [Web Service Class](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/webApplication.html#dcmwebserviceclass) is used by archive UI for
proprietary DCM4CHEE Archive count entities in local archive REST services. Alternatively, it is also used for count entities in external archive REST services.

[Web Service Path](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/webApplication.html#dcmwebservicepath) : `/dcm4chee-arc/aets/{aet}/rs`

| Method | Append URL | Service Name |
| --- | --- | --- | 
| GET | /patients/count | [Count Patients](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/STAT-RS/CountPatients) |
| GET | /studies/count | [Count Studies](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/STAT-RS/CountStudies) |
| GET | /series/count | [Count Series](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/STAT-RS/CountSeries) |
| GET | /studies/{studyUID}/series/count | [Count Series of Study](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/STAT-RS/CountStudySeries) |
| GET | /instances/count | [Count Instances](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/STAT-RS/CountInstances) |
| GET | /studies/{studyUID}/instances/count | [Count Instances of Study](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/STAT-RS/CountStudyInstances) |
| GET | /studies/{studyUID}/series/{seriesUID}/instances/count | [Count Instances of Series of Study](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/STAT-RS/CountStudySeriesInstances) |

[Web Service Path](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/webApplication.html#dcmwebservicepath) : `/dcm4chee-arc/aets/{aet}/dimse/{findscp}`

| Method | Append URL | Service Name |
| --- | --- | --- | 
| GET | /patients/count | [Count Patients  from external C-FIND SCP](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/FIND-RS/CountPatientsExternal) |
| GET | /studies/count | [Count Studies  from external C-FIND SCP](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/FIND-RS/CountStudiesExternal) |
| GET | /series/count | [Count Series  from external C-FIND SCP](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/FIND-RS/CountSeriesExternal) |
| GET | /studies/{studyUID}/series/count | [Count Series of Study  from external C-FIND SCP](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/FIND-RS/CountStudySeriesExternal) |
| GET | /instances/count | [Count Instances  from external C-FIND SCP](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/FIND-RS/CountInstancesExternal) |
| GET | /studies/{studyUID}/instances/count | [Count Instances of Study  from external C-FIND SCP](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/FIND-RS/CountStudyInstancesExternal) |
| GET | /studies/{studyUID}/series/{seriesUID}/instances/count | [Count Instances of Series of Study  from external C-FIND SCP](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/FIND-RS/CountStudySeriesInstancesExternal) |

## MOVE

_MOVE_ [Web Service Class](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/webApplication.html#dcmwebserviceclass) is used by archive UI for
proprietary DCM4CHEE Archive retrieve entities from external archive REST services. Alternatively, it is also used to query entities 
from a C-FIND SCP and then retrieve entities from external archive.

[Web Service Path](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/webApplication.html#dcmwebservicepath) : `/dcm4chee-arc/aets/{aet}/dimse/{movescp}`

| Method | Append URL | Service Name |
| --- | --- | --- | 
| POST | /studies/{studyUID}/export/dicom:{destination} | [Retrieve Study from external C-MOVE SCP](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/MOVE-RS/RetrieveStudyExternal) |
| POST | /studies/{studyUID}/series/{seriesUID}/export/dicom:{destination} | [Retrieve Series from C-MOVE SCP](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/MOVE-RS/RetrieveSeriesExternal) |
| POST | /studies/{studyUID}/series/{seriesUID}/instances/{instance}/export/dicom:{destination} | [Retrieve Instance from C-MOVE SCP](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/MOVE-RS/RetrieveInstanceExternal) |
| POST | /studies/csv:{studyUIDField}/export/dicom:{destination} | [Retrieve Studies specified in CSV from C-MOVE SCP](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/MOVE-RS/RetrieveStudiesCSV) |
| POST | /studies/export/dicom:{destination} | [Query & Retrieve matching Studies from external C-MOVE SCP](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/MOVE-RS/QueryCFindRetrieveMatchingStudies) |
| POST | /studies/{studyUID}/series/export/dicom:{destination} | [Query & Retrieve matching Series of Study from external C-MOVE SCP](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/MOVE-RS/QueryCFindRetrieveMatchingSeriesOfStudy) |
| POST | /studies/{studyUID}/series/{seriesUID}/instances/export/dicom:{destination} | [Query & Retrieve matching Instances of Series from external C-MOVE SCP](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/MOVE-RS/QueryCFindRetrieveMatchingInstancesOfSeries) |

[Web Service Path](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/webApplication.html#dcmwebservicepath) : `/dcm4chee-arc/aets/{aet}/dimse/{movescp}/query:{findscp}`

| Method | Append URL | Service Name |
| --- | --- | --- | 
| POST | /studies/export/dicom:{destination} | [Query from C-FIND SCP & Retrieve matching Studies from external C-MOVE SCP](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/MOVE-RS/QueryCFindRetrieveMatchingStudies) |
| POST | /studies/{studyUID}/series/export/dicom:{destination} | [Query from C-FIND SCP & Retrieve matching Series of Study from external C-MOVE SCP](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/MOVE-RS/QueryCFindRetrieveMatchingSeriesOfStudy) |
| POST | /studies/{studyUID}/series/{seriesUID}/instances/export/dicom:{destination} | [Query from C-FIND SCP & Retrieve matching Instances of Series from external C-MOVE SCP](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/MOVE-RS/QueryCFindRetrieveMatchingInstancesOfSeries) |

## MOVE_MATCHING

_MOVE_MATCHING_ [Web Service Class](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/webApplication.html#dcmwebserviceclass) is used by archive UI for
proprietary DCM4CHEE Archive retrieve matching entities from external archive REST services. Alternatively, it is also used to query matching entities
from a C-FIND SCP and then retrieve matching entities from external archive.

[Web Service Path](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/webApplication.html#dcmwebservicepath) : `/dcm4chee-arc/aets/{aet}/dimse/{movescp}`

| Method | Append URL | Service Name |
| --- | --- | --- | 
| POST | /studies/export/dicom:{destination} | [Query and Retrieve matching Studies from external C-MOVE SCP](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/MOVE-RS/QueryRetrieveMatchingStudies) |
| POST | /studies/{studyUID}/series/export/dicom:{destination} | [Query and Retrieve matching Series from external C-MOVE SCP](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/MOVE-RS/QueryRetrieveMatchingSeriesOfStudy) |
| POST | /studies/{studyUID}/series/{seriesUID}/instances/export/dicom:{destination} | [Query and Retrieve matching Instances from external C-MOVE SCP](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/MOVE-RS/QueryRetrieveMatchingInstancesOfSeries) |

[Web Service Path](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/webApplication.html#dcmwebservicepath) : `/dcm4chee-arc/aets/{aet}/dimse/{movescp}/query:{findscp}`

| Method | Append URL | Service Name |
| --- | --- | --- | 
| POST | /studies/export/dicom:{destination} | [Query from C-FIND SCP and Retrieve matching Studies from external C-MOVE SCP](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/MOVE-RS/QueryCFindRetrieveMatchingStudies) |
| POST | /studies/{studyUID}/series/export/dicom:{destination} | [Query from C-FIND SCP and Retrieve matching Series from external C-MOVE SCP](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/MOVE-RS/QueryCFindRetrieveMatchingSeriesOfStudy) |
| POST | /studies/{studyUID}/series/{seriesUID}/instances/export/dicom:{destination} | [Query from C-FIND SCP and Retrieve matching Instances from external C-MOVE SCP](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/MOVE-RS/QueryCFindRetrieveMatchingInstancesOfSeries) |

## REJECT

_REJECT_ [Web Service Class](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/webApplication.html#dcmwebserviceclass) is used by archive UI for
proprietary DCM4CHEE Archive reject matching entities from external archive REST services. Alternatively, it is also used to query matching entities
from a C-FIND SCP and then reject matching entities from external archive.

[Web Service Path](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/webApplication.html#dcmwebservicepath) : `/dcm4chee-arc/aets/{aet}/dimse/{storescp}`

| Method | Append URL | Service Name |
| --- | --- | --- | 
| POST | /studies/{studyUID}/reject/{codeValue}^{codeSchemeDesignator} | [Reject Study from external C-STORE SCP](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/IOCM-RS/RejectStudyStoreSCP) |
| POST | /studies/{studyUID}/series/{seriesUID}/reject/{codeValue}^{codeSchemeDesignator} | [Reject Series from external C-STORE SCP](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/IOCM-RS/RejectSeriesStoreSCP) |
| POST | /studies/{studyUID}/series/{seriesUID}/instances/{instance}/reject/{codeValue}^{codeSchemeDesignator} | [Reject Instance from external C-STORE SCP](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/IOCM-RS/RejectInstanceStoreSCP) |

[Web Service Path](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/webApplication.html#dcmwebservicepath) : `/dcm4chee-arc/aets/{aet}/dimse/{storescp}/query:{findscp}`

| Method | Append URL | Service Name |
| --- | --- | --- | 
| POST | /studies/{studyUID}/reject/{codeValue}^{codeSchemeDesignator} | [Reject Study from external C-STORE SCP](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/IOCM-RS/QueryFindSCPRejectStudyStoreSCP) |
| POST | /studies/{studyUID}/series/{seriesUID}/reject/{codeValue}^{codeSchemeDesignator} | [Reject Series from external C-STORE SCP](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/IOCM-RS/QueryFindSCPRejectSeriesStoreSCP) |
| POST | /studies/{studyUID}/series/{seriesUID}/instances/{instance}/reject/{codeValue}^{codeSchemeDesignator} | [Reject Instance from external C-STORE SCP](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/IOCM-RS/QueryFindSCPRejectInstanceStoreSCP) |

## PAM

_PAM_ [Web Service Class](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/webApplication.html#dcmwebserviceclass) is used by archive UI for
proprietary DCM4CHEE Archive Patient Management in external archive REST services.

[Web Service Path](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/webApplication.html#dcmwebservicepath) : ` /dcm4chee-arc/hl7apps/{hl7AppNameWithFacility}/hl7/{extHl7AppNameWithFacility}`

| Method | Append URL | Service Name |
| --- | --- | --- | 
| POST | /patients | [Create Patient external](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/PAM-RS/CreatePatientExternal) |
| PUT | /patients/{patientID} | [Update, Merge or Change Patient ID in external archive](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/PAM-RS/UpdatePatientExternal) |
| PUT | /patients | [Update Patient in external archive - Legacy](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/PAM-RS/UpdatePatientExternalLegacy) |
| POST | /patients/{priorPatientID}/merge | [Merge Patients in external archive - Legacy](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/PAM-RS/MergePatientExternalLegacy) |
| POST | /patients/{priorPatientID}/changeid | [Change PatientID in external archive - Legacy](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/PAM-RS/ChangePatientIDExternalLegacy) |

## DCM4CHEE_ARC_AET

### Patient Management Services

_DCM4CHEE_ARC_AET_ [Web Service Class](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/webApplication.html#dcmwebserviceclass) is used by archive UI for
proprietary DCM4CHEE Archive Patient Management in local archive REST services.

[Web Service Path](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/webApplication.html#dcmwebservicepath) : `/dcm4chee-arc/aets/{aet}/rs`

| Method | Append URL | Service Name |
| --- | --- | --- | 
| POST | /patients | [Create Patient](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/PAM-RS/CreatePatient) |
| PUT | /patients/{priorPatientID} | [Update, Merge or Change Patient ID](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/PAM-RS/UpdatePatient) |
| POST | /patients/{patientID}/merge | [Merge Patients](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/PAM-RS/MergePatients) |
| POST | /patients/{priorPatientID}/merge/{patientID} | [Merge Patients](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/PAM-RS/MergePatient) |
| POST | /patients/{priorPatientID}/changeid/{patientID} | [Change Patient ID](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/PAM-RS/ChangePatientID) |
| DELETE | /patients/{patientID} | [Delete Patient Permanently](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/PAM-RS/DeletePatient) |
| POST | /patients/issuer/{issuer} | [Supplement Issuer of Patient ID](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/PAM-RS/SupplementIssuerOfPatientID) |
| POST | /patients/charset/{charset} | [Update Character Set of Patient Attributes](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/PAM-RS/UpdateCharsetOfPatientAttributes) |
| POST | /patients/{patientID}/unmerge | [Unmerge Patient](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/PAM-RS/UnmergePatient) |
| POST | /patients/{patientID}/pdq/{PDQServiceID} | [Update Patient Demographics](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/PDQ-RS/updatePatientDemographics) |

### Study Management Services

_DCM4CHEE_ARC_AET_ [Web Service Class](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/webApplication.html#dcmwebserviceclass) is used by archive UI for
proprietary DCM4CHEE Archive Study Management in local archive REST services.

[Web Service Path](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/webApplication.html#dcmwebservicepath) : `/dcm4chee-arc/aets/{aet}/rs`

| Method | Append URL | Service Name |
| --- | --- | --- | 
| GET | /studies/size | [Size of Studies](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/STAT-RS/SizeOfStudies) |
| PUT | /studies/{studyUID} | [Update Study](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/IOCM-RS/UpdateStudy) |
| PUT | /studies/{studyUID}/series/{seriesUID} | [Update Series](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/IOCM-RS/UpdateSeries) |
| POST | /studies/access/{accessControlID} | [Update Study Access Control ID of matching Studies](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/ACCESS-RS/UpdateStudyAccessControlIDOfMatchingStudies) |
| PUT | /studies/{studyUID}/access/{accessControlID} | [Update Study Access Control ID](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/ACCESS-RS/UpdateStudyAccessControlID) |
| POST | /instances/storage/{storageID} | [Import Instances](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/IMPORT-RS/ImportInstances) |

### Modality Worklist specific services for Local / External archive

_DCM4CHEE_ARC_AET_ [Web Service Class](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/webApplication.html#dcmwebserviceclass) is used by archive UI for
proprietary DCM4CHEE Archive Modality Worklist Management in local archive REST services. Alternatively, it is also used for 
search / count / import Modality Worklists from / in external archive.

[Web Service Path](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/webApplication.html#dcmwebservicepath) : `/dcm4chee-arc/aets/{aet}/rs`

| Method | Append URL | Service Name |
| --- | --- | --- | 
| POST | /mwlitems | [Create/Update Scheduled Procedure Step](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/MWL-RS/CreateUpdateSPS) |
| DELETE | /mwlitems/{studyUID}/{spsID} | [Delete Scheduled Procedure Step](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/MWL-RS/DeleteSPS) |
| POST | /mwlitems/{studyUID}/{spsID}/status/{status} | [Change Status of Scheduled Procedure Step](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/MWL-RS/ChangeStatusSPS) |
| POST | /mwlitems/status/{status} | [Change Status of matching Scheduled Procedure Steps](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/MWL-RS/ChangeStatusMatchingSPS) |

[Web Service Path](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/webApplication.html#dcmwebservicepath) : `/dcm4chee-arc/aets/{aet}/dimse/{mwlscp}`

| Method | Append URL | Service Name |
| --- | --- | --- |
| GET | /mwlitems | [Search for Scheduled Procedure Steps on external MWL SCP](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/MWL-RS/SearchForSPSonMWLSCP) |
| GET | /mwlitems/count | [Count Scheduled Procedure Steps on external MWL SCP](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/MWL-RS/CountSPSonMWLSCP) |
| POST | /mwlitems/import/{destination} | [Import matching Scheduled Procedure Steps from external MWL SCP](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/MWL-RS/ImportMatchingSPS) |

### Create Unified Procedure Steps for matching entities in external archive

_DCM4CHEE_ARC_AET_ [Web Service Class](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/webApplication.html#dcmwebserviceclass) is used by archive UI for
proprietary DCM4CHEE Archive create Unified Procedure Steps for matching entities in external archive REST services. Alternatively, 
it is also used to query matching entities from a C-FIND SCP and then create Unified Procedure Steps for matching entities in external archive.

[Web Service Path](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/webApplication.html#dcmwebservicepath) : `/dcm4chee-arc/aets/{aet}/dimse/{movescp}`

| Method | Append URL | Service Name |
| --- | --- | --- | 
| POST | /studies/workitems | [Create Workitems for external matching Studies](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/UPS-DIMSE-RS/CreateWorkitemsForExternalMatchingStudies) |
| POST | /studies/{studyUID}/series/workitems | [Create Workitems for external matching Series of Study](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/UPS-DIMSE-RS/CreateWorkitemForExternalMatchingSeries) |
| POST | /studies/{studyUID}/series/{seriesUID}/instances/workitems | [Create Workitems for external matching Instances of Series](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/UPS-DIMSE-RS/CreateWorkitemForExternalMatchingInstancesOfSeries) |
| POST | /studies/csv:{studyUIDField}/workitems/{upsTemplateUID} | [Create Workitems for external Studies specified in CSV](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/UPS-DIMSE-RS/CreateWorkitemsExternalStudiesCSV) |

[Web Service Path](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/webApplication.html#dcmwebservicepath) : `/dcm4chee-arc/aets/{aet}/dimse/{movescp}/query:{findscp}`

| Method | Append URL | Service Name |
| --- | --- | --- | 
| POST | /studies/workitems | [Create Workitems for external matching Studies queries from C-FIND SCP](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/UPS-DIMSE-RS/CreateWorkitemsForExternalMatchingStudies2) |
| POST | /studies/{studyUID}/series/workitems | [Create Workitems for external matching Series of Study queries from C-FIND SCP](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/UPS-DIMSE-RS/CreateWorkitemForExternalMatchingSeriesOfStudy2) |
| POST | /studies/{studyUID}/series/{seriesUID}/instances/workitems | [Create Workitems for external matching Instances of Series queries from C-FIND SCP](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/UPS-DIMSE-RS/CreateWorkitemForExternalMatchingInstancesOfSeries2) |

### Export entities from Local Archive

_DCM4CHEE_ARC_AET_ [Web Service Class](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/webApplication.html#dcmwebserviceclass) is used by archive UI to
export matching entities from local archive REST services.

[Web Service Path](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/webApplication.html#dcmwebservicepath) : `/dcm4chee-arc/aets/{aet}/rs`

| Method | Append URL | Service Name |
| --- | --- | --- | 
| POST | /studies/{studyUID}/export/{exporterID} | [Export Study](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/EXPORT-RS/exportStudy) |
| POST | /studies/{studyUID}/series/{seriesUID}/export/{exporterID} | [Export Series](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/EXPORT-RS/exportSeries) |
| POST | /studies/{studyUID}/series/{seriesUID}/instances/{instance}/export/{exporterID} | [Export Instance](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/EXPORT-RS/exportInstance) |
| POST | /studies/csv:{studyUIDField}/export/{exporterID} | [Export Studies specified in CSV](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/EXPORT-RS/ExportStudiesCSV) |
| POST | /studies/csv:{studyUIDField}/series/csv:{seriesUIDField}/export/{exporterID} | [Export Series specified in CSV](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/EXPORT-RS/ExportSeriesCSV) |
| POST | /studies/export/{exporterID} | [Export matching Studies](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/EXPORT-RS/exportMatchingStudies) |
| POST | /series/export/{exporterID} | [Export matching Series](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/EXPORT-RS/exportMatchingSeries) |
| POST | /instances/export/{exporterID} | [Export matching Instances](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/EXPORT-RS/exportMatchingInstances) |
| POST | /studies/{studyUID}/series/export/{exporterID} | [Export matching Series of Study](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/EXPORT-RS/exportMatchingSeriesOfStudy) |
| POST | /studies/{studyUID}/instances/export/{exporterID} | [Export matching Instances of Study](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/EXPORT-RS/exportMatchingInstancesOfStudy) |
| POST | /studies/{studyUID}/series/{seriesUID}/instances/export/{exporterID} | [Export matching Instances of Series](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/EXPORT-RS/exportMatchingInstancesOfSeries) |

### Storage Verification of entities in Local Archive

_DCM4CHEE_ARC_AET_ [Web Service Class](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/webApplication.html#dcmwebserviceclass) is used by archive UI for
storage verification of matching entities in local archive REST services.

[Web Service Path](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/webApplication.html#dcmwebservicepath) : `/dcm4chee-arc/aets/{aet}/rs`

| Method | Append URL | Service Name |
| --- | --- | --- | 
| POST | /studies/stgver | [Schedule Storage Verification of matching studies](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/STGVER-RS/ScheduleStorageVerificationOfStudies) |
| POST | /series/stgver | [Schedule Storage Verification of matching series](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/STGVER-RS/ScheduleStorageVerificationOfSeries) |
| POST | /instances/stgver | [Schedule Storage Verification of matching instances](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/STGVER-RS/ScheduleStorageVerificationOfInstances) |
| POST | /studies/{studyUID}/series/stgver | [Schedule Storage Verification of matching series of study](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/STGVER-RS/ScheduleStorageVerificationOfSeriesOfStudy) |
| POST | /studies/{studyUID}/instances/stgver | [Schedule Storage Verification of matching instances of study](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/STGVER-RS/ScheduleStorageVerificationOfInstancesOfStudy) |
| POST | /studies/{studyUID}/series/{seriesUID}/instances/stgver | [Schedule Storage Verification of matching instances of series](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/STGVER-RS/ScheduleStorageVerificationOfInstancesOfSeries) |
| POST | /studies/{studyUID}/stgver | [Verify Storage of study](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/STGVER-RS/VerifyStorageOfStudy) |
| POST | /studies/{studyUID}/series/{seriesUID}/stgver | [Verify Storage of series](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/STGVER-RS/VerifyStorageOfSeries) |
| POST | /studies/{studyUID}/series/{seriesUID}/instances/{instance}/stgver | [Verify Storage of instance](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/STGVER-RS/VerifyStorageOfInstance) |

### Reject entities from Local / External Archive

_DCM4CHEE_ARC_AET_ [Web Service Class](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/webApplication.html#dcmwebserviceclass) is used by archive UI to
reject matching entities from local archive REST services.

[Web Service Path](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/webApplication.html#dcmwebservicepath) : `/dcm4chee-arc/aets/{aet}/rs`

| Method | Append URL | Service Name |
| --- | --- | --- | 
| POST | /studies/reject/{codeValue}^{codeSchemeDesignator} | [Reject matching Studies](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/IOCM-RS/rejectMatchingStudies) |
| POST | /series/reject/{codeValue}^{codeSchemeDesignator} | [Reject matching Series](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/IOCM-RS/rejectMatchingSeries) |
| POST | /instances/reject/{codeValue}^{codeSchemeDesignator} | [Reject matching Instances](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/IOCM-RS/rejectMatchingInstances) |
| POST | /studies/{studyUID}/series/reject/{codeValue}^{codeSchemeDesignator} | [Reject matching Series of Study](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/IOCM-RS/rejectMatchingSeriesOfStudy) |
| POST | /studies/{studyUID}/instances/reject/{codeValue}^{codeSchemeDesignator} | [Reject matching Instances of Study](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/IOCM-RS/rejectMatchingInstancesOfStudy) |
| POST | /studies/{studyUID}/series/{seriesUID}/instances/reject/{codeValue}^{codeSchemeDesignator} | [Reject matching Instances of Series](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/IOCM-RS/rejectMatchingInstancesOfSeries) |
| POST | /studies/csv:{studyUIDField}/reject/{codeValue}^{codeSchemeDesignator} | [Reject Studies specified in CSV](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/IOCM-RS/RejectStudiesCSV) |
| POST | /studies/csv:{studyUIDField}/series/csv:{seriesUIDField}/reject/{codeValue}^{codeSchemeDesignator} | [Reject Series specified in CSV](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/IOCM-RS/RejectSeriesCSV) |
| POST | /studies/{studyUID}/reject/{codeValue}^{codeSchemeDesignator} | [Reject Study](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/IOCM-RS/RejectStudy) |
| POST | /studies/{studyUID}/series/{seriesUID}/reject/{codeValue}^{codeSchemeDesignator} | [Reject Series](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/IOCM-RS/RejectSeries) |
| POST | /studies/{studyUID}/series/{seriesUID}/instances/{instance}/reject/{codeValue}^{codeSchemeDesignator} | [Reject Instance](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/IOCM-RS/RejectInstance) |

### Other Imaging Object Change Management (IOCM) Services

_DCM4CHEE_ARC_AET_ [Web Service Class](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/webApplication.html#dcmwebserviceclass) is used by archive UI for
other Imaging Object Change Management (IOCM) in local archive REST services.

[Web Service Path](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/webApplication.html#dcmwebservicepath) : `/dcm4chee-arc/aets/{aet}/rs`

| Method | Append URL | Service Name |
| --- | --- | --- | 
| POST | /studies/{studyUID}/copy | [Copy Instances to Study](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/IOCM-RS/CopyInstances) |
| POST | /studies/{studyUID}/move/{CodeValue}^{CodingSchemeDesignator} | [Move Instances to Study](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/IOCM-RS/MoveInstances) |
| POST | /mwlitems/{studyUID}/{spsID}/move/{CodeValue}^{CodingSchemeDesignator} | [Link Instances with MWL Entry](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/IOCM-RS/LinkInstancesWithMWLEntry) |
| DELETE | /studies/{studyUID} | [Delete Study Permanently](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/IOCM-RS/DeleteStudy) |
| POST | /expire/series | [Apply Retention Policy](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/IOCM-RS/applyRetentionPolicy) |
| POST | /studies/{studyUID}/patient | [Move Study to Patient](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/IOCM-RS/MoveStudyToPatient) |
| POST | /studies/{studyUID}/reimport | [Re-import Study](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/IOCM-RS/ReimportStudy) |
| PUT | /studies/{studyUID}/request | [Update Request Attributes of all Series of Study](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/IOCM-RS/UpdateRequestAttributesOfStudy) |
| PUT | /studies/{studyUID}/series/{seriesUID}/request | [Update Request Attributes of Series](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/IOCM-RS/UpdateRequestAttributesOfSeries) |
| PUT | /studies/{studyUID}/expire/{expirationDate} | [Update Study Expiration Date](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/IOCM-RS/UpdateStudyExpirationDate) |
| PUT | /studies/{studyUID}/series/{seriesUID}/expire/{expirationDate} | [Update Series Expiration Date](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/IOCM-RS/UpdateSeriesExpirationDate) |

### Schedule Instance Availability Notification (IAN) of entities to external IANSCP

_DCM4CHEE_ARC_AET_ [Web Service Class](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/webApplication.html#dcmwebserviceclass) is used by archive UI to
Schedule Instance Availability Notification (IAN) of matching entities to external IANSCP REST services.

[Web Service Path](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/webApplication.html#dcmwebservicepath) : `/dcm4chee-arc/aets/{aet}/rs`

| Method | Append URL | Service Name |
| --- | --- | --- |
| POST | /studies/ian/{ianscp} | [Schedule IAN of matching studies to external IANSCP](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/IAN-RS/ScheduleInstanceAvailabilityNotificationOfMatchingStudiesExternal) |
| POST | /series/ian/{ianscp} | [Schedule IAN of matching series to external IANSCP](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/IAN-RS/ScheduleInstanceAvailabilityNotificationOfMatchingSeriesExternal) |
| POST | /instances/ian/{ianscp} | [Schedule IAN of matching instances to external IANSCP](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/IAN-RS/ScheduleInstanceAvailabilityNotificationOfMatchingInstancesExternal) |
| POST | /studies/{studyUID}/series/ian/{ianscp} | [Schedule IAN of matching series of study to external IANSCP](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/IAN-RS/ScheduleInstanceAvailabilityNotificationOfMatchingSeriesOfStudyExternal) |
| POST | /studies/{studyUID}/instances/ian/{ianscp} | [Schedule IAN of matching instances of study to external IANSCP](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/IAN-RS/ScheduleInstanceAvailabilityNotificationOfMatchingInstancesOfStudyExternal) |
| POST | /studies/{studyUID}/series/{seriesUID}/instances/ian/{ianscp} | [Schedule IAN of matching instances of series to external IANSCP](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/IAN-RS/ScheduleInstanceAvailabilityNotificationOfMatchingInstancesOfSeriesExternal) |
| POST | /studies/{studyUID}/ian/dicom:{ianscp} | [Send IAN of study to external IANSCP](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/IAN-RS/SendInstanceAvailabilityNotificationOfStudyExternal) |
| POST | /studies/{studyUID}/series/{seriesUID}/ian/dicom:{ianscp} | [Send IAN of series to external IANSCP](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/IAN-RS/SendInstanceAvailabilityNotificationOfSeriesExternal) |
| POST | /studies/{studyUID}/series/{seriesUID}/instances/{instance}/ian/dicom:{ianscp} | [Send IAN of instance to external IANSCP](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/IAN-RS/SendInstanceAvailabilityNotificationOfInstanceExternal) |

### Schedule Storage Commitment of entities to external Storage Commitment SCP

_DCM4CHEE_ARC_AET_ [Web Service Class](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/webApplication.html#dcmwebserviceclass) is used by archive UI to
Schedule Storage Commitment of matching entities to external Storage Commitment SCP REST services.

[Web Service Path](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/webApplication.html#dcmwebservicepath) : `/dcm4chee-arc/aets/{aet}/rs`

| Method | Append URL | Service Name |
| --- | --- | --- | 
| POST | /studies/{studyUID}/stgcmt/dicom:{stgCmtSCP} | [Request Storage Commitment of Study from external Storage Commitment SCP](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/STGCMT-RS/RequestStorageCommitmentOfStudyExternal) |
| POST | /studies/{studyUID}/series/{seriesUID}/stgcmt/dicom:{stgCmtSCP} | [Request Storage Commitment of Series from external Storage Commitment SCP](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/STGCMT-RS/RequestStorageCommitmentOfSeriesExternal) |
| POST | /studies/{studyUID}/series/{seriesUID}/instances/{instance}/stgcmt/dicom:{stgCmtSCP} | [Request Storage Commitment of Instance from external Storage Commitment SCP](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/STGCMT-RS/RequestStorageCommitmentOfInstanceExternal) |
| POST | /studies/stgcmt/{stgCmtSCP} | [Schedule Storage Commitment of matching studies from external Storage Commitment SCP](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/STGCMT-RS/ScheduleStorageCommitmentOfMatchingStudiesExternal) |
| POST | /series/stgcmt/{stgCmtSCP} | [Schedule Storage Commitment of matching series from external Storage Commitment SCP](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/STGCMT-RS/ScheduleStorageCommitmentOfMatchingSeriesExternal) |
| POST | /instances/stgcmt/{stgCmtSCP} | [Schedule Storage Commitment of matching instances from external Storage Commitment SCP](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/STGCMT-RS/ScheduleStorageCommitmentOfMatchingInstancesExternal) |
| POST | /studies/{studyUID}/series/stgcmt/{stgCmtSCP} | [Schedule Storage Commitment of matching series of study from external Storage Commitment SCP](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/STGCMT-RS/ScheduleStorageCommitmentOfMatchingSeriesOfStudyExternal) |
| POST | /studies/{studyUID}/instances/stgcmt/{stgCmtSCP} | [Schedule Storage Commitment of matching instances of study from external Storage Commitment SCP](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/STGCMT-RS/ScheduleStorageCommitmentOfMatchingInstancesOfStudyExternal) |
| POST | /studies/{studyUID}/series/{seriesUID}/instances/stgcmt/{stgCmtSCP} | [Schedule Storage Commitment of matching instances of series from external Storage Commitment SCP](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/STGCMT-RS/ScheduleStorageCommitmentOfMatchingInstancesOfSeriesExternal) |

## DCM4CHEE_ARC_AET_DIFF

_DCM4CHEE_ARC_AET_DIFF_ [Web Service Class](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/webApplication.html#dcmwebserviceclass) is used by archive UI 
for comparing studies between two archives functions.

[Web Service Path](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/webApplication.html#dcmwebservicepath) : `/dcm4chee-arc/aets/{aet}/dimse/{findSCP}/diff/{secondaryFindSCP}`

| Method | Append URL | Service Name |
| --- | --- | --- | 
| GET | /studies | [Compare Studies](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/DIFF-RS/CompareStudies) |
| GET | /studies/count | [Compare Studies Count](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/DIFF-RS/CompareStudiesCount) |
| POST | /studies/csv:{studyUIDField} | [Compare Studies specified in CSV](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/DIFF-RS/CompareStudiesCSV) |
