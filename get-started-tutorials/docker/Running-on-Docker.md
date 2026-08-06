For older releases go [here](https://github.com/dcm4che/dcm4chee-arc-light/wiki/Running-on-Docker-older-releases)

## Docker images
| Repository                                                                        | Tag(s)                                                                           | Description                                                                                                          |
|-----------------------------------------------------------------------------------|----------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------|
| [dcm4che/slapd-dcm4chee](https://hub.docker.com/r/dcm4che/slapd-dcm4chee)         | `2.6.13-35.0`                                                                    | OpenLDAP server (slapd) with schemas and default configuration for dcm4che Archive 5                                 |
| [dcm4che/postgres-dcm4chee](https://hub.docker.com/r/dcm4che/postgres-dcm4chee)   | `18.3-35`, `17.9-35`, `16.13-35`, `15.17-35`, `14.22-35`, `13.23-35`, `12.22-35` | PostgreSQL 18/17/16/15/14/13/12 for dcm4che Archive 5                                                                |
| [dcm4che/dcm4chee-arc-psql](https://hub.docker.com/r/dcm4che/dcm4chee-arc-psql)   | `5.35.0`, `5.35.0-secure`, `5.35.0-secure-ui`                                    | Wildfly EE 10 41.0.0 with deployed dcm4che Archive 5 for use with PostgreSQL as DB                                   |
| [dcm4che/keycloak](https://hub.docker.com/r/dcm4che/keycloak)                     | `26.0.6`                                                                         | Keycloak 26.0.6                                                                                                      |
| [dcm4che/oauth2-proxy](https://hub.docker.com/r/dcm4che/oauth2-proxy)             | `7.7.1`                                                                          | OAuth2 Proxy 7.7.1 for securing access to System and Audit Logs via [Kibana](https://www.elastic.co/products/kibana) |
| [dcm4che/logstash-dcm4chee](https://hub.docker.com/r/dcm4che/logstash-dcm4chee)   | `8.15.1-18`                                                                      | Logstash 8.15.1 for dcm4che Archive 5.x                                                                              |
| [dcm4che/rm-wildfly-logs](https://github.com/dcm4che-dockerfiles/rm-wildfly-logs) | `1.0.1`                                                                          | Provide cron service for daily deletion of WildFly Server log files                                                  |
| [dcm4che/dcm4che-tools](https://github.com/dcm4che-dockerfiles/dcm4che-tools)     | `5.35.0`                                                                         | dcm4che Library and Tools                                                                                            |

##### Notes:
1. `dcm4che/slapd-dcm4chee` tag is of the form `X.X.X-Y.Y` where `X.X.X` is the version of the included
OpenLDAP server (slapd) and `Y.Y` the minor and patch version number of the included schemas and default configuration,
which have to match with the version of the used Archive docker image.

2. `dcm4che/postgres-dcm4chee` tag is of the form `X.X-Y` where `X.X` is the version of the included PostgreSQL and
`Y` the minor version number of the Archive docker image which match with the initialized database schema by this
PostgreSQL docker image.

## Docker Installation

Docker’s installation method differs based on one's platforms. Review
[Docker’s Installation](https://docs.docker.com/installation/#installation) guides for one's respective platform.

If you want to distribute the individual archive services provided by above Docker images over several hosts,
you have to install Docker on each of the hosts.

## [[Run minimum set of archive services on a single host]]
## [[Run secured archive services on a single host]]
## [[Run secured archive services and Elastic Stack on a single host]]
## [[Distribute secured archive services and Elastic Stack over several hosts without Docker Swarm]]
## [[Distribute secured archive services and Elastic Stack over several hosts using Docker Swarm]]
## Web Service URLs
- Archive UI: `http://<docker-host>:8080/dcm4chee-arc/ui2` - if secured, login with

  Name | Password | Role(s)
  --- | --- | --- 
  `root` | `changeit` | `auth`<br/> `root`<br/> `auditlog`<br/> `ADMINISTRATOR`<br/> all roles specified by client `realm-management`
  `admin` | `changeit` | `auth`<br/> `admin`
  `user` | `changeit`| `auth`<br/> `user`
- Wildfly Administration Console: `http://<docker-host>:9990`, login with Username: `root`, Password: `changeit`.
- DICOM QIDO-RS Base URL: `http://<docker-host>:8080/dcm4chee-arc/aets/DCM4CHEE/rs`
- DICOM STOW-RS Base URL: `http://<docker-host>:8080/dcm4chee-arc/aets/DCM4CHEE/rs`
- DICOM WADO-RS Base URL: `http://<docker-host>:8080/dcm4chee-arc/aets/DCM4CHEE/rs`
- DICOM WADO-URI: `http://<docker-host>:8080/dcm4chee-arc/aets/DCM4CHEE/wado`
- IHE XDS-I Retrieve Imaging Document Set: `http://<docker-host>:8080/dcm4chee-arc/xdsi/ImagingDocumentSource`
