# Import data from MySQL to Solr

In this page I am going to discuss about how to import and index data from a MySql database to Solr using Dataimporthandler. Also about various configuration needed to import the data from MySql database to Solr.

In order to start with, we need to download the latest version of Apache Solr from the following site:

http://lucene.apache.org/solr/downloads.html

## Create a Solr core
A Solr core is a directory where index of the text and fields found in documents that we publish to Solr.A single Solr instance can contain multiple cores, which are separate from each other based on local criteria.This core folder will contain all the configurations and indexed data.

## Solr core creation

We can create the Core using the solr create command, Navigate to the `solr\bin` folder in command prompt and run the below command

`solr create –c pincodes_db`

Now navigate to the `solr\server\solr`

We can see `pincodes_db` folder is created and this folder can be used as configuration folder for our indexing.

We can see 2 folders called `conf`(used for configuration) and `data`(used for storing indexed data) folders and `core.properties` file which contains the name of the core inside the `pincodes_db` folder.

Every core needs to have 4 important files listed below

1)solr.xml
2)solrconfig.xml
3)schema.xml
4)core.properties

1)`solr.xml`
This file will be in the same place where our new `pincodes_db` folder is located.
This file should be used to configure the Solr Cores.

2)`solrconfig.xml`
This file will be automatically created when we run Solr Create command and available inside `pincodes_db/conf` directory.
This file is used to configure the Solr server in a high level, For example, we can change the location of data directory in this file and Lucene details are added in this file.

At the end of this file before < /config > tag add the below line
`<schemaFactory class="ClassicIndexSchemaFactory"/>`
This enables to use Schema mode where we can use `schema.xml` for manually editing the schema xml file for defining our own field types description.

3)`schema.xml`
The file will be generated as `managed-schema.xml` when we create a new core as by default Solr uses Schemaless mode.
Managed-schema.xml is available inside `pincodes_db/conf` directory.Rename this file to schema.xml as we have done the configuration change in solrconfig.xml to use Schema mode.Managed-schema.xml should be used if we are using schemaless mode which is by default enabled in Solr.This file contains the description of the fields that we pass to solr for indexing.

4)`core.properties`
This file will be automatically created when we run Solr Create command and available inside `pincodes_db` directory.
This file is used to define the properties used by our Core like Core Name,solr config,schema file etc, If we don’t add any values inside this core.properties ,default values will be taken automatically.

After the changes to configuration, restart the Solr server.

Navigate to below path in command prompt
`solr\bin'

Stop the Solr server using below command
`Solr stop –all`

Start the Solr server now using below command
`Solr start`

Access the solr through web using below url and check whether core is listed or not in the core selector
`http://localhost:8983/`

## Importing/Indexing database 

Download JDBC driver for MySQL website and copy the jar file `mysql-connector-java-*.jar` to the folder `contrib/dataimporthandler/lib` in the folder where Solr was installed. Create 'lib' folder if not available.

## Change to solrconfig.xml

Edit `solrconfig.xml` by adding belwo:
```<lib dir="../../contrib/dataimporthandler/lib" regex=".*\.jar" />
<lib dir="../../dist/" regex="solr-dataimporthandler-.*\.jar" />
```
Make sure that `dist` folder contains two files for data import handler:
```
solr-dataimporthandler-4.10.2.jar
solr-dataimporthandler-extras-4.10.2.jar
```
And add these lines to `solrconfig.xml`:
```
<requestHandler name="/mysqlDataImport" class="org.apache.solr.handler.dataimport.DataImportHandler">
    <lst name="defaults">
    <str name="config">data-config.xml</str>
    </lst>
</requestHandler>
```

## data-config.xml for MySQL
The file `data-config.xml` will define data we want to import/index from our datasource. Assuming that our DB named pincodes_db and we have table `pincode` with columns id, pin_code and village_name etc. Have a look at the below configuration file for the same.

```
<dataConfig>
<dataSource type="JdbcDataSource" 
            driver="com.mysql.jdbc.Driver"
            url="jdbc:mysql://localhost:3306/pincodes_db" 
            user="root" 
            password="root"/>
<document>
  <entity name="pincode"  
    pk="id"
    query="select id,village_name,office_name,pin_code,sub_district_name,district_name,state_name from pincode"    
  >
<field column="id" name="id"/>
<field column="village_name" name="village_name"/>  
<field column="office_name" name="office_name"/>
<field column="pin_code" name="pin_code"/>
<field column="sub_district_name" name="sub_district_name"/>
<field column="district_name" name="district_name"/>
<field column="state_name" name="state_name"/>     
  </entity>
</document>
</dataConfig>
```

## Changes to schema.xml

Edit file `schema.xml` accordingly to fields defined in `data-import.xml` as shown below:
```
<field name="village_name" type="text_general" indexed="true" stored="true"/>  
<field name="office_name" type="text_general" indexed="false" stored="true"/>
<field name="pin_code" type="text_general" indexed="true" stored="true"/>
<field name="sub_district_name" type="text_general" indexed="false" stored="true"/>
<field name="district_name" type="text_general" indexed="false" stored="true"/>
<field name="state_name" type="text_general" indexed="true" stored="true"/>
```

## Add collection to solr

Use admin interface to run the below type import
`full-import` - use URL: http://localhost:8983/solr/pincodes_db/dataimport?command=full-import

The full import loads all data every time, while incremental import means only adding the data that changed since the last indexing. By default, full import starts with removal the existing index (parameter clean=true).

@mentions (http://wiki.apache.org/solr/DIHQuickStart)
          (http://wiki.apache.org/solr/DataImportHandler)