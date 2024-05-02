# Under Construction .... to validate

# Get token
## Create a new client call "curl"
![image](https://github.com/dcm4che/dcm4chee-arc-light/assets/32879391/d5bdc24c-365c-4302-8c96-4d27d4f782f3)

## Allow Client authentication
![image](https://github.com/dcm4che/dcm4chee-arc-light/assets/32879391/e3d1efcc-6b1f-424f-8b56-4a9c497c869a)

## Copy the client secret
![image](https://github.com/dcm4che/dcm4chee-arc-light/assets/32879391/4b285503-2eb1-4fdf-b21b-00d480ab32c5)

# Test request to post in Postman
![image](https://github.com/dcm4che/dcm4chee-arc-light/assets/32879391/456b8cde-6ff3-4357-9d2a-57983351cc17)
![image](https://github.com/dcm4che/dcm4chee-arc-light/assets/32879391/5dcf12a6-2733-4048-9135-bf251ebe1be3)

## Conclusion
***We have got an acces token***
{myToken}

## Acces rs service to download of the zipped study, 
The following link :
{host}/dcm4chee-arc/aets/DCM4CHEE/rs/studies/{StudyInstanceUID}??accept=application/zip;transfer-syntax=*&access_token={myToken}

