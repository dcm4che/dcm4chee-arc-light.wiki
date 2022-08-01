## Overview

[PDQ service descriptor](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/pdqService.html) configuration 
intended for verification of patients of archive with an external archive or with an external patient demographics query 
provider. 

Patient Verification using PDQ service descriptor can be executed as : 
- [Scheduler triggered](Patient-Verification-against-external-Patient-Demographics-Provider) 
- [User triggered Query](http://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/PDQ-RS/queryPatientDemographics)
- [User triggered Update](http://petstore.swagger.io/index.html?url=https://dcm4che.github.io/dcm4chee-arc-light/swagger/openapi.json#/PDQ-RS/updatePatientDemographics)

using either 
- [[DICOM PDQ Service]]
- [[HL7 PDQ Service]]
- [[FHIR HL7 PDQ Service]]