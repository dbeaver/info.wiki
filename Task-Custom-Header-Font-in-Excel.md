## Overview

DBeaver is an open-source application written on Java and based on the Eclipse platform.  
It is a universal database management tool which supports all sorts of tools to operate with data, metadata and database servers.  
It is used by millions people globally.  

## Configure font name in Excel export spreadsheets

This task has to solve (at least partially) a ticket https://github.com/dbeaver/dbeaver/issues/8119.

There is a data export tool in DBeaver (https://github.com/dbeaver/dbeaver/wiki/Data-transfer). You can export table data in different formats. One of the supported formats is Excel spreadsheet (XLSX).  

You need to add a new configuration parameter for the XLSX format "Header font name".  
The XLSX exporter (Java class) must use this parameter to specify font name for the spreadsheet header.  

**Note 1**: To test this task you will need some database with tables. You can use a sample SQLite database which comes along with DBeaver Community or any other database server (like MySQL or PostgreSQL).  

**Note 2**: you don't need to install Microsoft Excel - any office spreadsheet application will understand this format (e.g. Open Office or Libre Office).  

## Development environment

- Fork repository https://github.com/dbeaver/dbeaver.  
- Install Java 11 and Maven. Instructions how to build DBeaver from source are here: https://github.com/dbeaver/dbeaver/wiki/Build-from-sources
- Instructions how to setup Eclipse dev environment are here: https://github.com/dbeaver/dbeaver/wiki/Develop-in-Eclipse  

Use Eclipse to write code and run/debug application.  All changes has to be done in your forked repository.

## Test results

- Make a pull request with your changes. **Important**: Please, make PR in your personal forked GitHub repository, not in dbeaver/dbeaver.
- Add a screenshot of the XLSX export configuration page.
- Send us a link to your PR.
