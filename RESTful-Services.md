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

| Method | Service Path | Append URL | Service Name |
| --- | --- | --- | --- |
| GET | /dcm4chee-arc/aets/{aet}/rs | /patients | [Search for Patients](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/QIDO-RS/SearchForPatients) |
| GET | /dcm4chee-arc/aets/{aet}/rs | /studies | [Search for Studies](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/QIDO-RS/SearchForStudies) |
| GET | /dcm4chee-arc/aets/{aet}/rs | /series | [Search for Series](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/QIDO-RS/SearchForSeries) |
| GET | /dcm4chee-arc/aets/{aet}/rs | /studies/{studyUID}/series | [Search for Series of Study](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/QIDO-RS/SearchForStudySeries) |
| GET | /dcm4chee-arc/aets/{aet}/rs | /instances | [Search for Instances](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/QIDO-RS/SearchForInstances) |
| GET | /dcm4chee-arc/aets/{aet}/rs | /studies/{studyUID}/instances | [Search for Instances of Study](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/QIDO-RS/SearchForStudyInstances) |
| GET | /dcm4chee-arc/aets/{aet}/rs | /studies/{studyUID}/series/{seriesUID}/instances | [Search for Instances of Series](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/QIDO-RS/SearchForStudySeriesInstances) |
| GET | /dcm4chee-arc/aets/{aet}/dimse/{findscp} | /patients | [Search for Patients from external C-FIND SCP](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/FIND-RS/SearchForPatientsExternal) |
| GET | /dcm4chee-arc/aets/{aet}/dimse/{findscp} | /studies | [Search for Studies  from external C-FIND SCP](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/FIND-RS/SearchForStudiesExternal) |
| GET | /dcm4chee-arc/aets/{aet}/dimse/{findscp} | /series | [Search for Series  from external C-FIND SCP](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/FIND-RS/SearchForSeriesExternal) |
| GET | /dcm4chee-arc/aets/{aet}/dimse/{findscp} | /studies/{studyUID}/series | [Search for Series of Study  from external C-FIND SCP](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/FIND-RS/SearchForStudySeriesExternal) |
| GET | /dcm4chee-arc/aets/{aet}/dimse/{findscp} | /instances | [Search for Instances  from external C-FIND SCP](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/FIND-RS/SearchForInstancesExternal) |
| GET | /dcm4chee-arc/aets/{aet}/dimse/{findscp} | /studies/{studyUID}/instances | [Search for Instances of Study  from external C-FIND SCP](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/FIND-RS/SearchForStudyInstancesExternal) |
| GET | /dcm4chee-arc/aets/{aet}/dimse/{findscp} | /studies/{studyUID}/series/{seriesUID}/instances | [Search for Instances of Series of Study  from external C-FIND SCP](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/FIND-RS/SearchForStudySeriesInstancesExternal) |

## WADO_RS

| Method | Service Path | Append URL | Service Name |
| --- | --- | --- |--- |
| GET | /dcm4chee-arc/aets/{aet}/rs | /studies/{studyUID} | [Retrieve Study](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/WADO-RS/RetrieveStudy) |
| GET | /dcm4chee-arc/aets/{aet}/rs | /studies/{studyUID}/bulkdata | [Retrieve Study Bulkdata](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/WADO-RS/RetrieveStudyBulkdata) |
| GET | /dcm4chee-arc/aets/{aet}/rs | /studies/{studyUID}/pixeldata | [Retrieve Study Pixel Data](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/WADO-RS/RetrieveStudyPixelData) |
| GET | /dcm4chee-arc/aets/{aet}/rs | /studies/{studyUID}/metadata | [Retrieve Study Metadata](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/WADO-RS/RetrieveStudyMetadata) |
| GET | /dcm4chee-arc/aets/{aet}/rs | /studies/{studyUID}/rendered | [Retrieve Rendered Study](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/WADO-RS/RetrieveRenderedStudy) |
| GET | /dcm4chee-arc/aets/{aet}/rs | /studies/{studyUID}/thumbnail | [Retrieve Study Thumbnail](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/WADO-RS/RetrieveStudyThumbnail) |
| GET | /dcm4chee-arc/aets/{aet}/rs | /studies/{studyUID}/series/{seriesUID} | [Retrieve Series](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/WADO-RS/RetrieveSeries) |
| GET | /dcm4chee-arc/aets/{aet}/rs | /studies/{studyUID}/series/{seriesUID}/bulkdata | [Retrieve Series Bulkdata](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/WADO-RS/RetrieveSeriesBulkdata) |
| GET | /dcm4chee-arc/aets/{aet}/rs | /studies/{studyUID}/series/{seriesUID}/pixeldata | [Retrieve Series Pixel Data](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/WADO-RS/RetrieveSeriesPixelData) |
| GET | /dcm4chee-arc/aets/{aet}/rs | /studies/{studyUID}/series/{seriesUID}/metadata | [Retrieve Series Metadata](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/WADO-RS/RetrieveSeriesMetadata) |
| GET | /dcm4chee-arc/aets/{aet}/rs | /studies/{studyUID}/series/{seriesUID}/rendered | [Retrieve Rendered Series](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/WADO-RS/RetrieveRenderedSeries) |
| GET | /dcm4chee-arc/aets/{aet}/rs | /studies/{studyUID}/series/{seriesUID}/thumbnail | [Retrieve Series Thumbnail](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/WADO-RS/RetrieveSeriesThumbnail) |
| GET | /dcm4chee-arc/aets/{aet}/rs | /studies/{studyUID}/series/{seriesUID}/instances/{instance} | [Retrieve Instance](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/WADO-RS/RetrieveInstance) |
| GET | /dcm4chee-arc/aets/{aet}/rs | /studies/{studyUID}/series/{seriesUID}/instances/{instance}/bulkdata | [Retrieve Instance Bulkdata](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/WADO-RS/RetrieveInstanceBulkdata) |
| GET | /dcm4chee-arc/aets/{aet}/rs | /studies/{studyUID}/series/{seriesUID}/instances/{instance}/pixeldata | [Retrieve Instance Pixel Data](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/WADO-RS/RetrieveInstancePixelData) |
| GET | /dcm4chee-arc/aets/{aet}/rs | /studies/{studyUID}/series/{seriesUID}/instances/{instance}/bulkdata/{bulkdata} | [Retrieve Bulkdata](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/WADO-RS/RetrieveIBulkdata) |
| GET | /dcm4chee-arc/aets/{aet}/rs | /studies/{studyUID}/series/{seriesUID}/instances/{instance}/frames/{frames} | [Retrieve Frames](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/WADO-RS/RetrieveFrames) |
| GET | /dcm4chee-arc/aets/{aet}/rs | /studies/{studyUID}/series/{seriesUID}/instances/{instance}/frames/{frames}/thumbnail | [Retrieve Frames Thumbnail](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/WADO-RS/RetrieveFramesThumbnail) |
| GET | /dcm4chee-arc/aets/{aet}/rs | /studies/{studyUID}/series/{seriesUID}/instances/{instance}/frames/{frames}/rendered | [Retrieve Rendered Frames](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/WADO-RS/RetrieveRenderedFrames) |
| GET | /dcm4chee-arc/aets/{aet}/rs | /studies/{studyUID}/series/{seriesUID}/instances/{instance}/thumbnail | [Retrieve Instance Thumbnail](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/WADO-RS/RetrieveInstanceThumbnail) |
| GET | /dcm4chee-arc/aets/{aet}/rs | /studies/{studyUID}/series/{seriesUID}/instances/{instance}/rendered | [Retrieve Rendered Instance](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/WADO-RS/RetrieveRenderedInstance) |
| GET | /dcm4chee-arc/aets/{aet}/rs | /studies/{studyUID}/series/{seriesUID}/instances/{instance}/metadata | [Retrieve Instance Metadata](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/WADO-RS/RetrieveInstanceMetadata) |

