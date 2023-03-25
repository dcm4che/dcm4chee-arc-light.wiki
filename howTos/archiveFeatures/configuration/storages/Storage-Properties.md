- [Overview](#overview)
- [Storage Properties Configurations based on Storage Type](#storage-properties-configurations-based-on-storage-type)
  * [Filesystem Storage](#filesystem-storage)
  * [Cloud Storage](#cloud-storage)
  * [S3 Storage](#s3-storage)
  * [EMC-ECS S3 Storage](#emc-ecs-s3-storage)
  * [Amazon S3 Storage](#amazon-s3-storage)

## Overview

Any storage configured in archive requires certain basic storage specific properties to be configured for it. As storages 
can be of different types (eg. filesystem, S3), corresponding storage properties configuration is required for each 
specific storage.

## Storage Properties Configurations based on Storage Type

### Filesystem Storage

This is the most commonly used type of storage system used in archive's default configuration used for storing DICOM objects. 

| Properties | Default | Possible values | Notes |
| --- | --- | --- | --- |
| `pathFormat` | `{now,date,yyyy/MM/dd}`<br>`/{0020000D,hash}`<br>`/{0020000E,hash}`<br>`/{00080018,hash}` | | DICOM files stored to current date location grouped per study / series. <br>Hashed values of Study / Series / SOP UIDs used for folders / DICOM objects. |
| `checkMountFile` | `NO_MOUNT` | | Applicable mainly for NFS / External file systems, wherein the user needs to first create file with specified name (`NO_MOUNT`) on the NFS / External file system before the file system is mounted. <br><br>`NO_MOUNT` is just a pre-configured value, user may choose to use any other value, but only has to ensure that configured value matches with the file name created on the mount. <br><br>Used by the archive for each DICOM object storage (write operation) to check if the mount exists before writing out. |
| `fileOpenOption` | `CREATE_NEW` | [Standard Open Options](https://docs.oracle.com/javase/7/docs/api/java/nio/file/StandardOpenOption.html) | Specified default applied in absence of configuration. |
| `altCreateDirectories` | | `true` | By default, creates a directory by creating all nonexistent parent directories first. <br><br>If set to `true`, creates a new directory by checking for the existence of the file. Optionally, uses list of file attributes to set atomically when creating the new directory. |
| `retryCreateDirectories` | `0` |  | No. of times the creation of directories is retried. |
| `onFileExists` | | `NOOP` <br><br>`FAILURE` | `NOOP` : does not store the object to the Storage, but adds a reference to the existing file for the instance in the database. <br><br>`FAILURE` : storage fails with `FileAlreadyExistsException` <br><br>On no configuration of `onFileExists` property, creates random 8 hex-digits file name, preserving the previous behavior. <br>Available since 5.29.3 |
| `archiver` | | `tar` | Creates TAR objects of the (Study, Series) entity for writing to a different Storage system and insert corresponding Location records in the DB referring the individual objects in the TAR on that Storage system - used in Storage Exporter. <br>Available since 5.29.3 |

**Notes for _pathFormat_ Alternatives**

File system storage may also be used : 
- To store instance metadata used by 3rd party systems for post-processing workflows or .
  ````
  pathFormat={0020000D}-{0020000E}.json
  ```` 
- [Prefetch WADO objects](https://github.com/dcm4che/dcm4chee-arc-light/wiki/Pre-fetch-of-WADO-objects) on an intermediary 
  cache server to be used by workstations
  ````
  pathFormat={0020000D}/{0020000E}/{00080018}/{00081160}.jpeg 
  ```` 
### Cloud Storage

[Storage URI](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/storage.html#dcmURI): `jclouds:<endpoint>`

Replace `<endpoint>` above with URL corresponding to your cloud storage settings.

| Properties | Configurable Values | Notes |
| --- | --- | --- |
| `identity` | Configure `access-key` of your S3 storage | |
| `credential` | Configure `secret-key` of your S3 storage | |
| `container` | Configure `bucket-name` of your S3 storage | |
| `containerExists` | `true`<br>`false` | optional, default: `false` |
| `jclouds.trust-all-certs` | `true`<br>`false` | optional, tested: `true` |
| `jclouds.relax-hostname` | `true`<br>`false` | optional, tested: `true` |
| `jclouds.strip-expect-header` | `true`<br>`false` | optional, tested: `true` |
| `streamingUpload` | `true`<br>`false` | optional, default: `false` <br>indicates if the cloud storage backend supports streaming and if it shall be used. |
| `maxPartSize` | | default: `5G`. <br>If `streamingUpload` is not supported, maximum object size (`Content-Length`) that can be uploaded in single-part / multi-part payload. |
| `synchronizeUpload` | `true`<br>`false` | optional, default: `false` <br>Synchronize uploads on S3. |

### S3 Storage

[Storage URI](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/storage.html#dcmURI): `jclouds:s3:<endpoint>`

Replace `<endpoint>` above with URL corresponding to your [S3 storage](https://github.com/dcm4che/dcm4chee-arc-light/wiki/S3-Storage) settings.

| Properties | Configurable Values | Notes |
| --- | --- | --- |
| `identity` | Configure `access-key` of your S3 storage | |
| `credential` | Configure `secret-key` of your S3 storage | |
| `container` | Configure `bucket-name` of your S3 storage | |
| `containerExists` | `true`<br>`false` | optional, default: `false` |
| `jclouds.trust-all-certs` | `true`<br>`false` | optional, tested: `true` |
| `jclouds.relax-hostname` | `true`<br>`false` | optional, tested: `true` |
| `jclouds.s3.virtual-host-buckets` | `true`<br>`false` | optional, tested: `false` |
| `jclouds.strip-expect-header` | `true`<br>`false` | optional, tested: `true` |
| `streamingUpload` | `true`<br>`false` | optional, default: `false` <br>indicates if the cloud storage backend supports streaming and if it shall be used. |
| `synchronizeUpload` | `true`<br>`false` | optional, default: `false` <br>Synchronize uploads on S3. |

### EMC-ECS S3 Storage

[Storage URI](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/storage.html#dcmURI): `emc-ecs-s3:<endpoint>`

Replace `<endpoint>` above with URL corresponding to your EMC-ECS S3 storage's settings.

| Properties | Configurable Values | Notes |
| --- | --- | --- |
| `identity` | Configure `access-key` of your EMC-ECS S3 storage | |
| `credential` | Configure `secret-key` of your EMC-ECS S3 storage | |
| `container` | Configure `bucket-name` of your EMC-ECS S3 storage | |
| `containerExists` | `true`<br>`false` | optional, default: `false` |
| `streamingUpload` | `true`<br>`false` | optional, default: `false` <br>indicates if the cloud storage backend supports streaming and if it shall be used. |
| `emc-ecs-s3.URLConnectionClientHandler` | `true`<br>`false` | optional, default: `false` |

### Amazon S3 Storage

[Storage URI](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/storage.html#dcmURI): `jclouds:aws-s3:https://<bucket-name>.s3.<aws-s3-bucket-location>.amazonaws.com`

Replace `<bucket-name>` and `<aws-s3-bucket-location>` in the above URL with values corresponding to your [Amazon S3 storage](https://github.com/dcm4che/dcm4chee-arc-light/wiki/Amazon-S3-Storage) settings.

| Properties | Configurable Values | Notes |
| --- | --- | --- |
| `identity` | Configure `access-key` of your Amazon AWS S3 storage | |
| `credential` | Configure `secret-key` of your Amazon AWS S3 storage | |
| `container` | Configure `bucket-name` of your Amazon AWS S3 storage | |
| `containerExists` | `true`<br>`false` | optional, default: `false`, tested: `true` |
| `jclouds.s3.virtual-host-buckets` | `true`<br>`false` | optional, tested: `true` |
| `jclouds.trust-all-certs` | `true`<br>`false` | optional, tested: `true` |
| `jclouds.relax-hostname` | `true`<br>`false` | optional, tested: `true` |
| `jclouds.s3.virtual-host-buckets` | `true`<br>`false` | optional, tested: `true` |
| `jclouds.strip-expect-header` | `true`<br>`false` | optional, tested: `true` |
| `streamingUpload` | `true`<br>`false` | optional, default: `false` <br>indicates if the cloud storage backend supports streaming and if it shall be used. |

