For older releases go [here](https://github.com/dcm4che/dcm4chee-arc-light/wiki/Installation-older-releases)

Install DCM4CHEE Archive 5.34.3
===============================
Content
- [Requirements](#requirements)
- [Download and extract binary distribution package](#download-and-extract-binary-distribution-package)
- [Initialize Database](#initialize-database)
  - [H2](#h2)
  - [PostgreSQL](#postgresql)
  - [MySQL and MariaDB](#mysql-and-mariadb)
  - [Firebird](#firebird)
  - [DB2](#db2)
  - [Oracle](#oracle)
  - [MS SQL Server](#ms-sql-server)
- [Setup LDAP Server](#setup-ldap-server)
  - [OpenLDAP](#openldap)
    - [OpenLDAP with slapd.conf configuration file](#openldap-with-slapdconf-configuration-file)
    - [OpenLDAP with dynamic runtime configuration](#openldap-with-dynamic-runtime-configuration)
  - [OpenDJ](#opendj)
  - [Apache DS 2.0.0](#apache-ds-200)
- [Import default configuration into LDAP Server](#import-default-configuration-into-ldap-server)
- [Setup WildFly](#setup-wildfly)

Requirements
------------
- Java SE 17 or later - tested with [OpenJDK](http://openjdk.java.net)
- [Wildfly 39.0.0](https://github.com/wildfly/wildfly/releases/download/39.0.0.Final/wildfly-39.0.0.Final.zip)
- Supported SQL Database:
  - [H2](http://www.h2database.com) embedded in Wildfly (Not for production use!)
  - [PostgreSQL 17.2](http://www.postgresql.org/download)
  - [MariaDB 10.6.8](https://downloads.mariadb.org)
  - [MySQL 8.0.29](http://dev.mysql.com/downloads/mysql)
  - [Firebird 3.0.10](http://www.firebirdsql.org/en/firebird-3-0-10/)
  - [Oracle 11g](http://www.oracle.com/technetwork/products/express-edition/downloads)
  - [DB2 10.5](http://www-01.ibm.com/software/data/db2/express/download.html)
  - [MS SQL Server](https://go.microsoft.com/fwlink/?linkid=866662)
    (not yet tested!)
- Supported LDAP Servers:
  - [OpenLDAP 2.6.10](http://www.openldap.org/software/download)
  - [OpenDJ 2.6.0](https://backstage.forgerock.com/#/downloads/enterprise/OpenDJ)
  - [Apache DS 2.0.0-M20](http://directory.apache.org/apacheds/downloads.html)
- LDAP Browser: [Apache Directory Studio 2.0.0-M17](https://tracker.iplocation.net/ivwz/)

Download and extract binary distribution package
------------------------------------------------
DCM4CHEE Archive 5.x binary distributions for different databases can be obtained from [Sourceforge](https://sourceforge.net/projects/dcm4che/files/dcm4chee-arc-light5/).
Extract (unzip) release package version as required.

Secured versions are provided for PostgreSQL, MySQL, SQLServer and Oracle.

Initialize Database
-------------------
*Note*: DCM4CHEE Archive 5.x does not provide SQL scripts and utilities to migrate database schema from DCM4CHEE Archive 
2.x to DCM4CHEE Archive 5.x.

### H2

There is no need to initialize the database before starting Wildfly. But [create tables and indexes using H2 Console](#h2-create-tables) 
before deploying the archive.

### PostgreSQL
1. Create user with permission to create databases:

        > sudo -u postgres createuser -U postgres -P -d <user-name>
        Enter password for new role: <user-password>
        Enter it again: <user-password>

2. Create database:

        > createdb -h localhost -U <user-name> <database-name>

3. Create tables and indexes:
       
        > psql -h localhost <database-name> <user-name> < $DCM4CHEE_ARC/sql/psql/create-psql.sql
        > psql -h localhost <database-name> <user-name> < $DCM4CHEE_ARC/sql/psql/create-fk-index.sql
        > psql -h localhost <database-name> <user-name> < $DCM4CHEE_ARC/sql/psql/create-case-insensitive-index.sql

### MySQL and MariaDB
1. create database user

        mysql> CREATE USER 'USERNAME'@localhost IDENTIFIED BY 'PASSWORD';

2. Create database and grant access to user::

        > mysql -u root -p<root-password>
        mysql> create database <database-name>;
        mysql> grant all on <database-name>.* to '<user-name>' identified by '<user-password>';
        mysql> quit

3. Create tables and indexes::

        > mysql -u <user-name> -p<user-password> <database-name> < $DCM4CHEE_ARC/sql/mysql/create-mysql.sql

### Firebird
1. Create user

        > gsec -user sysdba -password <sysdba-password>
        GSEC> add <user-name> -pw <user-password>
        GSEC> quit

2. Define database name in configuration file `aliases.conf`:

        <database-name> = <database-file-path>

3. Create database, tables and indexes

        > isql-fb 
        Use CONNECT or CREATE DATABASE to specify a database
        SQL> create database 'localhost:<database-name>' pagesize 16384
        CON> user '<user-name>' password '<user-password>';
        SQL> in DCM4CHEE_ARC/sql/firebird/create-firebird.sql;
        SQL> exit;

### DB2
1. Create database and grant authority to create tables to user (must match existing OS user)

        > sudo su db2inst1
        > db2
        db2 => create database <database-name> pagesize 16 K
        db2 => connect to <database-name>
        db2 => grant createtab on database to user <user-name>
        db2 => terminate

2. Create tables and indexes

        > su <user-name>
        Password: <user-password>
        > db2 connect to <database-name>
        > db2 -t < $DCM4CHEE_ARC/sql/db2/create-db2.sql
        > db2 -t < $DCM4CHEE_ARC/sql/db2/create-fk-index.sql
        > db2 terminate

### Oracle
1. Connect to Oracle and create a new tablespace

        $ sqlplus / as sysdba
        SQL> create bigfile tablespace <tablespace-name> datafile '<data-file-location>' size <size>;

        Tablespace created.

2. Create a new user with privileges for the new tablespace

        $ sqlplus / as sysdba
        SQL> create user <user-name>
        2  identified by <user-password>
        3  default tabelspace <tablespace-name>
        4  quota unlimited on <tablespace-name>
        5  quota 50M on system;

        User created.

        SQL> grant create session to <user-name>;
        SQL> grant create table to <user-name>;
        SQL> grant create any index to <user-name>;
        SQL> grant create sequence to <user-name>;
        SQL> exit

3. Create tables and indexes

        $ sqlplus <user-name>/<user-password>
        SQL> @$DCM4CHEE_ARC/sql/oracle/create-oracle.sql
        SQL> @$DCM4CHEE_ARC/sql/oracle/create-fk-index.sql
        SQL> @$DCM4CHEE_ARC/sql/oracle/create-case-insensitive-index.sql

### MS SQL Server

_Not yet tested_

Setup LDAP Server
-----------------
### OpenLDAP

OpenLDAP binary distributions are available for most Linux distributions as well as for [Windows](http://www.userbooster.de/en/download/openldap-for-windows.aspx).

Alternatively, configure OpenLDAP by

- [dynamic runtime configuration](http://www.openldap.org/doc/admin24/slapdconf2.html)
- [slapd.conf configuration file](http://www.openldap.org/doc/admin24/slapdconfig.html)

See also [Converting old style slapd.conf file to cn=config format](http://www.openldap.org/doc/admin24/slapdconf2.html#Converting%20old%20style%20{{slapd.conf}}%285%29%20file%20to%20{{cn=config}}%20format)

#### OpenLDAP with dynamic runtime configuration
1. Import LDAP schema files for OpenLDAP runtime configuration, using OpenLDAP CL utility `ldapadd`, e.g.:

        > sudo ldapadd -Y EXTERNAL -H ldapi:/// -f $DCM4CHEE_ARC/ldap/slapd/dicom.ldif
        > sudo ldapadd -Y EXTERNAL -H ldapi:/// -f $DCM4CHEE_ARC/ldap/slapd/dcm4che.ldif
        > tr -d \\r < $DCM4CHEE_ARC/ldap/slapd/dcm4chee-archive.ldif | sudo ldapadd -Y EXTERNAL -H ldapi:///
        > sudo ldapadd -Y EXTERNAL -H ldapi:/// -f $DCM4CHEE_ARC/ldap/slapd/dcm4chee-archive-ui.ldif

    The conversion of line separators from `\r\n` to `\n` for importing `$DCM4CHEE/ldap/slapd/dcm4chee-archive.ldif`
    workarounds a [flaw in ldapadd distributed by Ubuntu](https://github.com/dcm4che/dcm4chee-arc-light/issues/2568) concerning large content records.
 
    For use against docker images, use basic authentication and the password (secret by default), e.g.:

         > ldapadd -xw secret -H ldap://localhost -D "cn=admin,dc=dcm4che,dc=org" -f $DCM4CHEE_ARC/ldap/slapd/dicom.ldif

2. Directory Base DN and Root User DN can be modified by changing the values of
    attributes

        olcSuffix: dc=nodomain
        olcRootDN: cn=admin,dc=nodomain
        olcRootPW

    of object `olcDatabase={1}mdb,cn=config` by specifying the new values in a 
    LDIF file (e.g. `modify-baseDN.ldif`)

        dn: olcDatabase={1}mdb,cn=config
        changetype: modify
        replace: olcSuffix
        olcSuffix: dc=dcm4che,dc=org
        -
        replace: olcRootDN
        olcRootDN: cn=admin,dc=dcm4che,dc=org
        -
        replace: olcRootPW
        olcRootPW: <{SSHA}xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx>
        -

    **Note:** In order to execute the commands on CentOS7 use
    _dn: olcDatabase={2}mdb,cn=config_
    instead of
    _dn: olcDatabase={1}mdb,cn=config_.

    **Note:** Replace _<{SSHA}xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx>_ by the hash generated by the command :

        > sudo slappasswd

    and applying it using OpenLDAP CL utility ldapmodify, e.g.:

        > sudo ldapmodify -Y EXTERNAL -H ldapi:/// -f modify-baseDN.ldif

    After that you have to create the top element of the directory tree (dc=dcm4che,dc=org)
    and the object for the LDAP administrator account (cn=admin,dc=dcm4che,dc=org).

    LDIF file `slapd_setup_basic.ldif`:

        dn: dc=dcm4che,dc=org
        changetype: add
        objectClass: top
        objectClass: dcObject
        objectClass: organization
        o: Example Organisation name
        dc: dcm4che

        dn: cn=admin,dc=dcm4che,dc=org
        changetype: add
        objectClass: simpleSecurityObject
        objectClass: organizationalRole
        cn: admin
        description: LDAP administrator
        userPassword: {SSHA}xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx

    To create these objects, you have to use the databases root account and to enter your LDAP admin password as specified 
    during installation

        > ldapmodify -x -W -D cn=admin,dc=dcm4che,dc=org -H ldapi:/// -f slapd_setup_basic.ldif

#### OpenLDAP with slapd.conf configuration file
1.  Copy LDAP schema files for OpenLDAP from DCM4CHEE Archive distribution to OpenLDAP schema configuration directory:

        > cp $DCM4CHEE_ARC/ldap/schema/* /etc/openldap/schema/ [UNIX]
        > copy %DCM4CHEE_ARC%\ldap\schema\* \Program Files\OpenLDAP\schema\ [Windows]

2.  Add references to schema files in `slapd.conf`, e.g.:

        include         /etc/openldap/schema/core.schema
        include         /etc/openldap/schema/dicom.schema
        include         /etc/openldap/schema/dcm4che.schema
        include         /etc/openldap/schema/dcm4chee-archive.schema
        include         /etc/openldap/schema/dcm4chee-archive-ui.schema

3.  Directory Base DN and Root User DN are specified in `slapd.conf` by

        suffix          "dc=nodomain"
        rootdn          "cn=admin,dc=nodomain"
        rootpw          secret

    and may be modified to

        suffix          "dc=dcm4che,dc=org"
        rootdn          "cn=admin,dc=dcm4che,dc=org"
        rootpw          secret


### OpenDJ
1. Copy LDAP schema files for OpenDJ from DCM4CHEE Archive distribution to OpenDJ schema configuration directory:

        > cp $DCM4CHEE_ARC/ldap/opendj/* $OPENDJ_HOME/config/schema/ [UNIX]
        > copy %DCM4CHEE_ARC%\ldap\opendj\* %OPENDJ_HOME%\config\schema\ [Windows]

2. Run OpenDJ GUI based setup utility

        > $OPENDJ_HOME/setup
    
    Log the values chosen for
    -  LDAP Listener port (1389)
    -  Root User DN (cn=Directory Manager)
    -  Root User Password (secret)
    -  Directory Base DN (dc=dcm4che,dc=org)

    needed for the LDAP connection configuration of DCM4CHEE Archive.

3. After initial setup, one may start and stop OpenDJ by

        > $OPENDJ_HOME/bin/start-ds
        > $OPENDJ_HOME/bin/stopt-ds

### Apache DS 2.0.0
1. Install [Apache DS 2.0.0-M20](http://directory.apache.org/apacheds/downloads.html) on the system and start Apache DS.

2. Install [Apache Directory Studio 2.0.0-M9](http://directory.apache.org/studio/downloads.html) and create a new LDAP 
   Connection with:

        Network Parameter:
            Hostname: localhost
            Port:     10389
        Authentication Parameter:
            Bind DN or user: uid=admin,ou=system
            Bind password:   secret

3. Import LDAP schema files for Apache DS:

        $DCM4CHEE_ARC/ldap/apacheds/dicom.ldif
        $DCM4CHEE_ARC/ldap/apacheds/dcm4che.ldif
        $DCM4CHEE_ARC/ldap/apacheds/dcm4chee-archive.ldif
        $DCM4CHEE_ARC/ldap/apacheds/dcm4chee-archive-ui.ldif

    using the LDIF import function of Apache Directory Studio LDAP Browser.

4. One may modify the default Directory Base DN `dc=example,dc=com` by changing
    the value of attribute 

        ads-partitionsuffix: dc=dcm4che,dc=org`

    of object

        ou=config
        + ads-directoryServiceId=default
          + ou=partitions
              ads-partitionId=example
        
        to ads-partitionId=dcm4che
    
    using Apache Directory Studio LDAP Browser.

Note : Restart the Apache DS service to effect the above changes.

Alternatively, run [ApacheDS using docker](Running-ApacheDS-on-Docker)

Import default configuration into LDAP Server
---------------------------------------------
1.  If not already done, install [Apache Directory Studio 2.0.0-M9](http://directory.apache.org/studio/downloads.html)
    and create a new LDAP Connection corresponding to your LDAP Server configuration, e.g:

        Network Parameter:
            Hostname: localhost
            Port:     389
        Authentication Parameter:
            Bind DN or user: cn=admin,dc=dcm4che,dc=org
            Bind password:   secret
        Browser Options:
            Base DN: dc=dcm4che,dc=org

2.  If configured Directory Base DN is other than`dc=dcm4che,dc=org`, replace all occurrences of `dc=dcm4che,dc=org` in
    LDIF files

        $DCM4CHEE_ARC/ldap/init-baseDN.ldif
        $DCM4CHEE_ARC/ldap/init-config.ldif
        $DCM4CHEE_ARC/ldap/default-config.ldif
        $DCM4CHEE_ARC/ldap/default-ui-config.ldif
        $DCM4CHEE_ARC/ldap/add-vendor-data.ldif

    by your Directory Base DN, e.g.:

        > cd $DCM4CHEE_ARC/ldap
        > sed -i s/dc=dcm4che,dc=org/dc=my-domain,dc=com/ init-baseDN.ldif
        > sed -i s/dc=dcm4che,dc=org/dc=my-domain,dc=com/ init-config.ldif
        > sed -i s/dc=dcm4che,dc=org/dc=my-domain,dc=com/ default-config.ldif
        > sed -i s/dc=dcm4che,dc=org/dc=my-domain,dc=com/ default-ui-config.ldif
        > sed -i s/dc=dcm4che,dc=org/dc=my-domain,dc=com/ add-vendor-data.ldif

3.  If there is no base entry in the directory database, import `$DCM4CHEE_ARC/ldap/init-baseDN.ldif` using the LDIF
    import function of Apache Directory Studio LDAP Browser.

4.  If DICOM configuration root entries are not present in the directory database, import
    `$DCM4CHEE_ARC/ldap/init-config.ldif` using the LDIF import function of Apache Directory Studio LDAP Browser.

5.  Import
    - `$DCM4CHEE_ARC/ldap/default-config.ldif`
    - `$DCM4CHEE_ARC/ldap/default-ui-config.ldif`

    using the LDIF import function of Apache Directory Studio LDAP Browser.

6.  a. Using [Apache Directory Studio](https://directory.apache.org/studio/) : On dcm4chee-arc device level, add
       new attribute _dicomVendorData_ using the New Attribute function (or Ctrl+Shift++) and in its value, load the 
       data by selecting `$DCM4CHEE_ARC/ldap/vendor-data.zip` file. This zip file contains XSLT stylesheets required for    
       attribute coercions of incoming or outgoing DICOM messages and mapping of HL7 fields in incoming / outgoing HL7 messages.
    
    b. Using command line : Import vendor data, directly using `$DCM4CHEE_ARC/ldap/add-vendor-data.ldif` script. 
       ````
       > cd $DCM4CHEE_ARC/ldap
       > ldapadd -xwsecret -Dcn=admin,dc=dcm4che,dc=org -f add-vendor-data.ldif 
       modifying entry "dicomDeviceName=dcm4chee-arc,cn=Devices,cn=DICOM Configuration,dc=dcm4che,dc=org"
       ````
       Verify that vendor-data is imported in your LDAP using
       ````
       > ldapsearch -LLLsbase -xwsecret -Dcn=admin,dc=dcm4che,dc=org -b "dicomDeviceName=dcm4chee-arc,cn=Devices,cn=DICOM Configuration,dc=dcm4che,dc=org" dicomVendorData | head
       dn: dicomDeviceName=dcm4chee-arc,cn=Devices,cn=DICOM Configuration,dc=dcm4che,
       dc=org
       dicomVendorData:: UEsDBAoAAAgAAFRIslIAAAAAAAAAAAAAAAALAAAAdGh1bWJuYWlscy9QSwME
       FAAACAgANWxIUhgB/i3nDgAADGQAAAwAAABkc3IyaHRtbC54c2ztHWlv28j1e4H+hykjhFZXNiUf8
       SWpVS1510Blu7Y2u8AiG1DkyGJLkQw58tGi/70zPIdzkEPJ8aZFgyS2Rc6bd19zuP8cuWcRenFhtI
       QQgUcYRo7vDbTeXlcDzyvXi87wKwNtiVBwZhhPT097Twd7fvhg9E5PT42f7/9qzELTixZ+uNKGv/8
       dAH0C0l+jYI3ACqKlb5PRK1cD0LN82/EeBtqPs8vdEw0YxYDADM0V8MwVHGhPpu3vrkNXG6azur5l
       uks/Qmcn3ZOuYVurQwuju2uGlmFCFBnji+nhxQ+TiUGG9o0cYAH/0Qwdc+7CdIrID+7gItJABF1oo
       YFmXJvIeYRjx/JXU9+GrhF/O0IodOZrBH/5MzIfBnq3e9gdHRwf6cAPAf3RyZH+ybhCcEVm5P7IgH
       VPer1eNrLqpdPT9CWN8CynyvEsd21DsAzhYqBZa8feJ/Tt4WcJd/M38dDANREEKxNZSwG9ifDw20R
       ````

7. As required by your application setup needs, change [[Configurations]] if needed. Typically, one may want to change / add the following
   - [[AE Title(s) of the Archive]] and its corresponding [[Web Application]]s
   - [Storage Directory](Generic-Storage)
   - [AE Title(s) of external DICOM Applications](Remote-Application-Entity) to which the Archive shall connect to for DICOM transactions
   - External [[HL7 Receiver]]

Setup WildFly
-------------

1. Copy configuration files into the WildFly installation:

        > cp -r $DCM4CHEE_ARC/configuration $WILDFLY_HOME/standalone [UNIX]
        > xcopy %DCM4CHEE_ARC%\configuration %WILDFLY_HOME%\standalone\configuration [Windows]
          (Select D = directory)

    *Note*: Beside LDAP Connection configuration `dcm4chee-arc/ldap.properties`, the private key `keystores/key.p12`
     and the trusted CA certificate `keystores/cacerts.p12` used in TLS connections are not stored in LDAP.

     _**Ensure that one's LDAP specific values are present in the file `dcm4chee-arc/ldap.properties`.**_

2. a. Upto archive version 5.23.3, the Jakarta Full Platform Profile certified configuration can be used as base configuration.
    To preserve the original WildFly configuration one may copy the original configuration file for Jakarta Full Platform Profile:

        > cd $WILDFLY_HOME/standalone/configuration/
        > cp standalone-full.xml dcm4chee-arc.xml
    b. Archive Version 5.24.0 onwards, the Jakarta EE Web Profile certified configuration can be used as base configuration.
    To preserve the original WildFly configuration one may copy the original configuration file for Jakarta EE Web Profile:

        > cd $WILDFLY_HOME/standalone/configuration/
        > cp standalone.xml dcm4chee-arc.xml

3. Install JBoss module containing DCM4CHE libraries, Keycloak admin client and Apache commons. 

        > cd  $WILDFLY_HOME
        > unzip $DCM4CHEE_ARC/jboss-modules/dcm4che-jboss-modules-5.x.x.zip

4. Install JAI Image IO 1.2 libraries as JBoss module
    (needed for compression/decompression, does not work on Windows 64 bit
    and Mac OS X caused by missing native components for these platforms):

        > cd  $WILDFLY_HOME
        > unzip $DCM4CHEE_ARC/jboss-modules/jai_imageio-jboss-modules-1.2-pre-dr-b04.zip

5. Install jclouds 2.2.1 libraries as JBoss modules:

        > cd  $WILDFLY_HOME
        > unzip $DCM4CHEE_ARC/jboss-modules/jclouds-jboss-modules-2.2.1-noguava.zip

6. Install ecs-object-client 3.0.0 libraries as JBoss modules:

        > cd  $WILDFLY_HOME
        > unzip $DCM4CHEE_ARC/jboss-modules/ecs-object-client-jboss-modules-3.0.0.zip

7. Download [Client Adapter for Wildfly from Keycloak](https://github.com/keycloak/keycloak/releases/download/15.0.0/keycloak-oidc-wildfly-adapter-15.0.0.zip) 
   and unzip it inside `WILDFLY_HOME`.

        > cd  $WILDFLY_HOME
        > unzip $Downloads/keycloak-wildfly-adapter-dist-15.0.0.zip

8. Except for H2, one has to install the JDBC Driver for the database.

    The JDBC driver can be installed either as a deployment or as a core module.

    For installation as a core module extract the corresponding ZIP file into $WILDFLY_HOME, e.g.:

        > cd $WILDFLY_HOME
        > unzip $DCM4CHEE_ARC/jboss-modules/jdbc-jboss-modules-mysql-8.0.20.zip

    [Installation as deployment](https://docs.wildfly.org/18/Admin_Guide.html#jdbc-driver-installation) is limited
    to JDBC 4-compliant driver consisting of **one** JAR. You may either take the JDBC driver JAR from included
    core module ZIP, or download it from:

    -   [MySQL](http://www.mysql.com/products/connector/)
    -   [PostgreSQL](http://jdbc.postgresql.org/)
    -   [Firebird](http://www.firebirdsql.org/en/jdbc-driver/)
    -   [DB2](https://www.ibm.com/support/pages/db2-jdbc-driver-versions-and-downloads)
    -   [Oracle](https://www.oracle.com/database/technologies/jdbc-ucp-122-downloads.html)
    -   [Microsoft SQL Server](http://msdn.microsoft.com/data/jdbc/)

9. Start WildFly in standalone mode with the correct configuration file:
        
        > $WILDFLY_HOME/bin/standalone.sh -c dcm4chee-arc.xml [UNIX]
        > %WILDFLY_HOME%\bin\standalone.bat -c dcm4chee-arc.xml [Windows]
   
    Verify, that JBoss started successfully, e.g.:

    ````
    =========================================================================

    JBoss Bootstrap Environment
    
    JBOSS_HOME: /home/vrinda/work/archive/wildfly-39.0.0.Final
    
    JAVA: java
    
    JAVA_OPTS:  -Djdk.serialFilter="maxbytes=10485760;maxdepth=128;maxarray=100000;maxrefs=300000" -Xms64m -Xmx512m -Djava.net.preferIPv4Stack=true -Djboss.modules.system.pkgs=org.jboss.byteman -Djava.awt.headless=true -agentlib:jdwp=transport=dt_socket,address=8787,server=y,suspend=n  --add-exports=java.desktop/sun.awt=ALL-UNNAMED --add-exports=java.naming/com.sun.jndi.ldap=ALL-UNNAMED --add-exports=java.naming/com.sun.jndi.url.ldap=ALL-UNNAMED --add-exports=java.naming/com.sun.jndi.url.ldaps=ALL-UNNAMED --add-exports=jdk.naming.dns/com.sun.jndi.dns=ALL-UNNAMED --add-opens=java.base/java.lang=ALL-UNNAMED --add-opens=java.base/java.lang.invoke=ALL-UNNAMED --add-opens=java.base/java.lang.reflect=ALL-UNNAMED --add-opens=java.base/java.io=ALL-UNNAMED --add-opens=java.base/java.net=ALL-UNNAMED --add-opens=java.base/java.security=ALL-UNNAMED --add-opens=java.base/java.util=ALL-UNNAMED --add-opens=java.base/java.util.concurrent=ALL-UNNAMED --add-opens=java.management/javax.management=ALL-UNNAMED --add-opens=java.naming/javax.naming=ALL-UNNAMED
    
    =========================================================================
    Listening for transport dt_socket at address: 8787
    13:48:57,697 INFO  [org.jboss.modules] (main) JBoss Modules version 2.1.6.Final
    13:48:58,941 INFO  [org.jboss.msc] (main) JBoss MSC version 1.5.6.Final
    13:48:59,158 INFO  [org.jboss.as] (MSC service thread 1-2) WFLYSRV0049: WildFly 39.0.0.Final (WildFly Core 31.0.1.Final) starting
    13:49:00,811 INFO  [org.wildfly.security] (Controller Boot Thread) ELY00001: WildFly Elytron version 2.7.1.Final
    .........
    .........
    .........      
    13:49:24,433 INFO  [org.wildfly.extension.undertow] (ServerService Thread Pool -- 93) WFLYUT0021: Registered web context: '/dcm4chee-arc/xsl' for server 'default-server'
    13:49:24,467 INFO  [io.undertow.websockets.jsr] (ServerService Thread Pool -- 110) UT026003: Adding annotated server endpoint class org.dcm4chee.arc.ups.rs.EventReportSender for path /aets/{AETitle}/ws/subscribers/{SubscriberAET}
    13:49:24,467 INFO  [org.wildfly.extension.undertow] (ServerService Thread Pool -- 118) WFLYUT0021: Registered web context: '/dcm4chee-arc/xdsi' for server 'default-server'
    13:49:24,467 INFO  [org.wildfly.extension.undertow] (ServerService Thread Pool -- 117) WFLYUT0021: Registered web context: '/dcm4chee-proxy' for server 'default-server'
    13:49:24,498 INFO  [org.wildfly.extension.undertow] (ServerService Thread Pool -- 110) WFLYUT0021: Registered web context: '/dcm4chee-arc' for server 'default-server'
    13:49:25,913 WARN  [org.dcm4chee.arc.impl.ArchiveDeviceProducer] (ServerService Thread Pool -- 108) UnzipVendorDataToURI=${jboss.server.temp.url}/dcm4chee-arc, but no Vendor Data
    13:49:26,392 INFO  [org.dcm4che3.net.Connection] (EE-ManagedExecutorService-default-Thread-1) Start TCP Listener on /0.0.0.0:11112
    13:49:26,985 INFO  [org.dcm4che3.net.Connection] (EE-ManagedExecutorService-default-Thread-2) Start TCP Listener on /0.0.0.0:2762
    13:49:26,986 INFO  [org.dcm4che3.net.Connection] (EE-ManagedExecutorService-default-Thread-3) Start TCP Listener on /0.0.0.0:2575
    13:49:26,987 INFO  [org.dcm4che3.net.Connection] (EE-ManagedExecutorService-default-Thread-4) Start TCP Listener on /0.0.0.0:12575
    13:49:27,610 INFO  [org.jboss.as.server] (Controller Boot Thread) WFLYSRV0010: Deployed "dcm4chee-arc-ui2-5.34.3.war" (runtime-name : "dcm4chee-arc-ui2-5.34.3.war")
    13:49:27,611 INFO  [org.jboss.as.server] (Controller Boot Thread) WFLYSRV0010: Deployed "dcm4chee-arc-ear-5.34.3-psql.ear" (runtime-name : "dcm4chee-arc-ear-5.34.3-psql.ear")
    13:49:27,686 INFO  [org.jboss.as.server] (Controller Boot Thread) WFLYSRV0212: Resuming server
    13:49:27,702 INFO  [org.jboss.as] (Controller Boot Thread) WFLYSRV0060: Http management interface listening on http://127.0.0.1:9990/management
    13:49:27,702 INFO  [org.jboss.as] (Controller Boot Thread) WFLYSRV0051: Admin console listening on http://127.0.0.1:9990
    13:49:27,711 INFO  [org.jboss.as] (Controller Boot Thread) WFLYSRV0025: WildFly 39.0.0.Final (WildFly Core 31.0.1.Final) started in 31002ms - Started 3580 of 3770 services (447 services are lazy, passive or on-demand) - Server configuration file in use: dcm4chee-arc.xml - Minimum feature stability level: community
    ````

    Running JBoss in domain mode should work, but was not yet tested.

10. On installing JDBC Driver as a core module in step 8, add it into the server configuration using JBoss CLI in a new console window:

        > $WILDFLY_HOME/bin/jboss-cli.sh -c [UNIX]
        > %WILDFLY_HOME%\bin\jboss-cli.bat -c [Windows]
        [standalone@localhost:9990 /] /subsystem=datasources/jdbc-driver=<driver-name>:add(driver-name=<driver-name>,driver-module-name=<module-name>)

    Any `<driver-name>` for the JDBC Driver can be chosen, however `<module-name>` must match the name defined in the
    JDBC driver's module definition file `module.xml`, e.g.:

        [standalone@localhost:9990 /] /subsystem=datasources/jdbc-driver=mysql:add(driver-name=mysql,driver-module-name=com.mysql)

11. Create and enable a new Data Source bound to JNDI name `java:/PacsDS` using JBoss CLI:

        [standalone@localhost:9990 /] data-source add --name=PacsDS \
        >     --driver-name=<driver-name> \
        >     --connection-url=<jdbc-url> \
        >     --jndi-name=java:/PacsDS \
        >     --user-name=<user-name> \
        >     --password=<user-password>

    The format of `<jdbc-url>` is JDBC Driver specific, e.g.:
    -  H2: `jdbc:h2:<directory-path>/<database-name>`
    -  MySQL: `jdbc:mysql://<host>:3306/<database-name>?serverTimezone=<timezone>`
    -  PostgreSQL: `jdbc:postgresql://<host>:5432/<database-name>`
    -  Firebird: `jdbc:firebirdsql:<host>/3050:<database-name>`
    -  DB2: `jdbc:db2://<host>:50000/<database-name>`
    -  Oracle: `jdbc:oracle:thin:@<host>:1521:<database-name>`
    -  Microsoft SQL Server: `jdbc:sqlserver://<host>:1433;databaseName=<database-name>`

    There is also a CLI script `$DCM4CHEE_ARC/cli/add-data-source-<db>.cli` provided, which just applies the
    command to add the JDBC driver and creating the Data Source. Replace `<host>`, `<database-name>`, `<timezone>`
    (one may get this value from the system's timezone file), `<user-name>` and `<user-password>` by their actual values 
    before executing it:

        > $WILDFLY_HOME/bin/jboss-cli.sh -c --file=$DCM4CHEE_ARC/cli/add-data-source-<db>.cli

12. For H2 as database, create tables and indexes using the H2 Console:

    1. Download the H2 Console WAR file from https://github.com/jboss-developer/jboss-eap-quickstarts/tree/7.1.0.GA/h2-console
    2. Deploy it using JBoss CLI, e.g.:

            [standalone@localhost:9990 /] deploy ~/Downloads/h2-console.war
    3. Access the console at [http://localhost:8080/h2console](http://localhost:8080/h2console) and login with
       `JDBC URL`, `User name` und `Password` matching the values passed to above `data-source add --name=PacsDS`.
    4. Create tables and indexes:

            RUNSCRIPT  FROM '$DCM4CHEE_ARC/sql/h2/create-h2.sql'

13. Enable property replacement in deployment descriptors by setting attribute `spec-descriptor-property-replacement`
    of the `ee` subsystem to `true`, and adjust the `managed-executor-services` and the
    `managed-scheduled-executor-service` configuration of the `ee` subsystem to avoid thread-pool related issues on
    long-running tasks or heavy load using JBoss CLI - you may configure a larger maximal number of threads than 100
    according your needs:
    
        [standalone@localhost:9990 /] /subsystem=ee:write-attribute(name=spec-descriptor-property-replacement,value=true)
        [standalone@localhost:9990 /] /subsystem=ee/managed-executor-service=default:undefine-attribute(name=hung-task-threshold)
        [standalone@localhost:9990 /] /subsystem=ee/managed-executor-service=default:write-attribute(name=long-running-tasks,value=true)
        [standalone@localhost:9990 /] /subsystem=ee/managed-executor-service=default:write-attribute(name=core-threads,value=2)
        [standalone@localhost:9990 /] /subsystem=ee/managed-executor-service=default:write-attribute(name=max-threads,value=100)
        [standalone@localhost:9990 /] /subsystem=ee/managed-executor-service=default:write-attribute(name=queue-length,value=0)
        [standalone@localhost:9990 /] /subsystem=ee/managed-scheduled-executor-service=default:undefine-attribute(name=hung-task-threshold)
        [standalone@localhost:9990 /] /subsystem=ee/managed-scheduled-executor-service=default:write-attribute(name=long-running-tasks,value=true)

    Alternatively, execute same commands using provided CLI script `$DCM4CHEE_ARC/cli/adjust-managed-executor.cli`

        > $WILDFLY_HOME/bin/jboss-cli.sh -c --file=$DCM4CHEE_ARC/cli/adjust-managed-executor.cli

    Reload the configuration or restart Wildfly to effect the changes
    
        [standalone@localhost:9990 /] :reload

14. By default, DCM4CHEE Archive 5.x will assume `dcm4chee-arc` as its device name, used to find its
    configuration in the LDAP Server. Specify a different device name by system property
    `dcm4chee-arc.DeviceName` (if required) using JBoss CLI:

        [standalone@localhost:9990 /] /system-property=dcm4chee-arc.DeviceName:add(value=<device-name>)
        
15. By default, Wildfly supports only 10MB as maximum size of HTTP POST requests. Change this to a higher value as shown below

        [standalone@localhost:9990 /] /subsystem=undertow/server=default-server/http-listener=default:write-attribute(name=max-post-size,value=10000000000) 
        [standalone@localhost:9990 /] /subsystem=undertow/server=default-server/https-listener=https:write-attribute(name=max-post-size,value=10000000000) 

    Reload the configuration or restart Wildfly to effect the changes
    
        [standalone@localhost:9990 /] :reload

16. Deploy DCM4CHEE Archive Backend 5.x and DCM4CHEE Archive UI 5.x using JBoss CLI, e.g.:

        [standalone@localhost:9990 /] deploy $DCM4CHEE_ARC/deploy/dcm4chee-arc-ear-5.34.3-psql.ear
        [standalone@localhost:9990 /] deploy $DCM4CHEE_ARC/deploy/dcm4chee-arc-ui2-5.34.3.war

    Verify that DCM4CHEE Archive Backend and UI was deployed and started successfully, e.g.:

        11:20:20,280 INFO  [org.jboss.as.server.deployment] (MSC service thread 1-7) WFLYSRV0027: Starting deployment of "dcm4chee-arc-ear-5.34.3-psql.ear" (runtime-name: "dcm4chee-arc-ear-5.34.3-psql.ear")
        :
        11:20:34,202 INFO  [org.dcm4che3.net.Connection] (EE-ManagedExecutorService-default-Thread-1) Start TCP Listener on /0.0.0.0:2575
        11:20:34,202 INFO  [org.dcm4che3.net.Connection] (EE-ManagedExecutorService-default-Thread-2) Start TCP Listener on /0.0.0.0:11112
        11:20:34,757 INFO  [org.dcm4che3.net.Connection] (ServerService Thread Pool -- 25) No TCP Protocol Handler for protocol HTTP
        11:20:34,757 INFO  [org.dcm4che3.net.Connection] (EE-ManagedExecutorService-default-Thread-3) Start TCP Listener on /0.0.0.0:12575
        11:20:34,758 INFO  [org.dcm4che3.net.Connection] (ServerService Thread Pool -- 25) No TCP Protocol Handler for protocol HTTP
        11:20:34,758 INFO  [org.dcm4che3.net.Connection] (ServerService Thread Pool -- 25) No TCP Protocol Handler for protocol HTTP
        11:20:34,758 INFO  [org.dcm4che3.net.Connection] (EE-ManagedExecutorService-default-Thread-4) Start TCP Listener on /0.0.0.0:2762
        11:20:35,040 INFO  [org.jboss.as.server] (management-handler-thread - 1) WFLYSRV0010: Deployed "dcm4chee-arc-ear-5.34.3-psql.ear" (runtime-name : "dcm4chee-arc-ear-5.34.3-psql.ear")
        .........
        .........
        .........
        11:22:38,156 INFO  [org.jboss.as.server.deployment] (MSC service thread 1-7) WFLYSRV0027: Starting deployment of "dcm4chee-arc-ui2-5.34.3.war" (runtime-name: "dcm4chee-arc-ui2-5.34.3.war")
        11:22:38,757 INFO  [org.jboss.weld.deployer] (MSC service thread 1-6) WFLYWELD0003: Processing weld deployment dcm4chee-arc-ui2-5.34.3.war
        11:22:38,961 INFO  [org.wildfly.extension.undertow] (ServerService Thread Pool -- 89) WFLYUT0021: Registered web context: '/dcm4chee-arc/ui2' for server 'default-server'
        11:22:38,976 INFO  [org.jboss.as.server] (management-handler-thread - 1) WFLYSRV0010: Deployed "dcm4chee-arc-ui2-5.34.3.war" (runtime-name : "dcm4chee-arc-ui2-5.34.3.war")

    Verify that the archive web UI is accessible at `http://localhost:8080/dcm4chee-arc/ui2`.

    Undeploy DCM4CHEE Archive Backend and UI at any time using JBoss CLI, e.g.:

        [standalone@localhost:9990 /] undeploy dcm4chee-arc-ear-5.34.3-psql.ear
        [standalone@localhost:9990 /] undeploy dcm4chee-arc-ui2-5.34.3.war

        11:23:32,395 INFO  [org.wildfly.extension.undertow] (ServerService Thread Pool -- 91) WFLYUT0022: Unregistered web context: '/dcm4chee-arc/xsl' from server 'default-server'
        11:23:32,396 INFO  [org.dcm4che3.net.Connection] (EE-ManagedExecutorService-default-Thread-2) Stop TCP Listener on /0.0.0.0:11112
        11:23:32,396 INFO  [org.dcm4che3.net.Connection] (EE-ManagedExecutorService-default-Thread-1) Stop TCP Listener on /0.0.0.0:2575
        11:23:32,396 INFO  [org.dcm4che3.net.Connection] (EE-ManagedExecutorService-default-Thread-3) Stop TCP Listener on /0.0.0.0:12575
        11:23:32,397 INFO  [org.dcm4che3.net.Connection] (EE-ManagedExecutorService-default-Thread-4) Stop TCP Listener on /0.0.0.0:2762
        11:23:32,397 INFO  [org.wildfly.extension.undertow] (ServerService Thread Pool -- 102) WFLYUT0022: Unregistered web context: '/dcm4chee-arc' from server 'default-server'
        11:23:32,398 INFO  [org.wildfly.extension.undertow] (ServerService Thread Pool -- 96) WFLYUT0022: Unregistered web context: '/dcm4chee-proxy' from server 'default-server'
        11:23:32,398 INFO  [org.wildfly.extension.undertow] (ServerService Thread Pool -- 97) WFLYUT0022: Unregistered web context: '/dcm4chee-arc/xdsi' from server 'default-server'
        11:23:32,401 INFO  [org.jboss.as.webservices] (MSC service thread 1-4) WFLYWS0004: Stopping service jboss.ws.endpoint."dcm4chee-arc-ear-5.34.3-psql.ear"."dcm4chee-arc-retrieve-xdsi-5.34.3.war"."org.dcm4chee.arc.retrieve.xdsi.ImageDocumentSource"
        11:23:32,405 INFO  [org.dcm4chee.arc.ups.impl.UPSServiceImpl] (ServerService Thread Pool -- 92) Failed to send StatusChange Event Reports - WFLYEJB0421: Invocation cannot proceed as component is shutting down
        11:23:32,447 INFO  [org.jboss.as.jpa] (ServerService Thread Pool -- 92) WFLYJPA0011: Stopping Persistence Unit (phase 2 of 2) Service 'dcm4chee-arc-ear-5.34.3-psql.ear#dcm4chee-arc'
        11:23:32,468 INFO  [org.jboss.as.jpa] (ServerService Thread Pool -- 92) WFLYJPA0011: Stopping Persistence Unit (phase 1 of 2) Service 'dcm4chee-arc-ear-5.34.3-psql.ear#dcm4chee-arc'
        11:23:32,496 INFO  [org.jboss.as.clustering.infinispan] (ServerService Thread Pool -- 92) Stopped hibernate cache container
        11:23:32,499 INFO  [org.jboss.as.server.deployment] (MSC service thread 1-4) WFLYSRV0208: Stopped subdeployment (runtime-name: dcm4chee-arc-code-5.34.3.jar) in 124ms
        11:23:32,499 INFO  [org.jboss.as.server.deployment] (MSC service thread 1-3) WFLYSRV0208: Stopped subdeployment (runtime-name: dcm4chee-arc-xsl-cda-5.34.3.war) in 125ms
        .........
        .........
        .........
        11:23:32,504 INFO  [org.jboss.as.server.deployment] (MSC service thread 1-7) WFLYSRV0208: Stopped subdeployment (runtime-name: dcm4chee-arc-proxy-5.34.3.war) in 130ms
        11:23:32,505 INFO  [org.jboss.as.server.deployment] (MSC service thread 1-6) WFLYSRV0208: Stopped subdeployment (runtime-name: dcm4chee-arc-war-5.34.3.war) in 131ms
        11:23:32,517 INFO  [org.jboss.as.server.deployment] (MSC service thread 1-4) WFLYSRV0028: Stopped deployment dcm4chee-arc-ear-5.34.3-psql.ear (runtime-name: dcm4chee-arc-ear-5.34.3-psql.ear) in 144ms
        11:23:32,537 INFO  [org.jboss.as.repository] (management-handler-thread - 1) WFLYDR0002: Content removed from location /home/vrinda/work/archive/wildfly-39.0.0.Final/standalone/data/content/e4/9c5e7f11acd08346760ef7c8d6d2d2c1728959/content
        11:23:32,537 INFO  [org.jboss.as.server] (management-handler-thread - 1) WFLYSRV0009: Undeployed "dcm4chee-arc-ear-5.34.3-psql.ear" (runtime-name: "dcm4chee-arc-ear-5.34.3-psql.ear")
        .........
        .........
        .........
        11:25:32,901 INFO  [org.wildfly.extension.undertow] (ServerService Thread Pool -- 92) WFLYUT0022: Unregistered web context: '/dcm4chee-arc/ui2' from server 'default-server'
        11:25:32,982 INFO  [org.jboss.as.server.deployment] (MSC service thread 1-7) WFLYSRV0028: Stopped deployment dcm4chee-arc-ui2-5.34.3.war (runtime-name: dcm4chee-arc-ui2-5.34.3.war) in 81ms
        11:25:32,996 INFO  [org.jboss.as.repository] (management-handler-thread - 1) WFLYDR0002: Content removed from location /home/vrinda/work/archive/wildfly-39.0.0.Final/standalone/data/content/f0/468ac8b183a242d2b14b79ad4d6eccf2ca1c96/content
        11:25:32,997 INFO  [org.jboss.as.server] (management-handler-thread - 1) WFLYSRV0009: Undeployed "dcm4chee-arc-ui2-5.34.3.war" (runtime-name: "dcm4chee-arc-ui2-5.34.3.war")


17. Archive server log may contain several occurrences INFO messages from underlying Wildfly cached connection manager
    ````
    14:09:59,341 INFO  [org.jboss.jca.core.connectionmanager.listener.TxConnectionListener] (default task-4) IJ000311: Throwable from unregister connection: java.lang.IllegalStateException: IJ000152: Trying to return an unknown connection: org.jboss.jca.adapters.jdbc.jdk8.WrappedConnectionJDK8@617cc86c
            at org.jboss.ironjacamar.impl@3.0.3.Final//org.jboss.jca.core.connectionmanager.ccm.CachedConnectionManagerImpl.unregisterConnection(CachedConnectionManagerImpl.java:408)
            at org.jboss.ironjacamar.impl@3.0.3.Final//org.jboss.jca.core.connectionmanager.listener.TxConnectionListener.connectionClosed(TxConnectionListener.java:645)
            .........
    ````
    Optionally disable these by 

        [standalone@localhost:9990 /] /subsystem=datasources/data-source=pacsds:write-attribute(name=use-ccm,value=false)

Refer [Secured Archive Installation](Secure-Archive-UI-and-RESTful-Services-using-Keycloak), for : 
- use / test of [secured DICOM Upper Layer services](https://github.com/dcm4che/dcm4chee-arc-light/issues/2703), optionally 
using [dcm4che tools](https://github.com/dcm4che/dcm4che/issues/768).
- using secured version of archive.