Refer various [Response media types by service](https://dcm4che.github.io/dcm4chee-arc-light/html/wado-rs-retrieve-mediatypes.html), wherein

| Code | Meaning |
| --- | --- |
| D | Default |
| R | Required |
| O | Optional |
| C | Conditional (e.g. dependent on Transfer Syntax of stored object or if Multiframe) |

## WADO_URI

| Method | Service Path | Append URL | Service Name |
| --- | --- | --- | --- |
| GET | /dcm4chee-arc/aets/{aet}/wado | | [Retrieve Instance by WADO-URI](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/WADO-URI/RetrieveInstanceByWADOURI) |

## STOW_RS

| Method | Service Path | Append URL | Service Name |
| --- | --- | --- | --- |
| POST | /dcm4chee-arc/aets/{aet}/rs | /studies | [Store Instances](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/STOW-RS/StoreInstances) |
| POST | /dcm4chee-arc/aets/{aet}/rs | /studies/{studyUID} | [Store Instances to a Study](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/STOW-RS/StoreInstancesToStudy) |

## UPS_RS

### Unified Procedure Step / Unified Worklist DICOM Web Services

| Method | Service Path | Append URL | Service Name |
| --- | --- | --- | --- |
| GET | /dcm4chee-arc/aets/{aet}/rs | /workitems | [Search for Workitems](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/UPS-RS/SearchForWorkitems) |
| GET | /dcm4chee-arc/aets/{aet}/rs | /workitems/count | [Count Workitems](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/UPS-RS/CountWorkitems) |
| POST | /dcm4chee-arc/aets/{aet}/rs | /workitems | [Creates a new Workitem](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/UPS-RS/CreateWorkitem) |
| GET | /dcm4chee-arc/aets/{aet}/rs | /workitems/{workitem} | [Retrieve Workitem](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/UPS-RS/RetrieveWorkitem) |
| POST | /dcm4chee-arc/aets/{aet}/rs | /workitems/{workitem} | [Update existing Workitem](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/UPS-RS/UpdateWorkitem) |
| PUT | /dcm4chee-arc/aets/{aet}/rs | /workitems/{workitem}/state/{requester} | [Change Workitem State](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/UPS-RS/ChangeWorkitemState) |
| POST | /dcm4chee-arc/aets/{aet}/rs | /workitems/{workitem}/cancelrequest/{requester} | [Request Cancellation of Workitem](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/UPS-RS/RequestWorkitemCancellation) |
| POST | /dcm4chee-arc/aets/{aet}/rs | /workitems/{workitem}/subscribers/{subscriber} | [Subscribe to Workitem](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/UPS-RS/SubscribeWorkitem) |
| DELETE | /dcm4chee-arc/aets/{aet}/rs | /workitems/{workitem}/subscribers/{subscriber} | [Unsubscribe from Workitem](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/UPS-RS/UnsubscribeWorkitem) |
| POST | /dcm4chee-arc/aets/{aet}/rs | /workitems/1.2.840.10008.5.1.4.34.5/subscribers/{subscriber} | [Subscribe to GLobal Worklist](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/UPS-RS/SubscribeWorklist) |
| DELETE | /dcm4chee-arc/aets/{aet}/rs | /workitems/1.2.840.10008.5.1.4.34.5/subscribers/{subscriber} | [Unsubscribe from Global Worklist](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/UPS-RS/UnsubscribeWorklist) |
| POST | /dcm4chee-arc/aets/{aet}/rs | /workitems/1.2.840.10008.5.1.4.34.5.1/subscribers/{subscriber} | [Subscribe to Filtered Worklist](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/UPS-RS/SubscribeFilteredWorklist) |
| DELETE | /dcm4chee-arc/aets/{aet}/rs | /workitems/1.2.840.10008.5.1.4.34.5.1/subscribers/{subscriber} | [Unsubscribe from Filtered Worklist](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/UPS-RS/UnsubscribeFilteredWorklist) |
| POST | /dcm4chee-arc/aets/{aet}/rs | /workitems/1.2.840.10008.5.1.4.34.5/subscribers/{subscriber}/suspend | [Suspend subscription from Global Worklist](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/UPS-RS/SuspendSubscriptionWorklist) |
| POST | /dcm4chee-arc/aets/{aet}/rs | /workitems/1.2.840.10008.5.1.4.34.5.1/subscribers/{subscriber}/suspend | [Suspend subscription from Filtered Worklist](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/UPS-RS/SuspendSubscriptionFilteredWorklist) |

## UPS_MATCHING

### Unified Procedure Step / Unified Worklist DCM4CHEE Archive specific REST services

| Method | Service Path | Append URL | Service Name |
| --- | --- | --- | --- |
| POST | /dcm4chee-arc/aets/{aet}/rs | /workitems/{workitemUID}/reschedule | [Reschedule Workitem](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/UPS-ARC-RS/RescheduleWorkitem) |
| POST | /dcm4chee-arc/aets/{aet}/rs | /studies/workitems | [Create Workitems for local matching Studies](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/UPS-ARC-RS/CreateWorkitemsForLocalMatchingStudies) |
| POST | /dcm4chee-arc/aets/{aet}/rs | /studies/{studyUID}/series/workitems | [Create Workitems for local matching Series of Study](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/UPS-ARC-RS/CreateWorkitemForLocalMatchingSeriesOfStudy) |
| POST | /dcm4chee-arc/aets/{aet}/rs | /studies/{studyUID}/series/{seriesUID}/instances/workitems | [Create Workitems for local matching Instances of Series](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/UPS-ARC-RS/CreateWorkitemForLocalMatchingInstancesOfSeries) |
| POST | /dcm4chee-arc/aets/{aet}/rs | /studies/csv:{studyUID}/workitems | [Create Workitems for local Studies specified in CSV](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/UPS-ARC-RS/CreateWorkitemsLocalStudiesCSV) |

## MWL_RS

| Method | Service Path | Append URL | Service Name |
| --- | --- | --- | --- |
| GET | /dcm4chee-arc/aets/{aet}/rs | /mwlitems| [Search for Scheduled Procedure Steps](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/MWL-RS/SearchForSPS) |
| GET | /dcm4chee-arc/aets/{aet}/rs | /mwlitems/count | [Count Scheduled Procedure Steps](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/MWL-RS/CountScheduledProcedureSteps) |

## MPPS_RS

| Method | Service Path | Append URL | Service Name |
| --- | --- | --- | --- |
| GET | /dcm4chee-arc/aets/{aet}/rs | /mpps | [Search for Performed Procedure Steps](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/MPPS-RS/SearchForPPS) |
| GET | /dcm4chee-arc/aets/{aet}/rs | /mpps/count | [Count Performed Procedure Steps](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/MPPS-RS/CountPerformedProcedureSteps) |

## QIDO_COUNT

| Method | Service Path | Append URL | Service Name |
| --- | --- | --- | --- |
| GET | /dcm4chee-arc/aets/{aet}/rs | /patients/count | [Count Patients](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/STAT-RS/CountPatients) |
| GET | /dcm4chee-arc/aets/{aet}/rs | /studies/count | [Count Studies](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/STAT-RS/CountStudies) |
| GET | /dcm4chee-arc/aets/{aet}/rs | /series/count | [Count Series](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/STAT-RS/CountSeries) |
| GET | /dcm4chee-arc/aets/{aet}/rs | /studies/{studyUID}/series/count | [Count Series of Study](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/STAT-RS/CountStudySeries) |
| GET | /dcm4chee-arc/aets/{aet}/rs | /instances/count | [Count Instances](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/STAT-RS/CountInstances) |
| GET | /dcm4chee-arc/aets/{aet}/rs | /studies/{studyUID}/instances/count | [Count Instances of Study](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/STAT-RS/CountStudyInstances) |
| GET | /dcm4chee-arc/aets/{aet}/rs | /studies/{studyUID}/series/{seriesUID}/instances/count | [Count Instances of Series of Study](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/STAT-RS/CountStudySeriesInstances) |
| GET | /dcm4chee-arc/aets/{aet}/dimse/{findscp} | /patients/count | [Count Patients  from external C-FIND SCP](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/FIND-RS/CountPatientsExternal) |
| GET | /dcm4chee-arc/aets/{aet}/dimse/{findscp} | /studies/count | [Count Studies  from external C-FIND SCP](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/FIND-RS/CountStudiesExternal) |
| GET | /dcm4chee-arc/aets/{aet}/dimse/{findscp} | /series/count | [Count Series  from external C-FIND SCP](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/FIND-RS/CountSeriesExternal) |
| GET | /dcm4chee-arc/aets/{aet}/dimse/{findscp} | /studies/{studyUID}/series/count | [Count Series of Study  from external C-FIND SCP](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/FIND-RS/CountStudySeriesExternal) |
| GET | /dcm4chee-arc/aets/{aet}/dimse/{findscp} | /instances/count | [Count Instances  from external C-FIND SCP](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/FIND-RS/CountInstancesExternal) |
| GET | /dcm4chee-arc/aets/{aet}/dimse/{findscp} | /studies/{studyUID}/instances/count | [Count Instances of Study  from external C-FIND SCP](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/FIND-RS/CountStudyInstancesExternal) |
| GET | /dcm4chee-arc/aets/{aet}/dimse/{findscp} | /studies/{studyUID}/series/{seriesUID}/instances/count | [Count Instances of Series of Study  from external C-FIND SCP](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/FIND-RS/CountStudySeriesInstancesExternal) |

## MOVE

| Method | Service Path | Append URL | Service Name |
| --- | --- | --- | --- |
| POST | /dcm4chee-arc/aets/{aet}/dimse/{movescp} | /studies/{studyUID}/export/dicom:{destination} | [Retrieve Study from external C-MOVE SCP](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/MOVE-RS/RetrieveStudyExternal) |
| POST | /dcm4chee-arc/aets/{aet}/dimse/{movescp} | /studies/{studyUID}/series/{seriesUID}/export/dicom:{destination} | [Retrieve Series from C-MOVE SCP](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/MOVE-RS/RetrieveSeriesExternal) |
| POST | /dcm4chee-arc/aets/{aet}/dimse/{movescp} | /studies/{studyUID}/series/{seriesUID}/instances/{instance}/export/dicom:{destination} | [Retrieve Instance from C-MOVE SCP](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/MOVE-RS/RetrieveInstanceExternal) |
| POST | /dcm4chee-arc/aets/{aet}/dimse/{movescp} | /studies/csv:{studyUIDField}/export/dicom:{destination} | [Retrieve Studies specified in CSV from C-MOVE SCP](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/MOVE-RS/RetrieveStudiesCSV) |
| POST | /dcm4chee-arc/aets/{aet}/dimse/{movescp} | /studies/export/dicom:{destination} | [Query & Retrieve matching Studies from external C-MOVE SCP](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/MOVE-RS/QueryCFindRetrieveMatchingStudies) |
| POST | /dcm4chee-arc/aets/{aet}/dimse/{movescp} | /studies/{studyUID}/series/export/dicom:{destination} | [Query & Retrieve matching Series of Study from external C-MOVE SCP](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/MOVE-RS/QueryCFindRetrieveMatchingSeriesOfStudy) |
| POST | /dcm4chee-arc/aets/{aet}/dimse/{movescp} | /studies/{studyUID}/series/{seriesUID}/instances/export/dicom:{destination} | [Query & Retrieve matching Instances of Series from external C-MOVE SCP](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/MOVE-RS/QueryCFindRetrieveMatchingInstancesOfSeries) |
| POST | /dcm4chee-arc/aets/{aet}/dimse/{movescp}/query:{findscp} | /studies/export/dicom:{destination} | [Query from C-FIND SCP & Retrieve matching Studies from external C-MOVE SCP](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/MOVE-RS/QueryCFindRetrieveMatchingStudies) |
| POST | /dcm4chee-arc/aets/{aet}/dimse/{movescp}/query:{findscp} | /studies/{studyUID}/series/export/dicom:{destination} | [Query from C-FIND SCP & Retrieve matching Series of Study from external C-MOVE SCP](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/MOVE-RS/QueryCFindRetrieveMatchingSeriesOfStudy) |
| POST | /dcm4chee-arc/aets/{aet}/dimse/{movescp}/query:{findscp} | /studies/{studyUID}/series/{seriesUID}/instances/export/dicom:{destination} | [Query from C-FIND SCP & Retrieve matching Instances of Series from external C-MOVE SCP](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/MOVE-RS/QueryCFindRetrieveMatchingInstancesOfSeries) |

## MOVE_MATCHING

| Method | Service Path | Append URL | Service Name |
| --- | --- | --- | --- |
| POST | /dcm4chee-arc/aets/{aet}/dimse/{movescp} | /studies/export/dicom:{destination} | [Query and Retrieve matching Studies from external C-MOVE SCP](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/MOVE-RS/QueryRetrieveMatchingStudies) |
| POST | /dcm4chee-arc/aets/{aet}/dimse/{movescp} | /studies/{studyUID}/series/export/dicom:{destination} | [Query and Retrieve matching Series from external C-MOVE SCP](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/MOVE-RS/QueryRetrieveMatchingSeriesOfStudy) |
| POST | /dcm4chee-arc/aets/{aet}/dimse/{movescp} | /studies/{studyUID}/series/{seriesUID}/instances/export/dicom:{destination} | [Query and Retrieve matching Instances from external C-MOVE SCP](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/MOVE-RS/QueryRetrieveMatchingInstancesOfSeries) |
| POST | /dcm4chee-arc/aets/{aet}/dimse/{movescp}/query:{findscp} | /studies/export/dicom:{destination} | [Query from C-FIND SCP and Retrieve matching Studies from external C-MOVE SCP](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/MOVE-RS/QueryCFindRetrieveMatchingStudies) |
| POST | /dcm4chee-arc/aets/{aet}/dimse/{movescp}/query:{findscp} | /studies/{studyUID}/series/export/dicom:{destination} | [Query from C-FIND SCP and Retrieve matching Series from external C-MOVE SCP](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/MOVE-RS/QueryCFindRetrieveMatchingSeriesOfStudy) |
| POST | /dcm4chee-arc/aets/{aet}/dimse/{movescp}/query:{findscp} | /studies/{studyUID}/series/{seriesUID}/instances/export/dicom:{destination} | [Query from C-FIND SCP and Retrieve matching Instances from external C-MOVE SCP](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/MOVE-RS/QueryCFindRetrieveMatchingInstancesOfSeries) |

## REJECT

| Method | Service Path | Append URL | Service Name |
| --- | --- | --- | --- |
| POST | /dcm4chee-arc/aets/{aet}/dimse/{storescp} | /studies/{studyUID}/reject/{codeValue}^{codeSchemeDesignator} | [Reject Study from external C-STORE SCP](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/IOCM-RS/RejectStudyStoreSCP) |
| POST | /dcm4chee-arc/aets/{aet}/dimse/{storescp} | /studies/{studyUID}/series/{seriesUID}/reject/{codeValue}^{codeSchemeDesignator} | [Reject Series from external C-STORE SCP](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/IOCM-RS/RejectSeriesStoreSCP) |
| POST | /dcm4chee-arc/aets/{aet}/dimse/{storescp} | /studies/{studyUID}/series/{seriesUID}/instances/{instance}/reject/{codeValue}^{codeSchemeDesignator} | [Reject Instance from external C-STORE SCP](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/IOCM-RS/RejectInstanceStoreSCP) |
| POST | /dcm4chee-arc/aets/{aet}/dimse/{storescp}/query:{findscp} | /studies/{studyUID}/reject/{codeValue}^{codeSchemeDesignator} | [Reject Study from external C-STORE SCP](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/IOCM-RS/QueryFindSCPRejectStudyStoreSCP) |
| POST | /dcm4chee-arc/aets/{aet}/dimse/{storescp}/query:{findscp} | /studies/{studyUID}/series/{seriesUID}/reject/{codeValue}^{codeSchemeDesignator} | [Reject Series from external C-STORE SCP](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/IOCM-RS/QueryFindSCPRejectSeriesStoreSCP) |
| POST | /dcm4chee-arc/aets/{aet}/dimse/{storescp}/query:{findscp} | /studies/{studyUID}/series/{seriesUID}/instances/{instance}/reject/{codeValue}^{codeSchemeDesignator} | [Reject Instance from external C-STORE SCP](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/IOCM-RS/QueryFindSCPRejectInstanceStoreSCP) |

## PAM

| Method | Service Path | Append URL | Service Name |
| --- | --- | --- | --- |
| POST | /dcm4chee-arc/hl7apps/{hl7AppNameWithFacility}/hl7/{extHl7AppNameWithFacility} | /patients | [Create Patient external](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/PAM-RS/CreatePatientExternal) |
| PUT | /dcm4chee-arc/hl7apps/{hl7AppNameWithFacility}/hl7/{extHl7AppNameWithFacility} | /patients/{patientID} | [Update, Merge or Change Patient ID in external archive](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/PAM-RS/UpdatePatientExternal) |
| PUT | /dcm4chee-arc/hl7apps/{hl7AppNameWithFacility}/hl7/{extHl7AppNameWithFacility} | /patients | [Update Patient in external archive - Legacy](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/PAM-RS/UpdatePatientExternalLegacy) |
| POST | /dcm4chee-arc/hl7apps/{hl7AppNameWithFacility}/hl7/{extHl7AppNameWithFacility} | /patients/{priorPatientID}/merge | [Merge Patients in external archive - Legacy](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/PAM-RS/MergePatientExternalLegacy) |
| POST | /dcm4chee-arc/hl7apps/{hl7AppNameWithFacility}/hl7/{extHl7AppNameWithFacility} | /patients/{priorPatientID}/changeid | [Change PatientID in external archive - Legacy](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/PAM-RS/ChangePatientIDExternalLegacy) |

## DCM4CHEE_ARC_AET

### Patient Management Services

| Method | Service Path | Append URL | Service Name |
| --- | --- | --- | --- |
| POST | /dcm4chee-arc/aets/{aet}/rs | /patients | [Create Patient](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/PAM-RS/CreatePatient) |
| PUT | /dcm4chee-arc/aets/{aet}/rs | /patients/{priorPatientID} | [Update, Merge or Change Patient ID](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/PAM-RS/UpdatePatient) |
| POST | /dcm4chee-arc/aets/{aet}/rs | /patients/{patientID}/merge | [Merge Patients](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/PAM-RS/MergePatients) |
| POST | /dcm4chee-arc/aets/{aet}/rs | /patients/{priorPatientID}/merge/{patientID} | [Merge Patients](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/PAM-RS/MergePatient) |
| POST | /dcm4chee-arc/aets/{aet}/rs | /patients/{priorPatientID}/changeid/{patientID} | [Change Patient ID](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/PAM-RS/ChangePatientID) |
| DELETE | /dcm4chee-arc/aets/{aet}/rs | /patients/{patientID} | [Delete Patient Permanently](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/PAM-RS/DeletePatient) |
| POST | /dcm4chee-arc/aets/{aet}/rs | /patients/issuer/{issuer} | [Supplement Issuer of Patient ID](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/PAM-RS/SupplementIssuerOfPatientID) |
| POST | /dcm4chee-arc/aets/{aet}/rs | /patients/charset/{charset} | [Update Character Set of Patient Attributes](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/PAM-RS/UpdateCharsetOfPatientAttributes) |
| POST | /dcm4chee-arc/aets/{aet}/rs | /patients/{patientID}/unmerge | [Unmerge Patient](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/PAM-RS/UnmergePatient) |
| POST | /dcm4chee-arc/aets/{aet}/rs | /patients/{patientID}/pdq/{PDQServiceID} | [Update Patient Demographics](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/PDQ-RS/updatePatientDemographics) |

### Study Management Services

| Method | Service Path | Append URL | Service Name |
| --- | --- | --- | --- |
| GET | /dcm4chee-arc/aets/{aet}/rs | /studies/size | [Size of Studies](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/STAT-RS/SizeOfStudies) |
| PUT | /dcm4chee-arc/aets/{aet}/rs | /studies/{studyUID} | [Update Study](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/IOCM-RS/UpdateStudy) |
| PUT | /dcm4chee-arc/aets/{aet}/rs | /studies/{studyUID}/series/{seriesUID} | [Update Series](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/IOCM-RS/UpdateSeries) |
| POST | /dcm4chee-arc/aets/{aet}/rs | /studies/access/{accessControlID} | [Update Study Access Control ID of matching Studies](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/ACCESS-RS/UpdateStudyAccessControlIDOfMatchingStudies) |
| PUT | /dcm4chee-arc/aets/{aet}/rs | /studies/{studyUID}/access/{accessControlID} | [Update Study Access Control ID](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/ACCESS-RS/UpdateStudyAccessControlID) |
| POST | /dcm4chee-arc/aets/{aet}/rs | /instances/storage/{storageID} | [Import Instances](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/IMPORT-RS/ImportInstances) |

### Modality Worklist specific services for Local / External archive

| Method | Service Path | Append URL | Service Name |
| --- | --- | --- | --- |
| POST | /dcm4chee-arc/aets/{aet}/rs | /mwlitems | [Create/Update Scheduled Procedure Step](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/MWL-RS/CreateUpdateSPS) |
| DELETE | /dcm4chee-arc/aets/{aet}/rs | /mwlitems/{studyUID}/{spsID} | [Delete Scheduled Procedure Step](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/MWL-RS/DeleteSPS) |
| POST | /dcm4chee-arc/aets/{aet}/rs | /mwlitems/{studyUID}/{spsID}/status/{status} | [Change Status of Scheduled Procedure Step](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/MWL-RS/ChangeStatusSPS) |
| POST | /dcm4chee-arc/aets/{aet}/rs | /mwlitems/status/{status} | [Change Status of matching Scheduled Procedure Steps](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/MWL-RS/ChangeStatusMatchingSPS) |
| GET | /dcm4chee-arc/aets/{aet}/dimse/{mwlscp} | /mwlitems | [Search for Scheduled Procedure Steps on external MWL SCP](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/MWL-RS/SearchForSPSonMWLSCP) |
| GET | /dcm4chee-arc/aets/{aet}/dimse/{mwlscp} | /mwlitems/count | [Count Scheduled Procedure Steps on external MWL SCP](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/MWL-RS/CountSPSonMWLSCP) |
| POST | /dcm4chee-arc/aets/{aet}/dimse/{mwlscp} | /mwlitems/import/{destination} | [Import matching Scheduled Procedure Steps from external MWL SCP](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/MWL-RS/ImportMatchingSPS) |

### Create Unified Procedure Steps for matching entities in external archive

| Method | Service Path | Append URL | Service Name |
| --- | --- | --- | --- |
| POST | /dcm4chee-arc/aets/{aet}/dimse/{movescp} | /studies/workitems | [Create Workitems for external matching Studies](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/UPS-DIMSE-RS/CreateWorkitemsForExternalMatchingStudies) |
| POST | /dcm4chee-arc/aets/{aet}/dimse/{movescp} | /studies/{studyUID}/series/workitems | [Create Workitems for external matching Series of Study](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/UPS-DIMSE-RS/CreateWorkitemForExternalMatchingSeries) |
| POST | /dcm4chee-arc/aets/{aet}/dimse/{movescp} | /studies/{studyUID}/series/{seriesUID}/instances/workitems | [Create Workitems for external matching Instances of Series](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/UPS-DIMSE-RS/CreateWorkitemForExternalMatchingInstancesOfSeries) |
| POST | /dcm4chee-arc/aets/{aet}/dimse/{movescp} | /studies/csv:{studyUIDField}/workitems/{upsTemplateUID} | [Create Workitems for external Studies specified in CSV](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/UPS-DIMSE-RS/CreateWorkitemsExternalStudiesCSV) |
| POST | /dcm4chee-arc/aets/{aet}/dimse/{movescp}/query:{findscp} | /studies/workitems | [Create Workitems for external matching Studies queries from C-FIND SCP](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/UPS-DIMSE-RS/CreateWorkitemsForExternalMatchingStudies2) |
| POST | /dcm4chee-arc/aets/{aet}/dimse/{movescp}/query:{findscp} | /studies/{studyUID}/series/workitems | [Create Workitems for external matching Series of Study queries from C-FIND SCP](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/UPS-DIMSE-RS/CreateWorkitemForExternalMatchingSeriesOfStudy2) |
| POST | /dcm4chee-arc/aets/{aet}/dimse/{movescp}/query:{findscp} | /studies/{studyUID}/series/{seriesUID}/instances/workitems | [Create Workitems for external matching Instances of Series queries from C-FIND SCP](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/UPS-DIMSE-RS/CreateWorkitemForExternalMatchingInstancesOfSeries2) |

### Export entities from Local Archive

| Method | Service Path | Append URL | Service Name |
| --- | --- | --- | --- |
| POST | /dcm4chee-arc/aets/{aet}/rs | /studies/{studyUID}/export/{exporterID} | [Export Study](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/EXPORT-RS/exportStudy) |
| POST | /dcm4chee-arc/aets/{aet}/rs | /studies/{studyUID}/series/{seriesUID}/export/{exporterID} | [Export Series](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/EXPORT-RS/exportSeries) |
| POST | /dcm4chee-arc/aets/{aet}/rs | /studies/{studyUID}/series/{seriesUID}/instances/{instance}/export/{exporterID} | [Export Instance](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/EXPORT-RS/exportInstance) |
| POST | /dcm4chee-arc/aets/{aet}/rs | /studies/csv:{studyUIDField}/export/{exporterID} | [Export Studies specified in CSV](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/EXPORT-RS/ExportStudiesCSV) |
| POST | /dcm4chee-arc/aets/{aet}/rs | /studies/csv:{studyUIDField}/series/csv:{seriesUIDField}/export/{exporterID} | [Export Series specified in CSV](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/EXPORT-RS/ExportSeriesCSV) |
| POST | /dcm4chee-arc/aets/{aet}/rs | /studies/export/{exporterID} | [Export matching Studies](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/EXPORT-RS/exportMatchingStudies) |
| POST | /dcm4chee-arc/aets/{aet}/rs | /series/export/{exporterID} | [Export matching Series](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/EXPORT-RS/exportMatchingSeries) |
| POST | /dcm4chee-arc/aets/{aet}/rs | /instances/export/{exporterID} | [Export matching Instances](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/EXPORT-RS/exportMatchingInstances) |
| POST | /dcm4chee-arc/aets/{aet}/rs | /studies/{studyUID}/series/export/{exporterID} | [Export matching Series of Study](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/EXPORT-RS/exportMatchingSeriesOfStudy) |
| POST | /dcm4chee-arc/aets/{aet}/rs | /studies/{studyUID}/instances/export/{exporterID} | [Export matching Instances of Study](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/EXPORT-RS/exportMatchingInstancesOfStudy) |
| POST | /dcm4chee-arc/aets/{aet}/rs | /studies/{studyUID}/series/{seriesUID}/instances/export/{exporterID} | [Export matching Instances of Series](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/EXPORT-RS/exportMatchingInstancesOfSeries) |

### Storage Verification of entities in Local Archive

| Method | Service Path | Append URL | Service Name |
| --- | --- | --- | --- |
| POST | /dcm4chee-arc/aets/{aet}/rs | /studies/stgver | [Schedule Storage Verification of matching studies](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/STGVER-RS/ScheduleStorageVerificationOfStudies) |
| POST | /dcm4chee-arc/aets/{aet}/rs | /series/stgver | [Schedule Storage Verification of matching series](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/STGVER-RS/ScheduleStorageVerificationOfSeries) |
| POST | /dcm4chee-arc/aets/{aet}/rs | /instances/stgver | [Schedule Storage Verification of matching instances](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/STGVER-RS/ScheduleStorageVerificationOfInstances) |
| POST | /dcm4chee-arc/aets/{aet}/rs | /studies/{studyUID}/series/stgver | [Schedule Storage Verification of matching series of study](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/STGVER-RS/ScheduleStorageVerificationOfSeriesOfStudy) |
| POST | /dcm4chee-arc/aets/{aet}/rs | /studies/{studyUID}/instances/stgver | [Schedule Storage Verification of matching instances of study](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/STGVER-RS/ScheduleStorageVerificationOfInstancesOfStudy) |
| POST | /dcm4chee-arc/aets/{aet}/rs | /studies/{studyUID}/series/{seriesUID}/instances/stgver | [Schedule Storage Verification of matching instances of series](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/STGVER-RS/ScheduleStorageVerificationOfInstancesOfSeries) |
| POST | /dcm4chee-arc/aets/{aet}/rs | /studies/{studyUID}/stgver | [Verify Storage of study](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/STGVER-RS/VerifyStorageOfStudy) |
| POST | /dcm4chee-arc/aets/{aet}/rs | /studies/{studyUID}/series/{seriesUID}/stgver | [Verify Storage of series](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/STGVER-RS/VerifyStorageOfSeries) |
| POST | /dcm4chee-arc/aets/{aet}/rs | /studies/{studyUID}/series/{seriesUID}/instances/{instance}/stgver | [Verify Storage of instance](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/STGVER-RS/VerifyStorageOfInstance) |

### Reject entities from Local / External Archive

| Method | Service Path | Append URL | Service Name |
| --- | --- | --- | --- |
| POST | /dcm4chee-arc/aets/{aet}/rs | /studies/reject/{codeValue}^{codeSchemeDesignator} | [Reject matching Studies](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/IOCM-RS/rejectMatchingStudies) |
| POST | /dcm4chee-arc/aets/{aet}/rs | /series/reject/{codeValue}^{codeSchemeDesignator} | [Reject matching Series](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/IOCM-RS/rejectMatchingSeries) |
| POST | /dcm4chee-arc/aets/{aet}/rs | /instances/reject/{codeValue}^{codeSchemeDesignator} | [Reject matching Instances](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/IOCM-RS/rejectMatchingInstances) |
| POST | /dcm4chee-arc/aets/{aet}/rs | /studies/{studyUID}/series/reject/{codeValue}^{codeSchemeDesignator} | [Reject matching Series of Study](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/IOCM-RS/rejectMatchingSeriesOfStudy) |
| POST | /dcm4chee-arc/aets/{aet}/rs | /studies/{studyUID}/instances/reject/{codeValue}^{codeSchemeDesignator} | [Reject matching Instances of Study](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/IOCM-RS/rejectMatchingInstancesOfStudy) |
| POST | /dcm4chee-arc/aets/{aet}/rs | /studies/{studyUID}/series/{seriesUID}/instances/reject/{codeValue}^{codeSchemeDesignator} | [Reject matching Instances of Series](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/IOCM-RS/rejectMatchingInstancesOfSeries) |
| POST | /dcm4chee-arc/aets/{aet}/rs | /studies/csv:{studyUIDField}/reject/{codeValue}^{codeSchemeDesignator} | [Reject Studies specified in CSV](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/IOCM-RS/RejectStudiesCSV) |
| POST | /dcm4chee-arc/aets/{aet}/rs | /studies/csv:{studyUIDField}/series/csv:{seriesUIDField}/reject/{codeValue}^{codeSchemeDesignator} | [Reject Series specified in CSV](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/IOCM-RS/RejectSeriesCSV) |
| POST | /dcm4chee-arc/aets/{aet}/rs | /studies/{studyUID}/reject/{codeValue}^{codeSchemeDesignator} | [Reject Study](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/IOCM-RS/RejectStudy) |
| POST | /dcm4chee-arc/aets/{aet}/rs | /studies/{studyUID}/series/{seriesUID}/reject/{codeValue}^{codeSchemeDesignator} | [Reject Series](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/IOCM-RS/RejectSeries) |
| POST | /dcm4chee-arc/aets/{aet}/rs | /studies/{studyUID}/series/{seriesUID}/instances/{instance}/reject/{codeValue}^{codeSchemeDesignator} | [Reject Instance](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/IOCM-RS/RejectInstance) |

### Other Imaging Object Change Management (IOCM) Services

| Method | Service Path | Append URL | Service Name |
| --- | --- | --- | --- |
| POST | /dcm4chee-arc/aets/{aet}/rs | /studies/{studyUID}/copy | [Copy Instances to Study](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/IOCM-RS/CopyInstances) |
| POST | /dcm4chee-arc/aets/{aet}/rs | /studies/{studyUID}/move/{CodeValue}^{CodingSchemeDesignator} | [Move Instances to Study](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/IOCM-RS/MoveInstances) |
| POST | /dcm4chee-arc/aets/{aet}/rs | /mwlitems/{studyUID}/{spsID}/move/{CodeValue}^{CodingSchemeDesignator} | [Link Instances with MWL Entry](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/IOCM-RS/LinkInstancesWithMWLEntry) |
| DELETE | /dcm4chee-arc/aets/{aet}/rs | /studies/{studyUID} | [Delete Study Permanently](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/IOCM-RS/DeleteStudy) |
| POST | /dcm4chee-arc/aets/{aet}/rs | /expire/series | [Apply Retention Policy](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/IOCM-RS/applyRetentionPolicy) |
| POST | /dcm4chee-arc/aets/{aet}/rs | /studies/{studyUID}/patient | [Move Study to Patient](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/IOCM-RS/MoveStudyToPatient) |
| POST | /dcm4chee-arc/aets/{aet}/rs | /studies/{studyUID}/reimport | [Re-import Study](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/IOCM-RS/ReimportStudy) |
| PUT | /dcm4chee-arc/aets/{aet}/rs | /studies/{studyUID}/request | [Update Request Attributes of all Series of Study](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/IOCM-RS/UpdateRequestAttributesOfStudy) |
| PUT | /dcm4chee-arc/aets/{aet}/rs | /studies/{studyUID}/series/{seriesUID}/request | [Update Request Attributes of Series](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/IOCM-RS/UpdateRequestAttributesOfSeries) |
| PUT | /dcm4chee-arc/aets/{aet}/rs | /studies/{studyUID}/expire/{expirationDate} | [Update Study Expiration Date](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/IOCM-RS/UpdateStudyExpirationDate) |
| PUT | /dcm4chee-arc/aets/{aet}/rs | /studies/{studyUID}/series/{seriesUID}/expire/{expirationDate} | [Update Series Expiration Date](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/IOCM-RS/UpdateSeriesExpirationDate) |

### Schedule Instance Availability Notification (IAN) of entities to external IANSCP

| Method | Service Path | Append URL | Service Name |
| --- | --- | --- | --- |
| POST | /dcm4chee-arc/aets/{aet}/rs | /studies/ian/{ianscp} | [Schedule IAN of matching studies to external IANSCP](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/IAN-RS/ScheduleInstanceAvailabilityNotificationOfMatchingStudiesExternal) |
| POST | /dcm4chee-arc/aets/{aet}/rs | /series/ian/{ianscp} | [Schedule IAN of matching series to external IANSCP](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/IAN-RS/ScheduleInstanceAvailabilityNotificationOfMatchingSeriesExternal) |
| POST | /dcm4chee-arc/aets/{aet}/rs | /instances/ian/{ianscp} | [Schedule IAN of matching instances to external IANSCP](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/IAN-RS/ScheduleInstanceAvailabilityNotificationOfMatchingInstancesExternal) |
| POST | /dcm4chee-arc/aets/{aet}/rs | /studies/{studyUID}/series/ian/{ianscp} | [Schedule IAN of matching series of study to external IANSCP](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/IAN-RS/ScheduleInstanceAvailabilityNotificationOfMatchingSeriesOfStudyExternal) |
| POST | /dcm4chee-arc/aets/{aet}/rs | /studies/{studyUID}/instances/ian/{ianscp} | [Schedule IAN of matching instances of study to external IANSCP](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/IAN-RS/ScheduleInstanceAvailabilityNotificationOfMatchingInstancesOfStudyExternal) |
| POST | /dcm4chee-arc/aets/{aet}/rs | /studies/{studyUID}/series/{seriesUID}/instances/ian/{ianscp} | [Schedule IAN of matching instances of series to external IANSCP](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/IAN-RS/ScheduleInstanceAvailabilityNotificationOfMatchingInstancesOfSeriesExternal) |
| POST | /dcm4chee-arc/aets/{aet}/rs | /studies/{studyUID}/ian/dicom:{ianscp} | [Send IAN of study to external IANSCP](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/IAN-RS/SendInstanceAvailabilityNotificationOfStudyExternal) |
| POST | /dcm4chee-arc/aets/{aet}/rs | /studies/{studyUID}/series/{seriesUID}/ian/dicom:{ianscp} | [Send IAN of series to external IANSCP](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/IAN-RS/SendInstanceAvailabilityNotificationOfSeriesExternal) |
| POST | /dcm4chee-arc/aets/{aet}/rs | /studies/{studyUID}/series/{seriesUID}/instances/{instance}/ian/dicom:{ianscp} | [Send IAN of instance to external IANSCP](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/IAN-RS/SendInstanceAvailabilityNotificationOfInstanceExternal) |

### Schedule Storage Commitment of entities to external Storage Commitment SCP

| Method | Service Path | Append URL | Service Name |
| --- | --- | --- | --- |
| POST | /dcm4chee-arc/aets/{aet}/rs | /studies/{studyUID}/stgcmt/dicom:{stgCmtSCP} | [Request Storage Commitment of Study from external Storage Commitment SCP](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/STGCMT-RS/RequestStorageCommitmentOfStudyExternal) |
| POST | /dcm4chee-arc/aets/{aet}/rs | /studies/{studyUID}/series/{seriesUID}/stgcmt/dicom:{stgCmtSCP} | [Request Storage Commitment of Series from external Storage Commitment SCP](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/STGCMT-RS/RequestStorageCommitmentOfSeriesExternal) |
| POST | /dcm4chee-arc/aets/{aet}/rs | /studies/{studyUID}/series/{seriesUID}/instances/{instance}/stgcmt/dicom:{stgCmtSCP} | [Request Storage Commitment of Instance from external Storage Commitment SCP](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/STGCMT-RS/RequestStorageCommitmentOfInstanceExternal) |
| POST | /dcm4chee-arc/aets/{aet}/rs | /studies/stgcmt/{stgCmtSCP} | [Schedule Storage Commitment of matching studies from external Storage Commitment SCP](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/STGCMT-RS/ScheduleStorageCommitmentOfMatchingStudiesExternal) |
| POST | /dcm4chee-arc/aets/{aet}/rs | /series/stgcmt/{stgCmtSCP} | [Schedule Storage Commitment of matching series from external Storage Commitment SCP](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/STGCMT-RS/ScheduleStorageCommitmentOfMatchingSeriesExternal) |
| POST | /dcm4chee-arc/aets/{aet}/rs | /instances/stgcmt/{stgCmtSCP} | [Schedule Storage Commitment of matching instances from external Storage Commitment SCP](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/STGCMT-RS/ScheduleStorageCommitmentOfMatchingInstancesExternal) |
| POST | /dcm4chee-arc/aets/{aet}/rs | /studies/{studyUID}/series/stgcmt/{stgCmtSCP} | [Schedule Storage Commitment of matching series of study from external Storage Commitment SCP](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/STGCMT-RS/ScheduleStorageCommitmentOfMatchingSeriesOfStudyExternal) |
| POST | /dcm4chee-arc/aets/{aet}/rs | /studies/{studyUID}/instances/stgcmt/{stgCmtSCP} | [Schedule Storage Commitment of matching instances of study from external Storage Commitment SCP](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/STGCMT-RS/ScheduleStorageCommitmentOfMatchingInstancesOfStudyExternal) |
| POST | /dcm4chee-arc/aets/{aet}/rs | /studies/{studyUID}/series/{seriesUID}/instances/stgcmt/{stgCmtSCP} | [Schedule Storage Commitment of matching instances of series from external Storage Commitment SCP](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/STGCMT-RS/ScheduleStorageCommitmentOfMatchingInstancesOfSeriesExternal) |

## DCM4CHEE_ARC_AET_DIFF

| Method | Service Path | Append URL | Service Name |
| --- | --- | --- | --- |
| GET | /dcm4chee-arc/aets/{aet}/dimse/{findSCP}/diff/{secondaryFindSCP} | /studies | [Compare Studies](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/DIFF-RS/CompareStudies) |
| GET | /dcm4chee-arc/aets/{aet}/dimse/{findSCP}/diff/{secondaryFindSCP} | /studies/count | [Compare Studies Count](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/DIFF-RS/CompareStudiesCount) |
| POST | /dcm4chee-arc/aets/{aet}/dimse/{findSCP}/diff/{secondaryFindSCP} | /studies/csv:{studyUIDField} | [Compare Studies specified in CSV](https://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/DIFF-RS/CompareStudiesCSV) |
